# Research References

**Access date for web sources:** 14 December 2026.  
Product pages and cloud documentation may change. Verify current versions before implementation or academic submission.

## R1 — ONVIF Profile S

- **Title:** Profile S
- **Publisher:** ONVIF
- **Date:** Current page; accessed 14 December 2026.
- **URL:** https://www.onvif.org/profiles/profile-s/
- **Supports:** Basic IP video streaming and configuration; Profile S deprecation notice and conformance submission date.
- **Used in:** `technical-feasibility.md`, `existing-solutions.md`.

## R2 — Amazon Alexa Smart Home APIs

- **Title:** Smart Home APIs
- **Publisher:** Amazon Developer Documentation
- **Date:** Current documentation; accessed 14 December 2026.
- **URL:** https://developer.amazon.com/docs/alexaplus/device-apis/smart-home-general-apis
- **Supports:** Documented Alexa smart-home interfaces, including camera and smart-vision interfaces.
- **Used in:** `technical-feasibility.md`, `existing-solutions.md`.
- **Caveat:** Interface availability does not prove arbitrary camera access or continuous-stream processing by a custom application.

## R3 — Amazon Alexa Smart Home Security Add-ons

- **Title:** Understand Smart Home Security Add-ons
- **Publisher:** Amazon Developer Documentation
- **Date:** Page indicates last modified 20 October 2025; accessed 14 December 2026.
- **URL:** https://www.developer.amazon.com/docs/alexaplus/device-apis/overview-smart-home-security
- **Supports:** CameraStreamController, RTCSessionController and SmartVision interfaces described for security-device add-ons.
- **Used in:** `technical-feasibility.md`.

## R4 — AWS IoT Greengrass

- **Title:** Perform machine learning inference
- **Publisher:** Amazon Web Services
- **Date:** Current documentation; accessed 14 December 2026.
- **URL:** https://docs.aws.amazon.com/greengrass/v2/developerguide/perform-machine-learning-inference.html
- **Supports:** Local inference on edge devices using model, runtime and inference components.
- **Used in:** `technical-feasibility.md`.

## R5 — AWS IoT Greengrass API Reference

- **Title:** Welcome — AWS IoT Greengrass
- **Publisher:** Amazon Web Services
- **Date:** Documentation published 12 December 2026; accessed 14 December 2026.
- **URL:** https://docs.aws.amazon.com/greengrass/v2/APIReference/Welcome.html
- **Supports:** Greengrass capabilities for local compute, messaging, data management, synchronization and ML inference.
- **Used in:** `technical-feasibility.md`.

## R6 — Amazon Rekognition DetectLabels API

- **Title:** DetectLabels
- **Publisher:** Amazon Web Services
- **Date:** Current API reference; accessed 14 December 2026.
- **URL:** https://docs.aws.amazon.com/rekognition/latest/APIReference/API_DetectLabels.html
- **Supports:** Image input, returned labels and confidence values.
- **Used in:** `technical-feasibility.md`.
- **Caveat:** Image label detection does not provide room mapping, object permanence or a full video-tracking system.

## R7 — AWS IoT Security

- **Title:** AWS IoT security
- **Publisher:** Amazon Web Services
- **Date:** Current documentation; accessed 14 December 2026.
- **URL:** https://docs.aws.amazon.com/iot/latest/developerguide/iot-security.html
- **Supports:** Device credentials, TLS and policies; responsibility for device identity and permissions.
- **Used in:** `privacy-and-safety.md`, `technical-feasibility.md`.

## R8 — AWS IoT Security Best Practices

- **Title:** Security best practices in AWS IoT Core
- **Publisher:** Amazon Web Services
- **Date:** Current documentation; accessed 14 December 2026.
- **URL:** https://docs.aws.amazon.com/iot/latest/developerguide/security-best-practices.html
- **Supports:** Secure device connections and certificate verification concepts.
- **Used in:** `privacy-and-safety.md`.

## R9 — Microsoft Seeing AI

