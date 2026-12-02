# Lesson 04 — A complete strategy: explore, then commit

[Lesson index](README.md) · [Previous lesson](03-regret.md)

**Source:** `Online Learning Setup and Stochastic Bandits.pdf`, PDF pp. 13–16 (explore-then-commit). This is an original numerical teaching example with an explicit loss table.

> **Notation help:** terms like *arm* and symbols like Δ are defined in [Lesson 06 — How to read the notation](06-reading-the-notation.md).


## Why go back to a strategy

You now have the vocabulary to judge a sequence of decisions: loss, total loss, the best fixed action in hindsight, regret, and the notation for these. The next natural question is: **what procedure would actually make choices?**

We look at the simplest complete strategy. It has two phases.

## Explore-then-commit (ETC)

Choose a number of exploration pulls per action, call it **m**.

1. **Explore:** choose every action exactly m times. Do not update the choice based on what you see during this phase.
2. **Estimate:** for each action, average the losses you observed for it.
3. **Commit:** identify the action with the smallest average loss. Choose that action for every remaining round.

The word **commit** means no further exploration; the strategy stops gathering new information and uses what it has.

## Worked example

Let T = 10 rounds, two cafés A and B, and m = 2. So rounds 1–4 are exploration: A twice, then B twice.

| Round | Chosen | Loss | Phase |
| ---: | --- | ---: | --- |
| 1 | A | 0.3 | explore |
| 2 | A | 0.5 | explore |
| 3 | B | 0.6 | explore |
| 4 | B | 0.1 | explore |
| 5 | ? | 0.3 if B | commit |
| 6 | ? | 0.2 if B | commit |
| 7 | ? | 0.4 if B | commit |
| 8 | ? | 0.2 if B | commit |
| 9 | ? | 0.1 if B | commit |
| 10 | ? | 0.3 if B | commit |

### Step 1: estimate each action

The loss table below gives every action's loss on every round, as an evaluator would know it. The learner only observes the chosen row entry.

| Round | A's loss | B's loss |
| ---: | ---: | ---: |
| 1 | 0.3 | 0.2 |
| 2 | 0.5 | 0.4 |
| 3 | 0.1 | 0.6 |
| 4 | 0.2 | 0.1 |
| 5 | 0.4 | 0.3 |
| 6 | 0.3 | 0.2 |
| 7 | 0.2 | 0.4 |
| 8 | 0.1 | 0.2 |
| 9 | 0.3 | 0.1 |
| 10 | 0.2 | 0.3 |

The learner's exploration observations are:

- A: losses 0.3 and 0.5 -> average 0.8 / 2 = **0.4**
- B: losses 0.6 and 0.1 -> average 0.7 / 2 = **0.35**

### Step 2: commit

B has the smaller observed average (0.35 < 0.4), so commit to B for rounds 5–10.

### Step 3: collect the committed losses

B's losses on rounds 5–10 are 0.3, 0.2, 0.4, 0.2, 0.1, 0.3. Their sum is **1.5**.

Total loss of the strategy:

- Exploration: 0.3 + 0.5 + 0.6 + 0.1 = 1.5
- Commitment: 1.5
- Overall: **3.0**

## Was committing to B correct?

Using the complete table, evaluate the fixed choices:

- Always A: total **2.6**
- Always B: total **2.8**

So the best fixed action was A, not B. ETC committed to the wrong café because a sample average from only two observations is noisy.

Realized regret is therefore 3.0 − 2.6 = **0.4**. Compare this at most with the same table's fixed benchmark; do not compare it with a different table's totals.

This is a central lesson about exploration:

> **A sample average is an estimate, not the truth. Too little exploration can lead to a confidently wrong commitment.**

## The trade-off in the choice of m

- **Small m:** more rounds spent on the apparently best action, but the estimates are unreliable, so the commitment is more likely to be wrong.
- **Large m:** better estimates and a smaller chance of a wrong commitment, but more rounds deliberately spent on actions that may be worse.

Choosing m is therefore a real design decision, not a detail. Later parts of the course analyze how to balance these costs.

## What assumption makes this sensible?

ETC's averaging assumes a **stochastic bandit**: each action's loss in each round comes from a fixed distribution for that action, and observations are independent draws. Under that assumption, repeated observations tell us about an action's typical loss, and averages improve with more samples.

If losses could be chosen adversarially after seeing our behavior, past averages would not necessarily predict future losses. The same algorithm would lose its justification. Distinguishing stochastic from adversarial settings matters, not just terminology.

