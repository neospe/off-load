# HASOC 2020

Loader: `off_load.loader.hasoc2020` · Languages: German (`de`), English (`en`), Hindi (`hi`)

**Reference:** Thomas Mandl, Sandip Modha, Gautam Kishore Shahi, Amit Kumar Jaiswal, Durgesh Nandini, Daksh Patel, Prasenjit Majumder and Johannes Schäfer (2020). *Overview of the HASOC track at FIRE 2020: Hate Speech and Offensive Content Identification in Indo-European Languages*. Working Notes of FIRE 2020, CEUR Workshop Proceedings 2826, pages 87–111. <https://ceur-ws.org/Vol-2826/T2-1.pdf>

## Load

```python
from off_load.loader import hasoc2020

data_de = hasoc2020('de')
data_en = hasoc2020('en')
data_hi = hasoc2020('hi')
```

Default paths, relative to the working directory:

- `data/multi/de, en, hi/hasoc-2020/hasoc_2020_<lang>_train_new.xlsx`
- `data/multi/de, en, hi/hasoc-2020/hasoc_2020_<lang>_test_new.xlsx`

`<lang>` is the language code passed to the loader.

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `NOT` | not offensive | 0 (none) | 0 (none) |
| `HOF` | hate or offensive | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Uses subtask 1 (`task1`); the fine-grained subtask 2 labels (`PRFN`, `OFFN`, `HATE`) aren't returned.
- Train and test sets are concatenated.
- `HOF` isn't in the mappings.
