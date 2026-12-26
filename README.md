# FlowPolicy cup demo

A small neural network that looks at where a cup is and turns random noise into a path around it. It is trained two ways, as a basic flow model and with a simplified FlowPolicy-style rule, to compare how well each works with very few steps.

This is a 2D toy problem inspired by the FlowPolicy paper, not a reproduction of it. There is no robot or physics.

## How it works

1. **Demos:** a formula makes 2,000 smooth paths of 16 points, about half above the cup and half below.
2. **Noise mixer:** blends each path with noise and records the velocity (path minus noise).
3. **Network:** sees the noisy path, the time and the cup position, and guesses the velocity.
4. **Training:** the basic model learns to match the correct velocity.
5. **Generator and scorer:** a path succeeds if it reaches the goal without touching the cup.
6. **FlowPolicy-style rule:** guesses at two nearby times must agree on the endpoint and the velocity.

## Results

Success rate on 1,000 new cup positions:

| Steps | Basic | FlowPolicy-style |
|---|---|---|
| 1 | 0% | 51% |
| 2 | 39% | 72% |
| 5 | 85% | 88% |
| 10 | 94% | 82% |

With demos that only go above the cup:

| Steps | Basic | FlowPolicy-style |
|---|---|---|
| 1 | 33% | 96% |
| 2 | 97% | 99% |
| 5 | 100% | 100% |
| 10 | 100% | 92% |

![Success rate by number of steps](images/success_rates.png)

One step, demos above or below:

![One-step paths](images/one_step.png)

## Takeaways

**Why can one big step hit the cup?** From pure noise, the model can't tell whether the path should go above or below, so its first guess blends the two and points through the middle. It also leaves noise behind, which makes the path jagged.

**Why do more steps help, and what do they cost?** After each small step the model looks again, so it can settle on one side and clean up the path. The cost is running the network once per step.

**How does the FlowPolicy-style model manage one step?** It is trained so that guesses from different moments on the same path end up in the same place. One big step then lands much closer to where many small ones would.

**When isn't it worth it?** When you can afford more steps. The basic model is better at 10 steps, and with above-only demos it nearly catches up at 2.

**What was surprising?** The gap was expected to mostly disappear with above-only demos. At one step it didn't: cup hits for the basic model fell from 99% to 21%, but 62% of its paths still missed the goal because of leftover noise.

## Limits

- The FlowPolicy-style settings were tuned more than the basic model's.
- Both models get the same number of training steps, but each FlowPolicy-style step takes longer.

## Run it

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab flowpolicy-cup-demo.ipynb
```

Running every cell takes about two minutes on a laptop.

Built with help from Claude Code.
