# GermEval and HaSpeeDe (tab-separated format)

Loader: `off_load.loader.de_germeval` · Languages: German (`de`), Italian (`it`)

**Size:** depends on the files passed  
**Reference:** Wiegand et al. (2018), *Overview of the GermEval 2018 Shared Task on the Identification of Offensive Language*, GermEval

## Load

```python
from off_load.loader import de_germeval

data = de_germeval(files=['data/de/germeval2018/germeval2018.training.txt'])
```

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `OTHER` | not offensive | 0 (none) | 0 (none) |
| `OFFENSE` | offensive | 1 (offense) | 2 (profanity) |
| `PROFANITY` | (fine-grained) | 1 (offense) | 2 (profanity) |
| `INSULT` | (fine-grained) | 1 (offense) | 3 (insult) |
| `ABUSE` | (fine-grained) | 1 (offense) | 4 (hate) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- A generic loader for the tab-separated GermEval format. It has no default paths: pass the files with `files=[...]`.
- It handles 2 to 5 columns: `text, label`; `id, text, label`; `text, label, label2`; `id, text, label, label2`; `text, label, label2, label3`; `id, text, label, label2, label3`. The coarse label goes to `label`, fine-grained labels to `label2`.
- The same format is used by HaSpeeDe 2020 (Italian), which this loader reads as well.
