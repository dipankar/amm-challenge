# AMM Fee Strategy Challenge: entry by Dipankar Sarkar

My entry to the [AMM Fee Strategy Challenge](https://ammchallenge.com): dynamic fee strategies, written in Solidity, for a constant-product automated market maker, plus the experiments and write-ups behind them.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

This repo is a fork of the challenge's official starter kit, [benedictbrady/amm-challenge](https://github.com/benedictbrady/amm-challenge), which supplies the simulator (`amm_competition/`, `amm_sim_rs/`), the `amm-match` CLI, the tests, and the base, starter and 30 bps baseline contracts. The other strategies in `contracts/src/`, the scripts in `experiments/`, and `research/`, `ANALYSIS.md`, `grid_search.py`, `parallel_harness.py` and `visualize.py` are my work. It is an independent entry, not affiliated with or endorsed by the challenge organizers.

## Results

Average edge per simulation from the local simulator, 500 simulations each (`uv run amm-match run <file> --simulations 500`):

| Strategy | File | Edge | Approach |
|----------|------|------|----------|
| **SigmaAdaptive** | `SigmaAdaptiveStrategy.sol` | **526.54** | State estimation: fair price, volatility and toxicity drive the fee |
| MaxEdgeFinal | `MaxEdgeFinalStrategy.sol` | 410.58 | 55 bps base, spikes to 125 bps after a detected arbitrage |
| WinningV5 | `WinningV5Strategy.sol` | 295.57 | 24 bps base, spikes to 65 bps after a detected arbitrage, fast decay |

Simulation `i` always uses seed `i`, so local runs are deterministic. The SigmaAdaptive score was re-run on the committed code (December 2026) and reproduced exactly. The MaxEdgeFinal and WinningV5 scores were recorded in the commit that added SigmaAdaptive and were not re-run here; the same command checks them. No result files are committed (`experiments/results/` is gitignored), so these numbers come from the CLI, not from stored outputs.

The challenge server uses its own seeds, so leaderboard scores differ from local ones. Compare strategies by the gap between them rather than by absolute values.

## Approach

The challenge hides the fair price. Each step the price follows geometric Brownian motion, arbitrageurs trade the AMM back toward it (negative edge for you), and retail orders are split between your AMM and a fixed 30 bps "normalizer" AMM by fee (positive edge for you). Your strategy only sees its own trades and sets a bid and an ask fee after each one.

**WinningV5 and MaxEdgeFinal: trade classification.** My earlier strategies (`WinningStrategy` through `WinningV5Strategy`, and the `MaxEdge*` family) classify each trade as arbitrage or retail by its size: a trade larger than a fixed share of reserves, or well above a running average (EWMA) of trade sizes, counts as arbitrage. A large trade spikes the fee (for example, 65 bps after an arb in WinningV5), which then decays back to a low base (24 bps) at a fixed rate per step. MaxEdgeFinal uses the same shape with a high base (55 bps) and a 125 bps post-arb fee. Grid searches over base fee, spike, threshold and decay are in `experiments/grid-search/` and `research/07_grid_search_results.md`. These plateaued at roughly 300 to 400 edge.

**SigmaAdaptive: state estimation.** The best strategy (`contracts/src/SigmaAdaptiveStrategy.sol`) does not classify trades. It estimates the hidden market state from every trade and sets fees as a function of that estimate:

- **Fair price estimate (pHat)**: backs out the implied price of each trade, adjusted for the fee paid, and blends it in (alpha 0.26 for the first trade in a step, 0.05 after that). Updates larger than a volatility-dependent gate, `max(10 x sigmaHat, 3%)`, are rejected as noise.
- **Volatility, arrival rate and size estimates** (sigmaHat, lambdaHat, sizeHat), used for the base fee.
- **Toxicity** = |spot - pHat| / pHat, charged with linear, quadratic and cubic terms so the fee rises sharply when the pool is badly mispriced.
- **Trade-aligned boost**: extra fee when a trade pushes in the same direction as the spot-to-pHat gap, which is what arbitrage looks like.
- **Asymmetric directional fees**: a larger discount on the side that pulls the price back toward pHat than on the side that moves it away.

This architecture is adapted from [jiayaoqijia/amm-challenge-yq](https://github.com/jiayaoqijia/amm-challenge-yq) (YQ's solution, MIT per its SPDX header), restructured with named constants for tuning. [ANALYSIS.md](ANALYSIS.md) explains why my own research stayed in the classification paradigm and what that cost.

## Running the simulations

Requirements: [uv](https://docs.astral.sh/uv/) and a Rust toolchain (the simulation engine and `pyrevm` are compiled during install). Solidity is compiled with `py-solc-x`, which downloads `solc` on first use.

```bash
git clone https://github.com/dipankar/amm-challenge.git
cd amm-challenge
uv sync --extra dev                     # installs deps and builds the Rust engine

# Score a strategy against the 30 bps normalizer
uv run amm-match run contracts/src/SigmaAdaptiveStrategy.sol --simulations 500

# Quick check, or validate without running
uv run amm-match run contracts/src/StarterStrategy.sol --simulations 10
uv run amm-match validate contracts/src/SigmaAdaptiveStrategy.sol

# Engine tests
uv run pytest tests
```

If you edit the Rust engine, rebuild it with `uv run maturin develop --release -m amm_sim_rs/Cargo.toml`. Without `--simulations`, `amm-match run` uses the challenge default of 1000.

To write your own strategy, copy `contracts/src/StarterStrategy.sol` (fixed 50 bps), change `getName()` and the fee logic in `afterInitialize` / `afterSwap`. Fees are WAD-scaled (`30 * BPS` = 30 bps, max 10%), and you get 32 storage slots plus `wmul`, `wdiv` and `sqrt` helpers. The full rules, interface and math are on [ammchallenge.com](https://ammchallenge.com) and in the [upstream README](https://github.com/benedictbrady/amm-challenge#readme).

## Repository layout

```
contracts/src/            Solidity strategies (catalogued in contracts/README.md)
  SigmaAdaptiveStrategy.sol   best strategy (state estimation)
  WinningV5Strategy.sol       best of the classification lineage
  StarterStrategy.sol         template; VanillaStrategy.sol is the 30 bps normalizer
experiments/              experiment scripts grouped by question (see experiments/README.md)
research/                 notes on the challenge mechanics, detection, parameter space and grid search
ANALYSIS.md               post-mortem: classification vs state estimation
grid_search.py            parameter search framework
parallel_harness.py       multiprocessing parameter sweeps
visualize.py              simulation plots (needs matplotlib: uv run --with matplotlib)
amm_competition/          simulator and amm-match CLI (upstream)
amm_sim_rs/               Rust simulation engine (upstream)
tests/                    pytest suite for the engine (upstream)
```

## License

MIT. See [LICENSE](LICENSE). The upstream framework declares MIT in its `pyproject.toml` and SPDX headers.
