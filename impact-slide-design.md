---
name: impact-slide-design
description: Use this skill when creating slides for keynote-style talks, conference presentations, or any deck where the speaker is the primary act and slides are anchors rather than scripts. Triggers include "build me slides for a talk", "design a deck", "create slides for my presentation", or any request where the user wants slides that feel intentional rather than templated. Do NOT use this for training materials, reference documents, or decks intended to be read without a speaker.
---

# Impact-Optimized Slide Design

A complete approach to slide decks where the speaker carries the words and the deck anchors the moments.

## When this approach applies

This works for talks where a human is on stage explaining something. The deck supports them. It does not replace them.

Use this approach when:
- The user is preparing a keynote, conference talk, or presentation
- The deck is for 20+ minute talks
- The speaker will be present when the deck is shown
- Impact matters more than completeness

Do NOT use this approach for:
- Training material or reference documentation
- Decks meant to be read without a speaker
- Internal status updates or dashboards
- Sales decks where the slide carries the pitch alone

If unsure which applies, ask: "Will someone be present to talk through these slides, or do the slides need to stand alone?" Their answer decides the approach.

## The five principles

**1. One idea per slide.** If there are two ideas, that's two slides. The audience can hold one thing at a time. Adding a second idea doesn't reinforce the first — it competes with it.

**2. The speaker carries the words. The slide is the anchor.** If the audience can read the slide and stop listening, the slide is doing too much. Slides exist to anchor what the speaker is saying, not to repeat it.

**3. Whitespace is the design.** Most slides should feel sparse. If you find yourself filling space, you're overthinking. The negative space is what makes the type land.

**4. Statement over content.** Default to statement slides — a single sentence, large, centered, held in silence for a moment. Use content slides (diagrams, comparisons) only when the visual genuinely does work words can't.

**5. Demos are placeholders, not content.** When the speaker is going to run a live demo or show something on a different screen, the slide is just a label so people know what's about to happen. Don't compete with the demo by adding content to the slide.

## What NOT to do

These are the AI-slide tells that this approach avoids:

- **Bullet lists.** Never. If something feels like it wants to be bullets, it's two slides.
- **Title + body + conclusion on one slide.** Pick one.
- **Headers with accent lines underneath.** Looks like a template.
- **Decorative bars, ribbons, footers, headers.** Strip everything that isn't load-bearing.
- **Stock icons next to bullet points.** Never.
- **Multiple typefaces.** One typeface, multiple weights.
- **More than three colors.** One background, one text color, one accent.
- **Gradients, shadows, 3D effects.** Flat design only.
- **Logos on every slide.** The audience knows where they are.
- **Page numbers in the visible deck.** Speaker notes can have them.
- **Filling all available space.** Resist the urge.
- **Reading the slide aloud.** If the speaker reads the slide, the slide had too much.

## The design system

These specs are the defaults. Adjust palette and font for the talk's character, but keep the structural discipline.

### Palette

Use exactly four colors. Never more.

```
Dark background:   #0D1421  (deep midnight navy — almost black, slight blue undertone)
Light background:  #FAFAF7  (warm white — NEVER pure #FFFFFF, which feels clinical)
Accent:            #F4A340  (warm amber — works for emphasis, indicators, highlights)
Muted gray:        #6B7280  (for captions, subtitles, secondary text)
```

Plus utility colors:
```
Text on dark:      #FAFAF7  (warm white)
Text on light:     #1A1A1A  (near-black, not pure black)
Border subtle:     #E5E7EB  (for box outlines in diagrams)
```

Pick a different accent if the talk's character demands it (deep teal, coral, etc) — but stick to ONE accent. Two accents look like brand bingo.

### Typography

One typeface throughout. Use weight and size to create hierarchy.

Recommended: **Segoe UI** (works on Windows, falls back gracefully). Alternatives: Inter, Helvetica Neue, Calibri.

Size hierarchy with big jumps. No middle sizes:

