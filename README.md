# Real-Time Speech-to-Text Comparison

This project demonstrates real-time speech-to-text transcription using three popular models: **OpenAI Whisper (Transformers)**, **Faster-Whisper**, and **Wav2Vec2**. It captures live audio from a microphone and transcribes it on the fly.

---

## Features
- Real-time microphone input transcription
- Comparison of three speech-to-text models:
  - **OpenAI Whisper (Transformers)**
  - **Faster-Whisper**
  - **Wav2Vec2 (facebook/wav2vec2-base-960h)**
- Chunked audio processing for continuous streaming
- Easy to switch models

---

## Results
- OpenAI Whisper gave the most accurate and coherent real-time transcription, handling live audio reliably. Faster-Whisper was faster with lower latency but slightly less accurate in chunked streaming. Wav2Vec2 performed poorly on live audio.
