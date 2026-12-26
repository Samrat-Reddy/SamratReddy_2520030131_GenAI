# DSA Tutor — Release v0.2

## Release Information

- Project: DSA Tutor
- Version: v0.2
- Author: Samrat Reddy
- Roll Number: 2520030131
- Status: Verified

## Overview

Version 0.2 records the generation default selected from the
Week 11 experiment.

Greedy decoding was selected because it achieved the highest
measured pass rate of 70% (7/10).

## Configuration

The selected setting is stored in defaults.json:

- greedy: true
- do_sample: false

## Evidence

The Week 12 verification script checked all 90 generated answers
against the Week 11 summary.

| Setting | Pass Rate | Mean Words |
|---|---:|---:|
| Greedy | 70% | 29.20 |
| T=0.3 | 60% | 37.85 |
| T=1.2 | 55% | 34.55 |
| T=1.2 + k=10 | 50% | 36.25 |
| T=1.2 + p=0.9 | 50% | 41.05 |

## Verification Command

Run from the Week-12 directory:

    python experiment12.py

Expected verification:

- 90 answers verified.
- Greedy identified as the highest-scoring setting.
- defaults.json validated.
- Decision recorded in ADR-001.md.

## Limitations

The results are based on a 10-question DSA golden set.
The selected default is an experimental decision and does not
guarantee that every generated answer will be correct.