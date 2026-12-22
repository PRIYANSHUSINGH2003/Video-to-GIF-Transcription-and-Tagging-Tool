# Video-to-GIF, Transcription & Tagging Tool

A Python project for processing videos into GIFs and adding supporting media features. The repository contains a large Streamlit frontend, video/audio-processing utilities and a separate FastAPI backend scaffold.

## Current project structure

```text
backend/
  app.py
  auth.py
  models.py
  db.py
  giphy_api.py
  tenor_api.py
  stripe_integration.py
frontend/
  main.py
  streamlit_app.py
  styles.css
requirements.txt
```

## Frontend capabilities represented in the code

- Load local videos and YouTube links
- Convert and trim video clips
- Generate GIFs and stickers
- Resize/compress media
- Add text and image watermarks
- Extract audio and transcribe it with timestamps
- Generate captions and tags with AI providers
- Upload GIFs to supported services such as Tenor/GIPHY
- Connect optional Google Photos and subscription/payment flows

Some external integrations require provider credentials and must be tested independently.

## Stack

- Python
- Streamlit
- OpenCV and MediaPipe
- MoviePy and Pydub
- yt-dlp / pytube
- OpenAI and Anthropic SDKs
- Google API client libraries
- Stripe / PayPal SDKs
- FastAPI backend scaffold

## Local setup

1. Clone the repository.
2. Create a virtual environment.
3. Install the listed frontend/media dependencies:

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

4. Configure provider credentials locally. The source reads `OPENAI_API_KEY` and `ANTHROPIC_API_KEY` for AI-assisted features. Keep these in a local `.env` file or a secret manager and never commit them.
5. Start the Streamlit interface:

   ```bash
   streamlit run frontend/streamlit_app.py
   ```

## Backend status and known gaps

The FastAPI backend is currently a scaffold: `/generate_gif/` returns a placeholder response, startup initialization is unfinished, and `backend/db.py` and `backend/giphy_api.py` are empty. The listed `requirements.txt` also does not currently include all backend dependencies. Do not present the backend routes or subscriptions as production-ready until these gaps are implemented and tested.

## Security

The tracked `.env` file has been removed from the current branch and local environment files are now ignored. Because Git history may still contain previous versions, revoke and regenerate any keys that were stored there.
