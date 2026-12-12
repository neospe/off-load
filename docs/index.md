# off-load

**Python loaders for 43 hate speech and offensive language datasets in 18 languages.**

Every loader reads a dataset in its original layout and returns the same thing: a list of
`{'text': ..., 'label': ...}` dictionaries. Label mappings in `off_load.preproc` turn the
datasets' own label names into shared classes, so corpora with different annotation schemes can be
combined for training and evaluation. Background: [One interface for 43 hate speech datasets](https://neospe.github.io/notes/off-load/).

```python
from off_load.loader import en_hate1

data = en_hate1()
# [{'text': '...', 'label': 'offensive_language'}, ...]
```

## Install

```bash
pip install off-load
```

The package is on PyPI as [off-load](https://pypi.org/project/off-load/) and imported as `off_load`.
It needs Python 3.11 or newer.

Optional extras:

- `pip install "off-load[datalake]"` loads datasets from a MongoDB/GridFS data lake instead of the
  local file system (see [Usage](usage.md#loading-from-a-data-lake)).
- `pip install "autofit2[off-load]"` makes all loaders available in
  [autofit2](https://github.com/neospe/autofit2) configs.

## What's covered

| Languages | Datasets per language |
|---|---|
| English | 18 |
| Arabic, French, German, Italian, Portuguese, Russian, Spanish | 3 |
| Hindi, Indonesian, Turkish | 2 |
| Danish, Dutch, Greek, Korean, Marathi, Polish, Vietnamese | 1 |

Multilingual datasets count for each of their languages.

The [dataset catalog](datasets/index.md) lists every loader with its languages, size, labels and how
those labels map to the shared classes.

!!! note "The data itself is not included"
    off-load contains loaders, not data. Each dataset has to be downloaded from its original source,
    under that source's license. The loaders expect the files below `data/` in the working directory,
    following the layout of the original repositories; see [Usage](usage.md).

## Where it's used

- [autofit2](https://github.com/neospe/autofit2): few-shot text classification, uses off-load for its
  moderation configs.
- [augment](https://github.com/neospe/augment), [bpemb](https://github.com/neospe/bpemb) and
  [autofit](https://github.com/neospe/autofit).

The selection and re-labeling of some datasets follows the findings in Antypas &
Camacho-Collados (2023), *Robust Hate Speech Detection in Social Media: A Cross-Dataset Empirical
Evaluation* ([arXiv:2307.01680](https://arxiv.org/abs/2307.01680)).

off-load was formerly called `dataload`.
