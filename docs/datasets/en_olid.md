# OLID (test set)

Loader: `off_load.loader.en_olid` · Languages: English (`en`)

**Size:** 860 tweets (level A test set)  
**Reference:** Zampieri et al. (2019), *Predicting the Type and Target of Offensive Posts in Social Media*, NAACL

## Load

```python
from off_load.loader import en_olid

data = en_olid()
```

Default paths, relative to the working directory:

- `data/en/OLIDv1.0/testset-levela.tsv`
- `data/en/OLIDv1.0/labels-levela.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `OFF` | offensive | 1 (offense) | 2 (profanity) |
| `NOT` | not offensive | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Loads the level A test set; the training set is covered by [en_offense19](en_offense19.md).
