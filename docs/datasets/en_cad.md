# Contextual Abuse Dataset (CAD)

Loader: `off_load.loader.en_cad` · Languages: English (`en`)

**Size:** about 23k Reddit posts (v1.1)  
**Source:** <https://doi.org/10.5281/zenodo.4881008>  
**Reference:** Vidgen et al. (2021), *Introducing CAD: the Contextual Abuse Dataset*, NAACL

## Load

```python
from off_load.loader import en_cad

data = en_cad()
```

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `Neutral` |  | — | — |
| `PersonDirectedAbuse` |  | — | — |
| `IdentityDirectedAbuse` |  | — | — |
| `AffiliationDirectedAbuse` |  | — | — |
| `CounterSpeech` |  | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Posts can have several labels, joined by commas in sorted order (e.g. `IdentityDirectedAbuse,PersonDirectedAbuse`).
- Uses the train, dev and test splits of v1.1 from Zenodo. The original split script removes the rare `Slur` label (slur-only posts become `Neutral`).
- Abuse was annotated in the context of the Reddit thread, which isn't part of the text, so some abusive posts read as neutral on their own.
- None of the labels are in the mappings.
