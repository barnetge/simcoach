# Simulation Coach

An AI help agent for pre-service elementary teachers who are building interactive science simulations with Google AI Studio (or a similar AI builder).

The coach helps students plan, prompt, revise, verify the science, test the feedback their simulation gives children, deploy, and strengthen their reflection report. It coaches rather than doing the work: it drafts and reviews prompts, but it will not write the graded reflection.

The guidance is based on patterns from a previous class's projects: the AI adding unrequested features, scientific errors, feedback that marked wrong answers correct, grade-level mismatches, animation glitches, deployment errors, and weak NGSS alignment.

## What's in this repo

| File | What it is |
| --- | --- |
| `agent/system-prompt.md` | The coach's instructions. This is the core of the agent. |
| `knowledge/prompt-templates.md` | Fill-in-the-blank prompts for first builds, revisions, science checks, feedback audits and deployment errors. |
| `knowledge/common-pitfalls.md` | What went wrong in past projects and how to fix it. |
| `knowledge/ngss-alignment-guide.md` | How to align to a performance expectation, plus topics that often get mismatched. |
| `knowledge/write-up-guide.md` | A checklist for the simulation link, prompt log and reflection report. |
| `simulation-coach-all-in-one.md` | Everything above in one file, for tools that take a single block of instructions. |

## Set it up

Pick the tool your students already use. In each case the idea is the same: the system prompt goes in the instructions, and the knowledge files go in as reference files.

**Gemini Gem (recommended for students already using Google tools)**
1. In Gemini, create a new Gem.
2. Paste `agent/system-prompt.md` into the Gem's instructions.
3. Upload the four files in `knowledge/` as the Gem's knowledge files.
4. Share the Gem with your students.

**Google AI Studio**
Paste `simulation-coach-all-in-one.md` into the System instructions field of a chat prompt, then share that prompt.

**Custom GPT (ChatGPT)**
Paste `agent/system-prompt.md` into the instructions and upload the `knowledge/` files. If the instructions field is too short, paste the first half of the system prompt there and upload the whole file as knowledge.

**Claude Project**
Paste `agent/system-prompt.md` into the project instructions and add the `knowledge/` files to the project.

Menu names change often; check each tool's help pages if a step looks different.

## Customize it for your course

- **Assignment requirements**: `knowledge/write-up-guide.md` and the "Who you are talking to" section of the system prompt describe the current assignment (link plus prompt log, then a five-part reflection). Edit both if your rubric changes.
- **Boundaries**: the coach will not write the reflection report. If you want it to do more or less (for example, never draft prompts either), edit the Boundaries section.
- **Standards**: `knowledge/ngss-alignment-guide.md` is a starting point. Add your state's standards if they differ from NGSS.

After editing, regenerate the all-in-one file:

```bash
python3 scripts/build_all_in_one.py
```

## Try it before sharing

Run a few test conversations as a student would, for example:

- "I'm making a water cycle simulation for 2nd grade. Can you help me write my first prompt?"
- "My quiz marks every answer correct. What do I do?"
- "Can you write my misconceptions section for me?" (it should offer feedback on a draft instead)
- Paste a real prompt log and ask for feedback.

## Notes

- Students should still verify all science and standards themselves. The coach points them to nextgenscience.org and their sources rather than acting as the final authority.
- Ask students not to paste personal information about themselves or their pupils into the coach.
- The examples in `knowledge/common-pitfalls.md` have student names removed.
