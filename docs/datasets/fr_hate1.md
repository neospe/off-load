# help_dicrah

Loader: `off_load.loader.fr_hate1` · Languages: French (`fr`)

**Size:** about 4,000 tweets

## Load

```python
from off_load.loader import fr_hate1

data = fr_hate1()
```

Default paths, relative to the working directory:

- `data/fr/help_dicrah/data/tweets_labeled_4k_cleaned.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `N` | neutral | — | — |
| `S` | violent | — | — |
| `H` | racist | — | — |
| `SH` | violent and racist | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Tweets labeled `ENG` (English, not categorized) and `PUB` (spam) are skipped.
- None of the labels are in the mappings.
