# Agent Arena: Treasure Hunt

## Team

| Name        | Roll Number          | GitHub                                  |
| ----------- | -------------------- | --------------------------------------- |
| Areeba Riaz | AREEBA-24014991-112  | https://github.com/areebariaz-code      |
| Rabia Azad  | RABIA-24014119-148   | https://github.com/rabiaazad4321-code   |

## Idea

**One sentence:** A 2D Pygame game where three different kinds of AI agents (a simple reflex agent, a goal-based agent and an A* search agent) race in the same maze to collect coins, so we can watch and compare how each strategy behaves.

**Who uses it and why:** Students learning AI who find agent types (reflex, goal-based, search-based) hard to understand from slides alone. In this arena they can see each agent make its moves, get stuck or succeed, and compare the results on a scoreboard.

## Agent Design

**What it perceives (input):** The game world, which is a grid with walls, coins and one roaming hazard (a "ghost"). Each agent perceives differently: the reflex agent sees only the four cells next to it, while the goal-based and A* agents see the full map, the coin positions and the ghost position. A random seed and the number of coins are given by the user at start.

**How it decides:** Each agent type uses a different strategy.

- **Simple reflex agent:** follows fixed condition-action rules (if a coin is next to me, take it; else if the way ahead is free, keep moving; else turn). It has no map and no memory.
- **Goal-based agent:** picks the nearest coin and finds a path to it with Breadth-First Search (BFS).
- **A\* search agent:** picks the best coin using A\* with the Manhattan distance heuristic, and avoids cells close to the ghost.

**What it does (output / action):** On every tick each agent moves one cell (up, down, left or right) and collects coins on its cell. The window shows the grid and a live scoreboard. When the game ends, the final results (coins collected, steps taken, times caught by the ghost) are saved to `results.csv`.

### Diagram

```mermaid
flowchart TD
    A["User starts the game: python main.py"] --> B["Generate grid with walls, coins and ghost"]
    B --> C["Place the 3 agents at start cells"]
    C --> D["Next tick: perceive the world for each agent"]
    D --> E{"Agent type?"}
    E -- "Reflex" --> F["Check 4 neighbour cells and apply condition-action rules"]
    E -- "Goal-based" --> G["Find nearest coin and plan path with BFS"]
    E -- "A* search" --> H["Choose best coin, plan path with A* and avoid the ghost"]
    F --> I["Move one step"]
    G --> I
    H --> I
    I --> J{"Coin on this cell?"}
    J -- "Yes" --> K["Collect coin and add to score"]
    J -- "No" --> L["Keep score as it is"]
    K --> M["Move ghost, check if any agent was caught"]
    L --> M
    M --> N{"All coins collected or time over?"}
    N -- "No" --> D
    N -- "Yes" --> O["Show final scoreboard and save results.csv"]
```

## Tools and Libraries

| Need                     | What we will use                                                     |
| ------------------------ | -------------------------------------------------------------------- |
| Game window and graphics | Pygame (2D)                                                          |
| Grid and map handling    | NumPy                                                                |
| Decision making          | Our own Python code: reflex rules, BFS, A\* (`heapq`, `collections`) |
| Results and scoreboard   | Pandas, saved to `results.csv`                                       |
| Output                   | Pygame window with a live scoreboard                                 |

**How to run it:**

```bash
git clone https://github.com/areebariaz-code/AI-F26-Project-112-148
cd AI-F26-Project-112-148
pip install -r requirements.txt
python main.py
```

## Constraints Check

- [x] Runs from a Python script on a local computer
- [x] Does not use n8n, Zapier, GitHub Actions or a hosting service
- [x] Setup steps will be in the README and `requirements.txt` is included
- [x] No API keys are needed, so none are committed (`.env` is in `.gitignore`)
- [x] Can be shown working in about five minutes

## Plan

| Milestone | Goal                                                                   | Owner    |
| --------- | --------------------------------------------------------------------   | -------- |
| 1         | Grid world and Pygame window with one agent moving, running end to end | Rabia    |
| 2         | Simple reflex agent and goal-based (BFS) agent                         | Areeba   |
| 3         | A\* agent, roaming ghost and the scoreboard with `results.csv`         | Rabia    |
| 4         | README, `requirements.txt`, testing on a fresh clone, demo practice    | Everyone |

## Risks

| What could go wrong                       | What we will do about it                    |
| ----------------------------------------- | ------------------------------------------- |
| We run out of time                        | Cut the ghost first. Three agents and a scoreboard                                                   already make a complete project    |
| The A\* agent is too hard to finish       | Keep it simple: Manhattan distance and nearest coin,                                                 with no ghost avoidance at first |
| Pygame does not install or run on a       | Test `pip install -r requirements.txt` early, and
teammate's laptop                              keep a text-mode scoreboard as a backup |
| Merge conflicts in `PROPOSAL.md`          | Each of us edits only our own section, and pulls from                                               `main` before every edit        |
