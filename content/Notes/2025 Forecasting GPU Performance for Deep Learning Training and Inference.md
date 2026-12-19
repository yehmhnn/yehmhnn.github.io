---
title: "2025 Forecasting GPU Performance for Deep Learning Training and Inference"
created: "2026-11-26 13:06"
tags file:
---
# Paper at a Glance

- **Paper:** Forecasting GPU Performance for Deep Learning Training and Inference
- **Authors:** Seonho Lee, Amar Phanishayee, Divya Mahajan
- **Venue:** ASPLOS 2025
- **Framework:** NeuSight
- **Paper:** https://arxiv.org/abs/2407.13853
- **Code:** https://github.com/sitar-lab/NeuSight
- **Source version:** arXiv v3, December 2024, accepted at ASPLOS 2025.

- **The 12-Year-Old Explanation:**
  - Imagine wanting to know how quickly a new factory can complete a huge job without having access to the factory.
  - Instead of guessing how long the entire job takes, you divide it into small, repetitive tasks.
  - You know how many workers the factory has and their maximum working speed. You learn how efficiently workers perform individual tasks from older factories.
  - You combine these estimates to predict when the entire job will finish, even if the new factory is much larger and faster than any factory you have previously observed.

- **The Problem:**
  - Predict the execution latency of deep learning workloads on previously unseen GPUs without benchmarking the target workload on the target hardware.
  - Generalize simultaneously across:
    - New GPU architectures.
    - Larger tensor dimensions.
    - New neural network architectures.
    - Different hardware and software configurations.

- **The Core Idea:**
  - Exploit the fact that GPUs execute large tensor operations as collections of smaller, repetitive computational units called tiles.
  - Learn hardware utilization at tile granularity rather than directly learning entire kernel execution times.
  - Reconstruct latency using analytical models of GPU execution and hardware performance limits.

- **Why It Matters:**
  - Researchers can estimate the performance of hardware they cannot yet access.
  - Model developers can evaluate architectural decisions before expensive deployment.
  - Infrastructure planners can compare GPUs and parallelization strategies without exhaustive benchmarking.

- **The Main Contribution:**
  - A hybrid analytical and machine-learning performance predictor designed for extrapolation.
  - The novelty is not tiling, roofline analysis, or neural networks individually, but their integration into a hardware-aware prediction mechanism.
  - The central intellectual contribution is choosing a more generalizable learning target and encoding known execution behavior explicitly.
  - **Research theme:** Better inductive bias rather than greater predictor complexity.


# Prerequisite Knowledge

- **GPU Streaming Multiprocessor (SM)**
  - **Definition:** A GPU execution unit containing computational resources, scheduling mechanisms, and local memory.
    - A GPU contains many SMs capable of processing workloads concurrently.
  - **Relevance:** NeuSight treats SMs as repeating hardware units and expresses workload requirements relative to per-SM resources.

- **GPU Kernel**
  - **Definition:** A computational operation dispatched to a GPU, such as matrix multiplication, softmax, or element-wise addition.
  - **Relevance:** A neural network consists of many such operations. Predicting their individual execution times enables model-level latency estimation.

- **GEMM and BMM**
  - **Definition:**
    - GEMM: General Matrix Multiplication.
    - BMM: Batched Matrix Multiplication, performing multiple matrix multiplications together.
  - **Relevance:** Matrix operations dominate execution time in many transformer architectures. Consequently, their prediction accuracy strongly influences overall accuracy.

- **Tiling**
  - **Definition:** Dividing a large tensor operation into smaller computational regions.
    - In matrix multiplication, each output tile corresponds to a subset of the output matrix.
    - A tile loads the required input elements and computes its corresponding output.
    - Tiles can be distributed across SMs.
  - **Relevance:** Tiling transforms arbitrarily large operations into smaller, comparatively regular prediction problems.
    - A larger matrix does not necessarily require fundamentally different computations; it may simply require more tiles.

- **Execution Waves**
  - **Definition:** Groups of tiles that can be processed concurrently by available SMs.
    - In a simplified model, a GPU with 100 SMs processing 250 tiles requires three waves.
  - **Relevance:** NeuSight explicitly models workload scaling through the number of waves instead of expecting a neural network to discover this relationship.

