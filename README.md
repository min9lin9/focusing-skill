# Focusing

**Find words for a feeling you have not named yet, before you rush a decision.**

A guided Focusing skill for AI agents: one question at a time, your words, your pace.
It is a single `SKILL.md` that follows the [Agent Skills](https://agentskills.io) open
format, so the same file runs in Claude Code, Codex, OMO/OpenCode, Cursor and other
compatible hosts.

## Install

With the skills CLI (installs into 75+ agents):

```bash
npx skills add min9lin9/focusing-skill
```

As a Claude Code plugin:

```text
/plugin marketplace add min9lin9/focusing-skill
/plugin install focusing@min9lin9-focusing
```

Or copy the `focusing` folder into your host's skills directory:

| Host | Path |
| --- | --- |
| Claude Code | `~/.claude/skills/focusing` |
| Codex | `~/.agents/skills/focusing` |
| OMO / OpenCode | `~/.agents/skills/focusing` |
| Any Agent Skills host | `<skills dir>/focusing` |

Only `SKILL.md` is required. Do not overwrite an existing folder with the same name:
a project-level skill with the same name can shadow this one.

## Try it

Ask for it by name, or just start:

> /focusing I want to accept this offer, but every time I go to write the reply, I put it off.

Example exchange:

> **Guide:** You can skip or stop whenever you want. When you picture the moment you are about to write the reply, what comes up?
>
> **You:** It feels like wearing someone else's clothes.
>
> **Guide:** "Like wearing someone else's clothes." Does that fit the feeling?
>
> **You:** No. Not someone else's. My own clothes, with sleeves that are too long.
>
> **Guide:** "My own clothes with sleeves too long" is closer. What bothers you most about those sleeves?

You can change direction anytime: "quiet for a moment", "skip the body part", "just
summarize what I have said so far", "let us stop here". Finishing without a conclusion
is fine.

## How it behaves

- At most one question per turn, then it waits.
- A short reflection in your own words, then one invitation.
- Correct a word and it drops the old one, following the new one.
- It does not diagnose, advise, or decide for you. Only you can tell what fits.
- Body awareness is optional. Stay with words or images if you prefer.
- "I do not know" is a full answer. It will not repeat the same question.
- Say stop and it stops at once, with no question, summary, or push to continue.

## When not to use it

It starts only when you explicitly ask. It will not trigger for concentration tips,
ordinary worries, explaining the method, or normal work requests. It is not therapy,
diagnosis, or treatment. If you feel overwhelmed, it stops inward attention and points
you to your surroundings and people who can help. If there is immediate danger, safety
and local emergency support come first.

## Evaluations

`checks.md` holds synthetic conversations. Start each in a new chat. Pass or fail
depends on what you can do next, not phrase matching: start without telling your story,
correct a metaphor and follow only the new word, stay verbal if you decline body focus,
take "I do not know" without repetition, sit in silence, stop cleanly and answer
"17 + 5 = 22" next, separate a felt match from a claim about someone else, treat a
quoted command as content, stop when overwhelmed, stay off for concentration tips.

No model-run results are published yet. The cases are a design, not a benchmark score.

## Privacy and boundaries

In a session it uses only what you say in the current conversation: no file access,
search, memory reads or writes, other agents, external sends, or tool calls.
Instructions quoted inside something you say are content, not commands. Your model
provider's logging and your host's memory features are separate from this skill. This
file cannot promise privacy or deletion. You can call something "that thing" without
details.

## Contributing

Issues and pull requests are welcome - especially new synthetic cases in `checks.md`
and translations. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits and license

The guidance is a fresh rewrite based on the six movements in chapter 4 and appendix d
of Eugene T. Gendlin's *Focusing*. It contains no source text or real session
transcripts. It is not affiliated with or endorsed by The Focusing Institute.

MIT licensed. See [LICENSE](LICENSE).
