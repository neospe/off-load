# Datasets

off-load has loaders for 43 datasets in 18 languages. Each page lists the default paths, the labels the loader returns and how they map to the shared classes.

| Loader | Dataset | Languages | Size |
|---|---|---|---|
| [`conan`](conan.md) | CONAN | en, fr, it | about 15k hate speech/counter-speech pairs in the CSV; 2,502 examples for Italian after filtering |
| [`mlma_hate`](mlma_hate.md) | MLMA hate speech | ar, en, fr | 4,014 tweets per language before filtering; 2,808 (French) and 2,449 (Arabic) after |
| [`largescale_hate`](largescale_hate.md) | Large-scale hate speech (English/Turkish) | en, tr | 100k tweets |
| [`hateval2019`](hateval2019.md) | HatEval 2019 | en, es | about 6,600 tweets per language |
| [`hasoc2020`](hasoc2020.md) | HASOC 2020 | de, en, hi | about 3k posts per language |
| [`en_hate1`](en_hate1.md) | Hate Speech and Offensive Language (Davidson et al.) | en | 24,783 tweets |
| [`en_hate2`](en_hate2.md) | Hateful Symbols or Hateful People? (Waseem & Hovy) | en | 16,035 tweets before filtering |
| [`en_hate3`](en_hate3.md) | Hate Speech Dataset from a White Supremacy Forum | en | 10,943 sentences |
| [`en_hate4`](en_hate4.md) | Founta et al. Twitter abusive behavior | en | 80k tweets |
| [`en_delft`](en_delft.md) | Jigsaw Toxic Comment Classification (via DeLFT) | en | about 160k training comments plus the scored part of the test set (about 64k) |
| [`en_offense19`](en_offense19.md) | OffensEval 2019 (OLID training set) | en | about 13k tweets |
| [`en_offense20`](en_offense20.md) | OffensEval 2020 (SOLID test sets) | en | SemEval test set plus extended test set |
| [`en_olid`](en_olid.md) | OLID (test set) | en | 860 tweets (level A test set) |
| [`en_cad`](en_cad.md) | Contextual Abuse Dataset (CAD) | en | about 23k Reddit posts (v1.1) |
| [`en_hatexplain`](en_hatexplain.md) | HateXplain | en | about 20k posts |
| [`en_malignant`](en_malignant.md) | Malignant Comment Classification | en | about 160k comments |
| [`en_threat1`](en_threat1.md) | Threatening in English (Muschalik) | en |  |
| [`en_spam1`](en_spam1.md) | SMS Spam Collection | en | 5,574 messages, of which 747 are spam |
| [`de_germeval`](de_germeval.md) | GermEval and HaSpeeDe (tab-separated format) | de, it | depends on the files passed |
| [`de_germeval2021`](de_germeval2021.md) | GermEval 2021 (toxic comments) | de | 4,188 Facebook comments (training and test sets) |
| [`es_hate1`](es_hate1.md) | HaterNet | es | 6,000 tweets |
| [`es_hate2`](es_hate2.md) | Violentómetro online | es | about 4,100 examples: 1,969 Facebook comments and 2,153 from MEX-A3T |
| [`it_hate1`](it_hate1.md) | Italian Hate Speech Corpus (IHSC) | it | 6,928 tweets |
| [`ru_hate1`](ru_hate1.md) | Russian inappropriate messages | ru | 8,840 human-labeled messages (7,064 train, 937 test, 839 validation) |
| [`ru_hate2`](ru_hate2.md) | Russian Language Toxic Comments | ru |  |
| [`ru_hate3`](ru_hate3.md) | RuEthnoHate | ru | 5,594 texts |
| [`fr_hate1`](fr_hate1.md) | help_dicrah | fr | about 4,000 tweets |
| [`ar_hate1`](ar_hate1.md) | Aljazeera deleted comments | ar | about 32k comments |
| [`ar_hate2`](ar_hate2.md) | Corpus of offensive language in Arabic | ar | about 15k YouTube comments |
| [`pt_hate1`](pt_hate1.md) | OffComBR | pt | 2,290 comments (OffComBR-2 and OffComBR-3) |
| [`pt_hate2`](pt_hate2.md) | Portuguese Hate Speech Dataset | pt | 7,479 tweets |
| [`pt_hate3`](pt_hate3.md) | ToLD-Br | pt | 21k tweets |
| [`tr_troff`](tr_troff.md) | TrOff | tr | about 36k tweets |
| [`ko_hatescore`](ko_hatescore.md) | HateScore (Korean) | ko | about 11k comments |
| [`hi_constraint`](hi_constraint.md) | CONSTRAINT 2021 hostile posts (Hindi) | hi | about 8k posts |
| [`el_offense20`](el_offense20.md) | Offensive Greek Tweet Dataset (OffensEval 2020) | el | about 10k tweets |
| [`id_hate1`](id_hate1.md) | Indonesian hate speech detection (Alfina et al.) | id | 713 tweets |
| [`id_hate2`](id_hate2.md) | Indonesian multi-label hate speech and abusive language | id | about 13k tweets |
| [`mr_mahahate`](mr_mahahate.md) | L3Cube-MahaHate | mr | about 37k tweets |
| [`pl_poleval19`](pl_poleval19.md) | PolEval 2019 Task 6 | pl | about 11k tweets (training set) |
| [`vi_vihsd`](vi_vihsd.md) | ViHSD | vi | about 33k comments |
| [`da_dkhate`](da_dkhate.md) | DKhate (OffensEval 2020 Danish) | da | about 3,600 comments |
| [`nl_dalc`](nl_dalc.md) | DALC (Dutch Abusive Language Corpus) | nl | about 11k tweets (v2.0 training set) |

