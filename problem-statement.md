# Problem Statement

## 1. Background

People who are blind or have low vision may use a combination of established mobility aids, accessible technology, environmental familiarity and assistance from other people to complete everyday activities. Finding a familiar object inside a home can still be inconvenient when the object has been moved or is not where the user expects it to be.

This study explores whether selected indoor cameras could provide useful, recent information about the last observed location of common household objects. It does not assume that cameras can see every part of a room or that computer vision can always identify an object correctly.

## 2. Target users

The initial target group is adults who are blind or have low vision and want optional assistance locating familiar household objects. The concept also has indirect stakeholders:

- Household members or caregivers who may help configure cameras and consent.
- Accessibility specialists and orientation-and-mobility professionals.
- People responsible for home networks, cameras and device security.

The needs of blind and low-vision people are not identical. Requirements should ultimately be co-designed with people with varied levels of vision, technology experience and living arrangements.

## 3. Existing difficulty

A user may need to search several rooms or surfaces to find an item that has been moved. Camera-based phone applications can describe a scene when the user points a camera at it, but this requires the user to position the device and capture the relevant view. Wearable visual assistants provide other approaches, but they require dedicated hardware and do not necessarily use fixed cameras already installed in a home.

The project investigates whether a home-based system can retain limited event information, such as “cup detected in kitchen at 18:20,” and answer a later question with an appropriately cautious response.

## 4. Core problem statement

**How might a privacy-conscious home system use compatible indoor cameras and computer vision to provide a visually impaired resident with a recent, understandable estimate of where a familiar household object was last detected, through an accessible voice interaction?**

## 5. Objectives

1. Explore an object-finding use case based on fixed indoor cameras.
2. Identify a feasible camera-to-edge processing pipeline.
3. Investigate room/zone-level localization rather than assuming exact coordinates.
4. Define how timestamp and confidence affect the response.
5. Evaluate Alexa as a possible voice interface without assuming direct continuous-video access.
6. Propose limited event storage and privacy-conscious data handling.
7. Identify risks that would need validation before any real-world use.

## 6. Scope

### In scope

- Common, user-selected household objects.
- Selected rooms with camera coverage.
- Last-observed location and observation time.
- Voice query and spoken response as a design goal.
- Edge/cloud responsibility split.
- Camera compatibility, privacy, security and failure analysis.
- Optional, clearly secondary environmental-awareness research.

### Out of scope

- Guaranteed exact object coordinates.
- Full autonomous indoor navigation.
- Collision avoidance or emergency response.
- Medical diagnosis or assessment of visual impairment.
- Continuous recording or indiscriminate cloud video storage as a default.
- Claims that every CCTV/IP camera or Alexa device is compatible.
- A claim that a prototype, integration or user trial exists.

## 7. Success criteria for a future study

These are proposed evaluation questions, not achieved results:

- Can representative users understand the meaning of “last detected”?
- Can the system correctly associate observations with a room or zone under defined conditions?
- How often does it return stale or incorrect locations?
- Does it clearly abstain when evidence is weak?
- Can users understand and control camera coverage and retention?
- Is the voice interaction accessible and understandable?
- Does the system remain useful during an internet outage for locally supported functions?

## 8. Key assumption

The central assumption is that fixed cameras can observe enough of the relevant object-placement areas to create useful location events. This must be tested in realistic homes. Camera placement, occlusion, household layout and privacy preferences may make coverage incomplete.
