# Benchmarks

Muse 1.4.13, single host, warm subprocess. Interleaved n=24 (shutil.move alternating):

- plugins validate: adapter median 16.96ms mean 16.98 min 15.56 max 18.02; native median 188.21 mean 188.37 min 184.03 max 194.43 (~11x slower).
- skills validate: 20.18ms vs 20.31ms — manifest-independent.
- diagnostics: adapter 13 (1 multiple-manifests, 7 allowed-tools, 5 unsupported-field); native 1 (multiple-manifests).
- compatibility: partial (8+7) vs full (8+0). skill enabledDefault null vs true.

Honest framing only: warning-reduction / fidelity at added validate cost.
