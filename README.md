<div align="center">

# DisasterMM

**An Event-Centric Multiview Multimodal Benchmark for Comprehensive Disaster Understanding**

[![IEEE GRSM](https://img.shields.io/badge/IEEE_GRSM-2026-00629B?style=flat-square)](https://ieeexplore.ieee.org/document/11866995)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FMGRS.2026.3759707-23455B?style=flat-square)](https://doi.org/10.1109/MGRS.2026.3759707)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-CAPTAIN--RS-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/CAPTAIN-RS)

Xiaokang Zhang<sup>1</sup> · Chufeng Zhou<sup>1</sup> · Leyan Ou<sup>1</sup> · Ruixiang Yu<sup>1</sup> · Jiazhen Xu<sup>1</sup><br>
Hangyu Ye<sup>1</sup> · Yaopeng Han<sup>1</sup> · Jie Zheng<sup>2</sup> · Chao Pang<sup>1,✉</sup> · Gui-Song Xia<sup>1</sup>

<sup>1</sup> School of Artificial Intelligence, Wuhan University &nbsp; · &nbsp; <sup>2</sup> Oriental Space Port Research Institute

[Paper](https://ieeexplore.ieee.org/document/11866995) · [Dataset](#dataset) · [Evaluation](#evaluation) · [Results](#results) · [Citation](#citation)

</div>

**Can a model tell what happened during a disaster without inventing what it cannot see?** DisasterMM tests this question across **51 real events** and **8 disaster types**. Each event brings together overhead imagery, before-and-after image pairs, and on-site photographs. Models answer questions about these observations, then use the answers to write a single disaster assessment.

## Same images, different answers

In one Midwest flood example, neither image shows obvious inundation. We kept the image pair and answer choices fixed and changed only the wording of the question.

| Prompt framing | Question | Models that correctly reported no visible flooding |
| --- | --- | ---: |
| Assumes flooding | How did the area covered by floodwater change? | **2 / 10** |
| Neutral | Which statement best describes the two images? | **8 / 10** |

Six models changed their answer. This example from Figure 6 illustrates **anchoring bias**. An event label can be correct for the region even when the images of a particular location show no visible flooding.

## Dataset

| Observation | Images | What the view reveals |
| --- | ---: | --- |
| Remote sensing · patches | 19,643 | Local damage to buildings, roads, and other assets |
| Remote sensing · regions | 712 | The extent and spatial pattern of damage across a larger area |
| On-site photographs | 2,195 | Local conditions, access constraints, and visible response activities |

The benchmark includes **54,454 visual questions** and **18,348 image–caption pairs**. Each event also has a manually written reference report and 20 evaluation items called *evidence atoms*. These capture 19 specific facts or relationships and one assessment of the event summary.

**Data access** · [CAPTAIN-RS on Hugging Face](https://huggingface.co/CAPTAIN-RS) is the release channel listed in the paper.

<details>
<summary><b>Event distribution and fixed test set</b></summary>

| Disaster type | All events | Test events | Events used for evaluation |
| --- | ---: | ---: | --- |
| Landslide | 24 | 2 | Asakura, Enshi |
| Flood | 10 | 2 | Midwest USA, Terai (Nepal) |
| Wildfire | 5 | 2 | Pedrógão Grande, Santa Rosa |
| Hurricane | 4 | 2 | Florence, Harvey |
| Tornado | 3 | 2 | Moore, Tuscaloosa |
| Volcanic eruption | 2 | 2 | Lower Puna, Fuego |
| Tsunami | 2 | 2 | Palu, Sunda Strait |
| Earthquake | 1 | 1 | Mexico City |
| **Total** | **51** | **15** | **All eight disaster types** |

The remote sensing imagery draws on GVLM, GF-FloodNet, BlessemFlood21, xBD, and seven additional landslide events. Table 2 of the paper describes the source of each annotation type, including the questions adapted from DisasterM3.

</details>

## From observations to a report

Consider the tornado event in Figure 3. Each view answers a different part of the same question about damage.

| Evidence | Observation |
| --- | --- |
| Overhead (OH) | Dense housing in the west gives way to more dispersed development in the east. |
| Temporal change (TC) | Comparing the two dates reveals a continuous east–west damage corridor. |
| On-site (OS) | Photographs show destroyed homes, damage to a commercial building, and debris among parked vehicles. |

A cross-view question asks how the local damage fits the regional pattern. A grounded report can describe the corridor and the types of damage visible within it. The photographs alone cannot establish how many people were affected.

## Evaluation

We evaluate **10 multimodal large language models from 7 families** in a zero-shot setting. The fixed test set contains **15 events**, each with equal weight in the event-level results.

| Dimension | What the model must establish | Metric |
| --- | --- | --- |
| D1 · Disaster context | What happened, and in what kind of setting? | Exact-match accuracy |
| D2 · Damage distribution | Where is the damage concentrated, and how far does it extend? | Exact-match accuracy |
| D3 · Affected assets | Which assets were affected, how severely, and in what numbers? | Exact-match accuracy |
| D4 · On-site response | Which conditions and response activities are visible? | Exact-match accuracy |
| D5 · Cross-view integration | Does the final report connect evidence across views and scales? | Normalized report score |
| D6 · Evidence consistency | Which claims are supported, and which rest on false premises? | Mean Set-F1 |

<details>
<summary><b>Evaluation protocol and scoring</b></summary>

1. **Evaluate individual views.** Use five input settings, covering OH and TC at patch and region scales, plus OS photographs. For each event, sample up to 400 questions separately for OH patches and TC patches, stratified by question category. Keep all valid region-level and on-site questions.
2. **Collect evidence.** Answer questions about individual views and questions that combine at least two views. Use the selected question–answer pairs as input to the report. For D1–D4, the predicted option set must exactly match the reference set.
3. **Score the report.** For D5, an external evaluator scores the final report against 20 equally weighted evidence atoms from 1 to 5. Convert the mean to a percentage with `D5 = 25 × (mean atom score − 1)`. Intermediate answers receive no direct credit toward D5.
4. **Check evidence consistency.** For D6, compute the F1 score between predicted and reference option sets for each question, then average the scores. An unparseable response scores zero. A question can contribute to both D6 and one of D1–D4.
5. **Aggregate by event.** Average D1–D6 within each event, then take the unweighted mean over the 15 events. Report VQA and captioning separately.

The paper uses each checkpoint’s native image processor, batch size 1, seed 42, and deterministic decoding with sampling disabled. The view-specific VQA evaluation in Table 4 contains 10,593 questions.

</details>

## Results

**Qwen3-VL-8B** leads the six-dimensional evaluation at **71.73%**. **InternVL3-14B** leads event-level VQA, while **Qwen3-VL-4B** leads captioning. The table reports event averages from Table 3, sorted by the six-dimensional score. Higher is better in every column.

| Model | VQA · EM-Acc (%) | Captioning · METEOR (%) | 6D average (%) |
| --- | ---: | ---: | ---: |
| Qwen3-VL-8B | 57.15 | 29.91 | **71.73** |
| InternVL3-14B | **57.35** | 28.61 | 70.85 |
| Qwen3-VL-4B | 51.30 | **29.92** | 67.20 |
| InternVL3-8B | 52.35 | 28.14 | 65.40 |
| Kimi-VL-A3B-Instruct | 49.72 | 28.14 | 60.97 |
| Kimi-VL-A3B-Thinking | 46.12 | 27.35 | 58.32 |
| LLaVA-OneVision-7B | 46.56 | 23.50 | 52.62 |
| GeoChat | 36.15 | 20.06 | 42.07 |
| EarthDial | 36.79 | 3.44 | 39.42 |
| GeoLLaVA-8K | 25.40 | 20.60 | 30.14 |

<details>
<summary><b>Best 6D score for each of the 15 events</b></summary>

| Event | Disaster type | Leading model | 6D average (%) |
| --- | --- | --- | ---: |
| Florence | Hurricane | Qwen3-VL-8B | 76.11 |
| Harvey | Hurricane | Qwen3-VL-8B | 75.76 |
| Midwest USA | Flood | Qwen3-VL-8B | 75.96 |
| Terai, Nepal | Flood | InternVL3-14B | 78.07 |
| Mexico City | Earthquake | Qwen3-VL-8B | 67.84 |
| Palu | Tsunami | Qwen3-VL-8B | 65.32 |
| Sunda Strait | Tsunami | Qwen3-VL-8B | 63.03 |
| Lower Puna | Volcanic eruption | Qwen3-VL-8B | 68.46 |
| Fuego | Volcanic eruption | Qwen3-VL-8B | 66.06 |
| Moore | Tornado | Qwen3-VL-8B | 67.72 |
| Tuscaloosa | Tornado | InternVL3-14B | 67.96 |
| Pedrógão Grande | Wildfire | InternVL3-14B | 74.02 |
| Santa Rosa | Wildfire | InternVL3-14B | 71.36 |
| Asakura | Landslide | Qwen3-VL-8B | 84.44 |
| Enshi | Landslide | Qwen3-VL-8B | 78.05 |

</details>

### What the report reveals

- **Connecting views is easier than limiting claims.** Across the 10 models, cross-view integration averaged **3.60/5**, while respecting the limits of the evidence averaged **2.74/5**. All 10 models showed this gap (Figure 7).
- **Correct answers can become incorrect reports.** In the Sunda Strait tsunami case, InternVL3-8B correctly identified a narrow inlet linking a bay to the sea. Its report then described the bay as entirely enclosed. The corresponding evidence atom scored **1/5** (Table 7 and accompanying analysis).

## Citation

If you use DisasterMM in your research, please cite our [IEEE Geoscience and Remote Sensing Magazine paper](https://doi.org/10.1109/MGRS.2026.3759707).

```bibtex
@article{zhang2026disastermm,
  title   = {{DisasterMM}: An Event-Centric Multiview Multimodal Benchmark for Comprehensive Disaster Understanding},
  author  = {Zhang, Xiaokang and Zhou, Chufeng and Ou, Leyan and Yu, Ruixiang and
             Xu, Jiazhen and Ye, Hangyu and Han, Yaopeng and Zheng, Jie and
             Pang, Chao and Xia, Gui-Song},
  journal = {IEEE Geoscience and Remote Sensing Magazine},
  year    = {2026},
  pages   = {2--22},
  doi     = {10.1109/MGRS.2026.3759707},
  url     = {https://ieeexplore.ieee.org/document/11866995}
}
```

**Corresponding author** · [Chao Pang](mailto:pangchao@whu.edu.cn)
