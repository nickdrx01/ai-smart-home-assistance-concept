# Privacy and Safety Considerations

## 1. Privacy-first design

Indoor cameras can capture residents, visitors, private activities and sensitive household details. The system should not collect more information than the object-finding use case needs.

Proposed defaults:
- Process frames locally where practical.
- Prefer structured object events over retaining video.
- Avoid audio recording unless a separately justified feature requires it.
- Provide visible, understandable camera status and controls.
- Allow residents to pause cameras by room or schedule.
- Make retention periods configurable and short by default.
- Do not use household footage to train models without separate, informed permission.

## 2. Consent and household control

Before enabling a camera, explain:
- What the camera can see.
- Which processing occurs locally and which data may leave the home.
- What event data is stored.
- Who can access the data.
- How long records are retained.
- How to pause, delete or disable the system.

Visitors and other household members may also be recorded. The design needs a practical notice and consent process appropriate to the home and applicable law. This repository is not legal advice; jurisdiction-specific privacy obligations need professional review.

## 3. Data minimization

A proposed event schema:

| Field | Purpose |
|---|---|
| Object category | Identify the requested item type |
| Room/zone | Provide a coarse location |
| Observation timestamp | Communicate freshness |
| Confidence / quality | Support cautious response policy |
| Camera identifier | Trace the observation source |
| Optional evidence pointer | Only if explicitly justified and short-lived |

Avoid storing continuous video by default. If a temporary frame is needed for debugging or a user-authorized review, define its purpose, access, encryption and automatic deletion separately.

## 4. Local versus cloud processing

Local processing may reduce exposure of raw footage and continue selected tasks during an internet outage. Cloud processing may simplify management or provide scalable services, but sends data outside the home and introduces provider, region, cost and availability dependencies.

A hybrid design should send only the minimum required event data to cloud services. If a cloud image-analysis API is considered, document exactly which images leave the home and obtain appropriate consent.

## 5. Security controls to investigate

- Unique identity and credentials per device.
- TLS for network connections.
- Least-privilege access policies.
- Secure credential storage and rotation.
- Authentication and authorization for user queries.
- Network segmentation for cameras and edge devices.
- Signed updates and supported firmware.
- Encryption at rest for stored events.
- Audit logs for administrative access and deletion.
- Rate limits and abuse protection.
- Secure deletion and backup lifecycle policies.

AWS IoT documentation describes TLS and device credentials/policies. Using a cloud provider does not automatically make an application secure; the system owner must configure identities, permissions, storage and operations correctly.

## 6. Data retention and deletion

Define separate retention policies for:
- Raw frames (ideally transient, not retained).
- Object event records.
- Diagnostic logs.
- Backups and replicated records.
- User configuration and consent records.

Deletion must account for derived records and backups. The user should be able to understand what deletion means and when it takes effect.

## 7. Uncertain detection

The system should:
- Include observation time in every location response.
- Avoid claiming an object is currently present based only on an earlier frame.
- Use a freshness threshold and confidence/quality policy.
- Abstain when the view is obstructed or evidence conflicts.
- Report camera outage and uncovered rooms.
- Avoid inventing a location for an object that was not detected.

A model's numeric confidence score is not a calibrated probability that the answer is correct in the user's home. Thresholds require empirical evaluation.

## 8. Navigation safety

Obstacle detection and environmental awareness are secondary research areas. Fixed cameras may not cover the user's immediate path, may miss moving hazards, and may have blind spots or delays. An alert can be late, incorrect or absent.

Therefore:
- Never claim guaranteed collision avoidance or safe navigation.
- Do not instruct users to rely on the system instead of a cane, guide dog or mobility training.
- Do not make the system a sole source of emergency or hazard information.
- Keep any future alerts clearly supplementary and evaluate them with accessibility and mobility experts.

## 9. Operational failure

If a camera, network, edge computer, cloud API or voice service fails, the system should say what it cannot verify. A failure must not silently turn an old observation into a current location. A local mode may be possible, but its behavior must be explicitly tested.

## 10. Safety review checklist

- [ ] Residents understand camera coverage and data flows.
- [ ] Camera and cloud processing can be paused.
- [ ] Event retention and deletion are defined.
- [ ] Devices have unique credentials.
- [ ] Access is least-privilege.
- [ ] Responses state timestamps and uncertainty.
- [ ] Camera/network failures are communicated.
- [ ] No claim of guaranteed safe navigation is made.
- [ ] The concept is supplementary to established mobility aids.
