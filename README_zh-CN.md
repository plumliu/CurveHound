<p align="center">
  <img src="docs/assets/banner.png" alt="CurveHound" width="760">
</p>

<p align="center">
  <a href="#引用"><img alt="论文：即将发布" src="https://img.shields.io/badge/Paper-Coming%20Soon-AE0879.svg"></a>
  <a href="https://plumliu.github.io/CurveHound/"><img alt="项目主页" src="https://img.shields.io/badge/website-plumliu.github.io%2FCurveHound-0F172A.svg"></a>
  <a href="#开源计划"><img alt="源码：即将开源" src="https://img.shields.io/badge/Code-Coming%20Soon-D25A0A.svg"></a>
  <a href="#benchmark-300"><img alt="Hugging Face benchmark-300" src="https://img.shields.io/badge/%F0%9F%A4%97%20benchmark--300-Coming%20Soon-0F766E.svg"></a>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <b>简体中文</b>
</p>

**CurveHound** 是一个面向科学文献图谱的视觉智能体框架，由通用 VLM 驱动智能体循环并搭配可逆局部像素工具，通过叠图审查与局部修补提取指定目标曲线。

---

## 动态演示

回放自 `benchmark-300` 真实会话，1080p 60 fps 高清视频见 [项目主页](https://plumliu.github.io/CurveHound/)。

<p align="center">
  <img src="docs/assets/raman-doublet.gif" alt="拉曼双峰亚像素精修" width="760"><br>
  <sub><b>1. 拉曼双峰，图 4c：</b><code>seed</code> 削平两座窄峰；智能体通过两轮 <code>fit_overlap</code> 精修将误差降至 0.31 px 与 0.57 px，达到 <b>F1 1.000 且 4 个峰全部命中</b>。</sub>
</p>

<p align="center">
  <img src="docs/assets/branch-crossing.gif" alt="单色多线交点解耦" width="760"><br>
  <sub><b>2. 单色交点，Curve 2：</b><code>seed</code> 误入 Curve 4 与 3，F1 仅 0.225；两框 <code>remove</code> 加两段路径引导画笔 <code>paint_corridor</code> 将曲线恢复至 <b>F1 0.996</b>。</sub>
</p>

---

## 智能体框架

<p align="center">
  <img src="docs/assets/Figure1.png" alt="图 1：CurveHound 智能体框架总览" width="880">
</p>

- **审查：** `view_dataset` 将原图淡化并双色叠绘当前草稿，品红标示墨迹支撑点，青绿标示桥接点，同时提供最近邻局部放大、原图绝对像素标尺与修改前后 `compare` 对照。
- **修补：** `pick_point` 负责起稿与点段删改，`paint_corridor` 以路径引导画笔局部补绘，`fit_overlap` 精修窄峰与深谷，`undo` 支持单步回退。
- **循环核验与导出：** 智能体逐轮核对叠图直至贴合原图墨迹，直接导出原图绝对像素坐标系下的分段有序点列，自然支持断口与回折双支。

---

## `benchmark-300` 实验结果

*共 300 张图、790 条具名系列。3 px 容差下，精确率 P、覆盖率 R、宏平均 F1 及峰、谷、交点命中率均为越高越好。*


| 模型               | 方法           |          P |          R |  宏平均 F1 |    峰命中 |    谷命中 |      交点 |  相对 Direct ΔF1（95% CI） |   轮数 / 费用 |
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

<sub>5,000 次面板聚类自助法 95% CI。†已计入完整 CurveHound 费用。Terra Direct 离线分段线性插值无额外费用可达 0.8512 F1，峰命中 92.3%，谷命中 92.1%。</sub>

### 外部基线配对对比

*同首击或锚点下的常规带宏平均 F1。*


| 底座模型           | LinePilot | SciDigitizer | Graph-FINDER (GT) | LineEX 1 px (GT) | ChartOCR 1 px (GT) | LineFormer 1 px（点击 / GT） | COF-PEAK | **CurveHound** |
| ------------------ | --------: | -----------: | ----------------: | ---------------: | -----------------: | ---------------------------: | -------: | -------------: |
| **DeepSeek-Flash** |    0.2665 |       0.5238 |            0.3951 |           0.2402 |             0.4615 |              0.7219 / 0.7602 |   0.4425 |     **0.8827** |
| **GPT-6-Luna**     |    0.2991 |       0.4834 |            0.3951 |           0.2398 |             0.4601 |              0.6938 / 0.7589 |   0.6469 |     **0.8519** |
| **GPT-6.1-Terra**  |    0.4250 |       0.5861 |            0.3951 |           0.2398 |             0.4601 |              0.7408 / 0.7589 |   0.8001 |     **0.9372** |

<sub>254 图严格无重合子集上 LineFormer 1 px GT-Oracle 为 0.7555，CurveHound 仍领先 +8.80 至 +17.70 pp。</sub>

<p align="center">
  <img src="docs/assets/Figure2.svg" alt="图 2：成本与精度帕累托前沿" width="880"><br>
  <sub><b>图 2：</b>成本与精度帕累托前沿及相对 Direct 的配对 F1 增量。</sub>
</p>

<p align="center">
  <img src="docs/assets/Figure3.svg" alt="图 3：典型高难材料图谱像素叠图对比" width="880"><br>
  <sub><b>图 3：</b>堆叠色谱、多值 CV 回路、单色虚线 XRD 与重叠 XPS C 1s 分峰叠图对比。</sub>
</p>

<p align="center">
  <img src="docs/assets/Figure4.svg" alt="图 4：收敛动态与类别增益" width="880"><br>
  <sub><b>图 4：</b>轮数收敛曲线、24 组模型×类别细分增益及双峰亚像素精修。</sub>
</p>

---

## `benchmark-300`


| 维度           | 说明                                                                                                                                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **规模与来源** | **300 张**真实单面板文献图，覆盖 277 篇文献与 **790 条具名系列**：129 张人工筛选材料学文献图，其余来自 UB-PMC 68 张、FigureSeer 32 张、CharXiv 29 张、XRDreader / ERAF4xrd 22 张与 Plot2Spectra 20 张。 |
| **领域分布**   | **材料域共 203 图 / 547 系列，占 69.2%：**衍射与光谱、电化学与能源、力学响应、热分析与 DMA、电学/磁学与物性。**非材料域共 97 图 / 243 系列，占 30.8%：**生物医学、计算与机器学习、数理统计及其他。 |
| **离线真值**   | **289 条**矢量源配准，**501 条**纯位图系列由隔离多模态代理 `GPT-6.2-Astra` 在 `high` 推理等级下独立标注，再经**人工两轮交叉复核**。 |
| **评测指标**   | 12 带 50% 横向范围的 3 px 常规带 F1，加 624 峰、267 谷与 98 交点共 196 条 `target_only` 记录。 |
| **托管方式**   | **Hugging Face，即将发布**，与 GitHub 源码仓库分离。 |

---

## 开源计划

- [X] **项目主页与动态演示：** `docs/index.html`、中英 README、图 1–4 与 1080p 循环视频
- [ ] **GitHub 智能体框架源代码：** `plot_paper/`、`configs/` 与 `tests/`，*Coming soon*
- [ ] **Hugging Face `benchmark-300` 与离线复现包：** *Coming soon*
- [ ] **论文预印本与正式引用：** *Coming soon*

---

## 引用

```bibtex
@article{curvehound2026,
  title   = {CurveHound: Closed-Loop Visual Digitization of Target Curves in Materials Science and Beyond},
  author  = {Anonymous Authors},
  journal = {Preprint (Coming soon)},
  year    = {2026}
}
```
