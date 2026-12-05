# Malignant Comment Classification

Loader: `off_load.loader.en_malignant` · Languages: English (`en`)

**Source:** <https://www.kaggle.com/datasets/surekharamireddy/malignant-comment-classification>  
**Reference:** Surekha Ramireddy (2020). *Malignant Comment Classification*. Kaggle. <https://www.kaggle.com/datasets/surekharamireddy/malignant-comment-classification>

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

- A renamed copy of the training set of the Jigsaw Toxic Comment Classification Challenge: the same Wikipedia talk page comments and IDs, with the columns toxic, severe_toxic, obscene, threat, insult and identity_hate renamed to malignant, highly_malignant, rude, threat, abuse and loathe. Don't combine it with [en_delft](en_delft.md), whose training part is the same data.
- Threats are well annotated but rare.
- Profanity (`rude`) alone is rare too.
- `malignant` and `highly_malignant` act as umbrella categories; some examples are only labeled `malignant`.
- `abuse` (Jigsaw's insult) isn't compatible with abuse in other datasets and is returned as `malignant`.
