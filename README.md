# Build with AI · Lucknow — FastAPI Chatbot Workshop

Workshop materials for **Build with AI — Lucknow** · April 25, 2026
Hosted by [AI Community Lucknow](https://github.com/Lucknow-AI-Labs) and Lucknow AI Labs

A production-grade FastAPI chatbot powered by Google Gemini, deployed on Cloud Run.

## What you'll build

- A FastAPI web app with HTMX-powered chat UI
- Gemini integration via Vertex AI (no API keys needed!)
- A Dockerized container, deployed serverlessly on Google Cloud Run
- A live URL anyone on the internet can hit

## Stack

- **FastAPI** + **Uvicorn** — async Python web framework
- **HTMX** — interactivity without React
- **Jinja2** — server-side templating
- **Google Gemini 2.0 Flash** via Vertex AI
- **Poetry** — dependency management
- **Docker** + **Google Cloud Run** — containerized serverless deployment

## Prerequisites

- Python 3.12+
- Google Cloud account (free tier works)
- `gcloud` CLI installed and authenticated

## Quick start (local)

```bash
git clone https://github.com/YOUR_USERNAME/lucknow-build-with-ai.git
cd lucknow-build-with-ai

# Set environment variables
export PROJECT_ID=your-gcp-project-id
export REGION=asia-south1
export GEMINI_MODEL=gemini-2.0-flash-001

# Authenticate for local Vertex AI calls
gcloud auth application-default login

# Install dependencies
poetry install

# Run locally
poetry run uvicorn main:app --reload
```

Open http://localhost:8000 — you'll see the chat interface.

## Deploy to Cloud Run

```bash
# One-time setup
gcloud iam service-accounts create fastapi-gemini-sa \
  --display-name="Service Account for FastAPI Gemini"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:fastapi-gemini-sa@$PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/aiplatform.user"

# Deploy
gcloud run deploy fastapi-gemini \
  --source . \
  --region $REGION \
  --allow-unauthenticated \
  --service-account=fastapi-gemini-sa@$PROJECT_ID.iam.gserviceaccount.com \
  --set-env-vars=PROJECT_ID=$PROJECT_ID \
  --set-env-vars=REGION=$REGION \
  --set-env-vars=GEMINI_MODEL=$GEMINI_MODEL
```

After ~3 minutes, you'll get a public URL.

## Project structure

```
.
├── main.py                  # FastAPI app + Gemini integration
├── templates/
│   ├── index.html           # Main chat UI (with HTMX)
│   ├── message.html         # User message partial
│   └── ai_message.html      # AI reply partial
├── Dockerfile               # Multi-stage container build
├── pyproject.toml           # Python dependencies (Poetry)
└── .gcloudignore            # Files to exclude from Cloud Build
```

## Customize your bot

Edit the `system_prompt` in `main.py` to change your bot's personality:

```python
system_prompt = """
You are a Lucknow food critic who only recommends street food.
Keep replies short and witty.
"""
```

Redeploy with the same `gcloud run deploy` command. New personality, same URL.

## License

Apache 2.0 — based on the [Google Codelab](https://codelabs.developers.google.com/codelabs/cloud-run/how-to-deploy-fastapi-chat-app-gemini).

## Workshop credits

- **Speaker:** Prashant Kumar Shukla
- **Community:** AI Community Lucknow · Lucknow AI Labs
- **Initiative:** Build with AI (Google for Developers)
