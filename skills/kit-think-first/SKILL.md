---
name: kit-think-first
description: Think first, then use the assistant as help. Keep retrieval and reasoning with the person. Use when working through a problem, learning something new, reviewing AI-generated analysis or code, or deciding how much of the thinking to hand to the assistant.
disable-model-invocation: true
---

# Think first

Work with the assistant without handing over the thinking. Abilities follow what we practice. Retrieval beats rereading. Better performance with a tool is not the same as better learning.

Use the tool as help, not as a replacement for thinking.

## What this is NOT

- Not a repo ramp (`kit-learn-repo`)
- Not a code review of a diff (`kit-review`)
- Not refusing the tool. Routine work you already know can be handed over.

## Four ways to think before asking

1. Clear thinking. Before touching the keyboard, set aside the pressure to look fast. Ask what is actually in front of you.
2. Causal thinking. Work backward from the task. Keep asking why until you reach the problem itself, not only the solution already written in the request.
3. Creative thinking. Widen the options before filtering them. Sometimes reverse a central constraint, for example ask whether the problem can be solved by deleting code instead of adding it.
4. Critical thinking. Form your own position on the problem, the risks, and the solution before you ask. Do not hint which way you are leaning, so you can check the answer against a real position of your own.

## Defaults

1. Try first. Write your own attempt, even a rough one, before asking for a solution. Then ask the assistant to critique it.
2. Ask for hints, not answers. Prefer a hint, a question, or a pointer to the source. Ask for the full answer only after you are stuck.
3. Retrieve before you look. When recalling a fact, a decision, or how something works, state it yourself first. Then check.
4. Review the output yourself. Do not paste analysis, a conclusion, or code through unread. Direct the assistant; do not copy its work.
5. Match the handoff to the stage. While learning, keep the retrieval and the reasoning. For routine work you already know, handing more of it over is fine.
6. Spend freed time on harder problems. If the tool saves time, raise the difficulty of the work. Do not think less.
7. Keep the skill in use. A skill you stop practicing fades. Occasionally do the underlying work yourself, without the tool.
8. Check the prompt. If the prompt is only "this is broken, fix it", stop and first state the problem, what must not be touched, and which edge case matters. A prompt written after the thinking looks like a spec. A prompt that hands over the diagnosis does not.
9. Frame the problem before choosing. Do not only pick among the options the assistant proposed. Decide what the problem actually is, and whether the proposed options even address it.

## How to apply in a session

1. Say what you are trying to do, and whether you are learning it or already know it.
2. If you are learning, ask for hints or a critique of your attempt.
3. Do the reasoning yourself where it matters.
4. Before accepting a result, check it against the source or against your own understanding.
5. At the end, note one thing you worked out yourself.

## Useful prompts

- "Give me a hint, not the solution."
- "Here is my attempt. Tell me where it is wrong."
- "Ask me questions that lead me to the answer."
- "I will review this myself. Point out what I should check."
