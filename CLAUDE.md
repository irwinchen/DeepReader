# DeepReader

A prototype HTML and EPUB viewer that renders text in a three.js 3D environment, evoking the experience of wandering through a cavernous museum space where text is displayed on luminous boxes, translucent sheets, and floating frames.

## Project Vision

DeepReader reimagines digital reading by leveraging spatial awareness and proprioception. Rather than flat pages, readers navigate through an architectural space—a lobby, corridor, and reading chamber—where text becomes a physical presence to be encountered and explored.

### Core Metaphor

The reading experience is modeled after visiting a museum or cinema:
1. **The Lobby** - Book selection as marquee/gallery browsing
2. **The Corridor** - Transition space with book cover posters lining the walls
3. **The Entry** - Pass through the cover into darkness, building anticipation
4. **Deep Reading** - Immersive text display, metadata fades away

### Visual Aesthetic

The aesthetic draws from contemporary museum installations:
- Large illuminated text panels in cavernous industrial spaces
- Translucent fabric/mesh sheets with text suspended in space
- Backlit lightbox typography with edge-lit frames
- Floating polaroid-style frames scattered in 3D space
- Scroll/manuscript forms as alternative text containers
- Dark environments with dramatic lighting on text surfaces
- Text columns on walls with connecting annotation lines
- Archive drawer/cabinet interfaces for book selection

Key visual qualities:
- Warm neutral tones (cream, charcoal) per design system
- Light text on dark backgrounds for reading
- Edge lighting and backlighting effects
- Translucency and layering
- Industrial/raw architectural surfaces (concrete, exposed brick)
- Dramatic contrast between dark space and illuminated text

## Development Approach

Build incrementally from foundational elements:

### Phase 1: Environment Foundation
- [ ] Basic three.js scene setup with OrbitControls
- [ ] Floor plane (concrete/stone material)
- [ ] Walls (textured, possibly with exposed brick areas)
- [ ] Ceiling with industrial character (beams, exposed structure)
- [ ] Basic ambient lighting

### Phase 2: Lighting Experiments
- [ ] Ambient occlusion for depth
- [ ] Spot lights for dramatic effect
- [ ] Edge-lit panel effects (emissive materials)
- [ ] Backlit surface glow
- [ ] Shadow casting and receiving

### Phase 3: Text Display Surfaces
- [ ] Flat opaque panels (lightbox style)
- [ ] Translucent fabric/mesh sheets
- [ ] Floating frames at various depths
- [ ] Wall-mounted text blocks
- [ ] Scroll/cylinder text containers

### Phase 4: Text Rendering
- [ ] CSS2DRenderer for crisp HTML text overlays
- [ ] Canvas textures for text on 3D surfaces
- [ ] SDF text rendering for sharp 3D text
- [ ] Dynamic text loading from HTML/EPUB sources

### Phase 5: Materials & Effects
- [ ] Translucent materials with varying opacity
- [ ] Emissive text surfaces
- [ ] Frosted glass effects
- [ ] Paper/parchment textures
- [ ] Subtle animation (floating, breathing)

### Phase 6: Navigation & Interaction
- [ ] First-person camera movement
- [ ] Text panel approach/zoom
- [ ] Page/section transitions
- [ ] Reading position memory
- [ ] Metadata show/hide on idle

### Phase 7: Reading Ambience
- [ ] Ambient audio (white/brown noise toggle)
- [ ] Cursor magnetic text effect (subtle pull toward pointer)
- [ ] Previous/next page blur preview
- [ ] Reading progress indicators

## Technical Stack

- **three.js** - 3D rendering
- **CSS2DRenderer** - Crisp text labels positioned in 3D space
- **EPUB.js** or similar - EPUB parsing
- **Vite** - Build tooling (recommended)

### Text Rendering in three.js

Primary approach: CSS2DRenderer for readable text overlays

```javascript
import { CSS2DRenderer, CSS2DObject } from 'three/addons/renderers/CSS2DRenderer.js';

const labelRenderer = new CSS2DRenderer();
labelRenderer.setSize(window.innerWidth, window.innerHeight);
labelRenderer.domElement.style.position = 'absolute';
labelRenderer.domElement.style.top = '0px';
labelRenderer.domElement.style.pointerEvents = 'none';
document.body.appendChild(labelRenderer.domElement);

// In animation loop
function animate() {
    renderer.render(scene, camera);
    labelRenderer.render(scene, camera);
}
```

## Design System Reference

See `docs/DESIGN.md` for full design standards. Key points:

### Colors (Dark Mode - Primary for this project)
- Background: `#1E1E1C` (warm charcoal)
- Surface: `#2A2A28` (lighter charcoal)
- Text Primary: `#F0EDE5` (warm off-white)
- Text Secondary: `#A8A49C` (warm gray)
- Accent Primary: `#E8524A` (warm red-orange)
- Border: `#3A3A38` (dark warm gray)

### Typography
- **UI/Headings**: Outfit (sans-serif)
- **Long-form text**: Literata (serif)
- **Code/Data**: Sono (monospace)

### Principles
1. Less is more - remove until it hurts function
2. Classic over trendy
3. No pure black/white - use warm neutrals
4. No drop shadows - use borders/edges
5. No gradients - flat colors
6. Subtle motion only - functional, not decorative

## File Structure

```
DeepReader/
├── CLAUDE.md           # This file
├── docs/
│   ├── DESIGN.md       # Visual design standards
│   ├── The UX of DeepReader.md  # UX flow documentation
│   └── Rendering text in three.js.md  # Technical notes
├── inspiration/        # Reference images for aesthetic
├── src/               # Source code (to be created)
│   ├── index.html
│   ├── main.js        # Entry point, scene setup
│   ├── environment/   # Floor, walls, ceiling, lighting
│   ├── surfaces/      # Text display surface types
│   ├── text/          # Text rendering utilities
│   └── navigation/    # Camera controls, transitions
└── public/            # Static assets
```

## Key UX Considerations

From `docs/The UX of DeepReader.md`:

- **Proprioception**: Physical sense of location in text (like holding a book)
- **Text heft**: Visual representation of document length/structure
- **Metadata visibility**: Title, author, section visible during navigation, hidden during deep reading
- **Deep reading mode**: After idle, all chrome fades - only text remains
- **Reading ambience**: Optional subtle noise, magnetic cursor effect, blur preview of adjacent pages

## Inspiration Gallery

The `inspiration/` folder contains reference images showing:
- Gallery spaces with suspended translucent text panels
- Industrial spaces with backlit typography installations
- Museum lightbox displays in raw architectural settings
- Floating frame arrangements in 3D space
- Traditional scroll forms for linear text
- Archive cabinet interfaces for collection browsing

Use these as visual targets when building scene elements.
