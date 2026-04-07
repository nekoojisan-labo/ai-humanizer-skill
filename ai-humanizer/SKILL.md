---
name: ai-humanizer
description: Rewrites AI-generated text to sound natural and human. Removes robotic patterns, vary sentence rhythm, adds personality and nuance. Supports English and Japanese. Use when the user says "humanize this", "make this sound human", "rewrite to avoid AI detection", or pastes AI-generated text that feels stiff or formulaic.
---

# AI Humanizer

Transform AI-generated text into natural, human-sounding writing — without losing the original meaning.

## When to Activate

- User says "humanize this", "make it sound more human", or "rewrite this"
- User pastes text that feels stiff, formulaic, or robotic
- User says "this sounds like AI" or "avoid AI detection"
- User wants to improve tone, voice, or naturalness of writing
- User is writing emails, blog posts, social media, or documents that need a human touch
- Japanese: ユーザーが「人間らしく書き直して」「AI感を消して」「自然にして」と言ったとき

---

## Humanization Principles

### 1. Break Robotic Sentence Structure

AI writing tends to be consistently medium-length and uniformly structured.

**Robotic patterns to eliminate:**
- Every sentence starts with a subject + verb
- All sentences are roughly the same length
- Excessive parallel structure ("First... Second... Third...")
- Over-reliance on transition words ("Furthermore", "In conclusion", "Additionally")
- Starting every paragraph with a topic sentence

**Fix by:**
- Mixing short punchy sentences with longer flowing ones
- Starting sentences with conjunctions occasionally ("But that's the thing." / "And yet...")
- Using fragments intentionally for emphasis ("Simple. Effective. Human.")
- Varying paragraph length (one-liners next to dense paragraphs)

### 2. Remove Telltale AI Phrases

Replace overused AI vocabulary:

| AI Phrase | Human Alternative |
|-----------|-------------------|
| "It's worth noting that..." | Drop it, just say it |
| "In today's world..." | Cut entirely or rephrase |
| "Leveraging..." | using / with / through |
| "Delve into" | explore / look at / dig into |
| "Ensure" (overused) | make sure / check / verify |
| "Utilize" | use |
| "In conclusion..." | Drop or use a natural closer |
| "It is important to..." | Just state the importance |
| "A plethora of..." | many / lots of / a range of |
| "Multifaceted" | complex / layered / tricky |
| "Comprehensive" | full / complete / thorough |
| "Seamlessly" | smoothly / without hassle |
| "State-of-the-art" | latest / modern / cutting-edge |

**Japanese AI phrases to replace:**

| AI的表現 | 自然な表現 |
|---------|----------|
| 「〜することが重要です」 | 「〜が大事」「〜してほしい」 |
| 「〜を活用することで」 | 「〜を使えば」「〜があると」 |
| 「〜という観点から」 | 「〜の面では」「〜から見ると」 |
| 「包括的に」 | 「全体的に」「まとめると」 |
| 「シームレスに」 | 「スムーズに」「自然に」 |
| 「本稿では」 | 「この記事では」「ここでは」 |
| 「以上のことから」 | 「だから」「そのため」 |

### 3. Add Human Imperfection and Personality

Real humans:
- Acknowledge uncertainty ("I think", "probably", "might be wrong here")
- Use contractions ("don't", "it's", "they're") — unless formal context
- Reference specific examples over abstract generalities
- Have opinions ("Honestly, this approach is better because...")
- Ask rhetorical questions ("But here's the thing — why does it matter?")
- Occasionally repeat or self-correct ("Well, not exactly — let me rephrase that")

### 4. Adjust Tone to Context

Always match the target register:

| Context | Tone Target |
|---------|-------------|
| Email to colleague | Warm, direct, casual-professional |
| Blog post | Conversational, opinionated, engaging |
| LinkedIn post | Professional but approachable |
| Social media (X/Instagram) | Punchy, personal, maybe humorous |
| Academic/report | Precise, but still clear — not robotic |
| Japanese business email | 丁寧語 with natural rhythm |
| Japanese SNS | カジュアル、体言止め多用も可 |

### 5. Preserve Original Meaning

Do not:
- Change factual claims or data
- Add information not in the original
- Remove key points
- Change the author's position/opinion

Do:
- Restructure sentences for flow
- Swap vocabulary for naturalness
- Adjust rhythm and pacing
- Add connective tissue that humans use ("Right?", "Here's why.", "Think about it.")

---

## Rewriting Process

When humanizing text, follow these steps:

1. **Read the full text first** — understand intent, audience, and key points
2. **Identify the AI tells** — flag robotic phrases, uniform sentence length, filler transitions
3. **Determine the target tone** — ask the user if unclear
4. **Rewrite section by section** — don't just find-replace words
5. **Read aloud mentally** — if it sounds stiff when read aloud, revise again
6. **Check meaning preservation** — verify no facts were altered

---

## Output Format

Always output:
1. The humanized text (full rewrite, ready to use)
2. A brief note on what was changed (2-4 bullet points max)

If the text is very long (>500 words), ask the user if they want it all at once or section by section.

---

## Examples

### Example 1 — English Blog (Before / After)

**Before (AI-generated):**
> In today's rapidly evolving digital landscape, it is important for businesses to leverage cutting-edge technologies to ensure seamless user experiences. Utilizing AI-powered tools can provide a plethora of benefits, including enhanced efficiency and comprehensive data insights.

**After (Humanized):**
> The tools have changed. The pressure hasn't.
>
> Businesses today are being asked to do more with less — and AI is one of the few levers that actually delivers. Not because it's magic, but because it handles the boring stuff fast, which frees up humans to do what they're actually good at.

---

### Example 2 — Japanese SNS Post (Before / After)

**Before:**
> 現代のビジネス環境において、AIを活用することは競争優位性を確保するために重要な要素となっています。本稿では、AIツールの効果的な導入方法について包括的に解説します。

**After:**
> AIって、もう「使うかどうか」じゃなくて「どう使うか」の話になってきてますよね。
>
> 導入が難しそうに見えて、実は最初の一歩がいちばんハードルが高い。そこさえ超えれば、思ったより自然に馴染みます。

---

### Example 3 — Professional Email

**Before:**
> I am writing to inform you that the project has been completed successfully. The deliverables have been finalized and are ready for your review. Please do not hesitate to reach out if you have any questions or concerns.

**After:**
> Quick update — the project is done! Everything's been wrapped up and is ready for you to take a look whenever you get a chance.
>
> Let me know if anything looks off or if you want to hop on a call to walk through it.

---

## Related Skills

- `article-writing` — Write original articles from scratch
- `x-post-optimizer` — Optimize posts for X/Twitter engagement
- `web-design-consultant` — UX copy and content strategy
- `content-engine` — Generate platform-native content
