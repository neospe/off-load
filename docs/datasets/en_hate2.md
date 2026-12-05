# Hateful Symbols or Hateful People? (Waseem & Hovy)

Loader: `off_load.loader.en_hate2` · Languages: English (`en`)

**Source:** <https://github.com/zeerakw/hatespeech>  
**Reference:** Zeerak Waseem and Dirk Hovy (2016). *Hateful Symbols or Hateful People? Predictive Features for Hate Speech Detection on Twitter*. Proceedings of the NAACL Student Research Workshop, pages 88–93. <https://aclanthology.org/N16-2013>

## Load

```python
from off_load.loader import en_hate2

data = en_hate2()
```

Default paths, relative to the working directory:

- `data/en/AutomaticDetectionofHateSpeech/hatespeech.csv`
- `data/en/hatespeech/NAACL_SRW_2016.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `none` | not racist or sexist | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Only the negative class is returned: the `racism` and `sexism` labels are inconsistent and are excluded.
- The `none` class contains hard examples close to offensive language, which makes it useful as difficult negatives.
- Tweet texts are read from the [AutomaticDetectionofHateSpeech](https://github.com/amyhemmeter/AutomaticDetectionofHateSpeech) repository, labels from the original.
