# HateXplain

Loader: `off_load.loader.en_hatexplain` · Languages: English (`en`)

**Size:** about 20k posts  
**Reference:** Mathew et al. (2021), *HateXplain: A Benchmark Dataset for Explainable Hate Speech Detection*, AAAI

## Load

```python
from off_load.loader import en_hatexplain

data = en_hatexplain()
```

Default paths, relative to the working directory:

- `data/en/HateXplain/HateXplain/Data/dataset.json`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `hatespeech` |  | 1 (offense) | 4 (hate) |
| `offensive` | roughly corresponds to profanity | 1 (offense) | 2 (profanity) |
| `normal` |  | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The label is the majority vote of the three annotators; posts without a majority are skipped.
- The text is rebuilt by joining the post tokens with spaces.
