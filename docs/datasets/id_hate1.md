# Indonesian hate speech detection (Alfina et al.)

Loader: `off_load.loader.id_hate1` · Languages: Indonesian (`id`)

**Size:** 713 tweets  
**Reference:** Alfina et al. (2017), *Hate Speech Detection in the Indonesian Language: A Dataset and Preliminary Study*, ICACSIS

## Load

```python
from off_load.loader import id_hate1

data = id_hate1()
```

Default paths, relative to the working directory:

- `data/id/id-hatespeech-detection/IDHSD_RIO_unbalanced_713_2017.txt`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `HS` | hate speech | — | — |
| `Non_HS` | not hate speech | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Neither label is in the mappings.
