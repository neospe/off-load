# Hate Speech Dataset from a White Supremacy Forum

Loader: `off_load.loader.en_hate3` · Languages: English (`en`)

**Source:** <https://github.com/aitor-garcia-p/hate-speech-dataset>  
**Reference:** Ona de Gibert, Naiara Perez, Aitor García-Pablos and Montse Cuadros (2018). *Hate Speech Dataset from a White Supremacy Forum*. Proceedings of the 2nd Workshop on Abusive Language Online (ALW2), pages 11–20. <https://aclanthology.org/W18-5102>

## Load

```python
from off_load.loader import en_hate3

data = en_hate3()
```

Default paths, relative to the working directory:

- `data/en/hate-speech-dataset/annotations_metadata.csv`
- `data/en/hate-speech-dataset/all_files`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `hate` |  | 1 (offense) | 4 (hate) |
| `noHate` |  | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Other labels in the annotation file (e.g. `relation`, `idk/skip`) are skipped.
