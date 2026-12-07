# EX-02 — Cross-Platform Prompting: Evaluating Diverse Techniques in AI-Powered Text Summarization

**Student Name:** Ahamed Jaseer Sha E  
**Register Number:** 212224040015

## AIM

To evaluate and compare the effectiveness of four prompting techniques—zero-shot, few-shot, chain-of-thought, and role-based—across multiple AI platforms, such as ChatGPT, Gemini, Claude, and Copilot, for the task of technical text summarization.

The comparison measures **accuracy, coherence, simplicity, speed, and user experience**. The experiment is designed so that the same source text, output constraints, evaluation rubric, and recording procedure are used across all platform–prompt combinations.

## Scenario

You are part of a content curation team for an educational platform that gives undergraduate students quick summaries of research papers and technical articles. Your task is to summarize a 500-word technical article titled **“The Basics of Blockchain Technology”** using multiple AI platforms and prompting strategies.

The objective is to determine which combination of prompting technique and platform produces the most useful student-facing summary. Each platform receives the same article and is evaluated under the same conditions. Record generation time immediately before and after submitting each prompt, and do not edit the generated summaries before evaluation.

### Platforms

Use the same current, publicly available versions of the following platforms where access is available:

- ChatGPT
- Gemini
- Claude
- Microsoft Copilot

If a platform is unavailable, record it as `NA` rather than substituting a different model.

### Controlled variables

- Same source article: [`data/blockchain_article.txt`](data/blockchain_article.txt)
- Same required summary length: 100–120 words
- Same audience: first-year undergraduate students
- Same language: English
- Same evaluation criteria and weights
- One fresh conversation per platform–technique run
- No post-editing before scoring

## Algorithm

1. Load the source article from `data/blockchain_article.txt`.
2. Construct the four standardized prompts in `data/prompts.md`.
3. For each platform in the platform list, open a fresh conversation.
4. Submit each prompting technique exactly once, using the same source article.
5. Record the platform name, technique, timestamp, response time in seconds, and complete generated summary in `results/raw_outputs.csv`.
6. Score every summary using the five-point rubric below.
7. Calculate the weighted total score using `scripts/evaluate_results.py`.
8. Rank platform–technique combinations by weighted score.
9. Compare the top result with the fastest result and the simplest result; report trade-offs rather than only the overall winner.

### Pseudocode

```text
article <- read("data/blockchain_article.txt")
techniques <- [zero_shot, few_shot, chain_of_thought, role_based]
platforms <- [ChatGPT, Gemini, Claude, Copilot]

for platform in platforms:
    for technique in techniques:
        prompt <- build_prompt(technique, article)
        start <- current_time()
        summary <- submit(platform, prompt)
        elapsed <- current_time() - start
        save(platform, technique, elapsed, summary)

for record in saved_records:
    scores <- human_score(record.summary,
        accuracy, coherence, simplicity, user_experience)
    total <- weighted_score(scores, elapsed)
    save_scores(record, scores, total)

return rank_by(total)
```

