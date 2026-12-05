# CONSTRAINT 2021 hostile posts (Hindi)

Loader: `off_load.loader.hi_constraint` · Languages: Hindi (`hi`)

**Reference:** Mohit Bhardwaj, Md Shad Akhtar, Asif Ekbal, Amitava Das and Tanmoy Chakraborty (2020). *Hostility Detection Dataset in Hindi*. arXiv:2011.03588. <https://arxiv.org/abs/2011.03588>

## Load

```python
from off_load.loader import hi_constraint

data = hi_constraint()
```

Default paths, relative to the working directory:

- `data/hi/Constraint_AAAI2021/constraint_Hindi_Train.xlsx`
- `data/hi/Constraint_AAAI2021/Constraint_Hindi_Valid.xlsx`
- `data/hi/Constraint_AAAI2021/Test Set Complete.xlsx`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `non-hostile` |  | — | — |
| `hate` |  | 1 (offense) | 4 (hate) |
| `offensive` |  | 1 (offense) | 2 (profanity) |
| `fake` |  | — | — |
| `defamation` |  | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Posts can have several labels, joined by commas (e.g. `hate,offensive`); only single labels are covered by the mappings.
- Train, validation and test sets are concatenated.
