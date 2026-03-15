# LaTeX Snippet Copier

A Flask web app with 6 one-click copy buttons for common LaTeX templates.

## Run Locally

```bash
pip install -r requirements.txt
python app.py
```

Visit `http://localhost:10000`

## Deploy to Render

1. Push this repo to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your GitHub repo
4. Set:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
5. Deploy ✓
