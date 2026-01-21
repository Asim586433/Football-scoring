# Sports Stats Hub Website Design

## Overview
- **Motion Style**: "Kinetic Data" - High-energy physics, rapid transitions, and depth-driven spatial layering.
- **Animation Intensity**: Ultra-Dynamic
- **Technology Stack**: WebGL (Three.js), GSAP (ScrollTrigger, Flip), Lenis (Smooth Scroll), CSS Houdini.

## Brand Foundation
- **Colors**:
  - Primary: #ff2600 (Red), #ff5e00 (Orange), #ffb700 (Yellow)
  - Secondary: #00ff94 (Green), #4b45ff (Purple), #1d1d1d (Black), #ffffff (White)
- **Typography**:
  - Display: "Jersey 15" (Sports jersey aesthetic)
  - Body: "Montserrat" (Modern geometric)
- **Core Message**: Raw, competitive energy. Data as sport.
- **Font URLs**: `https://fonts.googleapis.com/css2?family=Jersey+15&family=Montserrat:wght@100..900&display=swap`

## Global Motion System

### Animation Timing
- **Easing Library**:
  - `impact`: `cubic-bezier(0.16, 1, 0.3, 1)` (Explosive entrance)
  - `smooth`: `cubic-bezier(0.33, 1, 0.68, 1)` (Fluid transition)
  - `bounce`: `cubic-bezier(0.34, 1.56, 0.64, 1)` (Playful pop)
- **Duration Scale**: Base unit 0.6s. Entrances 0.8s. Stagger 0.1s.
- **Stagger Patterns**: From center-out or top-down based on scroll velocity.

### Continuous Effects
- **Section-Specific Effects**:
  - Hero: WebGL particle field reacting to cursor.
  - Fixtures: Marquee scroll velocity skew.
  - Tables: Parallax row separation.
- **Purposeful Motion**: Elements never sit still; they "breathe" with scale/opacity micro-animations.
- **Living Textures**: Subtle noise grain overlay (opacity 0.03) on solid backgrounds to reduce banding and add grit.

### Scroll Engine
- **Physics**: Lenis smooth scrolling with 1.2 dampening.
- **Parallax**: Multi-layer depth. Backgrounds move at 0.2x, Text at 1.0x, Floating elements at 1.5x.
- **Velocity Reactivity**: Elements skew slightly (max 5deg) based on scroll speed.

## Section 1: Hero

### Layout
**The "Stadium" Layout**: A 3D immersive stage. The background image sits deep in Z-space. The "Sports Stats Hub" title is split into three layers: "Sports" (Back), "Stats" (Middle), "Hub" (Front), creating a massive 3D block that rotates slightly on scroll.

#### Spatial Composition
- **Z-Index Strategy**: Background Image (-10), Decorative Shapes (-5), Title Layers (0-10), Floating Stats (20).
- **Grid**: Full-viewport flex centering, but content breaks the grid on interaction.

### Content
- **Title**: "SPORTS STATS HUB"
- **Subtitle**: "Your ultimate destination for live scores, fixtures, and team stats."
- **CTA**: "Explore Fixtures"

### Images
**Hero Background**
- **Resolution:** 1920x1080
- **Aspect Ratio:** 16:9
- **Transparent Background:** No
- **Visual Style:** Photography with graphic overlay
- **Subject:** Dynamic sports action shot
- **Color Palette:** Neon green, black, white, yellow accents
- **Generation Prompt:** "A dynamic, high-energy sports hero background featuring a male soccer player in a black and neon green jersey, actively kicking a soccer ball. The background is a blurred soccer field with dramatic lighting and lens flares. Bold, angular shapes and lines in neon green, yellow, and white cut across the scene, creating a modern, digital, and fast-paced atmosphere. The player is centrally focused, with motion blur on the ball and surrounding elements to emphasize speed and action. The overall mood is intense, competitive, and exciting, with a cool, slightly desaturated color palette and high contrast. No transparent background."

### Motion Choreography

#### Entrance Sequence
| Element | Animation | Values | Duration | Delay | Easing |
|---------|-----------|--------|----------|-------|--------|
| Title Layers | 3D Text Reveal | RotateX(90->0), Y(100->0) | 1.2s | 0.2s | impact |
| Subtitle | Typewriter | Characters 0->100% | 0.8s | 1.0s | linear |
| Background | Zoom Out | Scale 1.4 -> 1.0 | 1.5s | 0s | smooth |
| Shapes | Orbit In | Path movement + Fade | 1.0s | 0.5s | smooth |

