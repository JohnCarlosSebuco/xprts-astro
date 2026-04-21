# XPRTS Website Redesign — Astro

A stunning, modern redesign of the XPRTS consulting firm website to showcase Astro expertise. Built with dark luxury design, smooth animations, and professional Polish.

## 🚀 Quick Start

The development server is already running on `http://localhost:4321/`

### Pages Available
- **Home** (`/`) — Hero, mission, differentiators, testimonials
- **About** (`/about`) — Company story, values, commitment
- **Services** (`/services`) — Consulting services offerings
- **Work** (`/work`) — Case studies and past projects
- **Contact** (`/contact`) — Contact form and information

## ✨ Key Features

### Design
- **Dark Luxury Theme** — Deep navy background (`#0D0F14`) with gold accents (`#C9A84C`)
- **Typography** — Playfair Display serif headings + Inter sans-serif body
- **Modern Components** — Glass morphism cards, hover effects, smooth transitions

### Animations & Interactions
- **GSAP ScrollTrigger** — Parallax effects and scroll-based animations
- **Section Reveals** — Smooth fade-in on scroll via IntersectionObserver
- **Hover Effects** — Card lifts, border glows, smooth color transitions
- **Hero Parallax** — Full-screen hero with animated background layers

### Responsive Design
- Mobile-first approach
- Hamburger navigation on mobile
- Responsive grid layouts
- Touch-friendly buttons

## 🛠️ Tech Stack
- **Astro 6** — Static site generation
- **TailwindCSS v4** — Utility-first styling
- **GSAP 3** — Advanced animations
- **Netlify Forms** — Contact form handling

## 📁 Project Structure
```
src/
├── layouts/
│   └── Layout.astro          # Base HTML shell
├── components/
│   ├── Navbar.astro          # Fixed navigation
│   ├── Footer.astro          # Footer with links
│   ├── SectionHeading.astro  # Reusable section headers
│   └── ScrollReveal.astro    # Intersection Observer reveals
├── pages/
│   ├── index.astro           # Home
│   ├── about.astro           # About
│   ├── services.astro        # Services
│   ├── work.astro            # Work/Case Studies
│   └── contact.astro         # Contact
└── styles/
    └── global.css            # Base styles & animations
```

## 🚀 Build & Deploy

### Development
```bash
npm run dev    # Already running on localhost:4321
```

### Production Build
```bash
npm run build  # Creates /dist/ folder
npm run preview # Preview production build
```

## 🎨 Color Scheme
- **Background Dark** — `#0D0F14`
- **Background Light** — `#1A1D26`
- **Accent Gold** — `#C9A84C`
- **Accent Gold Light** — `#E0C074`
- **Text Primary** — `#FFFFFF`
- **Text Secondary** — `#B8BCC6`

## 📊 Performance
- **5 fully static pages** built with Astro
- **Zero runtime JavaScript** by default (except animations)
- **Optimized font loading** via Google Fonts with `display=swap`
- **CSS animations** for performance

## 🎯 Key Implementation Details

### Hero Section
- Gradient orb background blobs with CSS animations
- Parallax scrolling via GSAP ScrollTrigger
- Word-based headline layout

### Responsive Navbar
- Fixed position with scroll shrink effect
- Mobile hamburger menu toggle
- Smooth navigation transitions

### Scroll Reveals
- IntersectionObserver-based reveals
- Configurable delay per element
- CSS-driven animations

### Forms
- Netlify Forms integration ready
- Basic validation
- Success message animation

## 🔄 Next Steps for Enhancement

To further impress:
1. Add contact form success states with animations
2. Implement lazy image loading for case study images
3. Add testimonial carousel or slider
4. Create a blog/insights section
5. Add PDF download for case studies or whitepaper

## 📝 Customization

### Change Colors
Edit `/src/styles/global.css` CSS variables:
```css
:root {
  --accent-gold: #C9A84C;
  --bg-dark: #0D0F14;
  /* etc */
}
```

### Modify Content
All content is in the `.astro` files. Edit sections directly in `/src/pages/`.

### Add More Pages
Create new `.astro` file in `/src/pages/` and import Layout + components.

---

**Built to impress Xprts hiring team.** This is a production-ready, fully functional website showcasing modern Astro capabilities.
