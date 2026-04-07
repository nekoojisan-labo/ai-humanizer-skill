# ai-humanizer — Claude Code Skill

Transform AI-generated text into natural, human-sounding writing.

## Install

```bash
npx skills add nekoojisan-labo/ai-humanizer-skill
```

Or with the global flag (works across all projects):

```bash
npx skills add nekoojisan-labo/ai-humanizer-skill -g
```

## What It Does

The `ai-humanizer` skill teaches Claude to:

- Remove robotic AI phrases ("leverage", "delve into", "it is worth noting that...")
- Vary sentence rhythm and length for natural flow
- Match tone to context (casual, professional, Japanese, English)
- Preserve the original meaning while rewriting for human voice
- Supports both **English** and **Japanese** text

## Usage

Once installed, trigger the skill by saying:

- "Humanize this text"
- "Make this sound more human"
- "Rewrite this to avoid AI detection"
- "This sounds like AI — fix it"
- 「人間らしく書き直して」
- 「AI感を消して」

## Example

**Before:**
> In today's rapidly evolving digital landscape, it is important for businesses to leverage cutting-edge technologies to ensure seamless user experiences.

**After:**
> The tools have changed. The pressure hasn't. Businesses today are being asked to do more with less — and AI is one of the few levers that actually delivers.

## License

MIT
