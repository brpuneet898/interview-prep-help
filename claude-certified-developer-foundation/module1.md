# Module 1 - MSO Foundations

## How LLMs Behave

- Tokens - the unit of input, output, and cost
- Context Window - The context window is the total number of tokens the model can take in for a single request. It holds everything at once: the system prompt, the full conversation so far, any documents you inject, every tool result, and the model output.
- Sampling - A language model does not pick one fixed next token. At each step it produces a probability distribution over possible next tokens and then samples from it.
- Non-determinism - Non-determinism is the primary consequence of sampling: identical inputs do not guarantee identical outputs.

## Models and Reasoning

- 