```
Big number (Vjeko's "24 min"):           180pt
Punchline statement (single line):       80-96pt
Closing line (multi-line allowed):       48-60pt
Multi-line statement:                    48-64pt
Role title / section header:             60-72pt
Section subtitle:                        24-32pt
Caption / italic supporting:             18-22pt
Eyebrow / tiny label (STORY 1/3):        12-14pt with charSpacing
```

**Italic** for captions and supporting text. **Bold** for the main statement. Never both at once on the same text.

For eyebrow text (small labels above titles): use `charSpacing` of 4-8 to make tiny text feel deliberate rather than cramped.

### Layout

- 16:9 widescreen (`LAYOUT_WIDE` = 13.333" × 7.5")
- Generous margins (0.5"-1" from edges)
- Center alignment for statement slides
- Left/grid alignment for diagrams
- Statements live in the vertical middle of the slide, not the top
- The slide's most important element should be visually centered, not crammed at the top

## Slide archetypes

These are the patterns. Most slides in a talk will be one of these.

### 1. Dark statement slide
**Use for:** punchlines, emotional beats, pivots, the closing line, "honesty moments" where the speaker admits uncertainty.

**Visual:** dark background, single sentence in warm white, centered. Optional subtitle in muted light gray below.

**Examples from real decks:**
- "We don't know where this is going."
- "You're vibe coding."
- "Lean forward."
- "Monday morning."
- "You're not going away, but your work is changing."

### 2. Light statement slide
**Use for:** declarative content statements, framework lines that aren't emotional pivots.

**Visual:** warm white background, dark statement text, optional muted subtitle.

**Examples:**
- "No best practices yet."
- "Start at the shallow end."

### 3. Big number slide
**Use for:** any slide where a number is the point.

