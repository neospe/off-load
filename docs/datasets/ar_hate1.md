# Aljazeera deleted comments

Loader: `off_load.loader.ar_hate1` · Languages: Arabic (`ar`)

**Reference:** Hamdy Mubarak, Kareem Darwish and Walid Magdy (2017). *Abusive Language Detection on Arabic Social Media*. Proceedings of the First Workshop on Abusive Language Online, pages 52–56. <https://aclanthology.org/W17-3008>

## Load

```python
from off_load.loader import ar_hate1

data = ar_hate1()
```

Default paths, relative to the working directory:

- `data/ar/Aljazeera Deleted Comments/AJCommentsClassification-CF.xlsx`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | clean | 0 (none) | 0 (none) |
| `1` | offensive or obscene | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The original labels `-1` (offensive) and `-2` (obscene) are merged into `1`.
