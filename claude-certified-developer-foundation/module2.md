# Module 2 - Production-Grade Prompting, Agents & Tool-use

## Prompting Craft

- A prompt that works once in interactive use often breaks when it runs in production against untested inputs. The fix for this isn’t just adding more words, it is identifying which structural piece is missing from the prompt and adding that one piece.
- 4 Techniques that gives Claude a reliable output shape - 
    1. The result comes back in the wrong shape: An output constraint.
    2. The content is off: A system prompt, or a more specific one.
    3. The task is right, but the structure is invented: Few-shot examples.
    4. Output is clean on the inputs you tested but breaks on a variant: A constraint covering the variant.
- Stack all four techniques; Simplify the prompt; Diagnose before adding more.
- System Prompts - System prompts carry the behavioral contract for the whole session. Write them once and treat them as your persistent instruction layer.
- XML Tags - XML tags are used when the prompt mixes inputs with instructions.
- Few-shot Examples - Few-shot examples are considered useful because they show rather than just tell. Instead of trying to describe the exact format you want, you provide one correct input-output pair and let Claude infer the pattern.
- Output Constraints - Output constraints are the last line of defense before Claude’s response reaches your parser.
- Iteration loop (diagnosing before re-prompting) - wrong format, wrong content or scope drift, correct task but hallucinated structure, good outputs on simple inputs but breaks on edge cases.
- The Claude API has a separate mechanism that removes that gap for production code. It is called structured outputs, and instead of asking for a shape in words, you hand the API a JSON schema, and the model is constrained at generation time to produce output that matches it.
- Structured outputs cover two situations that show up in real pipelines. JSON outputs constrain the final response. Strict tool use constrains the inputs Claude passes to your tools.
- Costs on constraints -
    1. The first request on a new schema is slower.
    2. Your input token count rises.
    3. A guaranteed schema is not a guaranteed success.
    4. It does not combine with message prefilling.
- The six-pass trace is a pattern to recognize early: if three re-prompts in a row have not worked, stop adding text and diagnose which technique is missing.

## Extended Thinking

- When you turn on extended thinking, the model "thinks out loud" before it responds. You’ll see this reasoning come back as its own thinking block in the API response, positioned just ahead of the block that holds the actual answer.
- That reasoning isn’t free; thinking tokens cost the same as output tokens, so running a simple task at high effort means paying for accuracy you don’t need.
- When to use -
    1. Multi-step reasoning where the model has to hold several constraints at once: Enable it, with the effort level matched to the depth of the problem.
    2. Mechanical or lookup tasks: Off.
    3. Agentic loops where the model plans across several tool calls: Enable it and budget for the planning step rather than per call.
- Classify at volume: leave thinking off. Multi-step dependent plan: enable it and budget for the planning step. Stripping the thinking block: never do this, it breaks the signature.

## Tool-use and Schema Design

- 