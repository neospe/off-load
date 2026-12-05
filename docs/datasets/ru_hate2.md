# Russian Language Toxic Comments

Loader: `off_load.loader.ru_hate2` · Languages: Russian (`ru`)

**Source:** <https://www.kaggle.com/datasets/blackmoon/russian-language-toxic-comments>  
**Reference:** Анатолий Бельчиков (2019). *Russian Language Toxic Comments*. Kaggle. <https://www.kaggle.com/datasets/blackmoon/russian-language-toxic-comments>

## Load

```python
from off_load.loader import ru_hate2

data = ru_hate2()
```

Default paths, relative to the working directory:

- `data/ru/Russian Language Toxic Comments/labeled.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | non-toxic | 0 (none) | 0 (none) |
| `1` | toxic | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Comments from 2ch.hk and pikabu.ru.
