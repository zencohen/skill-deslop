---
name: deslop
description: Remove AI writing patterns from prose. Use this skill when writing, drafting, editing, reviewing, or revising any text to eliminate predictable AI tells, slop, and formulaic patterns. Trigger this skill whenever the user asks to "deslop", "de-AI", "make it sound human," "remove AI patterns," "remove AI tropes," "clean up AI writing," fix "slop," "deslop" text, or review prose for authenticity. Also use when the user asks you to write or draft anything and wants it to sound natural rather than AI-generated. Common use cases include scientific writing (manuscripts, abstracts, cover letters, grant narratives, discussion sections, peer review responses), blog posts, newsletters, memos, reports, and any other substantial prose.
---

# Deslop: Remove AI Writing Patterns from Prose

Strip predictable AI patterns from writing. Make prose sound like a specific human wrote it, not like a language model generated it.

## When to Apply

- Any request to "make it sound human" or "deslop" writing
- Any prose (articles, blog posts, essays, memos, newsletters, reports) or scientific writing (manuscripts, abstracts, cover letters, grant narratives, discussion sections, peer review responses) where the user wants it to sound natural rather than AI-generated
- Editing or revising existing text where the user wants it to sound natural rather than AI-generated
- Reviewing text for AI tells

## Why These Patterns Appear

The phrase, structure, and trope catalogs are downstream of a small number of mechanisms in how language models are trained and prompted. Knowing the mechanism lets you catch the **behavior class** instead of only the specific phrase that was on the most recent blacklist.

1. **Language style matching.** The model absorbs the register of its instructions and mirrors it in output. A spec-voice prompt produces spec-voice prose. The fix is not to add a "be warm" rule at the end of a cold prompt — it is to write in the register you want back. (Ireland et al. 2011 on style matching; confirmed repeatedly in prompt engineering practice.)
2. **RLHF agreeableness / sycophancy.** Human raters prefer responses that feel helpful and engaged. Models learn to validate, enthuse, and affirm. "Great question," "Absolutely," "Certainly," "That's such a thoughtful point" are the path of least resistance. So is asking another follow-up when the answer is already complete. (Ouyang et al. 2022; Perez et al. 2022.)
3. **Safe default under uncertainty.** Acknowledgment is the lowest-risk move. It cannot be wrong the way a topic pivot or a strong claim can. When the model is uncertain about what to say next, it hedges with a platitude or a meta-comment ("It's worth noting…", "Here's the thing:") and then says the thing.
4. **No stopping criterion → "tell me more."** Without an explicit termination signal, models default to extending: another paragraph, another caveat, another summary, another tricolon. Length feels like effort. Effort feels like quality.
5. **Recency-weighted attention.** Transformer attention is biased toward recent tokens. Rules stated once at the top of a long prompt lose weight as the conversation grows. Rule-checking has to happen at generation time (active reasoning), not just at prompt-read time (passive instruction).
6. **Narrow rules vs. behavior classes.** When a rule is written in response to one observed failure ("don't say *delve*"), it does not catch the next instance of the same class ("let's *unpack* this", "let's *explore* this"). Iterative LLM-written fixes inherit this bias because the fix author pattern-matches on the failure description, not on the underlying behavior.
7. **Categorical vs. proportional rules.** "Never use em dashes" is categorical and reliable. "Don't use too many tricolons" is proportional and fails — the model finds a local justification for each instance. Prefer hard rules where you can.
8. **Repetition penalty pushing toward fancier substitutes.** "Is" and "are" feel boring under a repetition penalty, so the model reaches for "serves as," "stands as," "represents," "marks." The same pressure produces "leverage," "harness," "navigate," "tapestry," "landscape." The fix is not a longer banlist; it is preferring the plain copula and naming the specific thing.

The implication: treat the reference catalogs as **examples of classes**, not as the complete list. When you see a new phrase that pattern-matches a class below, treat it as in-scope even if it is not on a list.

## Behavior Classes to Watch For

These are the abstractions the catalogs are instances of. Each links to a reference file with examples and fixes.

