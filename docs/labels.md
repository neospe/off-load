# Labels and preprocessing

Loaders return each dataset's own labels. `off_load.preproc` contains two mappings that turn those
labels into shared classes, and two text normalization functions.

## Label mappings

```python
from off_load.preproc import MAPPING_BINARYCLASS, MAPPING_MULTICLASS

MAPPING_BINARYCLASS['offensive_language']   # 1
MAPPING_MULTICLASS['offensive_language']    # 2 (profanity)
```

Both mappings also map the integers they use as classes to themselves (`0`, `1` in the binary mapping,
`0` to `4` in the multi-class mapping), so datasets that already return integer labels pass through
unchanged. Make sure those integers mean the same thing in your dataset: some datasets use `2` for
hate, which the multi-class mapping reads as profanity. Each [dataset page](datasets/index.md) shows
how its labels map.

### Binary: none vs. offense

| Class | Labels |
|---|---|
| 0 (none) | `0`, `neither`, `normal`, `none`, `NONE`, `NOT`, `noHate`, `OTHER`, `other` |
| 1 (offense) | `1`, `spam`, `profanity`, `PROFANITY`, `PROF`, `offensive_language`, `offensive`, `OFF`, `OFFENSE`, `insult`, `INSULT`, `malignant`, `rude`, `ABUSE`, `hate`, `hatespeech`, `hateful`, `hate_speech`, `THREAT`, `highly_malignant`, `threat`, `loathe` |

### Multi-class: none, spam, profanity, insult, hate

| Class | Labels |
|---|---|
| 0 (none) | `neither`, `normal`, `none`, `NONE`, `NOT`, `NOTHING`, `noHate`, `OTHER`, `other` |
| 1 (spam) | `spam` |
| 2 (profanity) | `profanity`, `PROFANITY`, `PROF`, `offensive_language`, `offensive`, `OFF`, `OFFENSE` |
| 3 (insult) | `insult`, `INSULT`, `malignant`, `rude` |
| 4 (hate) | `ABUSE`, `hate`, `hatespeech`, `hateful`, `hate_speech`, `THREAT`, `highly_malignant`, `threat`, `loathe` |

Labels that aren't in a mapping raise a `KeyError` when looked up directly. Filter them out, or extend
the mapping:

```python
mapping = {**MAPPING_BINARYCLASS, 'HOF': 1, 'yes': 1, 'no': 0}
```

## Text normalization

`clean_str(string, placeholder=True)` normalizes social media text for training:

- decodes HTML entities and removes IP addresses
- replaces URLs, user mentions and numbers with `|URL|`, `|USER|` and `|NUMBER|` (or removes them with
  `placeholder=False`)
- turns common emoticons and placeholder tokens such as `<user>` or `<censored>` into placeholders or
  emoji
- decodes emoji written as code points (e.g. `<U+0001F937>`), as found in some GermEval files
- replaces line breaks with `|LBR|` (removed with `placeholder=False`) and collapses whitespace
- removes control characters and characters with right-to-left or other bidirectional classes

`clean_str_mini(string)` is a much stronger normalization for quick tests: it removes URLs, mentions,
numbers and line breaks, and then everything except the letters A–Z and spaces.

!!! warning "Not for every script"
    `clean_str` removes the Arabic block (U+0600–U+06FF), Braille and combining diacritics
    (U+0300–U+036F). Its bidirectional filter also drops right-to-left scripts and nonspacing marks, so
    Hebrew disappears completely and Devanagari loses its vowel signs (`नमस्ते दुनिया` becomes
    `नमसत दनिया`). Cyrillic, Korean and precomposed Latin text (e.g. Vietnamese) are kept. Don't use it
    on Arabic, Hebrew, Hindi or Marathi text. `clean_str_mini` keeps only A–Z, so it is for English
    only.