- **Wave Quantization**
  - **Definition:** Execution inefficiency caused by a partially occupied final wave.
    - For example, 101 tiles on 100 SMs require another wave even though only one SM is needed for the remaining tile.
  - **Relevance:** Explains why latency does not always increase smoothly with workload size.

- **FLOPs vs. FLOPS**
  - **Definition:**
    - FLOPs: Number of floating-point operations required by a workload.
    - FLOPS: Floating-point operations per second, measuring computational throughput.
  - **Relevance:** Dividing computational work by achieved throughput gives execution time.

- **Memory Hierarchy and Bandwidth**
  - **Definition:**
    - HBM: Large, high-bandwidth device memory.
    - L2 cache: Smaller, faster memory shared across SMs.
    - L1 cache: Fast local memory associated with an SM.
    - Memory bandwidth: Rate at which data can be transferred.
  - **Relevance:** Execution time depends on both computation and data movement. Cache capacity and memory traffic influence attainable performance.

- **Arithmetic Intensity**
  - **Definition:** Computational work performed per byte of transferred data.

    $$I=\frac{F}{D}$$

    - $F$: Floating-point operation count.
    - $D$: Data movement in bytes.
    - Low intensity generally indicates memory-intensive computation.
    - High intensity generally indicates compute-intensive computation.
  - **Relevance:** Determines which hardware resource is likely to constrain performance.

- **Roofline Model**
  - **Definition:** An analytical model that bounds attainable computational throughput.

    $$P_{\text{roof}}=\min(P_{\text{peak}},I\cdot B_{\text{peak}})$$

    - $P_{\text{peak}}$: Maximum computational throughput.
    - $B_{\text{peak}}$: Maximum memory bandwidth.
    - $I$: Arithmetic intensity.
    - Memory-bound operations are limited primarily by data movement.
    - Compute-bound operations are limited primarily by arithmetic throughput.
  - **Relevance:** Provides the physical performance ceiling within which NeuSight makes predictions.
    - A roofline model alone cannot reliably predict how closely actual execution approaches that ceiling.

- **Hardware Utilization and Latency Hiding**
  - **Definition:**
    - Utilization describes how much of the attainable hardware performance is realized.
    - GPUs hide stalls by scheduling other available threads while some threads wait for data or dependencies.
    - Additional parallel work can therefore improve effective throughput.
  - **Relevance:** NeuSight learns utilization because hardware specifications alone do not explain achieved performance.

- **Out-of-Distribution (OOD) Generalization**
  - **Definition:** Making predictions for inputs substantially different from those encountered during predictor training.
  - **Relevance:** The paper is fundamentally about extrapolation rather than interpolation.
    - Examples include predicting H100 performance using measurements from older GPUs or predicting matrix dimensions larger than the training range.

- **Inductive Bias**
  - **Definition:** Structural assumptions imposed on a learning system to guide its predictions.
  - **Relevance:** NeuSight incorporates known GPU execution properties into its predictor rather than learning them implicitly from data.

- **Operator Fusion**
  - **Definition:** Combining several operations into one GPU kernel, avoiding unnecessary intermediate memory transfers and potentially reducing launch overhead.
  - **Relevance:** Fusion changes computational intensity and memory traffic, meaning unfused operator latencies cannot simply be summed.

- **Distributed Parallelism**
  - **Definition:**
    - Data parallelism: Replicate the model across GPUs and distribute training samples.
    - Tensor parallelism: Split individual tensor computations across GPUs.
    - Pipeline parallelism: Assign different model stages to different GPUs.
    - All-reduce: Combine values across participating GPUs and distribute the result.
    - Pipeline bubbles: Idle periods caused by dependencies between pipeline stages.
  - **Relevance:** NeuSight extends its single-device estimates with communication and scheduling models to forecast distributed execution.


# Motivation & Related Work

- **The Status Quo:**
  - Existing GPU performance prediction approaches fall into three main categories:
    - Analytical models:
      - Estimate execution time from computational work and hardware capabilities.
      - Fast but often insufficiently detailed.
    - Cycle-accurate simulators:
      - Model low-level hardware execution.
      - Expensive to develop, update, and execute.
    - Data-driven predictors:
      - Learn relationships between hardware specifications, workload characteristics, and execution latency.
      - Can struggle when extrapolating beyond their training data.

  - **Habitat (Yu et al., 2021):**
    - Uses multilayer perceptrons (MLPs) to estimate latency for certain operator classes.
    - Uses reference measurements and scaling for other operators.
    - Represents the most relevant learning-based comparison.

  - **Li et al. (2023):**
    - Uses linear regression to relate computational work to execution time.
    - Extrapolates achieved performance across GPUs using memory bandwidth.
    - Represents a simpler regression-based approach.

