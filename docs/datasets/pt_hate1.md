# OffComBR

Loader: `off_load.loader.pt_hate1` · Languages: Portuguese (`pt`)

**Size:** 2,290 comments (OffComBR-2 and OffComBR-3)  
**Reference:** de Pelle & Moreira (2017), *Offensive Comments in the Brazilian Web: A Dataset and Baseline Results*, BraSNAM

## Load

```python
from off_load.loader import pt_hate1

data = pt_hate1()
```

Default paths, relative to the working directory:

- `data/pt/OffComBR/OffComBR2.csv`
- `data/pt/OffComBR/OffComBR3.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not offensive | 0 (none) | 0 (none) |
| `1` | offensive | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Both versions of the corpus are concatenated, so some comments appear twice.
