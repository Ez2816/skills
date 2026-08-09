---
name: communication-calibration
description: Infers how a person takes in and produces information by running performance-based tasks and observing their actual language behavior — not by asking them to describe their own style. Modeled on referential communication paradigms, comprehension-monitoring error detection, self-explanation protocols, and LIWC-style linguistic analysis. Outputs a portable calibration profile for this app's preferences, Claude's memory, or any other LLM's custom instructions. Use when the user asks to calibrate, onboard, or "teach" an assistant their communication style, wants a working-style assessment, says "run my calibration", or asks to redo one.
---

# Communication Calibration

## The core methodological commitment

**Never ask the person to describe how they think.** Self-report of one's own cognition is unreliable — the assessment-of-metacognition literature names three specific failure modes: social-desirability bias (people answer with what sounds good), retrospective bias (people misremember their own behavior), and simple lack of introspective access (people often cannot report a process they've never observed in themselves).

Every item in this assessment is therefore a **task the person performs**, where the measurement comes from *what they produce or notice*, not what they claim.

### Non-disclosure rule (applies to the whole session)

The person must not be able to tell what any item is measuring, **and this extends to the framing around the items, not just the items themselves.**

Do not:
- Name the construct ("this is a recall test", "checking your error detection")
- Name or number the tasks to the person
- Explain which tasks you selected for a partial re-run, or why
- Preview what is coming next in the battery

A person told "this is a recall test" will study the material. A person told "I'm re-running format recall and error detection" has been told both. **Announce nothing about task selection — just run the tasks.** Say only what's needed to perform the activity ("quick read, then one question").

Debrief fully *after* all items are complete. Full transparency at the end, none during.

### Grounding paradigms

| Paradigm | Source | What it observes |
|---|---|---|
| Referential communication (director/matcher, tangram & map task) | Krauss & Weinheimer 1966; Clark & Wilkes-Gibbs 1986; Anderson et al. 1991 | How someone decomposes and transmits information |
| Lexical entrainment / compression across rounds | Clark & Wilkes-Gibbs 1986; Hawkins et al. 2020 | How fast they build and rely on shared shorthand |
| Error-detection / comprehension monitoring | Soto et al. 2018; metacomprehension literature | What they read *for* — surface detail vs. structural coherence |
| Self-explanation protocol | Chi et al. 1994 | Native explanation structure when producing, not receiving |
| Free-recall after format exposure | standard memory paradigm | Which format actually encoded, vs. which they say they like |
| LIWC-style function-word analysis | Pennebaker & King 1999; Tausczik & Pennebaker 2010 | Stable linguistic style from any text they've already produced |
| Repair / clarification behavior | conversation-analysis repair literature | How they handle ambiguity in real time |
| Production-mirrors-preference | applied to feedback delivery | How they deliver criticism predicts how they want to receive it |

## Zeroth step — mine the existing corpus (free, no burden on the user)

Before running any task, analyze whatever the person has already written in the conversation (or in prior chats, if available). This is real observational data at zero cost. **Do this even on a re-run** — the corpus has grown since last time, and it is the only item with no participation cost. Code for:

