# Tic-Tac-Toe AI

**Demo:** [ayse-solmaz.github.io/tic-tac-toe-ai](https://ayse-solmaz.github.io/tic-tac-toe-ai/) 

A browser tic-tac-toe game where you play as **X** against an **O** opponent. The medium difficulty uses Q-learning (reinforcement learning) in the browser. Expert mode uses minimax for perfect play.

No build step, no backend, no API key.

## Run it

Open `index.html` in a browser, or from the project folder:

```bash
npx serve .
```

Then go to the URL printed in the terminal.

## How to play

1. Click an empty square to place **X**.
2. The AI replies with **O** after a short delay.
3. Use **New Game** to clear the board (this does not wipe the AI’s memory).
4. Use **Train AI (1000 games)** to let the agent play against itself and update its Q-table.
5. Use **Reset AI Memory** to wipe learned weights and stats.

Progress is stored in the browser (`localStorage` keys `tictactoe_ai` and `tictactoe_stats`).

## Difficulty

| Level        | Behavior |
| ------------ | -------- |
| Beginner     | Mostly random moves (~70%) |
| Medium       | Epsilon-greedy Q-learning |
| Expert       | Minimax (optimal play) |

Training mainly helps **Medium**. Expert does not depend on the Q-table.

## Parameters

These sliders apply to Q-learning (Medium):

- **Learning rate (α)** — how strongly each reward updates Q-values. Typical range: `0.1`–`0.3`.
- **Discount factor (γ)** — how much future rewards count versus the immediate one. Typical range: `0.85`–`0.95`.
- **Exploration rate (ε)** — chance of a random move instead of the current best Q-action. Lower it after training if you want the agent to exploit what it learned.

## Project layout

```
index.html   UI (Tailwind via CDN)
game.js      Q-learning agent + canvas game
```

The board is a 9-character string (`-` empty, `X` / `O` occupied). The Q-table maps each state to nine action values, one per cell.

## Q-update

After a move, the agent uses the standard temporal-difference update:

```
Q(s, a) ← Q(s, a) + α [ r + γ max Q(s', a') − Q(s, a) ]
```

Rewards: `+1` win, `-1` loss, `0` draw or unfinished game.
