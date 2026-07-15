# deep-learning-architectures

Vereinfachte, gut lesbare PyTorch-Implementierungen wichtiger Deep-Learning-Architekturen und der Loss-Funktionen, die sie benutzen — kein Tutorial-Niveau, sondern kompakte, korrekte Referenzimplementierungen zum Nachvollziehen, Experimentieren und Wiederverwenden.

## Struktur

- **`vit/`** — Vision Transformer: Patch-Embedding, Positional Encoding, Attention-Block-Varianten.
- **`llm/`** — Sprachmodell-Architekturen: Attention-Varianten (MHA/GQA/MQA), Positional-Encoding-Schemata (RoPE etc.), Transformer-Block-Aufbau.
- **`vlm/`** — Vision-Language-Modelle: Cross-Attention/Fusion-Ansätze zwischen Bild- und Text-Encodern.
- **`losses/`** — Loss-Funktionen-Bibliothek: Standard- und erweiterte Varianten (z.B. Contrastive/InfoNCE, Focal Loss, Label Smoothing) mit klaren mathematischen Herleitungen im Docstring.
- **`tests/`** — Korrektheitschecks (Shape-Tests, Gradient-Checks, Vergleich gegen Referenzwerte).

## Setup

```bash
pip install -r requirements.txt
```

## Status

Gerade aufgesetzt (2026-07-16) — Struktur steht, Implementierungen folgen.