- **Title:** Seeing AI
- **Publisher:** Microsoft Corporation (Google Play listing)
- **Date:** Listing updated 7 May 2026; accessed 14 December 2026.
- **URL:** https://play.google.com/store/apps/details?id=com.microsoft.seeingai
- **Supports:** Publicly described app capabilities including reading, scene descriptions, products and other visual assistance.
- **Used in:** `existing-solutions.md`.
- **Caveat:** Store listings can vary by region and app version.

## R10 — Be My Eyes: Be My AI

- **Title:** Be My AI
- **Publisher:** Be My Eyes
- **Date:** Current product page; accessed 14 December 2026.
- **URL:** https://www.bemyeyes.com/bme-ai/
- **Supports:** Product description of AI-powered visual descriptions and access to human support.
- **Used in:** `existing-solutions.md`.

## R11 — Envision Glasses

- **Title:** What are Envision Glasses?
- **Publisher:** Envision
- **Date:** Updated 22 April 2025; accessed 14 December 2026.
- **URL:** https://support.letsenvision.com/hc/en-us/articles/7602816580369-What-are-Envision-Glasses
- **Supports:** Described features of Envision Glasses editions, including Find Objects in the Home Edition feature list.
- **Used in:** `existing-solutions.md`.

## R12 — OrCam MyEye

- **Title:** MyEye — Get OrCam
- **Publisher:** OrCam
- **Date:** Current product page; accessed 14 December 2026.
- **URL:** https://www.getorcam.com/services
- **Supports:** Manufacturer's description of wearable camera-based audio assistance and reading features.
- **Used in:** `existing-solutions.md`.
- **Caveat:** Manufacturer product claims are not independent performance evaluations.

## R13 — Indoor object detection research paper

- **Title:** A Real-Time Indoor Object Detection and Distance Estimation System for Visually Impaired Individuals
- **Authors:** Rebeca Estrada, Victor Ponce, Joel Maldonado and Isaac Vasco.
- **Publisher:** Procedia Computer Science / Elsevier.
- **Date:** 2025; Volume 265, pages 41–48.
- **DOI:** https://doi.org/10.1016/j.procs.2025.07.154
- **URL:** https://www.sciencedirect.com/science/article/pii/S1877050925022045
- **Supports:** A published research example of camera-based indoor object detection and distance estimation.
- **Used in:** `existing-solutions.md`.
- **Caveat:** Reported metrics apply to that paper's experimental setup and should not be generalized to this concept.

## R14 — WHO Assistive Technology

- **Title:** Assistive technology
- **Publisher:** World Health Organization
- **Date:** Current topic page; accessed 14 December 2026.
- **URL:** https://www.who.int/health-topics/assistive-technology
- **Supports:** General role of assistive products in functioning, independence and participation.
- **Used in:** `problem-statement.md`, `privacy-and-safety.md`.

## Claim-to-source map

| Claim | Reference(s) |
|---|---|
| ONVIF Profile S supports basic IP video streaming/configuration; deprecation is underway | R1 |
| Alexa documents camera and smart-vision interfaces | R2, R3 |
| Greengrass supports local ML inference | R4, R5 |
| Rekognition DetectLabels returns labels and confidence for images | R6 |
| AWS IoT uses credentials, policies and TLS | R7, R8 |
| Seeing AI describes visual content and supports multiple assistance tasks | R9 |
| Be My AI offers AI-powered visual descriptions | R10 |
| Envision lists object-finding among selected edition capabilities | R11 |
| OrCam describes wearable camera-based spoken visual assistance | R12 |
| Camera-based indoor object detection has been studied in published research | R13 |
| Assistive technology supports functioning and independence | R14 |

## Research limitations

This is an initial source set, not a systematic literature review. Product pages are vendor sources; technical documentation establishes documented interfaces, not successful integration of this proposed system. The next research pass should include peer-reviewed work on indoor localization, multi-camera tracking, accessibility co-design and privacy-preserving computer vision.
