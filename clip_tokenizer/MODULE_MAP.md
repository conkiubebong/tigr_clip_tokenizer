# Module map

| File | Content |
| --- | --- |
| `__init__.tg` | `ClipTokenizer` |
| `_normalize.tg` | NFC and range lookup |
| `_unicode_tables.tg` | generated from the Unicode Character Database |

No Tigr module dependencies.

## Sources

- Behaviour follows `transformers` 4.56.2 `tokenization_clip.py` (Apache-2.0), itself after OpenAI CLIP's
  `simple_tokenizer.py` (MIT). Rewritten in Tigr.
- Tables: Unicode Character Database 14 (Unicode License).
- Licence of this module: MIT OR Apache-2.0 (`LICENSE-MIT`, `LICENSE-APACHE`); see `LICENSE-UPSTREAM`.
