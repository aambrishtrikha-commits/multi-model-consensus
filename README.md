# Multi-Model Consensus

Run the same task across Claude, GPT, Gemini — then use voting, confidence weighting, or meta-evaluation to pick the best answer.

## Overview

### Why
No single model is best at everything. Consensus across models:
- Catches model-specific hallucinations
- Increases confidence in factual claims
- Identifies genuine uncertainty (if models disagree)

### Consensus Methods

| Method | How | Best For |
|--------|-----|----------|
| **Majority Vote** | Most common answer wins | Classification, yes/no |
| **Confidence Weighted** | Highest self-reported confidence wins | Factual questions |
| **Meta-Evaluator** | A judge model picks the best | Creative, complex tasks |
| **Union** | Combine all unique points | Research, brainstorming |
| **Intersection** | Only points all models agree on | High-stakes facts |

### Architecture
```
[Task] → [Fan-out]
           ├─ Claude → Response A (confidence: 0.92)
           ├─ GPT → Response B (confidence: 0.87)
           └─ Gemini → Response C (confidence: 0.91)
         [Consensus Engine]
           └─ Final Answer (method: confidence_weighted, agreement: 2/3)
```

## Topics

`multi-model` `consensus` `ensemble` `ai` `llm` `voting` `reliability`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
