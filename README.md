# Reinforcement learning: Sutton & Barto, chapters 1–12
Implementations of the core algorithms from *Reinforcement Learning: An Introduction* (Sutton & Barto, 2nd edition), each run on the book's own example problem and used to reproduce the book's figures. Coursework, 2025. Every folder has its own README with the task, method and results.

<p>
<img src="cliff-walking/generated_images/figure_6_3.png" width="420" alt="Sarsa, Expected Sarsa and Q-learning on cliff walking, reward per episode against step size"/>
<img src="mazes/generated_images/figure_8_2.png" width="420" alt="Dyna-Q with different numbers of planning steps"/>
</p>

## Problem
The book introduces each idea on a small, fully specified problem: a 10-armed bandit, a gridworld, blackjack, a random walk, mountain car. The point of this repository is to implement every method from scratch, run it on that problem, and check that the result matches what the book reports, including the cases where a method is expected to fail (maximization bias, Baird's counterexample, infinite-variance importance sampling).

## Data
No datasets. Every environment is a simulator written in the folder's `src/` code.

## What is inside
Each folder has `src/` (environment and algorithm), `notebooks/` (experiments with explanations), `generated_images/` (figures produced by the code) and its own README with results.

| Folder | Algorithms | Book |
|---|---|---|
| [tic-tac-toe](tic-tac-toe/) | Self-play TD value learning; playable in the browser through a Flask backend | Ch. 1 |
| [ten-armed-testbed](ten-armed-testbed/) | ε-greedy, optimistic initial values, UCB, gradient bandit | Ch. 2, Figs 2.1–2.5 |
| [gridworld-mdp](gridworld-mdp/) | Bellman equation, state values and optimal values | Ch. 3, Figs 3.2, 3.5 |
| [gridworld-dp](gridworld-dp/) | Iterative policy evaluation, in-place and two-array | Ch. 4, Fig 4.1 |
| [gambler-problem](gambler-problem/) | Value iteration | Ch. 4, Fig 4.3 |
| [blackjack](blackjack/) | Monte Carlo prediction, Monte Carlo ES, off-policy MC with ordinary and weighted importance sampling | Ch. 5, Figs 5.1–5.3 |
| [infinite-variance](infinite-variance/) | Ordinary importance sampling with infinite variance | Ch. 5, Fig 5.4 |
| [random-walk](random-walk/) | TD(0) vs constant-α MC, batch updating | Ch. 6, Example 6.2, Fig 6.2 |
| [windy-gridworld](windy-gridworld/) | Sarsa | Ch. 6, Example 6.5 |
| [cliff-walking](cliff-walking/) | Sarsa, Q-learning, Expected Sarsa | Ch. 6, Example 6.6, Fig 6.3 |
| [maximization-bias](maximization-bias/) | Q-learning vs Double Q-learning | Ch. 6, Fig 6.5 |
| [random-walk-ntd](random-walk-ntd/) | n-step TD | Ch. 7, Fig 7.2 |
| [mazes](mazes/) | Dyna-Q, Dyna-Q+, prioritized sweeping | Ch. 8, Figs 8.2, 8.4, 8.5, Example 8.4 |
| [updates-comparison](updates-comparison/) | Expected vs sample updates | Ch. 8, Fig 8.7 |
| [trajectory-sampling](trajectory-sampling/) | Uniform vs on-policy update distribution | Ch. 8, Fig 8.8 |
| [random-walk-fa](random-walk-fa/) | Gradient MC, semi-gradient TD, state aggregation, polynomial and Fourier bases, tile coding | Ch. 9, Figs 9.1, 9.2, 9.5, 9.10 |
| [coarse-coding](coarse-coding/) | Coarse coding with different feature widths | Ch. 9, Fig 9.8 |
| [mountain-car](mountain-car/) | Semi-gradient n-step Sarsa with tile coding | Ch. 10, Figs 10.1–10.4 |
| [access-control](access-control/) | Differential semi-gradient Sarsa (average reward) | Ch. 10, Fig 10.5 |
| [counter-examples](counter-examples/) | Baird's counterexample: semi-gradient off-policy TD and DP, TDC, expected TDC, expected emphatic TD | Ch. 11, Figs 11.2, 11.5, 11.6 |
| [random-walk-et](random-walk-et/) | Off-line λ-return, TD(λ), on-line λ-return | Ch. 12, Figs 12.3, 12.6, 12.8 |
| [mountain-car-et](mountain-car-et/) | Sarsa(λ) with accumulating, replacing and dutch traces | Ch. 12, Figs 12.10, 12.11 |

## Results
The generated figures reproduce the qualitative results in the book. A few examples, with the details in each folder's README:
- **Cliff walking (Fig 6.3):** Expected Sarsa earns the most reward per episode at every step size; Sarsa's long-run performance collapses as the step size approaches 1.
- **Maximization bias (Fig 6.5):** Q-learning picks the wrong (left) action from state A up to about 95% of the time early on; Double Q-learning drops close to the optimal 5% within about 100 episodes.
- **Dyna-Q (Fig 8.2):** with 5 or 50 planning steps per real step the agent reaches the shortest path in a few episodes; without planning it takes about 25.
- **Baird's counterexample (Figs 11.2, 11.5, 11.6):** semi-gradient off-policy TD and semi-gradient DP both diverge, while TDC, expected TDC and expected emphatic TD converge.

## Running it
```bash
git clone https://github.com/LilithMnatsakanyan/reinforcement-learning-sutton-barto.git
cd reinforcement-learning-sutton-barto
pip install -r requirements.txt
```
The notebooks import their folder's code as `src.<module>`, so start Jupyter with that folder on the Python path. For example, for cliff walking:
```bash
cd cliff-walking
PYTHONPATH=$PWD jupyter notebook          # PowerShell: $env:PYTHONPATH = (Get-Location); jupyter notebook
```
Then open the notebook in `notebooks/`. Figures are saved to `generated_images/`.

To play tic-tac-toe against the trained agent, see [tic-tac-toe/README.md](tic-tac-toe/README.md).

## Credits
The assignments came as course templates with function stubs and comments, which I completed. The structure of the code and the figures follows Shangtong Zhang's reference implementation, [ShangtongZhang/reinforcement-learning-an-introduction](https://github.com/ShangtongZhang/reinforcement-learning-an-introduction), and parts of the code match it closely. The browser version of tic-tac-toe is my own addition; it is also published on its own, with an evaluation and a screenshot, as [tic-tac-toe-rl](https://github.com/LilithMnatsakanyan/tic-tac-toe-rl).

Reference: Sutton, R. S., Barto, A. G. *Reinforcement Learning: An Introduction*, 2nd edition. MIT Press, 2018. [Free online version](http://incompleteideas.net/book/the-book-2nd.html).

## Next steps
- Add the policy-gradient methods from chapter 13 (REINFORCE, REINFORCE with baseline, actor-critic) on the short-corridor gridworld.
- Turn the notebooks into scripts with fixed random seeds, so every figure can be regenerated with one command.
- Apply the tabular and function-approximation methods to a Gymnasium environment outside the book.
