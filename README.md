# Auralis Lab

Voice-Based Interview Simulator

## Overview

Auralis Lab is a real-time interview practice system that conducts spoken interviews through an AI-driven conversational flow. It listens to user responses, processes them, and generates context-aware follow-up questions.

The goal is to simulate a realistic interview environment without relying on scripted inputs or manual evaluation.

---

## Features

* Real-time voice interaction
* Context-aware question generation
* Continuous interview flow
* Speech-to-text and reasoning in a single pipeline
* Avatar-based interviewer output

---

## Tech Stack

* Gemini Live API (speech processing and reasoning)
* HeyGen (avatar rendering)
* ElevenLabs (text-to-speech)
* Node.js with Express (backend)
* PostgreSQL (database)
* Supabase (storage)

---

## System Flow

1. User speaks into the microphone
2. Audio is streamed to the backend
3. Gemini processes input:

   * Transcribes speech
   * Interprets response
   * Generates next question
4. Backend sends response to avatar system
5. Avatar delivers the next question
6. Loop continues

---

## Architecture

Client (browser)
→ Audio stream
→ Express server
→ Gemini Live API
→ Response generation
→ Avatar + voice output

---

## Setup

### Clone repository

```bash
git clone https://github.com/your-username/auralis-lab.git
cd auralis-lab
```

### Install dependencies

```bash
pnpm install
```

### Environment variables

Create a `.env` file:

```env
GEMINI_API_KEY=
HEYGEN_API_KEY=
ELEVENLABS_API_KEY=
SUPABASE_URL=
SUPABASE_KEY=
DATABASE_URL=
```

### Run

```bash
pnpm run dev
```

---

## Limitations

* Accuracy depends on audio quality and network stability
* Limited control over transcription due to unified API pipeline
* Real-time interruptions may affect flow

---

## Future Work

* Structured evaluation metrics
* Session recording and playback
* Domain-specific interview modes
* Improved latency handling

---

## License

MIT License

---

## Naming

“Auralis” is derived from “aural,” referring to sound and hearing. The name reflects the system’s focus on voice-based interaction and analysis.
