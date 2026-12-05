# SMS Spam Collection

Loader: `off_load.loader.en_spam1` · Languages: English (`en`)

**Reference:** Tiago A. Almeida, José María G. Hidalgo and Akebo Yamakami (2011). *Contributions to the study of SMS spam filtering*. Proceedings of the 11th ACM symposium on Document engineering. <https://doi.org/10.1145/2034691.2034742>

## Load

```python
from off_load.loader import en_spam1

data = en_spam1()
```

Default paths, relative to the working directory:

- `data/spam/smsspamcollection/SMSSpamCollection.txt`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `spam` |  | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Only spam messages are returned; the `ham` messages are skipped.
