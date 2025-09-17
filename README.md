# digital-mouse-poc
Digital Mouse — Proof of Concept (PoC) 🐭
Minimal virtual mouse in a physics simulator with RL control

[License: MIT] [Status: Planning] [Contributions Welcome]

Status
Planning (no code yet). This repository is the scaffold for a future virtual mouse project. The goal is to demonstrate locomotion and navigation in a physics simulation using reinforcement learning.

Goal
A minimal virtual mouse body in a physics simulator with a Gymnasium-compatible environment and a PPO baseline that learns to walk on flat terrain, then navigate a simple T-maze.

Why this matters
- Ethics & impact: Virtual animals can help reduce reliance on live animal experiments by enabling rapid, reproducible experiments in silico.
- Research utility: A small, open PoC that others can extend (better morphology, sensors, neural controllers).

What this PoC will include (MVP)
- [ ] Physics sim: PyBullet (open) with a swap-able backend design for MuJoCo.
- [ ] Morphology: Simple 4-leg body, 8 actuated joints (hip/knee), torque control.
- [ ] Env API: Gymnasium-compatible FlatWalk-v0, TMaze-v0.
- [ ] Controller: PPO baseline (Stable-Baselines3).
- [ ] Logging & eval: Deterministic seeds, basic gait metrics, success rates.

Project Timeline (target ~12 weeks)
- Weeks 1–2: Scaffolding, morphology spec, contact tuning.
- Weeks 3–4: FlatWalk-v0 environment + PPO training baseline.
- Weeks 5–6: Robustness (domain randomization, slopes).
- Weeks 7–8: TMaze-v0 + cue-based navigation.
- Weeks 9–10: Optional whisker raycasts + ablations.
- Weeks 11–12: Docs, demo videos, reproducibility bundle, release v0.1.0.

Roadmap (high level)
- v0.1.0: Flat walking with PPO, reproducible runs, minimal report.
- v0.2.0: T-maze navigation + whisker sensors (raycasts).
- v0.3.0: Tail dynamics, terrain randomization suite.
- v0.4.0: Hooks for spiking neural controllers (NEST/Brian2).

See full roadmap in docs/roadmap.md.

Ethics Statement
This project aims to complement or reduce live animal usage by providing a transparent, reproducible simulation framework for locomotion and simple navigation experiments.

It is not a full digital twin; limitations and assumptions are explicitly documented in docs/ethics.md.

Getting Started
Code is not committed yet. The first release (v0.1.0) will provide:
- Install instructions (conda + pip).
- Example config files.
- One-command training/evaluation scripts.
- A short technical report in docs/.

Planned installation (coming in v0.1.0):
git clone https://github.com/<your-username>/digital-mouse-poc.git
cd digital-mouse-poc
pip install -r requirements.txt

Documentation (drafts)
- Overview (docs/overview.md) — motivation, scope, non-goals.
- Ethics (docs/ethics.md) — how this PoC contributes to 3Rs, limitations.
- Roadmap (docs/roadmap.md) — milestones and stretch goals.

Community & Hygiene
- Issue templates: bug reports, feature requests.
- Pull request template with contributor checklist.
- CITATION.cff for reproducible citations.
- CONTRIBUTING.md with coding style and contribution guidelines.
- CODE_OF_CONDUCT.md (Contributor Covenant v2.1).

Citation
If you use or extend this PoC, please cite using CITATION.cff.

License
MIT License © 2025 Alireza Minagar


Overview — Digital Mouse PoC

Problem & Motivation
The Digital Mouse Proof-of-Concept (PoC) aims to create a minimal virtual mouse in a physics simulator, controlled by reinforcement learning (RL), to explore locomotion and simple navigation tasks. This project is motivated by the need to reduce reliance on live animal experiments, aligning with the 3Rs (Replacement, Reduction, Refinement) in animal research. By providing a reproducible, open-source simulation framework, this PoC enables rapid experimentation and serves as a foundation for future extensions in virtual biology and neuroscience.

