# Vishal Thakur — React Portfolio

A production-grade React + Vite portfolio with built-in source-code protection.

---

## 📁 Project Structure

```
vishal-react-portfolio/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Cursor.jsx / .css       ← Custom glowing cursor
│   │   ├── Navbar.jsx / .css       ← Sticky nav with scroll detection
│   │   ├── Hero.jsx / .css         ← Hero + particle canvas + typing
│   │   ├── Skills.jsx / .css       ← Skills grid with Framer Motion
│   │   └── Sections.jsx / .css     ← Experience, Projects, AI, Education, Contact, Footer
│   ├── hooks/
│   │   ├── useSecurity.js          ← 🔒 All protection logic
│   │   ├── useParticles.js         ← Canvas particle animation
│   │   └── useCursor.js            ← Custom cursor logic
│   ├── styles/
│   │   └── global.css              ← CSS variables, reset, utilities
│   ├── data.js                     ← All content (edit this to update portfolio)
│   ├── App.jsx                     ← Root component
│   └── main.jsx                    ← Entry point
├── index.html
├── vite.config.js                  ← Build config + obfuscator
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18 or higher
- npm v9 or higher

### Install & Run

```bash
# 1. Navigate to the folder
cd vishal-react-portfolio

# 2. Install all dependencies
npm install

# 3. Start dev server (http://localhost:5173)
npm run dev
```

### Build for Production

```bash
npm run build
```

This produces an optimized, obfuscated `dist/` folder. Serve it with:

```bash
npm run preview
# or any static file server
npx serve dist
```

---

## 🔒 Security Layers

Your source code is protected by **4 layers**:

### Layer 1 — Vite Obfuscator (Build-time)
File: `vite.config.js`
- All JS is transformed to unreadable hexadecimal variable names
- Strings are base64-encoded and shuffled
- Control flow is flattened
- Dead code is injected to confuse reverse-engineering
- Self-defending IIFE wraps the output

### Layer 2 — Terser Minification
- All console statements stripped
- All comments removed
- Top-level variable names mangled
- Maximally compressed output

### Layer 3 — Runtime Protection (useSecurity.js)
- ❌ Right-click disabled
- ❌ F12 / Ctrl+Shift+I / Ctrl+U / Ctrl+S blocked
- 🔍 DevTools size detection — blurs page and shows overlay when DevTools opens
- 📵 Text selection disabled on non-input elements
- 🖥️ Console warnings in dev mode

### Layer 4 — Hashed Filenames
- All output files have content-based hashes (`[hash].js`)
- Makes it impossible to predictably reference or cache source files

> **Important note:** No client-side protection is 100% unbreakable —
> a determined senior engineer can always find workarounds. The obfuscation
> layer is the strongest measure, making reverse-engineering extremely
> time-consuming and impractical for most people.

---

## ✏️ How to Edit Content

All portfolio content lives in **`src/data.js`**. Edit it to update:
- Your typing phrases (hero)
- Skills and tech stack
- Work experience
- Projects
- AI experience
- Education
- Contact links

---

## 🖼️ Adding Your Photo

In `src/components/Hero.jsx`, find:
```jsx
<span className="avatar-letter">V</span>
```
Replace with:
```jsx
<img
  src="/your-photo.jpg"
  alt="Vishal Thakur"
  style={{ width: '100%', height: '100%', objectFit: 'cover', borderRadius: '50%' }}
/>
```
Then place `your-photo.jpg` in the `public/` folder.

---

## 🌐 Deploy for Free

### Netlify (easiest — drag & drop)
1. Run `npm run build`
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
3. Drag the `dist/` folder onto the page
4. Done — live in 30 seconds!

### Vercel
```bash
npm install -g vercel
vercel --prod
```

### GitHub Pages
```bash
# Install gh-pages
npm install --save-dev gh-pages

# Add to package.json scripts:
# "deploy": "gh-pages -d dist"

npm run build && npm run deploy
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| React 18 | UI framework |
| Vite 5 | Build tool & dev server |
| Framer Motion | Animations & transitions |
| react-intersection-observer | Scroll-triggered reveals |
| vite-plugin-obfuscator | JS obfuscation (production) |
| Terser | Minification (production) |
| JetBrains Mono / Syne / Space Mono | Typography |

---

© 2026 Vishal Thakur
