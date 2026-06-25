# unslop

`unslop` is a Codex skill for removing AI-sounding writing.

It is not a generic "humanizer." It treats style as judgment: posture, density, rhythm, risk, refusal, and evidence. It diagnoses generic phrasing, inflated claims, over-polished structure, and empty marketing language, then rewrites the text into something clearer without inventing facts.

## What it is good for

- README intros that sound like product boilerplate
- Launch posts that feel generated
- Blog paragraphs with too much balance and not enough judgment
- Social posts that read like ads
- Emails and comments that need to sound direct but not rude
- Style analysis when a piece feels flat but the reason is not obvious

## Install

Copy the skill into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/unslop ~/.codex/skills/
```

Then ask Codex something like:

```text
Use unslop on this README intro.
```

or:

```text
This sounds too AI. Make it more natural and sharper.
```

## Structure

```text
unslop/
  skills/
    unslop/
      SKILL.md
      references/
        slop-patterns.md
        rewrite-modes.md
      agents/
        openai.yaml
  examples/
    readme_before.md
    readme_after.md
    social_before.md
    social_after.md
```

## Principle

The skill should not fake humanity by adding invented personal details. If the source text lacks facts, it should say what is missing instead of hallucinating specificity.

Good style is not more casual. Good style makes selection visible: what matters, what does not, what is rough, what is limited, and what the text refuses to claim.
