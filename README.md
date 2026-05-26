# Best Fit and Worst Fit Lines

This is a small Python script for CAIE A Level Physics Paper 5 graph work.
It plots:

- data points with vertical error bars
- the best-fit line
- the maximum-gradient acceptable line
- the minimum-gradient acceptable line

It also prints the gradient and y-intercept for the three fitted lines.

## Data Used

The current data are:

| lg(L / cm) | lg(T / 10^-5 s) |
| --- | --- |
| 1.732 | 1.38 +/- 0.02 |
| 1.845 | 1.51 +/- 0.01 |
| 1.934 | 1.59 +/- 0.01 |
| 2.0334 | 1.69 +/- 0.02 |
| 2.1461 | 1.81 +/- 0.01 |
| 2.2237 | 1.87 +/- 0.01 |

## Setup

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Run

```bash
python best_fit
```

Or, without activating the virtual environment:

```bash
.venv/bin/python best_fit
```

## Notes

This script currently uses vertical uncertainty in `y` only. If the graph has
uncertainty in both axes, the worst acceptable line calculation would need to be
extended.
