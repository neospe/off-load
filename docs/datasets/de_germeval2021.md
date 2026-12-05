# GermEval 2021 (toxic comments)

Loader: `off_load.loader.de_germeval2021` · Languages: German (`de`)

**Source:** <https://github.com/germeval2021toxic/SharedTask>  
**Reference:** Julian Risch, Anke Stoll, Lena Wilms and Michael Wiegand (2021). *Overview of the GermEval 2021 Shared Task on the Identification of Toxic, Engaging, and Fact-Claiming Comments*. Proceedings of the GermEval 2021 Shared Task on the Identification of Toxic, Engaging, and Fact-Claiming Comments, pages 1–12. <https://aclanthology.org/2021.germeval-1.1>

## Load

```python
from off_load.loader import de_germeval2021

data = de_germeval2021()
```

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not toxic | 0 (none) | 0 (none) |
| `1` | toxic | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Uses subtask 1 (`Sub1_Toxic`); the engaging and fact-claiming subtasks aren't returned.
- Training and test sets are concatenated.