**Visual:** light background, the number itself at ~180pt (it's the slide), a subtitle below in normal size, and small attribution at the bottom.

**Optional:** a small eyebrow indicator in the top corner (like "STORY 1 / 3") for sequenced numbers — it builds anticipation without being loud.

### 4. Demo placeholder
**Use for:** moments when the speaker is going to run a live demo or show something elsewhere.

**Visual:** light background, small amber "LIVE DEMO" eyebrow text, the demo's name in medium-large type, optional hint subtitle.

### 5. Diagram slide
**Use for:** when the visual genuinely does work that words can't (assembly, comparison, escalation, flow).

**Discipline:** the diagram should be specific to the talk's metaphor. A generic "process flow" diagram says nothing. A diagram that visualizes the talk's actual claim (e.g., "components feeding into THE MACHINE") does real work.

**Pattern:** title at top, diagram in the center, single-sentence takeaway at the bottom in muted gray.

### 6. Transition slide
**Use for:** the moments when the talk shifts scale, audience, or frame.

**The rule:** transition slides should *embody* the shift, not *announce* it. "Monday morning." after a slide about organizational adoption does the work. "Now let's talk about what you can do Monday morning" explains the work, which is worse.

Two words is often enough. Three is usually too many.

## The two opposing modes

The deck alternates between two visual modes. Memorize the alternation:

- **Dark = pause, reflect, punchline, pivot.** Used sparingly.
- **Light = content, diagrams, lists, demos.** Used most of the time.

When the screen goes dark mid-talk, it's a signal. The audience reads it as "stop, the speaker is saying something that matters now." If every slide is dark, the signal stops working. Use dark slides for moments where you want the audience to hold still.

A good talk has 5-8 dark slides max in a 90-minute deck. They earn their place.

## Helpers (pptxgenjs)

Build with reusable helper functions. The four most useful:

```javascript
// Dark statement slide
function darkStatement(slide, text, opts = {}) {
  slide.background = { color: "0D1421" };
  const size = opts.fontSize || 56;
  slide.addText(toLines(text), {
    x: 0.5, y: H / 2 - 1.8, w: W - 1, h: 3.6,
    fontSize: size, fontFace: "Segoe UI", color: "FAFAF7",
    bold: true, align: "center", valign: "middle", margin: 0,
  });
  if (opts.subtitle) {
    slide.addText(toLines(opts.subtitle), {
      x: 1, y: H / 2 + 1.4, w: W - 2, h: 1.2,
      fontSize: 20, fontFace: "Segoe UI", color: "9CA3AF",
      align: "center", italic: true,
    });
  }
}

// Big number slide
function bigNumber(slide, mainNumber, secondary, attribution, eyebrow) {
  slide.background = { color: "FAFAF7" };
  if (eyebrow) {
    slide.addText(eyebrow, {
      x: W - 3.5, y: 0.5, w: 3.0, h: 0.4,
      fontSize: 12, fontFace: "Segoe UI", color: "F4A340",
      bold: true, charSpacing: 6, align: "right",
    });
  }
  slide.addText(mainNumber, {
    x: 0.5, y: 2.0, w: W - 1, h: 2.5,
    fontSize: 180, fontFace: "Segoe UI", color: "1A1A1A",
    bold: true, align: "center", valign: "middle",
  });
  // ...secondary and attribution
}

// Demo placeholder
function demoPlaceholder(slide, label, hint) {
  slide.background = { color: "FAFAF7" };
  slide.addText("LIVE DEMO", {
    x: 1, y: 2.8, w: W - 2, h: 0.5,
    fontSize: 16, fontFace: "Segoe UI", color: "F4A340",
    bold: true, charSpacing: 10, align: "center",
  });
  slide.addText(label, {
    x: 0.5, y: 3.4, w: W - 1, h: 1.2,
    fontSize: 38, fontFace: "Segoe UI", color: "1A1A1A",
    bold: true, align: "center", valign: "middle",
  });
  // ...hint
}
```

## Technical gotchas

These bit me during the BC Tech Days deck. Save yourself the iteration:

**Line breaks (`\n`) don't work directly in pptxgenjs text.** You must use the array form with `breakLine: true`:

```javascript
function toLines(text) {
  const lines = text.split("\n");
  return lines.map((line, i) => ({
    text: line,
    options: i < lines.length - 1 ? { breakLine: true } : {},
  }));
}
slide.addText(toLines("First line\nSecond line"), { ... });
```

**Font sizing wraps unpredictably.** Test every slide visually. When in doubt, drop the size or widen the text box. If text wraps in the wrong place, use explicit `\n` line breaks with `toLines()` rather than letting auto-wrap decide.

**Font fallback adds width.** `Segoe UI Black` may fall back to a heavier font that renders wider than expected. Use bold weight on `Segoe UI` instead — more consistent.

**Background must be set per slide.** There's no global default. Build it into your helpers.

**LibreOffice rendering differs slightly from PowerPoint.** Always preview the final PDF or rendered images, not just the pptx editor's view.

## The workflow

When building a deck from a talk script:

1. **Read the entire script first.** Don't start building until you understand the arc.
2. **Identify the archetype for each beat.** Statement? Big number? Diagram? Demo? Transition?
3. **List the dark vs. light pattern.** Mark which slides are emotional beats — those go dark. The rest go light.
4. **Build helpers first, then slides.** The helpers enforce consistency. Build `darkStatement`, `lightStatement`, `bigNumber`, `demoPlaceholder` first, then write the slide code.
5. **Render thumbnails immediately.** Convert pptx → pdf → jpg and view each slide. Visual issues that look fine in the code (text wrapping, alignment) are obvious in the rendered image.
6. **Iterate on wrapping.** Most pptxgenjs slides need 1-2 iterations to get text wrapping right. Don't try to get it perfect in one pass.
7. **Visual QA every slide.** Don't trust the code. Render and look.

## A test for whether the deck is working

Show the deck without speaker notes to someone unfamiliar with the talk. They should NOT be able to reconstruct the argument from slides alone. If they can, the slides have too much.

That sounds paradoxical but it's the test. The deck supports the speaker. Without the speaker, it should feel incomplete. With the speaker, it should feel inevitable.

## One more thing

The instinct to add more — more bullets, more icons, more color, more text — comes from anxiety, not design. The audience does not want a complete reference document on screen. They want one thing to look at while the speaker explains the thing.

Whitespace is not laziness. Restraint is not weakness. The empty parts of the slide are where the speaker's voice fills in.

Trust that.
