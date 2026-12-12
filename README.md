# Eyeline

Eyeline compares two takes of the same film shot and points out anything that changed between them, like a cup that moved, a light that went dim, or a prop that disappeared. Catching these mistakes on set means one more take instead of an expensive reshoot later.

## How it works

1. **Find changes.** Eyeline lines up the two video frames and highlights the parts that are different.
2. **Check the changes.** An AI model (Google Gemini) looks at each change and decides whether it's a real mistake or just an intended camera or lighting change.
3. **Fix missed shots (optional).** If a mistake is found after the set is gone, Eyeline can create a short close-up clip (Google Veo) to cover it. These clips are clearly marked as synthetic.

## What you need

- Python 3.10 or newer
- No API keys are needed to try the demo

## Quick start

```bash
# 1. Go into the project folder
cd eyeline

# 2. Install the packages
pip install -r requirements.txt

# 3. Check the sample data
python -m bench.loader

# 4. Run the detector on the sample videos
python -m bench.run_benchmark

# 5. Start the web app
python -m http.server 8080 -d ui/
```

Then open these in your browser:

- **http://localhost:8080/** shows the main review screen, where you compare two takes side by side
- **http://localhost:8080/judge.html** shows quick demo examples and the results

## Run the tests

```bash
pip install pytest
python -m pytest
```

## Run with Docker

```bash
docker build -t eyeline .
docker run -p 8080:8080 eyeline
```

Then open http://localhost:8080/.

## Project folders

| Folder | What's inside |
|---|---|
| `src/eyeline/` | The main code: change detection, AI checking, and clip generation |
| `bench/` | Sample videos and scripts that measure how well Eyeline works |
| `ui/` | The web app |
| `tests/` | Automated tests |
| `deploy/` | Files for putting the app online |
| `docs/` | More detailed documentation |

## License

Apache 2.0. See [LICENSE](LICENSE).
