# Utility loaders

Besides the dataset loaders, `off_load.loader` has a few general-purpose loaders. None of them have
default paths: pass the files with `files=[...]`. All of them accept `local` and `silent` like the
[dataset loaders](usage.md#arguments).

## wordlist

```python
from off_load.loader import wordlist

words = wordlist(files=['data/wordlists/en.txt', 'data/wordlists/en-extra.txt'])
```

Reads one word or phrase per line from each file and returns the deduplicated list (in no particular
order). Useful for profanity and slur lists.

## relabel

```python
from off_load.loader import relabel

data = relabel(files=['data/en/re-labelings/founta-corpus-profanity-predicted-edit.csv'])
```

Reads a re-labeling file: a CSV indexed by tweet ID, with the text in the first column and the new
label in the third. The re-labeling files split a dataset's abusive class into undirected profanity
and insults targeted at someone:

| Label in file | Returned label |
|---|---|
| `PROF` | `profanity` |
| `NONE` | `insult` |

The dataset loaders that read these files ([en_hate4](datasets/en_hate4.md),
[en_offense19](datasets/en_offense19.md), [en_offense20](datasets/en_offense20.md)) translate the
labels the same way.

## debias_madlibs

```python
from off_load.loader import debias_madlibs

data = debias_madlibs(files=['data/unintended-ml-bias-analysis/unintended_ml_bias/eval_datasets/bias_madlibs_77k.csv'])
```

Reads the template-generated evaluation sets from Jigsaw's
[unintended-ml-bias-analysis](https://github.com/conversationai/unintended-ml-bias-analysis), used to
test whether a classifier treats identity terms as offensive. `BAD` (identity hate) is returned as
`hate`, `NOT_BAD` as `normal`.

!!! bug "Returns no data in 0.3.1"
    The label is compared with the line ending still attached, so every row is skipped and the loader
    returns an empty list.

## augmentations

```python
from off_load.loader import augmentations

data = augmentations(files=['backlog.json', 'germeval2018'])
```

Loads dataset-specific augmentations. The first file is a JSON backlog that maps augmentation IDs to
dataset names; each further entry is matched against those names, and the augmentations of every
match are read in the [GermEval format](datasets/de_germeval.md) from `data/hexis/augmentations/<id>.txt`.

## twint

```python
from off_load.loader import twint

data = twint(files=['scraped-tweets.csv'])
```

Reads CSV output of the [twint](https://github.com/twintproject/twint) Twitter scraper and returns
only the texts (`{'text': ...}`, no label) from its `tweet` column, skipping the malformed lines twint
sometimes writes.
