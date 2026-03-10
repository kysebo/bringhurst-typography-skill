# Bringhurst Typography Review

Review the current file or project's CSS/HTML typography against Robert Bringhurst's *The Elements of Typographic Style*. Apply these principles as a typographic audit and suggest specific fixes.

## Principles to Check

### 1. Measure (Line Length)
- Ideal: 66 characters per line. Acceptable: 45–75.
- Use `max-width` in `em` or `ch` units, not fixed pixels. `33em` or `66ch` maintains measure across font size changes.
- Multi-column: 40–50 characters per line.

### 2. Leading (Line-Height)
- Always use unitless values (e.g., `1.4`, not `21px`). They inherit proportionally.
- Sans-serif needs more leading than serif.
- Longer lines need more leading.
- Headings need less leading (~1.1).
- General range: 1.2–1.5 for body text.

### 3. Modular Type Scale
- Every font size must belong to a named ratio scale. No arbitrary sizes.
- Common scales (pick one per project):
  - Major Second (1.125): subtle, compact UI
  - Minor Third (1.2): moderate, comfortable
  - Major Third (1.25): clear hierarchy, good for documents
  - Perfect Fourth (1.333): strong, classic
  - Golden Section (1.618): dramatic
- Define sizes as CSS custom properties from a single base.

### 4. Letterspacing
- **NEVER letterspace lowercase text.** ("A man who would letterspace lower case would steal sheep." —Goudy)
- **ALWAYS letterspace uppercase and small caps** at 5–10% of type size (`letter-spacing: 0.05em` to `0.1em`).
- **ALWAYS letterspace long strings of digits.**
- Tighten letter-spacing slightly at large display sizes (`-0.01em` to `-0.02em`).

### 5. Small Caps
- Use for abbreviations and acronyms in running text: API, CSS, CEO, YC, UI, UX, ORM, etc.
- Use `font-variant-caps: all-small-caps` with `letter-spacing: 0.05em`.
- **Never fake small caps** by shrinking full capitals with font-size.
- The font must have true small cap glyphs (EB Garamond, Alegreya, Source Serif Pro do; most system fonts do not).

### 6. Figures (Numbers)
- **Oldstyle figures** (`font-variant-numeric: oldstyle-nums`) in all running text. They blend with lowercase.
- **Lining figures** (`font-variant-numeric: lining-nums tabular-nums`) in tables, dates in headers, and all-caps contexts.
- The font must contain oldstyle figure glyphs.

### 7. Hierarchy
- **Reduce weight as size increases.** Large headings should be lighter, not bolder.
- Create hierarchy through size contrast from the modular scale, not by making everything bold.
- Use italic, weight, and size as three independent axes of contrast.

### 8. Paragraph Spacing
- Either indent subsequent paragraphs OR add vertical space between them. **Never both.**
- First paragraph of a section: flush left, no indent.
- If using vertical spacing, set it to one baseline unit (equal to body line-height).
- Bringhurst prefers indentation. Web convention prefers spacing. Both are valid.

### 9. Vertical Rhythm
- Define a baseline unit (body line-height value).
- All vertical spacing (margins, padding, gaps) should be multiples of this unit.
- After headings, blockquotes, and other interruptions, text must return "precisely on beat and in phase."

### 10. Margins and Proportions
- Generous margins signal quality. "Perhaps fifty per cent of the character of a printed page lies in its margins."
- Classical proportion: inner : top : outer : bottom = 2 : 3 : 4 : 6.
- Text column should be taller than wide.

### 11. Alignment and Color
- Prefer ragged right (`text-align: left`) on web. Justified text without hyphenation creates rivers.
- If justifying, always enable `hyphens: auto`.
- Sans-serif and monospace "look best when set ragged no matter what the length."
- Even typographic "color" (density/texture) is the goal. No dark clumps, no light holes.

### 12. Font Selection
- For body text: low contrast, open counters, good character set, proper OpenType features.
- For screen: slab serifs or clean sans-serifs work best. Or high-quality serifs designed for screen (EB Garamond, Literata, Source Serif Pro).
- When pairing serif + sans: match the inner structure (geometric with geometric, humanist with humanist).
- Choose a typeface with a large family and stick with it.

### 13. Hanging Punctuation
- Opening quotation marks and hyphens should sit outside the text margin.
- Use `hanging-punctuation: first last` (Safari) or `text-indent: -0.4em` as fallback.

### 14. Additional Rules
- Never alter letterform widths (`transform: scaleX()`, `font-stretch` hacks).
- Use `text-wrap: pretty` to prevent orphans. Use `text-wrap: balance` on headings.
- `widows: 2; orphans: 2` for print contexts.
- One space after periods (HTML handles this automatically).

## Output Format

When reviewing, organize findings as:

**Violations** (things that break Bringhurst rules):
- What the issue is, where it is, and the specific fix

**Improvements** (things that could be better):
- Suggested enhancement with CSS

**Good** (things already done well):
- Acknowledge what follows the principles

Provide concrete CSS. Do not be vague. Every suggestion should be copy-pasteable.

## Applying to a New Project

When asked to "apply Bringhurst" or "set up typography" for a project, generate a base CSS file with:
1. CSS custom properties for the type scale (choose ratio based on context)
2. Body text settings (font, size, line-height, oldstyle figures, hanging punctuation)
3. Heading styles (lighter weight at larger sizes, tighter leading, balanced wrapping)
4. Small caps utility class
5. Letterspacing rules for uppercase
6. Vertical rhythm variables
7. Print styles if applicable
