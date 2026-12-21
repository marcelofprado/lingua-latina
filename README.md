# Lingua Latina — Latin paradigms for Claude

Latin conjugation and declension tables for **~82,000 lemmata** — type a word, get every
form in tables (like cactus2000), with vowel quantities, principal parts and parsing of
inflected forms.

## What to ask

Once the plugin is on, just ask in your own words:

- *"Conjugate fero"* — the full conjugation, with principal parts
- *"Decline ācer"* — every case, with comparative and superlative
- *"What form is amāvisset?"* — the lemma, tense, mood, voice, person and number
- *"Principal parts of patior"*

Macrons, j/v and capitals are optional, and any inflected form works, not only the
dictionary form.

## How it works

The plugin is a skill that tells Claude when and how to look a word up, plus a connection to
the Lingua Latina server at latin.diodorus.com.br. The engine that runs there is a
re-implementation of the Collatinus inflection model, with periphrastic tenses, deponents,
irregular and defective verbs, reverse analysis and natural vowel quantities. No account is
needed.

The source code of the engine and the server, with the technical documentation, is on the
[server branch](https://github.com/marcelofprado/lingua-latina/tree/server).

## Privacy

Only the word being looked up and the table options are sent to the server. See the
[privacy policy](https://github.com/marcelofprado/lingua-latina/blob/main/PRIVACY.md).

## Help

If a form looks wrong, or the server does not answer, open an
[issue](https://github.com/marcelofprado/lingua-latina/issues) with the word you asked for.

## Credits & licence

Lexicon, models and irregular forms: **Collatinus** © Yves Ouvrard & Philippe Verkerk
([source](https://github.com/biblissima/collatinus)), GPL-3.0. Engine and plugin: GPL-3.0
(see `LICENSE`). Not affiliated with cactus2000.
