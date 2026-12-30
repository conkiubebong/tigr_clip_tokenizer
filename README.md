# tigr_clip_tokenizer

The CLIP text tokenizer (byte-level BPE) in pure Tigr: the ids Stable Diffusion's text encoder takes,
matching `transformers` `CLIPTokenizer` run without `ftfy`.

## Install

```
daomai install tigr_clip_tokenizer
```

Tested with DaoMai 0.2.69 on Windows x64.

## Quick start

```python
from clip_tokenizer import ClipTokenizer

tok: ClipTokenizer = ClipTokenizer("C:/models/sd15/tokenizer/merges.txt")
ids: list[int] = tok.encode("a studio portrait photo")     # 77 ids
print(ids[0:8], tok.decode(ids))
```

`merges.txt` comes with the model; it is not part of this repository. The model files are under the model's own
terms (for example CreativeML OpenRAIL-M for Stable Diffusion 1.5), not under this module's licence.

See [the API](clip_tokenizer/docs/README.md).

## Test

```
daomai run --path <repo> --mem-stats tests/test_clip_tokenizer.tg <tokenizer/merges.txt> <repo>/tests/data/golden.txt
```

`tests/data/golden.txt` holds 420 prompts with the ids and decodes recorded from `transformers` 4.56.2.

## Licence

MIT OR Apache-2.0, at your option: `clip_tokenizer/LICENSE-MIT` and `clip_tokenizer/LICENSE-APACHE`.
Upstream sources and their notices (transformers, OpenAI CLIP, Unicode data):
`clip_tokenizer/LICENSE-UPSTREAM`.
