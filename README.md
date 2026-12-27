# Stark AI

A fan-made voice chat app for AI character conversations, powered by Groq. The Node server serves the page and its `/api/chat` endpoint together, so deploy the app as a web service rather than as a static GitHub Pages site.

## Deploy on Render

1. In Render, choose **New → Blueprint** and connect this repository.
2. Render reads `render.yaml` and creates the web service. Provide a `GROQ_API_KEY` when prompted.
3. Deploy the service and open the URL Render assigns to it.

The app uses `openai/gpt-oss-120b` by default. Set `GROQ_MODEL` on the service to use a different model. Keep `GROQ_API_KEY` in Render's environment settings; never put it in browser code or commit it.

## Run locally

Requires Node.js 20 or newer. Set `GROQ_API_KEY` in your shell, then run:

```sh
npm start
```

Open `http://localhost:3000`.

## Disclaimer

Stark AI is an unofficial fan-made project and is not affiliated with, endorsed by, or sponsored by Marvel. Marvel characters and related properties belong to their respective owners.
