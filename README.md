**English** · [Français](GUIDE.fr.md) · [Nederlands](GUIDE.nl.md) · [Tiếng Việt](GUIDE.vi.md)

# Machine Learning with Python

**Kim Phuc Tran** · MADIS · Université de Lille · ENSAIT · GEMTEX

**[Lecture notes · PDF · 167 p.](lecture-notes.pdf)**  ·  [Slides · 298](slides.pdf)  ·  [Run in Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/inspection.ipynb)

## Which rolls should we inspect?

A model estimates an 18% chance that a roll is defective. Would you inspect it? Before you choose, ask what a missed defect costs compared with an unnecessary inspection.

[Which rolls should we inspect?](notebooks/inspection.ipynb)  ·  [Run in Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/inspection.ipynb)

## Reading guide

| PDF pages | What to investigate |
| --- | --- |
| 14–28 | How do we keep information from the test set out of model selection? |
| 30–47 | Which baseline is fair, and when should a change in a time series trigger an alarm? |
| 49–71 | How do neural networks and language models represent their inputs? |
| 73–98 | Can we trust a probability estimate enough to act on it? Who can intervene? |
| 100–167 | Check the derivations, compare metrics and document a decision. |

## Practical work

Derive the cost threshold, then compare six inspection policies on simulated production batches. Select your rule before looking at the test batches.

[Doctoral laboratory](notebooks/doctoral-lab.ipynb)  ·  [Run in Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/doctoral-lab.ipynb)

The main notebook has 129 required numerical checks. The optional CNN example runs only if TensorFlow is available.

## Run locally

Open a fresh Python 3.12 environment in the repository folder. Run each notebook from the first cell down. The PDFs and notebooks are in English.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

## Project history

My work on industrial monitoring in 2016–2023 shaped how I teach the step from a probability estimate to a decision. For the 2026–2027 release, I prepared a Python exercise in which students weigh the cost of missing a fabric defect against the cost of inspecting a roll.

— Kim Phuc Tran

[Academic website](https://sites.google.com/view/kim-phuc-tran)  ·  [Python for Research](https://github.com/kimphuctran/python-for-research)
