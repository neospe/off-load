# Jigsaw Toxic Comment Classification (via DeLFT)

Loader: `off_load.loader.en_delft` · Languages: English (`en`)

**Source:** <https://github.com/kermitt2/delft/tree/master/data/textClassification/toxic>  
**Reference:** cjadams, Jeffrey Sorensen, Julia Elliott, Lucas Dixon, Mark McDonald, nithum and Will Cukierski (2017). *Toxic Comment Classification Challenge*. Kaggle. <https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge>

## Load

```python
from off_load.loader import en_delft

data = en_delft()
```

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not toxic | 0 (none) | 0 (none) |
| `1` | toxic (any of the six categories) | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Wikipedia talk page comments, annotated for toxic, severe_toxic, obscene, threat, insult and identity_hate. The label is `1` if any of them is set.
- Test comments that weren't scored (all labels `-1`) are skipped.
- The training part is the same data as [en_malignant](en_malignant.md), under the original column names; don't combine the two.
- The files are loaded from the copy in the [DeLFT](https://github.com/kermitt2/delft) repository.
- Toxicity here is a broad category (it includes e.g. obscenity without a target), so it doesn't match the offense definitions of other datasets one to one.
