# MLMA hate speech

Loader: `off_load.loader.mlma_hate` · Languages: Arabic (`ar`), English (`en`), French (`fr`)

**Reference:** Nedjma Ousidhoum, Zizheng Lin, Hongming Zhang, Yangqiu Song and Dit-Yan Yeung (2019). *Multilingual and Multi-Aspect Hate Speech Analysis*. Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP), pages 4675–4684. <https://aclanthology.org/D19-1474>

## Load

```python
from off_load.loader import mlma_hate

data_ar = mlma_hate('ar')
data_en = mlma_hate('en')
data_fr = mlma_hate('fr')
```

Default paths, relative to the working directory:

- `data/multi/ar, en, fr/MLMA_hate_speech/hate_speech_mlma/<lang>_dataset.csv`

`<lang>` is the language code passed to the loader.

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `normal` |  | 0 (none) | 0 (none) |
| `offensive` |  | 1 (offense) | 2 (profanity) |
| `hateful` |  | 1 (offense) | 4 (hate) |
| `abusive` |  | — | — |
| `disrespectful` |  | — | — |
| `fearful` |  | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The label is the `sentiment` column, which can also hold combinations of these values (e.g. `offensive_disrespectful`). Combined values aren't in the mappings.
- Tweets containing `…` (truncated tweets) are skipped.
- The dataset has no real negative class beyond `normal`, which is rare.
