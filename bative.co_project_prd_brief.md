# Project PRD: Bative.co - The 2025 AI Dental Agency

## 1. Project Overview
**Bative.co** is a high-end AI voice agency specializing in dental practice automation. The platform provides an "AI Dental Receptionist" that answers calls, books appointments directly into PMS (Dentrix, Eaglesoft, etc.), and automates patient recalls.

The brand identity is defined by a **2025 "Glassmorphic" aesthetic**: immersive 3D environments, liquid glass panels, and organic AI-driven motion.

---

## 2. Visual Identity & Design System
*   **Color Palette:** 
    *   **Bative Purple (#6D28D9):** Primary brand color used for the AI core, primary CTAs, and active states.
    *   **Clay White:** Soft, ethereal background tone.
    *   **Translucent White:** Used for glass panels (RGBA 255, 255, 255, 0.1).
*   **Typography:** Plus Jakarta Sans (Rounded). Bold headlines with generous tracking-tighter for a premium look.
*   **Core Aesthetic:** 
    *   **Glassmorphism:** `backdrop-filter: blur(25px)` with a 1.5px semi-transparent white border.
    *   **Depth:** Multi-layered Z-axis layout with fixed 3D backgrounds and floating content panels.

---

## 3. Key Pages & Sections

### 3.1. Immersive Hero Section
*   **Visual Centerpiece:** A Three.js or high-fidelity WebGL "AI Sphere."
*   **Headline:** "Every call answered. Every chair filled."
*   **Interaction:** Clicking "See it in action" triggers a voice demo overlay with real-time subtitles and staggered choice buttons.

### 3.2. Features & Solutions
*   **Grid Layout:** Modern asymmetrical grid featuring "24/7 Coverage," "Instant Booking," and "Recall Automation."
*   **Interactive Cards:** 3D tilt effect on hover using mouse tracking.

### 3.3. "How Bative Works" (The Journey)
*   **Structure:** A vertical nodal timeline (or radical 3D spatial explorer).
*   **Steps:** 
    1. **Connect Line:** Phone forwarding setup.
    2. **AI Learning:** PMS integration (Dentrix/Eaglesoft).
    3. **24/7 Booking:** Live deployment.
*   **Motion:** The AI Sphere "guides" the user down the timeline during scroll.

### 3.4. Radical Pricing (Liquid Bubble)
*   **Design:** A central professional plan bubble ($300/mo) surrounded by satellite feature bubbles.
*   **Interaction:** Liquid "blob" animations when hovering over pricing tiers.
*   **Comparison:** A minimalist "Human Rep vs. Bative AI" table.

---

## 4. Technical Specifications

### 4.1. Background Layer (WebGL/Shader)
*   **Implementation:** A custom WebGL fragment shader creating a soft liquid ripple effect (Reference: `{{DATA:SCREEN:SCREEN_5}}`).
*   **Environment:** 3D soft-focus dental office interior (Clay-white/Purple lighting).

### 4.2. Animation Guidelines
*   **AI Sphere:** Continuous "breathing" scale animation (1.0 to 1.05).
*   **Glass Panels:** Subtle "floating" Y-axis oscillation (±3px).
*   **Transitions:** Staggered entrance for all list items and buttons using `translateY(20px)` and `opacity: 0`.

### 4.3. Interactive Demo Logic
*   **State 1:** Initial Play Button.
*   **State 2:** Waveform Active + Subtitles appearing via typewriter effect.
*   **State 3:** User choice buttons fade in with a 0.1s stagger.

---

## 5. Success & Conversion
*   **Booking Flow:** Users input Business Name, Email, and optional description.
*   **Success State:** Glass panel "dissolves" or fades to a 3D checkmark with a "See you soon!" confirmation.

---

## 6. Deployment Assets
*   **Favicon:** Minimalist glowing purple tooth on clay-white background (`{{DATA:IMAGE:IMAGE_61}}`).
*   **App Icon:** High-fidelity brand mark for mobile home screens (`{{DATA:IMAGE:IMAGE_63}}`).
*   **Manifest:** Standard PWA `manifest.json` for standalone installation.
