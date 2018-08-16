
Media SDK architecture introduction.
====================================

App-Media SDK-Driver stack submission data flow
-----------------------------------------------

###### Figure 1. SW stack submission flow.

![submission flow](./Multi-Frame-Encode(MFE)/MFE_architecture/submission_flow.jpg)

Single frame architecture and code flow is almost the same for legacy
encode and FEI from execution and MSDK\<-\>driver communication
perspective:

1.  Media SDK receive frame for processing(pre-ENC/ENC/ENCODE) from
    application in synchronous part(application thread), verify
    parameters and prepare scheduler task for execution via either:\
    ![efa](./Multi-Frame-Encode(MFE)/MFE_architecture/efa.jpg)

    -   MFXVideoENCODE\_EncodeFrameAsync - legacy encode, FEI encode.

2.  Scheduler checks task dependencies like reordered frames tasks and
    if dependencies are resolved for this task and thread 0(dedicated
    thread) is free, assigns task for execution and start asynchronous
    part.\
    ![tts](./Multi-Frame-Encode(MFE)/MFE_architecture/tts.jpg)![det](./Multi-Frame-Encode(MFE)/MFE_architecture/det.jpg)

3.  VA Layer Encoder prepare and submit buffers for driver:\
    ![prepare](./Multi-Frame-Encode(MFE)/MFE_architecture/prepare.jpg)

    -   Pixel buffers: raw, reconstructed surfaces, downscaled surfaces
        for pre-ENC.

    -   Compressed buffers: compressed headers, bitstream buffer. 

    -   VA control buffers with input parameters: sequence level control
        parameters, picture control parameters, slice control
        parameters.

    -   FEI non-pixel output buffers: motion vectors, MB statistics, PAK
        control object.

    -   Additional non pixel video memory control buffers: MBQP map,
        Intra/Skip map.

    ![submit](./Multi-Frame-Encode(MFE)/MFE_architecture/submit.jpg)

