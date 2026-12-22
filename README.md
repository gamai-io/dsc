[![CI](https://github.com/gamai-io/dsc/actions/workflows/ci.yml/badge.svg)](https://github.com/gamai-io/dsc/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

# dsc — Deterministic Semantic Core + GTL/1

Offline, stdlib-first layer for agent decisions: normalize → deterministic fingerprints → lexical retrieval → hard checks → calibrated cache → proof of action.

## Why

Two failure modes dominate agent systems: **false semantic hits** (high cosine similarity that still passes contradictions) and **stale facts** (cached prices/stock served after they changed). `dsc` closes both with rules, not with a bigger model: canonical fingerprints, exact-number verification, and a two-stage cache with provenance.

## Components

- `dsc/normalize.py` — NFC + diacritics + numbers/units + negation, deterministic
- `dsc/fingerprints.py` — simhash64 / minhash128 / sha256 over canonical text
- `dsc/hdc.py` — int8 hyperdimensional document vectors (offline)
- `dsc/model.py` — BM25 stats + HDC vectors + per-category centroids
- `dsc/lexical.py`, `dsc/fusion.py` — lexical ranking + RRF fusion
- `dsc/cache.py` — two-stage semantic cache (exact → similarity) with TTL and guards
- `dsc/verify.py`, `dsc/detector.py` — claim verification, PoA/poisoning detectors
- `dsc/gtl.py` — GTL/1 trust layer: tool envelopes, receipts, replay, audit
- `dsc/accounting.py` — Decimal money math (VAT, FX, margins), round-half-up
- `dsc/amount.py` — money-field parser (`2.400,00`, `1.234.567,89`, `2,400.00`)
- `dsc/gate.py` — structural pre-LLM gate (shell/SQL intent) + `T1`/`T2` policy pre-filter;
  the single copy used by `gama-fastpath` (see `MIGRATION.md`)
- `dsc/cachepolicy.py` — "may this answer be replayed?" as data (freshness, clock,
  multi-step, state-changing tools); the single copy used by `gama-offline` and
  `gama-fastpath`

## Install / run

```bash
# from repo root
python3 -m unittest discover -s tests -t . -v
python3 -m dsc.cli analyze "VAT is 17% in BiH"
python3 -m dsc.bench
```

No network, no GPU, no randomness: same text → same bytes on every node.

## Reproduce

`python3 -m unittest discover -s tests -t .` — 243 tests, no external services.

Installable for other repos (the gate, money parser, cache key and cacheability
policy are the shared copies):

```bash
pip install "gamai-dsc @ git+https://github.com/gamai-io/dsc@<commit>"
python3 -c "from dsc.gate import check; from dsc.amount import parse_amount; from dsc.cachepolicy import fresh; print(check('rm -fr /'), fresh('lager 100011'))"
```

## Limitations

- Fingerprints are lexical; they do not replace embeddings, they gate them.
- The cache is per-process SQLite; distributed deployments need a shared store.
- Money math covers VAT/FX/margins only; statutory rules are your responsibility.

## License

Apache-2.0.

## Determinism you can check (asked on AI Lounge, 24 Nov 2026)

Same input, same fingerprint, offline — the property that ends an argument between two reviewers
weeks apart:

```bash
python3 -m dsc.cli analyze "VAT is 17% in BiH" | sha256sum   # run it twice
```

Measured 2026-11-24: two consecutive runs both give `198ca67e40b3e261` (first 16 hex of the output hash).
No network, no model, stdlib only.
