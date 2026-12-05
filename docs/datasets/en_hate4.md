# Founta et al. Twitter abusive behavior

Loader: `off_load.loader.en_hate4` · Languages: English (`en`)

**Source:** <https://dataverse.mpi-sws.org/dataset.xhtml?persistentId=doi:10.5072/FK2/ZDTEMN>  
**Reference:** Antigoni Founta, Constantinos Djouvas, Despoina Chatzakou, Ilias Leontiadis, Jeremy Blackburn, Gianluca Stringhini, Athena Vakali, Michael Sirivianos and Nicolas Kourtellis (2018). *Large Scale Crowdsourcing and Characterization of Twitter Abusive Behavior*. Proceedings of the International AAAI Conference on Web and Social Media. <https://doi.org/10.1609/icwsm.v12i1.14991>

## Load

```python
from off_load.loader import en_hate4

data = en_hate4()
```

Default paths, relative to the working directory:

- `data/en/founta-corpus/hatespeechtwitter-tweets.csv`
- `data/en/founta-corpus/hatespeechtwitter.tsv`
- `data/en/re-labelings/founta-corpus-profanity-predicted-edit.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `normal` |  | 0 (none) | 0 (none) |
| `hateful` |  | 1 (offense) | 4 (hate) |
| `spam` |  | 1 (offense) | 1 (spam) |
| `profanity` | undirected profanity (re-labeled) | 1 (offense) | 2 (profanity) |
| `insult` | insult targeted at someone (re-labeled) | 1 (offense) | 3 (insult) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The original `abusive` class is dropped and replaced by a re-labeled version from `data/en/re-labelings/founta-corpus-profanity-predicted-edit.csv`, which splits it into undirected profanity (`PROF` in the file, e.g. a plain "shit!") and insults targeted at someone (`NONE` in the file, which may also contain profanity). The loader returns them as `profanity` and `insult`.