-   Encoder submit buffers to driver UMD. Standard [VAAPI](https://github.com/intel/libva) calling
    sequence:

    -   vaBeginPicture

    -   vaRenderPicture

    -   vaEndPicture.

-   Driver UMD prepares and submit batch buffer for execution on HW at
    vaEndPicture call.

4.  Encoder proceed to synchronization step(see synchronization chapter
    for details), wait for task to be completed and return result
    (bitstream or FEI output).\
    ![wfr](./Multi-Frame-Encode(MFE)/MFE_architecture/wfr.jpg)

5.  Scheduler return control to application in
    MFXVideoCORE\_SyncOperation and output data can be used by
    application.\
    ![soat](./Multi-Frame-Encode(MFE)/MFE_architecture/soat.jpg)

Synchronization
---------------

Media SDK implements 2 synchronization approaches: blocking
synchronization, event or polling based synchronization.

### Blocking synchronization

Blocking synchronization implemented in linux stack and based on
synchronization by resource (for encoder input surface). Dedicated
encoder thread is blocked for execution until task is ready, then return
control over thread back to scheduler.

###### Figure 2. Blocking synchronization design

![blocking sync](./Multi-Frame-Encode(MFE)/MFE_architecture/blocking_sync.jpg)

Media SDK session overview
--------------------------

 

Media SDK session represent an object that shares access for high level
functional objects:

-   Decoder - provides decoding capabilities

-   Encoder - provides encoding capabilities

-   VPP - provides video processing capabilities(DI, DN, Scale, FRC,
    CSC, etc.)

-   User plugin - provides capability to user implement own processing
    function(CPU, OpenCL, etc) integrated with Media SDK APIs.

-   [Core](https://github.com/Intel-Media-SDK/MediaSDK/blob/master/_studio/shared/src/libmfx_core_vaapi.cpp) - provides service functions(copy, memory mapping, memory
    sharing, object sharing) for components and interfaces between
    external and internal components for memory allocation and
    sharing(allocators and devices).

-   [Scheduler](https://github.com/Intel-Media-SDK/MediaSDK/tree/master/_studio/mfx_lib/scheduler) - thread and task allocation, execution, managing task
    queue, execution order, synchronization, etc.

###### Figure 4. Media SDK session architecture.

![session](./Multi-Frame-Encode(MFE)/MFE_architecture/regular_session.jpg)

Joining sessions
----------------

[Joining sessions](https://github.com/Intel-Media-SDK/MediaSDK/blob/9c8280ecac86f455ab9716ab372dca3e831df2ee/api/include/mfxsession.h#L38) will create link between sessions and remove scheduler
object from child session, thus core objects are able to share resources
between different instances of components and allocators, manage thread
and task scheduler within one scheduler object.

###### Figure 5. Join session architecture.

![joined session](./Multi-Frame-Encode(MFE)/MFE_architecture/Joined_session.jpg)

Media SDK Internal changes and submission flow.
===============================================

###### Figure 6. Media SDK submission flow change

![mfe submission](./Multi-Frame-Encode(MFE)/MFE_architecture/mfe_submission.jpg)

Encoder dedicated thread change
-------------------------------

![detc](./Multi-Frame-Encode(MFE)/MFE_architecture/detc.jpg)

In joined sessions scenario there is only one scheduler for all
encoders. Dedicated thread together with blocking synchronization
architecture leading to:

-   Dedicated thread blocked on waiting for task readiness, so can\'t
    submit new task before previous finished.

-   All encoder submissions are serialized, so no submission
    concurrency, as a result no ENC/PAK concurrency between different
    encoders.

-   Multi-frame scenario can\'t work as no ability to submit several
    frames from different encoders, working in one thread.

Removing dedicated thread dependency solving this issue, thus even with
Joined session scenario all encoders working using own threads(free
threads from common pull). This actual for legacy Encode, FEI Encode,
Enc and Pre-Enc paths.

Thread allocation change
------------------------

Current scheduler architecture assume all task within scheduler running
at common thread pull being allocated as number of logical processors.
This works good and helps to decrease number of threads in single
session scenario with big async\_depth where threads can be reused for
different components, e.g assume decoder-\>VPP-\>plugin-\>encode, where
each component have async\_depth 5, total amount of tasks equal 20 works
at 8 threads. But many other workloads have either thread allocation
overhead or miss, confusing customers or even decreasing performance: 

-   Single session, single component per session, e.g. encoder only in
    low delay scenario: 8 threads used instead of 1.

-   Multi session(density) transcoding where async_depth not used to
    increase/improve scalability and concurrency for different
    components, but concurrency reached through multiple streams
    transcoding, 1 thread per component is enough, so in workload
    decode-\>vpp-\>encode 3 threads is enough, but 8 used instead.

-   Finally with MFE workload(and non MFE joined sessions) requires at
    least 1 thread per component, e.g. with minimalistic N:N pipeline
     example 4 decode, 4 encode, 4 VPP we need 12 threads to run
    concurrently without an issue.

Solution: redesign scheduler to allocate threads by request from
components during component initialization.

MSDK/Driver task synchronization changes
----------------------------------------

[VAAPI](https://github.com/intel/libva): synchronization changed from vaSyncSurface to vaMapBuffer in
encoder, to change synchronization target from input surface to
bitstream - this will help to resolve:

1.  In scenario where single input shared with multiple encoders,
    vaSyncSurface will synchronize by latest one, so encoding result for
    all encoders depend on input and can bring latency problems.

2.  MFE will benefit as single kernel workload utilize all input and
    bound by biggest one, but PAK is independent and smaller one can
    provide result faster, which is not reachable when synchronization
    done by input surface.

Inter-session layer concept.
----------------------------

![ISL](./Multi-Frame-Encode(MFE)/MFE_architecture/ISLconcept.jpg)

Inter session(ISL) layer introduced as an object shared between
different encoders and accessed from \"VA layer\" encoder part. Major
feature in combination with MFE
[VAAPI](https://github.com/intel/libva) is
that single frame execution of VA layer not changed.  ISL introducing
capabilities for:

-   Collecting frames, e.g. buffer frames from different encoders to
    submit MFE workload.

-   Frame management, e.g. decision about what frames to combine
    together for better performance.

-   Thread/Time management, required to feet particular frame readiness
    within latency requirement.

### Frames Preparation

In MFE workload preparation step combines preparation and submission
step described in part 3 of ingle frame encoder
pipeline,
including [VAAPI](https://github.com/intel/libva) function calls, but real submission moved to ISL
exercising [MFE VAAPI](https://github.com/intel/libva/pull/112).
Preparation is done for each encoder involved into MFE pipeline
separately. So each encoder using it\'s own Encode VAContext prepare
buffers and call vaBeginPicture, vaRenderPicture and vaEndPicture
sequence, after that proceed into ISL layer.

### Frames Submission

Submission responsibility moved from VA layer to ISL in MFE pipeline and
performed by vaMFSubmit call.

### Frames Collection

Frames collection performed in ISL layer, this is the most functionally
complex part of MFE pipeline performing frames and threads management.
Below diagrams showing several scenarios of ISL behavior in different
situations.

#### Smooth buffering with number of sessions equal to number of frames allowed. 

Introduces case with 4 parallel streams running in MFE auto mode with
maximum 4 frames allowed for submission, the normal flow can be
described as following:

1.  Each Thread/Session/Stream after frame preparation in VA layer call
    ISL layer, taking control over it locking control mutex, ISL layer
    check if there are enough frames to submit, if not, current thread
    release control over ISL to other threads unlocking control mutex
    and wait for either timeout or submission condition resolved.

2.  Thread 4 submits frames to UMD and signal submission condition
    resolved to other threads waiting on condition.

3.  All threads go to synchronization stage performed separately at each
    encode VAContext.

###### Figure 7. Smooth Frame Buffering 

![buffering](./Multi-Frame-Encode(MFE)/MFE_architecture/framebuffering.jpg)

#### Timeout example. 

This example shows how particular encoding latency constrains achieved
in MFE architecture.\
Introduces case with 4 parallel streams running in MFE auto mode with
maximum 4 frames allowed for submission, flow can be described as
following:

1.  Session/thread/stream 1, 2 and 3 had submitted frames and wait for
    either submission or timeout

2.  Session/thread/stream 1 had reached specified timeout(for example 30
    fps stream has a requirement to achieve 33 ms sync-to-sync latency,
    so timeout set in range 1-33 ms depending on frame submission time)
    took control over ISL and submitted 3 frames.

3.  Session 4 frame has arrived late and go to next submission.

###### Figure 8. Frame buffering with reached timeout.

![timeout](./Multi-Frame-Encode(MFE)/MFE_architecture/buffering_timeout.jpg)
