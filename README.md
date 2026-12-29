# PT Linguistic Resources

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

A **manually curated** collection of static linguistic resources for **Portuguese**—compiled with a primary focus on **European Portuguese (`pt-PT`)** while also incorporating regional variants—alongside supporting English (`en`) and French (`fr`) datasets. Built and refined over the years for Natural Language Processing (NLP), word games, spell-checking, and software development.

## Data Quality & Curation

* **European Portuguese Core with Variants (`pt`):** Built primarily around European Portuguese (`pt-PT`) lexicon, spelling, and syllabification standards, while preserving regional variants across the Portuguese-speaking world. Clearly separates post-1990 Orthographic Agreement (`pt_ao`) from pre-reform spelling (`pt_preao`).
* **Manually Curated:** Unlike raw web-scraped dumps, these datasets have been carefully structured, deduplicated, and verified over time for accuracy and reliability.
* **Rich Metadata:** Includes Part-of-Speech (POS) tags and explicit **stressed syllable (sílaba tónica)** annotations.

## Repository Structure & Sizes

```text
├── glossaries/
│   ├── en-pt.txt          # EN-PT glossary (1.4 MB)
│   └── fr-pt.txt          # FR-PT glossary (0.1 MB)
├── lexicons/
│   └── pt_pos.txt         # PT POS lexicon (4.2 MB)
├── syllables/
│   ├── pt_syllables.json  # PT syllables + stress (JSON, 29.9 MB)
│   └── pt_syllables.txt   # PT syllables + stress (TSV, 4.1 MB)
└── wordlists/
    ├── en.txt             # English wordlist (0.4 MB)
    ├── fr.txt             # French wordlist (4.0 MB)
    ├── pt_ao.txt          # PT wordlist - AO 1990 (14.6 MB)
    └── pt_preao.txt       # PT wordlist - Pré-AO (14.6 MB)
```

## File Formats & Schemas

All files are encoded in **UTF-8** (without BOM) with standard `LF` line endings.

* **Wordlists (`wordlists/*.txt`):** Plain text, one word per line.
* **Glossaries (`glossaries/*.txt`):** Tab-separated (`\t`). Multiple translations are separated by semicolons (`;`).
  ```text
  girl	rapariga;miúda;moça;garota;cachopa;gaiata;tipa;menina
  ```
* **POS Lexicon (`lexicons/pt_pos.txt`):** Tab-separated (`\t`) pairs of `word` and grammatical category.
  ```text
  rapariga	nome feminino
  ```
* **Syllables Plain Text (`syllables/pt_syllables.txt`):** Tab-separated (`\t`). Syllables are delimited by pipes (`|`), and the **stressed syllable** is enclosed in hashes (`#...#`).
  ```text
  rapariga	ra|pa|#ri#|ga
  ```
* **Syllables JSON (`syllables/pt_syllables.json`):** Array of objects detailing individual syllable positions and the stressed syllable index/value.
  ```json
  {
      "word": "rapariga",
      "syllable_1": "ra",
      "syllable_2": "pa",
      "syllable_3": "ri",
      "syllable_4": "ga",
      "tonic_syllable_3": "ri"
  }
  ```

## License & Attribution

This dataset is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. See the [LICENSE](./LICENSE) file for the full legal text.

You are free to share and adapt these resources for any purpose, including commercial use, provided you include a link back to this repository or retain the license notice:

> Portuguese Linguistic Resources by **Donaldo Falcão de Figueiredo**, available at `https://github.com/donaldofalcao/pt-linguistic-resources` (licensed under CC BY 4.0).