# L3Cube-MahaHate

Loader: `off_load.loader.mr_mahahate` · Languages: Marathi (`mr`)

**Reference:** Hrushikesh Patil, Abhishek Velankar and Raviraj Joshi (2022). *L3Cube-MahaHate: A Tweet-based Marathi Hate Speech Detection Dataset and BERT Models*. Proceedings of the Third Workshop on Threat, Aggression and Cyberbullying (TRAC 2022), pages 1–9. <https://aclanthology.org/2022.trac-1.1>

## Load

```python
from off_load.loader import mr_mahahate

data = mr_mahahate()
```

Default paths, relative to the working directory:

- `data/mr/L3Cube-MahaHate/2-class/hate_bin_train.xlsx`
- `data/mr/L3Cube-MahaHate/2-class/hate_bin_valid.xlsx`
- `data/mr/L3Cube-MahaHate/2-class/hate_bin_test.xlsx`

## Labels

| Label | Meaning | Binary class | Multi-class |
|---|---|---|---|
| `HOF` | hate or offensive | — | — |
| `NOT` | not offensive | 0 (none) | 0 (none) |

The class columns show what `MAPPING_BINARYCLASS` and `MAPPING_MULTICLASS` from `off_load.preproc` map each label to; — means the label isn't mapped. See [Labels and preprocessing](../labels.md).

## Notes

- Uses the 2-class version; train, validation and test sets are concatenated.
- `HOF` isn't in the mappings.
