# Reinforcement Learning: Gridworld DP

This project implements **Dynamic Programming (DP)** methods in the **Gridworld** environment, based on **Chapter 4: Dynamic Programming** from the book **Reinforcement Learning: An Introduction** by **Richard S. Sutton & Andrew G. Barto**.

---

## Key Features

- Implements **Dynamic Programming** for policy evaluation and improvement in Gridworld.  
- Demonstrates **in-place vs. out-of-place** updates.  
- Visualizes the **value function** and **policy iteration process**.  
- Clean separation between logic and experiments using notebooks.  
- Great for building foundational understanding of RL.

---

## Results and Visualizations

### 1. **In-Place Policy Evaluation**
This approach updates the value of each state as soon as a new estimate is available.

 **Visualization:**

<img src="generated_images/figure_4_1_in_place.png" width="400"/>

_This plot shows the value function computed using in-place dynamic programming._

---

### 2. **Out-of-Place Policy Evaluation**
This approach computes the entire new value function based on the old one before replacing it.

 **Visualization:**

<img src="generated_images/figure_4_1_out_place.png" width="400"/>

_This plot illustrates the value function computed using out-of-place updates._

---

## Conclusion

This project explores **Dynamic Programming techniques** applied to the **Gridworld** environment:

- **In-place and out-of-place updates** for policy evaluation.  
- Understanding **policy iteration** and **value iteration**.  
- Lays the groundwork for **model-based reinforcement learning**.

Through these techniques, we gain an intuition for how agents can plan and make decisions in structured environments.

---

