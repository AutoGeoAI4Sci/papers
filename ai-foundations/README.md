# AI Foundations / AI 基础

This directory will curate the most durable AI, machine-learning, and computer-vision papers that provide reusable conceptual or technical foundations. It is for papers that change how later work represents, learns from, or reasons over data, not merely papers that report a strong benchmark result.

此目录将收录最具持久价值的 AI、机器学习与计算机视觉论文。入选论文应提供可复用的概念或技术基础，改变后续工作如何表征、学习或推理数据，而不只是报告一次较强的基准结果。

## Inclusion Criteria / 收录标准

- Introduces a durable model family, training principle, representation, or evaluation paradigm.
- Has clear primary-paper provenance and, when available, an official implementation or project page.
- Remains useful for the repository's long-term GeoAI, 3D vision-language, or spatial-intelligence agenda.

## Papers / 论文

### Harness²: Recursive Agent Harnessing for an Open World (2026)

- **Authors:** Ruiyao Xu, Yanfei Chen, Zhongying CuiZhu, Bhavana Dalvi Mishra, Yifei Ming, Han Yu, Rujun Han, Chen-Yu Lee, Tomas Pfister
- **Venue:** arXiv preprint, arXiv:2610.14224 (Northwestern University, Google Cloud AI Research)
- **Paper:** [https://arxiv.org/abs/2610.14224](https://arxiv.org/abs/2610.14224)
- **Code / Project:** [github.com/google-research/harness2](https://github.com/google-research/harness2) · [harness2.github.io](https://harness2.github.io)
- **Access note:** Open access on arXiv, but no redistribution licence is stated, so this entry links to arXiv instead of bundling the PDF. / arXiv 开放获取，但未声明可转载许可，故仅提供 arXiv 链接，不附 PDF。
- **Core contribution:** Treats the agent's execution harness, not only the model, as the object of recursive self-improvement. Task-level recursion edits the current task's harness through a contrastive Propose–Probe–Compose step that needs no ground-truth verifier; harnessing-level recursion distils those edits into a continual-improvement harness for future tasks. One step lifts GLM-5 and Gemini 3.5 Flash by up to 11.5 points on WorkBuddy-Bench, 4.5 on JobBench and 11.8 pp on LAB.
- **Why it matters here:** Direct evidence that the harness is a first-class lever on agent performance, which is the core claim behind harness-governed geospatial agents; its verifier-free editing is a reference point for open-world settings such as disaster response, where no ground truth exists at test time.
- **Limitations or open question:** Benchmarks are office, web and code tasks; whether self-edited harnesses stay auditable and safe in high-stakes, governed domains is untested.


## Entry Template / 条目模板

```markdown
## Paper Title (Year)

- **Authors:**
- **Venue:**
- **Paper:**
- **Code / Project:**
- **Core contribution:**
- **Why it matters here:**
- **Limitations or open question:**
```

See the [English README](../README.md) or [中文 README](../README.zh-CN.md) for the current core reading path.
