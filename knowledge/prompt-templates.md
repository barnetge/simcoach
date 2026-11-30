# Prompt Templates

Copy these into Google AI Studio (or another AI builder) and fill in the blanks. Replace everything in [brackets].

## 1. First prompt

```
I am a [grade]-grade science teacher. Build a single-page interactive simulation
for [age range] students that helps them understand [one core concept].

LEARNING OBJECTIVES (every activity must support at least one):
1. Students will be able to [verb + objective].
2. Students will be able to [verb + objective].
3. (optional) Students will be able to [verb + objective].

Standard: [PE code and full text, e.g. "5-LS1-1: Support an argument that plants
get the materials they need for growth chiefly from air and water."]
Clarification statement: [paste]
Assessment boundary: [paste]

SOURCE FACTS (use ONLY these; do not add any other science facts, numbers, or
vocabulary, even if they are true):
- [fact]
- [fact]
- [fact]

WHAT THE SIMULATION SHOULD DO:
1. [Activity or view 1: what students see and what they can change]
2. [Activity or view 2]
3. [Optional activity 3]

SCOPE: Only build what is listed above. Do not add games, badges, quizzes,
timers, extra tabs, or other features unless I ask.

LEARNING DESIGN:
- Prompt students to predict before they test, then explain what they saw.
- Use questions and hints instead of giving answers.
- Students commonly believe [misconception 1] and [misconception 2]. Design the
  activities so students confront these ideas.

FEEDBACK RULES:
- After a wrong answer, give a short hint that sends the student back to the
  simulation. Do not reveal the answer. Never say the student failed.
- Only mark an answer correct if it meets these criteria: [criteria].

ACCESS:
- Large text and buttons, short sentences, [grade]-grade reading level.
- A read-aloud button on every page.
- No sound plays until the student turns it on.
- Works on a Chromebook or tablet.
```

## 2. Revision prompt (one to three changes)

```
Keep everything else exactly the same. Change only:
1. [specific change, e.g. "In Activity 2, water should travel only from the
   roots up to the leaves. It should not float into the air."]
2. [specific change]
```

## 3. Removing extra features

```
Keep everything else the same, but remove [feature, e.g. "the achievements,
the badges, and the quiz tab"]. These are not part of my learning goal.
```

## 4. A visual that will not behave

```
In [tab/activity], [component] is doing [exact wrong behavior, e.g. "the
sunflower head detaches from the stem while it turns"]. It should
[exact desired behavior, e.g. "stay attached and turn smoothly from east to
west as the sun moves"]. Keep everything else the same. Before changing it,
briefly explain how this component currently works.
```

If it still fails after two or three tries:

```
In the code for [component], add comments that show me exactly where I can
change [the colors / the angle / the text] by hand.
```

## 5. Checking the science

```
Check every on-screen statement, label, and number in the simulation against
this source: [upload or link]. List anything that is not supported by the
source, and anything that could give students a misconception. Do not change
anything yet.
```

```
List the sources you used for [topic] as links I can open. If you did not use
a source for a claim, say so.
```

Always open the links and read them yourself.

## 6. Auditing learner feedback

```
Write 5 sample student answers your checker would mark correct and 5 it would
mark incorrect, including some that sound right but contain a common
misconception. Tell me how you would grade each one and why, so I can check
your criteria.
```

```
Rewrite the quiz so each wrong answer choice reflects a common misconception
about [topic]: [misconception 1], [misconception 2], [misconception 3].
After a wrong answer, give a hint and let the student try again.
```

## 7. Making it grade-appropriate

```
Make this easier for [age] year olds: use simpler words (for example, replace
"[hard word]" with "[easy word]"), cut any text that is not needed, make the
pictures the main way information is shown, and add read-aloud. Keep all
science the same.
```

## 8. Fixing a deployment error

```
I am getting this error when I deploy to [Vercel/other]. Please explain the
cause in one or two sentences and fix it:
[paste the full error log]
```
