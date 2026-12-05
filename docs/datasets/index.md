# Datasets

off-load has loaders for 43 datasets in 18 languages. Each page lists the default paths, the labels the loader returns and how they map to the shared classes.

| Loader | Dataset | Languages |
|---|---|---|
| [`conan`](conan.md) | CONAN | en, fr, it |
| [`mlma_hate`](mlma_hate.md) | MLMA hate speech | ar, en, fr |
| [`largescale_hate`](largescale_hate.md) | Large-scale hate speech (English/Turkish) | en, tr |
| [`hateval2019`](hateval2019.md) | HatEval 2019 | en, es |
| [`hasoc2020`](hasoc2020.md) | HASOC 2020 | de, en, hi |
| [`en_hate1`](en_hate1.md) | Hate Speech and Offensive Language (Davidson et al.) | en |
| [`en_hate2`](en_hate2.md) | Hateful Symbols or Hateful People? (Waseem & Hovy) | en |
| [`en_hate3`](en_hate3.md) | Hate Speech Dataset from a White Supremacy Forum | en |
| [`en_hate4`](en_hate4.md) | Founta et al. Twitter abusive behavior | en |
| [`en_delft`](en_delft.md) | Jigsaw Toxic Comment Classification (via DeLFT) | en |
| [`en_offense19`](en_offense19.md) | OffensEval 2019 (OLID training set) | en |
| [`en_offense20`](en_offense20.md) | OffensEval 2020 (SOLID test sets) | en |
| [`en_olid`](en_olid.md) | OLID (test set) | en |
| [`en_cad`](en_cad.md) | Contextual Abuse Dataset (CAD) | en |
| [`en_hatexplain`](en_hatexplain.md) | HateXplain | en |
| [`en_malignant`](en_malignant.md) | Malignant Comment Classification | en |
| [`en_threat1`](en_threat1.md) | Threatening in English (Muschalik) | en |
| [`en_spam1`](en_spam1.md) | SMS Spam Collection | en |
| [`de_germeval`](de_germeval.md) | GermEval and HaSpeeDe (tab-separated format) | de, it |
| [`de_germeval2021`](de_germeval2021.md) | GermEval 2021 (toxic comments) | de |
| [`es_hate1`](es_hate1.md) | HaterNet | es |
| [`es_hate2`](es_hate2.md) | Violentómetro online | es |
| [`it_hate1`](it_hate1.md) | Italian Hate Speech Corpus (IHSC) | it |
| [`ru_hate1`](ru_hate1.md) | Russian inappropriate messages | ru |
| [`ru_hate2`](ru_hate2.md) | Russian Language Toxic Comments | ru |
| [`ru_hate3`](ru_hate3.md) | RuEthnoHate | ru |
| [`fr_hate1`](fr_hate1.md) | help_dicrah | fr |
| [`ar_hate1`](ar_hate1.md) | Aljazeera deleted comments | ar |
| [`ar_hate2`](ar_hate2.md) | Corpus of offensive language in Arabic | ar |
| [`pt_hate1`](pt_hate1.md) | OffComBR | pt |
| [`pt_hate2`](pt_hate2.md) | Portuguese Hate Speech Dataset | pt |
| [`pt_hate3`](pt_hate3.md) | ToLD-Br | pt |
| [`tr_troff`](tr_troff.md) | TrOff | tr |
| [`ko_hatescore`](ko_hatescore.md) | HateScore (Korean) | ko |
| [`hi_constraint`](hi_constraint.md) | CONSTRAINT 2021 hostile posts (Hindi) | hi |
| [`el_offense20`](el_offense20.md) | Offensive Greek Tweet Dataset (OffensEval 2020) | el |
| [`id_hate1`](id_hate1.md) | Indonesian hate speech detection (Alfina et al.) | id |
| [`id_hate2`](id_hate2.md) | Indonesian multi-label hate speech and abusive language | id |
| [`mr_mahahate`](mr_mahahate.md) | L3Cube-MahaHate | mr |
| [`pl_poleval19`](pl_poleval19.md) | PolEval 2019 Task 6 | pl |
| [`vi_vihsd`](vi_vihsd.md) | ViHSD | vi |
| [`da_dkhate`](da_dkhate.md) | DKhate (OffensEval 2020 Danish) | da |
| [`nl_dalc`](nl_dalc.md) | DALC (Dutch Abusive Language Corpus) | nl |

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