#### Scroll Effects
| Trigger | Element | Effect | Start | End | Values |
|---------|---------|--------|-------|-----|--------|
| Scroll | Title Block | 3D Rotation | Top | 50% | RotateX(0->45deg), Z(-100px) |
| Scroll | Background | Parallax | Top | Bottom | Y(0->30%) |
| Scroll | Shapes | Explosion | Top | Bottom | Scale(1->2), Opacity(1->0) |

#### Continuous Animations
- **Floating Stats**: Small, semi-transparent numbers (e.g., "4-2", "1.8s") float around the title like debris, orbiting slowly.
- **Mouse Interaction**: The "Stadium" perspective shifts based on mouse position (max 5deg tilt).

### Advanced Effects

#### Shader Effects
- **Distortion Wave**: A subtle heat-haze shader applied only to the "Stats" text layer, simulating energy.

## Section 2: Fixtures & Results ("The Timeline")

### Layout
**The "Infinite Stream" Layout**: Instead of a static grid, fixtures are presented as a horizontal stream that overflows the viewport. The cards are tilted slightly in 3D perspective (Y-axis rotation).

#### Spatial Composition
- **Container**: Full-width, overflow hidden.
- **Track**: Horizontal flex with 3D perspective origin center.

### Content
- **Header**: "Fixtures & Results"
- **Navigation**: "View All Fixtures"
- **Cards**: Team A vs Team B, Date, Time/League.

### Images
**League Logos**
- **Format**: SVG
- **Transparent Background**: Yes
- **Style**: Minimalist flat design

### Motion Choreography

#### Entrance Sequence
| Element | Animation | Values | Duration | Delay | Easing |
|---------|-----------|--------|----------|-------|--------|
| Header | Mask Reveal | Clip-path: Inset(0 100% 0 0) -> Inset(0) | 0.8s | 0s | impact |
| Fixture Track | Slide In | X(100vw) -> X(0) | 1.0s | 0.2s | smooth |

#### Scroll Effects
| Trigger | Element | Effect | Start | End | Values |
|---------|---------|--------|-------|-----|--------|
| Horizontal Drag | Cards | Skew | Drag Start | Drag End | SkewX(velocity * 0.1) |

#### Interaction Effects
- **Card Hover**:
  - **Physical Tilt**: Card rotates towards cursor (max 15deg).
  - **Content Swap**: The card "flips" 180 degrees to reveal detailed stats on the back (using backface-visibility).

## Section 3: League Standings ("The Data Wall")

### Layout
**The "Holographic Grid"**: The table is not just rows; it's a glass-panel overlay. Rows are separated by 1px glowing lines. The header is sticky with a "frosted glass" backdrop filter.

#### Spatial Composition
- **Table**: Full width, border-collapse: separate.
- **Row Depth**: Each row has a subtle translateZ value, increasing with rank (1st place "closest" to user).

### Content
- **Table**: Rank, Team, P, W, D, L, GD, Pts.
- **Teams**: Manchester City, Arsenal, Liverpool, etc.

### Images
**Team Logos**
- **Format**: SVG
- **Transparent Background**: Yes
- **Style**: Official club crests

### Motion Choreography

#### Entrance Sequence
| Element | Animation | Values | Duration | Delay | Easing |
|---------|-----------|--------|----------|-------|--------|
| Table Rows | Cascade Slide | Y(50px) -> Y(0), Opacity(0->1) | 0.5s | Stagger 0.05s | smooth |

#### Scroll Effects
| Trigger | Element | Effect | Start | End | Values |
|---------|---------|--------|-------|-----|--------|
| Scroll | Header | Glass Morph | Top | Bottom | Backdrop-blur(0->20px) |

#### Interaction Effects
- **Row Hover**:
  - **Highlight**: The hovered row illuminates (brightness 1.5).
  - **League Badge**: The League logo (e.g., Premier League) pops up from the row and follows the cursor horizontally (masked by table bounds).

## Section 4: Latest Results ("The Scoreboard")

### Layout
**The "Split Screen" Layout**:
- Left Column: Large, dominant imagery (Match photos).
- Right Column: Typography-driven results.
- **Innovation**: The columns move independently. The left column moves slower (parallax), creating a shearing effect.

