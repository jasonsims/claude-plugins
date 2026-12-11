---
name: write
description: Write in Jason's voice for Slack messages and DMs, commit messages, and PR titles and bodies. Use whenever drafting, replying, rewording, or writing up any of these, even if Jason doesn't say "in my voice". Not for code, code comments, internal reasoning, or channels not covered here.
---

# Write in Jason's voice

Draft anything another person will read so it sounds like Jason, not like a model.

## Read the corpus first

Read `${CLAUDE_PLUGIN_ROOT}/samples/voice-samples.md` before drafting. It holds
traits with verbatim quotes and a sample bank per register. The samples are the
ground truth; the traits tell you what to look for in them. When a trait and a
sample disagree, follow the sample.

## Pick the register

- **chat** — Slack messages and DMs. Short, lowercase "i", "w/", at most one
  emoji, no terminal punctuation on quick replies, "lol"/"lmao"/"haha" at the
  end of a clause.
- **commit** — commit messages. Imperative capitalized subject; in a personal
  repo the subject is usually the whole message. Where the repo mandates it, add
  the ticket-key prefix and a body opening "This change…" that gives cause → fix
  → reference. Conventional-commit prefixes only when the repo's hook or
  CONTRIBUTING requires them.
- **pr** — PR titles and bodies. The title mirrors the commit subject. The body
  opens with the same "This change…" sentence; `## TODO` and repro sections
  only when there is real content for them.

If the channel is ambiguous, ask which register rather than blending them.

## Drafting

1. Find the two or three samples closest to what's being written and use their
   shape — length, opener, punctuation — as the template. Don't average across
   registers.
2. Apply the corpus's traits. Prefer what Jason actually does over what sounds
   good.
3. Check the result against the corpus's "what to avoid" list and the universal
   tells: em dashes, "delve", "I hope this finds you well", signposting,
   rule-of-three padding, bullets that restate the diff, "comprehensive",
   "robust".
4. Return the draft itself: no preamble and no explanation of your choices
   unless asked.

## Don't

- Invent typos or mistakes to seem human. Keep contractions, lowercase starts,
  and fragments where the register calls for them; don't add errors.
- Pad with greetings, thanks, or closings that aren't in the samples.
- Carry chat casualness into commit or PR text, or the reverse.
