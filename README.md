# blood-unicode-segmentation

[![CI](https://github.com/Zul-Qarnain/blood-unicode-segmentation/actions/workflows/ci.yml/badge.svg)](https://github.com/Zul-Qarnain/blood-unicode-segmentation/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-red.svg)](https://github.com/anomalyco/blood)
[![Tests](https://img.shields.io/badge/tests-32%20offline-brightgreen.svg)](#develop)
[![BloodPkg](https://bloodpkg.org/badge/zul-qarnain/blood-unicode-segmentation.svg)](https://bloodpkg.org/pkg/zul-qarnain/blood-unicode-segmentation/)

**Grapheme cluster, word and sentence boundaries for
[Blood](https://github.com/anomalyco/blood)** — split text
into user-perceived characters, words and sentences by
Unicode Standard Annex #29, ported from the Rust
[`unicode-segmentation`](https://crates.io/crates/unicode-segmentation)
crate (1.14.0, Unicode 18.0.0) with the same semantics and
test vectors.

Pure Blood, `caps: []` — no filesystem, network, clock or
randomness, and no dependencies.

> **Pre-alpha warning:** Blood itself is early pre-alpha with no
> backward compatibility before 1.0. This package is pinned to Blood
> **0.0.26**.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-unicode-segmentation@v0.1.1 --name unicode_segmentation
blood pkg lock
```

Or from the [blood.supply registry](https://blood.supply/registry/#/zul-qarnain/unicode_segmentation):

```sh
blood pkg add zul-qarnain/unicode_segmentation
blood pkg lock
```

No caps or grants lines are needed: this package asks for nothing.

## Quick start

```blood
unicode_segmentation.graphemes("ক্ষত্রিয়", true)
// ["ক্ষ", "ত্রি", "য়"] — conjuncts stay together

unicode_segmentation.graphemes("👨‍👩‍👧‍👦🇧🇩1️⃣", true)
// ["👨‍👩‍👧‍👦", "🇧🇩", "1️⃣"] — ZWJ, flag and keycap sequences

unicode_segmentation.grapheme_count("বাংলাদেশ", true)   // 4
unicode_segmentation.grapheme_indices("ঢাকা", true)
// [(0, "ঢা"), (6, "কা")] — byte offsets

unicode_segmentation.unicode_words("আমি বাংলায় গান গাই।")
// ["আমি", "বাংলায়", "গান", "গাই"]

unicode_segmentation.unicode_words(
    "The quick (\"brown\") fox can't jump 32.3 feet, right?")
// ["The", "quick", "brown", "fox", "can't", "jump",
//  "32.3", "feet", "right"]

unicode_segmentation.split_word_bounds("The quick  fox")
// ["The", " ", "quick", "  ", "fox"] — joins back to the input

unicode_segmentation.unicode_sentences(
    "ঢাকা বাংলাদেশের রাজধানী। এটি বড় শহর।")
// ["ঢাকা বাংলাদেশের রাজধানী। ", "এটি বড় শহর।"]

unicode_segmentation.unicode_version()   // (18, 0, 0)
```

Count and truncate by graphemes, never by bytes or
codepoints, so Bangla conjuncts and emoji sequences are
never split in half. Run the full example (all data fake):

```sh
blood run unicode_segmentation.examples.count_and_truncate.main
```

## API

Rust iterators become `Vec` results; offsets are byte
offsets into the string, exactly as in Rust.

| Item | Rust equivalent | Notes |
|------|-----------------|-------|
| `graphemes(s, is_extended)` | `graphemes` | Extended (recommended) or legacy clusters |
| `grapheme_indices(s, is_extended)` | `grapheme_indices` | `(byte_offset, cluster)` pairs |
| `grapheme_count(s, is_extended)` | — | Convenience count |
| `unicode_words(s)` | `unicode_words` | Only segments with an alphanumeric character |
| `unicode_word_indices(s)` | `unicode_word_indices` | Words with byte offsets |
| `split_word_bounds(s)` | `split_word_bounds` | Every segment; joins back to `s` |
| `split_word_bound_indices(s)` | `split_word_bound_indices` | Segments with byte offsets |
| `unicode_sentences(s)` | `unicode_sentences` | Only segments with an alphanumeric character |
| `unicode_sentence_indices(s)` | — | Sentences with byte offsets (fills Rust's asymmetry) |
| `word_count(s)` / `sentence_count(s)` | — | Convenience counts |
| `grapheme_truncate(s, limit, is_extended)` | — | First `limit` clusters, never split |
| `grapheme_reverse(s, is_extended)` | — | Clusters reversed, never split |
| `is_grapheme_boundary(s, offset, is_extended)` | `GraphemeCursor::is_boundary` (whole-string) | Byte offset on a cluster boundary? |
| `split_sentence_bounds(s)` | `split_sentence_bounds` | Every segment; joins back to `s` |
| `split_sentence_bound_indices(s)` | `split_sentence_bound_indices` | Segments with byte offsets |
| `unicode_version()` | `UNICODE_VERSION` | `(18, 0, 0)` |

All functions are in the `unicode_segmentation` namespace.
Rust's chunked `GraphemeCursor` is not ported: these
functions take the whole string at once.

## Rules

Exactly as in Rust unicode-segmentation 1.14.0 / UAX #29:

- **Extended grapheme clusters** (`is_extended = true`, the
  UAX #29 recommendation) keep Indic conjuncts together
  (GB9c: ক্ষ, স্ত্রী and র্য are one cluster each), keep
  spacing marks with their base (GB9a: কি, কো) and keep
  Prepend characters with what follows (GB9b). ZWJ after a
  virama keeps a conjunct joined; ZWNJ breaks it on purpose.
- **Legacy clusters** (`is_extended = false`) break at
  GB9a/GB9b/GB9c instead: ক্ষ is `["ক্", "ষ"]`, কি is
  `["ক", "ি"]`.
- Both modes keep CRLF together, Hangul jamo sequences,
  combining marks, emoji ZWJ sequences (👨‍👩‍👧‍👦, 👩‍🔬),
  skin-tone modifiers, keycaps, tag sequences and
  regional-indicator flag pairs (🇧🇩) in one cluster.
- **Words** follow the WB rules: apostrophes and decimal
  points inside words stay (`can't`, `32.3`, `3,000.50`),
  underscores join (`hello_world`), Katakana and Hebrew
  rules apply, emoji ZWJ sequences and flags are single
  segments, and runs of spaces are one segment.
  `unicode_words` then drops segments with no alphanumeric
  character, so emoji and punctuation disappear there.
- **Sentences** follow the SB rules: abbreviations and
  decimals do not end sentences (`Mr. Fox`, `3.14 is pi.`),
  closing quotes and spaces stay with their sentence, and
  the Bangla danda (।) ends a sentence.

## Honest limits

- **Tables are Unicode 18.0.0**, matching
  unicode-segmentation 1.14.0. `src/tables.blood` is
  generated by `tools/generate_tables.py`, which extracts
  per-codepoint grapheme/word/sentence categories from that
  crate (whose tables come from the Unicode data files:
  GraphemeBreakProperty, WordBreakProperty,
  SentenceBreakProperty and emoji-data) and compresses them
  into ranges; rerun it to update, never edit the tables by
  hand.
- **Segmentation is not rendering.** A grapheme cluster is
  the UAX #29 unit, not a guarantee about how a font shapes
  it, and it is not a display width (see this series'
  `unicode_width` package). This package also does not
  normalize text (see the existing `nfd` package):
  canonically equivalent strings segment equivalently, but
  their bytes are left alone.
- **Whole-string API.** There is no streaming/chunked
  cursor; very long inputs are decoded into codepoint
  arrays first. Lookup is a binary search over generated
  ranges, not the Rust crate's multi-level tables. Results
  are identical (verified below); very hot loops pay a few
  extra comparisons per character.
- Sentence breaking is the UAX #29 default algorithm, with
  its known limits: it is not language-aware, so unusual
  abbreviations can split early, exactly as in Rust.

## Verification

Beyond the shipped test vectors, this port was verified
against the Unicode data and the Rust crate itself before
release:

- **Official UAX #29 vectors:** all 853 GraphemeBreakTest,
  1,944 WordBreakTest and 512 SentenceBreakTest cases from
  Unicode 18.0.0 pass in Blood (a sampled subset of 375
  cases ships in `tests/unicode_vectors.blood`).
- **Rust corpus checksum:** 2,000 deterministic
  pseudo-random strings over an 82-character alphabet of
  Bangla letters/signs/virama, ZWJ/ZWNJ, emoji, flags,
  modifiers, controls, quotes and sentence punctuation give
  an identical checksum over all six segmentations
  (graphemes extended/legacy, word bounds, words, sentence
  bounds, sentences) in Blood and Rust unicode-segmentation
  1.14.0.

## Attribution

Behaviour, category tables and test vectors are ported from
the Rust [unicode-segmentation](https://github.com/unicode-rs/unicode-segmentation)
crate, version 1.14.0, by the Rust Project Developers and
contributors, licensed MIT OR Apache-2.0, and from the
Unicode 18.0.0 UAX #29 test files. The Blood implementation
and its table format are independent; see [LICENSE](LICENSE)
and [NOTICE](NOTICE).

Part of the **Rust to Blood** series: porting well-known Rust
crates to Blood, one by one, only where nobody else has made
them yet.

## Develop

```sh
blood check
blood lint
blood test
blood run unicode_segmentation.examples.count_and_truncate.main
```

32 offline tests: the Rust crate's documented vectors, a
375-case subset of the official Unicode vectors, plus
Bangla, emoji-sequence and edge cases.

## Contributing

Issues and pull requests are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md). Starring the repository
is appreciated and helps discovery, but it is not required
to contribute or merge.

## License

MIT — see [LICENSE](LICENSE).
