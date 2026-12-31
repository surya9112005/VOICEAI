# VoiceAI — Voice-to-SOAP Medical Documentation Prototype

> **Specialty:** Speech-driven clinical documentation: **OpenAI Whisper ASR →
> medical entity & negation extraction → rule-based cardiac assessment → SOAP note
> generation → gTTS spoken reply**.

## What this repository is

A 36-cell Google Colab notebook (`VOICEAI.ipynb`) iterating on a voice-based
medical assistant. A patient/clinician speaks, Whisper transcribes the audio,
the code extracts clinically relevant terms, and a structured SOAP note is
drafted and read back aloud.

## Specialties & pipeline stages

1. **Automatic Speech Recognition** — OpenAI Whisper transcribes microphone
   input in Colab (GPU recommended).
2. **Entity extraction with iterative refinement** — later cells use canonical
   pattern dictionaries rather than naive substring matching:
   - **Symptoms:** chest pain, shortness of breath (`short of breath`,
     `breathlessness`, `difficulty breathing`), left arm pain, fever, cough,
     headache, abdominal pain, nausea, vomiting, dizziness, slurred speech
   - **Medications:** paracetamol, aspirin, ibuprofen, metformin, insulin
   - **Procedures:** ECG, MRI, CT scan, X-ray, blood test
   - **Specialists:** cardiologist, neurologist, pulmonologist, gastroenterologist
3. **Negation handling** — filters out `"no <symptom>"`, `"not <symptom>"`,
   `"denies <symptom>"`, `"without <symptom>"` so negated findings are not
   falsely reported in the subjective section.
4. **Rule-based risk heuristic** — chest pain + left arm pain → "possible acute
   coronary syndrome requiring urgent cardiac evaluation"; chest pain + shortness
   of breath → "possible cardiac involvement requiring further investigation";
   otherwise "General evaluation required."
5. **SOAP note generation** — Subjective (extracted symptoms), Objective (explicitly
   empty — no clinical data source), Assessment (heuristic), Plan (cardiologist
   referral + ECG).
6. **Text-to-Speech** — gTTS synthesizes the reply as audio output.

## Notebook structure

The 36 cells are **iterative drafts**: early cells use flat keyword lists, middle
cells introduce negation checks and hardcoded assessments, and the final cells
(cells 15–19) contain the most complete pattern-dictionary + negation + assessment
version. Run top-to-bottom, or jump to the last block for the refined pipeline.

## Running

Open `VOICEAI.ipynb` in Google Colab, enable GPU for Whisper, grant microphone
access, and run all cells. The notebook installs its own dependencies
(`whisper`, `gtts`, etc.) in the first cells.

## Limitations & medical disclaimer

- Keyword/pattern matching is brittle and not clinical-grade NLP.
- Assessment rules are hardcoded demo heuristics; "Objective" findings are always
  empty; there is no EHR or knowledge-graph integration despite the original
  project idea.
- **Educational prototype only** — not a medical device; never use for diagnosis,
  treatment, or real patient data.

## License

MIT — see [LICENSE](LICENSE).
