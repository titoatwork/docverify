# DocVerify

Research-grade **document authenticity detection** + gated structured field extraction.

Given a photo/scan of an ID, invoice, or form, the system answers:

1. **Is this authentic, or has the image been tampered with?** â†’ image-level score + pixel mask  
2. **If authentic, what does it say?** â†’ structured JSON (VLM path; Phase 4)

```
image â”€â”€â–¶ [A] Tamper Detector â”€â”€â–¶ score + mask
                 â”‚
                 â”œâ”€ score â‰¥ Ï„ â”€â”€â–¶ REJECT (return mask, no extraction)
                 â”‚
                 â””â”€ score < Ï„ â”€â”€â–¶ [B] VLM Field Extractor â”€â”€â–¶ JSON fields
```

Ï„ is chosen on **validation** for a target false-positive rate (default **FPR â‰¤ 1%**), not 0.5.

## Headline results (seed 42, profile `t4`)

Measured by scripts in this repo â€” see [`RESULTS.md`](RESULTS.md).

| Model | Image AUC | Image AP | Pixel IoU | Pixel F1 |
|-------|----------:|---------:|----------:|---------:|
| Scratch ResNet-50 (cls only) | 0.602 | 0.641 | â€” | â€” |
| Pretrained ResNet-50 (cls only) | 0.362â€  | 0.566 | â€” | â€” |
| RGB-only Swin-T + FPN | 0.969 | 0.973 | 0.611 | 0.725 |
| **Dual-stream (RGB + noise)** | **0.972** | **0.978** | **0.657** | **0.761** |

â€  Polarity-inverted; oriented â‰ˆ 0.64. Classification-only baselines stay weak under the crop-at-native-res protocol.

- Compression-metadata **shortcut probe AUC 0.54** (pass) â€” synthetic data does not leak double-JPEG labels.
- Noise stream ablation: **+3.6 pp pixel-F1**, **+0.35 pp AUC** over RGB-only.

## Design highlights

- **No full-image 224 resize as the main path** â€” train on 384Ã—384 crops at native resolution; inference will tile.
- **Dual-stream detector**: pretrained hierarchical RGB backbone + noise stream (fixed SRM + Bayar constrained conv) + FPN localization + top-k image score.
- **Synthetic tampers** with matched whole-image JPEG recompression (copy-move, splice, text replace, erasure).
- **Document-ID splits** (zero source-document overlap across train/val/test).
- **Baselines before the good model** â€” scratch CNN â†’ pretrained CNN â†’ RGB-only â†’ dual-stream.
- Robustness harness + VLM extraction + FastAPI gate: scaffolded; full Phase 3â€“5 next.

## Quick start

```bash
git clone https://github.com/titoatwork/docverify.git
cd docverify
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -e .
# CUDA (example â€” match your driver; this project used torch 2.6.0+cu124 on Python 3.13):
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124
pip install -r requirements.txt
copy .env.example .env   # optional: HF_TOKEN, WANDB_API_KEY
python scripts/env_check.py
python -m pytest tests/ -q
```

### Data + train

```bash
# Build synthetic dataset (procedural docs + tampers)
python scripts/prepare_data.py --profile t4

# Train all four detectors (long on 6GB GPU)
python scripts/train_all_detectors.py --profile t4 --epochs 12

# Or only RGB-only + dual-stream after baseline numbers exist
python scripts/train_seg_models.py --profile t4 --epochs 12
```

### Make targets

| Target | Purpose |
|--------|---------|
| `make env-check` | GPU / VRAM / torch smoke test |
| `make data` | Prepare datasets |
| `make train-detector` | Train dual-stream |
| `make eval-robustness` | Perturbation harness (Phase 3) |
| `make train-vlm` | QLoRA extraction (Phase 4) |
| `make serve` | FastAPI (Phase 5) |
| `make test` | pytest |

Windows without Make: use the `python scripts/...` commands above.

## Project layout

```
docverify/
â”œâ”€â”€ configs/          # profiles, detector, vlm, robustness
â”œâ”€â”€ src/docverify/    # data, models, train, eval, vlm, serve, utils
â”œâ”€â”€ scripts/          # thin CLIs
â”œâ”€â”€ tests/
â”œâ”€â”€ artifacts/        # gitignored checkpoints; tracked figures + metric tables
â””â”€â”€ RESULTS.md        # measured tables only
```

## Compute profile

Default **`t4`**: Swin-T, 384px crops, subset data â€” fits **RTX 3050 6GB**.  
Override: `DOCVERIFY_PROFILE=midrange|a100`.

## Secrets

Never commit credentials. See `.env.example`.

| Variable | Fallback |
|----------|----------|
| `HF_TOKEN` | Anonymous HF downloads |
| `WANDB_API_KEY` | Local CSV + TensorBoard |
| Kaggle | Manual CASIA under `data/raw/casia2` |

## Status

| Phase | Status |
|-------|--------|
| 0 Scaffold | Done |
| 1 Data + shortcut probe | Done |
| 2 Detector baselines + dual-stream | Done |
| 3 Robustness + failure analysis | Done |
| 3.5 ELA / recompression loop | Next |
| 4 VLM field extraction | Planned |
| 5 Pipeline + latency | Planned |
| 6 Final write-up polish | Partial |

### Robustness headline (Phase 3)

| Model | Clean AUC | Worst-case AUC | Gap |
|-------|----------:|---------------:|----:|
| RGB-only Swin | 0.969 | 0.354 | 0.615 |
| **Dual-stream** | **0.972** | **0.504** | **0.469** |

Worst cell: strong **print–scan** simulation. Details in [`RESULTS.md`](RESULTS.md) and [`FAILURE_ANALYSIS.md`](FAILURE_ANALYSIS.md).

## License

Code: MIT. Dataset licenses (CASIA, CORD, SROIE, FUNSD, â€¦) apply to any external data you download yourself.

