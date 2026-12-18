<h1 align="center">StateCraft: Augmenting Video World Models<br>with Abstract-State Reasoning</h1>

<p align="center">
  <a href="https://statecraft.insait.ai"><img alt="Project page" src="https://img.shields.io/badge/%F0%9F%8C%90%20Project-Page-13896b"></a>
  <a href="https://arxiv.org/abs/2610.19795"><img alt="arXiv" src="https://img.shields.io/badge/arXiv-2610.19795-b31b1b"></a>
  <img alt="Code" src="https://img.shields.io/badge/Code-coming%20soon-f5a524">
  <img alt="Data and weights" src="https://img.shields.io/badge/Data%20%26%20Weights-coming%20soon-f5a524">
</p>

<p align="center">
  <a href="https://insait.ai/lorenzo-venturoli/">Lorenzo Venturoli</a><sup>1,2</sup>,
  <a href="https://insait.ai/nedko-savov/">Nedko Savov</a><sup>1</sup>,
  <a href="https://xiwang1212.github.io/homepage/">Xi Wang</a><sup>3,4,5</sup>,
  <a href="https://scholar.google.com/citations?user=YYH0BjEAAAAJ&hl=en">Marc Pollefeys</a><sup>1,2,6</sup>,
  <a href="https://insait.ai/prof-luc-van-gool/">Luc Van Gool</a><sup>1</sup><br>
  <sup>1</sup>INSAIT, Sofia University &nbsp;&nbsp; <sup>2</sup>ETH Zurich &nbsp;&nbsp; <sup>3</sup>University of Ulm &nbsp;&nbsp; <sup>4</sup>TUM &nbsp;&nbsp; <sup>5</sup>MCML - Munich Center for Machine Learning &nbsp;&nbsp; <sup>6</sup>Microsoft
</p>

<p align="center">
  <a href="https://statecraft.insait.ai"><img src="assets/teaser.gif" alt="A rollout of StateCraft and NeuralOS next to the abstract-state graph. When a folder is revisited after 41 steps, StateCraft's frame matches its first visit (SSIM 0.99) while NeuralOS's differs (SSIM 0.73)." width="100%"></a>
</p>
<p align="center"><em>StateCraft pairs a language model that keeps an explicit, editable abstract state with a video world model that renders the current view.</em></p>

## Overview

Video world models generate only a partial view of the world at a time. Remembering past frames is not always enough: after a sequence of actions, they may no longer reflect the world. In a file manager, a single click can change folders that are not on screen.

**StateCraft** decouples a persistent, updatable **abstract state** from the **visual state**:

- **Abstract state**: a graph of views and their elements, kept up to date by a language model. It tracks every change, including changes out of view.
- **Visual state**: the current view, rendered by a video world model conditioned on the abstract state.

One interaction step:

1. **Retrieve.** A retriever finds the destination of the action in the graph and fetches it if it was seen before.
2. **Predict.** The language model reads the current view, the retrieved context and the action, without pixels, and predicts the next view and a diff that adds or modifies views and elements.
3. **Update.** The diff is applied to the abstract state.
4. **Render.** The elements of the next view are embedded by a frozen text encoder and condition the video model through cross-attention, together with past frames and the action.

<p align="center">
  <img src="assets/method_overview.png" alt="StateCraft overview. Left: the abstract-thinking module, where a VLM reads the action, the current node and retrieved context from the abstract-state graph and predicts a diff and the next node. Right: the observation-design module, where a video world model generates the next frame from past frames, action embeddings and the text-encoded components of the next node." width="100%">
</p>
<p align="center"><em>The language model updates the abstract state; the video world model renders the view it predicts.</em></p>

## Results

We evaluate on generative interfaces (GNOME Files), with a data collection pipeline that acts on real interface elements and a benchmark for generation quality, memory and controllability. On 240 held-out trajectories of 300 actions, the abstract state improves both video backbones on every metric.

| Model | SSIM ↑ | PSNR ↑ | ifreq-SSIM ↑ | ifreq-PSNR ↑ |
|---|:-:|:-:|:-:|:-:|
| NeuralOS | 0.85 | 20.92 | 0.82 | 19.04 |
| DFoT | 0.86 | 23.27 | 0.81 | 19.45 |
| CF++ | 0.78 | 18.49 | 0.79 | 18.99 |
| **StateCraft (DFoT)** | 0.92 | 27.63 | 0.92 | 28.06 |
| **StateCraft (CF++)** | **0.95** | **28.78** | **0.95** | **28.71** |

<sub>ifreq metrics weight frames by the inverse frequency of the state and element appearance, so frequently visited views do not dominate.</sub>

- **Memory.** Revisiting a folder after 32 to 512 actions, StateCraft's frame matches its first visit at about 0.9 SSIM; the baselines stay around 0.5-0.6.
- **Editing.** The abstract state is explicit, so it can be edited directly. The video follows 81% of edits, including changes made out of view.
- **Event-driven updates.** A small probe on the video model's activations skips 40.8% of language-model calls for a 0.57 dB cost.
- **3D.** In simulated houses, a switch lights a room the camera cannot see; conditioned on the room's light state, the video model renders it lit or dark in houses it never saw in training.

Interactive examples, rollouts, state editing and the 3D experiment are on the [project page](https://statecraft.insait.ai); details are in the [paper](https://arxiv.org/abs/2610.19795).

## Code

Code, data, benchmark and weights are coming soon. Stay tuned!

## Citation

```bibtex
@misc{venturoli2026statecraftaugmentingvideoworld,
  title         = {StateCraft: Augmenting Video World Models with Abstract-State Reasoning},
  author        = {Lorenzo Venturoli and Nedko Savov and Xi Wang and Marc Pollefeys and Luc Van Gool},
  year          = {2026},
  eprint        = {2610.19795},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2610.19795}
}
```