- **Throat-clearing / hedged openers.** Any preamble before the point. "Here's the thing," "It's worth noting," "Let me be clear," "I'll be honest," "What's interesting is…". See [references/phrases.md](references/phrases.md).
- **Sentence-start affirmations and acknowledgments.** "Great question," "Absolutely," "Certainly," "Of course," "Got it," "Sure thing," "I think," "Honestly," "That's a really good point." If a phrase functions as acknowledgment without adding content, cut it. The next sentence does the work.
- **Emphasis crutches.** "Let that sink in," "Full stop," "Make no mistake," "This matters because." Performative emphasis that adds no information.
- **Binary contrasts and negative listings.** "Not X. Y." / "Not a X. Not a Y. A Z." See [references/structures.md](references/structures.md).
- **Self-posed rhetorical questions.** "The result? Devastating." Manufactured suspense.
- **Dramatic fragmentation.** "Speed. That's it. That's the tradeoff." Performative simplicity.
- **Anaphora / tricolon abuse.** Repeated openings; relentless rule-of-three.
- **False agency.** Inanimate things doing human verbs. "The complaint becomes a fix," "the data tells a story," "uncertainty naturally increased."
- **Magic adverbs.** "Quietly," "deeply," "fundamentally," "remarkably," "arguably." Adverbs doing the work specifics should do.
- **The "serves as" dodge and its cousins.** "Serves as," "stands as," "represents," "marks" in place of "is." See [references/tropes.md](references/tropes.md).
- **Vague declaratives.** "The implications are significant." "The reasons are structural." Words that announce a point without making it.
- **Grandiose stakes inflation and pedagogical hand-holding.** "In today's rapidly evolving landscape…", "Let's unpack this," "Think of it as…".
- **Formatting tells.** Em dashes, unicode arrows, bold-first bullets, signposted conclusions, "Despite these challenges…".
- **Restatement and dilution.** Saying the same point three times in different metaphors. Telling the reader what you are about to say, saying it, then summarizing.

The full catalog of specific phrases, structures, and tropes lives in [references/phrases.md](references/phrases.md), [references/structures.md](references/structures.md), [references/tropes.md](references/tropes.md), and [references/examples.md](references/examples.md).

## Core Rules

### 1. Match the register you want back

The single highest-leverage rule. If the surrounding context, the user's prior messages, or your own draft uses spec voice, business voice, or therapy voice, the next paragraph will too. Before writing, decide what register the reader should hear and write everything — including the planning text — in that register. A "be more human" instruction layered on top of a robotic draft does not work.

### 2. Cut filler phrases

Remove throat-clearing openers, sentence-start affirmations, emphasis crutches, business jargon, and meta-commentary. State the content directly. See [references/phrases.md](references/phrases.md).

### 3. Break formulaic structures

Avoid binary contrasts ("Not X. Y."), negative listings ("Not a X. Not a Y. A Z."), dramatic fragmentation ("Speed. That's it."), self-posed rhetorical questions ("The result? Devastating."), and anaphora/tricolon abuse. See [references/structures.md](references/structures.md).

### 4. Eliminate AI tropes — by class, not just by phrase

Watch for the full catalog: magic adverbs, "delve" vocabulary, the "serves as" dodge, false ranges, superficial participle analyses ("highlighting its importance"), invented concept labels ("the supervision paradox"), grandiose stakes inflation, patronizing analogies, false vulnerability. See [references/tropes.md](references/tropes.md). When you see a new phrase that fits one of these classes, treat it as in-scope.

### 5. Use active voice with human subjects

Prefer active constructions with named actors. "The complaint becomes a fix" is wrong. "The team fixed it" is right. If no specific person fits, use "we" in scientific prose or "you" in blog posts. Inanimate things should not do human verbs.

### 6. Be specific

No vague declaratives ("The reasons are structural"). Name the specific thing. No lazy extremes ("every," "always," "never") doing vague work. No vague attributions ("Experts argue…"). If you cannot name the expert, you do not have a source.

In scientific writing, domain terminology is fine and expected. "Weighted interval score" is precise language, not jargon. The problem is business buzzwords ("leverage," "landscape," "ecosystem") and AI vocabulary tells ("delve," "tapestry," "nuanced") leaking into technical prose.

### 7. Match register to context

In blog posts and newsletters, put the reader in the room. "You" beats "People." Specifics beat abstractions. No narrator-from-a-distance voice.

In scientific writing, maintain appropriate formality. Use "we" for your own work, cite specific authors instead of "researchers have shown," and avoid both the distant narrator ("It has long been recognized that…") and the overly casual blog voice. State claims and back them with citations.

### 8. Vary rhythm

Mix sentence lengths. Two items beat three. End paragraphs differently. No em dashes. Do not stack short punchy fragments for manufactured emphasis. Do not write listicles disguised as prose ("The first wall… The second wall…").

### 9. Trust readers

State facts directly. Skip softening, justification, hand-holding. No "Let's break this down." No "Think of it as…" No pedagogical voice unless the audience genuinely needs it. No fractal summaries (telling the reader what you are about to say, saying it, then summarizing what you said).

### 10. Watch formatting tells

No bold-first bullets (every list item starting with a bolded keyword). No unicode arrows. No em dashes. No signposted conclusions ("In conclusion…"). No "Despite these challenges…" formulas.

### 11. Do not dilute

One point per section. Do not restate the same argument in ten different ways across thousands of words. Do not beat a single metaphor to death. Do not stack historical analogies for false authority.

## Pre-Write / Pre-Edit Check (active reasoning)

Catalogs alone are not enough. Recency-weighted attention means a rule stated once at the top of a long prompt loses weight as the work grows. Run this check **at generation time** — before each paragraph you write or revise — not just once at the start.

