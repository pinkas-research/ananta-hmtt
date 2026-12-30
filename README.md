# ananta-hmtt

[![CI](https://github.com/pinkas-research/ananta-hmtt/actions/workflows/ci.yml/badge.svg)](https://github.com/pinkas-research/ananta-hmtt/actions/workflows/ci.yml)

HMTT, the Hybrid Math-Text Tokenizer. It splits text into prose, LaTeX and code, tokenizes each
part by its own rules, and learns one byte-level BPE vocabulary over all of them. It is lossless:
`decode(encode(s)) == s` for every string, and a property test holds it to that.

It is a tokenizer, not a neural encoder. It is part of [Ananta](https://github.com/Prigoistic/ananta-oss),
research on small models that learn mathematics from an exact checker. No model uses it yet.

## Install

Python 3.11 or later.

```bash
git clone https://github.com/pinkas-research/ananta-hmtt.git
cd ananta-hmtt
pip install -e '.[dev]'
pytest
```

## Use

```python
from ananta.hmtt import HMTTDecoder, HMTTEncoder
from ananta.hmtt.training.corpus_builder import CorpusBuilder
from ananta.hmtt.training.vocab_trainer import VocabTrainer

CorpusBuilder().build_corpus(["Energy is $E = mc^2$.", "```python\nx = 1\n```"], "corpus.jsonl")
VocabTrainer(vocab_size=300, min_frequency=1).train(["corpus.jsonl"], "tokenizer.json")

text = "The roots are $x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}$."
ids = HMTTEncoder("tokenizer.json").encode(text)
assert HMTTDecoder("tokenizer.json").decode(ids) == text
```

The [reference](docs/hmtt.md) covers the command line, each stage of the pipeline and the limits.

## History

This code was split out of `ananta-oss` on 30 December 2026, with its git history. The retired
Tokenization Fidelity Score is kept in `archive/hmtt-v1/` for reference only.

## License

Apache 2.0.
