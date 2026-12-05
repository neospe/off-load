# PolEval 2019 Task 6

Loader: `off_load.loader.pl_poleval19` · Languages: Polish (`pl`)

**Reference:** Michal Ptaszynski, Agata Pieciukiewicz and Paweł Dybała (2019). *Results of the PolEval 2019 Shared Task 6: First Dataset and Open Shared Task for Automatic Cyberbullying Detection in Polish Twitter*. Proceedings of the PolEval 2019 Workshop. <https://ruj.uj.edu.pl/xmlui/handle/item/152265>

## Load

```python
from off_load.loader import pl_poleval19

data = pl_poleval19()
```

Default paths, relative to the working directory:

- `data/pl/PolEval_2019/data/training_set_texts.txt`
- `data/pl/PolEval_2019/data/training_set_tags.txt`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not harmful | 0 (none) | — |
| `1` | harmful | 1 (offense) | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Loads the training set of subtask 6.1. Labels are returned as strings.
- `@anonymized_account` is replaced by `@USER`.
