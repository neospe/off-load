# Jigsaw Toxic Comment Classification (via DeLFT)

Loader: `off_load.loader.en_delft` · Languages: English (`en`)

**Size:** about 160k training comments plus the scored part of the test set (about 64k)  
**Source:** <https://github.com/kermitt2/delft/tree/master/data/textClassification/toxic>  
**Reference:** Jigsaw and Google Conversation AI (2018), *Toxic Comment Classification Challenge*, Kaggle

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
- The files are loaded from the copy in the [DeLFT](https://github.com/kermitt2/delft) repository.
- Toxicity here is a broad category (it includes e.g. obscenity without a target), so it doesn't match the offense definitions of other datasets one to one.
