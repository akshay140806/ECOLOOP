# EcoLoop — Live Matching Console (Demo)

A self-contained, single-page dashboard that simulates EcoLoop's agentic matching engine
for a live hackathon demo. All listings, matches, and stats are generated client-side —
no backend or internet connection required.

## Run it locally

**Option A — just open the file**
Double-click `index.html`, or open it directly in your browser:
`file:///path/to/ecoloop-demo/index.html`

**Option B — run a local server (recommended for presenting)**
```bash
python3 run_local.py
```
Then open **http://localhost:8000** in your browser.

(Any static server works too, e.g. `python3 -m http.server 8000` from this folder,
or `npx serve .`)

## What it shows

- **Supply queue** — simulated businesses (restaurants, offices, retailers) posting
  surplus food, e-waste, and textiles.
- **Demand queue** — simulated NGOs and recyclers registering live capacity.
- **Matchmaker Agent** — a live log panel that scans both queues and confirms matches
  every few seconds, drawn as an animated beam connecting the matched pair.
- **Top stats** — running totals for kg diverted, CO2e saved, matches completed, and
  average time-to-match.
- **Carbon-saved receipts** — a table of completed matches at the bottom, updating live.

## Presenting tips

- Let it run for ~15–20 seconds before you start talking — there's enough on screen
  for a match to have already happened, so the loop feels alive immediately.
- The stats in the top bar are the numbers to read out loud during your pitch.
- This is a front-end simulation for demo purposes — it does not call a real AI model
  or move real data. Say so if asked; judges respect that distinction.
