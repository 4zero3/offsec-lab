# KEVIN

[← Projects](README.md) · [Portfolio](../../README.md)

**Multimodal AI companion · Smart-home integration · Spatial awareness**

KEVIN explores what happens when an AI assistant gains context beyond conversation. The goal is a locally hosted, context-aware companion that combines voice interaction, environmental awareness, memory and smart-home coordination.

Rather than treating the assistant as a chatbot, I approach it as an integrated software system that must interpret its environment responsibly and communicate uncertainty.

## Technical foundation

| Component | Role | Development status |
| --- | --- | --- |
| Home Assistant | Smart-home integration and event context | Existing foundation |
| Docker Compose | Containerized service deployment | Existing foundation |
| Whisper | Speech recognition | Voice prototype |
| Gemini | Conversational intelligence | Voice prototype integration |
| Piper | Speech synthesis | Voice prototype |
| RuView & ESPectre | Wi-Fi-based presence and motion sensing research | Evaluation / planned integration |
| Additional sensors and LiDAR | Multimodal environmental awareness | Research / planned |

The earlier voice prototype demonstrated the speech pipeline; responsiveness and reliable end-to-end integration remain development priorities. Spatial sensing accuracy and sensor fusion are not yet established results.

## Engineering challenge

The interesting problem is not simply adding more sensors. It is interpreting multiple independent observations, maintaining useful context, recognizing uncertainty and keeping the user's control over the system.

## Development priorities

- Modular voice interaction and service integration
- Context-aware assistance and conversational continuity
- Presence and environmental sensing in approved, controlled spaces
- Reliable sensor fusion and uncertainty handling
- Privacy-conscious design and user control

KEVIN brings together application engineering, containerized infrastructure, AI integration and experimental sensing in a single companion concept.

> **Project status:** Active development. This overview distinguishes existing foundations from research objectives. Private household data, personal tracking information and implementation details are not published.
