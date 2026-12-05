# Russian inappropriate messages

Loader: `off_load.loader.ru_hate1` · Languages: Russian (`ru`)

**Source:** <https://www.kaggle.com/datasets/nigula/russianinappropriatemessages>  
**Reference:** Nikolay Babakov, Varvara Logacheva, Olga Kozlova, Nikita Semenov and Alexander Panchenko (2021). *Detecting Inappropriate Messages on Sensitive Topics that Could Harm a Company's Reputation*. Proceedings of the 8th Workshop on Balto-Slavic Natural Language Processing, pages 26–36. <https://aclanthology.org/2021.bsnlp-1.4>

## Load

```python
from off_load.loader import ru_hate1

data = ru_hate1()
```

Default paths, relative to the working directory:

- `data/ru/russian-inappropriate-messages/train.csv`
- `data/ru/russian-inappropriate-messages/test.csv`
- `data/ru/russian-inappropriate-messages/val.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | appropriate | 0 (none) | 0 (none) |
| `1` | inappropriate | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Only human-labeled rows are used. The label is 1 if the `inappropriate` score is above 0.
- The sensitive-topic columns (crime, drugs, politics, religion, …) aren't returned.
