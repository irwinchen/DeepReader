# Design System

This document defines the visual design standards for this project. Follow these guidelines for all UI implementation.

---

## Core Principles

1. **Less is more.** Remove elements until removing more would hurt function.
2. **Classic over trendy.** Prefer timeless patterns to fashionable ones.
3. **Gestalt principles apply.** Group related elements. Use proximity, similarity, and continuity.
4. **Accessibility is required.** Not optional. Test contrast, keyboard navigation, screen readers.
5. **Responsive by default.** Design mobile-first, then expand.

Reference: [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

---

## Color

### Rules

1. **60-30-10 rule:** 60% dominant color (background), 30% secondary (surfaces, cards), 10% accent (interactive elements, highlights).
2. **No pure black or white.** Use warm neutrals instead.
3. **Support both light and dark modes.** Define both from the start.
4. **Meet WCAG contrast requirements.** Minimum 4.5:1 for body text, 3:1 for large text and UI elements.

### Light Mode Palette

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Background | Warm cream/parchment | `#F3EFE1` | Page background |
| Surface | Slightly darker cream | `#E8E4D6` | Cards, panels |
| Text Primary | Warm black | `#1A1A18` | Body text, headings |
| Text Secondary | Dark gray | `#4A4A46` | Captions, secondary info |
| Accent Primary | Warm red-orange | `#E53E33` | CTAs, active states, highlights |
| Accent Secondary | Muted blue | `#3B6DB4` | Links, secondary actions |
| Accent Tertiary | Muted green | `#549E44` | Success states, positive indicators |
| Border | Warm gray | `#D1CCC0` | Dividers, input borders |

### Dark Mode Palette

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Background | Warm charcoal | `#1E1E1C` | Page background |
| Surface | Lighter charcoal | `#2A2A28` | Cards, panels |
| Text Primary | Warm off-white | `#F0EDE5` | Body text, headings |
| Text Secondary | Warm gray | `#A8A49C` | Captions, secondary info |
| Accent Primary | Warm red-orange | `#E8524A` | CTAs, active states (slightly lighter for dark bg) |
| Accent Secondary | Lighter blue | `#5A8BD4` | Links, secondary actions |
| Accent Tertiary | Lighter green | `#6AB85A` | Success states |
| Border | Dark warm gray | `#3A3A38` | Dividers, input borders |

### Color Combinations Reference

For additional palette inspiration, reference Sanzo Wada's "Dictionary of Color Combinations":
- Interactive version: https://github.com/dblodorn/sanzo-wada
- Color data: https://sanzo-wada.dmbk.io/assets/colors.json

When selecting combinations, ensure they pass contrast checks before use.

---

## Typography

### Font Stack

Use Google Fonts. Load only the weights you need.

**Primary fonts (default for this project):**

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Literata:ital,opsz,wght@0,7..72,400;0,7..72,500;0,7..72,600;0,7..72,700;1,7..72,400;1,7..72,500&family=Outfit:wght@400;500;600;700&family=Sono:wght@400;500;600&display=swap" rel="stylesheet">
```

**Extended font library (alternates available for use):**

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Alegreya+SC:ital,wght@0,400;0,500;0,700;0,800;0,900;1,400;1,500;1,700;1,800;1,900&family=Alegreya+Sans+SC:ital,wght@0,100;0,300;0,400;0,500;0,700;0,800;0,900;1,100;1,300;1,400;1,500;1,700;1,800;1,900&family=Alegreya+Sans:ital,wght@0,100;0,300;0,400;0,500;0,700;0,800;0,900;1,100;1,300;1,400;1,500;1,700;1,800;1,900&family=Alegreya:ital,wght@0,400..900;1,400..900&family=Doto:wght@100..900&family=Inconsolata:wght@200..900&family=Literata:ital,opsz,wght@0,7..72,200..900;1,7..72,200..900&family=Outfit:wght@100..900&family=Proza+Libre:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400;1,500;1,600;1,700;1,800&family=Sono:wght@200..800&display=swap" rel="stylesheet">
```

Only load the extended library if using alternate fonts. For most cases, the primary set is sufficient.

### Available Font Families

#### Serif

| Font | Style | Use Case |
|------|-------|----------|
| Literata | Literary, readable | Long-form text, articles (PRIMARY) |
| Alegreya | Calligraphic, humanist | Editorial, literary contexts |
| Alegreya SC | Small caps variant | Headings, labels, emphasis |

#### Sans-Serif

| Font | Style | Use Case |
|------|-------|----------|
| Outfit | Geometric, clean | UI elements, headings (PRIMARY) |
| Alegreya Sans | Humanist, warm | Body text alternative, softer feel |
| Alegreya Sans SC | Small caps variant | Navigation, labels |
| Proza Libre | Friendly, readable | Body text, conversational interfaces |

#### Monospace

| Font | Style | Use Case |
|------|-------|----------|
| Sono | Rounded, friendly | Code, data display (PRIMARY) |
| Inconsolata | Classic, neutral | Code, technical content |
| Doto | Pixel/bitmap style | Decorative, retro UI elements |

### Font Assignments

| Role | Font Family | Fallback Stack |
|------|-------------|----------------|
| Sans-serif (default) | Outfit | `'Outfit', system-ui, -apple-system, sans-serif` |
| Serif (long-form text) | Literata | `'Literata', Georgia, 'Times New Roman', serif` |
| Monospace (code, data) | Sono | `'Sono', 'SF Mono', Consolas, monospace` |

### Type Scale

Use a modular scale. Base size: 16px. Ratio: 1.25 (major third).

| Element | Size | Weight | Line Height | Letter Spacing |
|---------|------|--------|-------------|----------------|
| Body | 1rem (16px) | 400 | 1.6 | 0 |
| Body Small | 0.875rem (14px) | 400 | 1.5 | 0 |
| Caption | 0.75rem (12px) | 400 | 1.4 | 0.01em |
| H1 | 2.441rem (39px) | 600 | 1.2 | -0.02em |
| H2 | 1.953rem (31px) | 600 | 1.25 | -0.01em |
| H3 | 1.563rem (25px) | 600 | 1.3 | 0 |
| H4 | 1.25rem (20px) | 600 | 1.35 | 0 |
| Label | 0.875rem (14px) | 500 | 1.4 | 0.02em |
| Button | 0.875rem (14px) | 600 | 1 | 0.02em |

### Typography Rules

1. **Limit to 2-3 typefaces per project.** For this project: Outfit (UI), Literata (long text), Sono (code).
2. **Body text line length:** 45-75 characters. Use `max-width: 65ch` on paragraphs.
3. **Headings use sans-serif** (Outfit) unless in editorial/long-form context.
4. **No orphans in headings.** Use `text-wrap: balance` where supported.
5. **Spacing is typography.** Pay attention to margins between text elements.

### Responsive Typography

```css
/* Base (mobile) */
html { font-size: 16px; }

/* Tablet and up */
@media (min-width: 768px) {
  html { font-size: 17px; }
}

/* Desktop and up */
@media (min-width: 1200px) {
  html { font-size: 18px; }
}
```

---

## Layout & Grid

### Grid System

Use CSS Grid for page layout. Use Flexbox for component-level alignment.

```css
/* Standard page container */
.container {
  display: grid;
  grid-template-columns: 
    [full-start] minmax(1rem, 1fr)
    [content-start] minmax(0, 65ch)
    [content-end] minmax(1rem, 1fr)
    [full-end];
}

.container > * {
  grid-column: content;
}

.container > .full-width {
  grid-column: full;
}
```

### Responsive Columns

```css
/* Auto-fit responsive grid */
.grid-auto {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: var(--space-4);
}
```

### Spacing Scale

Use a consistent spacing scale based on 4px increments.

```css
:root {
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-5: 1.5rem;   /* 24px */
  --space-6: 2rem;     /* 32px */
  --space-8: 3rem;     /* 48px */
  --space-10: 4rem;    /* 64px */
  --space-12: 6rem;    /* 96px */
}
```

### Breakpoints

```css
:root {
  --bp-sm: 640px;
  --bp-md: 768px;
  --bp-lg: 1024px;
  --bp-xl: 1280px;
}
```

Mobile-first: write base styles for mobile, then use `min-width` media queries to add complexity.

---

## Components

### Buttons

```css
.btn {
  font-family: var(--font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  padding: var(--space-3) var(--space-5);
  border: none;
  border-radius: var(--radius-default); /* 4px - subtle rounding */
  cursor: pointer;
  transition: background-color 0.15s ease;
}

.btn-primary {
  background-color: var(--color-accent-primary);
  color: white;
}

.btn-primary:hover {
  background-color: var(--color-accent-primary-hover);
}

.btn-secondary {
  background-color: transparent;
  border: 1px solid var(--color-border);
  color: var(--color-text-primary);
}
```

### Border Radius Options

Use subtle rounding by default. Sharp corners available via utility class.

```css
:root {
  --radius-none: 0;
  --radius-sm: 2px;
  --radius-default: 4px;
  --radius-md: 6px;
  /* No large radius values */
}

/* Utility class for sharp corners */
.sharp { border-radius: 0 !important; }
```

**Do not use:**
- Large border-radius (pills, full rounding)
- Drop shadows
- Gradients

### Cards / Panels

```css
.card {
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-default);
  padding: var(--space-5);
}
```

**Do not use:**
- Large border-radius
- Drop shadows
- Hover lift effects

### Form Inputs

```css
input, textarea, select {
  font-family: var(--font-sans);
  font-size: 1rem;
  padding: var(--space-3);
  border: 1px solid var(--color-border);
  background-color: var(--color-background);
  color: var(--color-text-primary);
  width: 100%;
}

input:focus, textarea:focus, select:focus {
  outline: 2px solid var(--color-accent-primary);
  outline-offset: 1px;
}
```

### Chat Messages

For conversational interfaces:

```css
.message {
  padding: var(--space-4);
  max-width: 80%;
}

.message-assistant {
  background-color: var(--color-surface);
  border-left: 3px solid var(--color-accent-primary);
  margin-right: auto;
}

.message-user {
  background-color: var(--color-background);
  border: 1px solid var(--color-border);
  margin-left: auto;
}
```

---

## Icons & Images

### Icons

1. Use SVG format for all icons.
2. Inline SVGs when possible for styling control.
3. Use a consistent icon set (Lucide, Heroicons, or similar).
4. Icon sizes: 16px (inline), 20px (buttons), 24px (navigation).

### Images

1. Use appropriate formats: WebP for photos, SVG for illustrations, PNG for transparency.
2. Always include `alt` text. Describe the content, not the format.
3. Use `loading="lazy"` for below-fold images.
4. Provide multiple sizes with `srcset` for responsive images.

---

## Motion & Interaction

### Transitions

Keep animations subtle and functional.

```css
:root {
  --transition-fast: 0.1s ease;
  --transition-base: 0.15s ease;
  --transition-slow: 0.3s ease;
}
```

### Rules

1. **Duration:** 100-300ms for UI transitions. Longer feels sluggish.
2. **Easing:** Use `ease` or `ease-out`. Avoid `linear` for UI.
3. **Properties:** Only animate `opacity`, `transform`, and `background-color`. Avoid animating layout properties.
4. **Reduce motion:** Respect `prefers-reduced-motion`.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Accessibility Checklist

Before shipping any UI:

- [ ] Color contrast meets WCAG AA (4.5:1 body, 3:1 large text)
- [ ] All interactive elements are keyboard accessible
- [ ] Focus states are visible
- [ ] Images have alt text
- [ ] Form inputs have labels
- [ ] Error states are announced to screen readers
- [ ] Heading hierarchy is logical (no skipped levels)
- [ ] Touch targets are at least 44x44px on mobile

---

## Tailwind Configuration

This design system is optimized for Tailwind CSS. Use this configuration:

```javascript
// tailwind.config.js
import defaultTheme from 'tailwindcss/defaultTheme';

export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  darkMode: 'class', // or 'media' for automatic
  theme: {
    extend: {
      colors: {
        background: 'var(--color-background)',
        surface: 'var(--color-surface)',
        border: 'var(--color-border)',
        text: {
          primary: 'var(--color-text-primary)',
          secondary: 'var(--color-text-secondary)',
        },
        accent: {
          primary: 'var(--color-accent-primary)',
          'primary-hover': 'var(--color-accent-primary-hover)',
          secondary: 'var(--color-accent-secondary)',
          tertiary: 'var(--color-accent-tertiary)',
        },
      },
      fontFamily: {
        // Primary fonts
        sans: ['Outfit', ...defaultTheme.fontFamily.sans],
        serif: ['Literata', ...defaultTheme.fontFamily.serif],
        mono: ['Sono', ...defaultTheme.fontFamily.mono],
        // Alternate fonts
        'sans-alegreya': ['Alegreya Sans', ...defaultTheme.fontFamily.sans],
        'sans-alegreya-sc': ['Alegreya Sans SC', ...defaultTheme.fontFamily.sans],
        'sans-proza': ['Proza Libre', ...defaultTheme.fontFamily.sans],
        'serif-alegreya': ['Alegreya', ...defaultTheme.fontFamily.serif],
        'serif-alegreya-sc': ['Alegreya SC', ...defaultTheme.fontFamily.serif],
        'mono-inconsolata': ['Inconsolata', ...defaultTheme.fontFamily.mono],
        'mono-doto': ['Doto', ...defaultTheme.fontFamily.mono],
      },
      borderRadius: {
        none: '0',
        sm: '2px',
        DEFAULT: '4px',
        md: '6px',
        // No large radius values - keep it subtle
      },
      spacing: {
        // Extend with custom spacing if needed
      },
    },
  },
  plugins: [],
};
```

Usage examples for alternate fonts:

```jsx
// Using Alegreya for an editorial section
<article className="font-serif-alegreya">
  <h1 className="font-serif-alegreya-sc text-2xl">Feature Story</h1>
  <p>Body text in Alegreya...</p>
</article>

// Using Proza Libre for a friendlier feel
<div className="font-sans-proza">
  Conversational text...
</div>

// Using Inconsolata for code
<code className="font-mono-inconsolata">
  const x = 42;
</code>

// Using Doto for decorative/retro elements
<span className="font-mono-doto">LOADING...</span>
```

### Tailwind Usage Patterns

```jsx
// Button - primary
<button className="bg-accent-primary hover:bg-accent-primary-hover text-white 
  px-6 py-3 text-sm font-semibold tracking-wide rounded">
  Submit
</button>

// Button - secondary
<button className="bg-transparent border border-border text-text-primary 
  px-6 py-3 text-sm font-semibold tracking-wide rounded hover:bg-surface">
  Cancel
</button>

// Card
<div className="bg-surface border border-border p-6 rounded">
  {/* content */}
</div>

// Chat message - assistant
<div className="bg-surface border-l-[3px] border-l-accent-primary p-4 max-w-[80%] mr-auto rounded">
  {/* message */}
</div>

// Chat message - user  
<div className="bg-background border border-border p-4 max-w-[80%] ml-auto rounded">
  {/* message */}
</div>
```

### Using with Radix UI Primitives

For complex interactive components (dialogs, dropdowns, tabs), use Radix UI primitives with custom styling:

```bash
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-tabs
```

Radix provides unstyled, accessible primitives. Apply Tailwind classes directly:

```jsx
import * as Dialog from '@radix-ui/react-dialog';

<Dialog.Root>
  <Dialog.Trigger className="bg-accent-primary text-white px-4 py-2 rounded">
    Open
  </Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Overlay className="fixed inset-0 bg-black/50" />
    <Dialog.Content className="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 
      bg-background border border-border p-6 w-full max-w-md rounded">
      <Dialog.Title className="text-lg font-semibold">Title</Dialog.Title>
      <Dialog.Description className="text-text-secondary mt-2">
        Description text
      </Dialog.Description>
    </Dialog.Content>
  </Dialog.Portal>
</Dialog.Root>
```

This gives you shadcn-quality accessibility without its visual opinions.

---

## CSS Custom Properties Template

```css
:root {
  /* Colors - Light Mode */
  --color-background: #F3EFE1;
  --color-surface: #E8E4D6;
  --color-text-primary: #1A1A18;
  --color-text-secondary: #4A4A46;
  --color-accent-primary: #E53E33;
  --color-accent-primary-hover: #C93329;
  --color-accent-secondary: #3B6DB4;
  --color-accent-tertiary: #549E44;
  --color-border: #D1CCC0;
  
  /* Typography */
  --font-sans: 'Outfit', system-ui, -apple-system, sans-serif;
  --font-serif: 'Literata', Georgia, 'Times New Roman', serif;
  --font-mono: 'Sono', 'SF Mono', Consolas, monospace;
  
  /* Spacing */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.5rem;
  --space-6: 2rem;
  --space-8: 3rem;
  --space-10: 4rem;
  --space-12: 6rem;
  
  /* Transitions */
  --transition-fast: 0.1s ease;
  --transition-base: 0.15s ease;
  --transition-slow: 0.3s ease;
}

/* Dark Mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-background: #1E1E1C;
    --color-surface: #2A2A28;
    --color-text-primary: #F0EDE5;
    --color-text-secondary: #A8A49C;
    --color-accent-primary: #E8524A;
    --color-accent-primary-hover: #F06860;
    --color-accent-secondary: #5A8BD4;
    --color-accent-tertiary: #6AB85A;
    --color-border: #3A3A38;
  }
}
```

---

## What NOT to Do

These are explicitly prohibited in this design system:

1. **No large border-radius.** Subtle rounding (4-6px) is fine. No pills, no fully rounded corners.
2. **No drop shadows.** Use borders for separation.
3. **No gradients.** Use flat colors.
4. **No pure black (#000) or pure white (#FFF).** Use warm neutrals.
5. **No decorative animations.** Motion should be functional only.
6. **No more than 3 typefaces.**
7. **No centered body text.** Left-align paragraphs.
8. **No icon fonts.** Use SVG.
