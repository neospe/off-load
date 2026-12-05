# Indonesian multi-label hate speech and abusive language

Loader: `off_load.loader.id_hate2` · Languages: Indonesian (`id`)

**Reference:** Muhammad Okky Ibrohim and Indra Budi (2019). *Multi-label Hate Speech and Abusive Language Detection in Indonesian Twitter*. Proceedings of the Third Workshop on Abusive Language Online, pages 46–57. <https://aclanthology.org/W19-3506>

## Load

```python
from off_load.loader import id_hate2

data = id_hate2()
```

Default paths, relative to the working directory:

- `data/id/id-multi-label-hate-speech-and-abusive-language-detection/re_dataset.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | neither | 0 (none) | 0 (none) |
| `1` | hate speech or abusive | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The label is `1` if either `HS` or `Abusive` is set. Target, category and strength columns aren't returned.
