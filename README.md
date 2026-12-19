# Cost per reliable agent task

A single-page calculator showing that the cheapest attempt is not always the cheapest reliable result.

## What it does

- Three presets: Gemini Hydrogen high, Gemini Helium high and Gemini Helium xhigh.
- Inputs for cost per attempt, pass-all-5 rate and tasks per day.
- Live cost per reliable completion, daily spend and reliable completions per day.
- A verdict comparing the current selection with Helium high.

## How to run

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Formula

```
cost per reliable completion = cost per attempt / pass rate
daily spend                  = cost per attempt * tasks per day
reliable completions per day = tasks per day * pass rate
```

The pass rate is a fraction (48% = 0.48). Each task is assumed to get one attempt.

| Preset | Pass-all-5 | Cost per attempt | Cost per reliable completion |
|---|---|---|---|
| Gemini Hydrogen high | 44% | $0.64 | $1.45 |
| Gemini Helium high | 48% | $0.52 | $1.08 |
| Gemini Helium xhigh | 52% | $0.83 | $1.60 |

The last column is calculated by this demo from the two published columns.

## Data source

Preset pass-all-5 rates and costs per attempt are published Zapier AutomationBench data, as reported alongside Google's Gemini Helium launch on 18 December 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ and https://employed-ai.com/articles/gemini-helium-ai-agent-costs-everyday-tasks/ Custom values are demo inputs, not benchmark results.

Pass-all-5 means a task passed in all five runs. Treating it as the success rate of a single attempt is a deliberately strict reliability proxy, not a measured retry cost.

## Images

![Calculator at the Gemini Helium high preset: $1.08 per reliable completion](screenshots/helium-high.png)

![Calculator at the Gemini Helium xhigh preset: $1.60 per reliable completion](screenshots/helium-xhigh.png)
