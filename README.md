# Chess-Bot

A chess engine project with a FastAPI backend and a React frontend. The backend provides board, legal-move, position-evaluation, game-status, and best-move APIs.

## Requirements

- Python 3.10 or later
- Node.js (LTS recommended), which includes npm

Check that Python and Node.js/npm are installed:

```bash
python --version
node --version
npm --version
```

If `node` or `npm` is not recognized, install the LTS version of Node.js from [nodejs.org](https://nodejs.org/), then reopen your terminal and check the versions again.

## Getting started

Run the backend and frontend in separate terminals. Start the backend first so the frontend can connect to the API.

### 1. Set up and run the backend

From the repository root, create a Python virtual environment and install the project with its development dependencies:

```bash
python -m venv .venv
```

Activate the environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Windows Command Prompt
.venv\Scripts\activate.bat
```

Install the dependencies and start the API:

```bash
python -m pip install -e ".[dev]"
python -m uvicorn chessbot.api:app --reload
```

The API runs at <http://127.0.0.1:8000>. Interactive API documentation is available at <http://127.0.0.1:8000/docs>.

### 2. Set up and run the frontend

Open a **second terminal** in the repository root. Install the frontend dependencies and start the Vite development server:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite in your terminal (typically <http://localhost:5173>).

If npm is not installed, install Node.js LTS first, then return to this section and run the commands above.

## Useful commands

Run these from the `frontend/` directory:

```bash
npm run dev       # Start the development server
npm run build     # Build the frontend for production
npm run preview   # Preview the production build
npm run lint      # Run ESLint
```

Run the backend tests from the repository root with the virtual environment activated:

```bash
python -m pytest
```

## Engine notes

- The position evaluation is from White’s perspective.
- The API supports Alpha-Beta search and Monte Carlo Tree Search (MCTS) for best-move requests.

## Simulation results

Simulation result files are stored in `tests/simulations/`.

| CSV file | Matchup and settings | Recorded results |
|---|---|---|
| [random_results.csv](tests/simulations/random_results.csv) | Random vs random | 10 games: 1 White win, 1 draw, 8 unfinished |
| [stockfish_vs_random.csv](tests/simulations/stockfish_vs_random.csv) | Stockfish vs random | Stockfish won all 10 games |
| [minimax_vs_random_depth4.csv](tests/simulations/minimax_vs_random_depth4.csv) | Raw minimax at depth 4 vs random | Minimax won both games |
| [stockfish_vs_minimax.csv](tests/simulations/stockfish_vs_minimax.csv) | Stockfish vs raw minimax at depth 4 | Stockfish won both games |
| [alpha_beta_vs_random_depth5.csv](tests/simulations/alpha_beta_vs_random_depth5.csv) | Alpha–beta at depth 5 vs random | Alpha–beta won both games |
| [stockfish_vs_alpha_beta_depth5.csv](tests/simulations/stockfish_vs_alpha_beta_depth5.csv) | Stockfish vs alpha–beta at depth 5 | Stockfish won both games |
| [mcts_vs_random_1000iter_1sec.csv](tests/simulations/mcts_vs_random_1000iter_1sec.csv) | MCTS vs random | 1 MCTS win and 1 draw by threefold repetition |
| [stockfish_vs_mcts_1000iter_1sec.csv](tests/simulations/stockfish_vs_mcts_1000iter_1sec.csv) | Stockfish vs MCTS | Stockfish won both games |
| [mcts_vs_alpha_beta_depth5_1000iter_1sec.csv](tests/simulations/mcts_vs_alpha_beta_depth5_1000iter_1sec.csv) | MCTS vs alpha–beta at depth 5 | Alpha–beta won both games |
````
