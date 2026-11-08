# MT Quality Scorer

Score machine-translated text against a reference translation with **BLEU** and **chrF**, and flag the segments that need human review.

Built on [sacreBLEU](https://github.com/mjpost/sacrebleu), the standard implementation used in MT research and vendor evaluation.

## What it does

- Computes corpus-level BLEU and chrF for a batch of MT segments against human reference translations
- Computes chrF per segment so you can find the weakest sentences
- Marks any segment scoring under 50 chrF as `<-- REVIEW`

## Quick start

1. Open [Google Colab](https://colab.research.google.com) and create a new notebook.
2. Paste the contents of [`mt quality scorer`](./mt%20quality%20scorer) into a cell.
3. Replace `mt_output` and `reference` with your own parallel lists.
4. Run it.

The first cell installs `sacrebleu`; no API keys are needed and no text leaves the notebook.

## Input format

Two lists, same length, same order:

```python
mt_output = [
    "The device must be checked before each use.",
    "Do not use if damage is visible on the housing.",
]

reference = [
    "The device must be inspected before every use.",
    "Do not use if the housing shows visible damage.",
]
```

Each item is one segment (sentence or short paragraph). Keep segments aligned 1:1 with the reference.

## Output

```text
Corpus BLEU:  62.41
Corpus chrF:  78.93

Per-segment chrF (lower = worse, flag anything under ~50):
[0]  71.2  The device must be checked before each use.
[1]  48.6  Do not use if damage is visible on the housing.  <-- REVIEW
```

## Reading the scores

- **BLEU** rewards exact n-gram overlap. It is sensitive to word order and morphology, which makes it harsh on inflected languages such as Polish.
- **chrF** compares character n-grams. It correlates better with human judgement for morphologically rich languages and is the more useful signal for translation QA.
- Scores are only comparable within the same language pair, reference set and tokenization. Do not compare a Polish BLEU against an English BLEU.
- The `50` review threshold is a heuristic, not a standard. Calibrate it on a sample you have already reviewed.

## Limitations

- Quality depends entirely on the reference translation; a weak reference produces misleading scores.
- Corpus scores are dominated by long segments; check per-segment output as well.
- BLEU/chrF measure surface similarity, not meaning. A fluent paraphrase can score low.
- Reference-based only — no reference-free (QE) scoring.
- Lists must be aligned; a missing segment silently shifts every score after it.
