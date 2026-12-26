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

## What this shows

- One big step fails for two reasons: the model averages "above" and "below", and it leaves noise behind.
- Removing the choice fixes most of the averaging, but not the leftover noise, so the gap at one step remains.
- With 10 steps the basic model does better, so the extra training is only worth it when steps are expensive.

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
