# OffensEval 2019 (OLID training set)

Loader: `off_load.loader.en_offense19` · Languages: English (`en`)

**Reference:** Marcos Zampieri, Shervin Malmasi, Preslav Nakov, Sara Rosenthal, Noura Farra and Ritesh Kumar (2019). *SemEval-2019 Task 6: Identifying and Categorizing Offensive Language in Social Media (OffensEval)*. Proceedings of the 13th International Workshop on Semantic Evaluation, pages 75–86. <https://aclanthology.org/S19-2010>

## Load

```python
from off_load.loader import en_offense19

data = en_offense19()
```

Default paths, relative to the working directory:

- `data/en/OffensEval-2019/offenseval-training-v1.tsv`
- `data/en/re-labelings/OffensEval-2019-profanity-predicted-edit.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `NOT` | not offensive | 0 (none) | 0 (none) |
| `profanity` | undirected profanity (re-labeled) | 1 (offense) | 2 (profanity) |
| `insult` | insult targeted at someone (re-labeled) | 1 (offense) | 3 (insult) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The original `OFF` class is dropped and replaced by a re-labeled version from `data/en/re-labelings/OffensEval-2019-profanity-predicted-edit.csv`, split into profanity and insults as in [en_hate4](en_hate4.md).
- Subtasks B (targeted/untargeted) and C (target type) aren't returned.
