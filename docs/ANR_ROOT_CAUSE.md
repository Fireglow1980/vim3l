# ANR root-cause record

## Evidence base

- 13 ANR traces collected from 2026-11-22, approximately one per minute between 20:53 and 21:06.
- The recurring deadlock stack pattern was identified in all 13 traces.
- Full stack analysis was performed on two representative traces (PID 4727 and PID 3353); remaining traces were pattern-checked.
- System_server PIDs observed across generations: 4727, 6158, 7558, 3353, 3339, and 3354.
- PID 3353 was associated with five ANR reports.
- Separate audio HAL dumptrace files are not themselves evidence of the system_server ANR cause.

The firmware actually installed during the November 22 trace window has not been conclusively identified.

## BackgroundThread side

Observed call chain:

CertificateMonitor receiver/update work
→ CertificateMonitor.updateInstalledCertificates()
→ CertificateMonitor.getInstalledCaCertificates()
→ DevicePolicyManagerService$Injector.keyChainBindAsUser()
→ KeyChain.bindAsUser()
→ LinkedBlockingQueue.take()

The queue wait has no timeout in the examined Android 9 implementation.

## Main-thread side

The system-server main thread is observed waiting in:

GnssGeofenceProvider.runOnHandlerThread()
→ FutureTask.get()

It waits for work scheduled on the shared BackgroundThread.

## Callback delivery and deadlock

The examined Android 9 four-argument Context.bindServiceAsUser() implementation routes ServiceConnection callbacks to the main-thread handler (mMainThread.getHandler()).

Therefore:
- BackgroundThread waits for the KeyChain connection callback on main.
- Main waits for a task on BackgroundThread.

This is the mutual wait cycle supported by the traces and source-path analysis.

## Interpretation and rejected overclaims

The recurring evidence supports a mutual deadlock involving CertificateMonitor, KeyChain.bindAsUser(), and the system-server main/BackgroundThread interaction.

GNSS/geofence is part of the observed cycle, but it is not established as the independent root cause. The evidence does not justify blaming the GNSS HAL.

Earlier KeyChain process-kill messages (adj 900 / empty #1) do not prove that KeyChainService crashed or caused the deadlock. A later oatdump review reported a normal Android 9 KeyChainService / IKeyChainService.Stub implementation.

Do not claim all 13 trace files are byte-identical. The recurring stack pattern was found in 13/13; two representative full stacks were deeply checked.

## Source-level mitigation discussed

Stage72 reviewed moving CertificateMonitor receiver/update work to a dedicated HandlerThread instead of the shared BackgroundThread. The intent is to prevent a KeyChain wait from occupying the BackgroundThread needed by the GNSS task.

The unified patch apply-test against the supplied original DevicePolicyManagerService.java copy passed. This is not a platform build, runtime test, or proof of exact source identity with installed firmware. Stage72 did not declare the patch build-ready.

Further review remains necessary for lifecycle, receiver registration/unregistration, handler ownership, lock interactions, and error/timeout behavior. KeyChain.bindAsUser() itself retains an unbounded queue wait in the examined source.

## Confidence

- Mutual-wait mechanism: CONFIRMED against collected traces and examined Android 9 source path.
- Exact framework source revision used to produce V251211: PROBABLE / HIGH, not confirmed.
- Firmware installed during November 22 ANRs: UNKNOWN.
- GNSS HAL as independent root cause: NOT ESTABLISHED.
- KeyChainService crash as cause: NOT ESTABLISHED.