## Supported checkpoint

Using the table above, suppose we decide to commit to B. Add B's six losses in rounds 5–10.

1. What is the committed-phase total?
2. What is the whole strategy's total loss?
3. Best fixed total is 2.6. What is the regret?

Reference answers: 1.5; 3.0; 0.4. No learner response yet. The conceptual point to check separately is why a wrong commitment can happen even though the procedure followed its own rule correctly.

## Checkpoint attempt and correction

The learner gave commitment total 1.4, overall total 2.9, regret 0.3. The procedure was correct (adding the six committed losses, adding exploration, subtracting 2.6), but the committed sum was mis-added by 0.1.

Correct column: B losses on rounds 5–10 are 0.3, 0.2, 0.4, 0.2, 0.1, 0.3. Grouping pairs gives (0.3 + 0.2) + (0.4 + 0.2) + (0.1 + 0.3) = 0.5 + 0.6 + 0.4 = **1.5**. Exploration total is 0.3 + 0.5 + 0.6 + 0.1 = 1.5. Overall total is 3.0. Regret is 3.0 − 2.6 = **0.4**.

The three answers are internally consistent with a committed sum of 1.4, so this is an arithmetic slip rather than a conceptual error. Do not treat it as misunderstanding of ETC or regret, but do not record mastery of the three-part calculation until a correct redo.

## Central interpretation

ETC chose B using two-sample averages: B estimated 0.35 versus A 0.4. The complete table shows A is better overall (2.6 versus 2.8), so the commitment was wrong. The strategy followed its rule yet incurred regret 0.4.

This is not a contradiction: the algorithm can only use observed feedback, and small samples produce noisy estimates. More exploration would give better estimates but would spend more rounds on the worse action during exploration.

## Follow-up checkpoint

Suppose we increased exploration to m = 5 per action with the same loss table, so rounds 1–10 are all exploration and there are no committed rounds. Ask the learner to work out what the procedure would do using the five A observations (rounds 1–5) and the five B observations (rounds 6–10), or ask conceptually what increasing m costs and gains. Prefer the conceptual version if the arithmetic slip suggests fatigue. No learner response yet.

## Checkpoint answered: the exploration trade-off

The learner independently explained that a larger exploration phase increases confidence in the estimates, but costs extra loss during exploration, and that a wrong commitment remains possible afterward. This is the correct trade-off and the correct limit on what exploration guarantees.

Refinement to keep in mind: a wrong commitment is still possible because estimates remain random even with more samples; more exploration reduces the probability or typical size of the error, but does not eliminate it on every realized run. Also, the loss during exploration is not automatic waste: it buys information. The cost is real, but calling it purely “extra loss” can obscure the benefit side of the trade-off.

## Why fixed exploration is not the end of the story

ETC decides the number of exploration rounds in advance and then never revisits the decision. A more adaptive idea: explore an option a lot while very uncertain about it, and stop exploring once its estimate is precise enough. That is the motivation for confidence-bound methods (LCB on losses, UCB on rewards), covered next in Lesson 05.

## The precise version on the slides

The generic description above (explore each action m times, then commit) has the same shape as the slides' version, but the slides make stronger assumptions and choose m in a particular way.

Source: `Online Learning Setup and Stochastic Bandits.pdf`, PDF pp. 13–16.

- Setting: two actions only, bandit feedback, T known, and the gap Δ known in advance.
- Exploration: split 50/50 for εT rounds.
- Exploitation: use the remaining rounds on the empirically better arm.
- Analysis: draw a separation line at (μ(a*) + μ(a))/2 and bound the probability that the empirical means land on the wrong side.
- With a Hoeffding bound, the confusion probability is δ(ε) ≤ 2 exp(−εTΔ²/4).
- Minimizing the resulting regret bound gives ε* = 4 ln(TΔ²) / (TΔ²).
- Consequence: it takes on the order of ln(TΔ²)/Δ² exploration rounds to identify the best arm, and the resulting regret is of order ln(T)/Δ.

Two implications worth remembering:

- **A very small gap Δ makes the problem harder**, because distinguishing near-equal arms requires far more samples; the regret bound grows like 1/Δ, and exploration needs roughly 1/Δ² samples.
- The method needs to know T and Δ, and the two-action analysis does not extend straightforwardly to more arms. These limitations motivate the LCB algorithm on PDF p. 17.
