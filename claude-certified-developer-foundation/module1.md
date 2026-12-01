# Module 1 - MSO Foundations

## How LLMs Behave

- Tokens - the unit of input, output, and cost
- Context Window - The context window is the total number of tokens the model can take in for a single request. It holds everything at once: the system prompt, the full conversation so far, any documents you inject, every tool result, and the model output.
- Sampling - A language model does not pick one fixed next token. At each step it produces a probability distribution over possible next tokens and then samples from it.
- Non-determinism - Non-determinism is the primary consequence of sampling: identical inputs do not guarantee identical outputs.

## Models and Reasoning

- Model Family - Claude is a family of models that currently spans four tiers: Fable, Opus, Sonnet, and Haiku. Each model represents a different tradeoff across cost, latency, and capability. Sonnet is the balanced default for most production workloads. Haiku is built for speed and cost efficiency on tasks that fit its capability envelope. Opus handles demanding work above the Sonnet envelope, and Fable is the most capable tier, built for the most demanding reasoning, coding, and agentic work where maximum intelligence is the priority. 
- Reasoning Mode - Separate from the model choice. Choosing which model to run is one decision. Whether the model reasons before answering is a separate decision you make per call. On current models the reasoning mode is adaptive thinking: the model decides when and how much to think, and you tune depth with an effort setting rather than a fixed token budget.
- Because model choice and reasoning mode are independent, each can be set separately. A capable model with reasoning off is fast and direct, while a smaller model with reasoning on spends more tokens to think.

## Prompting Modes

- 3 modes - 0 shot, 1 shot, and multi-shot. Separate from how you word a prompt is how many worked examples you give the model inside it. Zero-shot gives the instruction and no examples: you describe the task and ask for the result. One-shot adds one example of the input paired with the desired output. Multi-shot, also called few-shot, includes several such examples. The examples are not training data; they sit in the prompt and show the model the exact shape of the answer you want.
- Cost and Quality Trade-off - Each example you add costs tokens on every call and consumes context budget, so the choice trades quality against cost. Reach for zero-shot when the task is simple and the output shape is obvious. Move to one-shot or multi-shot when the output has a specific structure, casing, or edge case that a description keeps missing.
- Mode and Model Choice - Prompting mode and model choice are related levers. A more capable model often succeeds zero-shot on a task where a smaller model needs a few examples to match the structure, so adding examples can let a cheaper model do the job.

## Technical Substrate

- SDK vs REST - At its core, Claude is reached over an HTTP REST API: your code sends a request to an endpoint with your API key and a JSON body, and reads a JSON response back. You can call that endpoint directly with any HTTP client. The SDK and raw REST reach the same API and the same model. The SDK saves you from assembling requests by hand.
- Sync, Stream, and Real-time - A synchronous request is the simplest pattern: you send the request and wait for the complete response to come back in one piece, then act on it. When a response is long or a user is watching, streaming sends the response in pieces as the model generates it.
- Async for high-volume work - The Python SDK exposes an async client (AsyncAnthropic) that uses non-blocking async/await to make API calls without tying up your application thread. In the TypeScript SDK the standard Anthropic client is Promise-based, so you await calls directly. The Message Batches API is a separate pattern for bulk offline workloads. You submit a large set of requests in one call, receive an identifier, and poll for completion.