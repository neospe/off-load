# Offensive Greek Tweet Dataset (OffensEval 2020)

Loader: `off_load.loader.el_offense20` · Languages: Greek (`el`)

**Reference:** Zesis Pitenis, Marcos Zampieri and Tharindu Ranasinghe (2020). *Offensive Language Identification in Greek*. Proceedings of the Twelfth Language Resources and Evaluation Conference, pages 5113–5119. <https://aclanthology.org/2020.lrec-1.629>

## Load

```python
from off_load.loader import el_offense20

data = el_offense20()
```

Default paths, relative to the working directory:

- `data/el/offenseval2020-greek/offenseval-gr-training-v1/offenseval-gr-training-v1.tsv`
- `data/el/offenseval2020-greek/offenseval-gr-testsetv1/offenseval-gr-test-v1-combined.tsv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `OFF` | offensive | 1 (offense) | 2 (profanity) |
| `NOT` | not offensive | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Training and test sets are concatenated.
