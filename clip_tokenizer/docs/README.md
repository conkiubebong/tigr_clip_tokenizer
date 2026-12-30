# API of `clip_tokenizer`

- [Encoding](#encoding)
- [Vocabulary](#vocabulary)
- [Differences and limits](#differences-and-limits)

```python
ClipTokenizer(merges_path: str, max_length: int = 77, pad_id: int = 49407)   # pad_id 0 for SD 2.x
BOS, EOS, BOS_ID, EOS_ID, VOCAB_SIZE
```

## Example

```python
import sys

from clip_tokenizer import ClipTokenizer

tok: ClipTokenizer = ClipTokenizer(sys.argv[1])      # the model's tokenizer/merges.txt
ids: list[int] = tok.encode("A photo of a cat.")
print(len(ids), tok.count("A photo of a cat."), tok.decode(ids))     # 77 6 a photo of a cat .
```

## Encoding

| Call | Result |
| --- | --- |
| `encode(text)` | `max_length` ids: start, text (truncated), end, padding |
| `encode_batch(texts)` | the windows of all texts, one after another |
| `encode_chunks(text)` | the whole of a long text as consecutive windows |
| `attention_mask(ids)` | 1 up to the first end token, then 0 |
| `tokenize(text)` | ids without start, end, padding |
| `tokens(text)` | vocabulary strings ("</w>" ends a word) |
| `count(text)` | number of ids |
| `normalize(text)` | the NFC lower-case words the BPE works on |
| `decode(ids, skip_special=True)` | text |

## Vocabulary

`vocab_size()`, `token_id(token)` (end id when unknown), `token(id)` (`ValueError` outside).

## Differences and limits

- Matches the path without `ftfy`: mojibake and HTML entities are not repaired.
- `decode` equals `transformers` with `clean_up_tokenization_spaces=False`, outer spaces stripped.
- Unicode tables are version 14 (letters and numbers as `regex` 2026 sees them).
- One tokenizer is for one thread. Up to 65536 words are cached.
