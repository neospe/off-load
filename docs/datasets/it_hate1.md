# Italian Hate Speech Corpus (IHSC)

Loader: `off_load.loader.it_hate1` · Languages: Italian (`it`)

**Size:** 6,928 tweets  
**Source:** <https://github.com/msang/hate-speech-corpus>  
**Reference:** Sanguinetti et al. (2018), *An Italian Twitter Corpus of Hate Speech against Immigrants*, LREC

## Load

```python
from off_load.loader import it_hate1

data = it_hate1()
```

Default paths, relative to the working directory:

- `data/it/Italian Hate Speech Corpus (IHSC)/IHSC-tweets.csv`
- `data/it/Italian Hate Speech Corpus (IHSC)/IHSC_ids.tsv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `yes` | hate speech | — | — |
| `no` | not hate speech | — | — |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- `label` is hate speech (yes/no), `label2` aggressiveness and `label3` offensiveness (weak/strong/no). Irony and stereotype annotations aren't returned.
- `yes` and `no` aren't in the mappings.
