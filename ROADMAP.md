# Research and Validation Roadmap

**Status:** Proposed future work. None of the stages below are represented as completed.

The roadmap deliberately starts with a small, controlled investigation before adding cloud services or a voice-assistant integration.

## Stage 1 — Strengthen the problem definition

- [ ] Review the problem statement with people who are blind or have low vision.
- [ ] Identify the most useful object categories and room/zone descriptions.
- [ ] Understand camera privacy concerns, household consent and user control expectations.
- [ ] Refine requirements based on feedback; do not assume one experience fits every user.

**Output:** reviewed problem statement and prioritized requirements.

## Stage 2 — Validate the camera and location assumptions

- [ ] Select one camera model for a controlled lab evaluation.
- [ ] Verify its documented stream/protocol support and security configuration.
- [ ] Define one small room layout with known camera coverage zones.
- [ ] Identify a consent-based way to create ground-truth observations.
- [ ] Document blind spots and conditions where the system must abstain.

**Output:** camera compatibility notes and a room/zone mapping proposal.

## Stage 3 — Evaluate object detection and event quality

- [ ] Select a small set of everyday objects.
- [ ] Compare candidate detection approaches using an appropriate, consented dataset.
- [ ] Evaluate lighting, occlusion, clutter and visually similar objects.
- [ ] Define how confidence, timestamp freshness and conflicting detections affect responses.
- [ ] Record false detections and missed detections rather than reporting only successful examples.

**Output:** documented evaluation method and measured results, if testing is conducted.

## Stage 4 — Define a minimal prototype boundary

- [ ] Specify an event schema and data-retention policy.
- [ ] Design a local query/response interface before committing to Alexa.
- [ ] Define offline behavior and clear failure messages.
- [ ] Create a threat model for cameras, edge device, user accounts and event storage.
- [ ] Estimate hardware and cloud cost only after the test scenario is defined.

**Output:** prototype specification, threat model and scoped cost estimate.

## Stage 5 — Review accessibility and safety

- [ ] Review interaction wording and setup flow with intended users.
- [ ] Check that answers distinguish last-observed from current location.
- [ ] Ensure uncertainty and camera outages are communicated clearly.
- [ ] Keep navigation and obstacle alerts outside the initial core prototype.
- [ ] Obtain appropriate expert review before any real-home trial.

**Output:** accessibility/safety review and revised requirements.

## Decision gate

Do not proceed to a wider deployment just because object detection works in a controlled example. The concept should only advance when camera coverage, location quality, privacy expectations, response uncertainty and user value have been evaluated in the intended context.
