---
name: "Bio-Stage & Cellular Grid"
owner: "Anđela Žikić"
concept: "Organic cellular architecture meets vibrant stage energy"
colors:
  light:
    background: "#FAF9F6"
    surface: "#FFFFFF"
    surface_alt: "#F0F4F3"
    text_primary: "#142126"
    text_secondary: "#43555C"
    accent_primary: "#007A78"
    accent_secondary: "#E05A47"
    border: "#D8E2E0"
  dark:
    background: "#0D1518"
    surface: "#152227"
    surface_alt: "#1D2E35"
    text_primary: "#F2F7F6"
    text_secondary: "#A5B8BF"
    accent_primary: "#2DD4BF"
    accent_secondary: "#FF7B6B"
    border: "#273C44"
typography:
  font_heading: "'Plus Jakarta Sans', sans-serif"
  font_body: "'Inter', sans-serif"
  font_mono: "'JetBrains Mono', monospace"
  scale:
    hero: "3.25rem"
    h1: "2.25rem"
    h2: "1.5rem"
    body: "1rem"
    caption: "0.875rem"
rounded:
  card: "20px"
  button: "9999px"
  badge: "8px"
spacing:
  container_max: "1120px"
  section_gap: "5rem"
  card_padding: "1.75rem"
  grid_gap: "1.5rem"
components:
  navbar: "sticky top-0 backdrop-blur-md border-b"
  cta_primary: "pill button with high contrast and subtle hover lift"
  project_card: "cellular modular card with data-tag header and teammate quote footer"
  theme_toggle: "accessible sun/moon icon switch persisted via localStorage"
---

# Overview

This portfolio belongs to **Anđela Žikić**, a 2nd-year Bioinformatics student at the University of Primorska (FAMNIT), deeply passionate about **genetics** and **tissue engineering**. Outside the lab and lecture hall, she thrives on **acting, traveling, and connecting with friends**. 

Within 10 seconds of landing on the site, a visitor or recruiter should immediately remember her as an **enthusiastic, deeply curious, and dedicated individual**—someone who brings high energy, strong communication skills, and genuine positivity to every project she takes on. She is actively seeking a **summer internship or summer research opportunity**.

The visual identity blends **cellular modularity** (clean, structured grids inspired by tissue scaffolding and genomic sequences) with **warm stage lighting** (energetic coral and teal accents) so the site feels alive, human, and scientifically sharp—never like a cold, generic template.

---

# Colors

The palette pairs clinical clarity with warm, expressive energy. All text-to-background combinations meet or exceed **WCAG AA contrast ratios (4.5:1+)**.

### Light Mode ("Daylight Lab & Open Stage")
* **Background (`#FAF9F6`):** Warm alabaster base that reduces eye strain and feels welcoming.
* **Surface (`#FFFFFF`):** Crisp white cards for projects and content blocks.
* **Surface Alt (`#F0F4F3`):** Soft sage-tinted gray for subtle section contrast and teammate quote boxes.
* **Primary Text (`#142126`):** Deep slate-teal ink for maximum readability.
* **Secondary Text (`#43555C`):** Muted slate for metadata, subtitles, and captions.
* **Primary Accent (`#007A78`):** Deep bio-teal representing genetics, data, and scientific precision.
* **Secondary Accent (`#E05A47`):** Vibrant warm coral reflecting acting, travel, and Anđela's energetic personality.

### Dark Mode ("Bioluminescent Microscopy")
* **Background (`#0D1518`):** Deep oceanic slate, avoiding harsh pure black.
* **Surface (`#152227`):** Elevated dark teal-gray for cards.
* **Surface Alt (`#1D2E35`):** Subtle highlight surface for interactive tags and callouts.
* **Primary Text (`#F2F7F6`):** Soft off-white for effortless reading.
* **Secondary Text (`#A5B8BF`):** Cool mist gray for secondary copy.
* **Primary Accent (`#2DD4BF`):** Luminous cyan-teal for high-visibility links, icons, and active states.
* **Secondary Accent (`#FF7B6B`):** Warm glowing coral for key highlights and status indicators.

---

# Typography

* **Headings (`Plus Jakarta Sans`):** Geometric yet warm and approachable, with tight tracking (`-0.02em`) and bold weights (`700`) that command attention like a stage spotlight.
* **Body (`Inter`):** Clean, neutral, and highly legible across desktop and mobile screens (`line-height: 1.6`).
* **Monospace (`JetBrains Mono`):** Used sparingly for bioinformatics tags, sequence-inspired decorative markers (e.g., `ATCG // 01`), skill pills, and project status badges.

---

# Layout

