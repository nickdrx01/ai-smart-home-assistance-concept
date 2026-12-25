# Existing Solutions and Related Work

## 1. Purpose

This review identifies adjacent technologies. It does not claim that the proposed concept is original or that existing products lack all similar features. Product capabilities can change; consult the linked official product pages for current details.

## 2. Mobile visual-assistance applications

### Microsoft Seeing AI

Microsoft describes Seeing AI as an app that narrates the visual world, with features for reading text, describing scenes, identifying products and other visual tasks. Its common interaction model uses a phone camera and user-directed capture or exploration.

**Relevance:** demonstrates practical camera-based visual assistance on a mobile device.

**Difference explored here:** this concept investigates fixed household cameras and persistent, timestamped last-observed object events rather than requiring the user to point a phone at the scene each time.

### Be My Eyes — Be My AI

Be My Eyes describes Be My AI as an AI-powered visual-description feature within its app, with human assistance also available for more difficult situations.

**Relevance:** demonstrates conversational visual descriptions and a human-support pathway.

**Difference explored here:** the proposed study focuses on room-level object-location history generated from selected home cameras.

## 3. Wearable assistive technologies

### Envision Glasses

Envision's documentation lists visual-assistance features including text access, scene description and object-finding capabilities, depending on edition.

**Relevance:** wearable cameras can provide hands-free access to visual information.

**Difference explored here:** fixed-camera home coverage is the focus, not a wearable camera worn by the user.

### OrCam MyEye

OrCam describes MyEye as a wearable camera-based device that communicates visual information audibly, including reading and other visual-assistance functions.

**Relevance:** illustrates a dedicated wearable approach to converting visual information into audio.

**Difference explored here:** this concept investigates a home infrastructure approach and a history of selected object observations.

## 4. Smart-home and camera ecosystems

Smart-home camera platforms can expose live streams, snapshots, events or device-control interfaces. Amazon's developer documentation includes camera and smart-vision interfaces. These interfaces are not proof that any arbitrary camera can be connected to a custom object-location system.

ONVIF provides interoperability profiles for network video products, but conformance and supported features vary. Camera model, firmware, codec, authentication and stream access need checking.

## 5. Academic research

A 2025 paper titled *A Real-Time Indoor Object Detection and Distance Estimation System for Visually Impaired Individuals* describes a camera-based system using an ESP32 and YOLOv8, with a server-processing pipeline. It is relevant to indoor visual assistance and object/distance estimation. Its reported experimental results belong to that paper's setup and should not be generalized to this concept or treated as validation of this design.

## 6. Comparison

| Category | Example | General approach | Relevance / limitation for this concept |
|---|---|---|---|
| Mobile app | Seeing AI | Phone camera and AI descriptions | Useful visual assistance; usually user-directed camera use |
| Mobile app | Be My Eyes / Be My AI | User-provided visual input and conversational assistance | Strong adjacent capability; not the same fixed-camera event-history design |
| Wearable | Envision Glasses | Wearable camera and audio feedback | Hands-free visual assistance; separate hardware |
| Wearable | OrCam MyEye | Wearable optical sensor and spoken feedback | Demonstrates audio-first visual assistance; separate hardware |
| Smart-home camera | Alexa-compatible camera ecosystem | Camera streams/events and smart-home interfaces | Integration capabilities depend on device and supported API |
| Research prototype | Estrada et al. (2025) | Camera-based object detection and distance estimation | Relevant research; not evidence that room-level last-seen service is solved |

## 7. Design gap explored

The design question is whether a privacy-conscious home system can combine:
- selected fixed-camera coverage,
- event-based object observations,
- room/zone-level location estimates,
- explicit timestamps and uncertainty,
- and an accessible voice query.

This is a research question, not a claim of market uniqueness. A fuller competitive review would require hands-on product evaluation, user interviews and a search of additional academic and commercial systems.

## 8. References

See [`references.md`](references.md) for source details and access dates.