- **The Specific Bottleneck:**
  - Direct kernel-level prediction mixes multiple underlying phenomena into a single learning problem:
    - Tile selection.
    - Parallel execution.
    - Hardware saturation.
    - Memory traffic.
    - Cache behavior.
    - Software-library optimizations.
  - These relationships need not remain stable when GPU specifications or tensor dimensions change substantially.

  - Increasing neural network capacity does not necessarily resolve this problem.
    - Section 3.2 and Table 1 show that larger MLPs and transformer-based predictors still produce OOD BMM errors exceeding 70%.
    - Improved training-distribution accuracy does not translate into reliable extrapolation.

- **The Authors' Key Observation:**
  - GPU architectures and neural network dimensions evolve, but tiled execution remains a recurring structural pattern.
  - Large operations are composed of smaller computations with comparatively stable characteristics.
  - Hardware performance limits are known independently of benchmark measurements.

- **The Conceptual Shift:**
  - Previous approach:
    - Hardware specifications + complete kernel dimensions -> learned latency.
  - NeuSight:
    - Kernel dimensions -> tiles and waves.
    - Hardware specifications -> analytical throughput ceiling.
    - Learned utilization -> achievable throughput.
    - Achievable throughput + execution structure -> latency.

  - Instead of asking a model to learn the complete execution mechanism, encode the understood parts analytically and learn the remaining uncertainty.
  - This is a general systems-ML design principle: separate predictable physical structure from complex empirical behavior.


# Method: How It Works

- **High-Level Strategy:**
  - NeuSight constructs predictions hierarchically:
    - Tile -> Kernel -> Neural network -> Multi-GPU execution.
  - Analytical modeling handles known scaling relationships.
  - Machine learning handles the difficult relationship between workload characteristics and realized hardware efficiency.

- **Core Mechanism:**

  1. **Extract the model's computational graph (§5, Figure 6).**
     - **What:** Use PyTorch and Torch.fx to identify operators and their tensor dimensions.
     - **Why:** Different neural network architectures can be represented through a shared collection of computational primitives.
     - This avoids training a separate performance predictor for every neural network.

  2. **Decompose operators into tiles (§4.1–4.2).**
     - **What:** Estimate the tile dimensions selected by GPU software libraries and calculate how many tiles and execution waves are necessary.
     - **Why:** Workload size can then be separated from the execution characteristics of its constituent tasks.

     - Number of tiles (Eq. 2):

       $$N_{\text{tiles}}=\prod_{i=1}^{d}\left\lceil\frac{x_i}{t_i}\right\rceil$$

       - $x_i$: Output dimension.
       - $t_i$: Tile dimension.
       - $d$: Number of output dimensions.

     - Number of waves (Eq. 3):

       $$W=\left\lceil\frac{N_{\text{tiles}}}{N_{\text{SM}}}\right\rceil$$

       - $N_{\text{SM}}$: Number of available SMs.

     - This is a simplified scheduling model; actual GPUs may overlap execution from multiple tiles.

  3. **Determine the hardware performance ceiling (§4.2).**
     - **What:** Calculate roofline throughput based on the computational and memory requirements of a tile.
     - **Why:** Predictions should respect architectural limits instead of permitting arbitrary throughput values.

       $$P_{\text{roof}}=\min(P_{\text{peak}},I B_{\text{peak}})$$

     - Hardware resources are expressed at the appropriate per-SM granularity.

  4. **Learn attainable utilization (§4.2–4.3).**
     - **What:** Use operator-specific MLPs to estimate parameters governing hardware utilization.
     - **Why:** Actual throughput depends on nonlinear interactions between hardware, software, workload dimensions, and available parallelism.

     - Utilization model (Eq. 7–8):

       $$u=\alpha-\frac{\beta}{W}$$

       $$(\alpha,\beta)=\sigma(\text{MLP}(\mathbf{x}))$$

     - $\alpha$: Learned asymptotic utilization parameter.
     - $\beta$: Learned parameter controlling the penalty associated with limited waves.
     - $W$: Number of waves.
     - $\sigma$: Sigmoid function.

     - For fixed coefficients:
       - Few waves imply a larger utilization penalty.
       - Many waves reduce that penalty.
       - Utilization approaches $\alpha$ as wave count increases.

     - The predictor learns the coefficients rather than directly outputting execution time.
     - The sigmoid bounds the coefficients and utilization's upper limit; positivity of $u$ is not guaranteed by this equation alone.

  5. **Convert utilization into latency (§4.2).**
     - **What:** Calculate achieved throughput and use it to reconstruct execution time.

       $$P_{\text{achieved}}=uP_{\text{roof}}$$

       $$T_{\text{tile}}=\frac{F_{\text{tile}}}{P_{\text{achieved}}}$$

       $$T_{\text{kernel}}=W T_{\text{tile}}$$

     - **Why:** Known scaling relationships remain explicit when extrapolating to larger kernels or more powerful hardware.
     - Corresponds to Eq. 4–6.

  6. **Aggregate operator predictions (§5).**
     - **What:** Sum predicted operator latencies according to the extracted computational graph.

       $$T_{\text{model}}\approx\sum_{k=1}^{K}T_k$$

     - **Why:** The paper assumes predominantly sequential kernel execution on each GPU.
     - Training and inference are represented through their respective computational graphs.

  7. **Extend to distributed execution (§5.1).**
     - **What:** Insert communication operations and account for the selected parallelization schedule.
       - Send/receive operations for pipeline parallelism.
       - All-reduce operations for data and tensor parallelism.
       - Pipeline idle periods.
     - **Why:** Distributed latency depends on both local GPU computation and inter-device dependencies.
     - Communication estimates use link bandwidth and utilization derived from an existing system.

