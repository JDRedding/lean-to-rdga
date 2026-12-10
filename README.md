# lean-to-rdga

A Lean 4 relational extraction and projection system.

Originally forked from:

patrik-cihal/lean-graph [https://github.com/patrik-cihal/lean-graph]

which provides dependency extraction and graph generation for Lean 4 definitions and theorems.

This project extends that foundation toward:

```text
Lean
   ↓
RSE-1
   ↓
RSE-2.1
   ↓
RDGA
   ↓
SID
   ↓
PED
   ↓
Q
   ↓
Γ
   ↓
MFE
```

## Current Goals

```text
Extract relational structure

Generate Relational Skeletons

Export RSE-2.1

Construct RDGA

Project to SID/PED

Support RDGMFEQ equation generation
```

## Attribution

The dependency extraction and graph generation foundation originates from:

patrik-cihal/lean-graph [https://github.com/patrik-cihal/lean-graph]

This repository builds upon that work and explores the transformation of Lean artifacts into relational algebraic and dynamic representations.
