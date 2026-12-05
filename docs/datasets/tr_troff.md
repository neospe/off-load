# TrOff

Loader: `off_load.loader.tr_troff` · Languages: Turkish (`tr`)

**Size:** about 36k tweets

## Load

```python
from off_load.loader import tr_troff

data = tr_troff()
```

Default paths, relative to the working directory:

- `data/tr/troff/troff-v1.0.tsv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `non` | not offensive | — | — |
| `prof` | profanity | — | — |
| `grp` | offensive, targeting a group | — | — |
| `ind` | offensive, targeting an individual | — | — |
| `oth` | offensive, other target | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The lowercase labels aren't in the mappings.
