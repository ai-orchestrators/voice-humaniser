# voice-humaniser

A Claude Code / Claude Cowork skill that strips AI-writing tells from drafts and rewrites in your documented voice.

## Why this exists

AI-generated text has tells: em dashes, rule-of-three, sycophantic openers, "leverage / synergy / robust" stock vocabulary, paragraphs that read like LinkedIn corporate-speak. Once you see them, you can't unsee them. Your readers see them too.

This skill is a **blocking gate**. It refuses to run without a `tone-of-voice.md` in the project, because "humanise" without a target voice just produces different AI slop. Once a voice doc is present, the skill detects the regional English variant (AU / UK / US), strips the AI patterns, and rewrites in the documented voice.

Pairs with [voice-analyser](https://github.com/ai-orchestrators/voice-analyser), which builds the `tone-of-voice.md` from real writing samples.

## What it strips

- **Em dashes** (—). Replaced with full stops, commas, colons, or sentence splits.
- **Banned words** declared in the voice doc (default list: leverage, synergy, holistic, robust, navigate, tapestry, delve, unveil, treasure trove, multifaceted).
- **Rule-of-three padding** ("efficient, scalable, and reliable" when one would do).
- **Sycophantic openers** ("Great question!", "Here's what I see…", "Let me break this down…").
- **Promotional language** that doesn't match the voice doc's tone.
- **Filler phrases** that add no information.
- **Stock corporate cadence** that doesn't match how the brand actually writes.

## What it preserves

- Specific facts, numbers, names
- Domain terminology declared in the voice doc as required vocabulary
- Tone matrix variations per channel (a Slack message and a corporate email have different voices in the same brand)
- Reading level constraints (3rd grade default, with overrides for technical / B2B / legal contexts)

## Inputs and outputs

**Required input.** A `tone-of-voice.md` somewhere reachable. The skill accepts these locations in priority order:

1. `tone-of-voice.md` at project root
2. `docs/tone-of-voice.md`
3. `.claude/tone-of-voice.md`
4. Any path passed as an argument

**Output.** The rewritten draft in the same format as the input (markdown, plain text, HTML preserved). Plus a short diff explaining what changed and why, so you can spot-check before sending.

## Use cases

| Trigger | Outcome |
|---|---|
| About to send client-facing email or proposal | Strips AI tells, applies brand voice |
| Reviewing AI-drafted social post | Rewrites to match social-channel tone matrix |
| Editing long-form blog draft | Applies reading-level discipline + voice consistency |
| Preparing a script for video / podcast | Uses spoken-form variant from voice doc |
| Cross-checking agent output before approval | Catches anything that doesn't sound on-brand |

## Installation

### Claude Code (CLI)

User-level:

```bash
git clone https://github.com/ai-orchestrators/voice-humaniser.git ~/.claude/skills/voice-humaniser
```

Project-level:

```bash
git clone https://github.com/ai-orchestrators/voice-humaniser.git .claude/skills/voice-humaniser
```

### Claude Cowork (Desktop)

Drop the `voice-humaniser/` directory into `~/.claude/skills/`.

### Setup

Before first run, make sure a `tone-of-voice.md` exists. Build one with [voice-analyser](https://github.com/ai-orchestrators/voice-analyser) from 3 writing samples (one social post, one article, one corporate email).

### Verify

Paste any AI-drafted text and say "humanise this" or "remove AI tells". The skill should auto-trigger.

## Trigger phrases

- "humanise" / "humanize"
- "remove AI tells"
- "rewrite this"
- "sounds like AI"
- "make this sound human"
- "check for AI slop"
- "voice humaniser"

## License

MIT
