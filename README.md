<div align="center">

<!-- Se quiser exibir sua logo aqui depois, suba o arquivo logo.png neste repositório e descomente a linha abaixo -->
<!-- <img src="./logo.png" alt="Orbispec Logo" width="120" /> -->

# Orbispec

**Transparent AI • Open Weights • CLI-First**

[![GitHub](https://img.shields.io/badge/GitHub-orbispec-0D1117?style=for-the-badge&logo=github&logoColor=white)](https://github.com/orbispec)
[![License](https://img.shields.io/badge/License-Apache_2.0-38BDF8?style=for-the-badge)](https://www.apache.org/licenses/LICENSE-2.0)
[![Focus](https://img.shields.io/badge/Focus-Glass--Box_AI-8B5CF6?style=for-the-badge)]()

</div>

---

## About Orbispec

**Orbispec** (*Orbital + Spectrum*) is an open-source AI lab dedicated to building, distilling, and inspecting lightweight, high-efficiency language models designed to run locally from the command line.

Just as spectroscopy breaks light into its spectrum to reveal what a star is made of, our mission is to turn black-box models into **glass-box systems** — open, auditable, and deeply understood down to their weights and layers.

---

## Core Principles

- **100% Open & Permissive:** Models, datasets, training recipes, and tooling built strictly on **Apache 2.0** foundations.
- **Glass-Box Transparency:** Active research into mechanistic interpretability, layer inspection, weight diffing, and activation steering.
- **Dual-Engine Architecture:**
  - **`llama.cpp` (`.gguf`)** for ultra-fast, low-footprint daily execution in the terminal.
  - **`PyTorch` (`.safetensors`)** for deep inspection, reverse engineering, and distillation.
- **CLI-First Design:** Purpose-built for developers, local workflows, pipes, and deterministic logic/flows.

---

## Open Ecosystem Foundations

Our research, distillation pipelines, and derivative models build exclusively upon transparent, Apache 2.0 licensed model families:

| Family | Role in Orbispec |
| :--- | :--- |
| **SmolLM3** | Rapid local prototyping & compact CLI baselines |
| **OLMo 3** | Open-data reference, interpretability & training analysis |
| **LLM360 K2** | Transparent teacher workflows & architecture study |
| **Gemma 4** | High-efficiency edge & distillation foundation |

---

## Roadmap

- [x] Organization identity & open-source architecture (`Orbispec`)
- [ ] Modular CLI engine with custom `logic` & `flows`
- [ ] **`Orbispec-0.1-3B-Proto`** — First local prototype (`.safetensors` + `.gguf`)
- [ ] Mechanistic interpretability lab (`lab/`) & weight-inspection tools
- [ ] **`Orbispec-1.0`** — Distilled, benchmarked local model targeting high speed-to-intelligence efficiency

---

## Connect & Contribute

- **Source Code, CLI & Lab:** [github.com/orbispec](https://github.com/orbispec)
- **Models & Datasets:** [huggingface.co/orbispec](https://huggingface.co/orbispec)
