# tc-kalman-fusion

Data-driven tropical cyclone track and intensity forecasting: global AI weather models fused with a Kalman/ensemble filter, extended toward a regional high-resolution intensity branch.
 
## Idea
 
Global AI weather models (GraphCast, Pangu-Weather, AIFS, ...) now match or beat physics-based NWP on tropical cyclone **track**, but underestimate **intensity** because they're trained at coarse resolution. Rather than post-hoc image super-resolution on a single model's output, this project:
 
1. Runs several pretrained global AI models on the same storm to get independent track estimates.
2. Fuses them with an Ensemble Kalman Filter, treating each model as a noisy sensor of a shared latent storm state (position, velocity, intensity) — replacing static multi-model averaging (as used operationally, e.g. TVCA/HCCA) with sequential Bayesian fusion across models *and* forecast cycles.
3. Produces a situationally-aware uncertainty ellipse from the filter covariance, instead of a historical-percentile cone.
4. Later: adds a regional, high-resolution branch (TC-centered reanalysis, dynamically constrained by the global model's large-scale steering) to address the intensity/structure gap.
## Status
 
- [ ] MVP0 — inference-only track extraction from pretrained models, verified against IBTrACS
- [ ] MVP1 — EnKF fusion across models, uncertainty ellipse
- [ ] MVP2 — cross-cycle consistency, RI flagging
- [ ] Stage 3 — regional high-resolution intensity branch
## Data
 
- **Ground truth**: [IBTrACS](https://www.ncei.noaa.gov/products/international-best-track-archive) (global best track), [ATCF](https://ftp.nhc.noaa.gov/atcf/) a-decks (operational forecast archive, for consensus benchmarking)
- **Initial conditions**: ERA5 via [WeatherBench2](https://weatherbench2.readthedocs.io/) Zarr store
- **Model weights**: pretrained checkpoints for GraphCast / Pangu-Weather / AIFS, run via [Earth2MIP](https://github.com/NVIDIA/earth2mip) or native repos
## Repo layout
 
```
data/           # download/cache scripts, no large files committed
tracking/       # vortex tracker (MSLP min / 850hPa vorticity max)
models/         # thin wrappers around pretrained AI model inference
fusion/         # Kalman/EnKF state estimator and cycle-consistency logic
eval/           # verification against IBTrACS/ATCF, skill scores, plots
notebooks/      # exploratory analysis
```
 
## Setup
 
```bash
git clone <repo-url>
cd tc-kalman-fusion
pip install -r requirements.txt
```
 
## References
 
- Lam et al., 2023 — GraphCast
- Bi et al., 2023 — Pangu-Weather
- Lang et al. — AIFS (ECMWF)
- HITS / ISTM (Shanghai Typhoon Institute) — regional AI constrained by large-scale AI circulation
- NHC Forecast Verification Reports (annual) — baseline metrics and skill scoring methodology