MVP Scope
- Physics simulation: PyBullet (default, open-source) with optional MuJoCo backend.
- Morphology: A simplified mouse model with four legs, eight actuated joints (hip and knee), and torque-based control.
- Environments: Gymnasium-compatible environments for flat walking (FlatWalk-v0) and T-maze navigation (TMaze-v0).
- Controller: A PPO-based RL agent using Stable-Baselines3.
- Evaluation: Metrics for gait stability, cost of transport, and maze navigation success, with deterministic seeds for reproducibility.

Non-Goals for v0.x
- Full physiological accuracy (e.g., detailed musculotendon models or high-fidelity brain simulations).
- Complex sensory systems beyond basic proprioception and optional whisker raycasts.
- Real-time performance or deployment on physical robots.

This document will be updated as the project progresses. See docs/roadmap.md for milestones and docs/ethics.md for ethical considerations.

Roadmap — Digital Mouse PoC

This document outlines the planned milestones and stretch goals for the Digital Mouse Proof-of-Concept (PoC), with a focus on delivering a minimal, reproducible simulation framework for virtual mouse locomotion and navigation.

Milestones
- v0.1.0 (Flat Walking)
  - Implement FlatWalk-v0 environment (Gymnasium-compatible).
  - Simple mouse morphology (4 legs, 8 joints) in PyBullet.
  - PPO baseline for flat terrain walking (Stable-Baselines3).
  - Basic metrics: gait stability, cost of transport.
  - Reproducible runs with deterministic seeds and logging.
  - Short technical report in docs/.

- v0.2.0 (T-Maze Navigation)
  - Implement TMaze-v0 environment with cue-based navigation.
  - Add whisker sensors (raycasts) for obstacle detection.
  - Evaluate navigation success rates and robustness.
  - Update documentation and release demo videos.

- v0.3.0 (Enhanced Dynamics)
  - Add tail dynamics to the mouse morphology.
  - Introduce terrain randomization (slopes, textures).
  - Expand evaluation metrics for robustness across conditions.

- v0.4.0 (Neural Controller Hooks)
  - Add hooks for spiking neural network controllers (e.g., NEST or Brian2).
  - Support integration with external neural models.
  - Document API for custom controller integration.

Stretch Goals
- Musculotendon models for more realistic locomotion.
- Low-resolution vision or odor plume simulation for navigation.
- Expanded terrain suite (e.g., uneven surfaces, obstacles).

Benchmarks
- Gait stability: Variance in center-of-mass trajectory.
- Cost of transport: Energy efficiency of locomotion.
- Maze success rate: Percentage of successful T-maze runs.

See docs/overview.md for project scope and docs/ethics.md for ethical considerations.

Ethics — Digital Mouse PoC

This document outlines the ethical considerations for the Digital Mouse Proof-of-Concept (PoC), emphasizing its role in supporting the 3Rs (Replacement, Reduction, Refinement) in animal research.

Contribution to 3Rs
- Replacement: This PoC provides a virtual mouse for locomotion and navigation experiments, offering an alternative to live animal testing where applicable.
- Reduction: By enabling rapid, reproducible in silico experiments, the project can reduce the number of live animals needed for certain research questions.
- Refinement: The simulation framework allows researchers to refine experimental designs before involving live animals, minimizing distress.

Limitations & Risks
- This PoC is not a full digital twin of a mouse. It uses simplified morphology (4 legs, 8 joints) and control (PPO-based RL), which may not capture complex physiological or behavioral traits.
- Over-generalization from simulation results to real animals is a risk. All assumptions (e.g., physics simplifications, reward designs) will be clearly documented to avoid misinterpretation.
- The project is not intended to fully replace live animal research but to complement it for specific use cases.

Commitment to Transparency
- All limitations, assumptions, and negative results will be openly documented in publications and reports.
- The project adheres to open-source principles, with code, configs, and logs available for scrutiny.
- Ethical considerations will be revisited as the project evolves, particularly for future extensions (e.g., neural controllers).

See docs/overview.md for project scope and docs/roadmap.md for planned milestones.


