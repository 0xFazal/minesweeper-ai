# Minesweeper – AI

An implementation of the classic **Minesweeper** game with an **AI** that can reason about the board using **propositional logic**.  

---

## Project Overview

- The game is a text-based **Minesweeper** implementation with an interactive graphical interface using `pygame`.
- Includes an **AI agent** that plays the game:
  - Infers safe moves and mine locations logically.
  - Falls back to random moves when knowledge is insufficient.
- Demonstrates use of:
  - Logical inference
  - Knowledge representation
  - Constraint satisfaction

---

##  Screenshots

### Start
![Start](./assets/images/screenshot_1.png)

### AI Playing
![AI Playing Screenshot](./assets/images/screenshot_2.png)

---

### 1. Clone the Repository and Navigate
```bash
git clone <repo_url>
cd minesweeper-ai
```

#### 2. Create virtual environment and install dependencies
```bash
# create venv
python3 -m venv venv

# activate
source venv/bin/activate # macOS / Linux
.\venv\Scripts\Activate.ps1 # Windows

# install deps
pip install -r requirements.txt
```

### 3. Run the Game
```bash
# start UI and choose whether to play or watch the AI
python runner.py
```

### 4. Play

Make the move yourself or click on "AI Move" to watch AI play and win.

## AI Design

- Knowledge representation: Sentences of the form (set of cells, number of mines among them).

- Inference rules: Subset reasoning — if sentence A's cells are a subset of sentence B's cells, we can derive new sentences; also mark cells as safe/mine when counts match.

- Move selection: Prefer guaranteed safe moves; if none, pick a random move from unrevealed non-marked cells.