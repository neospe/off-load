# DKhate (OffensEval 2020 Danish)

Loader: `off_load.loader.da_dkhate` · Languages: Danish (`da`)

**Size:** about 3,600 comments  
**Reference:** Sigurbergsson & Derczynski (2020), *Offensive Language and Hate Speech Detection for Danish*, LREC

## Load

```python
from off_load.loader import da_dkhate

data = da_dkhate()
```

Default paths, relative to the working directory:

- `data/da/dkhate/oe20da_data/offenseval-da-training-v1.tsv`
- `data/da/dkhate/oe20da_data/offenseval-da-test-v1.tsv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `OFF` | offensive | 1 (offense) | 2 (profanity) |
| `NOT` | not offensive | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Training and test sets are concatenated.
