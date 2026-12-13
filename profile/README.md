<div align="center">
 
# Orbispec Spectral Intelligence

**Transparent AI • Open Weights • CLI-First**

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Orbispec-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)](https://huggingface.co/Orbispec)
[![License](https://img.shields.io/badge/License-Apache_2.0-38BDF8?style=for-the-badge)](https://www.apache.org/licenses/LICENSE-2.0)
[![Focus](https://img.shields.io/badge/Focus-Glass--Box_AI-8B5CF6?style=for-the-badge)]()

</div>

---

## About Orbispec

**Orbispec** (*Orbital + Spectrum*) is an open-source AI lab dedicated to building, distilling, and inspecting lightweight, high-efficiency language models designed to run locally from the command line.

Just as spectroscopy breaks light into its spectrum to reveal what a star is made of, our mission is to turn black-box models into **glass-box systems** — open, auditable, and deeply understood down to their weights and layers.

---

## Model Lineup

- **[Orbispec-Pulse](https://huggingface.co/Orbispec/Orbispec-Pulse):** Fast local CLI model optimized for low-latency terminal workflows and rapid iteration.
- **[Orbispec-Vector](https://huggingface.co/Orbispec/Orbispec-Vector):** Balanced v1.0 daily driver for coding, instruction following, and structured reasoning.
- **[Orbispec-Probe](https://huggingface.co/Orbispec/Orbispec-Probe):** Research and inspection model for layer analysis, weight diffing, and mechanistic interpretability.

---

## Dual-Engine Architecture

- **`llama.cpp` (`.gguf`):** Ultra-fast, low-footprint daily execution in the terminal.
- **`PyTorch` (`.safetensors`):** Deep inspection, reverse engineering, and knowledge distillation.
