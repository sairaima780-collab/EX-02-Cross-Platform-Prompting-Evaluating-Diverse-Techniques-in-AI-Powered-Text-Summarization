# EX-02: Cross-Platform Prompting — Evaluating Diverse Techniques in AI-Powered Text Summarization

![Experiment](https://img.shields.io/badge/Experiment-02-2563eb)
![Domain](https://img.shields.io/badge/Domain-Generative%20AI-7c3aed)
![Task](https://img.shields.io/badge/Task-Text%20Summarization-0f766e)
![Status](https://img.shields.io/badge/Status-Experiment%20Report-blue)

## 1. Aim

To evaluate and compare the effectiveness of four prompting techniques — **zero-shot, few-shot, chain-of-thought (reasoning-guided), and role-based prompting** — across multiple generative AI platforms, such as **ChatGPT, Google Gemini, Claude, and Microsoft Copilot**, for the task of technical text summarization.

The experiment focuses on determining how the choice of prompting technique and AI platform affects summary **accuracy, coherence, simplicity, response time, and overall user experience**.

## 2. Problem Statement

Educational platforms often need to convert lengthy technical articles and research material into concise explanations that undergraduate students can understand quickly. A summary that is short but omits essential concepts, introduces unsupported claims, or uses unexplained jargon is not useful.

This experiment treats summarization as a controlled comparison. The same source article, output requirements, and evaluation rubric are used across platforms. Only the prompting technique is changed between runs. This helps identify whether differences in summary quality are associated with the prompt design or the platform.

## 3. Scenario

You are part of a content-curation team for an educational platform that provides quick summaries of research and technical articles to undergraduate students.

The team has selected the topic **“The Basics of Blockchain Technology.”** The task is to produce a concise, accurate, student-friendly summary of a technical article of approximately 500 words.

The experiment compares four prompting strategies across the selected AI platforms and identifies which combination is most suitable for educational content.

## 4. Objectives

1. Understand how prompt structure influences the quality of AI-generated summaries.
2. Compare zero-shot, few-shot, reasoning-guided, and role-based prompting.
3. Evaluate the same task across different AI platforms under consistent conditions.
4. Assess summaries for factual coverage, readability, logical flow, conciseness, and usefulness to undergraduate learners.
5. Record response time and practical usability.
6. Identify the most suitable platform–prompt combination for the stated educational use case.

## 5. Tools and Technologies

| Tool / Resource | Purpose |
|---|---|
| ChatGPT | AI summarization platform |
| Google Gemini | AI summarization platform |
| Claude | AI summarization platform |
| Microsoft Copilot | AI summarization platform |
| Standardized source article | Common input for all test runs |
| Spreadsheet / evaluation sheet | Recording scores and response time |
| Markdown | Documenting prompts, observations, and results |

*Platform availability, model version, account tier, and browsing settings should be recorded at the time of testing because they may affect the output.*

## 6. Source Material

Use the **same source article** in every experiment run. The following standardized passage is provided so that the comparison can be reproduced without changing the input between platforms.

### The Basics of Blockchain Technology

Blockchain is a method of storing and sharing digital information across a network of computers. Instead of keeping records in one central database controlled by a single organization, a blockchain maintains a shared ledger that is distributed among participating computers, commonly called nodes. Each participant can maintain a copy of the ledger, and updates are accepted according to rules defined by the network.

Information is grouped into structures called blocks. A block generally contains a collection of transactions, a timestamp, and a cryptographic reference to the previous block. This reference is commonly created using a hash function. A hash is a fixed-length output generated from input data. Even a small change in the input produces a different hash, making unexpected changes easier to detect. Because each block refers to the previous block, the blocks form a linked sequence known as a blockchain.

When a participant submits a transaction, the network checks whether it follows the system's rules. Depending on the blockchain design, participants may use a consensus mechanism to agree on the order and validity of new transactions. Proof of Work and Proof of Stake are two well-known consensus approaches. Proof of Work requires participants to perform computational work to propose blocks, while Proof of Stake selects or authorizes validators based partly on the cryptocurrency or stake they commit to the system. These mechanisms have different security, energy, and performance characteristics.

After a block is accepted, it is added to the ledger and shared with the network. In many blockchain systems, changing an earlier record is difficult because the change would affect its hash and break the links to later blocks. The network would also need to accept the altered history according to its consensus rules. This property is often described as immutability. However, immutability should not be interpreted as an absolute guarantee that records can never be changed; the practical strength of this property depends on the network's design, governance, security, and level of decentralization.

Blockchains can be public, private, or permissioned. Public blockchains allow broad participation, while private and permissioned networks restrict participation or validation to approved entities. Smart contracts are programs stored and executed on some blockchain platforms. They can automatically perform actions when predefined conditions are met, supporting applications such as supply-chain tracking, digital identity, and decentralized finance.

Blockchain technology offers benefits such as shared record-keeping, traceability, and reduced dependence on a central record keeper. It also has limitations, including transaction throughput, storage requirements, energy consumption in some consensus systems, privacy concerns, implementation complexity, and regulatory uncertainty. Blockchain is therefore not the best solution for every data-management problem. Its suitability depends on whether multiple parties need a shared, verifiable record and whether the benefits justify the cost and complexity.

## 7. Prompting Techniques

Four techniques are tested. The prompts below are designed to keep the requested output format and constraints as consistent as possible.

### 7.1 Zero-Shot Prompting

**Concept:** The model receives a task instruction without examples of the expected answer.

**Prompt:**

> Summarize the following article, “The Basics of Blockchain Technology,” in approximately 150 words for undergraduate students. Explain the main idea, how blocks are linked, how consensus works, the role of smart contracts, and the major benefits and limitations. Use simple language, preserve factual accuracy, and do not add information that is not present in the article.
>
> [Paste the standardized source article here.]

**What this tests:** The platform's ability to understand and perform the task from instructions alone.

### 7.2 Few-Shot Prompting

**Concept:** The prompt includes one or more examples to demonstrate the expected style and structure before the actual task.

**Prompt:**

> You are summarizing technical material for undergraduate students. Follow the style and structure shown in the example.
>
> **Example input:** A computer network allows connected devices to exchange information. A protocol defines the rules that devices follow when communicating.
>
> **Example summary:** A computer network connects devices so they can share information. Protocols provide the common rules that make this communication possible.
>
> **Task:** Summarize the article “The Basics of Blockchain Technology” in approximately 150 words. Use the same concise, student-friendly style. Cover the central concept, block linking, consensus, smart contracts, benefits, and limitations. Do not copy the example's subject matter into the summary. Do not introduce unsupported facts.
>
> [Paste the standardized source article here.]

**What this tests:** Whether an example improves consistency, structure, and readability compared with zero-shot prompting.

### 7.3 Chain-of-Thought / Reasoning-Guided Prompting

**Concept:** The prompt asks the model to use a structured analysis process before presenting the final summary. The evaluation concerns the final answer, not hidden internal reasoning.

**Prompt:**

> Read the article “The Basics of Blockchain Technology” and prepare an accurate summary for undergraduate students.
>
> Before writing the final answer, check the article for these content areas: (1) distributed ledger and nodes, (2) blocks, hashes, and links, (3) transaction validation and consensus, (4) Proof of Work and Proof of Stake, (5) immutability and its qualification, (6) smart contracts and applications, and (7) benefits and limitations.
>
> Use this checklist to ensure that important ideas are not omitted. Do not provide private chain-of-thought or hidden reasoning. Output only:
> - A summary of approximately 150 words.
> - Three key takeaways.
> - One sentence stating an important limitation of blockchain.
>
> Use simple, precise language. Do not add claims that are absent from the source.
>
> [Paste the standardized source article here.]

**What this tests:** Whether a structured coverage checklist helps the model produce a more complete and balanced summary. This is a reasoning-guided prompt, not a request to reveal private internal reasoning.

### 7.4 Role-Based Prompting

**Concept:** The prompt assigns the model a professional role and audience to shape tone, vocabulary, and explanation level.

**Prompt:**

> Act as an experienced computer science lecturer who prepares learning material for first-year undergraduate students.
>
> Summarize the article “The Basics of Blockchain Technology” in approximately 150 words. Explain the technical ideas in a way that a student with basic computer knowledge can understand. Briefly clarify terms such as distributed ledger, hash, consensus, and smart contract when needed. Maintain technical accuracy, distinguish benefits from limitations, and avoid promotional language or unsupported claims.
>
> Present the result with a short heading and one coherent paragraph. Do not include information that is not supported by the article.
>
> [Paste the standardized source article here.]

**What this tests:** Whether assigning a role and audience improves accessibility, explanation quality, and suitability for educational use.

## 8. Experimental Methodology

### 8.1 Independent and Dependent Variables

| Variable type | Variable | Description |
|---|---|---|
| Independent | Prompting technique | Zero-shot, few-shot, reasoning-guided, role-based |
| Independent | AI platform | ChatGPT, Gemini, Claude, Copilot |
| Dependent | Accuracy | Correctness and preservation of source meaning |
| Dependent | Coherence | Logical flow and organization |
| Dependent | Simplicity | Ease of understanding for undergraduate students |
| Dependent | Conciseness | Ability to communicate key points without unnecessary detail |
| Dependent | Speed | Time taken to generate the response |
| Dependent | User experience | Clarity, formatting, and usefulness of the output |

### 8.2 Controlled Variables

To make the comparison fair:

- Use the exact same source article for every run.
- Use the same target length (approximately 150 words) wherever the prompt format allows.
- Use the same content requirements and audience level.
- Do not add follow-up instructions to only one platform.
- Record the model name/version and date of each test.
- Use comparable settings where the platforms expose settings such as temperature.
- Start timing when the prompt is submitted and stop when the complete response is available. Record the measurement method.
- Run each platform–technique combination at least three times if time permits. This helps account for output variation.
- If a platform cannot use a requested setting or model, record that limitation instead of assuming equivalence.

### 8.3 Procedure

1. Open the selected AI platforms: ChatGPT, Gemini, Claude, and Copilot.
2. Confirm and record the model/version available on each platform.
3. Prepare the standardized blockchain article and the four prompts.
4. Submit the zero-shot prompt to each platform and save the generated summary.
5. Repeat the process for few-shot, reasoning-guided, and role-based prompting.
6. Record response time for every run.
7. Evaluate each output using the scoring rubric in Section 9.
8. Repeat runs where possible and calculate the average score for each combination.
9. Compare results across prompting techniques and platforms.
10. Identify the best-performing combination based on measured evidence and the needs of the educational use case.

For four platforms and four techniques, one run per combination produces **16 outputs**. Three runs per combination produce **48 outputs**.

## 9. Evaluation Criteria and Scoring Rubric

Each output is scored on a scale from **1 to 5**.

| Score | Interpretation |
|---:|---|
| 1 | Poor — major problems; does not satisfy the criterion |
| 2 | Fair — several omissions or weaknesses |
| 3 | Satisfactory — acceptable, with noticeable room for improvement |
| 4 | Good — strong performance with minor issues |
| 5 | Excellent — fully satisfies the criterion |

### 9.1 Criteria

| Criterion | What to evaluate |
|---|---|
| Accuracy | Does the summary preserve the source's meaning and avoid factual errors? |
| Coherence | Are the ideas logically ordered and connected? |
| Simplicity | Can an undergraduate student understand the explanation? |
| Conciseness | Does it communicate the essential ideas without repetition or irrelevant detail? |
| User experience | Is the answer clearly formatted, readable, and useful for learning? |

**Important:** Speed is measured separately in seconds rather than assigned a subjective 1–5 score. Lower response time indicates faster generation, but speed should not outweigh factual accuracy.

### 9.2 Weighted Score

For an educational summarization task, accuracy should carry the highest weight.

| Criterion | Weight |
|---|---:|
| Accuracy | 30% |
| Coherence | 20% |
| Simplicity | 20% |
| Conciseness | 15% |
| User experience | 15% |
| **Total** | **100%** |

**Formula:**

`Weighted\ Score = (A \times 0.30) + (C \times 0.20) + (S \times 0.20) + (N \times 0.15) + (U \times 0.15)`

Where A = Accuracy, C = Coherence, S = Simplicity, N = Conciseness, and U = User Experience. Each criterion is scored from 1 to 5, so the final weighted score is also between 1 and 5.

For repeated runs, calculate the mean score for each criterion before applying the weights. Report the mean response time separately.

## 10. Observation and Results Tables

> **Reporting integrity:** No platform outputs or timed runs are assumed in this repository. Fill these tables using actual responses generated during the experiment. Do not treat blank cells or illustrative expectations as measured results.

### 10.1 Raw Observation Sheet

| Platform | Prompt technique | Run | Accuracy (1–5) | Coherence (1–5) | Simplicity (1–5) | Conciseness (1–5) | UX (1–5) | Time (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| ChatGPT | Zero-shot | 1 | — | — | — | — | — | — |
| ChatGPT | Few-shot | 1 | — | — | — | — | — | — |
| ChatGPT | Reasoning-guided | 1 | — | — | — | — | — | — |
| ChatGPT | Role-based | 1 | — | — | — | — | — | — |
| Gemini | Zero-shot | 1 | — | — | — | — | — | — |
| Gemini | Few-shot | 1 | — | — | — | — | — | — |
| Gemini | Reasoning-guided | 1 | — | — | — | — | — | — |
| Gemini | Role-based | 1 | — | — | — | — | — | — |
| Claude | Zero-shot | 1 | — | — | — | — | — | — |
| Claude | Few-shot | 1 | — | — | — | — | — | — |
| Claude | Reasoning-guided | 1 | — | — | — | — | — | — |
| Claude | Role-based | 1 | — | — | — | — | — | — |
| Copilot | Zero-shot | 1 | — | — | — | — | — | — |
| Copilot | Few-shot | 1 | — | — | — | — | — | — |
| Copilot | Reasoning-guided | 1 | — | — | — | — | — | — |
| Copilot | Role-based | 1 | — | — | — | — | — | — |

Add separate rows for Runs 2 and 3 when repeated trials are performed.

### 10.2 Comparative Summary

Complete this table after calculating the average of the actual runs.

| Platform | Zero-shot | Few-shot | Reasoning-guided | Role-based | Best technique |
|---|---:|---:|---:|---:|---|
| ChatGPT | TBD | TBD | TBD | TBD | TBD |
| Gemini | TBD | TBD | TBD | TBD | TBD |
| Claude | TBD | TBD | TBD | TBD | TBD |
| Copilot | TBD | TBD | TBD | TBD | TBD |

Enter weighted scores on the 1–5 scale. Use the same scoring method for every platform.

### 10.3 Qualitative Observation Notes

For each generated summary, note:

- Important source concepts correctly included.
- Important concepts omitted or oversimplified.
- Any unsupported claim or factual inaccuracy.
- Unexplained technical vocabulary.
- Repetition, unnecessary detail, or confusing structure.
- Formatting issues and any platform-specific limitations.

## 11. Algorithm

**Input:** Standardized source article, set of AI platforms, and four prompting techniques.

**Output:** Evaluated summaries, comparison scores, response-time observations, and the best-performing platform–technique combination.

1. Start.
2. Prepare the standardized blockchain article.
3. Initialize the list of AI platforms: ChatGPT, Gemini, Claude, and Copilot.
4. Initialize the list of prompting techniques: zero-shot, few-shot, reasoning-guided, and role-based.
5. Initialize an observation table to store generated summaries, scores, and response times.
6. For each AI platform:
   1. Record the platform and model/version.
   2. For each prompting technique:
      1. Construct the corresponding prompt using the same source article.
      2. Submit the prompt to the selected platform.
      3. Record the generated summary and response time.
      4. Evaluate the summary for accuracy, coherence, simplicity, conciseness, and user experience.
      5. Store the criterion scores in the observation table.
      6. Repeat the run if repeated trials are part of the protocol.
7. Calculate mean criterion scores for each platform–technique combination.
8. Calculate the weighted score using the defined formula.
9. Compare weighted scores and response times.
10. Identify the highest-scoring combination and review its qualitative observations.
11. Report the result, limitations, and conclusion.
12. Stop.

## 12. Expected Analysis

The experiment is designed to examine the following possibilities; these are **hypotheses, not measured findings**:

- **Zero-shot prompting** may provide a useful baseline and can perform well when the task is straightforward and the instructions are clear.
- **Few-shot prompting** may improve consistency by demonstrating the expected level of detail and writing style.
- **Reasoning-guided prompting** may improve coverage of important concepts when the task includes a checklist, although it may produce a longer response or take more time.
- **Role-based prompting** may improve audience awareness, vocabulary selection, and teaching-oriented explanations.
- Differences between platforms may arise from model capabilities, model versions, system instructions, context handling, and platform-specific features.

The final ranking must be based on the recorded observations, not on these expectations.

## 13. Result

**Result status: Pending experimental observations.**

The experiment's procedure, standardized input, prompts, and scoring framework are defined. The final result should be completed after running all platform–technique combinations and recording the outputs.

Use the following result statement after the experiment has been conducted:

> The cross-platform evaluation of zero-shot, few-shot, reasoning-guided, and role-based prompting for blockchain text summarization was conducted using a common source article and a consistent evaluation rubric. Based on the recorded scores for accuracy, coherence, simplicity, conciseness, user experience, and response time, **[platform] with [prompting technique]** achieved the highest overall weighted score of **[score]/5**. This combination was identified as the most suitable for the educational summarization scenario because **[briefly state evidence from the observations]**.

Do not submit the bracketed fields as final findings. Replace them with actual experimental data.

## 14. Conclusion

This experiment provides a structured way to study how prompt engineering techniques influence AI-generated text summaries across multiple platforms. By holding the source article and evaluation criteria constant, it becomes possible to compare the effects of prompt design and platform choice more systematically.

The experiment also demonstrates that summarization quality is multidimensional. A useful educational summary must be factually accurate, logically organized, concise, and understandable to its intended audience. A platform that generates the fastest response is not necessarily the best choice if it omits important information or introduces inaccuracies.

The most effective platform–prompt combination should therefore be selected from the actual evaluation results, with accuracy and student comprehension treated as key priorities.

## 15. Limitations

- AI outputs can vary between runs, even when the same prompt is used.
- Platform models and versions may change over time.
- Response-time measurements can be affected by internet speed, server load, and platform interface delays.
- Scoring may involve human judgment; using more than one evaluator can improve reliability.
- Different platforms may apply hidden system instructions or processing that cannot be controlled by the experimenter.
- The findings are based on one technical topic and may not generalize to every subject or document type.

## 16. Future Enhancements

1. Increase the number of source articles and include different technical domains.
2. Conduct multiple trials and report averages and variation.
3. Use two or more independent evaluators to reduce subjective scoring bias.
4. Compare generated summaries against a human-written reference summary.
5. Measure factual coverage and hallucination rate separately.
6. Evaluate additional prompt strategies, such as structured output, constrained summarization, and self-checking.
7. Automate score collection and visualization for larger experiments.

## 17. References

- OpenAI. [Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering).
- Google. [Gemini API documentation](https://ai.google.dev/gemini-api/docs).
- Anthropic. [Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview).
- Microsoft. [Microsoft Copilot](https://copilot.microsoft.com/).
- NIST. [Blockchain Technology Overview (NISTIR 8202)](https://doi.org/10.6028/NIST.IR.8202).

---

## Reproducibility Checklist

- [ ] Same source article used on all platforms.
- [ ] All four prompting techniques tested.
- [ ] Platform and model versions recorded.
- [ ] Response time recorded for each run.
- [ ] All five quality criteria scored consistently.
- [ ] Repeated runs completed where possible.
- [ ] Weighted scores calculated.
- [ ] Final result and conclusion updated using actual observations.

**End of Experiment 02**
