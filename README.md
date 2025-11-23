# Flask API with Tailscale Funnel

This guide explains how to expose a Flask API publicly using Tailscale Funnel.

## Prerequisites

- Python virtual environment with Flask installed
- Tailscale installed and authenticated
- Funnel enabled on your tailnet

## Setup Steps

### 1. Run the Flask API

```bash
source venv/bin/activate && python api.py
```

This starts the Flask server on `0.0.0.0:1306`.

### 2. Enable Tailscale Funnel

If Funnel is not enabled on your tailnet, you'll need to enable it first by visiting the URL provided when you run the funnel command.

### 3. Expose the API with Funnel

```bash
tailscale funnel 1306
```

This creates a public HTTPS endpoint that proxies to your local Flask app.

### 4. Access Your API

Your API will be available at:
```
https://<machine-name>.<tailnet-name>.ts.net/
```

Example: `https://thomas-lenovo-legion-y530-15ich.tail023c38.ts.net/`

## Testing

```bash
curl https://<your-funnel-url>/
```

Expected response: `hi`

## Notes

- Funnel provides automatic HTTPS with valid certificates
- Traffic is routed through Tailscale's infrastructure
- Press Ctrl+C to stop the funnel when done
