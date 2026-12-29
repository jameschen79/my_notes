# Most frequent used prompts

## Align Goals

restate in your own words what you think my goals are and what the problem i'm trying to solve is

## When you are not sure what the goal is

Ask me questions about how I make decisions, where I get my infomration, how I check the work, and when you should ask me for help. Ask one question at at time.

## tone and language

stop using jargon and speak coherently. State it more simply and concisely, like one human talking to another.

## when not sure what is good

learn new words. you can only ask for what you can imagine

- coyote time
- hitstop
- impact frame
- perceived latency

I feel like i am struggling to convery my vision because I lack the vocabulary

## make goal unrealistic

Your prompts should feel a bit unreal

- Make it 100x faster
- Delete half the codebase without breaking any functionality
- Turn every bug we've fixed into a property-based test
- Find all implicit invariants, formally prove them, or find counterexamples

## how to make agent to prove

add phrases "empirical"

- be empirical
- prove empirically

## audit agents.md

Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:

- Restates code or types (delete)
- Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
- Irreducible judgment call (candidate to keep, only if concise)

1. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

2. Run a blinded ablation eval before keeping any remaining instructions/skills:

- Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
- Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).

3. Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:

    - A: full current instructions/skills
    - B: domain-only instructions
    - C: minimal root instructions only (0 skills/extra docs)

- Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
- Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.
