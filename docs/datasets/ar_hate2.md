# Corpus of offensive language in Arabic

Loader: `off_load.loader.ar_hate2` · Languages: Arabic (`ar`)

**Reference:** Azalden Alakrot, Liam Murray and Nikola S. Nikolov (2018). *Dataset Construction for the Detection of Anti-Social Behaviour in Online Communication in Arabic*. Procedia Computer Science. <https://doi.org/10.1016/j.procs.2018.10.473>

## Load

```python
from off_load.loader import ar_hate2

data = ar_hate2()
```

Default paths, relative to the working directory:

- `data/ar/Corpus_of_offensive_language_in_Arabic/LabeledDataset.xlsx`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `N` | not offensive | — | — |
| `P` | offensive | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The label is the majority vote of three annotators. For replies, the reply text is used.
- `N` and `P` aren't in the mappings.
