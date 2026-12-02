---
layout: page
permalink: /projects/aiscientist/exam-benchmark/
title: "ETH Exam Benchmark: Evaluating AI on Science Tasks"
description: How far are open models from doing science and engineering? A first measurement on 631 non-public exams from all 16 departments of ETH Zurich, as step one of the ⚛️ AI Scientist.
og_image: https://arnoutdevos.github.io/assets/img/ai-scientist/og-image.png
nav: false
---

<p class="study-back"><a href="/projects/aiscientist/">← ⚛️ AI Scientist: Automating Research</a></p>

## Introduction {#exam-introduction}

An AI Scientist should be judged like a scientist: on real problems, by each field's own standards. As a first measurement, we ask how well open models solve the exams that the 16 departments of ETH Zurich set their own students, from mathematics and physics to engineering, architecture, and management.

## Related work {#exam-related-work}

MMLU (<a href="#ref-hendrycks2021" class="cite">Hendrycks et al., 2021</a>) and GPQA (<a href="#ref-rein2023" class="cite">Rein et al., 2023</a>) test knowledge with multiple-choice questions, and Humanity's Last Exam (<a href="#ref-phan2025" class="cite">Phan et al., 2025</a>) targets the frontier of human knowledge. SciBench (<a href="#ref-wang2024" class="cite">Wang et al., 2024</a>) and MMMU (<a href="#ref-yue2024" class="cite">Yue et al., 2024</a>) use college-level problems, the latter with images. Closest to ours, LEXam (<a href="#ref-fan2026" class="cite">Fan et al., 2026</a>) uses 340 real law exams. Our benchmark covers every department of one university, uses non-public exams that cannot have leaked into training data, and grades open-ended and drawn answers against the official rubrics.

## Experimental setup {#exam-setup}

**Data.** 631 past exams with their official solutions and rubrics. We adapt the input pipeline to each department's exam formats, so pipelines differ per department. The exams are not published, so they must not leave ETH: we evaluate only open-weight models, served by the sovereign [inference API](https://docs.cscs.ch/services/inference/api/) at CSCS, the Swiss National Supercomputing Centre.

**Models** (weights on Hugging Face):

