# Selected ML Projects

A selection of my machine learning projects and degree theses from KTH Royal Institute of Technology, together with independent work. The collection covers probabilistic modelling, deep learning, generative models and LLM systems.

## Current Research & Development

**Continual Learning for LLM Agents (In Progress)**

Exploring memory-based reinforcement learning and self-evolving agent architectures inspired by [Memento](https://arxiv.org/abs/2508.16153), [Memento-II](https://arxiv.org/abs/2512.22716) and [Memento-Skills](https://arxiv.org/abs/2603.18743). The aim is to implement and evaluate an agent that learns from experience through persistent skill memory, reflective updates and adaptive skill retrieval, without updating the underlying LLM weights.

## Completed Projects

<table width="100%">
<tr>
<td>
<p><strong>Agentic Incident Response</strong></p>
<p><img src="https://img.shields.io/static/v1?label=&amp;message=Python&amp;color=1e3a5f&amp;style=flat-square" alt="Python"> <img src="https://img.shields.io/static/v1?label=&amp;message=MCP&amp;color=475569&amp;style=flat-square" alt="MCP"> <img src="https://img.shields.io/static/v1?label=&amp;message=Qwen4&amp;color=426b91&amp;style=flat-square" alt="Qwen4"> <img src="https://img.shields.io/static/v1?label=&amp;message=vLLM&amp;color=475569&amp;style=flat-square" alt="vLLM"> <img src="https://img.shields.io/static/v1?label=Accuracy&amp;message=72.7%25&amp;color=287451&amp;style=flat-square" alt="Accuracy: 72.7%"></p>
<p>An LLM-based agent for investigating and diagnosing system incidents through iterative tool calling and retrieval. The agent loop is implemented from scratch in Python, without an agent orchestration framework.</p>
<p>Evaluated different retrieval methods, prompting strategies and context management techniques on 55 Hadoop applications spanning over 35 million tokens. The best Qwen4 configuration achieved <strong>72.7% accuracy (Macro F1: 0.717)</strong>, compared to 31.3% using literal substring search and 70.9% achieved by GPT-6.2 Sol (XHigh) using its native harness.</p>
<p>The results highlight the potential of smaller open-weight models combined with task-specific agent architectures as cost-effective alternatives to frontier models. The same applications were used for development and evaluation; the comparison is not a controlled cost or latency benchmark.</p>
<p><sub><strong>Methods &amp; Technologies:</strong> Python, MCP, native tool calling, BM25, BGE-M3, Qdrant, hybrid retrieval (RRF), Qwen3-8B, Qwen4-35B-A3B-FP8, vLLM, RunPod.</sub></p>
<p><a href="https://github.com/walidjalil/agentic-incident-response">Source code and experimental results</a></p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td>
<p><strong>Automating the Evaluation of Generated Motion</strong><br>
<sub><strong>Master's Thesis – SEED, Electronic Arts &amp; KTH</strong></sub></p>
<p><img src="https://img.shields.io/static/v1?label=&amp;message=PyTorch&amp;color=1e3a5f&amp;style=flat-square" alt="PyTorch"> <img src="https://img.shields.io/static/v1?label=&amp;message=Transformers&amp;color=426b91&amp;style=flat-square" alt="Transformers"> <img src="https://img.shields.io/static/v1?label=&amp;message=Multi-GPU&amp;color=475569&amp;style=flat-square" alt="Multi-GPU"> <img src="https://img.shields.io/static/v1?label=&amp;message=NVIDIA+A100&amp;color=475569&amp;style=flat-square" alt="NVIDIA A100"></p>
<p>Investigated machine learning approaches for automatically evaluating the human-likeness of generated motion in embodied agents, using data from the GENEA 2022 and 2023 challenges.</p>
<p>Pre-trained a hierarchical transformer (Hi-TRS) through self-supervised learning and explored alternative motion embeddings for distributional similarity metrics. Developed and evaluated LSTM, Bi-LSTM with attention, and transformer-based models for predicting human quality assessments (Mean Opinion Scores).</p>
<p>Conducted single- and multi-GPU training experiments, using gradient accumulation to handle memory-intensive transformer training. Peak VRAM usage reached 76 GB during Hi-TRS training.</p>
<p>The experiments demonstrated moderate correlations with human judgments and identified limitations of existing objective evaluation metrics.</p>
<p><sub><strong>Methods &amp; Technologies:</strong> Python, PyTorch, Transformers, self-supervised learning, fine-tuning, representation learning, Fréchet Gesture Distance, kernel-based distance metrics, multi-GPU training, NVIDIA A100, gradient accumulation, statistical evaluation.</sub></p>
<p><a href="https://github.com/walidjalil/motion-evaluation-thesis-Electronic-Arts">Source code</a> | <a href="reports/master-thesis-seed.pdf">Master's thesis</a></p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td>
<p><strong>Variational Denoising Network (VDN)</strong><br>
<sub><strong>NeurIPS 2019/2020 Reproducibility Challenge – DD2412, Deep Learning, Advanced Course, KTH</strong></sub></p>
<p><img src="https://img.shields.io/static/v1?label=&amp;message=PyTorch&amp;color=1e3a5f&amp;style=flat-square" alt="PyTorch"> <img src="https://img.shields.io/static/v1?label=&amp;message=U-Net+%2F+DnCNN&amp;color=426b91&amp;style=flat-square" alt="U-Net / DnCNN"> <img src="https://img.shields.io/static/v1?label=&amp;message=Multi-GPU&amp;color=475569&amp;style=flat-square" alt="Multi-GPU"> <img src="https://img.shields.io/static/v1?label=&amp;message=Google+Cloud&amp;color=475569&amp;style=flat-square" alt="Google Cloud"> <img src="https://img.shields.io/static/v1?label=Course+grade&amp;message=A&amp;color=287451&amp;style=flat-square" alt="Course grade: A"></p>
<p>Reproduced and extended the paper <em>Variational Denoising Network: Toward Blind Noise Modeling and Removal</em>. Implemented U-Net and DnCNN architectures from scratch in PyTorch, combining them within a Bayesian framework to jointly estimate clean images and noise distributions.</p>
<p>Communicated with the original authors to clarify implementation details and investigate discrepancies between the paper, source code and training logs. Conducted GPU training experiments on Google Cloud Platform using NVIDIA Tesla V100 and P100 GPUs, including multi-GPU setups, with 320,000 image patches per epoch.</p>
<p>An extended architecture with a deeper DnCNN and Randomized ReLU achieved a PSNR of <strong>39.37 dB</strong> and SSIM of <strong>0.9165</strong> on SIDD validation, compared to 39.28 dB and 0.9086 reported in the original paper.</p>
<p><sub><strong>Methods &amp; Technologies:</strong> Python, PyTorch, OpenCV, Bayesian inference, variational inference, U-Net, DnCNN, ELBO, image denoising, multi-GPU training, Google Cloud Platform.</sub></p>
<p><strong>Course grade:</strong> A</p>
<p><a href="https://github.com/walidjalil/DD2412_project">Source code</a> | <a href="reports/variational-denoising-network.pdf">Project report</a></p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td>
<p><strong>Filtering Variational Objectives (FIVO)</strong><br>
<sub><strong>DT2119 – Speech and Speaker Recognition, KTH</strong></sub></p>
<p><img src="https://img.shields.io/static/v1?label=&amp;message=TensorFlow&amp;color=1e3a5f&amp;style=flat-square" alt="TensorFlow"> <img src="https://img.shields.io/static/v1?label=&amp;message=Variational+inference&amp;color=426b91&amp;style=flat-square" alt="Variational inference"> <img src="https://img.shields.io/static/v1?label=&amp;message=Particle+filters&amp;color=475569&amp;style=flat-square" alt="Particle filters"> <img src="https://img.shields.io/static/v1?label=&amp;message=Google+Cloud&amp;color=475569&amp;style=flat-square" alt="Google Cloud"> <img src="https://img.shields.io/static/v1?label=Course+grade&amp;message=A&amp;color=287451&amp;style=flat-square" alt="Course grade: A"></p>
<p>Investigated and compared variational objectives for sequential generative models, based on the paper <em>Filtering Variational Objectives</em> (NeurIPS 2017).</p>
<p>Implemented and trained Variational Recurrent Neural Networks (VRNNs) using ELBO, IWAE and particle-filter-based FIVO objectives. Extended the original study by incorporating a relative-entropy-based adaptive resampling strategy from separate research on Sequential Monte Carlo methods.</p>
<p>Conducted 24 experiments on polyphonic music datasets using NVIDIA T4 GPUs on Google Cloud Platform. FIVO outperformed ELBO and IWAE with smaller particle populations, while the experiments also highlighted the sensitivity to particle count and resampling strategies.</p>
<p><sub><strong>Methods &amp; Technologies:</strong> Python, TensorFlow, LSTM, Bayesian inference, variational inference, importance sampling, Sequential Monte Carlo (SMC), particle filters, adaptive resampling, Google Cloud Platform.</sub></p>
<p><strong>Course grade:</strong> A</p>
<p><a href="reports/filtering-variational-objectives.pdf">Project report</a></p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td>
<p><strong>Density Estimation using Real NVP</strong><br>
<sub><strong>ID2223 – Scalable Machine Learning and Deep Learning, KTH</strong></sub></p>
<p><img src="https://img.shields.io/static/v1?label=&amp;message=PyTorch&amp;color=1e3a5f&amp;style=flat-square" alt="PyTorch"> <img src="https://img.shields.io/static/v1?label=&amp;message=Normalizing+flows&amp;color=426b91&amp;style=flat-square" alt="Normalizing flows"> <img src="https://img.shields.io/static/v1?label=&amp;message=Mixed+precision&amp;color=475569&amp;style=flat-square" alt="Mixed precision"> <img src="https://img.shields.io/static/v1?label=&amp;message=Google+Cloud&amp;color=475569&amp;style=flat-square" alt="Google Cloud"> <img src="https://img.shields.io/static/v1?label=Course+grade&amp;message=A&amp;color=287451&amp;style=flat-square" alt="Course grade: A"></p>
<p>Reproduced experiments from the paper <em>Density Estimation using Real NVP</em>, investigating normalizing flows for generative modeling and tractable density estimation.</p>
<p>Implemented a multi-scale architecture using affine coupling layers, invertible transformations and ResNets, with parts adapted from an existing implementation. Addressed numerical instabilities through gradient clipping and input clamping.</p>
<p>Conducted training experiments on CIFAR-10 using Google Cloud Platform. Introduced automatic mixed precision (AMP) to reduce GPU memory consumption and computational cost while maintaining comparable model performance. Switching from NVIDIA K80 to T4 GPUs with mixed precision reduced training time from over two hours to 15–20 minutes per epoch.</p>
<p>Achieved a mean validation negative log-likelihood of <strong>3.47 bits per dimension</strong> over the final 40 epochs, close to the original paper's reported test result of 3.49 (a different evaluation setup).</p>
<p><sub><strong>Methods &amp; Technologies:</strong> Python, PyTorch, Normalizing Flows, Real NVP, ResNet, generative modeling, density estimation, mixed precision, GPU memory optimization, Google Cloud Platform.</sub></p>
<p><strong>Course grade:</strong> A</p>
<p><a href="https://github.com/walidjalil/ID2223-Project-Real-NVP">Source code</a> | <a href="reports/real-nvp.pdf">Project report</a></p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td>
<p><strong>The Impact of Missing Data Imputation on HCC Survival Prediction</strong><br>
<sub><strong>Bachelor's Thesis – Engineering Physics, KTH</strong></sub></p>
<p><img src="https://img.shields.io/static/v1?label=&amp;message=R&amp;color=1e3a5f&amp;style=flat-square" alt="R"> <img src="https://img.shields.io/static/v1?label=&amp;message=SVM&amp;color=426b91&amp;style=flat-square" alt="SVM"> <img src="https://img.shields.io/static/v1?label=&amp;message=Imputation&amp;color=475569&amp;style=flat-square" alt="Imputation"> <img src="https://img.shields.io/static/v1?label=&amp;message=Statistics&amp;color=475569&amp;style=flat-square" alt="Statistics"></p>
<p>Investigated the impact of missing data imputation methods on machine learning-based survival prediction for patients with hepatocellular carcinoma (HCC).</p>
<p>Compared four imputation methods: K-Nearest Neighbors, missForest, Multiple Imputation by Chained Equations (MICE), and Factor Analysis of Mixed Data (FAMD). Applied cluster-based oversampling to address class imbalance and trained Support Vector Machines for one-year survival prediction.</p>
<p>Evaluated classification performance and statistical significance across imputation methods. KNN and missForest achieved approximately <strong>73% accuracy and an F1-score of 0.80</strong>, with no statistically significant performance differences between KNN, missForest and FAMD in the reported experiments.</p>
<p><sub><strong>Methods &amp; Technologies:</strong> R, SVM, missing data imputation, Random Forest, K-means++, SMOTE, statistical hypothesis testing, ANOVA, Tukey HSD.</sub></p>
<p><a href="https://github.com/walidjalil/KEX.Missing.Data">Source code</a> | <a href="reports/bachelor-thesis-hcc.pdf">Bachelor's thesis</a></p>
</td>
</tr>
</table>

All reports retain their original authorship.