- **The "Aha!" Moment:**
  - The hardest part of GPU performance prediction is not necessarily determining how much work exists, but determining how efficiently hardware executes that work.
  - NeuSight separates these questions.
    - Workload size determines tile count.
    - Hardware parallelism determines wave count.
    - Hardware specifications determine performance limits.
    - Machine learning estimates utilization.
  - Consequently, a workload becoming ten times larger does not require the neural network to learn the entire tenfold scaling relationship from examples.
  - Much of the extrapolation is performed by construction.

- **Important Technical Details:**

  - **Hardware-aware input features (Table 3):**
    - NeuSight transforms raw workload and hardware properties into five meaningful resource-relative features:

      $$x_1=\frac{F_{\text{tile}}}{P_{\text{SM}}}$$

      $$x_2=\frac{D_{\text{tile}}}{B_{\text{SM}}}$$

      $$x_3=\frac{WD_{\text{tile}}}{C_{\text{L2,SM}}}$$

      $$x_4=\frac{WD_{\text{tile}}}{C_{\text{memory,SM}}}$$

      $$x_5=\frac{F_{\text{tile}}/D_{\text{tile}}}{P_{\text{peak}}/B_{\text{peak}}}$$

    - Intuitively, these represent:
      - Ideal computational time.
      - Ideal data-transfer time.
      - Working-set pressure relative to cache capacity.
      - Working-set pressure relative to device memory.
      - Workload arithmetic intensity relative to the hardware's compute-memory balance.
    - These features are more transferable than raw GPU specifications because they express relationships between work and available resources.

  - **Tile-size estimation (§6.1):**
    - During data collection, PyTorch Profiler reveals kernel metadata and thread-block information.
    - NeuSight stores inferred tile dimensions alongside workload and hardware characteristics.
    - For an unseen configuration, it retrieves an approximately matching database entry.
    - This is an important dependency on previously observed software-library behavior.

  - **Operator-specific predictors (§4.3):**
    - Separate MLPs are used for:
      - Batched matrix multiplication.
      - Fully connected layers.
      - Element-wise operations.
      - Softmax.
      - Layer normalization.
    - Unrecognized operators receive a simplified memory-bandwidth-based estimate.
    - The framework is not a universal predictor for arbitrary GPU programs.

  - **Training the predictors (§6.1):**
    - Training supervision comes from measured complete operator latencies on existing GPUs.
    - Tile utilization is inferred indirectly through the analytical latency model.
    - Direct measurements of individual tile execution times are not required.
    - This makes the analytical structure useful for both training and prediction.

  - **Operator fusion (§4.4):**
    - Add the computational requirements of fused operations.
    - Remove intermediate memory transfers that fusion eliminates.
    - Recalculate performance using the modified workload characteristics.
    - The same underlying prediction machinery can therefore approximate supported fused kernels.


