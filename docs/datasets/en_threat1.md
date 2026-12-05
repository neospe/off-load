# Threatening in English (Muschalik)

Loader: `off_load.loader.en_threat1` · Languages: English (`en`)

**Reference:** Julia Muschalik (2018). *Threatening in English*. Pragmatics & Beyond New Series 284, John Benjamins. <https://doi.org/10.1075/pbns.284>

## Load

```python
from off_load.loader import en_threat1

data = en_threat1()
```

Default paths, relative to the working directory:

- `data/hexis/hexis-english-threats/hexis-english-threats.txt`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `OFFENSE` | offensive | 1 (offense) | 2 (profanity) |
| `THREAT` | threat (in `label2`) | 1 (offense) | 4 (hate) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- All examples are offensive threats: `label` is the offense label, `label2` the threat label.
