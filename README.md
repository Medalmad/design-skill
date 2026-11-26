# design-skill

A Claude skill that researches a DTC brand and produces a brand-specific email concept: brand audit, angle, subject lines, copy, rendered desktop and mobile design, and QA.

## Install
Copy this folder into your Claude Code skills directory (`~/.claude/skills/design-skill/`), or upload it as a skill. Optionally add a `references/` folder of email screenshots you admire (none are included).

## Use
Give Claude a brand URL, a goal and any verified offer, e.g.:

> Use the design-skill. Brand: [URL]. Goal: one premium, brand-specific email sample. Offer: [verified offer or none]. Research the site first, give 5 subject lines and 3 preview texts, then build and visually render desktop and mobile versions, inspect them and revise at least once. No invented discounts, reviews or claims.

Convert to Klaviyo-ready HTML only after the design is approved.
