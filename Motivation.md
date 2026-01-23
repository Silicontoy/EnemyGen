# Current Status and Pain Point Analysis of LLM Chip Design Benchmarks

- **RTLLM** constructed a dataset containing 50 open-source designs, including various arithmetic, control, and memory logic circuits, and systematically evaluates the quality of generated RTL code through three objectives: syntax correctness, functional correctness, and design quality.
- **VerilogEval** utilizes a dataset containing 156 problems from HDLBits, constructing a diverse evaluation dataset covering design tasks ranging from simple combinational circuits to complex finite state machines. It can evaluate code completion and RTL generation tasks, provides In-Context Learning (ICL) examples, and offers fine-grained analysis for failed generations.

> [!note]
>
> ### **A. RTLLM**
>
> * **Focus**: Quality of generated code (PPA: Power, Performance, Area).
> * **Dataset**: 30 designs (from adders to simplified CPUs).
> * **Limitations**: Small scale, limited design complexity, lack of debugging scenarios.
>
> ### **B. VerilogEval**
> * **Focus**: Scalable evaluation of functional correctness.
> * **Dataset**: 156 problems (sourced from the HDLBits educational website).
> * **Limitations**: Problems are too basic (educational level), lack of PPA evaluation, absence of module instantiation and system-level design.
>
> ---
>
> ## 2. Core Pain Points:
>
> ### **💥 Pain Point 1: Data Leakage and Contamination**
> * **Phenomenon**: Both RTLLM and VerilogEval are **statically open-sourced** on GitHub.
> * **Consequence**: Web crawlers for GPT-4, Llama3, and other models have long incorporated these problems and solutions into their pre-training data. LLMs are "memorizing answers" rather than "performing design" when solving these problems.
> * **Conclusion**: Evaluation results are unreliable and fail to reflect the models' true generalization capabilities.
>
> ### **💥 Pain Point 2: Extremely Low Verification Coverage, "False Positives" Exist**
> * **Data**:
>     * VerilogEval's Testbench average coverage is only **44.64%**.
>     * RTLLM's Testbench average coverage is only **52.40%**.
> * **Consequence**: Code passing the Testbench does not mean it is bug-free. Low-quality test cases lead to inflated scores.
> * **Conclusion**: Coverage-driven verification standards must be introduced.
>
> ### **💥 Pain Point 3: Difficulty Saturation, Loss of Discriminability**
> * **Phenomenon**: On VerilogEval, SOTA models (e.g., GPT-4) have achieved pass@1 rates exceeding **94%**.
> * **Consequence**: Like having university students solve elementary school math problems, all models score perfectly, making it impossible to differentiate model quality or guide model improvement (approaching a bottleneck).
> * **Conclusion**: Current problems are too simple; industrial-grade difficulty designs are urgently needed.
>
> ### **💥 Pain Point 4: Single-Dimensional Evaluation**
> * **Missing Aspects**:
>     * **Debug**: Lack of bug-fixing tasks (50% of real engineering time is spent on debugging).
>     * **Synthesizability**: VerilogEval does not test synthesis; code may be completely non-synthesizable for hardware.
>     * **QoR**: RTLLM tests PPA but has too few samples.
> * **Conclusion**: Lack of comprehensive evaluation across the full workflow (design, verification, debugging, synthesis).
>
> ---
>
> ## 3. Construction Logic of My New Benchmark
>
> Based on the above analysis, my new work will address the following **Four Gaps**:
>
> 1. **Combating Data Contamination**:
>     * *Gap*: Static open-sourcing of old benchmarks led to leakage.
>     * *My Solution*: Construct private datasets, or adopt dynamic generation/perturbation mechanisms to ensure problems are "unseen" by LLMs.
>
> 2. **Elevating Verification Standards**:
>     * *Gap*: Old benchmarks have low coverage (~50%).
>     * *My Solution*: Introduce industrial-grade verification standards, ensuring Testbench code coverage >95% to eliminate "false positive" code.
>
> 3. **Increasing Complexity and Diversity**:
>     * *Gap*: Old benchmark problems are "educational-level toys," and SOTA models have already maxed out scores.
>     * *My Solution*: Introduce **system-level** designs, bus protocol handling, cross-module interactions, and **Debug/ECO** tasks.
>
> 4. **Multi-Dimensional Evaluation Framework**:
>     * *Gap*: Old benchmarks only focus on pass/fail or simple PPA.
>     * *My Solution*: Establish a comprehensive scoring model = Functional Correctness + Verification Completeness + PPA Quality + Code Compliance (Linting).
