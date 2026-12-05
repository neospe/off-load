# HateScore (Korean)

Loader: `off_load.loader.ko_hatescore` · Languages: Korean (`ko`)

**Size:** about 11k comments

## Load

```python
from off_load.loader import ko_hatescore

data = ko_hatescore()
```

Default paths, relative to the working directory:

- `data/ko/hatescore-korean-hate-speech/HateScore.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `혐오발언` | hate speech | — | — |
| `Clean` | clean | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Uses the `macrolabel` column. Neither label is in the mappings.
