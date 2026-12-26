# VfabiSearch
 
A single-file, browser-based start page: Google Programmable Search with mini tabs, a dock and desktop styles
(macOS, GNOME, Windows 11, ChromeOS, KDE Plasma), movable widgets, sticky notes, 35+ small apps, three 3D games,
and an AI chat. No build step, no framework, no tracking. Everything is saved in your own browser.
 
## Quick start
 
1. Host `index.html` anywhere static (Netlify, GitHub Pages, InfinityFree, or just open it locally).
2. Create a free search engine at https://programmablesearchengine.google.com ("Search the entire web",
   enable Image search if you want the Images tab).
3. Open the page, go to **Settings → Search**, paste the engine ID (cx), press **Save & apply**.
   (Or set `DEFAULT_CX` near the top of the script.)
 
## AI chat (optional, Groq)
 
No API keys are stored in this repo. Two ways to enable the AI app:
 
- **Hosted on Netlify (recommended):** keep `netlify/functions/groq.mjs` and `netlify.toml`, deploy from Git or the
  Netlify CLI (drag-and-drop deploys may skip functions), and add an environment variable `GROQ_API_KEY`
  under *Site configuration → Environment variables*. The key stays on the server.
- **Anywhere else:** open the AI app, click the gear, and paste your own Groq key. It is saved only in that browser's
  localStorage and sent straight to api.groq.com.
 
Never commit a real key to this repository.
 
## Third-party services the page can call
 
Google Programmable Search (results), Groq (AI chat), Open-Meteo (weather widget), Wikipedia, dictionaryapi.dev,
Frankfurter (currency), three.js and qrcodejs from cdnjs (3D games, QR codes). The first four widgets/apps that need
none of these work fully offline.


 ## AI usage

 All of the code in this repository was AI generated with Claude.
