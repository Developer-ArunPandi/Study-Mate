# StudyMate - PDF Analyzer (Streamlit + IBM watsonx)

StudyMate is a Streamlit-based PDF analysis app that helps you understand long documents faster.
It combines text extraction, AI summarization, question answering, keyword analytics, entity extraction,
translation, text-to-speech, and PDF report export in one interface.

## What It Does

- Upload and extract text from PDF files.
- Search extracted content with inline highlights.
- Generate concise document summaries using IBM watsonx.
- Ask questions about document content (text input + optional voice input).
- Extract named entities grouped by type.
- Show top keywords, frequency bar chart, and word cloud.
- Translate selected text across supported languages.
- Convert selected text (or translated text) to speech and download MP3.
- Export summary and Q&A history as a downloadable PDF report.

## Tech Stack

- Python
- Streamlit (UI)
- IBM watsonx text generation API
- PyPDF2 (PDF parsing)
- googletrans + gTTS (translation + speech)
- matplotlib + wordcloud (visualizations)
- reportlab (PDF report generation)
- Optional: streamlit-mic-recorder + SpeechRecognition + ffmpeg (voice question input)

## Project Structure

```text
StudyMate/
|- streamlit_app.py       # Main app
|- requirements.txt       # Python dependencies
|- .env                   # Environment variables (local only)
|- README.md
```

## Prerequisites

- Python 3.9+
- pip
- IBM Cloud account with watsonx project access
- (Optional for voice input) ffmpeg installed and available in PATH

## Setup

1. Create and activate a virtual environment:

```bash
python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Configure environment variables in `.env`:

```env
API_KEY=your_ibm_cloud_api_key
PROJECT_ID=your_watsonx_project_id
URL=https://eu-de.ml.cloud.ibm.com
MODEL_ID=ibm/granite-3-3-8b-instruct
```

4. Start the app:

```bash
streamlit run streamlit_app.py
```

## How To Use

1. Upload a PDF file.
2. Review extracted text and optionally search within it.
3. Use tabs for specific tasks:
- Summary: Generate bullet-point summary with watsonx.
- Q&A: Ask questions about the uploaded document; optionally use voice recording.
- Keywords: View top terms, bar chart, and word cloud.
- Entities: Extract grouped named entities using watsonx.
- Export: Generate and download a PDF report with summary and Q&A history.
4. Use Read Aloud & Translate section to translate selected text and generate MP3 audio.

## Supported Languages (Translation and TTS)

- English
- Hindi
- French
- German
- Spanish

## Environment Variables

- API_KEY: IBM Cloud API key used to get IAM token.
- PROJECT_ID: watsonx project identifier.
- URL: watsonx base URL (default `https://eu-de.ml.cloud.ibm.com`).
- MODEL_ID: foundation model ID (default `ibm/granite-3-3-8b-instruct`).

## Notes and Limitations

- PDF quality matters: scanned/image-only PDFs may extract limited text.
- Q&A and summary quality depends on extracted text quality and selected model.
- Voice input requires optional dependencies and ffmpeg.
- `googletrans` may occasionally fail due to upstream service changes.

## Troubleshooting

- Missing env var error in sidebar:
	Ensure all required keys are present in `.env`.

- watsonx authentication or generation errors:
	Confirm API key, project ID, URL, and model ID are valid for your IBM account/region.

- Voice recording/transcription not working:
	Install optional dependencies from `requirements.txt` and ensure ffmpeg is installed.

- Charts or word cloud not rendering:
	Reinstall plotting dependencies:

```bash
pip install --upgrade matplotlib wordcloud
```

## Security

- Do not commit `.env` to version control.
- If any credential is accidentally exposed, rotate it immediately in IBM Cloud.

## Future Improvements

- Add OCR for scanned PDFs.
- Add chunked retrieval for better long-document Q&A.
- Add citation/highlight mapping from answers to source text spans.
- Add unit tests and modular service layers for easier maintenance.
