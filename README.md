# Bringhurst Typography Skill for Claude Code

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) custom slash command that audits and applies Robert Bringhurst's *The Elements of Typographic Style* to CSS/HTML projects.

## What it does

Type `/bringhurst` in Claude Code and it will review your project's typography against 14 Bringhurst principles, flagging violations and suggesting concrete CSS fixes. It can also generate a complete typographic foundation for new projects.

**Principles covered:** measure (line length), leading, modular type scales, letterspacing, small caps, figure styles, hierarchy, paragraph spacing, vertical rhythm, margins, alignment, font selection, hanging punctuation, and orphan prevention.

## Install

Copy `bringhurst.md` into your Claude Code commands directory:

```bash
# User-scoped (available in all projects)
cp bringhurst.md ~/.claude/commands/bringhurst.md

# Project-scoped (available in one project)
cp bringhurst.md .claude/commands/bringhurst.md
```

Then type `/bringhurst` in any Claude Code session.

## Usage

**Review existing typography:**
```
/bringhurst
```
Claude will audit the current file or project and return violations, improvements, and what's already done well. Every suggestion includes copy-pasteable CSS.

**Apply to a new project:**
```
/bringhurst
> Apply Bringhurst to this project
```
Generates CSS custom properties for type scale, body text settings, heading styles, small caps utilities, letterspacing rules, vertical rhythm variables, and print styles.

## Example output

```
Violations:
- Line 42: heading uses font-weight: 700 at 32px. Bringhurst: reduce weight
  as size increases. Fix: font-weight: 400

Improvements:
- Abbreviations ("API", "CSS") should use small caps:
  .sc { font-variant-caps: all-small-caps; letter-spacing: 0.06em; }

Good:
- Modular type scale (Major Third) correctly applied
- Vertical rhythm uses baseline multiples throughout
```

## Background

Based on Robert Bringhurst's *The Elements of Typographic Style* (4th edition), widely considered the definitive reference on typography. The skill translates his print-first principles into actionable CSS for the web.

Built by [Kyle Boulay](https://github.com/kysebo) using Claude Code.
