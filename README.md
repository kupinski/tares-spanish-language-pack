# Tares Spanish Language Pack Source Notice

This folder contains generated Spanish language-pack data for Tares.

## Files

- `words.txt`: Five-letter Spanish words generated from the sources below.
- `pack.json`: Spanish language-pack metadata, including the keyboard layout,
  word length, supported script, and commonness fallback data.
- `wordRanks.json`: Spanish Practical-mode commonness scores derived from
  `wordfreq`.
- `topWords.json`: Suggested starting words generated from the Spanish word
  list and rank data.
- `LICENSE-MPL-1.1.txt`: Mozilla Public License 1.1 license text.

## Word-List Sources

- Seed list: Hugo0/wordle Spanish `es_5words.txt`
  - https://github.com/Hugo0/wordle/blob/main/webapp/data/languages/es/es_5words.txt
- Hunspell dictionary: wooorm/dictionaries Spanish dictionary
  - https://github.com/wooorm/dictionaries/tree/main/dictionaries/es
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/es/index.aff
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/es/index.dic

The Spanish Hunspell dictionary is tri-licensed upstream as
`GPL-3.0 OR LGPL-3.0 OR MPL-1.1`. Tares uses the MPL-1.1 option for the
Spanish Hunspell-derived language-pack data.

## Frequency Source

`wordRanks.json` includes commonness scores derived from `wordfreq` 3.1.1:

- https://github.com/rspeer/wordfreq
- wordfreq code license: Apache-2.0
- wordfreq data license: Creative Commons Attribution-ShareAlike 4.0
  International and source-specific attribution requirements documented by the
  wordfreq project

## Tares Transformations

Generated on 2026-05-27 for Tares.

Tares expands lowercase Spanish Hunspell stems with prefix and suffix rules,
filters to five-letter alphabetic words, and merges those words with the Hugo0
Spanish seed list. Tares then filters wordfreq output to the Spanish language
pack words, excludes zero-frequency entries, normalizes remaining Zipf
frequencies to a 0-100 score within the pack, and rounds scores to four decimal
places.

Generated output counts:

- `words.txt`: 10,571 words
- `wordRanks.json`: 7,037 ranked words
- `topWords.json`: 100 suggested opening words

## Distribution Note

When Tares distributes an app build containing this Spanish language pack, the
generated files in this folder should remain publicly available under the
licenses and notices described here. The commercial Tares app code is a larger
work and is licensed separately from this language-pack data.