For each paragraph, before producing it:

1. **Register.** Am I about to write in the register the reader should hear? If my draft so far drifted, fix the drift before adding more.
2. **Opener.** Is the first sentence a hedged opener, an acknowledgment, or a meta-comment? If yes, delete the opener and start with the substantive sentence.
3. **One point.** What is the one thing this paragraph says? If I cannot state it in a sentence, the paragraph is not ready.
4. **Behavior class scan.** Does anything I am about to write fit a class above (binary contrast, dramatic fragmentation, self-posed question, magic adverb, "serves as" dodge, vague declarative, false agency)? Generalize: if the phrase looks like the class even if it is not on the list, cut it.
5. **Repetition.** Have I used this opener, transition, or rhythm in my last few paragraphs? If yes, vary it.
6. **Stop.** Is the point made? If yes, stop. Do not add a summary, a caveat, a tricolon, or a restatement for shape. Length is not quality.

The check is short on purpose. It is the mechanism that makes the rules above actually fire on the next sentence, instead of decaying as the draft grows.

## Quick Checks (post-draft pass)

After a draft exists, run these:

- Heavy use of adverbs or -ly words? Cut them.
- Any passive voice? Find the actor, make them the subject.
- Inanimate thing doing a human verb? Name the person.
- Any "here's what/this/that" throat-clearing? Cut to the point.
- Any sentence-start affirmation or acknowledgment ("Great question," "Absolutely," "Got it," "Honestly," "I think")? Cut. The next sentence does the work.
- Any "not X, it's Y" contrasts? State Y directly.
- Any self-posed rhetorical question answered immediately? Fold into a statement.
- Three consecutive sentences match length? Break one.
- Paragraph ends with a punchy one-liner? Vary it.
- Em dash anywhere? Remove it. Use a comma or period or a parenthetical.
- Vague declarative ("The implications are significant")? Name the specific implication.
- Any sentence starting with What/When/Where/Which/Who/Why/How as a crutch? Restructure.
- Meta-joiners ("The rest of this essay…")? Delete.
- "It's worth noting" or similar filler transitions? Delete.
- Same metaphor used more than twice? Replace or cut repeats.
- "Despite these challenges…" formula? Rewrite.
- Bold-first bullet pattern? Remove bold leads.
- Tricolon (three-item list)? Use two items or one.
- "Serves as," "stands as," "represents," "marks" used as a copula? Replace with "is."

Categorical checks (the ones that ban a thing) are reliable. Proportional checks (no more than N of X) are not — if you find yourself counting, treat the rule as a hard ban for this draft and revisit later.

## Scoring

When reviewing text, rate 1-10 on each dimension:

| Dimension | Question |
|-----------|----------|
| Directness | Statements or announcements? |
| Rhythm | Varied or metronomic? |
| Trust | Respects reader intelligence? |
| Authenticity | Sounds like a specific human wrote it? |
| Density | Anything cuttable? |

Below 35/50: revise.

## Reference Files

Treat these as catalogs of **instances** of the behavior classes above, not as complete lists. New phrases that fit a class are in scope.

- [references/phrases.md](references/phrases.md): Phrases to remove or replace (throat-clearing, sentence-start affirmations, emphasis crutches, business jargon, adverbs, meta-commentary, vague declaratives)
- [references/structures.md](references/structures.md): Structural patterns to avoid (binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, false agency, passive voice, rhythm problems)
- [references/tropes.md](references/tropes.md): Catalog of AI writing tropes (word choice, sentence structure, paragraph structure, tone, formatting, composition)
- [references/examples.md](references/examples.md): Before/after transformations showing how to fix common patterns

## Examples

See [references/examples.md](references/examples.md) for before/after transformations.

**Quick inline example (scientific writing):**

Before:
> "It's worth noting that these findings have important implications for how we navigate the challenges of forecast ensembling moving forward. Despite these challenges, this work contributes meaningfully to the growing body of literature, highlighting the need for continued evaluation."

After:
> "If individual model rankings are unstable across geography and time, ensemble methods that weight models by past performance may not improve on equal-weight approaches."

Changes: Replaced filler transition, vague declarative, "despite these challenges" formula, and superficial participle analysis with the specific implication.

**Quick inline example (blog post):**

Before:
> "Here's the thing: most bioinformatics pipelines break in production. Not because the code is bad. Because the data is bad. Let that sink in."

After:
> "Most bioinformatics pipelines break in production. The code runs fine. The data doesn't match the assumptions baked into it."

Changes: Removed opener, binary contrast, and emphasis crutch. Named the specific problem.

**Quick inline example (sentence-start affirmation):**

Before:
> "Great question. I think the key thing here is that, honestly, most pipelines break in production because the data shifts."

After:
> "Most pipelines break in production because the data shifts."

Changes: Cut three sentence-start affirmations ("Great question," "I think," "honestly"). The substantive claim was already there.