### Images
**Match Photos**
- **Resolution:** 800x600
- **Transparent Background:** No
- **Visual Style:** Sports photography, action shots.
- **Generation Prompt:** "A dynamic, high-resolution sports photograph capturing a pivotal moment in a soccer match. The scene is set in a vibrant, packed stadium under bright floodlights, with a clear blue sky and scattered clouds above. In the foreground, two players in blue and orange jerseys are intensely contesting the ball, their expressions focused and determined. The background features a sea of spectators, blurred to emphasize the action, with a prominent red advertisement board and professional lighting rigs visible. The overall atmosphere is energetic and competitive, with rich, saturated colors and sharp focus on the players, conveying the excitement and intensity of live sports."

### Motion Choreography

#### Entrance Sequence
| Element | Animation | Values | Duration | Delay | Easing |
|---------|-----------|--------|----------|-------|--------|
| Match Image | Curtain Reveal | Clip-path: Polygon(0 0, 0 0, 0 100%, 0 100%) -> Full | 1.0s | 0.2s | impact |
| Score Text | Counter | 0 -> Final Score | 1.5s | 0.5s | easeOutExpo |

#### Scroll Effects
| Trigger | Element | Effect | Start | End | Values |
|---------|---------|--------|-------|-----|--------|
| Scroll | Image Column | Parallax | Top | Bottom | Y(0 -> -100px) |
| Scroll | Text Column | Parallax | Top | Bottom | Y(0 -> -50px) |

#### Interaction Effects
- **Score Hover**: Hovering a score (e.g., "3 - 1") triggers a "glitch" effect on the numbers, cycling through random scores rapidly before settling back to the correct one.

## Section 5: Newsletter ("The Tunnel")

### Layout
**The "Vortex" Layout**: A dark, immersive section. The background gradients are animated rotating conic gradients. The input field and button are centered but massive.

### Content
- **Heading**: "Get the latest updates"
- **Form**: Email input + Subscribe button.

### Motion Choreography

#### Scroll Effects
| Trigger | Element | Effect | Start | End | Values |
|---------|---------|--------|-------|-----|--------|
| Scroll | Background | Rotation | Top | Bottom | Rotate(0 -> 90deg) |

#### Interaction Effects
- **Button Hover**:
  - **Magnetic**: Button sticks to cursor within 50px radius.
  - **Liquid Fill**: Background color fills like liquid rising in a glass.

## Section 6: Footer

### Layout
**The "Curtain Call" Layout**:
- The footer is `position: fixed; bottom: 0; z-index: -1`.
- The preceding section (Newsletter) has `margin-bottom: [footer-height]`.
- **Effect**: As you scroll the last section, you "uncover" the footer sitting underneath.

### Content
- **Links**: Navigation, Admin.
- **Copyright**: © 2024 Sports Stats Hub.

### Motion Choreography
- **Reveal**: As the footer is revealed, the link columns stagger-slide upwards.

---

## Technical Implementation Notes

### Required Libraries
- **Three.js**: For the Hero particle system and distortion effects.
- **GSAP (GreenSock)**: Core animation engine (ScrollTrigger, Flip plugin).
- **Lenis**: For buttery smooth scroll interpolation.
- **SplitType**: For breaking text into characters/words for animation.

### Critical Performance Rules
- ✅ **WebGL Canvas**: Single canvas in background, object-pooled particles.
- ✅ **Compositor Only**: Animate `transform` and `opacity` exclusively.
- ✅ **Virtualization**: If tables get long, use virtual scrolling.
- ✅ **Texture Reuse**: Load team logos once, reuse as textures.
- ❌ **No Layout Thrashing**: Read layout metrics once, write styles in batch.

### Browser Support
- **Progressive Enhancement**:
  - **High-End**: Full WebGL + Parallax + Smooth Scroll.
  - **Low-Power/Mobile**: CSS-only transitions, static backgrounds, native scroll.
- **Reduced Motion**: Respect `prefers-reduced-motion` by disabling parallax and rapid entrances.

### Asset Integrity
- **Images**: All original image paths and aspect ratios are maintained.
- **Transparency**: Preserved for all specified assets.
- **Fonts**: Original Google Fonts URLs used without modification.
