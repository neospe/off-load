# OffensEval 2020 (SOLID test sets)

Loader: `off_load.loader.en_offense20` · Languages: English (`en`)

**Size:** SemEval test set plus extended test set  
**Reference:** Zampieri et al. (2020), *SemEval-2020 Task 12: Multilingual Offensive Language Identification in Social Media (OffensEval 2020)*, SemEval

## Load

```python
from off_load.loader import en_offense20

data = en_offense20()
```

Default paths, relative to the working directory:

- `data/en/OffensEval-2020/SOLID/semeval_test/test_a_tweets.tsv`
- `data/en/OffensEval-2020/SOLID/semeval_test/test_a_labels.csv`
- `data/en/OffensEval-2020/SOLID/extended_test/test_a_tweets_all.tsv`
- `data/en/OffensEval-2020/SOLID/extended_test/test_a_labels_all.csv`
- `data/en/re-labelings/SOLID-testdata-profanity-predicted-edit.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `NOT` | not offensive | 0 (none) | 0 (none) |
| `profanity` | undirected profanity (re-labeled) | 1 (offense) | 2 (profanity) |
| `insult` | insult targeted at someone (re-labeled) | 1 (offense) | 3 (insult) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Loads the SemEval and the extended test sets of SOLID, subtask A. The `OFF` class is dropped and replaced by a re-labeled version from `data/en/re-labelings/SOLID-testdata-profanity-predicted-edit.csv`, split into profanity and insults as in [en_hate4](en_hate4.md).
