# RuEthnoHate

Loader: `off_load.loader.ru_hate3` · Languages: Russian (`ru`)

**Reference:** Ekaterina Pronoza, Polina Panicheva, Olessia Koltsova and Paolo Rosso (2021). *Detecting ethnicity-targeted hate speech in Russian social media texts*. Information Processing & Management. <https://doi.org/10.1016/j.ipm.2021.102674>

## Load

```python
from off_load.loader import ru_hate3

data = ru_hate3()
```

Default paths, relative to the working directory:

- `data/ru/RuEthnoHate/RuEthnoHate.json`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `-1` | negative | — | — |
| `0` | neutral | 0 (none) | 0 (none) |
| `1` | positive | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The labels describe attitudes towards ethnic groups, not offensiveness. `-1` isn't in the mappings, and `1` (positive) maps to the offensive class, so don't use the mappings for this dataset.
