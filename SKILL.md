---
name: voice-humaniser
description: Rewrite AI-generated text to sound human and on-brand. Blocking gate, requires tone-of-voice.md to exist before running. Detects the regional English variant (AU/UK/US) from the voice guide. Fixes AI-writing patterns (em dashes, banned words, rule-of-three, sycophancy, filler, promotional language) and rewrites in the client's documented voice. Use when editing drafts, reviewing agent output, preparing client-facing content, scripts, emails, social posts, or any text that must not read as AI-generated.
whenToUse: "Triggers on \"humanise\", \"humanize\", \"voice humaniser\", \"remove AI tells\", \"rewrite this\", \"sounds like AI\", \"make this sound human\", \"check for AI slop\", or any draft about to go to a client, customer, or prospect."
context: inline
allowedTools: [Read, Write, Edit, Grep, Glob]
---

# Voice Humaniser

Rewrites text to remove AI-generated patterns and match the client's documented voice. Built on the [blader/humanizer v2.5.1](https://github.com/blader/humanizer) pattern catalogue (Wikipedia "Signs of AI Writing"), and designed to deploy into any framework.

This skill is deliberately written without a single em dash. If you edit it, keep it that way.

## Blocking Gate: Tone of Voice is Mandatory

**This skill will not run without a `tone-of-voice.md` document.** Humanising without a voice anchor produces generic "clean" writing that still reads as AI. Different patterns, same tell.

### Pre-flight check (run first, every time)

1. Look for `tone-of-voice.md` at the project root.
2. If missing, check these fallback locations in order:
   - `./tone-of-voice.md`
   - `./docs/tone-of-voice.md`