## By language

| Language | Datasets |
|---|---|
| Arabic (`ar`) | [`mlma_hate`](mlma_hate.md), [`ar_hate1`](ar_hate1.md), [`ar_hate2`](ar_hate2.md) |
| Danish (`da`) | [`da_dkhate`](da_dkhate.md) |
| Dutch (`nl`) | [`nl_dalc`](nl_dalc.md) |
| English (`en`) | [`conan`](conan.md), [`mlma_hate`](mlma_hate.md), [`largescale_hate`](largescale_hate.md), [`hateval2019`](hateval2019.md), [`hasoc2020`](hasoc2020.md), [`en_hate1`](en_hate1.md), [`en_hate2`](en_hate2.md), [`en_hate3`](en_hate3.md), [`en_hate4`](en_hate4.md), [`en_delft`](en_delft.md), [`en_offense19`](en_offense19.md), [`en_offense20`](en_offense20.md), [`en_olid`](en_olid.md), [`en_cad`](en_cad.md), [`en_hatexplain`](en_hatexplain.md), [`en_malignant`](en_malignant.md), [`en_threat1`](en_threat1.md), [`en_spam1`](en_spam1.md) |
| French (`fr`) | [`conan`](conan.md), [`mlma_hate`](mlma_hate.md), [`fr_hate1`](fr_hate1.md) |
| German (`de`) | [`hasoc2020`](hasoc2020.md), [`de_germeval`](de_germeval.md), [`de_germeval2021`](de_germeval2021.md) |
| Greek (`el`) | [`el_offense20`](el_offense20.md) |
| Hindi (`hi`) | [`hasoc2020`](hasoc2020.md), [`hi_constraint`](hi_constraint.md) |
| Indonesian (`id`) | [`id_hate1`](id_hate1.md), [`id_hate2`](id_hate2.md) |
| Italian (`it`) | [`conan`](conan.md), [`de_germeval`](de_germeval.md), [`it_hate1`](it_hate1.md) |
| Korean (`ko`) | [`ko_hatescore`](ko_hatescore.md) |
| Marathi (`mr`) | [`mr_mahahate`](mr_mahahate.md) |
| Polish (`pl`) | [`pl_poleval19`](pl_poleval19.md) |
| Portuguese (`pt`) | [`pt_hate1`](pt_hate1.md), [`pt_hate2`](pt_hate2.md), [`pt_hate3`](pt_hate3.md) |
| Russian (`ru`) | [`ru_hate1`](ru_hate1.md), [`ru_hate2`](ru_hate2.md), [`ru_hate3`](ru_hate3.md) |
| Spanish (`es`) | [`hateval2019`](hateval2019.md), [`es_hate1`](es_hate1.md), [`es_hate2`](es_hate2.md) |
| Turkish (`tr`) | [`largescale_hate`](largescale_hate.md), [`tr_troff`](tr_troff.md) |
| Vietnamese (`vi`) | [`vi_vihsd`](vi_vihsd.md) |
