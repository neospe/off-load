# DALC (Dutch Abusive Language Corpus)

Loader: `off_load.loader.nl_dalc` · Languages: Dutch (`nl`)

**Reference:** Ward Ruitenbeek, Victor Zwart, Robin Van Der Noord, Zhenja Gnezdilov and Tommaso Caselli (2022). *"Zo Grof !": A Comprehensive Corpus for Offensive and Abusive Language in Dutch*. Proceedings of the Sixth Workshop on Online Abuse and Harms (WOAH), pages 40–56. <https://aclanthology.org/2022.woah-1.5>

## Load

```python
from off_load.loader import nl_dalc

data = nl_dalc()
```

Default paths, relative to the working directory:

- `data/nl/DALC/v2.0/data/DALC-2_train-tweets.jsonl`
- `data/nl/DALC/v2.0/data/DALC-2_train.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not abusive or offensive | 0 (none) | 0 (none) |
| `1` | abusive or offensive | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- The label is `1` if either the abusive or the offensive annotation isn't `NOT`.
- Texts come from a JSON Lines file of tweets, matched to the labels by tweet ID.
