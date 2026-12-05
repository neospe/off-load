# HaterNet

Loader: `off_load.loader.es_hate1` · Languages: Spanish (`es`)

**Size:** 6,000 tweets  
**Source:** <https://zenodo.org/record/2592149>  
**Reference:** Pereira-Kohatsu et al. (2019), *Detecting and Monitoring Hate Speech in Twitter*, Sensors

## Load

```python
from off_load.loader import es_hate1

data = es_hate1()
```

Default paths, relative to the working directory:

- `data/es/HaterNet/labeled_corpus_6K.txt`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not offensive | 0 (none) | 0 (none) |
| `1` | offensive | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).
