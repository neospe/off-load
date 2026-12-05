# Violentómetro online

Loader: `off_load.loader.es_hate2` · Languages: Spanish (`es`)

**Source:** <https://github.com/violentometro-online-team/violentometro-online>  
**Reference:** Violentómetro Online team (2020). *violentometro-online: Prototype to detect Spanish hate-speech against women online*. GitHub repository. <https://github.com/violentometro-online-team/violentometro-online>

## Load

```python
from off_load.loader import es_hate2

data = es_hate2()
```

Default paths, relative to the working directory:

- `data/es/violentometro-online/clean_comentarios_facebook.csv`
- `data/es/violentometro-online/comentarios1.csv`
- `data/es/violentometro-online/comentarios2.csv`
- `data/es/violentometro-online/comentarios3.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not offensive | 0 (none) | 0 (none) |
| `1` | offensive | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Combines Facebook comments with an excerpt of the MEX-A3T aggressiveness data.