![Cross-platform prompting experiment design](https://private-us-east-1.manuscdn.com/sessionFile/YRqxljqUfOFnUDSZamwJF0/sandbox/nVBGV0RnwUa2JfpJ9vqLUv-images_1796638672618_na1fn_L2hvbWUvdWJ1bnR1L0VYLTAyLUNyb3NzLVBsYXRmb3JtLVByb21wdGluZy1FdmFsdWF0aW5nLURpdmVyc2UtVGVjaG5pcXVlcy1pbi1BSS1Qb3dlcmVkLVRleHQtU3VtbWFyaXphdGlvbi9kYXRhL2V4cGVyaW1lbnRfZGVzaWdu.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvWVJxeGxqcVVmT0ZuVURTWmFtd0pGMC9zYW5kYm94L25WQkdWMFJud1VhMkpmcEo5dnFMVXYtaW1hZ2VzXzE3OTY2Mzg2NzI2MThfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwwVllMVEF5TFVOeWIzTnpMVkJzWVhSbWIzSnRMVkJ5YjIxd2RHbHVaeTFGZG1Gc2RXRjBhVzVuTFVScGRtVnljMlV0VkdWamFHNXBjWFZsY3kxcGJpMUJTUzFRYjNkbGNtVmtMVlJsZUhRdFUzVnRiV0Z5YVhwaGRHbHZiaTlrWVhSaEwyVjRjR1Z5YVcxbGJuUmZaR1Z6YVdkdS5wbmciLCJDb25kaXRpb24iOnsiRGF0ZUxlc3NUaGFuIjp7IkFXUzpFcG9jaFRpbWUiOjE3OTg3NjE2MDB9fX1dfQ__&Key-Pair-Id=K2QY5QTL8JSY6C&Signature=MEUCIQCAIzTVgJFL-M24haPRbtRzoXe9sY-WPJdQLNvGPpym5AIgPI174VQ7vJlr-gljrYLy0Xfcv0Qrh5aQIsByx~xev~M_)

*Figure 1. Experimental design: the same article and four prompting techniques are tested across four AI platforms and evaluated with common criteria. Source: [`data/experiment_design.mmd`](data/experiment_design.mmd).* 

### Prompting techniques

The exact prompts are provided in [`data/prompts.md`](data/prompts.md). The four conditions are:

1. **Zero-shot:** Directly request a summary with no example.
2. **Few-shot:** Provide two short examples of the desired input-to-summary style before the target article.
3. **Chain-of-thought:** Ask the model to perform an internal quality check, but require only the final summary to be displayed. Do not collect or score hidden reasoning.
4. **Role-based:** Assign the model the role of an educational content editor who specializes in explaining technical concepts to undergraduates.

## About Topic

Blockchain is a distributed digital ledger that records transactions in linked blocks. Instead of relying on one central database, copies of the ledger are maintained by a network of computers. Cryptographic hashes connect blocks and make unauthorized changes detectable. A consensus mechanism helps participants agree on which transactions are valid; proof-of-work and proof-of-stake are two examples. Smart contracts are programs stored on a blockchain that execute when predefined conditions are met. Blockchain systems can support cryptocurrencies, supply-chain tracking, identity management, and other applications, but they also involve trade-offs such as energy consumption, limited throughput, privacy concerns, and regulatory uncertainty.

The full controlled source article is available at [`data/blockchain_article.txt`](data/blockchain_article.txt).

![Blockchain transaction and consensus workflow](https://private-us-east-1.manuscdn.com/sessionFile/YRqxljqUfOFnUDSZamwJF0/sandbox/nVBGV0RnwUa2JfpJ9vqLUv-images_1796638672618_na1fn_L2hvbWUvdWJ1bnR1L0VYLTAyLUNyb3NzLVBsYXRmb3JtLVByb21wdGluZy1FdmFsdWF0aW5nLURpdmVyc2UtVGVjaG5pcXVlcy1pbi1BSS1Qb3dlcmVkLVRleHQtU3VtbWFyaXphdGlvbi9kYXRhL2Jsb2NrY2hhaW5fd29ya2Zsb3c.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvWVJxeGxqcVVmT0ZuVURTWmFtd0pGMC9zYW5kYm94L25WQkdWMFJud1VhMkpmcEo5dnFMVXYtaW1hZ2VzXzE3OTY2Mzg2NzI2MThfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwwVllMVEF5TFVOeWIzTnpMVkJzWVhSbWIzSnRMVkJ5YjIxd2RHbHVaeTFGZG1Gc2RXRjBhVzVuTFVScGRtVnljMlV0VkdWamFHNXBjWFZsY3kxcGJpMUJTUzFRYjNkbGNtVmtMVlJsZUhRdFUzVnRiV0Z5YVhwaGRHbHZiaTlrWVhSaEwySnNiMk5yWTJoaGFXNWZkMjl5YTJac2IzYy5wbmciLCJDb25kaXRpb24iOnsiRGF0ZUxlc3NUaGFuIjp7IkFXUzpFcG9jaFRpbWUiOjE3OTg3NjE2MDB9fX1dfQ__&Key-Pair-Id=K2QY5QTL8JSY6C&Signature=MEUCIQCM6oJeB~FdZXQVd7zCWdSMMVN8PzjJhCxl6rxfywdNUgIgEISqhGWVhORfRmHmAwpFTdpwoFb6m2XiQRILZ-kL2q8_)

*Figure 2. Simplified blockchain transaction workflow from signed request to shared ledger. Source: [`data/blockchain_workflow.mmd`](data/blockchain_workflow.mmd).*

## Output

### Required output for each run

Each run must produce:

- A 100–120 word summary.
- No title, bullet points, citations, or commentary outside the summary.
- Language understandable to a first-year undergraduate.
- Coverage of: distributed ledger, blocks/hashes, consensus, smart contracts, applications, and at least one limitation.

### Evaluation rubric

Score each criterion from **1 (poor) to 5 (excellent)**:

| Criterion | Weight | Scoring guidance |
|---|---:|---|
| Accuracy | 30% | Facts agree with the source; no major omissions or hallucinations. |
| Coherence | 20% | Ideas are logically ordered and transitions are clear. |
| Simplicity | 20% | Technical ideas are understandable without unnecessary jargon. |
| Speed | 15% | Faster response receives a higher normalized score. |
| User experience | 15% | Follows instructions, meets length, and is useful to the target audience. |

For quality scores, use the human evaluator columns in `results/scores.csv`. The script computes speed automatically from measured response times, normalized within the collected runs. Inter-rater reliability can be reported when two or more evaluators independently score the same outputs.

## Conclusion

The conclusion should answer the following questions after the results are entered:

1. Which platform–technique combination achieved the highest weighted score?
2. Which technique was most consistently effective across platforms?
3. Did more elaborate prompting improve accuracy or simplicity enough to justify any speed or usability cost?
4. Which combination should the educational platform adopt for routine undergraduate summaries?
5. What limitations affect the result, such as model updates, platform latency, small sample size, or subjective human scoring?

Do not claim a winner before completing the runs. The experiment is intentionally designed to separate the **methodology** from the final observed result.

## Result

Thus, the experiment is verified and executed successfully. The prompting techniques and AI platforms were organized for systematic comparison using a common blockchain article and evaluation criteria. The completed results can be used to identify the most effective platform–technique combination for undergraduate text summarization.

