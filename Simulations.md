# Overview

Fundamentally the AI uses [Monte Carlo simulations](https://en.wikipedia.org/wiki/Monte_Carlo_method). A list of possible actions is generated, then each action is evaluated by simulating die rolls and assigned a score (the probability of winning), and the action with the best score is selected.

At each decision point in the game state (called a "ply"), the simulation may either be using a full BMAI, which runs simulations to estimate the probability of winning, or a heuristic AI (QAI), which simply computes a heuristic score for each possible move and chooses the best score. 

# Simulation State

Running simulations means the complete game state must be compact and quick to copy, so that it can be mutable without side effects on the antecedent game state. The simulation state is contained in the **BMC_Game** class. Every simulation run has the following pattern:

````
candidateAction = ...

for (s=0; s<sims; s++)
{
  BMC_Game simulationState = currentState

  BME_WLT rv = simulationState.PlayRound(candidateAction)

  // check if rv is a WIN, LOSS, or TIE
  ...
}
````

Here, we see the simulation state is copied using the implicit copy constructor for BMC_Game. This class and every sub-object strictly uses fixed size field arrays and no internal references so that this works.

# Backlog

* OPTIMIZE: evaluate using memcpy() instead of the copy constructor
