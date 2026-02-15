# ZARIYA - Design Document V2.0
## Visual Identity & UI Specifications
### Gallery Aesthetic Edition

---

## 1. DESIGN PHILOSOPHY

### Core Design Principles

**1. Museum-Grade Presentation**
- Treat every product as a masterpiece in a curated gallery
- Dark, sophisticated backgrounds that make craft work the hero
- Strategic use of light and shadow to create focus and drama
- Premium, calm, elite atmosphere

**2. Depth & Dimensionality**
- Heavy use of shadows to create floating, tactile UI elements
- Multiple layers of depth (background → mid-ground → foreground)
- Cards feel like physical objects suspended in space
- Low exposure backgrounds with high-contrast content

**3. Restrained Elegance**
- Less is more - remove all unnecessary visual noise
- Generous negative space (darkness as a design element)
- Every element earns its place
- Sophisticated minimalism over decorative warmth

**4. Cultural Reverence Through Premium Design**
- Honor traditional craftsmanship by presenting it like fine art
- Respectful representation through museum-quality presentation
- No stereotyping - universal premium aesthetic that elevates craft

**5. Immersive Visual Experience**
- Full-bleed imagery dominates
- UI elements fade away to let content breathe
- Smooth, fluid interactions that feel like exploring a gallery
- Content hierarchy that prioritizes the visual story

---

## 2. VISUAL STYLE & MOOD

### Overall Aesthetic
**Contemporary Gallery Minimalism**
- Dark, sophisticated color scheme with dramatic contrast
- Clean, floating UI elements with pronounced shadows
- Image-first design with minimal text interference
- Professional, museum-like presentation
- Think: "High-end art gallery meets fluid mobile experience"

### Mood Keywords
- Sophisticated, refined, elite
- Calm, contemplative, focused
- Dramatic, high-contrast, bold
- Timeless, classic, premium
- Immersive, gallery-like, curated

### Design Inspiration References
**Recommended Reference Sites:**
1. **Apple Music Classical** - Dark UI, album art focus
2. **Behance** - Project presentation, full-bleed imagery
3. **Artsy** (artsy.net) - Art marketplace, gallery aesthetic
4. **Etsy** (etsy.com) - Artisan-friendly, story emphasis
5. **Tinder** (tinder.com) - Swipe mechanics, gesture-based interaction excellence
6. **Google Arts & Culture** - Museum-quality presentation

### Visual Atmosphere
- Imagine walking through a world-class museum after hours
- Spotlights on masterpieces, everything else in shadow
- Quiet, focused, reverential
- Each swipe reveals a new artwork under gallery lighting

---

## 3. COLOR PALETTE

### Primary Colors

**Gallery Wall Grey** (Primary Background)
- HEX: `#4A4A4A`
- RGB: `74, 74, 74`
- Usage: Main app background - THE MUSEUM WALL
- Meaning: Exhibition space, neutral gallery walls, sophisticated atmosphere
- Note: This is NOT pure dark. This medium grey is what makes cards "pop" with their shadows.

**Deep Shadow** (Depth & Negative Space)
- HEX: `#1A1A1A`
- RGB: `26, 26, 26`
- Usage: Shadows behind cards, depth layers, areas receding into darkness
- Meaning: The darkness that creates dimension and drama

**Rich Black** (Deepest Shadows)
- HEX: `#0D0D0D`
- RGB: `13, 13, 13`
- Usage: Card shadows, overlay darkness, maximum depth
- Meaning: True shadow areas, dramatic contrast

**Pure White** (Cards & Primary UI)
- HEX: `#FFFFFF`
- RGB: `255, 255, 255`
- Usage: Card backgrounds (when not using imagery), primary text on dark, UI elements
- Meaning: Spotlight, gallery lighting, clean presentation

### The Museum Gallery Lighting Philosophy (CRITICAL)

**Understanding the Aesthetic:**

Looking at your inspiration images, the "elevated museum look" comes from:

