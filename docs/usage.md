# Usage

## Getting the data

off-load doesn't ship any data. Download each dataset from its source (linked on its page in the
[catalog](datasets/index.md)) and put it below `data/` in your working directory. The default paths
follow the layout of the original repositories, so for datasets published as git repositories,
cloning them into the right place is usually enough:

```bash
git clone https://github.com/t-davidson/hate-speech-and-offensive-language \
    data/en/hate-speech-and-offensive-language
```

Each dataset page lists the exact default paths its loader reads.

## Loading a dataset

Loaders live in `off_load.loader` and return a list of dictionaries:

```python
from off_load.loader import en_hate1

data = en_hate1()
len(data)          # number of examples
data[0]            # {'text': '...', 'label': 'neither'}
```

Loaders for multilingual datasets take the language code as their first argument:

```python
from off_load.loader import hateval2019

es = hateval2019('es')
en = hateval2019('en')
```

An unsupported language code returns an empty list.

### Arguments

Most loaders share the same keyword arguments:

`files`
:   A list of paths (local file system) or file names (data lake). Defaults to the paths shown on each
    dataset's page. Pass your own to load from another location; the order has to match the default
    list, since loaders that combine a text file and a label file expect them at fixed positions.

`local`
:   `True` reads from the local file system, `False` from the data lake. Defaults to `True` unless the
    `DATALAKE_ADDR` environment variable is set.

`silent`
:   `False` prints skipped lines and unexpected labels. Defaults to `True`.

### What the loaders return

- `text`: the text, in most loaders with surrounding whitespace stripped and empty texts skipped.
- `label`: the dataset's own label, as a string or an integer (see each dataset's page). Use the
  [label mappings](labels.md) to turn them into shared classes.
- Some loaders add `label2`, `label3` or `id` when the dataset has further annotation layers or IDs.

Loaders don't deduplicate across datasets and don't split into train and test sets. Where a dataset
comes with predefined splits, the loader concatenates them, unless noted otherwise on its page.

### Older names

For configs written for autofit v1, some loaders are also available under their old names:

| Old name | Loader |
|---|---|
| `hate1`, `hate2`, `hate3`, `hate4` | `en_hate1` … `en_hate4` |
| `offense19`, `offense20` | `en_offense19`, `en_offense20` |
| `olid`, `hatexplain`, `malignant` | `en_olid`, `en_hatexplain`, `en_malignant` |
| `threat1`, `spam1` | `en_threat1`, `en_spam1` |
| `germeval`, `it_hate2` | `de_germeval` (`it_hate2` for the HaSpeeDe 2 files, which use the same format) |

## Combining datasets

Because all loaders return the same format, datasets can be concatenated and mapped to shared
classes in one step:

```python
from off_load.loader import en_hate1, en_olid, hateval2019
from off_load.preproc import MAPPING_BINARYCLASS

data = en_hate1() + en_olid() + hateval2019('en')
X = [d['text'] for d in data if d['label'] in MAPPING_BINARYCLASS]
y = [MAPPING_BINARYCLASS[d['label']] for d in data if d['label'] in MAPPING_BINARYCLASS]
```

Not every dataset's labels are covered by the mappings; each dataset page shows which are.

## Loading from a data lake

With the `datalake` extra installed (`pip install "off-load[datalake]"`) and `DATALAKE_ADDR` set,
loaders read from a MongoDB/GridFS store instead of the local file system:

```bash
export DATALAKE_ADDR=127.0.0.1:27017
```

The database is named `datalake`. Files are looked up by the end of their file name, so the default
names on each dataset page work as long as the stored file names end with them. The scripts to fill
such a store are in [datalake](https://github.com/neospe/datalake).
