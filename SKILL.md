---
name: blood-unicode-segmentation
description: Grapheme cluster, word and sentence boundaries in Blood (UAX #29, Unicode 18.0.0) — unicode_segmentation.graphemes / grapheme_indices / grapheme_count (extended or legacy), unicode_words, split_word_bounds, unicode_sentences, split_sentence_bounds, all with byte-offset index variants. Use when a Blood program counts or truncates user-perceived characters (Bangla conjuncts, emoji ZWJ/flag/keycap sequences), splits text into words, or splits paragraphs into sentences.
---

# blood-unicode-segmentation

Package `unicode_segmentation` (repo
`Zul-Qarnain/blood-unicode-segmentation`), pinned to Blood
0.0.26. Pure Blood, `caps: []`, no dependencies. Port of
Rust unicode-segmentation 1.14.0 semantics and tables
(Unicode 18.0.0).

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-unicode-segmentation@v0.1.0 --name unicode_segmentation
blood pkg lock
```

No caps or grants lines needed.

## API

```blood
unicode_segmentation.graphemes("ক্ষত্রিয়", true)
// ["ক্ষ", "ত্রি", "য়"]
unicode_segmentation.graphemes("👨‍👩‍👧‍👦🇧🇩1️⃣", true)
// ["👨‍👩‍👧‍👦", "🇧🇩", "1️⃣"]
unicode_segmentation.grapheme_count("বাংলাদেশ", true)   // 4
unicode_segmentation.grapheme_indices("ঢাকা", true)
// [(0, "ঢা"), (6, "কা")] — byte offsets
unicode_segmentation.unicode_words("আমি বাংলায় গান গাই।")
// ["আমি", "বাংলায়", "গান", "গাই"]
unicode_segmentation.split_word_bounds("The quick  fox")
// ["The", " ", "quick", "  ", "fox"]
unicode_segmentation.unicode_sentences("ঢাকা রাজধানী। এটি বড় শহর।")
// ["ঢাকা রাজধানী। ", "এটি বড় শহর।"]
unicode_segmentation.unicode_version()   // (18, 0, 0)
```

## Rules an agent must not get wrong

- Count, truncate and slice user text by grapheme clusters
  (`graphemes(s, true)`), never by bytes (`s.len()`),
  codepoints or legacy mode: ক্ষ, স্ত্রী, কি, 👨‍👩‍👧‍👦, 🇧🇩
  and 1️⃣ are each one extended cluster. Legacy mode
  (`false`) exists only for Rust parity; it splits Bangla
  conjuncts and vowel signs.
- Offsets in the `_indices` variants are **byte** offsets,
  not codepoint or grapheme indexes.
- `unicode_words` / `unicode_sentences` drop segments with
  no alphanumeric character (emoji, punctuation, spaces);
  `split_word_bounds` / `split_sentence_bounds` keep every
  segment and join back to the exact input. Pick by whether
  you need lossless reconstruction.
- Trailing spaces stay attached to their sentence
  (`"Hello world. "`), as in Rust. Trim yourself if needed.
- Segmentation is not normalization and not display width:
  bytes are left alone, and cluster count is not column
  width. Use `nfd` / `unicode_width` for those.
- Whole-string API only; there is no streaming cursor.
- Example/test data must be clearly fake. Docs and examples
  in English.
