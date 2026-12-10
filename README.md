# Selected ML Projects

A selection of my machine learning projects and degree theses from KTH Royal Institute of Technology, together with a recent independent project. The collection covers probabilistic modelling, deep learning, generative models, and LLM systems.

## Agentic Incident Response
*Independent project, 2026*

An LLM agent implemented from scratch in Python using MCP for iterative incident investigation. Compared BM25, dense retrieval and hybrid search, and evaluated open-weight models running on RunPod with vLLM. The best configuration achieved 72.7% accuracy (40/55 applications) on Hadoop logs, compared with 31.3% for the initial substring-search configuration. The same applications were used for development and evaluation.

[Code and experiments](https://github.com/walidjalil/agentic-incident-response)

## Automating the Evaluation of Generated Motion
*Master's thesis, KTH / SEED (Electronic Arts), 2026*

Investigated automated evaluation of human-likeness in generated motion using GENEA 2022 and 2023 data. Pre-trained a hierarchical transformer using self-supervised learning, fine-tuned models to predict human ratings, and compared transformer and convolutional autoencoder embeddings using Fréchet and kernel-based gesture distances.

[Thesis (PDF)](reports/master-thesis-seed.pdf)

## Variational Denoising Network
*DD2412 – Advanced Deep Learning | NeurIPS 2019 Reproducibility Challenge*

Reimplemented U-Net and DnCNN in PyTorch and combined them through a Bayesian variational objective to estimate clean images and noise distributions. Reproduced experiments and investigated architecture modifications. The extended model reached 39.37 dB PSNR and 0.9165 SSIM on SIDD validation, compared with 39.28 dB and 0.9086 reported in the original paper.

[Report (PDF)](reports/variational-denoising-network.pdf) · [Code](https://github.com/walidjalil/DD2412_project)

## Filtering Variational Objectives
*DT2119 – Speech and Speaker Recognition*

Compared ELBO, IWAE and particle-filter-based FIVO objectives for variational recurrent neural networks on sequential music data. Extended the original study with relative-entropy-based adaptive resampling and conducted 24 GPU-based experiments. FIVO performed best with four and eight particles on both datasets.

[Report (PDF)](reports/filtering-variational-objectives.pdf)

## Density Estimation using Real NVP
*ID2223 – Scalable Machine Learning and Deep Learning*

Reproduced Real NVP on CIFAR-10 using PyTorch, affine coupling layers and a multi-scale architecture, adapting parts of an existing implementation. Investigated numerical stability and automatic mixed precision on cloud GPUs. Achieved a mean validation negative log-likelihood of 3.47 bits per dimension over the final 40 epochs.

[Report (PDF)](reports/real-nvp.pdf) · [Code](https://github.com/walidjalil/ID2223-Project-Real-NVP)

## The Impact of Missing Data Imputation on HCC Survival Prediction
*Bachelor's thesis, KTH, 2018*

Compared KNN, MICE, MissForest and FAMD imputation on mixed-type clinical data in R. Combined imputation with clustering, synthetic oversampling and SVM classification, evaluating performance with accuracy, F1 and statistical tests. More complex imputation did not consistently improve classification on the dataset.

[Thesis (PDF)](reports/bachelor-thesis-hcc.pdf) · [DiVA](https://www.diva-portal.org/smash/get/diva2%3A1219115/FULLTEXT01.pdf) · [Code (R)](https://github.com/walidjalil/KEX.Missing.Data)

All reports retain their original authorship. Course projects were completed as part of my studies at KTH.