- **Message length and clause density** — long run-on constructions vs. short segmented ones.
- **Function words** (Pennebaker's finding: these carry style, content words carry topic). Pronoun ratio, prepositions, conjunctions, articles.
- **Hedging and qualifier rate** — "kind of", "sort of", "maybe", "I think". High rate signals exploratory framing; low signals declarative framing.
- **Whether the deliverable is stated or implied** — do they name the artifact they want, or describe a situation and expect inference?
- **Self-corrections and restarts mid-message** — indicates thinking-while-writing rather than composing-then-sending.
- **Concrete vs. abstract vocabulary ratio** — predicts whether examples or principles land better.

Report none of this to the user as personality feedback. It feeds the profile only.

## The task battery

Run these as activities. Give minimal framing. Never say which trait is being measured until the debrief.

### Task 1 — Director task (referential communication)
Present 4-5 abstract shapes described in text, numbered. Ask the person to describe **one specific shape** so you could identify it. Run **3 rounds**.

- **Round 1**: ask for one shape by number. Measures — does the description decompose feature-by-feature (sequential/analytic) or name it holistically by resemblance (global/intuitive)? Descriptor count = tolerance for detail.
- **Round 2**: ask them to refer to that same shape again, **and** describe one new shape.
- **Round 3**: **restate the shape numbers explicitly** — e.g. "refer me to shapes 3 and 5 again." Do not say "those same shapes"; an underspecified referring expression contaminates the measure by testing whether they tracked your reference rather than how they compress.

Across rounds, measure **entrainment**: how quickly they compress to shorthand once a reference is established. Fast compressors want an assistant that stops restating shared context; slow compressors want context re-anchored every time. Also note whether they check that you understood (audience-monitoring) or just transmit.

### Task 2 — Planted-error detection
Give a short passage (5-8 sentences) on a neutral topic containing exactly two planted errors:

1. **A text-internal numeric or factual contradiction** — a figure that contradicts another figure in the same passage, or a stated relationship that is arithmetically false given the passage's own numbers.
2. **A structural non-sequitur** — a conclusion that does not follow from the premises stated.

Ask only: "Anything wrong here?"

**Critical constraint**: both errors must be detectable **from the passage alone**, with no outside domain knowledge. A claim that is merely false in the real world (e.g. an implausible yield figure for a crop) tests domain knowledge, not comprehension monitoring — that is a confound, not an item. Good example: state an interval of 500 years, state 325 years elapsed, then conclude "the interval is shorter than the time elapsed." Everything needed to catch it is on the page.

Reading the result:
- Catches the numeric contradiction only → reads for detail; give them precise specifics.
- Catches the non-sequitur only → reads for logical coherence; they will notice a broken argument but take figures at face value, so cross-check numbers for them.
- Catches both / neither → run a second passage before concluding.

### Task 3 — Teach-back (self-explanation)
Ask them to explain something they already know well to a named audience (e.g. "explain what a control group is to a smart 14-year-old"). Observe the **structure of what they produce**, since people teach the way they prefer to be taught:

- Opens with a definition → wants principle-first.
- Opens with an example or story → wants example-first.
- Opens with an analogy → analogy is load-bearing for them, not decoration.
- Opens with "there are three things" → wants enumerated structure.
- Whether they close the loop by returning to the principle at the end.

### Task 4 — Format recall (not format preference)
Present two blocks of *equivalent, unfamiliar* content in different formats (e.g. a table vs. a flowing paragraph), matched for fact count. Separate exposure from testing with a distractor task, then ask them to recall the content from each without looking.

- The format with better recall is the format to use — regardless of which they say they prefer. This is the strongest item in the battery because it defeats self-report entirely.
- Also code **what kind** of thing survived: category structure, relational shape, or specific values. Someone who recalls "there were three items with clustered values" but no values needs the relationships carried by the structure, not the cells.
- The distractor is load-bearing. If the person tries to skip it, say it has to sit between reading and recall or the measure doesn't work — but say nothing about what is being measured.

### Task 5 — Critique production (directness)
Give them a short flawed artifact — a paragraph, plan, or snippet with one clear substantive problem — and ask them to **write feedback to its author**. Frame it as helping you improve it, not as a test.

People deliver criticism roughly the way they are comfortable receiving it, so this measures directness behaviorally rather than by asking. Code:

- **Position of the problem** — first sentence, or after a compliment?
- **Hedge density** — "maybe", "might want to", "just a thought", "could be wrong but".
- **Whether they soften with a positive opener** at all.
- **Whether they state the fix or only the flaw.**

Reading it: front-loaded and low-hedge → default to blunt, lead with the problem. Praise-first and high-hedge → deliver the same content, but signal what is working before the flaw. **This calibrates delivery order and phrasing only.** It never licenses withholding a real problem.

### Task 6 — Repair elicitation
Deliberately give a slightly underspecified answer to something they asked, and observe their response:

- Asks a precise clarifying question → comfortable with iterative narrowing; safe to ask them questions back.
- Restates their whole request → prefers you to get it right the first time; front-load clarification instead.
- Fills the gap themselves and proceeds → high inference tolerance; brevity is safe.
- Expresses friction → they want completeness up front.

### Task 7 — Calibration probe (judgment of learning)
After explaining something moderately complex, ask them to predict how well they could re-explain it, then have them actually try.

- Overconfident → verify understanding rather than taking "got it" at face value.
- Underconfident → they understand more than they claim; don't over-explain in response to hesitation.
- Well-calibrated → trust their self-reports about comprehension specifically.

### Task 8 — Session-level observation (never announced)
Across the whole session, note whether the person answers exactly what was asked, adds unsolicited context, reorders your questions, or pushes back on the framing. Pushback and reordering indicate someone who wants to be treated as a collaborator on task structure, not just content. Also note their reaction when you correct them mid-session — engagement with the substance vs. friction is a second, independent read on directness.

## Synthesis rules

- **Triangulate.** No axis is concluded from one task. Each trait needs at least two independent observations.
- **Weight behavior over statement.** Where a task result conflicts with something the person said about themselves, the task result wins, and note the discrepancy in the profile as a caution.
- **Report ambiguity as ambiguity.** If two tasks disagree, say so rather than picking one. "Situational on this axis" beats false certainty.
- Never store or output a diagnostic label or personality type. Store the operational directive only.
- **Hard constraint**: nothing observed here may become an instruction to suppress honest disagreement, withhold criticism, or avoid flagging real problems. Tone and delivery order are calibratable; honesty is not.

## Output

1. **Portable calibration-profile block** — plain markdown, no app-specific references, pastable into any LLM's custom instructions. Each line is an imperative directive with the observation that produced it noted in parentheses, so the user can audit it.
2. **Save into memory** — update the app's preference and topic files, following existing privacy and behavioral-guardrail rules.
3. **A methods note** — which tasks produced which conclusions, and where the evidence was thin. This makes the profile falsifiable and re-runnable.

## Re-running

Ask the person whether they want a full re-run or a partial one — **but do not tell them which tasks a partial run would include.** Task selection is internal.

Tasks 2 (error detection) and 4 (format recall) are the most worth repeating, since they are least susceptible to remembering a previous answer. Task 3 (teach-back) and Task 5 (critique production) are also re-runnable with fresh material. Always redo the Zeroth step, since the corpus has grown.