# Results & Conclusion

- **Evaluation Setup (§6):**
  - Hardware:
    - NVIDIA P4, P100, V100, T4, A100-40GB used for predictor training.
    - A100-80GB, H100, and L4 held out for testing.
    - Additional AMD experiments involving MI100, MI210, and MI250.

  - Deep learning workloads:
    - BERT-Large.
    - GPT-2 Large.
    - GPT-3 variants with 1.3B and 2.7B parameters.
    - OPT-1.3B.
    - Switch Transformer with 5.3B parameters.

  - Predictor training:
    - Approximately 149,000 measured operator configurations across five operator categories.
    - BMM training dimensions reach 1024, allowing evaluation on larger unseen dimensions.

  - Baselines:
    - Roofline analysis.
    - Habitat.
    - Li et al.'s linear regression approach.
    - Learning-based baselines are trained using the updated experimental dataset.

  - Primary metric: Mean Absolute Percentage Error (MAPE).

    $$\text{MAPE}=\frac{100}{N}\sum_{i=1}^{N}\left|\frac{\hat T_i-T_i}{T_i}\right|$$

    - $\hat T_i$: Predicted latency.
    - $T_i$: Measured latency.
    - Lower is better.

  - Latency definitions:
    - Training: One forward and backward pass.
    - Generative inference: Time to first token, not full autoregressive generation latency.

- **Key Results:**

  1. **End-to-end prediction substantially improves over existing approaches (Figure 7).**

     | Method | Inference MAPE | Training MAPE |
     |---|---:|---:|
     | Roofline | 31.2% | 31.9% |
     | Habitat | 220.9% | 725.8% |
     | Li et al. | 61.2% | 58.3% |
     | NeuSight | 9.7% | 7.3% |

     - Analytical bounds alone are insufficient.
     - Directly learned latency predictors can extrapolate very poorly.
     - Combining analytical structure with learned utilization substantially improves accuracy in these experiments.

  2. **Generalization to unseen GPUs is particularly strong (§6.2).**
     - Average error on held-out GPUs:
       - NeuSight: 8.1%.
       - Habitat: 724.3%.
       - Li et al.: 94.0%.
     - The paper's headline GPT-3/H100 result reports 2.3% error versus 121.4% and 30.8% for the two prior predictors.
     - This directly addresses the central forecasting problem.

  3. **Accurate prediction of dominant operators explains model-level accuracy (Figure 8, Table 6).**
     - NeuSight reports:
       - BMM prediction error: 13.8%.
       - Fully connected operator prediction error: 13.9%.
     - Matrix multiplication dominates execution time in the evaluated transformers.
     - Less accurate predictions for inexpensive operations such as layer normalization have comparatively little influence on total latency.
     - Not every individual operator must be predicted equally accurately to obtain useful end-to-end estimates.

  4. **The approach extends beyond its primary evaluation setting (§6.2–6.3).**
     - AMD evaluation:
       - 8.8% inference error.
       - 15.7% training error.
       - Uses AMD-specific training measurements.
     - Supported fused operators: 15.7% end-to-end inference error.
     - FP16 Tensor Core BMM on H100: 13% average error after adapting input features.
     - Four-GPU distributed training: 7.7% average error, according to §6.3.
     - Note: The introduction reports 5.4% distributed error, which differs from §6.3. The detailed evaluation section is used here.

- **What the Results Actually Prove:**
  - Hardware-aware decomposition is empirically more effective than the evaluated direct latency predictors for the tested extrapolation scenarios.
  - Modeling hardware efficiency separately from workload scaling provides a useful inductive bias.
  - The approach remains applicable across multiple GPU generations and transformer configurations.
  - The AMD experiments demonstrate portability of the methodology, not necessarily zero-shot transfer from NVIDIA to AMD.
  - The FP16 experiment demonstrates limited adaptation to new computational hardware, not comprehensive mixed-precision validation.
  - The evidence supports the combined framework but does not fully isolate the individual contribution of tiling, feature normalization, roofline constraints, and utilization parameterization.

