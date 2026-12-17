# AlcheMix

[Play AlcheMix in your browser](https://little-alchemy-prototype-fn7zzbnjikuqjchxrgtuln.streamlit.app/)

AlcheMix is a puzzle game where you combine two cards to make something new. Each discovery can become an ingredient in your next recipe.

## Make your first discovery

1. Select **Sandbox Mode**. You start with Air, Earth, Fire and Water.
2. Drag **Fire** onto **Water** and release. The two cards turn into **Steam**.
3. Drag **Steam** onto **Earth** to make a **Geyser**. Look for both discoveries in your inventory.

Want a puzzle? Open **Practice Mode**, pick an element under **Choose Target** and try to make it. **Show Recipe** reveals the steps. **Daily Challenge** picks a new target each day.

If Streamlit says the app is asleep, click **Yes, get this app back up!** and wait for the cards to appear.

## How it works

The game has 720 elements and 3,447 recipes. It looks up each pair of ingredients in alphabetical order, so Fire + Water and Water + Fire give the same result.

The solver tries pairs of available elements in rounds. It remembers which ingredients produced each new discovery. When it finds the target, it follows those recipes backward to build the steps you see in **Show Recipe**.

| File | What to look for |
| --- | --- |
| [app.js](app.js) | Dragging cards, checking combinations and saving game state in the browser's `localStorage` |
| [api.py](api.py) | The FastAPI server starts puzzles, checks the target and finds a recipe path |
| [build_seed_graph.py](build_seed_graph.py) | Builds the SQLite tables for elements and recipes |
| [streamlit_app.py](streamlit_app.py) | Loads the game in Streamlit and starts the local API |

## Run it locally

Run these commands in a macOS or Linux terminal with Git and Python 3.11 installed.

```bash
git clone https://github.com/kesava-bobbili/little-alchemy-prototype.git
cd little-alchemy-prototype
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run streamlit_app.py
```

Open [localhost:8501](http://localhost:8501) in your browser. The app starts the API on port 8000. The repository includes the game data, so you can play without rebuilding the database.
