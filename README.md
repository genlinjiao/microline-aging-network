# microline-aging-network

Code and deposited artifacts for "The aging loop network: inflammatory-metabolic
edges amplify cascade progression in a seven-loop mechanistic twin"
(Jiao Genlin, submitted manuscript).

## Layout

- `code/` — seven loop pipelines (proteostasis, epigenetic, mitochondrial QC,
  aging-senescence ratio, telomere, immune, metabolic), five standalone edge
  pipelines, the segmented network co-simulator (`network_sim.py`), and the
  figure scripts. Python 3.9+, numpy/matplotlib only.
- `output/` — one deposited JSON artifact per verification channel run, plus the
  full network trajectory archive (`network_sim_traj_l1.npz`).
- `figures/` — Figures 1–4 as published.
- `manuscript/` — manuscript source (markdown).

## Reproducibility

Every pipeline is deterministic (fixed-seed-free ODE integration, no
stochastic components); outputs are byte-reproducible. The κ = 0 fidelity
channel (`network_sim.py`, channel F) re-verifies on every run that the
decoupled network is bitwise identical to the original clocks at the checked
endpoints.

## Verification channels

Each coupling edge passes three pre-registered channels (amplification,
temporal, transduction) before network entry. The network result is compared
against two controls: the decoupled arm (the v1 star re-implemented) and a
no-feedback arm (same budget, acyclic). Operator-splitting error is quantified
by segment refinement; see the manuscript's Methods section for the protocol.

## License

MIT (code). Manuscript text: CC BY-NC-ND 4.0.
