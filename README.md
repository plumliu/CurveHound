<p align="center">
  <img src="docs/assets/banner.png" alt="CurveHound" width="760">
</p>

<p align="center">
  <a href="#citation"><img alt="Paper: Coming Soon" src="https://img.shields.io/badge/Paper-Coming%20Soon-AE0879.svg"></a>
  <a href="https://plumliu.github.io/CurveHound/"><img alt="Project website" src="https://img.shields.io/badge/website-plumliu.github.io%2FCurveHound-0F172A.svg"></a>
  <a href="#release-roadmap"><img alt="Code: Coming Soon" src="https://img.shields.io/badge/Code-Coming%20Soon-D25A0A.svg"></a>
  <a href="#benchmark-300"><img alt="benchmark-300 on Hugging Face" src="https://img.shields.io/badge/%F0%9F%A4%97%20benchmark--300-Coming%20Soon-0F766E.svg"></a>
</p>

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="README_zh-CN.md">简体中文</a>
</p>

**CurveHound** is a visual agent harness that runs general-purpose VLMs in an iterative agent loop with reversible local pixel tools to inspect overlays, repair missed peaks and crossings, and extract named target curves.

---

## Agent loop demos

Replayed from real `benchmark-300` sessions; 1080p 60 fps looping videos are on the [Project Page](https://plumliu.github.io/CurveHound/).

<p align="center">
  <img src="docs/assets/raman-doublet.gif" alt="Raman doublet sub-pixel peak recovery" width="760"><br>
  <sub><b>1. Raman doublet, Fig. 4c:</b> <code>seed</code> clips both sharp tips; two localized <code>fit_overlap</code> calls in the agent loop recover both to 0.31 px & 0.57 px, reaching <b>F1 1.000 with all four peaks recovered</b>.</sub>
</p>

<p align="center">
  <img src="docs/assets/branch-crossing.gif" alt="Monochrome branch crossing repair" width="760"><br>
  <sub><b>2. Monochrome crossings, Curve 2:</b> <code>seed</code> exits onto Curves 4 & 3 at F1 0.225; two <code>remove</code> boxes and two <code>paint_corridor</code> brush strokes restore Curve 2 to <b>F1 0.996</b>.</sub>
</p>

---

## Agent harness

<p align="center">
  <img src="docs/assets/Figure1.png" alt="Figure 1: CurveHound visual agent harness overview" width="880">
</p>

- **See:** `view_dataset` fades the source plot and renders ink-supported points in magenta and inferred bridges in teal, with nearest-neighbor crops, absolute pixel rulers, and before/after `compare` views.
- **Act:** `pick_point` initializes and cleans branches, `paint_corridor` extends missing segments with a corridor-guided brush, `fit_overlap` refits clipped peaks and dips, and `undo` reverts the last edit.
- **Verify:** The VLM agent repeats visual checks across the agent loop until the draft matches source ink, exporting ordered multi-segment pixel traces for discontinuities and fold-back loops.

---

## Results on `benchmark-300`

*300 figures and 790 named series. Higher is better for P, R, Macro F1, and peak, dip, and crossing hit rates at 3 px tolerance.*


| Model              | Method         |          P |          R |   Macro F1 |      Peak |       Dip |  Crossing |     ΔF1 vs Direct (95% CI) |  Turns / Cost |
| ------------------ | -------------- | ---------: | ---------: | ---------: | --------: | --------: | --------: | --------------------------: | ------------: |
| **DeepSeek-Flash** | Direct         |     0.2007 |     0.1229 |     0.1456 |      9.5% |     12.0% |      9.5% |                          — |   1.1 / $6.83 |
| **DeepSeek-Flash** | Seed-Only      |     0.7131 |     0.5239 |     0.5307 |     37.2% |     35.2% |     58.2% |     +38.50 [+34.91, +42.04] |  — / $2.06† |
| **DeepSeek-Flash** | **CurveHound** | **0.8789** | **0.9041** | **0.8827** | **90.7%** | **86.8%** | **93.2%** | **+73.69 [+71.40, +75.96]** | 26.2 / $10.71 |
| **GPT-6-Luna**     | Direct         |     0.5936 |     0.4625 |     0.5057 |     72.1% |     56.2% |     38.8% |                          — |   1.0 / $0.81 |
| **GPT-6-Luna**     | Seed-Only      |     0.7057 |     0.5033 |     0.5119 |     42.1% |     37.1% |     53.1% |       +0.63 [−3.03, +4.19] |  — / $0.34† |
| **GPT-6-Luna**     | **CurveHound** | **0.8644** | **0.8599** | **0.8519** | **82.5%** | **76.8%** | **86.1%** | **+34.62 [+31.79, +37.63]** |  10.1 / $2.70 |
| **GPT-6.1-Terra**  | Direct         |     0.8601 |     0.8007 |     0.8174 |     92.0% |     91.8% |     78.6% |                          — |   1.0 / $5.06 |
| **GPT-6.1-Terra**  | Seed-Only      |     0.7946 |     0.6544 |     0.6648 |     53.5% |     47.2% |     70.4% |  −15.25 [−18.46, −11.86] |  — / $1.99† |
| **GPT-6.1-Terra**  | **CurveHound** | **0.9282** | **0.9633** | **0.9372** | **95.5%** | **95.9%** | **96.3%** |  **+11.98 [+9.88, +14.11]** |   7.7 / $9.20 |

<sub>5,000-replicate panel-clustered bootstrap 95% CIs. †Included in full CurveHound API spend. Offline linear interpolation of Terra Direct reaches 0.8512 F1, 92.3% peak hit, and 92.1% dip hit at no extra cost.</sub>

### External baselines

*Paired Macro F1 on matched clicks or anchors.*


| Backbone           | LinePilot | SciDigitizer | Graph-FINDER (GT) | LineEX 1 px (GT) | ChartOCR 1 px (GT) | LineFormer 1 px (Click / GT) | COF-PEAK | **CurveHound** |
| ------------------ | --------: | -----------: | ----------------: | ---------------: | -----------------: | ---------------------------: | -------: | -------------: |
| **DeepSeek-Flash** |    0.2665 |       0.5238 |            0.3951 |           0.2402 |             0.4615 |              0.7219 / 0.7602 |   0.4425 |     **0.8827** |
| **GPT-6-Luna**     |    0.2991 |       0.4834 |            0.3951 |           0.2398 |             0.4601 |              0.6938 / 0.7589 |   0.6469 |     **0.8519** |
| **GPT-6.1-Terra**  |    0.4250 |       0.5861 |            0.3951 |           0.2398 |             0.4601 |              0.7408 / 0.7589 |   0.8001 |     **0.9372** |

<sub>Strict 254-figure zero-overlap split: LineFormer 1 px GT-Oracle = 0.7555; CurveHound leads by +8.80 to +17.70 pp.</sub>

<p align="center">
  <img src="docs/assets/Figure2.svg" alt="Figure 2: Cost and accuracy Pareto frontier" width="880"><br>
  <sub><b>Figure 2:</b> Cost and accuracy Pareto frontier with paired F1 gains over Direct.</sub>
</p>

<p align="center">
  <img src="docs/assets/Figure3.svg" alt="Figure 3: Qualitative pixel overlays" width="880"><br>
  <sub><b>Figure 3:</b> Overlays on stacked chromatography, CV loops, monochrome dashed XRD, and XPS C 1s deconvolution.</sub>
</p>

<p align="center">
  <img src="docs/assets/Figure4.svg" alt="Figure 4: Agent convergence and category gains" width="880"><br>
  <sub><b>Figure 4:</b> Turn-budget convergence, all 24 category–model gains, and iterative sub-pixel peak refinement.</sub>
</p>

---

## `benchmark-300`


| Aspect              | Summary                                                                                                                                                                                                                                   |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scale & Sources** | **300** single-panel literature figures across 277 papers and **790 named series**: 129 curated real materials-science panels, 68 from UB-PMC, 32 from FigureSeer, 29 from CharXiv, 22 from XRDreader / ERAF4xrd, and 20 from Plot2Spectra. |
| **Domains**         | **Materials science, 203/547, 69.2%:** Diffraction & Spectroscopy, Electrochemistry & Energy, Mechanical, Thermal & DMA, Electrical/Magnetic & Properties. **Non-materials, 97/243, 30.8%:** Biomedical, CS & ML, Math/Stats & Other.     |
| **Ground Truth**    | **289** vector-registered series + **501** bitmap series annotated independently by isolated `GPT-6.2-Astra` agents at `high` reasoning effort, followed by **two rounds of human visual cross-review**.                                  |
| **Metrics**         | 12-band 50%-span 3 px Regular-Band F1, plus 624 peaks, 267 dips, and 98 crossings across 196 exit records scored by `target_only` hit.                                                                                                    |
| **Hosting**         | **Hugging Face, coming soon**, hosted separately from this code repository.                                                                                                                                                               |

---

## Release roadmap

- [X] **Project page & demos:** `docs/index.html`, bilingual README, Figures 1–4, and 1080p looping videos
- [ ] **Agent harness & source code on GitHub:** `plot_paper/`, `configs/`, and `tests/`, *Coming soon*
- [ ] **`benchmark-300` & reproduction bundle on Hugging Face:** *Coming soon*
- [ ] **Paper preprint & final citation:** *Coming soon*

---

## Citation

```bibtex
@article{curvehound2026,
  title   = {CurveHound: Closed-Loop Visual Digitization of Target Curves in Materials Science and Beyond},
  author  = {Anonymous Authors},
  journal = {Preprint (Coming soon)},
  year    = {2026}
}
```