- [GLM 5.3 Flash](https://huggingface.co/zai-org/GLM-5.3-Flash) (320B)
- [DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) (552B)
- [Qwen 3.6](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) (35B) and [Qwen 3.8](https://huggingface.co/Qwen/Qwen3.8-27B) (27B)
- [Nemotron 3 Super](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-BF16) (120B)
- [Gemma 4](https://huggingface.co/google/gemma-4-31B-it) (31B)
- [Kimi K2.7](https://huggingface.co/moonshotai/Kimi-K2.7-Code) (1T)
- [Mistral Small 3.2](https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506) (24B)
- Apertus 1.5 ([8B](https://huggingface.co/swiss-ai/Apertus-v1.5-8B), [70B](https://huggingface.co/swiss-ai/Apertus-v1.5-70B))
- [gpt-oss](https://huggingface.co/openai/gpt-oss-120b) (120B)

**Grading.** Each model answers alone and with a harness (tools, plans, retrieval, extra calls). LLM graders score the answers against the rubrics and are checked against hand-graded samples.

## Results {#exam-findings}

<figure class="exam-chart">
  <div class="exam-chart-scroll">
{% include ai-scientist-exam-results.svg %}
  </div>
  <figcaption>Best open-model score per department, preliminary (November 2026). Pipelines and graders differ per department, so compare within a row, not across rows.</figcaption>
</figure>

- **Top open models already score about 90%** on text-based questions in most departments.

### Ablation: figures in, figures out {#multimodality}

In civil engineering, we split every graded answer by whether the question contains figures, whether the solution is a figure, and what kind of answer is expected.

<figure class="exam-chart">
  <div class="exam-chart-scroll">
{% include ai-scientist-exam-ablation.svg %}
  </div>
  <figcaption>Civil engineering, the four strongest open models (DeepSeek V4.1 Flash, GLM 5.3 Flash, Kimi K2.7, Qwen 3.6 35B), both runs of 278 exam parts, preliminary. Answers cut off at the time limit count as lost.</figcaption>
</figure>

- **Figures cost the most.** On questions with figures, scores drop by 15 to 20%, and no model can yet draw an answer.

### What helps, and can we trust the grades? {#harness-and-graders}

**Harness lift shrinks as models get stronger.** Tools, plans or extra calls add up to +21% for weaker models, and about nothing once a model is above 85%.

<figure class="exam-chart">
  <div class="exam-chart-scroll">
{% include ai-scientist-harness-lift.svg %}
  </div>
  <figcaption>Score without and with a harness. Each row is one model with one harness in one department (in grey), sorted by the score without harness.</figcaption>
</figure>

**Automatic graders work, with checks.** The best open models grade within about 3% of hand-checked grades, but models can game them by writing longer answers.

<figure class="exam-chart">
  <div class="exam-chart-scroll">
{% include ai-scientist-grader-check.svg %}
  </div>
  <figcaption>Open models as graders on the same 50 random answers, against hand-checked grades (Civil Engineering). Lines show the uncertainty range. In Mechanical Engineering, the grader matched 199 of 200 hand checks and caught 20 of 20 planted errors.</figcaption>
</figure>

## Discussion {#exam-discussion}

On text, open models are close to what an exam asks of a good student. The gap is in figures, drawn answers, and long calculations that hit time limits, and since harnesses barely help the strongest models, better harnesses alone will not close it.

These results are preliminary: pipelines and graders differ per department, three departments are not yet fully scored, graders were checked on samples and reward length, and cut-off answers count as wrong.

## Conclusion and future work {#exam-future-work}

Open models on sovereign infrastructure already pass most text-based university exams, but not yet the parts of science and engineering that live in figures and designs. Next, we move from exams, with fixed questions and known answers, to engineering and research tasks: designs that meet a specification, with many correct answers and no answer key. We are building towards:

- **Simulation-based verifiers.** Task generators whose answers are checked by domain simulators, such as circuit simulation and finite elements, so any design can be graded without an answer key or an LLM grader.
- **Training, not only testing.** Using these checks as rewards for reinforcement learning, with the real ETH exams kept as an unseen test.
- **Tools at test time.** No tools, code only, or the simulator in the loop, to separate what a model knows from what it can do with tools.
- **Design outputs and longer tasks.** Drawing and plotting tools, and continuing answers past time limits.

<details class="exam-contributors"><summary>Contributors</summary>A. Devos (lead), B. Bhawana, L. Borovina, L. Charvillat, K. Chau, L. Chimienti, V. Ciuperceanu, B. Croso, M. Di Sabatino, S. Ergatoudi, A. Fauret, E. Felvinczi, Q. Gao, T. Hamprecht, L. Hof, N. Jungck, J. Lafuente Baeza, T. Le Fur, M. Llull, K. Mandon, I. Popescu, A. L. Ravi Shankar Geetha, W. Remy, P. Rheinboldt, D. Russica, D. Švažas, K. Sycheva, R. Tipurita, D. Vuijk, Y. Yang, M. Yavorskyi, A. Zghal, X. Zhan, Q. Zheng.</details>

## References

<ul class="references">
  <li id="ref-fan2026">Fan, Y., Ni, J., Merane, J., et al. (2026). LEXam: Benchmarking Legal Reasoning on 340 Law Exams. <em>ICLR</em>. <a href="https://arxiv.org/abs/2505.12864">arXiv:2505.12864</a></li>
  <li id="ref-hendrycks2021">Hendrycks, D., Burns, C., Basart, S., et al. (2021). Measuring Massive Multitask Language Understanding. <em>ICLR</em>. <a href="https://arxiv.org/abs/2009.03300">arXiv:2009.03300</a></li>
  <li id="ref-phan2025">Phan, L., et al. (2025). Humanity's Last Exam. <a href="https://arxiv.org/abs/2501.14249">arXiv:2501.14249</a> · <a href="https://agi.safe.ai/">agi.safe.ai</a></li>
  <li id="ref-rein2023">Rein, D., Hou, B. L., Stickland, A. C., et al. (2023). GPQA: A Graduate-Level Google-Proof Q&amp;A Benchmark. <a href="https://arxiv.org/abs/2311.12022">arXiv:2311.12022</a></li>
  <li id="ref-wang2024">Wang, X., Hu, Z., Lu, P., et al. (2024). SciBench: Evaluating College-Level Scientific Problem-Solving Abilities of Large Language Models. <em>ICML</em>. <a href="https://arxiv.org/abs/2307.10635">arXiv:2307.10635</a></li>
  <li id="ref-yue2024">Yue, X., Ni, Y., Zhang, K., et al. (2024). MMMU: A Massive Multi-discipline Multimodal Understanding and Reasoning Benchmark for Expert AGI. <em>CVPR</em>. <a href="https://arxiv.org/abs/2311.16502">arXiv:2311.16502</a></li>
</ul>
