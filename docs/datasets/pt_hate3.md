# ToLD-Br

Loader: `off_load.loader.pt_hate3` · Languages: Portuguese (`pt`)

**Reference:** João Augusto Leite, Diego Silva, Kalina Bontcheva and Carolina Scarton (2020). *Toxic Language Detection in Social Media for Brazilian Portuguese: New Dataset and Multilingual Analysis*. Proceedings of the 1st Conference of the Asia-Pacific Chapter of the Association for Computational Linguistics and the 10th International Joint Conference on Natural Language Processing, pages 914–924. <https://aclanthology.org/2020.aacl-main.91>

## Load

```python
from off_load.loader import pt_hate3

data = pt_hate3()
```

Default paths, relative to the working directory:

- `data/pt/ToLD-Br/ToLD-BR.csv`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `0` | not toxic | 0 (none) | 0 (none) |
| `1` | toxic | 1 (offense) | 1 (spam) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Each category (homophobia, obscene, insult, racism, misogyny, xenophobia) counts how many of three annotators flagged the text. The loader returns `1` if any category was flagged by at least two.
