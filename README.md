# Kindleish

A mobile-friendly PDF reading web app with a personal library, reflowable text, customizable typography, reading progress, and support for scanned documents.

## Features

- Import PDF files into a personal reading library.
- Extract text from supported PDFs and display it in a paginated reading view.
- Read scanned PDFs with page rendering and optional server-assisted optical character recognition (OCR).
- Customize font size, font family, line spacing, and color theme.
- Save bookmarks and reading positions.
- Optional server-backed library and progress synchronization.
- Progressive web app manifest and service worker for an app-like experience.

## Run locally

The project includes a Docker Compose configuration for running the web app and its OCR backend together.

```sh
git clone https://github.com/Dodgers1313/kindleish.git
cd kindleish
docker compose -f server/docker-compose.yml up --build
```

Open [http://localhost:5000](http://localhost:5000) and import a PDF you have permission to use. The browser obtains PDF.js from a CDN, so initial use requires an internet connection.

For separate frontend and backend development, configure the OCR server URL in the app's settings.

## Architecture

| Layer | Technology |
| --- | --- |
| Reader and library | HTML, CSS, JavaScript |
| PDF parsing and rendering | PDF.js |
| Local storage and app shell | Browser storage and service worker |
| OCR and library API | Python, Flask, Tesseract, PyMuPDF |
| Packaging | Docker and Docker Compose |

**Development status:** This is an experimental self-hosted project. Library identity is currently name-based; the server is intended for local or trusted-network use, not public deployment without additional authentication and security controls.
