# Malignant Comment Classification

Loader: `off_load.loader.en_malignant` · Languages: English (`en`)

**Size:** about 160k comments

## Load

```python
from off_load.loader import en_malignant

data = en_malignant()
```

Default paths, relative to the working directory:

- `data/en/MalignantCommentClassification/train.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `malignant` |  | 1 (offense) | 3 (insult) |
| `highly_malignant` |  | 1 (offense) | 4 (hate) |
| `rude` | profanity | 1 (offense) | 3 (insult) |
| `threat` |  | 1 (offense) | 4 (hate) |
| `loathe` |  | 1 (offense) | 4 (hate) |
| `normal` |  | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Threats are well annotated but rare (about 400).
- Profanity (`rude`) alone is rare too (about 300).
- `malignant` and `highly_malignant` act as umbrella categories; about 5,000 examples are only labeled `malignant`.
- The original `abuse` class isn't compatible with abuse in other datasets and is returned as `malignant`.