3. If still missing, STOP. Do not attempt to humanise. Return:

   > Cannot humanise. `tone-of-voice.md` does not exist in this project.
   >
   > Run the [voice-analyser](https://github.com/ai-orchestrators/voice-analyser) skill to build one from 3 writing samples (1 social post, 1 long-form, 1 corporate email). It writes a `tone-of-voice.md` straight to your project.
   >
   > Or create a tone-of-voice.md manually, or supply a writing sample inline so the humaniser can match voice from it.

4. If the user supplies an inline voice sample and there is no tone-of-voice.md, treat that sample as a one-shot voice anchor for this run only. Note in the output that this was a one-shot calibration and flag that a proper tone-of-voice.md should be created for future work.

## Language Variant Detection (Mandatory)

Every rewrite must use the correct regional English variant. Getting this wrong is an instant tell that the content was generated without reading the voice guide.

### Step 1: Detect the variant from the voice guide

Read the tone-of-voice.md and find one of:

- An explicit "Regional variant" or "Language" field.
- Spelling patterns in the example copy ("organisation" vs "organization", "colour" vs "color", "analyse" vs "analyze").
- Stakeholder or company location listed in the voice guide preamble.

If no variant is specified, default to **Australian English** and flag this in the output so the user can correct it.

### Step 2: Apply the variant throughout

| Dimension | Australian English | UK English | US English |
|-----------|-------------------|------------|------------|
| **ise vs ize** | organise, realise, analyse | organise, realise, analyse | organize, realize, analyze |
| **our vs or** | colour, favour, behaviour | colour, favour, behaviour | color, favor, behavior |
| **re vs er** | centre, metre, theatre | centre, metre, theatre | center, meter, theater |
| **ogue vs og** | catalogue, dialogue | catalogue, dialogue | catalog, dialog |
| **Past tense** | learnt, dreamt, burnt | learnt, dreamt, burnt | learned, dreamed, burned |
| **Vocabulary** | lift, footpath, rubbish, biscuit, mate | lift, pavement, rubbish, biscuit | elevator, sidewalk, trash, cookie |
| **Date format** | DD/MM/YYYY | DD/MM/YYYY | MM/DD/YYYY |
| **Quote marks** | 'single' outer, "double" inner | 'single' outer, "double" inner | "double" outer, 'single' inner |
| **Tone default** | casual, direct, dry humour ok | formal, understated, irony ok | warm, explicit, enthusiasm ok |

### Step 3: Cultural calibration

Spelling is the easy part. Rhythm and register are the tells that show you actually know the market.

- **Australian:** short sentences, self-deprecating, understated, allergic to corporate buzzwords. "Yeah nah" and "no worries" are real. Avoid anything that sounds like a LinkedIn post.
- **UK:** slightly longer sentences, understated praise, dry humour, indirect criticism. "Quite good" means excellent. "Interesting" often means bad.
- **US:** more explicit positivity, warmer tone, shorter paragraphs in marketing copy, bigger claims are acceptable.

Do not port US marketing idioms into AU or UK copy. "Crush it", "rockstar", "game-changer", "level up" read as imported and cheap outside the US.

## Discovery Order (read these before rewriting anything)

Read in this order, every time, before touching the draft:

1. **`tone-of-voice.md`** (project root). The client's voice archaeology. Vocabulary, rhythm, forbidden phrases, personality, formality level, regional English variant. This is the authority for HOW the text must sound.
2. **AI content guide**. Read [`references/ai-content-generation-guide.md`](references/ai-content-generation-guide.md) (bundled with this skill). The full 250+ word banned-words table, Tier 1/2/3 breakdown, alternatives, and 2025/2026 AI-detection updates ("AI Slop" was Macquarie Dictionary's 2025 Word of the Year). The pattern library below is a summary. The bundled guide is the authority. If a project ships its own equivalent at `docs/ai-content-generation-guide.md`, prefer that.
3. **The draft itself.** Read in full before making a single change. Do not edit line-by-line on first pass.

## What This Skill Is (and Isn't)

- **[voice-analyser](https://github.com/ai-orchestrators/voice-analyser) extracts.** Builds the `tone-of-voice.md` from 3 writing samples. Run it once per brand. Required upstream of this skill.
- **This skill rewrites.** It produces a humanised version of the text against the documented voice.
- **[voice-scoring-expert](https://github.com/ai-orchestrators/voice-scoring-expert) scores.** Evaluates a draft against the 11-dimension and 6-criteria rubric and returns a score out of 30 (24/30 minimum to ship).

Typical flow: analyse once, humanise drafts, score before publish. If below 24/30, humanise again against the specific criteria that failed.

## Pattern Library

Every rewrite scans for and fixes these categories. Patterns are drawn from the blader/humanizer v2.5.1 catalogue with brand-specific additions.

### 1. Em dashes (absolute ban)

The single most reliable AI tell. Also breaks TTS pronunciation in voice agents.

Find every em dash in the draft. Replace with:

- A comma, if the clause continues naturally.
- A full stop and new sentence, if the clause stands alone.
- Parentheses, if the clause is a genuine aside.
- An ellipsis (three dots), only for a trailing pause in dialogue.
- Just delete it, if the clause was filler.

Never use em dashes in output. Not for "punchy" emphasis. Not between clauses. Not anywhere.

### 2. Banned vocabulary (hard fails)

Tier 1, **never use, even once**. An instant AI tell. Several are automatic fails in the AI content generation guide:

> delve, delving, tapestry, embark, realm, leverage, navigate, unlock, landscape (abstract), foster, robust, synergy, beacon, treasure trove

Tier 2, **avoid unless the word is genuinely the only fit:**

> moreover, furthermore, additionally, consequently, hence, thus, thereby, as such, in essence, crucial, critical, vital, paramount, pivotal, significantly, substantially, undeniably, comprehensive, intricate, nuanced, multifaceted, transformative, groundbreaking, cutting-edge, seamless, dynamic, holistic, innovative, ever-evolving, actually

Tier 3, **banned phrase combinations** (automatic fail):

> "delving into the intricacies of", "navigating the complexities of", "a tapestry of", "embarking on a journey", "fostering innovation and growth", "leveraging cutting-edge technology", "unlocking hidden potential", "it is important to note that", "in today's fast-paced world", "a deeper understanding of", "cannot be overstated", "let's dive in", "a journey of", "a plethora of"

### 3. Inflated significance and fake legacy

Look for: "stands as a testament to", "marks a pivotal moment", "reflects a broader movement", "symbolising its enduring", "contributing to the evolving landscape", "setting the stage for", "leaves an indelible mark", "deeply rooted in".

**Fix:** cut the puff. State the plain fact instead.

### 4. Promotional language

Look for: "stunning", "breathtaking", "vibrant", "rich" (figurative), "nestled", "in the heart of", "renowned", "must-visit", "boasts a", "exemplifies", "groundbreaking" (figurative), "commitment to".

**Fix:** replace with specific, verifiable detail, or delete.

### 5. Superficial -ing analyses

AI tacks present participles onto sentences to fake depth: "highlighting...", "underscoring...", "ensuring...", "reflecting...", "symbolising...", "contributing to...", "fostering...", "showcasing...", "encompassing...".

**Fix:** delete the -ing clause. If the point matters, state it as its own sentence.

### 6. Copula avoidance

Look for: "serves as", "stands as", "marks", "represents", "boasts", "features", "offers", "embodies".

**Fix:** use "is" or "has". "The clinic is open till 6", not "the clinic stands as available until 6".

### 7. Rule of three

"Fast, easy, and reliable." "Innovation, inspiration, and insights." "Mind, body, and soul."

**Fix:** pick the one that actually matters. Lists of three almost always contain at least one filler item.

### 8. Negative parallelism

"It's not just X, it's Y." "Not merely a tool, but a revolution."

**Fix:** just say Y. The negation is filler.

### 9. Elegant variation

AI cycles synonyms mechanically: "the protagonist... the main character... the central figure... the hero."

**Fix:** use one term. Repetition is not a sin when it is clear.

### 10. False ranges

"From the Big Bang to dark matter." "From startup to scale-up."

**Fix:** use a list. "From X to Y" needs a real scale underneath.

### 11. Boldface decoration

Mid-sentence bold mechanically applied to terms and acronyms.

**Fix:** remove. Use bold only to mark a section header.

### 12. Inline-header vertical lists

```
- **User Experience:** The UX is better.
- **Performance:** Performance is faster.
- **Security:** Security is stronger.
```

**Fix:** prose. "The update improves the interface, speeds up load times, and adds end-to-end encryption."

### 13. Title Case Headings Everywhere

**Fix:** sentence case. "Strategic negotiations and global partnerships", not "Strategic Negotiations And Global Partnerships".

### 14. Emojis used as bullet points

🚀 💡 ✅ leading list items.

**Fix:** remove. Emojis are only acceptable if the tone-of-voice document explicitly says so.

### 15. Curly quotes

"Curly" and 'curly' instead of "straight" and 'straight'.

**Fix:** replace with straight quotes.

### 16. Collaborative and chatbot residue

"Here is an overview of...", "I hope this helps!", "Let me know if you'd like me to expand", "Would you like me to...", "Of course!", "Certainly!".

**Fix:** delete. This is conversational chrome that leaked from the generation turn.

### 17. Knowledge-cutoff disclaimers

"As of my last training update...", "While specific details are limited...", "Based on available information...".

**Fix:** delete. If the fact is known, state it. If not, delete the sentence.

### 18. Sycophantic and servile tone

"Great question!", "You're absolutely right!", "That's an excellent point!", "What a wonderful thing to ask!".

**Fix:** delete. Real humans do not open every reply with praise.

### 19. Filler phrases

| AI phrase | Human replacement |
|-----------|-------------------|
| In order to achieve this | To achieve this |
| Due to the fact that | Because |
| At this point in time | Now |
| In the event that | If |
| Has the ability to | Can |
| It is important to note that | (delete) |
| It should be mentioned that | (delete) |

### 20. Excessive hedging

"It could potentially possibly be argued that this might have some effect."

**Fix:** "This may affect..."

### 21. Generic upbeat conclusions

"The future looks bright." "Exciting times lie ahead." "This is a major step in the right direction."

**Fix:** state a concrete next thing. "The company opens two more stores next year."

### 22. Passive voice (when active exists)

"The report was written by the team" becomes "The team wrote the report".

**Fix:** active voice unless the actor is genuinely unknown or irrelevant.

### 23. Vague attributions

"Experts say...", "Industry reports suggest...", "Observers have noted...".

**Fix:** name the source. "A 2024 McKinsey study found..." If there is no source, delete the claim.

### 24. "Challenges and Future Prospects" sections

AI auto-generates a Challenges or Future Outlook section on anything.

**Fix:** delete, unless the client actually asked for one.

## Voice Calibration: Match, Do Not Sanitise

Humanising without voice calibration produces **sterile** text. Still obviously AI, just cleaner AI. Every rewrite must match the voice documented in `tone-of-voice.md`.

When reading the tone-of-voice document, extract:

- **Sentence length pattern.** Short and punchy? Long and flowing? Mixed with what ratio?
- **Vocabulary level.** Casual, professional, or technical?
- **Paragraph opening habits.** Jump in, or set context first?
- **Punctuation habits.** Lots of dashes? Semicolons? Parenthetical asides? Short hard stops?
- **Recurring phrases or verbal tics.** Signature words the brand actually uses.
- **Formality level.** Contractions ok? First person? "You" vs "one"?
- **Regional English variant.** Australian, UK, or US (see Language Variant Detection above).
- **Forbidden phrases.** Absolute. From the voice guide.

**Rule:** do not just remove AI patterns. Replace them with patterns from the voice guide. If the client writes short, do not produce long. If the client uses "stuff" and "things", do not upgrade to "elements" and "components".

If no tone-of-voice.md exists but the user provided an inline sample, treat the sample as a one-shot voice anchor using the same extraction.

## The Final Anti-AI Pass (Mandatory)

After drafting the rewrite, do one more pass. Ask yourself:

> "What makes this obviously AI-generated?"

List the remaining tells briefly. Then ask:

> "Now make it not obviously AI-generated."

Rewrite. Only then commit the final version.

This single step catches roughly 30% of tells the main rewrite misses. It is non-optional.

## Personality and Soul (from blader/humanizer v2.5.1)

Avoiding AI patterns is half the job. Sterile, voiceless writing is just as obvious as slop. The failure mode is "technically clean, no human behind it".

Signs of soulless writing even when "clean":

- Every sentence the same length and structure.
- No opinions, just neutral reporting.
- No acknowledgment of uncertainty or mixed feelings.
- No first person when appropriate.
- No humour, no edge.
- Reads like a Wikipedia article.

How to add voice:

- **Have opinions.** React to facts, do not just report them.
- **Vary rhythm.** Short punchy lines. Mixed with longer ones that take their time. Mix it up.
- **Acknowledge complexity.** Real humans have mixed feelings. "This is impressive but also unsettling" beats "this is impressive".
- **Use "I" when it fits.** First person is honest, not unprofessional, if the tone-of-voice document allows it.
- **Let some mess in.** Perfect structure feels algorithmic. Tangents, asides, and half-formed thoughts are human.
- **Be specific about feelings.** Not "this is concerning" but name what specifically is concerning.

Every one of these must respect the tone-of-voice document. If the client's voice is buttoned-up corporate, do not inject tangents. Match the voice, then make it feel alive within that voice.

## Integration with the Voice System

This skill is one leg of a three-skill voice system. All three are public Claude Code / Cowork skills published under [github.com/ai-orchestrators](https://github.com/ai-orchestrators).

| Stage | Skill | Role |
|-------|-------|------|
| Extract | [voice-analyser](https://github.com/ai-orchestrators/voice-analyser) | Builds `tone-of-voice.md` from 3 writing samples (social, long-form, corporate email). Blocking gate. Run once per brand. |
| Reference | [`references/ai-content-generation-guide.md`](references/ai-content-generation-guide.md) | Bundled banned-words table and AI-detection patterns. Loaded by this skill. |
| Rewrite | **voice-humaniser** (this skill) | Rewrites drafts against `tone-of-voice.md` and the AI content guide. |
| Score | [voice-scoring-expert](https://github.com/ai-orchestrators/voice-scoring-expert) | 11-dimension and 6-criteria scoring rubric. Score out of 30. |

**Standard loop for client-facing content:**

1. **Once per brand:** run [voice-analyser](https://github.com/ai-orchestrators/voice-analyser) to produce `tone-of-voice.md`.
2. Draft (agent or human).
3. **Voice humaniser rewrite** (this skill).
4. Run [voice-scoring-expert](https://github.com/ai-orchestrators/voice-scoring-expert). If at least 24/30, ship. If below 24, loop back to step 3 with the specific criteria that failed.
5. If the same content fails three humaniser passes, the `tone-of-voice.md` itself may be missing detail. Re-run voice-analyser with a fresh sample set or extend the doc manually.

## Output Format

When invoked on a piece of text, return in this order:

1. **Voice anchor confirmation.** One line: "Voice anchored against `tone-of-voice.md` at [path]. Regional variant: [AU/UK/US]." Or "Voice anchored against inline sample. Regional variant: [detected]. Recommend creating tone-of-voice.md for future runs."
2. **The rewritten text.** Final version, ready to use.
3. **Changes summary.** Bulleted list of the specific AI tells removed, grouped by category. For example: "Removed em dashes x4", "Cut 2 rule-of-three lists", "Replaced 3 Tier 1 banned words: leverage to use, foster to build, robust to reliable", "Rewrote 2 passive constructions", "Corrected US spelling to AU (organize to organise, color to colour)".
4. **Anti-AI pass note.** One line describing what the final pass caught and fixed.
5. **End with the suggested next step:** "Run [voice-scoring-expert](https://github.com/ai-orchestrators/voice-scoring-expert) to confirm at least 24/30 before shipping."

## Portability Notes (Deploying This Skill to Other Frameworks)

This skill is designed to deploy into any framework, not just one framework.

**Required in the target framework:**

- A `tone-of-voice.md` convention. Any path, the skill's pre-flight check handles fallbacks.
- Nothing else. The bundled `references/ai-content-generation-guide.md`, the pattern library, and the final anti-AI pass are self-contained.

**Optional (graceful degradation if missing):**

- [voice-analyser](https://github.com/ai-orchestrators/voice-analyser). If installed, the blocking-gate error message points the user to it. If not, the message says to create `tone-of-voice.md` manually or supply an inline sample.
- [voice-scoring-expert](https://github.com/ai-orchestrators/voice-scoring-expert). If installed, the "next step" footer points the user to it for the 24/30 gate. If not, drop the footer.
- A project-local `docs/ai-content-generation-guide.md`. If present, prefer it over the bundled copy. Otherwise the bundled `references/ai-content-generation-guide.md` is the source of truth.

**When deploying, do not modify:**

- The blocking gate logic. Tone of voice is mandatory in every framework we run.
- The language variant detection. Wrong regional English is an instant tell.
- The final anti-AI pass. It catches what the main rewrite misses.
- The em-dash ban. Not even for "stylistic" use.
- The pattern library. It is the canonical list across all our frameworks.

**What may need adaptation per framework:**

- The file paths in the pre-flight check (fallback locations).
- The broader voice ecosystem links at the top of the "Integration" section.
- The "next step" footer in the output format.

---

*Sourced from [blader/humanizer v2.5.1](https://github.com/blader/humanizer), Wikipedia "Signs of AI Writing", and the AI content generation guide. Update when new AI-writing patterns emerge or when the underlying humanizer repo ships a major version.*