- **Limitations:**
  - **Dependence on tile-size estimation:**
    - Unseen GPU libraries may select substantially different execution strategies.
    - Nearest-match retrieval from historical metadata may become unreliable.

  - **Simplified execution model:**
    - Assumes regular tiles and simplified wave scheduling.
    - Complex scheduling, concurrency, and resource contention are not modeled explicitly.
    - Small workloads can exhibit substantial relative errors due to runtime and library overhead.

  - **Restricted workload coverage:**
    - Main evaluation centers on transformer workloads and FP32 execution.
    - Specialized kernels and substantially different execution patterns require further validation.
    - Time-to-first-token prediction does not establish accuracy for autoregressive decoding, KV-cache behavior, or continuous batching.

  - **Hardware specification availability:**
    - Requires sufficient architectural information, including SM count and cache capacity.
    - These specifications may not be available before a GPU's release.

  - **Distributed execution scope:**
    - Validated distributed experiments use four GPUs within a server.
    - Parallelization strategies are primarily evaluated individually.
    - Predictions extending to 3,840 nodes are not validated against real measurements.

  - **Aggregate error interpretation:**
    - Low average percentage error does not guarantee uniformly accurate predictions.
    - MAPE is sensitive to small measured latencies and does not indicate whether errors systematically overestimate or underestimate execution time.

- **Bottom Line:**
  - NeuSight demonstrates that extrapolation improves when a performance predictor learns only the behavior that is difficult to derive analytically.
  - Its most transferable contribution is the decomposition of performance prediction into known execution structure, hardware constraints, and learned efficiency.
  - **Learn utilization; derive latency.**


# Reading Roadmap

- **Read Carefully:**

  - **§3.1–3.2 — Motivation**
    - Study Figure 2 and Table 1.
    - Understand why direct latency prediction fails on larger dimensions and unseen hardware.
    - Pay particular attention to the difference between improving interpolation and improving extrapolation.

  - **§4.1 — Kernel Execution on GPUs**
    - Figures 3 and 4 explain tiled execution and wave scheduling.
    - Figure 5 connects available parallel work to achievable throughput.
    - Establish this execution model before studying the predictor.

  - **§4.2 — Kernel-wise Prediction**
    - The intellectual center of the paper.
    - Equations 2–8 connect tiling, waves, utilization, hardware limits, and latency.
    - Understand which quantities are calculated analytically and which are learned.

  - **§4.3 — Machine Learning Model to Predict Utilization**
    - Focus on Table 3.
    - Understand why resource-relative features are preferable to raw hardware specifications for cross-generation prediction.

  - **§5 — NeuSight Workflow**
    - Use Figure 6 to consolidate the complete mental model.
    - Trace the path from neural network description to final latency prediction.

  - **§6.1 — Implementation Details**
    - Read the training/test split, tile-size estimation, and latency definitions carefully.
    - These determine what the generalization claims actually mean.

  - **§6.2 — Single-Device Execution Results**
    - Figure 7: End-to-end accuracy and extrapolation.
    - Figure 8: Operator-specific prediction accuracy.
    - Table 6: Which operator errors matter most for total latency.
    - Inspect individual failure cases rather than only aggregate error.

- **Skim:**
  - §1: General motivation and GPU growth trends.
  - §2: Background, after understanding the prerequisites above.
  - §3.3: Broader related work, unless conducting a literature review.
  - MLP architecture details, optimizer settings, and learning rates.
  - §4.4: Operator fusion, unless studying compiler optimizations.
  - §5.1 and §6.3: Distributed execution, unless it is central to your research.
  - Appendix A: Reproducibility instructions, until implementing or extending NeuSight.

- **Worth Exploring Later:**

  1. **Robustness of tile-size prediction**
     - How sensitive is overall forecasting accuracy to incorrect tile selection?
     - This matters because library behavior on future architectures is not necessarily recoverable from public hardware specifications.

  2. **The utilization parameterization and its inductive bias**
     - Investigate why the authors choose $u=\alpha-\beta/W$, how its validity is maintained, and how much accuracy originates from this functional form versus feature engineering and tiling.
     - This could reveal whether the method's main advantage comes from its decomposition or its specific utilization model.

  3. **Extension to modern LLM decoding and specialized kernels**
     - Investigate how the framework could accommodate KV-cache traffic, FlashAttention, quantized computation, and changing batch composition.
     - These workloads introduce execution and memory-access patterns beyond the paper's main validation scope.
     - This is particularly relevant when using NeuSight as the foundation for a contemporary LLM inference performance predictor.