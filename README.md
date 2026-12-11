# Restaurant Voice AI — Conversational Phone Ordering System

A conversational AI system designed to handle restaurant phone orders through natural, multi-turn conversations, combining large language model inference with deterministic order processing.

## Project Overview

**Role:** Founder & Software Engineer

**Status:** Functional prototype

The system was developed to address the complexity of automated restaurant phone ordering, including conversational speech, menu constraints, customer corrections and multi-item orders.

Rather than relying exclusively on a language model to manage orders, the system combines LLM-based language understanding with deterministic validation and structured order state management.

## Engineering Highlights

- Developed an end-to-end conversational AI system integrated with telephone calls through Telnyx.
- Achieved approximately 1.5-second response latency from the end of customer speech to the beginning of the spoken response.
- Deployed a containerized inference stack on RunPod using 24 GB of GPU memory.
- Served a quantized Qwen 14B language model through SGLang.
- Implemented a hybrid LLM and deterministic order processing architecture.
- Developed over 150 automated test cases covering conversational ordering and complex order modifications.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application and processing logic |
| FastAPI | Backend API development |
| Uvicorn | ASGI application server |
| Telnyx | Telephone call integration |
| faster-whisper | Speech-to-text transcription |
| Qwen 14B | Language understanding and intent extraction |
| SGLang | Language model inference serving |
| Kokoro TTS | Text-to-speech synthesis |
| RunPod | GPU-hosted inference infrastructure |
| Git | Version control |

## Core Functionality

### Conversational Ordering

Processes natural-language customer requests through telephone calls, supporting multiple items, modifiers and multi-turn conversations.

### Intent Routing and Clause Segmentation

Identifies conversational intent and separates complex ordering requests into smaller processing units.

### Deterministic Order Processing

Validates extracted ordering actions against menu constraints and maintains structured order state throughout the conversation.

### Context and Corrections

Supports customer self-corrections, order modifications, contextual references and conversational speech patterns.

### Speech Processing

Combines automated speech recognition, language model inference and speech synthesis to enable spoken interactions over the telephone.

## Architectural Approach

The system separates probabilistic language understanding from deterministic business logic.

The language model interprets customer requests and extracts relevant ordering actions. Deterministic processing validates those actions against menu constraints before updating the order state.

This architecture reduces reliance on unrestricted language model outputs and improves the testability of ordering behavior.

## System Architecture

```mermaid
flowchart TD
    U["Restaurant Customer"]
    TEL["Telnyx — Telephone Integration"]

    subgraph GPU["RunPod — 24 GB GPU"]
        STT["faster-whisper — Speech Recognition"]
        LLM["Qwen 14B — SGLang Inference"]
        TTS["Kokoro — Speech Synthesis"]
    end

    subgraph Backend["Python / FastAPI"]
        ROUTE["Intent Routing"]
        SEG["Clause Segmentation"]
        EXT["Ordering Action Extraction"]
        VAL["Deterministic Menu Validation"]
        STATE["Order State Management"]
        RESP["Response Generation"]
    end

    U -->|Speech| TEL
    TEL --> STT
    STT --> ROUTE
    ROUTE <--> LLM
    ROUTE --> SEG
    SEG --> EXT
    EXT <--> LLM
    EXT --> VAL
    VAL <--> STATE
    VAL --> RESP
    RESP --> TTS
    TTS --> TEL
    TEL -->|Spoken Response| U

    classDef user fill:#172554,stroke:#60a5fa,color:#ffffff
    classDef inference fill:#312e81,stroke:#818cf8,color:#ffffff
    classDef backend fill:#1e293b,stroke:#64748b,color:#ffffff
    classDef deterministic fill:#064e3b,stroke:#34d399,color:#ffffff

    class U,TEL user
    class STT,LLM,TTS inference
    class ROUTE,SEG,EXT,RESP backend
    class VAL,STATE deterministic
```

## Performance and Testing

| Metric | Result |
|---|---|
| Response latency | Approximately 1.5 seconds |
| Automated test cases | 150+ |
| GPU memory | 24 GB |
| Language model | Quantized Qwen 14B |

Automated testing covers individual ordering requests, multi-turn conversations, complex modifications and final order correctness.

## Audio Demonstrations

The following recordings demonstrate actual telephone interactions with the implemented system.

| Demonstration | Recording |
|---|---|
| Phone ordering demonstration 1 | [Listen to Recording](https://drive.google.com/file/d/1LPI-N__s841rwYGQoXiLVMSftAkI0TyT/view?usp=sharing) |
| Phone ordering demonstration 2 | [Listen to Recording](https://drive.google.com/file/d/17CrdOihm5blYTtE73155mS3Lyv0F9UuH/view?usp=sharing) |
| Phone ordering demonstration 3 | [Listen to Recording](https://drive.google.com/file/d/1v57LyqC0imUVOgSA1KqNFwyo3r4tPNhi/view?usp=sharing) |

## Project Status

The system was developed as a functional prototype demonstrating conversational restaurant phone ordering and GPU-hosted AI inference.

## Source Code Availability

This repository serves as a public technical showcase of the system's architecture, engineering decisions and demonstrated functionality.

The original application source code remains private.

## Author

Dominic Savaglio — Founder & Software Engineer

[LinkedIn](https://www.linkedin.com/in/dominic-savaglio-2704aa1a9/) | [Portfolio](https://dsavaglio01.github.io/)
