# Design System Strategy: The Heritage Ledger

## 1. Overview & Creative North Star
This design system is built around the Creative North Star of **"The Heritage Ledger."** We are moving away from the generic, bright-colored "farm" aesthetic and toward a high-end, editorial experience that feels like a prestigious agricultural journal. 

The goal is to evoke trust and quality through **intentional asymmetry** and **tonal depth**. Rather than a rigid, boxed-in grid, we will use large-scale typography and overlapping elements to create a sense of movement and organic growth. We treat the screen as a tactile surface—fine parchment or linen—where information is curated, not just displayed.

## 2. Colors: The Earthy Palette
The color strategy utilizes deep forest greens (`primary`), fertile browns (`secondary`), and sun-drenched ambers (`tertiary`). These are grounded by a creamy, warm neutral (`surface`).

### The "No-Line" Rule
To achieve a premium editorial feel, **1px solid borders are strictly prohibited for sectioning.** We define boundaries through background color shifts. A section might transition from `surface` (#faf9f5) to `surface-container-low` (#f4f4f0) to signal a shift in content without the "cheapening" effect of a stroke.

### Surface Hierarchy & Nesting
Treat the UI as physical layers.
- **Base:** `surface` (#faf9f5).
- **Secondary Content:** `surface-container-low` (#f4f4f0).
- **Interactive Cards:** `surface-container-lowest` (#ffffff) to provide a "lifted" appearance.
- **Nesting:** When placing an element inside a section, the inner container must be at least one tier higher or lower in the `surface-container` scale to create natural depth.

### The "Glass & Gradient" Rule
For floating navigation or overlaying text on imagery, use **Glassmorphism**. Apply `surface` with 70-80% opacity and a `backdrop-filter: blur(12px)`. To add "soul," use subtle linear gradients for primary CTAs, transitioning from `primary` (#384b2c) to `primary-container` (#4f6342). This mimics the way light hits a leaf, adding a professional polish that flat color lacks.

## 3. Typography: Editorial Authority
Our typography pairs the authoritative, traditional feel of **Newsreader** (Serif) with the modern, approachable clarity of **Plus Jakarta Sans** (Sans-Serif).

- **Display & Headlines (Newsreader):** Use `display-lg` (3.5rem) for hero statements. The serif's slight irregularities evoke hand-crafted quality.
- **Titles & Labels (Plus Jakarta Sans):** Use `title-lg` and `label-md` for structural elements. The sans-serif provides a "modern farm" efficiency.
- **Body Text:** Always use `body-lg` or `body-md` in Plus Jakarta Sans for high readability. Ensure a generous line-height to maintain a "breathing" layout.

## 4. Elevation & Depth
In this system, we do not use "structural lines." Depth is achieved through **Tonal Layering**.

- **The Layering Principle:** Softly lift a card by placing a `surface-container-lowest` (#ffffff) element on a `surface-container` (#efeeea) background. This creates a natural, solar-baked contrast.
- **Ambient Shadows:** Shadows should be used sparingly. When required, use the `on-surface` color (#1b1c1a) at 4-6% opacity with a blur radius of 32px or higher. Shadows must feel like a "glow of darkness" rather than a hard edge.
- **The "Ghost Border" Fallback:** If a divider is mandatory for accessibility (e.g., in a complex data table), use the `outline-variant` (#c4c8bd) token at **15% opacity**. Never use 100% opacity.

## 5. Components

### Buttons
- **Primary:** `primary` (#384b2c) background with `on-primary` (#ffffff) text. Use `rounded-md` (0.75rem) for a friendly but firm stance.
- **Secondary:** Use the `secondary-fixed-dim` (#f4bb92) with a subtle glass effect.
- **Tertiary:** No background. Text in `primary` with a 2px underline from the `tertiary` (#5c4100) palette.

### Cards & Lists
- **Rule:** No dividers. Use `spacing-8` or `spacing-10` to separate list items.
- **Provenance Badges:** Use `secondary-container` (#fdc39a) with `on-secondary-container` (#794e2e) for "Organic" or "Free Range" labels. Use `rounded-full` for these chips.

### Input Fields
- **Styling:** Use `surface-container-high` (#e9e8e4) as the field background. No bottom border. On focus, transition the background to `surface-container-lowest` (#ffffff) and apply a soft `primary` ghost border.

### Interactive Elements (Checkboxes/Radios)
- Use `primary` for the checked state. The unselected state should be a subtle `outline` (#74786f) at 30% opacity to minimize visual noise.

### Contextual Components: "The Provenance Timeline"
For a poultry farm, transparency is key. Use a vertical timeline component using the `spacing-scale` to show the journey from "Hatchery" to "Farm." Use `primary-fixed` (#d3eac0) for the timeline nodes to symbolize growth and health.

## 6. Do's and Don'ts

### Do:
- **Embrace Asymmetry:** Place a large `display-md` headline on the left and a small `body-md` paragraph offset to the right.
- **Use Large Spacing:** Use `spacing-16` (5.5rem) or `spacing-20` (7rem) between major sections to let the design breathe.
- **Focus on Imagery:** Use high-quality, shallow-depth-of-field photography. Let the imagery overlap with `surface-container` tiers.

### Don't:
- **Don't use "Pure Black":** Use `on-surface` (#1b1c1a) for all text to keep the aesthetic warm.
- **Don't use Grids for Everything:** Avoid the "three-column feature" look. Try a 40/60 split or a single centered column to maintain the editorial feel.
- **Don't use Sharp Corners:** Always use at least `rounded-md` (0.75rem) to maintain the "Friendly and Organic" brand pillar.