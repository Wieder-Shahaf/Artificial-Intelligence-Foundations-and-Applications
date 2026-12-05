# Classical AI Foundations

Three Python assignments explore how an agent’s decisions change when it knows the whole state, sees only part of it, or faces random outcomes.

## One engineering decision

In the stochastic assignment, `WizardAgent` estimates the number of possible states from the remaining turns, passable cells, wizard positions, and possible positions of moving objects. Above **1,000,000 estimated states**, it switches to a breadth-first-search fallback. This bounds when the agent attempts to build the full Markov decision process. [Read the agent and size estimator](Stochastic%20Decision%20Making.py)

| Setting | Decision problem | Source |
|---|---|---|
| Deterministic | Represent a grid world, enumerate legal moves, and guide A* with a heuristic. | [Heuristic search](Deterministic%20Search.py) |
| Partially observable | Use observations and inference rules to decide how the agent can move safely. | [Logical inference](Logical%20Inference.py) |
| Stochastic | Plan under a finite turn budget with uncertain transitions. | [Decision-making under uncertainty](Stochastic%20Decision%20Making.py) |

The repository contains the solution modules. Running the original assignments requires the course harness and its `search` and `utils` modules.
