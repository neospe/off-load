# Portuguese Hate Speech Dataset

Loader: `off_load.loader.pt_hate2` · Languages: Portuguese (`pt`)

**Reference:** Paula Fortuna, João Rocha da Silva, Juan Soler-Company, Leo Wanner and Sérgio Nunes (2019). *A Hierarchically-Labeled Portuguese Hate Speech Dataset*. Proceedings of the Third Workshop on Abusive Language Online, pages 94–104. <https://aclanthology.org/W19-3510>

## Load

```python
from off_load.loader import pt_hate2

data = pt_hate2()
```

Default paths, relative to the working directory:

- `data/pt/Portuguese-Hate-Speech-Dataset/2019-05-28_portuguese_hate_speech_binary_classification.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not hate speech | 0 (none) | 0 (none) |
| `1` | hate speech | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Uses the combined binary label `hatespeech_comb`.
