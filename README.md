# Interactive Hackathon Projection Screen

A fullscreen, real-time hackathon projection display built as a single-file web application (`index.html`) and configured for deployment on Vercel (`vercel.json`).

## Features
- **Fullscreen Interactive Display:** High-contrast black-and-green visual interface designed for live venue projection screens.
- **Dynamic Team Nodes:** Floating, colliding team icons that scale dynamically for ~20 participating teams.
- **Live GitHub Commit Tracking:** Polls connected team repositories via the GitHub REST API (with optional Personal Access Token support) to trigger real-time visual shockwaves and commit notifications.
- **Event Controls:** Includes a toggleable live leaderboard and a configurable command-panel countdown timer (start, pause, edit, and reset).

## Project Structure
- `index.html` – Complete self-contained frontend application (HTML, CSS, and JavaScript)
- `vercel.json` – Static deployment routing configuration for Vercel
- `.gitignore` – Git ignore rules for local environment files

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/adichauhan-del/interactive-screen.git](https://github.com/adichauhan-del/interactive-screen.git)
   cd interactive-screen
