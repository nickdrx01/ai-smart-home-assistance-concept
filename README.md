# AI-Powered Smart Home Assistance for People Who Are Blind or Have Low Vision

> A research and engineering design study exploring whether existing indoor cameras and computer vision could help residents find everyday household objects through an accessible voice interface.

**Project stage:** Concept research and system design  
**Implementation status:** Documentation and proposed diagrams only. No working prototype, integrations, deployment, or user testing are claimed.

## 1. The idea

Imagine asking: **“Where is my water bottle?”**

A proposed system would search recent camera-derived observations and might answer: **“Your water bottle was last detected in the dining area about four minutes ago.”**

This is an example of the intended interaction, not a working feature. The answer would need to include when the object was observed and make clear that the object may have moved since then.

## 2. Problem being explored

Finding a familiar object at home can take time when it has been moved or is not where a resident expects it. Phone and wearable visual-assistance tools offer useful camera-based support, but often require the user to point or wear a camera.

This study explores another approach: using selected, compatible cameras already installed in a home to create limited records of where common objects were last observed. The goal is to provide a useful estimate—not exact coordinates or a guarantee that an object is still there.

## 3. Proposed concept

1. Selected indoor IP cameras provide visual input, if their models and protocols are compatible.
2. A local edge device samples frames and runs or coordinates computer-vision processing.
3. The system detects selected household objects and estimates a room or zone.
4. It creates a minimal event containing the object category, estimated zone, timestamp, confidence/quality and source camera.
5. When a resident asks about an object, a decision layer checks event freshness, confidence and conflicts.
6. A voice interface returns the last-observed estimate—or explains that there is not enough reliable information.

A hybrid edge–cloud architecture is being considered. Local processing is preferred where practical; optional cloud services could support selected event storage, APIs and device management. Continuous cloud video storage is not the default design.

## 4. Proposed architecture

![Proposed system architecture](diagrams/system-architecture.png)

[Open editable system architecture diagram](diagrams/system-architecture.drawio)

## 5. Proposed user workflow

![Proposed object-finding workflow](diagrams/workflow.png)

[Open editable workflow diagram](diagrams/workflow.drawio)

Both diagrams are conceptual. Camera compatibility, model performance, localization, cloud design and voice integration have not been validated.

## 6. Candidate technology areas

| Area | Candidate technologies | Current status |
|---|---|---|
| Camera input | Compatible IP cameras, RTSP, ONVIF | Exact models and support need verification |
| Computer vision | OpenCV, object-detection and tracking models | Alternatives to evaluate |
| Edge processing | Linux edge computer, AWS IoT Greengrass | Proposed options |
| Cloud services | AWS IoT Core, API Gateway, Lambda, DynamoDB, S3, IAM | Optional candidates; no services deployed |
| Object recognition | Local model or Amazon Rekognition APIs | Alternatives; neither selected nor tested |
| Voice interaction | Amazon Alexa or another accessible voice interface | Feasibility and developer requirements need review |

These are research candidates, not a final technology stack.

## 7. Key design principles

- **Last observed, not currently located:** every answer should include its observation time.
- **Uncertainty-aware:** stale, conflicting or low-quality evidence should lead to a cautious answer or no answer.
- **Privacy by design:** minimize collection; prefer structured events over retained video.
- **User control:** camera coverage, pause controls, access and retention need to be understandable.
- **Security:** use device identity, authentication, least privilege, secure communication and managed updates.
- **Safety first:** environmental alerts are secondary. This concept is not an autonomous navigation or collision-avoidance system and must not replace established mobility aids.

## 8. Repository contents

| Path | Purpose |
|---|---|
| `docs/problem-statement.md` | Context, target users, problem, scope and future evaluation criteria |
| `docs/product-requirements.md` | Proposed functional/non-functional requirements and example responses |
| `docs/technical-feasibility.md` | Proposed architecture, candidate services and feasibility questions |
| `docs/privacy-and-safety.md` | Consent, data minimization, security and safety considerations |
| `research/existing-solutions.md` | Related products and research landscape |
| `research/technical-challenges.md` | Engineering risks and open questions |
| `research/references.md` | Source register and claim-to-source map |
| `diagrams/` | PNG previews and editable draw.io source files |
| `ROADMAP.md` | Suggested next research and validation stages |
| `QUALITY-CHECK.md` | Documentation/artifact review and its limitations |

## 9. Current status and boundaries

**Prepared in this repository:** problem framing, proposed requirements, initial related-work review, technical feasibility discussion, privacy/safety analysis, reference register and conceptual diagrams.

**Not done:** software development, camera connection, object-detection implementation, Alexa integration, AWS deployment, model training, performance benchmarking, cost validation, accessibility evaluation or user testing.

The next steps are research and validation tasks. See [ROADMAP.md](ROADMAP.md).

## 10. Important limitations

- A camera may not see an object because of placement, occlusion, lighting or network failure.
- A detection does not prove that an object remains at that location.
- Room/zone estimates may be more realistic than exact coordinates.
- Similar objects may be confused, and multiple cameras may report conflicting observations.
- Camera and voice-assistant compatibility varies by model, firmware, region and supported interface.
- Obstacle alerts can be missed or incorrect. The concept does not guarantee safe navigation.

Any future evaluation should be consent-based and designed with people who are blind or have low vision, accessibility specialists and relevant safety experts.

## 11. Research approach

This is an initial design study, not a systematic literature review. The reference register distinguishes vendor documentation, product descriptions, standards and academic research. Proposed design choices are labelled as proposals; published results from other systems are not treated as validation of this concept. Recheck live documentation before implementation or academic submission.

## 12. License and contributions

No license has been selected. Until a license is added, do not assume that others have permission to reuse or redistribute the repository's contents. Suggestions and issue reports are welcome, especially when they identify assumptions that need evidence. Any future user research must follow an appropriate consent and ethics process.
