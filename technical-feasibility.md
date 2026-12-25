# Technical Feasibility Study

## 1. Summary

The concept is plausible as a research direction, but end-to-end feasibility is not established. Individual building blocks exist: IP-camera streaming standards, edge inference runtimes, image-label APIs, cloud IoT services and Alexa smart-home interfaces. The difficult work is integrating them into a reliable, privacy-conscious object-location service and validating it in real homes.

## 2. Proposed logical architecture

1. **Camera layer:** selected indoor IP cameras provide a stream or snapshots.
2. **Ingestion/adapter layer:** a local service connects to supported camera protocols and handles reconnects.
3. **Edge processing:** frames are sampled or processed according to a privacy and compute policy.
4. **Computer vision:** object detector returns candidate labels, confidence and image coordinates (for example, bounding boxes).
5. **Tracking and location estimation:** observations are associated across frames and mapped to a room, zone or known surface.
6. **Event store:** structured records retain object label, zone, timestamp, confidence, camera ID and optional short-lived evidence pointer.
7. **Query/backend layer:** resolves a voice request against event records and applies freshness/uncertainty rules.
8. **Voice interface:** a supported Alexa integration or another accessible voice channel communicates the answer.
9. **Cloud support:** selected services handle identity, event synchronization, backend APIs, device management and optional model lifecycle functions.

The architecture is logical. It does not represent a deployed topology or confirmed integration.

## 3. Computer vision and object detection

An object detector can identify classes such as bottle, cup, chair or book in an image. Some models also return bounding boxes and confidence scores. A label detector does not, by itself, know the room name, exact 3D position, object identity across time or whether an object is still present.

Candidate approaches:

- A local model running on an edge computer.
- A cloud image-analysis API for selected snapshots.
- A custom object detector if general-purpose classes are insufficient.

Amazon Rekognition `DetectLabels` accepts JPEG/PNG image input and returns labels and confidence information. This is useful evidence that image-label analysis is available as a service, but it does not establish continuous CCTV processing, room mapping or a complete object-tracking pipeline. See the official API documentation in `research/references.md`.

A model evaluation should examine precision/recall per object class, false positives, missed detections, lighting, occlusion and inference latency. Do not use a single generic “accuracy” number as a complete measure.

## 4. Object localization and room mapping

This is a major research challenge.

A bounding box in a 2D frame tells where an object appears in that frame. Mapping it to a household location requires additional information, such as:

- Camera-to-room configuration.
- Camera field of view and mounting position.
- Calibration and geometric assumptions.
- A room map or named zones.
- Association of image regions with surfaces such as “dining table.”
- Tracking logic to avoid treating repeated frames as unrelated sightings.

A first study should target coarse location labels: room or zone. Surface-level labels may be possible after camera calibration and room-specific configuration. Exact coordinates should not be promised.

A 360-degree camera may increase field of view, but does not remove occlusion, resolution, calibration or privacy problems. It is optional and needs a separate cost/benefit evaluation.

## 5. CCTV/IP camera compatibility

“IP camera” does not mean “compatible with every application.” Check each candidate camera for:

- Supported stream protocol and codec.
- RTSP access and authentication behavior.
- ONVIF profile and actual conformance.
- Resolution, frame rate and simultaneous-stream limits.
- Snapshot support, time synchronization and firmware.
- Vendor restrictions, local-network access and security update policy.

ONVIF Profile S is documented for basic IP video streaming and configuration. ONVIF states that Profile S is in a deprecation process, with the last date for product conformance submissions listed as 31 March 2027. This makes it important to review current ONVIF profiles and device lifecycle documentation rather than treating Profile S as a permanent universal recommendation.

Compatibility must be verified on the exact camera model and firmware. A camera's support for Alexa camera viewing is not proof that it can provide a stream to this proposed edge pipeline.

## 6. Alexa integration feasibility

Amazon's developer documentation describes several smart-home interfaces relevant to cameras and smart vision, including CameraStreamController, SmartVision.ObjectDetectionSensor and SmartVision.SnapshotProvider. The documented interfaces indicate possible integration paths, but do not prove that a generic custom skill can access arbitrary camera streams or that Alexa can run the project's object-recognition pipeline.

The project must decide which integration model is supported:

- Alexa as a voice front end that sends an intent/query to a separately hosted service.
- A smart-home add-on/device integration using supported interfaces.
- A different voice interface if Alexa's developer requirements, certification, account availability or capabilities do not fit.

Questions requiring investigation include supported developer program access, invocation model, account linking, backend endpoint requirements, certification, supported device types, privacy disclosures and whether the intended user query can be expressed through the available interface. Do not design around undocumented access to continuous video.

## 7. Edge processing

Local processing can reduce the amount of video sent to the cloud and may reduce network dependency for detection and event creation. It still requires sufficient compute, storage, cooling, updates and device security.

AWS IoT Greengrass documentation describes local compute and machine-learning inference on edge devices, including model/runtime/application components. This makes Greengrass a candidate for managing some edge workloads. It is not mandatory; a simpler local Linux service may be more appropriate for an early prototype.

Potential edge responsibilities:
- Connect to cameras.
- Sample frames and run local inference.
- Track observations and produce event records.
- Queue selected events during internet outages.
- Enforce local camera enable/disable configuration.

## 8. AWS cloud responsibilities

Candidate AWS services, subject to a cost and threat-model review:

| Service | Possible responsibility | Important caveat |
|---|---|---|
| AWS IoT Core | Authenticated device messaging | Device identity and least-privilege policies required |
| AWS IoT Greengrass | Edge runtime/component deployment | Adds operational complexity |
| API Gateway + Lambda | Backend query/API layer | Latency, authentication and cost must be measured |
| DynamoDB | Structured object event records | Retention/deletion and access design required |
| S3 | Optional encrypted model artifacts or explicitly approved evidence | Avoid default raw-video archival |
| IAM / Cognito | Service and user access controls | Correct identity boundaries are essential |
| CloudWatch | Operational logs/metrics | Logs must not accidentally contain sensitive images or data |

AWS IoT documentation describes TLS-protected traffic and device credentials/policies. The system owner remains responsible for device identities and permissions.

## 9. Hardware considerations

Potential components:
- Existing compatible IP camera(s).
- Optional 360-degree camera.
- Local edge computer with sufficient CPU/GPU/NPU resources for the chosen model.
- Router and reliable local network.
- Microphone/speaker or compatible voice assistant device.
- Optional UPS if continuity is important.

No hardware model is selected. A bill of materials cannot be credible until camera count, room coverage, resolution, frame rate, model size and local inference throughput are known.

## 10. Latency and cost

No defensible cost or response-time estimate is available yet. Costs depend on camera count, sampled frame rate, edge hardware, cloud API request volume, storage, network egress, retention and service region.

A future evaluation should measure:
- Frame sampling and inference time.
- End-to-end query response time.
- CPU/GPU/memory usage.
- Network use per camera.
- Event storage growth.
- Cloud requests and monthly cost under a defined usage scenario.

## 11. Feasibility conclusion

**Plausible components:** IP video ingestion, image-based object detection, local inference, structured event storage and a backend query layer.

**High-risk integration areas:** room/surface localization, camera coverage, robust tracking, privacy expectations, Alexa interaction design and real-world reliability.

**Recommended next research step:** create a small, consent-based lab study with one camera and a few static objects, compare room/zone estimates with ground truth, and test stale-event/abstention behavior before adding cloud or voice integrations. This is a recommendation for future work, not a claim that the study has been conducted.
