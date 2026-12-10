# Selected ML Projects

A selection of my machine learning projects and degree theses from KTH Royal Institute of Technology, together with independent work. The collection covers probabilistic modelling, deep learning, generative models and LLM systems.

## Agentic Incident Response

An LLM-based agent for investigating and diagnosing system incidents through iterative tool calling and retrieval. The agent loop is implemented from scratch in Python, without an agent orchestration framework.

Evaluated different retrieval methods, prompting strategies and context management techniques on 55 Hadoop applications spanning over 35 million tokens. The best Qwen4 configuration achieved **72.7% accuracy (Macro F1: 0.717)**, compared to 31.3% using literal substring search and 70.9% achieved by GPT-6.2 Sol (XHigh) using its native harness.

The results highlight the potential of smaller open-weight models combined with task-specific agent architectures as cost-effective alternatives to frontier models. The same applications were used for development and evaluation; the comparison is not a controlled cost or latency benchmark.

**Methods & Technologies:** Python, MCP, native tool calling, BM25, BGE-M3, Qdrant, hybrid retrieval (RRF), Qwen3-8B, Qwen4-35B-A3B-FP8, vLLM, RunPod.

[Source code and experimental results](https://github.com/walidjalil/agentic-incident-response)

## Automating the Evaluation of Generated Motion
**Master's Thesis – SEED, Electronic Arts & KTH**

Investigated machine learning approaches for automatically evaluating the human-likeness of generated motion in embodied agents, using data from the GENEA 2022 and 2023 challenges.

Pre-trained a hierarchical transformer (Hi-TRS) through self-supervised learning and explored alternative motion embeddings for distributional similarity metrics. Developed and evaluated LSTM, Bi-LSTM with attention, and transformer-based models for predicting human quality assessments (Mean Opinion Scores).

Conducted single- and multi-GPU training experiments, using gradient accumulation to handle memory-intensive transformer training. Peak VRAM usage reached 76 GB during Hi-TRS training.

The experiments demonstrated moderate correlations with human judgments and identified limitations of existing objective evaluation metrics.

**Methods & Technologies:** Python, PyTorch, Transformers, self-supervised learning, fine-tuning, representation learning, Fréchet Gesture Distance, kernel-based distance metrics, multi-GPU training, NVIDIA A100, gradient accumulation, statistical evaluation.

[Master's thesis](reports/master-thesis-seed.pdf)

## Variational Denoising Network (VDN)
**NeurIPS 2019 Reproducibility Challenge – DD2412, Deep Learning, Advanced Course, KTH**

Reproduced and extended the paper *Variational Denoising Network: Toward Blind Noise Modeling and Removal*. Implemented U-Net and DnCNN architectures from scratch in PyTorch, combining them within a Bayesian framework to jointly estimate clean images and noise distributions.

Communicated with the original authors to clarify implementation details and investigate discrepancies between the paper, source code and training logs. Conducted GPU training experiments on Google Cloud Platform using NVIDIA Tesla V100 and P100 GPUs, including multi-GPU setups, with 320,000 image patches per epoch.

An extended architecture with a deeper DnCNN and Randomized ReLU achieved a PSNR of **39.37 dB** and SSIM of **0.9165** on SIDD validation, compared to 39.28 dB and 0.9086 reported in the original paper.

**Methods & Technologies:** Python, PyTorch, OpenCV, Bayesian inference, variational inference, U-Net, DnCNN, ELBO, image denoising, multi-GPU training, Google Cloud Platform.

**Course grade:** A

[Source code](https://github.com/walidjalil/DD2412_project) | [Project report](reports/variational-denoising-network.pdf)

## Filtering Variational Objectives (FIVO)
**DT2119 – Speech and Speaker Recognition, KTH**

Investigated and compared variational objectives for sequential generative models, based on the paper *Filtering Variational Objectives* (NeurIPS 2017).

Implemented and trained Variational Recurrent Neural Networks (VRNNs) using ELBO, IWAE and particle-filter-based FIVO objectives. Extended the original study by incorporating a relative-entropy-based adaptive resampling strategy from separate research on Sequential Monte Carlo methods.

Conducted 24 experiments on polyphonic music datasets using NVIDIA T4 GPUs on Google Cloud Platform. FIVO outperformed ELBO and IWAE with smaller particle populations, while the experiments also highlighted the sensitivity to particle count and resampling strategies.

**Methods & Technologies:** Python, TensorFlow, LSTM, Bayesian inference, variational inference, importance sampling, Sequential Monte Carlo (SMC), particle filters, adaptive resampling, Google Cloud Platform.

**Course grade:** A

[Project report](reports/filtering-variational-objectives.pdf)

## Density Estimation using Real NVP
**ID2223 – Scalable Machine Learning and Deep Learning, KTH**

Reproduced experiments from the paper *Density Estimation using Real NVP*, investigating normalizing flows for generative modeling and tractable density estimation.

Implemented a multi-scale architecture using affine coupling layers, invertible transformations and ResNets, with parts adapted from an existing implementation. Addressed numerical instabilities through gradient clipping and input clamping.

Conducted training experiments on CIFAR-10 using Google Cloud Platform. Introduced automatic mixed precision (AMP) to reduce GPU memory consumption and computational cost while maintaining comparable model performance. Switching from NVIDIA K80 to T4 GPUs with mixed precision reduced training time from over two hours to 15–20 minutes per epoch.

Achieved a mean validation negative log-likelihood of **3.47 bits per dimension** over the final 40 epochs, close to the original paper's reported test result of 3.49 (a different evaluation setup).

**Methods & Technologies:** Python, PyTorch, Normalizing Flows, Real NVP, ResNet, generative modeling, density estimation, mixed precision, GPU memory optimization, Google Cloud Platform.

**Course grade:** A

[Source code](https://github.com/walidjalil/ID2223-Project-Real-NVP) | [Project report](reports/real-nvp.pdf)

## The Impact of Missing Data Imputation on HCC Survival Prediction
**Bachelor's Thesis – Engineering Physics, KTH**

Investigated the impact of missing data imputation methods on machine learning-based survival prediction for patients with hepatocellular carcinoma (HCC).

Compared four imputation methods: K-Nearest Neighbors, missForest, Multiple Imputation by Chained Equations (MICE), and Factor Analysis of Mixed Data (FAMD). Applied cluster-based oversampling to address class imbalance and trained Support Vector Machines for one-year survival prediction.

Evaluated classification performance and statistical significance across imputation methods. KNN and missForest achieved approximately **73% accuracy and an F1-score of 0.80**, with no statistically significant performance differences between KNN, missForest and FAMD in the reported experiments.

**Methods & Technologies:** R, SVM, missing data imputation, Random Forest, K-means++, SMOTE, statistical hypothesis testing, ANOVA, Tukey HSD.

[Source code](https://github.com/walidjalil/KEX.Missing.Data) | [Bachelor's thesis](reports/bachelor-thesis-hcc.pdf)

---

All reports retain their original authorship.
