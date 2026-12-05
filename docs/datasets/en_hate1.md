# Hate Speech and Offensive Language (Davidson et al.)

Loader: `off_load.loader.en_hate1` · Languages: English (`en`)

**Source:** <https://github.com/t-davidson/hate-speech-and-offensive-language>  
**Reference:** Thomas Davidson, Dana Warmsley, Michael Macy and Ingmar Weber (2017). *Automated Hate Speech Detection and the Problem of Offensive Language*. Proceedings of the International AAAI Conference on Web and Social Media. <https://doi.org/10.1609/icwsm.v11i1.14955>

## Load

```python
from off_load.loader import en_hate1

data = en_hate1()
```

Default paths, relative to the working directory:

- `data/en/hate-speech-and-offensive-language/data/labeled_data.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `hate_speech` |  | 1 (offense) | 4 (hate) |
| `offensive_language` |  | 1 (offense) | 2 (profanity) |
| `neither` |  | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).
