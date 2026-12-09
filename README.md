# CareerCraft – Smart CV Builder

Build a professional, ATS-friendly resume in your browser — no account, no uploads.

Live site: https://shubha2004.github.io/careercraft/

## Features

- Dashboard with multiple CVs — create, duplicate, rename, delete
- Split-screen editor with live A4 preview, zoom and page guides
- 8 professional templates: Modern Professional, Classic Corporate, Minimal ATS-Friendly, Student / Fresher, Technical / Developer, Executive Professional, Creative Professional, Academic / Research
- Personal info, summary, experience, education, projects, categorised skills, certifications and achievements
- 10 optional sections with drag-and-drop ordering and visibility toggles
- Design customisation: fonts, colours, spacing, margins
- ATS analyzer with section scores and job-description keyword matching
- Clearly labelled local writing assistant (rule-based — no AI API key is used)
- PDF export with selectable text, print view, JSON import / export
- Automatic saving to LocalStorage in your browser

## Use it

Open the live site above, or open `index.html` locally in a browser. Your CVs are saved in that browser's LocalStorage — export a JSON backup to keep them.

## Tech

Single self-contained HTML page (no build step, no backend). PDF export uses jsPDF from a CDN.

Built with Muse.
