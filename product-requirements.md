# Product Requirements

**Document status:** Proposed requirements for an early-stage concept. These are not implemented or tested.

## 1. Actors

- **Resident:** asks for an object's last known location and controls preferences.
- **Administrator / household helper:** may configure cameras and system settings with the resident's informed consent.
- **System:** processes permitted camera observations, maintains event records and responds to queries.

## 2. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system should accept a voice query for a supported household object. | Must |
| FR-02 | The system should search recent object-observation events for the requested object. | Must |
| FR-03 | An event should include object label, room/zone, timestamp, confidence and source camera identifier. | Must |
| FR-04 | The system should report the observation time with the location estimate. | Must |
| FR-05 | The system should distinguish a recent observation from a stale observation using a configurable freshness policy. | Must |
| FR-06 | The system should abstain or ask a clarification when no sufficiently reliable observation exists. | Must |
| FR-07 | The system should communicate that a location is a last-observed estimate, not a guarantee of current location. | Must |
| FR-08 | An authorized user should be able to enable or disable selected cameras or zones. | Must |
| FR-09 | An authorized user should be able to delete stored event records. | Must |
| FR-10 | The system should support a local operating mode for functions that do not require cloud access, if the chosen hardware permits it. | Should |
| FR-11 | The system may provide optional environmental-awareness alerts as a separate, secondary feature. | Could |
| FR-12 | The system may support user-defined object labels after a feasibility and privacy review. | Could |

## 3. Non-functional requirements

- **Accessibility:** Voice prompts and responses should be concise, understandable and compatible with accessible setup flows.
- **Privacy:** Collect the minimum information needed; raw video should not be retained by default.
- **Security:** Authenticate devices and users, encrypt network communication, apply least privilege and support credential rotation.
- **Reliability:** Fail clearly when a camera, edge service, backend or network is unavailable.
- **Transparency:** Every location answer should communicate observation age and uncertainty.
- **Performance:** Define response-time targets only after selecting hardware, model and network conditions and measuring them.
- **Maintainability:** Camera adapters, vision models, storage and voice integration should be replaceable components.
- **Interoperability:** Camera support must be established through documented protocols and per-model testing, not assumed from a generic “IP camera” label.
- **Data lifecycle:** Provide configurable retention and deletion behavior for event records and any temporary images.

## 4. User interaction examples

### Example A — recent observation

User: “Where is my water bottle?”

Proposed response: “Your water bottle was last detected in the dining area about four minutes ago.”

This is illustrative only. It assumes a sufficiently recent event with a reliable room association.

### Example B — stale observation

User: “Where are my keys?”

Proposed response: “I last detected your keys in the bedroom yesterday evening. They may have moved since then.”

### Example C — weak evidence

User: “Where is my wallet?”

Proposed response: “I don't have a reliable recent location for your wallet.”

### Example D — camera unavailable

User: “Where is my book?”

Proposed response: “The living-room camera is currently unavailable, so I cannot check that area.”

### Example E — multiple possible matches

User: “Where is my bottle?”

Proposed response: “I found more than one possible bottle. Do you mean your water bottle?”

## 5. Expected system behavior

1. Receive and interpret the object query.
2. Normalize the requested object name to supported categories or user-defined labels.
3. Retrieve candidate events from authorized rooms/cameras.
4. Rank candidates using recency, confidence and location quality.
5. Apply freshness and confidence policies.
6. Respond with location, timestamp and uncertainty, or abstain.
7. Record only necessary operational metadata.

A high model confidence score alone must not be treated as proof that the object remains at that location.

## 6. Failure and uncertainty handling

- No matching event: state that no recent reliable observation is available.
- Old event: state the age explicitly; do not describe it as current.
- Conflicting camera events: explain ambiguity or ask a question.
- Camera outage: identify the affected coverage area where possible.
- Low light / occlusion: avoid confident claims.
- Network outage: use locally available event records if supported; otherwise report the limitation.
- Unknown object: ask the user to clarify or explain that the object category is unsupported.
- Clock mismatch: avoid precise “minutes ago” wording until timestamps are synchronized.

## 7. Proposed acceptance tests for a future prototype

These are test ideas, not test results:

- Query an object with a recent, unambiguous event.
- Query an object whose latest event is older than the freshness threshold.
- Query an object never observed.
- Create two conflicting location events.
- Disconnect one camera.
- Disconnect internet while edge processing remains available.
- Remove permission for a camera or user.
- Delete an event and verify it is no longer returned.
- Confirm that all responses distinguish last-observed location from guaranteed current location.
