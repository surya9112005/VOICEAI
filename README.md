# VoiceAI — Voice-to-SOAP Medical Notes Prototype

A Google Colab notebook exploring an **AI medical voice assistant**: speech to
text, entity extraction from clinical conversation, and automated SOAP note
drafting, with an optional text-to-speech reply.

## Pipeline (`VOICEAI.ipynb`)

1. **Speech recognition** — OpenAI Whisper transcribes patient/clinician audio
   (microphone input in Colab).
2. **Keyword & negation extraction** — detects symptoms (chest pain, shortness of
   breath, fever, cough, …), medications, procedures and specialists. Iterative
   cells refine this from simple substring matching to pattern dictionaries with
   negation handling (`"no fever"`, `"denies chest pain"`).
3. **Rule-based assessment** — flags possible acute coronary syndrome when
   symptom combinations (e.g. chest pain + left arm pain) are present.
4. **SOAP note generation** — assembles Subjective / Objective / Assessment / Plan
   sections from the extracted findings.
5. **Voice output** — Google Text-to-Speech (gTTS) reads the response aloud.

## Running

Open `VOICEAI.ipynb` in Google Colab (GPU recommended for Whisper) and run the
cells top to bottom; grant microphone access when prompted. The notebook
installs its own dependencies (`whisper`, `gtts`, etc.) in the first cells.

## Limitations & disclaimer

- Rule-based keyword matching is fragile and is not clinical-grade NLP.
- Assessment logic is a hardcoded demo heuristic; "Objective" findings are always
  empty because no clinical data source is connected.
- **Educational prototype only** — not for diagnosis, treatment, or real patient data.

## License

MIT — see [LICENSE](LICENSE).