1. **Medium Grey Background (#4A4A4A)** - Like an actual gallery wall, NOT pure black
   - This is the "room" the cards float in
   - Provides neutral stage for content to shine
   - Creates proper contrast for shadows to show

2. **Cards Cast Real Shadows** - Heavy, dramatic shadows create the "floating" effect
   - Shadows are what create the darkness and depth
   - Multiple shadow layers (close + far)
   - Shadows use #1A1A1A and #0D0D0D

3. **Strategic Darkness** - Dark areas are intentional negative space
   - Not everywhere is dark
   - Darkness appears BEHIND and BETWEEN cards
   - Creates spotlight effect on content

4. **Low Exposure Photography Style** - Background is intentionally dim/underexposed
   - Like a dimly lit gallery with spotlights on art
   - Content is "lit" while surroundings fade

**Color Strategy Hierarchy:**
```
Gallery Wall (#4A4A4A) 
    ↓
Cards float above with shadows
    ↓
Shadows (#1A1A1A, #0D0D0D) create depth
    ↓
Content on cards is "spotlit"
```

**DO NOT:**
❌ Make everything pure black (#000000 or #0D0D0D)
❌ Use dark grey (#1A1A1A) as primary background
❌ Think of this as "dark mode" - it's "gallery mode"

**DO:**
✅ Use medium grey (#4A4A4A) as the "gallery wall"
✅ Let shadows create the darkness
✅ Think of cards as "lit artworks" floating in a dim space
✅ Use darkness strategically, not everywhere

### Accent Colors

**Warm Gold** (Premium Highlights)
- HEX: `#D4A574`
- RGB: `212, 165, 116`
- Usage: Premium badges, special highlights, elite features, price emphasis
- Meaning: Brass museum plaques, luxury, value

**Soft White** (Cards & Elevated Surfaces)
- HEX: `#F8F8F8`
- RGB: `248, 248, 248`
- Usage: Card backgrounds (when not using imagery), elevated UI panels
- Meaning: Gallery lighting, spotlight areas, canvas

**Muted Sage** (Success States)
- HEX: `#8B9D83`
- RGB: `139, 157, 131`
- Usage: Success messages, confirmation states (sparingly)
- Meaning: Subtle positive feedback without disruption

**Deep Burgundy** (Error/Warning)
- HEX: `#8B4049`
- RGB: `139, 64, 73`
- Usage: Error states, destructive actions (used minimally)
- Meaning: Refined alert, serious but not harsh

### Neutral Grays (For Layering & Depth)

**Medium Grey** (Secondary Elements)
- HEX: `#404040`
- RGB: `64, 64, 64`
- Usage: Borders, dividers, inactive states
- 90% opacity: `rgba(64, 64, 64, 0.9)`

**Light Grey** (Secondary Text)
- HEX: `#9A9A9A`
- RGB: `154, 154, 154`
- Usage: Captions, metadata, timestamps, helper text
- 70% opacity: `rgba(154, 154, 154, 0.7)`

**Slate Grey** (Tertiary Elements)
- HEX: `#2C2C2C`
- RGB: `44, 44, 44`
- Usage: Subtle backgrounds, card shadows, layering

### Overlay Gradients

**Dark Vignette** (Image Overlays)
- From: `rgba(13, 13, 13, 0.7)` (top)
- To: `rgba(13, 13, 13, 0.95)` (bottom)
- Direction: Top to bottom
- Usage: Text legibility on images, swipe cards, hero sections

**Spotlight Gradient** (Focused Attention)
- Radial: From `rgba(26, 26, 26, 0.2)` (center) to `rgba(13, 13, 13, 1)` (edges)
- Usage: Drawing attention to primary content, creating depth

**Shimmer Overlay** (Premium Moments)
- Linear: `rgba(255, 255, 255, 0.0)` → `rgba(255, 255, 255, 0.1)` → `rgba(255, 255, 255, 0.0)`
- Usage: Loading states, appreciation animations, premium badges

### Shadow System (CRITICAL for Museum Gallery Effect)

**This is THE KEY to the elevated look. Shadows create depth on the grey gallery wall.**

**Elevation Level 1** (Subtle Lift)
```
box-shadow: 0px 6px 16px rgba(0, 0, 0, 0.4),
            0px 3px 6px rgba(0, 0, 0, 0.3);
```
Usage: Small cards, buttons, inputs
Why: Creates gentle separation from gallery wall

**Elevation Level 2** (Standard Cards - MOST COMMON)
```
box-shadow: 0px 12px 32px rgba(0, 0, 0, 0.5),
            0px 6px 12px rgba(0, 0, 0, 0.4);
```
Usage: Product cards, navigation bars, standard content
Why: This is the "product on pedestal" look from your inspo

**Elevation Level 3** (Featured Content)
```
box-shadow: 0px 20px 48px rgba(0, 0, 0, 0.6),
            0px 10px 20px rgba(0, 0, 0, 0.5);
```
Usage: Swipe deck cards, featured items, hero content
Why: Maximum drama, "spotlight on masterpiece" effect

**Elevation Level 4** (Critical Modals)
```
box-shadow: 0px 32px 64px rgba(0, 0, 0, 0.7),
            0px 16px 32px rgba(0, 0, 0, 0.6);
```
Usage: Full-screen overlays, critical actions
Why: Highest priority content

**Shadow Color Note:**
On the #4A4A4A gallery wall background, black shadows at these opacities create the rich depth you see in the inspiration images. The medium grey background is essential - shadows don't show well on pure black.

### Color Usage Rules

**Do's:**
✅ Use gallery wall grey (#4A4A4A) as THE primary background for main app screens
✅ Use heavy, dramatic shadows to create depth and darkness
✅ Let imagery provide color - UI stays neutral
✅ Use deep blacks (#1A1A1A, #0D0D0D) ONLY for shadows and depth layers
✅ Think "spotlit content on dim gallery wall" not "dark mode"
✅ Use white/light cards that float above the grey background
✅ Use gold accents VERY sparingly (special moments only)

**Don'ts:**
❌ Never use pure black (#000000) anywhere
❌ Don't make the entire background deep black - that kills the shadow effect
❌ Avoid bright, saturated colors in UI (let products provide color)
❌ Don't use warm tones in backgrounds (stay cool/neutral grey)
❌ Never sacrifice the gallery wall grey for "darker is better"
❌ Avoid color gradients in UI elements (use shadow gradients instead)

**The Key Insight:**
The "dark, elevated, museum feel" from your inspiration images comes from **medium grey backgrounds + heavy shadows**, NOT from making everything black. The grey is the gallery wall, the shadows create the drama.

---

## 4. TYPOGRAPHY

### Font Families

**Display Font (Headings & Key Moments)**
- **Primary**: `Cormorant Garamond` (elegant, editorial serif)
- **Fallback**: `'Playfair Display', 'Georgia', 'Times New Roman', serif`
- **Weight**: Light (300), Regular (400), Medium (500), SemiBold (600)
- **Characteristics**: Refined, editorial, museum-quality, highly legible
- **Usage**: Hero titles, product names, section headers, artisan names

**Alternative Display (if Cormorant unavailable)**
- **Primary**: `Playfair Display`
- **Usage**: Same as above

**Body Font (Interface & Content)**
- **Primary**: `Inter`
- **Fallback**: `'SF Pro Display', -apple-system, 'Segoe UI', system-ui, sans-serif`
- **Weight**: Regular (400), Medium (500), SemiBold (600)
- **Characteristics**: Clean, modern, excellent screen legibility
- **Usage**: Body text, UI labels, buttons, forms, captions

**Monospace (Technical Details)**
- **Primary**: `JetBrains Mono`
- **Fallback**: `'Courier New', monospace`
- **Weight**: Regular (400)
- **Usage**: Product IDs, technical specs, dimensions (sparingly)

### Typography Scale

**Mobile (Default)**

```
H1 (Hero Title):
- Font: Cormorant Garamond
- Size: 40px (2.5rem)
- Weight: 300 (Light)
- Line Height: 1.1 (44px)
- Letter Spacing: -1px
- Color: #FFFFFF
- Usage: Landing screens, hero moments, primary page titles

H2 (Section Header):
- Font: Cormorant Garamond
- Size: 32px (2rem)
- Weight: 400 (Regular)
- Line Height: 1.2 (38.4px)
- Letter Spacing: -0.5px
- Color: #FFFFFF
- Usage: Section titles, product names in detail view

H3 (Subsection):
- Font: Cormorant Garamond
- Size: 24px (1.5rem)
- Weight: 500 (Medium)
- Line Height: 1.3 (31.2px)
- Letter Spacing: -0.3px
- Color: #FFFFFF or #9A9A9A
- Usage: Card titles, smaller headers

H4 (Label Header):
- Font: Inter
- Size: 18px (1.125rem)
- Weight: 600 (SemiBold)
- Line Height: 1.4 (25.2px)
- Letter Spacing: 0.5px (uppercase tracking)
- Color: #9A9A9A
- Text Transform: UPPERCASE
- Usage: Category labels, section dividers

Body Large:
- Font: Inter
- Size: 18px (1.125rem)
- Weight: 400 (Regular)
- Line Height: 1.6 (28.8px)
- Letter Spacing: 0px
- Color: #F8F8F8
- Usage: Product descriptions, important body text

Body Regular:
- Font: Inter
- Size: 16px (1rem)
- Weight: 400 (Regular)
- Line Height: 1.6 (25.6px)
- Letter Spacing: 0px
- Color: #FFFFFF (80% opacity → rgba(255,255,255,0.8))
- Usage: Standard body text, descriptions

Body Small:
- Font: Inter
- Size: 14px (0.875rem)
- Weight: 400 (Regular)
- Line Height: 1.5 (21px)
- Letter Spacing: 0px
- Color: #9A9A9A
- Usage: Captions, metadata, secondary information

Caption:
- Font: Inter
- Size: 12px (0.75rem)
- Weight: 500 (Medium)
- Line Height: 1.4 (16.8px)
- Letter Spacing: 0.5px
- Color: #9A9A9A (70% opacity)
- Usage: Timestamps, small labels, legal text

Button Text:
- Font: Inter
- Size: 16px (1rem)
- Weight: 600 (SemiBold)
- Line Height: 1.2 (19.2px)
- Letter Spacing: 0.5px
- Color: #FFFFFF or #1A1A1A (depending on button style)
- Usage: All button labels

Price Display:
- Font: Cormorant Garamond
- Size: 28px (1.75rem)
- Weight: 600 (SemiBold)
- Line Height: 1.2
- Letter Spacing: -0.5px
- Color: #FFFFFF or #D4A574 (gold for emphasis)
- Usage: Product prices, premium indicators
```

**Tablet/Desktop Adjustments**

```
H1: 56px (3.5rem) → Line Height: 1.1
H2: 40px (2.5rem) → Line Height: 1.2
H3: 28px (1.75rem) → Line Height: 1.3
Body Large: 20px (1.25rem)
Body Regular: 18px (1.125rem)
```

### Typography Rules

**Do's:**
✅ Use Cormorant Garamond for ALL display typography (elegance)
✅ Use Inter for all body text and UI (clarity)
✅ Maintain generous line height (1.6) for readability on dark backgrounds
✅ Use light/regular weights for large text (more refined)
✅ Use white/light grey for all text on dark backgrounds

**Don'ts:**
❌ Never use text smaller than 12px (accessibility + dark background legibility)
❌ Avoid heavy/bold weights for display text (too harsh on dark)
❌ Don't use more than 2 font families on a single screen
❌ Never set line height below 1.2 (crucial for dark UI readability)
❌ Avoid medium grey text on medium grey backgrounds (contrast!)

---

## 5. LAYOUT & GRID SYSTEM

### Grid Structure

**Mobile (320px - 767px)**
- Container Max Width: 100%
- Padding: 20px (left/right) - slightly wider for dark UI breathing room
- Columns: 4-column grid
- Gutter: 16px between columns
- Margin: 20px (outer margins)

**Tablet (768px - 1023px)**
- Container Max Width: 100%
- Padding: 32px (left/right)
- Columns: 8-column grid
- Gutter: 24px
- Margin: 32px

**Desktop (1024px+)**
- Container Max Width: 1440px (centered) - wider for immersive feel
- Padding: 48px (left/right)
- Columns: 12-column grid
- Gutter: 32px
- Margin: Auto (centered container)

### Spacing System (8px Base Unit)

**Zariya uses an 8px base spacing system:**

```
Space Scale:
- 4px:  0.25rem → Micro spacing (minimal use)
- 8px:  0.5rem  → XS (tight elements)
- 12px: 0.75rem → S (compact groups)
- 16px: 1rem    → M (standard spacing)
- 24px: 1.5rem  → L (comfortable spacing) ← PREFERRED DEFAULT
- 32px: 2rem    → XL (section spacing)
- 48px: 3rem    → XXL (major sections)
- 64px: 4rem    → XXXL (hero spacing)
- 80px: 5rem    → XXXXL (dramatic separation)
```

**Usage Guidelines (Dark UI Specific):**
- **Component Padding**: 24px (more breathing room on dark)
- **Card Padding**: 24-32px (generous on dark backgrounds)
- **Section Gaps**: 48px (increased for visual separation)
- **Page Margins**: 20px mobile, 32px tablet, 48px desktop
- **Icon-Text Gap**: 12px (slightly increased for clarity)
- **Button Padding**: 16px vertical, 32px horizontal (larger for prominence)

### Layout Patterns

**Pattern 1: Full-Bleed Immersive (Primary)**
- Content edge-to-edge with strategic padding
- Images bleed to screen edges
- Floating UI elements over imagery
- Maximum drama and immersion

**Pattern 2: Centered Gallery View**
- Content centered with generous dark margins
- Cards float in space
- Spotlight effect on content
- Museum wall aesthetic

**Pattern 3: Grid Gallery (Category Browse)**
- 2-column mobile, 3-column tablet, 4-column desktop
- Equal-height cards with consistent shadows
- Generous gaps between cards (24-32px)
- Hover/tap reveals more info

**Pattern 4: Swipe Deck (Discover)**
- Full-screen cards
- Minimal UI chrome
- Content is the interface
- Smooth, fluid transitions

### Responsive Breakpoints

```css
/* Mobile First Approach - Dark UI Optimized */
Mobile:  320px - 767px   (base styles, focus on touch)
Tablet:  768px - 1023px  (@media min-width: 768px)
Desktop: 1024px - 1439px (@media min-width: 1024px)
Large:   1440px+         (@media min-width: 1440px)
```

---

## 6. UI COMPONENTS SPECIFICATIONS

### 6.1 Buttons

**Primary Button (Call-to-Action)**
```
Visual:
- Background: #FFFFFF (White)
- Text: #1A1A1A (Dark Charcoal), Inter SemiBold, 16px
- Height: 52px (mobile), 56px (desktop)
- Padding: 16px vertical, 32px horizontal
- Border Radius: 28px (fully rounded/pill shape)
- Border: None
- Shadow: 0px 8px 24px rgba(0, 0, 0, 0.4),
          0px 4px 8px rgba(0, 0, 0, 0.3)

States:
- Hover: Background → #F0F0F0
         Shadow → 0px 12px 32px rgba(0, 0, 0, 0.5)
         Transform → translateY(-2px)
- Active: Background → #E0E0E0, Scale → 0.98
- Disabled: Background → #404040, Text → #9A9A9A, No shadow
- Loading: Show white spinner, disable interaction

Usage: Primary CTAs (Publish, Checkout, Continue)
```

**Secondary Button (Alternate Action)**
```
Visual:
- Background: Transparent
- Text: #FFFFFF, Inter SemiBold, 16px
- Height: 52px
- Padding: 16px vertical, 32px horizontal
- Border Radius: 28px
- Border: 2px solid rgba(255, 255, 255, 0.3)
- Shadow: None

States:
- Hover: Background → rgba(255, 255, 255, 0.1)
         Border → 2px solid rgba(255, 255, 255, 0.5)
- Active: Background → rgba(255, 255, 255, 0.15), Scale → 0.98
- Disabled: Border → rgba(255, 255, 255, 0.1), Text → #9A9A9A

Usage: Secondary actions (Cancel, Back, Skip)
```

**Ghost Button (Minimal Action)**
```
Visual:
- Background: Transparent
- Text: #FFFFFF, Inter Medium, 16px
- Height: Auto (inline)
- Padding: 12px vertical, 16px horizontal
- Border: None
- Underline: 1px, appears on hover

States:
- Hover: Text → rgba(255, 255, 255, 0.7)
         Underline visible
- Active: Text → rgba(255, 255, 255, 0.5)

Usage: Inline actions (View More, Edit, Details)
```

**Icon Button (Utility)**
```
Visual:
- Background: rgba(255, 255, 255, 0.1) (subtle glass)
- Size: 48px × 48px (tap target)
- Border Radius: 50% (circle) or 24px (rounded square)
- Icon Size: 24px
- Icon Color: #FFFFFF
- Shadow: 0px 4px 12px rgba(0, 0, 0, 0.3)
- Backdrop Filter: blur(10px) (glassmorphism)

States:
- Hover: Background → rgba(255, 255, 255, 0.2)
- Active: Scale → 0.95

Usage: Back button, wishlist, menu, close
```

### 6.2 Cards

**Product Card (Grid Gallery View)**
```
Visual:
- Background: Image (full coverage) with dark gradient overlay
- Width: Responsive (fills grid column)
- Aspect Ratio: 3:4 (portrait) - better for product showcase
- Border Radius: 20px (more pronounced than previous)
- Border: None
- Shadow: 0px 8px 24px rgba(0, 0, 0, 0.35),
          0px 4px 8px rgba(0, 0, 0, 0.25)
- Padding: 0px (image edge-to-edge)

Structure:
┌─────────────────────────┐
│                         │
│                         │
│    PRODUCT IMAGE        │ → Full coverage, aspect 3:4
│                         │
│                         │
│   ┌──────────────────┐  │
│   │ Gradient Overlay │  │
│   │                  │  │ → Bottom gradient for text
│   │ Product Name     │  │ → H3, White, 2 lines max
│   │ ₹ Price          │  │ → Cormorant, Bold, White/Gold
│   │ Artisan • 📍     │  │ → Caption, White 70%
│   └──────────────────┘  │
│         [❤️ 23]          │ → Floating top-right corner
└─────────────────────────┘

Gradient Overlay (Bottom):
- From: rgba(13, 13, 13, 0) at 40% from top
- To: rgba(13, 13, 13, 0.95) at 100%
- Height: 50% of card

States:
- Hover (desktop): Shadow → 0px 16px 48px rgba(0, 0, 0, 0.5)
                   Transform → translateY(-8px)
                   Transition → 300ms ease-out
- Pressed (mobile): Scale → 0.97

Usage: Home feed, category browse, search results
```

**Swipe Deck Card (Discover Mode)**
```
Visual:
- Background: Full-screen image with dynamic gradient
- Width: 100vw - 40px (20px margin each side)
- Height: 75vh (increased for more immersion)
- Border Radius: 32px (more dramatic)
- Shadow: 0px 24px 64px rgba(0, 0, 0, 0.55),
          0px 12px 24px rgba(0, 0, 0, 0.45)
- Image: Full-bleed, slightly parallax on drag

Structure:
┌──────────────────────────────┐
│                              │
│                              │
│                              │
│      FULL IMAGE              │ → Hero image, full coverage
│                              │
│                              │
│                              │
│    ┌──────────────────────┐  │
│    │ Vignette Gradient    │  │
│    │                      │  │
│    │ Product Name         │  │ → H1, White, Bold
│    │ ₹ 2,500             │  │ → Large, Gold/White
│    │                      │  │
│    │ Artisan Name         │  │ → H3, White 90%
│    │ 📍 Location          │  │ → Caption, White 70%
│    │                      │  │
│    │ "Story snippet that  │  │
│    │  draws you in..."    │  │ → Body Small, White 60%
│    │                      │  │
│    └──────────────────────┘  │
└──────────────────────────────┘

Gradient Overlay (Multi-layer):
1. Radial vignette from center
2. Bottom linear gradient for text
3. Top subtle gradient for gestures

Gesture Indicators (First 2-3 Cards):
- Minimal, elegant icons
- White with subtle drop shadow
- Fade in/out based on drag direction
- Left: "Hide" icon (top-left)
- Right: "Cart" icon (top-right)
- Up: "Save" icon (top-center)
- Long Press: Expanding heart animation (center)

Card Stack Effect:
- Next 2 cards visible behind at 95% and 90% scale
- Slight offset and reduced opacity
- Creates depth and anticipation

Physics:
- Smooth spring animation (tension: 300, friction: 30)
- Rotation follows drag angle (max ±15°)
- Snap back if drag < 40% screen width
- Accelerate out if drag > 40%

Usage: Primary discovery interface
```

**Artisan Profile Card**
```
Visual:
- Background: #2C2C2C (Slate Grey) or subtle gradient
- Border Radius: 16px
- Border: 1px solid rgba(255, 255, 255, 0.1)
- Shadow: 0px 4px 12px rgba(0, 0, 0, 0.3)
- Padding: 20px

Structure:
┌─────────────────────────────┐
│ ┌──────┐                    │
│ │      │  Artisan Name      │ → Avatar + Name
│ │ 👤   │  Potter            │ → H3, White
│ └──────┘  20 years exp      │ → Caption, Grey
│                              │
│ 📍 Jaipur, Rajasthan        │ → Location
│                              │
│ "Master of blue pottery,    │ → Bio snippet
│  third generation..."        │ → Body Small
│                              │
│ ┌──────────┐  ┌───────────┐│
│ │ 156 Works│  │ ⭐ 4.9    ││ → Stats
│ └──────────┘  └───────────┘│
│                              │
│ [Follow] [View Profile →]   │ → Action buttons
└─────────────────────────────┘

Avatar:
- Size: 64px
- Border: 2px solid rgba(255, 255, 255, 0.2)
- Shadow: 0px 2px 8px rgba(0, 0, 0, 0.3)

Usage: Artisan suggestions, featured artisans
```

### 6.3 Forms

**Text Input**
```
Visual:
- Background: rgba(255, 255, 255, 0.05) (very subtle)
- Width: 100% (responsive)
- Height: 56px (single-line), Auto (multi-line)
- Border Radius: 16px
- Border: 1.5px solid rgba(255, 255, 255, 0.15)
- Padding: 16px 20px
- Font: Inter Regular, 16px
- Text Color: #FFFFFF
- Placeholder Color: rgba(255, 255, 255, 0.4)
- Backdrop Filter: blur(8px) (subtle glass effect)

States:
- Focus: Border → 2px solid rgba(255, 255, 255, 0.5)
         Background → rgba(255, 255, 255, 0.08)
         Shadow → 0px 0px 0px 4px rgba(255, 255, 255, 0.08)
- Error: Border → 2px solid #8B4049 (burgundy)
         Background → rgba(139, 64, 73, 0.1)
- Disabled: Background → rgba(255, 255, 255, 0.02)
           Text → rgba(255, 255, 255, 0.3)
- Success: Border → 2px solid #8B9D83 (sage)

Label:
- Font: Inter Medium, 14px
- Color: rgba(255, 255, 255, 0.7)
- Margin Bottom: 8px
- Required Indicator: "*" in #8B4049

Helper Text / Error Message:
- Font: Inter Regular, 12px
- Color: rgba(255, 255, 255, 0.5) (helper)
         #8B4049 (error)
- Margin Top: 6px

Usage: All text inputs, email, phone, address
```

**Select Dropdown**
```
Visual:
- Same as Text Input
- Right Icon: Chevron down (▼), 20px, white
- Options Dropdown:
  - Background: #2C2C2C with backdrop blur
  - Border Radius: 16px
  - Shadow: 0px 16px 48px rgba(0, 0, 0, 0.5)
  - Max Height: 320px (scrollable)
  - Option Padding: 16px 20px
  - Option Hover: Background → rgba(255, 255, 255, 0.1)

Usage: Language selection, filters, categories
```

**Checkbox**
```
Visual:
- Size: 24px × 24px (larger for dark UI visibility)
- Border Radius: 6px
- Border: 2px solid rgba(255, 255, 255, 0.3)
- Background: Transparent

States:
- Checked: Background → #FFFFFF
           Border → #FFFFFF
           Checkmark (✓) → #1A1A1A, Bold
- Hover: Border → rgba(255, 255, 255, 0.5)
- Disabled: Border → rgba(255, 255, 255, 0.1)

Label: Body Small (14px), white, 12px left margin

Usage: Terms acceptance, filters, multi-select
```

**Toggle Switch**
```
Visual:
- Width: 56px, Height: 32px (larger for visibility)
- Border Radius: 16px (fully rounded)
- Background: rgba(255, 255, 255, 0.2) (off)
              #FFFFFF (on)
- Knob: 28px circle, #1A1A1A (on) or #FFFFFF (off)
- Knob Position: 2px from edge

States:
- On: Knob slides to right, Background → #FFFFFF
- Off: Knob slides to left, Background → rgba(255, 255, 255, 0.2)
- Disabled: Opacity → 0.4

Transition: 200ms ease-out

Usage: Settings toggles, preferences
```

### 6.4 Navigation

**Bottom Navigation Bar (Mobile)**
```
Visual:
- Position: Fixed bottom
- Background: #1A1A1A with 95% opacity + backdrop blur(20px)
- Height: 72px + safe area padding
- Border Top: 1px solid rgba(255, 255, 255, 0.1)
- Shadow: 0px -4px 16px rgba(0, 0, 0, 0.3)
- Safe Area Padding: Bottom (iOS notch)

Layout (4 Tabs):
┌──────┬──────┬──────┬──────┐
│  🏛️  │  📂  │  ✨  │  👤  │
│ Home │ Cat. │ Disc │ Prof │
└──────┴──────┴──────┴──────┘

Each Tab:
- Width: 25% (equal distribution)
- Padding: 12px
- Icon Size: 28px (larger for dark UI)
- Label: Caption (12px), white

States:
- Active: Icon → #FFFFFF
         Label → #FFFFFF (SemiBold)
         Glow effect → box-shadow: 0px 0px 16px rgba(255, 255, 255, 0.3)
- Inactive: Icon → rgba(255, 255, 255, 0.5)
           Label → rgba(255, 255, 255, 0.5)
- Tap: Scale → 0.92, Haptic feedback

Backdrop blur creates sophisticated frosted glass effect

Usage: Main app navigation
```

**Top Navigation Bar (Header)**
```
Visual:
- Position: Fixed top or sticky
- Background: Transparent → rgba(26, 26, 26, 0.95) on scroll
- Height: 64px + safe area padding
- Border Bottom: None (transparent) → 1px rgba(255, 255, 255, 0.1) on scroll
- Shadow: None → 0px 4px 16px rgba(0, 0, 0, 0.3) on scroll
- Backdrop Filter: blur(20px) when scrolled

Layout:
┌─────────────────────────────────┐
│ [←]   Page Title         [⋮]   │
└─────────────────────────────────┘

Elements:
- Back Button: 48px circle, white icon, glass background
- Title: H3 (20px), white, centered or left-aligned
- Action Button: 48px circle, white icon, glass background

Glass Button Style:
- Background: rgba(255, 255, 255, 0.1)
- Backdrop Filter: blur(10px)
- Border: 1px solid rgba(255, 255, 255, 0.15)
- Shadow: 0px 4px 12px rgba(0, 0, 0, 0.3)

States:
- Transparent Mode: Over imagery, full transparency
- Solid Mode: Scrolled state, dark background visible

Usage: All pages with back navigation
```

**Category Navigation (Gallery Grid)**
```
Visual:
- Background: #1A1A1A
- Padding: 32px 20px
- Scrollable: Vertical scroll
- Width: 100%

Grid Layout:
- Mobile: 2 columns
- Tablet: 3 columns
- Desktop: 4 columns
- Gap: 24px

Category Card:
┌──────────────┐
│              │
│   Category   │ → Image with overlay
│    Image     │
│              │
├──────────────┤
│ Category     │ → Label underneath
│   Name       │
└──────────────┘

Card Visual:
- Aspect Ratio: 1:1 (square)
- Border Radius: 20px
- Shadow: 0px 8px 24px rgba(0, 0, 0, 0.35)
- Overlay: rgba(13, 13, 13, 0.3) → rgba(13, 13, 13, 0.6)
- Text: H3, White, centered, inside card

States:
- Hover: Shadow → 0px 12px 32px rgba(0, 0, 0, 0.5)
         Transform → scale(1.02)
         Overlay lightens slightly
- Active: Scale → 0.98

Usage: Category browse page
```

### 6.5 Modals & Overlays

**Modal Dialog**
```
Visual:
- Background: #2C2C2C (Slate Grey)
- Width: 90vw (max 480px)
- Border Radius: 24px
- Shadow: 0px 24px 64px rgba(0, 0, 0, 0.6),
          0px 12px 24px rgba(0, 0, 0, 0.5)
- Padding: 32px
- Backdrop: rgba(0, 0, 0, 0.85) (very dark overlay)
- Backdrop Filter: blur(8px)

Structure:
┌───────────────────────────┐
│ [✕]                       │ → Close (top-right)
│                           │
│ Modal Title (H2)          │ → White text
│                           │
│ Content area...           │ → White/grey text
│                           │
│ [Cancel] [Confirm]        │ → Action buttons
└───────────────────────────┘

Animations:
- Enter: Scale from 0.9 → 1.0, Fade in (250ms)
         Backdrop fade in (200ms)
- Exit: Scale to 0.95, Fade out (200ms)

Usage: Confirmations, warnings, forms
```

**Bottom Sheet**
```
Visual:
- Background: #2C2C2C
- Border Radius: 32px 32px 0px 0px (top corners)
- Shadow: 0px -8px 32px rgba(0, 0, 0, 0.5)
- Handle: 40px wide, 4px tall, rgba(255, 255, 255, 0.3), centered (12px from top)
- Max Height: 85vh
- Padding: 32px 20px

Animations:
- Enter: Slide up from bottom (300ms spring)
- Exit: Slide down (250ms ease-in)
- Drag: Follow finger with spring physics

Usage: Filters, sorting, options, forms
```

**Toast Notification**
```
Visual:
- Background: rgba(255, 255, 255, 0.95) (inverted for dark UI)
- Text: #1A1A1A (Dark), Inter Medium, 15px
- Width: Auto (max 90vw)
- Height: 56px
- Border Radius: 28px (pill)
- Shadow: 0px 8px 24px rgba(0, 0, 0, 0.4)
- Padding: 16px 24px
- Position: Top-center, 80px from top (below header)
- Backdrop Filter: blur(12px)

Icon (Optional):
- Size: 24px
- Color: Based on type
- Position: 8px left of text

Types:
- Success: Green icon (✓)
- Error: Red icon (✕)
- Info: Info icon (ⓘ)
- Default: No icon

Animations:
- Enter: Slide down + Fade in + Scale (250ms)
- Exit: Fade out + slight slide up (200ms) after 3s
- Auto-dismiss: 3 seconds

Usage: Feedback messages, confirmations
```

### 6.6 Images & Media

**Product Image (Hero)**
```
Visual:
- Aspect Ratio: 3:4 (portrait), 1:1 (square), 16:9 (landscape)
- Border Radius: 20px (in cards), 0px (full-screen)
- Object Fit: Cover (no distortion)
- Loading: Dark shimmer (subtle animated gradient)
- Placeholder: #2C2C2C with shimmer effect

Optimization:
- Format: WebP (fallback to JPG)
- Sizes: 480px, 800px, 1200px, 1600px
- Lazy Load: Images below fold
- Compression: 85% quality
- Progressive: Yes

Overlay Treatment (When Text Present):
- Always use gradient overlay for text legibility
- Vignette effect from edges
- Adaptive brightness based on image

Usage: Product cards, detail pages, swipe deck
```

**Artisan Avatar**
```
Visual:
- Size: 48px (small), 64px (medium), 96px (large)
- Border Radius: 50% (circle)
- Border: 2px solid rgba(255, 255, 255, 0.2)
- Shadow: 0px 4px 12px rgba(0, 0, 0, 0.3)
- Placeholder: Initials on gradient background (#2C2C2C → #404040)

Usage: Artisan profiles, product attribution
```

**Icon System**
```
Visual:
- Size: 20px (small), 24px (medium), 28px (large), 32px (XL)
- Stroke Width: 2px (standard), 2.5px (bold emphasis)
- Style: Rounded corners (6px), consistent stroke
- Color: #FFFFFF (primary), rgba(255, 255, 255, 0.7) (secondary)
- Library: Lucide Icons (outlined, consistent style)

Common Icons:
- Home: 🏛️ (gallery/museum icon)
- Categories: 📂
- Discover: ✨
- Profile: 👤
- Cart: 🛒
- Wishlist: ❤️ (outlined → filled animation)
- Search: 🔍
- Location: 📍
- Appreciate: ❤️ (with particle burst)
- Back: ← (arrow-left)
- Close: ✕ (x-mark)
- Menu: ☰
- More: ⋮

All icons should have subtle drop shadow on dark:
box-shadow: 0px 2px 4px rgba(0, 0, 0, 0.3)

Usage: Navigation, buttons, inline labels
```

### 6.7 Animations & Transitions

**Page Transitions**
```
- Duration: 350ms (slightly slower for premium feel)
- Easing: cubic-bezier(0.4, 0.0, 0.2, 1) [ease-out]
- Direction: Right-to-left for forward

Types:
- Slide: New page slides in with fade
- Cross-Fade: Elegant crossfade (300ms)
- Scale: Slight scale effect (0.95 → 1.0) for modals

Usage: All page navigations
```

**Micro-interactions**
```
Button Press:
- Scale: 0.96 (4% shrink - more noticeable on dark)
- Duration: 120ms
- Easing: ease-out

Heart Animation (Appreciation):
- Scale: 1.0 → 1.4 → 1.0
- Duration: 500ms
- Particles: Small hearts burst outward (white/gold)
- Glow: Radial white glow behind heart
- Color transition: White → Gold

Card Swipe (Physics-Based):
- Drag: 1:1 finger tracking
- Rotation: ±15° max based on drag angle
- Snap Back: Spring animation (tension: 350, friction: 35)
- Swipe Out: Accelerate in direction (250ms)
- Next Card: Scale 0.92 → 1.0, Fade opacity 0.7 → 1.0 (300ms)

Loading States:
- Spinner: Circular, white, smooth rotation
- Size: 28px (small), 48px (large)
- Duration: 1200ms per rotation
- Shadow: Subtle drop shadow

Skeleton Loaders:
- Background: #2C2C2C
- Shimmer: White gradient sweep (slower, 2s loop)
- Opacity: Shimmer at 10% opacity max
- Shape: Matches content (rounded rectangles)

Hover States (Desktop):
- Transform: translateY(-4px to -8px) - floating effect
- Shadow: Increase shadow elevation
- Duration: 250ms ease-out
- Scale: 1.02 for cards

Focus States:
- Outline: 2px solid rgba(255, 255, 255, 0.5)
- Offset: 4px
- Glow: 0px 0px 0px 4px rgba(255, 255, 255, 0.2)

Usage: All interactive elements
```

**Gesture Feedback**
```
Haptic Feedback (Mobile):
- Light: Selection, toggle
- Medium: Button press, success
- Heavy: Error, important action

Visual Feedback:
- Always pair haptic with visual change
- Use ripple effect for taps on dark backgrounds
- Ripple: White at 20% opacity, expanding circle

Drag Feedback:
- Resistance at edges (rubber band effect)
- Visual indicators fade in based on drag distance
- Smooth spring physics throughout

Usage: All touch interactions
```

---

## 7. PAGE-SPECIFIC DESIGNS

### 7.1 Authentication / Welcome Screen

**Layout:**
```
┌─────────────────────────────────┐
│                                 │
│      [Animated Particle BG]     │ → Subtle moving dots/particles
│                                 │
│                                 │
│         [Zariya Logo]           │ → Large, white, elegant
│                                 │
│    "Discover Craftsmanship"     │ → Tagline, H3, white
│    "Elevated"                   │
│                                 │
│                                 │
│  ┌───────────────────────────┐  │
│  │                           │  │
│  │   [Hero Product Image]    │  │ → Floating card with shadow
│  │   Subtle rotation/3D      │  │
│  │                           │  │
│  └───────────────────────────┘  │
│                                 │
│                                 │
│  [ Continue with Google ]       │ → White button
│                                 │
│  Continue as Guest              │ → Ghost button
│                                 │
│  Terms & Privacy                │ → Caption, grey
│                                 │
└─────────────────────────────────┘
```

**Design Notes:**
- Deep charcoal background (#1A1A1A)
- Animated floating particles (subtle, white, 20% opacity)
- Hero image has pronounced shadow and subtle animation
- Minimal text, maximum visual impact
- Smooth fade-in animation on load

---

### 7.2 Language Selection

**Layout:**
```
┌─────────────────────────────────┐
│  [←] Choose Your Language       │ → Header
│                                 │
│  ┌──────────┐  ┌──────────┐    │
│  │          │  │          │    │
│  │  हिंदी   │  │ English  │    │ → Large cards
│  │          │  │          │    │   2 per row
│  │   🇮🇳     │  │   🇬🇧     │    │   With flag
│  └──────────┘  └──────────┘    │
│                                 │
│  ┌──────────┐  ┌──────────┐    │
│  │  தமிழ்   │  │  తెలుగు  │    │
│  │   🇮🇳     │  │   🇮🇳     │    │
│  └──────────┘  └──────────┘    │
│                                 │
│  [Continue]                     │ → Primary button
│                                 │
└─────────────────────────────────┘
```

**Design Notes:**
- Dark background with card grid
- Each card: #2C2C2C background, white text, subtle shadow
- Selected card: White border (2px), slight glow effect
- Cards have hover state (scale 1.02)
- Smooth grid layout with 24px gaps
- Language name in native script, prominent

---

### 7.3 Home Feed (Buyer - Gallery View)

**Background: #4A4A4A Gallery Wall Grey - THIS IS KEY!**

**Layout:**
```
┌─────────────────────────────────┐
│  Zariya    [🔍] [🛒]            │ → White card header
│  (on #4A4A4A grey background)   │   with shadow
│                                 │
│  ┌──────────────────────────┐  │
│  │ WHITE/IMAGE CARD         │  │ → White background
│  │ HERO BANNER              │  │   OR image
│  │ "Curated Collection"     │  │   HEAVY shadow
│  │ [Explore →]              │  │   FLOATS above grey
│  └──────────────────────────┘  │
│    ▼▼▼▼ Deep Shadow ▼▼▼▼       │ ← Creates depth!
│                                 │
│  TRENDING NOW                   │ → White text on grey
│                                 │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐  │
│  │    │ │    │ │    │ │    │  │ → White cards
│  │Img │ │Img │ │Img │ │Img │  │   with images
│  │₹2.5│ │₹3.8│ │₹1.9│ │₹4.2│  │   Level 2 shadows
│  └────┘ └────┘ └────┘ └────┘  │
│   ▼▼     ▼▼     ▼▼     ▼▼     │ ← Shadows on grey!
│                                 │
│  FEATURED ARTISANS              │
│                                 │
│  ┌───────────────────────────┐ │ → White card
│  │ 👤 Name • Location        │ │   floats above
│  │ "Master Potter, 25 years" │ │   with Level 2 shadow
│  │ [View Profile →]          │ │
│  └───────────────────────────┘ │
│    ▼▼▼▼▼▼▼▼▼▼▼▼▼▼▼▼▼▼▼▼▼▼    │
│                                 │
│  DISCOVER BY CATEGORY           │
│                                 │
│  ┌────┐ ┌────┐ ┌────┐          │
│  │ 🏺 │ │ 🧺 │ │ 💍 │          │ → Each card floats
│  │Pot │ │Bsk │ │Jwl │          │   with shadow
│  └────┘ └────┘ └────┘          │
│   ▼▼     ▼▼     ▼▼             │
└─────────────────────────────────┘
 ↑                               ↑
#4A4A4A = The Gallery Wall (Base)
Shadows = The Darkness & Depth
Cards = Spotlit Content Floating Above
```

**Design Notes:**
- **Background**: #4A4A4A throughout (gallery wall)
- **Every card**: White or image-based, Level 2 shadows
- **Shadows**: Create all the depth and darkness
- **Effect**: "Spotlit artworks floating in a dim gallery"
- Vertical scroll with horizontal scroll sections
- Each section separated by 48-64px spacing
- Section headers: Small caps, gold or light grey, left-aligned
- Hero banner: Auto-carousel, 6s interval, smooth fade
- All cards have pronounced shadows (Elevation Level 2)
- Lazy load all images below fold
- Pull-to-refresh with elegant animation

---

### 7.4 Swipe Discover Deck (Primary Discovery)

**Layout:**
```
┌─────────────────────────────────┐
│  [←]                  [Filter]  │ → Minimal glass buttons
│                                 │
│  ┌───────────────────────────┐ │
│  │                           │ │
│  │                           │ │
│  │                           │ │
│  │     PRODUCT IMAGE          │ │ → Full-bleed hero image
│  │     (Draggable)           │ │   Parallax subtle movement
│  │                           │ │
│  │                           │ │
│  │                           │ │
│  │                           │ │
│  │  ┌─────────────────────┐ │ │
│  │  │ Vignette Gradient   │ │ │ → Bottom content overlay
│  │  │                     │ │ │
│  │  │ Handwoven Basket    │ │ │ → H1, white, bold
│  │  │ ₹ 2,500            │ │ │ → Large, gold
│  │  │                     │ │ │
│  │  │ Meera Singh         │ │ │ → H3, white 90%
│  │  │ 📍 Jaipur          │ │ │ → Caption, white 70%
│  │  │                     │ │ │
│  │  │ "Traditional basket │ │ │ → Story snippet
│  │  │  weaving technique  │ │ │   Body Small, white 60%
│  │  │  passed through..." │ │ │
│  │  │                     │ │ │
│  │  └─────────────────────┘ │ │
│  └───────────────────────────┘ │
│                                 │
│                                 │
│         [Undo ↺]                │ → Ghost button, 5s timer
│                                 │
│  [Gesture Hints - First 3]     │
│  ← Hide  ↑ Save  → Cart        │ → Fade after use
│                                 │
└─────────────────────────────────┘
```

**Design Notes:**
- Card occupies 75vh, 20px margins all around
- Next 2 cards visible behind (stacked effect)
- Smooth physics-based dragging with rotation
- Swipe threshold: 40% of screen width
- Preload next 5 cards for performance
- Haptic feedback on:
  - Drag start (light)
  - Gesture threshold reached (medium)
  - Action completed (heavy)
- Gesture hints:
  - Show on first 3 cards only
  - Fade out after 2 seconds of inactivity
  - Reappear briefly if user seems hesitant
- Undo button:
  - Appears for 5 seconds after action
  - Brings back previous card with animation
- Background: Pure dark (#0D0D0D) for maximum focus

---

### 7.5 Product Detail Page (Gallery Exhibition)

**Layout:**
```
┌─────────────────────────────────┐
│  [←]                       [❤️] │ → Floating glass buttons
│                                 │
│  ┌───────────────────────────┐ │
│  │                           │ │
│  │                           │ │
│  │      HERO IMAGE           │ │ → Full-width, no radius
│  │      Swipeable Gallery    │ │   Smooth transitions
│  │                           │ │
│  └───────────────────────────┘ │
│  ○ ● ○ ○                       │ → Image indicators
│                                 │
│                                 │
│  ┌───────────────────────────┐ │
│  │                           │ │
│  │ Handwoven Bamboo Basket   │ │ → H1, white, elegant
│  │                           │ │
│  │ ₹ 2,500                   │ │ → Price, gold, large
│  │                           │ │
│  │ 👤 Meera Singh            │ │ → Artisan (tappable)
│  │ 📍 Jaipur, Rajasthan     │ │ → Location
│  │ ⭐ 4.9 (156 reviews)      │ │ → Rating
│  │                           │ │
│  └───────────────────────────┘ │
│                                 │
│                                 │
│  THE STORY                      │ → Section header
│  ─────────                      │   Small caps, gold
│                                 │
│  ┌───────────────────────────┐ │
│  │ Subtle texture background │ │
│  │                           │ │
│  │ "This basket is crafted   │ │ → Story text
│  │  using traditional        │ │   Body text, white 80%
│  │  techniques passed down   │ │   Expandable
│  │  through generations..."  │ │
│  │                           │ │
│  │ [Read More]               │ │
│  └───────────────────────────┘ │
│                                 │
│                                 │
│  DETAILS                        │
│  ───────                        │
│                                 │
│  • Materials: Bamboo, Natural  │ → List style
│  • Size: 35cm × 25cm × 20cm   │   White text
│  • Weight: 450g                │   Comfortable spacing
│  • Crafting Time: 3 days       │
│  • Care: Wipe with damp cloth  │
│                                 │
│                                 │
│  SHIPPING & RETURNS             │
│  ──────────────                 │
│                                 │
│  • Ships from: Jaipur          │
│  • Estimated: 5-7 business days│
│  • Return window: 7 days       │
│  • Free shipping over ₹1,000   │
│                                 │
│                                 │
│  ┌─────────────────────────────┐│
│  │ [❤️ Wishlist] [Add to Cart]││ → Fixed bottom bar
│  └─────────────────────────────┘│   Blurred glass bg
│                                 │
└─────────────────────────────────┘
```

**Design Notes:**
- Image gallery:
  - Swipe horizontally with smooth physics
  - Dot indicators below (white/gold)
  - Pinch to zoom enabled
  - Edge fade gradient on sides
- Story section:
  - Subtle textured background (#2C2C2C)
  - Expandable (max 3 lines, then "Read More")
  - Warm, inviting tone
- Details section:
  - Clean list format with bullets
  - Comfortable line height (1.6)
  - Icons paired with text where relevant
- Fixed bottom action bar:
  - Background: rgba(26, 26, 26, 0.9)
  - Backdrop filter: blur(20px)
  - Border top: 1px rgba(255, 255, 255, 0.1)
  - Shadow: 0px -4px 16px rgba(0, 0, 0, 0.3)
  - Buttons: Side-by-side with divider
- Smooth scroll animations
- Parallax effect on hero image (subtle)
- "Appreciate" heart button with particle animation

---

### 7.6 Artisan Dashboard (Dark Professional)

**Layout:**
```
┌─────────────────────────────────┐
│  Zariya    [🔔] [⚙️]            │ → Glass header
│                                 │
│  नमस्कार, Ramesh! 👋             │ → Personalized greeting
│                                 │
│  ┌───────────────────────────┐ │
│  │  THIS WEEK                │ │
│  │  ──────────                │ │ → Stats card
│  │                           │ │   Prominent shadow
│  │  156        ❤️ 23         │ │
│  │  Views       Likes        │ │ → Large numbers, white
│  │                           │ │   Labels, grey
│  │  3          ⭐ 4.8        │ │
│  │  In Cart     Rating       │ │
│  │                           │ │
│  └───────────────────────────┘ │
│                                 │
│                                 │
│  YOUR PRODUCTS (12)             │ → Section header
│  ────────────────               │
│                                 │
│  ┌──────┐ ┌──────┐ ┌──────┐   │
│  │      │ │      │ │      │   │ → Product grid
│  │ Img  │ │ Img  │ │ Img  │   │   3 per row
│  │      │ │      │ │      │   │   Shadows
│  │ ₹500 │ │ ₹750 │ │₹1.2k │   │
│  └──────┘ └──────┘ └──────┘   │
│                                 │
│  ┌──────┐ ┌──────┐ ┌──────┐   │
│  │      │ │      │ │      │   │
│  │ Img  │ │ Img  │ │ Img  │   │
│  │      │ │      │ │      │   │
│  │ ₹650 │ │ ₹900 │ │ ₹1.5k│   │
│  └──────┘ └──────┘ └──────┘   │
│                                 │
│                                 │
│  [+ Add New Product]            │ → Floating action button
│                                 │   Bottom-right, 60px
└─────────────────────────────────┘
```

**Design Notes:**
- Stats card: Prominent elevation, #2C2C2C background
- Grid: 2 columns mobile, 3 tablet, 4 desktop
- FAB (Floating Action Button):
  - Background: #FFFFFF
  - Icon: #1A1A1A, 28px
  - Size: 64px circle
  - Shadow: 0px 12px 32px rgba(0, 0, 0, 0.4)
  - Position: Fixed, bottom-right, 24px margins
  - Hover: Scale 1.1, increased shadow
- Pull-to-refresh for latest stats
- Smooth animations throughout

---

### 7.7 Category Browse (Gallery Grid)

**Layout:**
```
┌─────────────────────────────────┐
│  [←]  Pottery             [⋮]  │ → Header with filter
│  ≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡≡  │
│                                 │
│  [Sort: Featured ▼] [Filter]   │ → Sorting & filter
│                                 │
│  ┌──────┐ ┌──────┐ ┌──────┐   │
│  │      │ │      │ │      │   │
│  │      │ │      │ │      │   │
│  │ Prod │ │ Prod │ │ Prod │   │ → Product grid
│  │ Image│ │ Image│ │ Image│   │   Floating cards
│  │      │ │      │ │      │   │   Pronounced shadows
│  │      │ │      │ │      │   │
│  │ Name │ │ Name │ │ Name │   │
│  │ ₹2.5k│ │ ₹3.8k│ │ ₹1.9k│   │
│  └──────┘ └──────┘ └──────┘   │
│                                 │
│  ┌──────┐ ┌──────┐ ┌──────┐   │
│  │      │ │      │ │      │   │
│  │      │ │      │ │      │   │
│  │ Prod │ │ Prod │ │ Prod │   │
│  │ Image│ │ Image│ │ Image│   │
│  │      │ │      │ │      │   │
│  │      │ │      │ │      │   │
│  │ Name │ │ Name │ │ Name │   │
│  │ ₹4.2k│ │ ₹2.1k│ │ ₹5.5k│   │
│  └──────┘ └──────┘ └──────┘   │
│                                 │
│  [Load More]                    │
│                                 │
└─────────────────────────────────┘
```

**Design Notes:**
- Clean grid: 2 mobile, 3 tablet, 4 desktop
- Cards: 3:4 aspect ratio, image-first
- 24px gaps between cards
- Infinite scroll or load more button
- Filter bottom sheet with smooth animation
- Each card hover: Float up 8px, increase shadow
- Loading: Skeleton cards with shimmer

---

## 8. BACKGROUND STRATEGY

### The Gallery Wall Effect (From Your Inspiration)

**Primary Background: Gallery Wall Grey**
```css
Background: #4A4A4A (Gallery Wall Grey)
Texture: Subtle noise pattern (3-5% opacity) - OPTIONAL
Purpose: The "room" that cards float in
```

**Why Medium Grey, Not Black?**

Looking at your inspiration images, the key insight is:

1. **The background is a GALLERY WALL** (~#4A4A4A to #5A5A5A)
2. **Cards cast shadows ON this wall** - creating depth
3. **The shadows are what's dark** (#1A1A1A, #0D0D0D)
4. **This creates the "floating, spotlit" effect**

If the background is pure black, shadows disappear and everything flattens. The medium grey is essential for shadows to show.

**Implementation:**

```css
body {
  background-color: #4A4A4A; /* The gallery wall */
}

.card {
  background: white or image;
  box-shadow: 
    0px 12px 32px rgba(0, 0, 0, 0.5),  /* Far shadow (dark) */
    0px 6px 12px rgba(0, 0, 0, 0.4);   /* Close shadow */
  /* The shadows create the darkness and depth */
}
```

**Optional Texture Enhancement:**
```css
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url('/noise-texture.png');
  background-repeat: repeat;
  background-size: 200px 200px;
  opacity: 0.05; /* Very subtle */
  pointer-events: none;
}
```

**Visual Hierarchy:**
```
#4A4A4A Gallery Wall (base)
    ↓
#FFFFFF Cards (elevated above)
    ↓  
#1A1A1A + #0D0D0D Shadows (depth)
    ↓
Result: Spotlit floating content
```

### Recommended Background Implementation

**For Main App Screens:**
- Background: `#4A4A4A` (Gallery Wall Grey)
- Optional: Add 3-5% noise texture overlay
- Cards: White or image-based, with Level 2 shadows
- Result: Museum gallery aesthetic

**For Special Immersive Screens (Swipe Deck):**
- Background: Can use darker (`#2A2A2A` to `#1A1A1A`)
- Reason: Full-screen cards don't need as much contrast
- Cards: Still use heavy shadows (Level 3)

**Texture Details (Optional Enhancement):**
- Type: Monochromatic noise/grain  
- Color: White
- Opacity: 3-5% (very subtle)
- Tile: Seamless repeating pattern (200px)
- Purpose: Adds organic warmth to gallery wall

**Don't Overcomplicate:**
The gallery wall grey (#4A4A4A) + heavy shadows is 90% of the magic. The texture is a 10% polish, not essential.

---

## 9. ACCESSIBILITY GUIDELINES

### Color Contrast (Enhanced for Dark UI)

- **Minimum Contrast Ratio**: 7:1 for normal text (WCAG AAA)
- **Large Text**: 4.5:1 minimum
- White (#FFFFFF) on Deep Charcoal (#1A1A1A) = 14:1 ✅
- Light Grey (#9A9A9A) on Deep Charcoal = 6:1 ✅
- Gold (#D4A574) on Deep Charcoal = 5.5:1 ✅

**Dark Mode Specific Considerations:**
- Higher contrast ratios needed for eye strain reduction
- Avoid pure white (#FFFFFF) for large text blocks (use #F8F8F8)
- Test on OLED screens (true blacks can cause halation)
- Ensure UI elements visible in bright sunlight

### Touch Targets
- **Minimum Size**: 48px × 48px (increased from 44px for dark UI)
- Adequate spacing between elements (12px minimum)
- Visual feedback essential (harder to see on dark)

### Typography (Dark UI Specific)
- **Minimum Font Size**: 14px (never below)
- **Increased line height**: 1.6 for body text (crucial on dark)
- Avoid thin font weights on dark (harder to read)
- Use medium/semibold weights more liberally
- Letter spacing: Slightly increase for small text on dark

### Focus States
- **High Visibility**: 2px white outline + 4px glow
- Focus glow: rgba(255, 255, 255, 0.3)
- Skip navigation link with high contrast
- Logical tab order

### Motion & Animations
- Respect `prefers-reduced-motion`
- Provide option to disable all animations
- No auto-playing videos
- Gentle animations only (no jarring movements)

### Screen Reader Support
- All images have descriptive alt text
- ARIA labels for icon-only buttons
- Semantic HTML structure
- Skip to content link
- Live regions for dynamic content

---

## 10. RESPONSIVE DESIGN STRATEGY

### Mobile-First Philosophy
- Design for smallest screen FIRST (320px)
- Enhance progressively for larger screens
- Touch-first interactions
- Generous tap targets (48px+)

### Device-Specific Optimizations

**Mobile (320px - 767px):**
- Single column layouts
- Full-width components
- Bottom navigation (fixed)
- Swipe gestures primary
- Simplified navigation
- Larger typography (readability on small screens)

**Tablet (768px - 1023px):**
- Two-column grids
- Side-by-side content
- More hover states
- Persistent filters (not bottom sheet)
- Larger imagery

**Desktop (1024px+):**
- Multi-column layouts (3-4 columns)
- Prominent hover states
- Cursor interactions
- Keyboard shortcuts
- Larger imagery and breathing room
- Side navigation replaces bottom bar
- Max-width container: 1440px

### Component Adaptations

**Product Cards:**
- Mobile: 1-up or 2-up grid
- Tablet: 3-up grid
- Desktop: 4-up grid
- All: Maintain 3:4 aspect ratio

**Navigation:**
- Mobile: Bottom bar (fixed)
- Tablet: Top bar + bottom bar
- Desktop: Left sidebar or top bar

**Modals:**
- Mobile: Full-screen or bottom sheet
- Desktop: Centered modal (max 600px)

---

## 11. DESIGN SYSTEM DOCUMENTATION

### Design Tokens (CSS Variables)

```css
:root {
  /* Colors - Gallery Aesthetic */
  --color-gallery-wall: #4A4A4A;     /* THE primary background */
  --color-shadow-deep: #1A1A1A;      /* Shadows, depth */
  --color-shadow-deepest: #0D0D0D;   /* Deepest shadows */
  
  --color-bg-primary: #4A4A4A;       /* Same as gallery wall */
  --color-bg-elevated: #FFFFFF;      /* Cards, elevated surfaces */
  --color-bg-card: #FFFFFF;          /* Card backgrounds */
  
  --color-surface-white: #F8F8F8;
  
  --color-text-primary: #FFFFFF;     /* On dark surfaces */
  --color-text-dark: #1A1A1A;        /* On white surfaces */
  --color-text-secondary: #9A9A9A;
  --color-text-tertiary: rgba(255, 255, 255, 0.5);
  
  --color-accent-gold: #D4A574;
  --color-accent-sage: #8B9D83;
  --color-accent-burgundy: #8B4049;
  
  --color-border-primary: rgba(255, 255, 255, 0.15);
  --color-border-secondary: rgba(255, 255, 255, 0.1);
  
  /* Typography */
  --font-display: 'Cormorant Garamond', 'Playfair Display', Georgia, serif;
  --font-body: 'Inter', -apple-system, system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', 'Courier New', monospace;
  
  --font-size-xs: 0.75rem;    /* 12px */
  --font-size-sm: 0.875rem;   /* 14px */
  --font-size-base: 1rem;     /* 16px */
  --font-size-lg: 1.125rem;   /* 18px */
  --font-size-xl: 1.25rem;    /* 20px */
  --font-size-2xl: 1.5rem;    /* 24px */
  --font-size-3xl: 2rem;      /* 32px */
  --font-size-4xl: 2.5rem;    /* 40px */
  --font-size-5xl: 3.5rem;    /* 56px */
  
  /* Spacing */
  --space-xs: 0.5rem;   /* 8px */
  --space-sm: 0.75rem;  /* 12px */
  --space-md: 1rem;     /* 16px */
  --space-lg: 1.5rem;   /* 24px */
  --space-xl: 2rem;     /* 32px */
  --space-2xl: 3rem;    /* 48px */
  --space-3xl: 4rem;    /* 64px */
  --space-4xl: 5rem;    /* 80px */
  
  /* Border Radius */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 20px;
  --radius-2xl: 24px;
  --radius-3xl: 32px;
  --radius-full: 9999px;
  
  /* Shadows - Elevation System */
  --shadow-sm: 0px 4px 12px rgba(0, 0, 0, 0.25),
               0px 2px 4px rgba(0, 0, 0, 0.15);
  
  --shadow-md: 0px 8px 24px rgba(0, 0, 0, 0.35),
               0px 4px 8px rgba(0, 0, 0, 0.25);
  
  --shadow-lg: 0px 16px 48px rgba(0, 0, 0, 0.45),
               0px 8px 16px rgba(0, 0, 0, 0.35);
  
  --shadow-xl: 0px 24px 64px rgba(0, 0, 0, 0.55),
               0px 12px 24px rgba(0, 0, 0, 0.45);
  
  /* Glassmorphism */
  --glass-bg: rgba(255, 255, 255, 0.1);
  --glass-border: rgba(255, 255, 255, 0.15);
  --glass-blur: blur(20px);
  
  /* Transitions */
  --transition-fast: 120ms ease-out;
  --transition-base: 200ms ease-out;
  --transition-slow: 300ms ease-out;
  --transition-slowest: 500ms ease-out;
  
  /* Z-Index Scale */
  --z-base: 0;
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-fixed: 300;
  --z-modal-backdrop: 400;
  --z-modal: 500;
  --z-popover: 600;
  --z-tooltip: 700;
}
```

### Component Library Structure

```
/components
  /foundations
    - Colors.jsx
    - Typography.jsx
    - Spacing.jsx
    - Shadows.jsx
  /atoms
    - Button.jsx (Primary, Secondary, Ghost, Icon)
    - Input.jsx
    - Checkbox.jsx
    - Toggle.jsx
    - Icon.jsx
    - Avatar.jsx
    - Badge.jsx
  /molecules
    - ProductCard.jsx (Grid, Swipe)
    - ArtisanCard.jsx
    - FormField.jsx
    - SearchBar.jsx
    - FilterChip.jsx
  /organisms
    - Navigation.jsx (Bottom, Top, Sidebar)
    - Header.jsx
    - ProductGrid.jsx
    - SwipeDeck.jsx
    - Modal.jsx
    - BottomSheet.jsx
    - Toast.jsx
  /templates
    - HomePage.jsx
    - ProductDetailPage.jsx
    - DiscoverPage.jsx
    - DashboardPage.jsx
    - CategoryPage.jsx
```

---

## 12. BRAND ASSETS

### Logo Usage

**Primary Logo:**
- Wordmark: "Zariya" in Cormorant Garamond Light
- Color: #FFFFFF (primary on dark)
- Alternative: #1A1A1A (on light backgrounds)
- Minimum size: 120px width
- Clear space: Equal to height of "Z" on all sides

**Logo Variations:**
1. Full logo (wordmark) - Primary
2. Icon mark (if applicable) - Small spaces
3. Monogram "Z" - Ultra-compact spaces

**Usage on Dark:**
- Always white (#FFFFFF)
- Subtle drop shadow: 0px 2px 8px rgba(0, 0, 0, 0.3)
- Never on busy backgrounds without sufficient contrast

### App Icon (Dark Theme)
- Size: 1024px × 1024px
- Background: Deep gradient (#2C2C2C → #1A1A1A)
- Icon: White symbol, bold, recognizable
- No text (too small to read)
- Prominent shadow for depth

---

## 13. PERFORMANCE CONSIDERATIONS

### Image Optimization (Critical for Dark UI)
- Format: WebP primary, JPG fallback
- Compression: 85% quality
- Responsive images: 480px, 800px, 1200px, 1600px
- Lazy loading: All images below fold
- Blur-up: Low-res placeholder → high-res
- Progressive loading: For large images

### Animation Performance
- Use `transform` and `opacity` for animations (GPU-accelerated)
- Avoid animating `width`, `height`, `top`, `left`
- Use `will-change` sparingly (only during animation)
- Debounce scroll events
- Request Animation Frame for smooth 60fps

### Dark Mode Rendering
- Avoid pure black (#000000) - causes OLED smearing
- Test on multiple device types (OLED vs LCD)
- Ensure smooth transitions between themes (if light mode added later)
- Monitor battery impact (dark UI more efficient on OLED)

---

## 14. FUTURE DESIGN CONSIDERATIONS

### Phase 2 Enhancements
- Light mode variant (if requested)
- Advanced AR product preview
- Video product tours (dark UI optimized)
- Artisan livestream interface (dark, theater mode)
- Enhanced gesture library (3D touch, long press variations)

### Internationalization (RTL Support)
- Mirror layouts for RTL languages (Arabic, Urdu, Hebrew)
- Maintain visual hierarchy in both directions
- Test shadows and depth in RTL
- Ensure animations work in both directions

### Advanced Interactions
- Voice navigation integration
- Haptic feedback library expansion
- Gesture shortcuts (power users)
- Keyboard shortcuts (desktop)

---

## 15. DESIGN HANDOFF CHECKLIST

**Assets:**
- [✓] All icons exported as SVG (white variants)
- [✓] Background texture file (seamless, tileable)
- [✓] Design tokens documented (CSS variables)
- [✓] Component library with all states
- [✓] Shadow presets defined
- [✓] Animation easing functions documented

**Specifications:**
- [✓] Spacing values (8px grid system)
- [✓] Typography scale with weights
- [✓] Color palette with hex/RGB/RGBA values
- [✓] Shadow elevation system (4 levels)
- [✓] Border radius scale
- [✓] Breakpoints clearly defined

**Accessibility:**
- [✓] Contrast ratios tested (WCAG AAA for dark UI)
- [✓] Touch targets minimum 48px
- [✓] Focus states designed (high visibility)
- [✓] Alt text guidelines provided

**Interactions:**
- [✓] Hover states (desktop)
- [✓] Active/pressed states (mobile)
- [✓] Loading states with skeletons
- [✓] Error states
- [✓] Empty states
- [✓] Animation timing and easing

**Dark UI Specific:**
- [✓] Background texture implementation guide
- [✓] Shadow system for depth
- [✓] Glassmorphism specifications
- [✓] OLED testing checklist
- [✓] Battery impact considerations

---

## 16. APPROVAL & SIGN-OFF

**Design Document Version**: 2.0 - Gallery Aesthetic Edition
**Last Updated**: 2026-02-15
**Status**: READY FOR IMPLEMENTATION

**Key Changes from V1.0:**
- Complete color palette overhaul (warm → dark/gallery)
- Enhanced shadow system for depth and dimension
- Refined typography with Cormorant Garamond display font
- Gallery-inspired layouts and card designs
- Physics-based swipe interactions
- Glassmorphism UI elements
- Pronounced elevation system
- Museum-quality visual presentation

**Approval Required From:**
- [ ] Product Designer
- [ ] UI/UX Lead
- [ ] Brand Manager
- [ ] Engineering Lead
- [ ] Founder/CEO

---

**END OF DESIGN DOCUMENT V2.0**

*This document defines the complete dark gallery aesthetic for Zariya. All implementations must reference this document for visual consistency. The design system prioritizes sophistication, depth through shadows, and museum-quality presentation of traditional crafts. Update this document as the design evolves.*