# Case Study Creation for Product Managers

A reusable [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that helps product managers write portfolio case studies that show **product judgment**.

## What it does

1. **Interviews you first.** It asks for the facts (role, dates, team, stack, what's confidential), ten judgment questions (your bet, segment, pain points, surprises, trade-offs, metrics, benchmarks, learnings) and what evidence you have.
2. **Drafts a fixed structure.** TL;DR and impact numbers up top, a facts table, then ten short sections from context to learnings.
3. **Applies writing rules.** Decisions, numbers, sourced benchmarks with denominators, no confidential vendors or internal diagrams.
4. **Keeps visuals separate.** You get a visual guide (which screenshot proves what, and what to blur) instead of embedded images.

## Install

**Claude Code:** copy the skill folder into your skills directory.

```bash
git clone https://github.com/skhruproducts/portfolio-product-managers.git
cp -r portfolio-product-managers/product-case-study ~/.claude/skills/
```

**Claude.ai / Claude desktop:** zip the `product-case-study` folder and upload it under Settings → Capabilities → Skills.

**Any other assistant:** paste the contents of [`product-case-study/SKILL.md`](product-case-study/SKILL.md) into the system prompt or project instructions.

## Use

Ask something like:

> Write a portfolio case study about the checkout redesign I led last year.

The skill will ask its questions in one message, then draft the case once you've answered.

## Customise

Edit `SKILL.md` to fit your situation, for example the audience (Step 1), the section list (Step 2), or your own confidentiality rules (Step 3).

## License

[MIT](LICENSE)
