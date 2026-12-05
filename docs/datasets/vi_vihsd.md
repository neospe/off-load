# ViHSD

Loader: `off_load.loader.vi_vihsd` · Languages: Vietnamese (`vi`)

**Reference:** Son T. Luu, Kiet Van Nguyen and Ngan Luu-Thuy Nguyen (2021). *A Large-Scale Dataset for Hate Speech Detection on Vietnamese Social Media Texts*. Advances and Trends in Artificial Intelligence (IEA/AIE 2021), Lecture Notes in Computer Science. <https://doi.org/10.1007/978-3-030-79457-6_35>

## Load

```python
from off_load.loader import vi_vihsd

data = vi_vihsd()
```

Default paths, relative to the working directory:

- `data/vi/vihsd/data/train.csv`
- `data/vi/vihsd/data/dev.csv`
- `data/vi/vihsd/data/test.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | clean | 0 (none) | 0 (none) |
| `1` | offensive | 1 (offense) | 1 (spam) |
| `2` | hate | — | 2 (profanity) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Train, dev and test sets are concatenated.
- Label `2` (hate) isn't in the binary mapping, and the multi-class mapping treats `2` as profanity.
