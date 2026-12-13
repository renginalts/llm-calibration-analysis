LLM Confidence Calibration Analysis
Overview
This project investigates the relationship between language model uncertainty signals and factual answer correctness.

The initial pilot evaluates token-level probability and entropy measurements from an open-weight language model on a small bilingual question set.

The broader research direction is to investigate whether internal model representations contain signals that can help distinguish correct and incorrect responses.

Research Questions
The third question is planned for future experiments.

Current Progress
Status: Initial pilot experiment completed; evaluation ongoing.

The current pilot includes:

The current dataset is intended for pipeline validation rather than statistically reliable model comparison.

Model
Component	Configuration
Model	Qwen/Qwen2.5-3B-Instruct
Framework	PyTorch, Hugging Face Transformers
Environment	Google Colab
Hardware	NVIDIA Tesla T4
Decoding	Greedy
Maximum generated tokens	20
Dataset
The initial dataset contains 20 factual questions.

Each question is represented in Turkish and English, allowing preliminary comparisons across languages.

The dataset includes:

Reference answers are provided for each question.

Methodology
1. Response Generation
Questions are submitted to Qwen2.5-3B-Instruct using language-specific instructions.

Greedy decoding is used to reduce sampling variability.

2. Output-Based Uncertainty Signals
The following measurements are extracted during generation:

Mean Token Probability

The arithmetic mean of the probabilities assigned to generated tokens.

Minimum Token Probability

The minimum probability assigned to any generated token.

Mean Token Entropy

The average entropy of the next-token probability distributions across generation steps.

These measurements are output-based uncertainty indicators.

They should not be interpreted directly as calibrated probabilities of factual correctness.

3. Answer Evaluation
Generated responses are compared against reference answers.

The evaluation includes:

Some responses were truncated due to the generation length limit.

Therefore, the current labels and accuracy estimates remain provisional.

Preliminary Results
The initial pilot produced:

Preliminary manual evaluation suggests:

Language	Correct	Total	Accuracy
English	8	10	80%
Turkish	7	10	70%
Overall	15	20	75%
Important limitations:

These results are provisional and based on a very small dataset.

Some responses were truncated at 20 generated tokens.

No statistical significance or generalizable performance claims are made.

Project Structure
data/
    questions.csv

notebooks/
    llm_calibration_qwen.ipynb

results/
    qwen_results.csv
    qwen_results_labeled.csv

README.md
requirements.txt
Planned Experiments
The next stages include:

These experiments have not yet been completed.

Limitations
Reproducibility
The experiment notebook and pilot data are included in this repository.

The initial experiment was conducted using Google Colab with a Tesla T4 GPU.

The notebook contains the response generation and token-level uncertainty extraction pipeline.

Author
Rengin Alataş

B.Sc. Data Science and Analytics

Research interests:
