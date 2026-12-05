# CONAN

Loader: `off_load.loader.conan` · Languages: English (`en`), French (`fr`), Italian (`it`)

**Reference:** Yi-Ling Chung, Elizaveta Kuzmenko, Serra Sinem Tekiroglu and Marco Guerini (2019). *CONAN - COunter NArratives through Nichesourcing: a Multilingual Dataset of Responses to Fight Online Hate Speech*. Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics, pages 2819–2829. <https://aclanthology.org/P19-1271>

## Load

```python
from off_load.loader import conan

data_en = conan('en')
data_fr = conan('fr')
data_it = conan('it')
```

Default paths, relative to the working directory:

- `data/multi/en, fr, it/CONAN/CONAN/CONAN.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `1` | hate speech | 1 (offense) | 1 (spam) |
| `0` | counter-speech | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Each row pairs a hate speech text with a counter-speech response. The loader returns both, the hate speech as `1` and the counter-speech as `0`.
- Rows are filtered by language from their ID, and only one example is kept per hate speech ID and augmentation type (paraphrase or translation).
