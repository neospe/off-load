# Large-scale hate speech (English/Turkish)

Loader: `off_load.loader.largescale_hate` · Languages: English (`en`), Turkish (`tr`)

**Reference:** Cagri Toraman, Furkan Şahinuç and Eyup Yilmaz (2022). *Large-Scale Hate Speech Detection with Cross-Domain Transfer*. Proceedings of the Thirteenth Language Resources and Evaluation Conference, pages 2215–2225. <https://aclanthology.org/2022.lrec-1.238>

## Load

```python
from off_load.loader import largescale_hate

data_en = largescale_hate('en')
data_tr = largescale_hate('tr')
```

Default paths, relative to the working directory:

- `data/multi/en, tr/largescale-hatespeech/hate_speech_dataset-tweets.jsonl`
- `data/multi/en, tr/largescale-hatespeech/hate_speech_dataset.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | normal | 0 (none) | 0 (none) |
| `1` | offensive | 1 (offense) | 1 (spam) |
| `2` | hate | — | 2 (profanity) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Texts come from a separate JSON Lines file of tweets, matched to the label file by tweet ID; tweets without a label are skipped.
- Label `2` (hate) isn't in the binary mapping, and the multi-class mapping treats `2` as profanity; map it yourself if you need it.
