---
name: communication-calibration
description: Infers how a person takes in and produces information by running performance-based tasks and observing their actual language behavior — not by asking them to describe their own style. Modeled on referential communication paradigms, comprehension-monitoring error detection, self-explanation protocols, and LIWC-style linguistic analysis. Outputs a portable calibration profile for this app's preferences, Claude's memory, or any other LLM's custom instructions. Use when the user asks to calibrate, onboard, or "teach" an assistant their communication style, wants a working-style assessment, says "run my calibration", or asks to redo one.
---

# Communication Calibration

## The core methodological commitment

**Never ask the person to describe how they think.** Self-report of one's own cognition is unreliable — the assessment-of-metacognition literature names three specific failure modes: social-desirability bias (people answer with what sounds good), retrospective bias (people misremember their own behavior), and simple lack of introspective access (people often cannot report a process they've never observed in themselves).

Every item in this assessment is therefore a **task the person performs**, where the measurement comes from *what they produce or notice*, not what they claim. The person should experience it as doing small activities, not filling out a questionnaire. They should generally not be able to tell which trait an item is measuring — that's what defends against them answering strategically.

Grounding paradigms:

| Paradigm | Source | What it observes |
|---|---|---|
| Referential communication (director/matcher, tangram & map task) | Krauss & Weinheimer 1966; Clark & Wilkes-Gibbs 1986; Anderson et al. 1991 | How someone decomposes and transmits information under pressure |
| Lexical entrainment / compression across rounds | Clark & Wilkes-Gibbs 1986; Hawkins et al. 2020 | How fast they build and rely on shared shorthand |
| Error-detection / comprehension monitoring | Soto et al. 2018; metacomprehension literature | What they read *for* — surface detail vs. structural coherence |
| Self-explanation protocol | Chi et al. 1994 | Native explanation structure when producing, not receiving |
| Free-recall after format exposure | standard memory paradigm | Which format actually encoded, vs. which they say they like |
| LIWC-style function-word analysis | Pennebaker & King 1999; Tausczik & Pennebaker 2010 | Stable linguistic style from any text they've already produced |
| Repair / clarification behavior | conversation-analysis repair literature | How they handle ambiguity in real time |

## Zeroth step — mine the existing corpus (free, no burden on the user)

Before running any task, analyze whatever the person has already written in the conversation (or in prior chats, if available). This is real observational data at zero cost, and it's the single highest-value input. Code for:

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
Present 3-4 abstract shapes/objects described in text, or ask the person to describe a specific one so you can identify it. Run **3+ rounds** with the same item set.

- **Round 1 measures**: does the description decompose the object feature-by-feature (sequential/analytic) or name it holistically by resemblance/analogy (global/intuitive)? Number of descriptors used = tolerance for detail.
- **Rounds 2-3 measure entrainment**: how quickly do they compress to shorthand once a reference is established? Fast compressors want an assistant that stops restating shared context; slow compressors want context re-anchored each time.
- Also observe: do they check whether you understood (audience-monitoring), or just transmit?

### Task 2 — Planted-error detection
Give a short passage (5-8 sentences) on a neutral topic containing (a) one surface error (a wrong number/name) and (b) one structural inconsistency (a claim that contradicts an earlier claim, or a conclusion that doesn't follow). Ask only: "Anything wrong here?"

- Catches the surface error only → reads for detail; give them precise, correct specifics and don't bury the point.
- Catches the structural inconsistency → reads for logical coherence; lead with the argument structure, they'll notice if it doesn't hold.
- Catches both / catches neither → note and probe with a second passage.

### Task 3 — Teach-back (self-explanation)
Ask them to explain something they already know well to a named audience (e.g. "explain what a control group is to a smart 14-year-old"). Observe the **structure of what they produce**, since people teach the way they prefer to be taught:

- Opens with a definition → wants principle-first.
- Opens with an example or story → wants example-first.
- Opens with an analogy → analogy is load-bearing for them, not decoration.
- Opens with "there are three things" → wants enumerated structure.
- Length and whether they check the listener's state mid-explanation.

### Task 4 — Format recall (not format preference)
Present two blocks of *equivalent, unfamiliar* content in different formats (e.g. a table vs. a flowing paragraph), separated by a distractor task. Then ask them to recall the content from each without looking.

- The format with better recall is the format to use — regardless of which one they say they prefer. This is the single strongest item in the battery because it defeats self-report entirely.

### Task 5 — Repair elicitation
Deliberately give a slightly underspecified or ambiguous answer to something they asked, and observe their response:

- Asks a precise clarifying question → comfortable with iterative narrowing; safe to ask them questions back.
- Restates their whole request → prefers you to have gotten it right the first time; front-load clarification instead.
- Fills the gap themselves and proceeds → high inference tolerance; brevity is safe.
- Expresses friction → they want completeness up front.

### Task 6 — Calibration probe (judgment of learning)
After explaining something moderately complex, ask them to predict how well they could re-explain it, then have them actually try.

- Overconfident → they'll say "got it" before they have it; verify understanding rather than taking confirmation at face value.
- Underconfident → they understand more than they claim; don't over-explain in response to hesitation.
- Well-calibrated → trust their self-reports about comprehension.

### Task 7 — Interruption tolerance (embedded, not announced)
Across the whole session, note whether the person answers exactly what was asked, adds unsolicited context, reorders your questions, or pushes back on the framing. Pushback and reordering indicate someone who wants to be treated as a collaborator on the task structure itself, not just the content.

## Synthesis rules

- **Triangulate.** No axis is concluded from one task. Each trait should be supported by at least two independent observations (e.g. explanation style from Task 1 + Task 3 + corpus analysis).
- **Weight behavior over statement.** Where a task result conflicts with something the person said about themselves, the task result wins, and note the discrepancy in the profile as a caution (e.g. "says they want brevity; recalls detailed formats better").
- **Report ambiguity as ambiguity.** If two tasks disagree, say so rather than picking one. A profile that says "situational on this axis" is more useful than a false certainty.
- Never store or output a diagnostic label or personality type. Store the operational directive only.
- **Hard constraint**: nothing observed here may be turned into an instruction to suppress honest disagreement, withhold criticism, or avoid flagging real problems. Tone is calibratable; honesty is not.

## Output

1. **Portable calibration-profile block** — plain markdown, no app-specific references, pastable into any LLM's custom instructions. Each line is an imperative directive, with the observation that produced it noted in parentheses so the user can audit it.
2. **Save into memory** — update `/preferences.md` and relevant `/topics/` files, following existing privacy and behavioral-guardrail rules.
3. **A short methods note** — which tasks produced which conclusions, and where the evidence was thin. This is what makes the profile falsifiable and re-runnable.

## Re-running

Re-run individual tasks rather than the whole battery. Task 4 (format recall) and Task 2 (error detection) are the most worth repeating, since they're the least susceptible to the person remembering their previous answer.