* **Shared Navigation:** Sticky top bar across `index.html`, `projects.html`, and `about.html` containing Anđela's name/monogram on the left, page links (`Home`, `Projects`, `About`) in the center/right, and a tactile **Light/Dark Mode toggle button** on the far right. Collapses cleanly into a mobile-friendly menu on small screens.
* **Page 1 — Home (`index.html`):**
  * **Hero Section:** Asymmetric 2-column layout. Left side features an energetic greeting, bold headline introducing Anđela, a concise intro highlighting her curiosity and drive, and a **prominent `Download CV` pill button** (`<a href="cv.pdf" download>Download CV</a>`) paired with a secondary link to view projects. Right side displays an abstract visual motif combining cellular lattice geometry and subtle DNA/tissue curves (or a framed portrait placeholder).
  * **Highlights Strip:** A 3-column bento-style summary showcasing: (1) Academic Focus (Genetics & Tissue Engineering at UP FAMNIT), (2) Core Strengths (Communication, Curiosity & Dedication), and (3) Current Goal (Open to Summer Internship / Research).
* **Page 2 — Projects (`projects.html`):**
  * Responsive 2-column grid of modular project cards.
  * Each card includes: sequence/category tag, `[Project Title]`, concise description placeholder (`[Brief description of the problem, methods, and outcome]`), tech/skill pills, link placeholder, and a dedicated highlighted footer slot labeled **`What my teammate says:`** (left blank for peer review collaboration).
* **Page 3 — About (`about.html`):**
  * **My Story:** Narrative section connecting her scientific passion for bioinformatics, genetics, and tissue engineering with her love for acting, traveling, and teamwork.
  * **Skills Matrix:** Grouped cleanly into *Bioinformatics & Computation*, *Biology & Lab Concepts*, and *Communication & Collaboration*.
  * **What I'm Looking For:** Clear, recruiter-focused callout card detailing her availability for a **summer internship or summer research role**.

---

# Elevation & Depth

* **Subtle Tactile Layering:** Instead of heavy drop shadows, cards use a `1px` crisp border (`#D8E2E0` in light mode, `#273C44` in dark mode) paired with a soft ambient shadow (`0 8px 24px -4px rgba(20, 33, 38, 0.06)`).
* **Interactive Lift:** Hovering over project cards or primary buttons triggers a smooth `200ms` upward translation (`translateY(-3px)`) and shifts the border color toward the primary teal accent.
* **Background Texture:** A very subtle, low-opacity dot-grid pattern in the hero background evokes microscopic tissue scaffolding without interfering with text legibility.

---

# Shapes

* **Cellular Corners:** Cards and containers use generous `20px` border radii, softening the technical grid into organic, cell-like forms.
* **Pill Actions:** All buttons (`Download CV`, navigation active pills, theme toggle) use full pill rounding (`9999px`) for friendly, approachable ergonomics.
* **Micro-Badges:** Skill tags and DNA/index markers use `8px` rounded rectangles.

---

# Components

* **Primary CTA (`Download CV`):** Solid primary accent fill (`#007A78` in light mode / `#2DD4BF` in dark mode) with high-contrast text (`#FFFFFF` in light / `#0D1518` in dark), download icon, and prominent placement in the Home hero.
* **Project Card:**
  * Top metadata row (`[01 // GENETICS]` in monospace).
  * Title (`[Project Title]`) and summary (`[Project summary placeholder]`).
  * Skill pills (`[Python]`, `[Sequence Analysis]`, etc.).
  * Distinct inset box at the bottom with an accent left-border containing the exact label: **`What my teammate says:`** followed by empty space for a collaborator's note.
* **Theme Toggle Button:** Accessible `<button aria-label="Toggle dark mode">` switching a `data-theme="dark"` attribute on `<html>`, saving user preference in `localStorage`.

---

# Do's and Don'ts

* **Do** keep the `Download CV` button as the single most visually prominent action on `index.html`, linking directly to `cv.pdf`.
* **Do** use clear placeholders (`[Project Title]`, `[Course or Lab Name]`, `[Skill]`) instead of inventing fake grades, publications, or work history.
* **Do** include the exact line `What my teammate says:` on every project card in `projects.html`.
* **Do** ensure seamless navigation across `index.html`, `projects.html`, and `about.html` using relative links.
* **Don't** include any sensitive personal data such as a phone number, home address, or date of birth anywhere on the site.
* **Don't** sacrifice text contrast for decorative background patterns—readability always comes first.
* **Don't** use external JS frameworks or build tools; keep everything in clean, static HTML, CSS (Tailwind CDN allowed), and vanilla JavaScript.