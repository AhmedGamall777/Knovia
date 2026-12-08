# Knovia

An AI study platform that turns your own material into study aids. Upload PDFs, notes, slides or images and get explanations, flashcards, practice questions, A4 summaries and mind maps.

**Live app:** https://knovia-app.vercel.app

## Features

- Explanations of uploaded material in plain language
- Flashcards and practice questions generated from your files
- A4-ready summaries and mind maps
- Installable on mobile as a PWA (manifest + service worker)

## How it works

Single-page app, no build step: `app/index.html` holds the UI and logic, `app/sw.js` and `app/manifest.json` make it installable. AI calls go to the Gemini API using a key you paste in Settings (the key stays in your browser; it is not in the repo).

## Run it locally

Open `app/index.html` in a browser, or serve the folder:

    python3 -m http.server

inside `app/`.

## Stack

HTML, CSS, JavaScript, Gemini API, Supabase (optional cloud sync), Vercel.
