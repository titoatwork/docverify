# DocVerify

Research-grade document authenticity detection + structured field extraction.

> Status: scaffolding. Metrics go in RESULTS.md only after scripts produce them.

## Pipeline

```
image -> [A] Tamper Detector -> score + mask
              |-- score >= tau -> REJECT
              +-- score < tau  -> [B] VLM Field Extractor -> JSON
```

See Makefile targets and configs/ for compute profiles (t4/midrange/a100).
