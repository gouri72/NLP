# शब्ददर्पण · ShabdDarpan

Reproducible Hindi Wikipedia corpus analysis (`wikimedia/wikipedia`, snapshot `20231101.hi`) paired with an interactive React + Tailwind + React Bits visualization dashboard.

## Directory Structure

- `phase1.py` — Corpus extraction, NFC normalization, sentence segmentation, lexical coverage, Zipf & length statistics, and Matplotlib figure generation.
- `artifacts/` — Generated corpus files (`raw.txt`, `clean.txt`, `sentences.txt`, `provenance.jsonl`), CSV distributions, `summary.json`, `report.md`, and `.png` charts.
- `ui/` — Vite + React + Tailwind CSS frontend using React Bits animation components (`BlurText`, `CountUp`, `AnimatedContent`, `FadeContent`, `SpotlightCard`, `Magnet`).

---

## 1. Run Phase 1 Corpus Analysis

From the `NLP/` directory using the existing Python virtual environment (`venv`):

### Self-test (fast unit checks)
```powershell
cd c:\Users\Gouri\nlp\NLP
.\venv\Scripts\python.exe phase1.py --self-test
```

### Sample run (10,000 articles)
```powershell
cd c:\Users\Gouri\nlp\NLP
.\venv\Scripts\python.exe phase1.py --limit 10000 --output artifacts
```

### Full Hindi Wikipedia dataset (`--limit 0`)
```powershell
cd c:\Users\Gouri\nlp\NLP
.\venv\Scripts\python.exe phase1.py --limit 0 --output artifacts
```

*(Note: Requires internet access to stream from Hugging Face `wikimedia/wikipedia`.)*

---

## 2. Sync Corpus Artifacts into the UI

After running `phase1.py` (for example after a full `--limit 0` run), refresh `ui/src/data/corpusData.json` and `ui/public/figures/` from `artifacts/`:

```powershell
cd c:\Users\Gouri\nlp\NLP
.\venv\Scripts\python.exe ui\scripts\sync_artifacts.py
```

---

## 3. Run the UI Dashboard

### Install dependencies (first time only)
```powershell
cd c:\Users\Gouri\nlp\NLP\ui
npm install
```

### Start the development server
```powershell
cd c:\Users\Gouri\nlp\NLP\ui
npm run dev
```
Then open `http://localhost:5173/` (or `http://127.0.0.1:5173/`) in your browser.

### Build & preview production bundle
```powershell
cd c:\Users\Gouri\nlp\NLP\ui
npm run build
npm run preview
```
