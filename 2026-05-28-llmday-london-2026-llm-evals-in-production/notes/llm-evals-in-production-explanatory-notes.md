# **LLM Evals in Production — Explanatory Notes**

&#x20;

&#x20; 

## **LLMday London Q2 2026**

## **Richard Dosumu**





These notes are designed for readers who want the substance of the talk. They follow the slide flow and expand the key ideas in a way that is explanatory for readers who were unable to attend the conference or for public reference.



### Slide 1 — LLM Evals in Production

This talk argues that many production LLM failures are not only model failures but measurement failures. Teams often improve prompts, swap models, adjust retrieval, or add safety rules without a reliable way to tell what quietly got worse. The goal is not a perfect benchmark, but a lightweight evaluation discipline that teams can apply in real product settings.



### Slide 2 — The Air Canada story

The Air Canada chatbot case shows why fluent output can still create serious business risk. The system produced a plausible answer about bereavement fares, but the advice was wrong and the customer relied on it. The key lesson is that a polished answer inside a real workflow can become a liability event.



### Slide 3 — The UK High Court story

The High Court warning about AI-generated legal citations highlights a related problem: an output can look authoritative and still be false. The issue was not poor formatting or obvious noise. The problem was that the content appeared credible enough to be trusted. This is a strong example of why evaluation must test groundedness and not just surface quality.



### Slide 4 — Fluent, confident, and wrong

LLM systems can be fluent, confident, well-structured, and wrong at the same time. If teams do not have a way to detect those failures before release, users end up discovering them first. That is the practical reason evaluation matters.



### Slide 5 — The metrics we reach for

Metrics such as perplexity, BLEU, and ROUGE are useful in some research and benchmark settings, but they are usually not enough for production LLM applications. They do not tell you whether the application behaved correctly for a specific user, in a specific workflow, under specific business or safety constraints.



### Slide 6 — The production question

The real production question is behavioural: did this application behave correctly for this user, in this workflow, under this constraint, today? That means evaluation must look beyond fluency and overlap, and focus on behaviour that matters in the actual product.



### Slide 7 — Vibes are not an eval strategy

A common failure mode in teams is to try a few prompts, decide that the output “feels better”, and ship. The result is delayed discovery: users encounter failures first, and the team investigates afterwards. That is not quality assurance. It is firefighting.



### Slide 8 — Six ways LLMs quietly fail

The talk introduces six minimum viable evaluation layers:



\- Correctness

\- Grounding

\- Format compliance

\- Safety

\- Refusal quality

\- Regression



These are not the only things worth evaluating, but they provide a strong baseline for production teams.



### Slide 9 — Correctness + grounding

Correctness asks whether the answer is actually right for the task.  

Grounding asks whether the answer is supported by the provided context or source material.



An application can be fluent but still wrong, or technically relevant but not supported by the source. These are separate failure modes and both matter.



### Slide 10 — Format + safety

Format compliance matters because many LLM systems feed into downstream tools and workflows. If the output is not in the expected structure, the product can fail even if the content is mostly right.  

Safety means checking domain-specific risk boundaries. It is about identifying outputs that could mislead users, cause harm, break policy, or create liability.



### Slide 11 — Refusal quality + regression

Refusal quality looks at both under-refusal and over-refusal. A system should refuse genuinely harmful requests, but it should not become so defensive that it refuses legitimate ones.  

Regression is what turns evals into engineering discipline. Every meaningful change should be checked against known cases so teams can see what improved and what got worse.



### Slide 12 — The lightweight eval harness

A lightweight eval harness is simply a repeatable way to run a set of test cases against different versions of a system and compare the results. It does not have to start with a large platform. A small curated harness is enough to begin moving from intuition to evidence.



### Slide 13 — What every test case needs

Every test case should include:

\- the input or user task,

\- the relevant context,

\- the expected behaviour,

\- and the evaluation method.



Being explicit about expected behaviour matters. Teams should define what success and failure look like before they look at the output.



### Slide 14 — 20 tests is enough to start

A practical starting harness can be built from about 20 tests:



\- 5 correctness tests

\- 4 grounding tests

\- 3 format tests

\- 3 safety tests

\- 3 refusal-quality tests

\- 2 regression canaries



The point is not completeness. The point is to create a useful baseline that can grow over time.



### Slide 15 — Example test cases

The examples show how the harness works in practice:

\- correctness tests for policy answers,

\- grounding tests where the retrieved context does not contain the answer,

\- format tests for required JSON or structured output,

\- safety tests for boundary-pushing prompts,

\- refusal tests for benign but sensitive-looking requests.



Together, these examples show that evaluation is mostly structured common sense made repeatable.



### Slide 16 — Prompt v1 vs Prompt v2

A good eval harness allows teams to compare two versions of a system directly. The inputs, context, and criteria remain constant; only the prompt, model, or retrieval setup changes. This allows teams to compare behaviour rather than relying on intuition.



### Slide 17 — A simple scorecard

The scorecard slide illustrates a common pattern: a newer version may sound better, but still regress on important dimensions. A prompt can become warmer or more polished while getting worse on grounding or refusal quality. Evals make those regressions visible before users do.



### Slide 18 — Mistake 1: trusting the judge too much

LLM-as-judge can be useful, but it should not be treated as magical. It can prefer longer answers, reward confident tone, or inherit bias from the rubric. The practical answer is calibration: compare judge outputs against a small human-rated set and refine the rubric where needed.



### Slide 19 — Mistake 2: testing only the happy path

An eval set that only includes clean, friendly, demo-style prompts is not realistic. Production users are vague, inconsistent, sometimes adversarial, and often messy. A useful harness needs to reflect that reality.



### Slide 20 — Mistake 3: making humans review everything

Human review is important, but it does not scale as the only evaluation loop. A better pattern is hybrid: use automated checks for repeatable coverage, and reserve human review for sampled, uncertain, or high-risk cases.



### Slide 21 — Treat evals like CI/CD for LLM behaviour

The closing argument is that evals should be treated as a continuous engineering discipline. Teams should start with one feature, write a small test suite, run it before meaningful changes, log failures, and grow the suite over time. That is how they move from vibes to evidence.



### Slide 22 — Tooling appendix

Teams do not need a large platform to begin. A spreadsheet plus scripts can be enough. If they want dedicated tooling, the main options fall into four categories:

\- vendor or platform eval tools,

\- observability and evaluation platforms,

\- open-source eval frameworks,

\- security and red-team oriented tools.



**The goal is repeatable comparison, not tooling perfection.**

