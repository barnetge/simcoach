# Common Pitfalls (and fixes)

These come from a previous class's simulation projects. Names are removed.

| Pitfall | What it looked like | Fix |
| --- | --- | --- |
| The AI builds far more than you asked for | Six mini-games instead of one; achievements, badges, quizzes and extra tabs nobody requested | State a scope limit in the first prompt; remove extras one at a time |
| The AI adds wrong science | A chameleon "coral" tab (chameleons live in forests and deserts, and change color mainly to communicate); animals placed in the wrong climate; "air" treated as "oxygen"; water floating out of a plant into the air | Give source facts and tell the AI to use only those; check every label against a source |
| The AI says something untrue about its own work | Asked for its sources, it said it used none | Ask for links, then open and read them yourself |
| A visual appears with no explanation | A rainbow appeared when sun and rain were both high | Every visual teaches something: explain it or remove it |
| The feedback says "correct" to wrong answers | An explanation checker accepted inaccurate answers | Give explicit criteria; test with wrong answers; run the 5-and-5 audit prompt |
| Quiz distractors are obviously wrong | Wrong choices so silly that no one would pick them | Base each wrong choice on a real misconception |
| Results are identical every run | The "best" trait always wins by the same amount | Add natural variation so students reason from data |
| Results are always perfect | A lab where every test works perfectly | Optionally include a realistic failure (a leaky bag, weak result) to discuss |
| Scale exaggerates reality | A hill shown losing many meters of soil in 25 years; 100 m that looks short | Use unitless markers or caption that time and size are sped up or enlarged |
| Text, tables or math too hard for the grade | A data table for 3rd graders; logarithm equations for 4th graders; words like "trowel" | Bar graphs, picture cards, simpler words, read-aloud, "Show the math" buttons |
| Animations misbehave | A flower that turns in a glitchy way or detaches from its stem; a membrane that does not vibrate; sound that plays on its own or will not stop | Describe the exact wrong and right behavior; ask the AI to explain the component; edit the code by hand; or drop the feature |
| Bundled change requests get muddled | Several changes in one prompt, some ignored | One to three changes per prompt, starting "Keep everything else the same" |
| Starting over too often | Deleting the app after each bad result | Use checkpoints or version history; ask the AI to fix one thing |
| The AI tells children answers | Text that explains everything instead of prompting thinking | Replace explanations with questions and hints; use predict, observe, explain |
| The prompt log does not match the linked app | The submitted log described a different version than the live link | Keep the log as you go and update the link last |
| The report describes the app inaccurately | A report said the app lacked a feature it actually had | Re-open the final app while writing the report |
| A deployment build fails | A package conflict broke a Vercel build | Paste the full error log into AI Studio and ask for a fix |
| NGSS alignment is weak | Only a crosscutting concept named; a topic code ("3-ESS2") with no PE; a PE whose assessment boundary excludes the topic; a grade band that does not match the PE | See `ngss-alignment-guide.md` |
| The misconceptions section misses the point | It reports how students liked the app rather than what they might misunderstand | Name specific misconceptions and how you would address them |
