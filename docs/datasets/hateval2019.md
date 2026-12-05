# HatEval 2019

Loader: `off_load.loader.hateval2019` · Languages: English (`en`), Spanish (`es`)

**Reference:** Valerio Basile, Cristina Bosco, Elisabetta Fersini, Debora Nozza, Viviana Patti, Francisco Manuel Rangel Pardo, Paolo Rosso and Manuela Sanguinetti (2019). *SemEval-2019 Task 5: Multilingual Detection of Hate Speech Against Immigrants and Women in Twitter*. Proceedings of the 13th International Workshop on Semantic Evaluation, pages 54–63. <https://aclanthology.org/S19-2007>

## Load

```python
from off_load.loader import hateval2019

data_en = hateval2019('en')
data_es = hateval2019('es')
```

Default paths, relative to the working directory:

- `data/multi/en, es/hateval2019/hateval2019_<lang>_train.csv`
- `data/multi/en, es/hateval2019/hateval2019_<lang>_dev.csv`
- `data/multi/en, es/hateval2019/hateval2019_<lang>_test.csv`

`<lang>` is the language code passed to the loader.

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not hate speech | 0 (none) | 0 (none) |
| `1` | hate speech | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Train, dev and test sets are concatenated.
- Only the `HS` column is used; target range and aggressiveness aren't returned.
