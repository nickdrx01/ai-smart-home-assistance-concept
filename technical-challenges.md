# Technical Challenges and Open Questions

| Challenge | Why it matters | Possible investigation |
|---|---|---|
| Camera blind spots | An object may be outside the field of view or hidden behind another item. | Coverage maps; identify unsupported zones; communicate gaps. |
| Detection errors | Similar-looking objects and clutter can produce false or missed detections. | Evaluate per-class precision/recall on consented representative scenes. |
| Location accuracy | A 2D bounding box does not identify a physical surface or room by itself. | Camera calibration, room zones and annotated test layouts. |
| Lighting | Low light, glare and shadows affect image quality. | Test across day/night and lighting conditions. |
| Moving objects | An item can be moved after the last observation. | Timestamp every event; define freshness rules; abstain when stale. |
| Camera compatibility | Vendors differ in protocols, codecs, authentication and firmware. | Build a camera compatibility matrix for exact models. |
| Internet outage | Cloud-dependent components may become unavailable. | Define local-only behavior and event queueing. |
| Processing latency | Multi-camera inference may exceed edge hardware capacity. | Benchmark sampling rate, model size, CPU/GPU and end-to-end delay. |
| Privacy | Cameras capture more than the target object. | Local inference, minimization, masking, retention controls and consent. |
| Cost and scalability | More cameras increase compute, network and maintenance needs. | Measure a fixed test scenario and calculate total cost of ownership. |
| False obstacle warnings | Missing or incorrect alerts could create unsafe reliance. | Keep secondary; expert-led evaluation; never promise navigation safety. |
| Clock synchronization | Incorrect timestamps make “last seen” answers misleading. | Synchronize clocks and detect clock drift. |
| Object identity | Two similar bottles may be confused. | Ask clarifying questions; explore user-defined descriptors without face recognition. |
| Multi-camera event conflict | Cameras may report different or overlapping locations. | Event ordering, source quality and conflict/abstention policy. |
| Cybersecurity | Compromised cameras or credentials expose private spaces. | Threat model, network isolation, patching, least privilege and audit. |

## Highest-risk assumptions

1. **Coverage assumption:** existing cameras can see enough relevant surfaces.
2. **Localization assumption:** the system can map a detection to a useful room or named zone.
3. **Persistence assumption:** event history remains useful even though objects move.
4. **Integration assumption:** the desired Alexa voice flow can be built using supported developer interfaces.
5. **Privacy assumption:** residents accept the camera placement and event processing after understanding the data flow.

## Recommended investigation order

1. Define a small object list and one-room test layout.
2. Inspect exact camera stream and interoperability support.
3. Establish camera-to-zone mapping.
4. Evaluate object detection under different lighting and occlusion.
5. Measure stale and conflicting event behavior.
6. Test an accessible query/response prototype using a simple local interface.
7. Investigate Alexa only after the backend query contract is clear.
8. Add cloud services only where they provide a defined benefit.
9. Conduct privacy and accessibility review before any household deployment.

No test in this list is represented as completed.
