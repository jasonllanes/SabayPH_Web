# SabayPH Landing Page — Build Spec

> **For the AI coding agent reading this:** This is a complete, self-contained specification for building the SabayPH marketing landing page. Follow the steps in order. All file contents, commands, and design decisions are included. Do not skip steps. Do not substitute libraries. The final result is a working Vite + React + Tailwind + shadcn/ui landing page with live theme toggling.

---

## 0. Project Context

**SabayPH** is a trust-based coordination platform for real-world group activity in the Philippines (launching in Mindanao). The name *sabay* is Filipino for "together" or "alongside." The tagline is *"Wherever you go, someone's always by your side."*

The app organizes people into "rooms" around shared activities: Rotary service, travel, hiking, gaming, ride-sharing, café meetups, and volunteering. **Rotary is the only live category at launch**; the rest are "coming soon" but visitors can toggle each one on the landing page to preview the experience.

### Brand identity (extracted from the official logo)

The logo is a pixel-art badge of a Filipino mascot in a salakot (woven sun hat), holding the Philippine flag against a tropical mountain scene. The visual personality is **youthful + earthy + Filipino-rooted**, with a retro-pixel-game accent.

### Core color tokens

| Token | Hex | Role |
|---|---|---|
| Midnight | `#06131B` | Outline, dark surface, primary text on light |
| Flag blue | `#043E81` | Trust, primary brand, buttons |
| Flag red | `#C82718` | Accent, CTAs, hearts, alerts |
| Sun gold | `#EEA64C` | Highlight, action color, hover |
| Cream | `#F1EDE1` | Page background, light surface |
| Woven tan | `#D6C09D` | Borders, secondary surfaces |
| Forest | `#2E5748` | Volunteer category, nature, success |
| Bark | `#7F3B19` | Hiking, café category, warm earth |
| Sky | `#399FC8` | Travel, ride-share category |

### Landing page structure

Sections in order: **Navigation → Hero → Category toggle → Features → Trust & Safety → Tagline band → Waitlist → Footer**.

The category toggle is the interactive centerpiece: tapping any category card re-themes the entire page in 600ms using CSS color transitions. Only the Rotary card shows a "LIVE" badge; the rest show a pixel-styled "SOON" tag but are still fully toggleable for preview.

---

## 1. Stack

- **Vite** + **React** (JavaScript, not TypeScript — keep the setup light)
- **Tailwind CSS v3** (pinned to v3 — do not use v4, shadcn docs are still v3-aligned)
- **shadcn/ui** components (Button, Input, Badge — added manually, no CLI needed)
- **lucide-react** for icons
- **Google Fonts** for typography (Bricolage Grotesque + DM Sans + VT323)

---

## 2. Setup Commands

Run these in order from the parent folder where the project should live.

```bash
# Create the Vite project
npm create vite@latest sabayph -- --template react
cd sabayph
npm install

# Install Tailwind v3 (pinned — do not use v4)
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init -p

# Install path alias support
npm install -D @types/node

# Install icons and shadcn helpers
npm install lucide-react
npm install class-variance-authority clsx tailwind-merge
```

After all installs, do not run `npm run dev` yet — first replace the config files and create the component files below.

---

## 3. Configuration Files

### 3.1 Replace `tailwind.config.js`

```js
/** @type {import('tailwindcss').Config} */
export default {
  darkMode: ["class"],
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
    },
  },
  plugins: [],
}
```

### 3.2 Replace `src/index.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --radius: 0.5rem;
  }
}
```

### 3.3 Replace `vite.config.js`

```js
import path from "path"
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
})
```

### 3.4 Create `jsconfig.json` in the project root

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

## 4. Helper File

### 4.1 Create `src/lib/utils.js`

```js
import { clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs) {
  return twMerge(clsx(inputs))
}
```

---

## 5. shadcn/ui Components

Create the folder `src/components/ui/` and add the following three files.

### 5.1 `src/components/ui/button.jsx`

```jsx
import * as React from "react"
import { cva } from "class-variance-authority"
import { cn } from "@/lib/utils"

const buttonVariants = cva(
  "inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-slate-900 text-slate-50 hover:bg-slate-900/90",
        outline: "border border-slate-200 bg-white hover:bg-slate-100",
        ghost: "hover:bg-slate-100",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

const Button = React.forwardRef(
  ({ className, variant, size, ...props }, ref) => {
    return (
      <button
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    )
  }
)
Button.displayName = "Button"

export { Button, buttonVariants }
```

### 5.2 `src/components/ui/input.jsx`

```jsx
import * as React from "react"
import { cn } from "@/lib/utils"

const Input = React.forwardRef(({ className, type, ...props }, ref) => {
  return (
    <input
      type={type}
      className={cn(
        "flex h-10 w-full rounded-md border border-slate-200 bg-white px-3 py-2 text-sm placeholder:text-slate-400 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-slate-950 disabled:cursor-not-allowed disabled:opacity-50",
        className
      )}
      ref={ref}
      {...props}
    />
  )
})
Input.displayName = "Input"

export { Input }
```

### 5.3 `src/components/ui/badge.jsx`

```jsx
import * as React from "react"
import { cn } from "@/lib/utils"

function Badge({ className, ...props }) {
  return (
    <div
      className={cn(
        "inline-flex items-center rounded-full border border-slate-200 px-2.5 py-0.5 text-xs font-semibold transition-colors",
        className
      )}
      {...props}
    />
  )
}

export { Badge }
```

---

## 6. The Landing Page

### 6.1 Create `src/SabayPHLanding.jsx`

```jsx
import React, { useState, useEffect } from 'react';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Badge } from '@/components/ui/badge';
import {
  Mountain,
  Plane,
  Gamepad2,
  Car,
  Coffee,
  HeartHandshake,
  Shield,
  Users,
  MapPin,
  Sparkles,
  ArrowRight,
  Menu,
  Check,
} from 'lucide-react';

/**
 * SabayPH — Landing Page
 * Default theme: Heritage. Category toggles re-skin the page in real time.
 * Only "Rotary" is live; others are coming-soon but still selectable as preview themes.
 *
 * To swap in real category mascots later:
 *   Replace the <CategoryMascot /> placeholder with <img src={`/mascots/${cat.id}.png`} />
 */

// ---------- THEME DEFINITIONS ----------
// Each theme is sourced from colors that actually exist in the SabayPH logo.
const THEMES = {
  heritage: {
    name: 'Heritage',
    bg: '#F1EDE1',
    surface: '#FFFFFF',
    surfaceAlt: '#E9E2D0',
    primary: '#043E81',
    accent: '#C82718',
    highlight: '#EEA64C',
    text: '#06131B',
    textMuted: '#5A5448',
    border: '#D6C09D',
    badge: 'bg-[#043E81] text-[#F1EDE1]',
  },
  rotary: {
    name: 'Rotary',
    bg: '#F4ECDF',
    surface: '#FFFFFF',
    surfaceAlt: '#E9DCC0',
    primary: '#9F5E0F',
    accent: '#C82718',
    highlight: '#EEA64C',
    text: '#3F2414',
    textMuted: '#6B5440',
    border: '#D6C09D',
    badge: 'bg-[#9F5E0F] text-[#F4ECDF]',
  },
  travel: {
    name: 'Travel',
    bg: '#E8F2F7',
    surface: '#FFFFFF',
    surfaceAlt: '#CFE3EE',
    primary: '#1C6E94',
    accent: '#C82718',
    highlight: '#EEA64C',
    text: '#043E81',
    textMuted: '#3D6478',
    border: '#9CC3D6',
    badge: 'bg-[#1C6E94] text-[#E8F2F7]',
  },
  hiking: {
    name: 'Hiking',
    bg: '#EBE7D7',
    surface: '#FFFFFF',
    surfaceAlt: '#D9D1B6',
    primary: '#7F3B19',
    accent: '#2E5748',
    highlight: '#EEA64C',
    text: '#3F2414',
    textMuted: '#6B5440',
    border: '#C9B98E',
    badge: 'bg-[#7F3B19] text-[#EBE7D7]',
  },
  gaming: {
    name: 'Gaming',
    bg: '#0E1B26',
    surface: '#142536',
    surfaceAlt: '#1B3045',
    primary: '#EEA64C',
    accent: '#C82718',
    highlight: '#EEA64C',
    text: '#F1EDE1',
    textMuted: '#9DB0C2',
    border: '#2A405A',
    badge: 'bg-[#EEA64C] text-[#0E1B26]',
  },
  rideshare: {
    name: 'Ride-share',
    bg: '#F1EDE1',
    surface: '#FFFFFF',
    surfaceAlt: '#E2D7BC',
    primary: '#043E81',
    accent: '#EEA64C',
    highlight: '#C82718',
    text: '#06131B',
    textMuted: '#5A5448',
    border: '#D6C09D',
    badge: 'bg-[#043E81] text-[#F1EDE1]',
  },
  cafe: {
    name: 'Café',
    bg: '#F3E9D8',
    surface: '#FFFAF0',
    surfaceAlt: '#E0CFA8',
    primary: '#7F3B19',
    accent: '#9F5E0F',
    highlight: '#EEA64C',
    text: '#3F2414',
    textMuted: '#6B5440',
    border: '#D6C09D',
    badge: 'bg-[#7F3B19] text-[#F3E9D8]',
  },
  volunteer: {
    name: 'Volunteer',
    bg: '#E8EFE3',
    surface: '#FFFFFF',
    surfaceAlt: '#CADBC0',
    primary: '#2E5748',
    accent: '#C82718',
    highlight: '#EEA64C',
    text: '#1A332A',
    textMuted: '#52685B',
    border: '#A8C19A',
    badge: 'bg-[#2E5748] text-[#E8EFE3]',
  },
};

// ---------- CATEGORIES ----------
const CATEGORIES = [
  { id: 'rotary', name: 'Rotary', tagline: 'Service above self', Icon: HeartHandshake, status: 'live' },
  { id: 'travel', name: 'Travel', tagline: 'Find your kasama', Icon: Plane, status: 'soon' },
  { id: 'hiking', name: 'Hiking', tagline: 'Akyat together', Icon: Mountain, status: 'soon' },
  { id: 'gaming', name: 'Gaming', tagline: 'Squad up, laro tayo', Icon: Gamepad2, status: 'soon' },
  { id: 'rideshare', name: 'Ride-share', tagline: 'Split the sakay', Icon: Car, status: 'soon' },
  { id: 'cafe', name: 'Café', tagline: 'Kape catch-ups', Icon: Coffee, status: 'soon' },
  { id: 'volunteer', name: 'Volunteer', tagline: 'Tulong, sabay-sabay', Icon: Users, status: 'soon' },
];

// ---------- PIXEL HEART (decorative accent from the logo) ----------
const PixelHeart = ({ color = 'currentColor', size = 14 }) => (
  <svg width={size} height={size} viewBox="0 0 14 12" fill="none" aria-hidden="true">
    <rect x="1" y="2" width="2" height="2" fill={color} />
    <rect x="3" y="2" width="2" height="2" fill={color} />
    <rect x="9" y="2" width="2" height="2" fill={color} />
    <rect x="11" y="2" width="2" height="2" fill={color} />
    <rect x="1" y="4" width="12" height="2" fill={color} />
    <rect x="3" y="6" width="8" height="2" fill={color} />
    <rect x="5" y="8" width="4" height="2" fill={color} />
    <rect x="6" y="10" width="2" height="2" fill={color} />
  </svg>
);

const PixelPlus = ({ color = 'currentColor', size = 10 }) => (
  <svg width={size} height={size} viewBox="0 0 10 10" fill="none" aria-hidden="true">
    <rect x="4" y="0" width="2" height="10" fill={color} />
    <rect x="0" y="4" width="10" height="2" fill={color} />
  </svg>
);

// ---------- CATEGORY MASCOT PLACEHOLDER ----------
// Replace this whole component with <img src={`/mascots/${id}.png`} /> when you have the assets.
const CategoryMascot = ({ category, theme }) => {
  const { Icon } = category;
  return (
    <div
      className="relative flex aspect-square items-center justify-center overflow-hidden"
      style={{
        background: theme.surfaceAlt,
        border: `2px solid ${theme.border}`,
        borderRadius: '14px',
      }}
    >
      {/* pixel-art-feeling background grid */}
      <div
        className="absolute inset-0 opacity-20"
        style={{
          backgroundImage: `linear-gradient(${theme.border} 1px, transparent 1px), linear-gradient(90deg, ${theme.border} 1px, transparent 1px)`,
          backgroundSize: '12px 12px',
        }}
      />
      <Icon
        size={56}
        strokeWidth={1.5}
        style={{ color: theme.primary, position: 'relative', zIndex: 1 }}
      />
      <div className="absolute right-2 top-2">
        <PixelPlus color={theme.highlight} size={8} />
      </div>
    </div>
  );
};

// ---------- MAIN COMPONENT ----------
export default function SabayPHLanding() {
  const [activeCategory, setActiveCategory] = useState('heritage');
  const [email, setEmail] = useState('');
  const [submitted, setSubmitted] = useState(false);
  const theme = THEMES[activeCategory];

  // smooth root background transition
  useEffect(() => {
    document.documentElement.style.transition = 'background-color 600ms ease';
    document.documentElement.style.backgroundColor = theme.bg;
  }, [theme.bg]);

  const handleSubmit = (e) => {
    e.preventDefault();
    if (email) setSubmitted(true);
  };

  const currentCategory = CATEGORIES.find((c) => c.id === activeCategory);

  return (
    <div
      className="min-h-screen w-full"
      style={{
        background: theme.bg,
        color: theme.text,
        fontFamily: '"DM Sans", system-ui, sans-serif',
        transition: 'background-color 600ms ease, color 600ms ease',
      }}
    >
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Bricolage+Grotesque:wght@500;700;800&family=VT323&display=swap');
        .font-display { font-family: 'Bricolage Grotesque', serif; letter-spacing: -0.02em; }
        .font-pixel { font-family: 'VT323', monospace; letter-spacing: 0.02em; }
        @keyframes float-soft { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-6px); } }
        .float-soft { animation: float-soft 4s ease-in-out infinite; }
        @keyframes fade-rise { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
        .fade-rise { animation: fade-rise 700ms ease-out both; }
      `}</style>

      {/* ============ NAVIGATION ============ */}
      <nav
        className="sticky top-0 z-50 backdrop-blur-md"
        style={{
          background: `${theme.bg}E6`,
          borderBottom: `1px solid ${theme.border}`,
          transition: 'all 600ms ease',
        }}
      >
        <div className="mx-auto flex max-w-7xl items-center justify-between px-6 py-4 lg:px-12">
          <div className="flex items-center gap-2">
            <div
              className="flex h-9 w-9 items-center justify-center rounded-lg"
              style={{ background: theme.primary, color: theme.bg }}
            >
              <span className="font-display text-lg font-bold">S</span>
            </div>
            <span className="font-display text-xl font-bold" style={{ color: theme.text }}>
              Sabay<span style={{ color: theme.accent }}>PH</span>
            </span>
          </div>
          <div className="hidden items-center gap-8 md:flex">
            <a href="#categories" className="text-sm font-medium hover:opacity-70" style={{ color: theme.text }}>Categories</a>
            <a href="#features" className="text-sm font-medium hover:opacity-70" style={{ color: theme.text }}>Features</a>
            <a href="#trust" className="text-sm font-medium hover:opacity-70" style={{ color: theme.text }}>Trust & Safety</a>
            <a href="#waitlist" className="text-sm font-medium hover:opacity-70" style={{ color: theme.text }}>Waitlist</a>
          </div>
          <Button
            className="rounded-full font-medium"
            style={{ background: theme.primary, color: theme.bg, border: 'none' }}
            onClick={() => document.getElementById('waitlist')?.scrollIntoView({ behavior: 'smooth' })}
          >
            Join early
            <ArrowRight className="ml-1 h-4 w-4" />
          </Button>
          <button className="md:hidden" aria-label="Open menu">
            <Menu style={{ color: theme.text }} />
          </button>
        </div>
      </nav>

      {/* ============ HERO ============ */}
      <section className="relative overflow-hidden px-6 pb-20 pt-16 lg:px-12 lg:pt-24">
        <div className="mx-auto grid max-w-7xl gap-12 lg:grid-cols-2 lg:items-center">
          <div className="fade-rise">
            <div
              className="mb-6 inline-flex items-center gap-2 rounded-full px-4 py-1.5 text-xs font-medium"
              style={{ background: theme.surfaceAlt, color: theme.text }}
            >
              <PixelHeart color={theme.accent} size={12} />
              <span className="font-pixel text-base">PROUDLY MADE IN THE PHILIPPINES</span>
            </div>
            <h1
              className="font-display text-5xl font-extrabold leading-[1.05] sm:text-6xl lg:text-7xl"
              style={{ color: theme.text }}
            >
              Wherever you go,<br />
              <span style={{ color: theme.primary }}>someone&apos;s</span>{' '}
              <span style={{ color: theme.accent }}>always</span><br />
              by your side.
            </h1>
            <p
              className="mt-6 max-w-xl text-lg leading-relaxed"
              style={{ color: theme.textMuted }}
            >
              SabayPH is the trusted way to find your kasama for real-world adventures —
              from Rotary service projects to mountain climbs to weekend ride-shares.
              No more going alone.
            </p>
            <div className="mt-8 flex flex-wrap items-center gap-4">
              <Button
                size="lg"
                className="rounded-full px-7 py-6 text-base font-medium"
                style={{ background: theme.primary, color: theme.bg, border: 'none' }}
                onClick={() => document.getElementById('waitlist')?.scrollIntoView({ behavior: 'smooth' })}
              >
                Join the waitlist
                <ArrowRight className="ml-2 h-4 w-4" />
              </Button>
              <Button
                variant="outline"
                size="lg"
                className="rounded-full px-7 py-6 text-base font-medium"
                style={{
                  borderColor: theme.text,
                  color: theme.text,
                  background: 'transparent',
                }}
                onClick={() => document.getElementById('categories')?.scrollIntoView({ behavior: 'smooth' })}
              >
                Explore categories
              </Button>
            </div>
            <div className="mt-10 flex flex-wrap items-center gap-6 text-sm" style={{ color: theme.textMuted }}>
              <div className="flex items-center gap-2">
                <Shield size={16} style={{ color: theme.primary }} />
                <span>Verified members</span>
              </div>
              <div className="flex items-center gap-2">
                <MapPin size={16} style={{ color: theme.primary }} />
                <span>Launching in Mindanao</span>
              </div>
            </div>
          </div>

          {/* Hero mascot card */}
          <div className="fade-rise relative" style={{ animationDelay: '150ms' }}>
            <div
              className="float-soft relative aspect-square overflow-hidden rounded-3xl"
              style={{
                background: theme.surface,
                border: `3px solid ${theme.text}`,
                boxShadow: `8px 8px 0 ${theme.text}`,
              }}
            >
              <div
                className="absolute inset-0 opacity-30"
                style={{
                  backgroundImage: `linear-gradient(${theme.border} 1px, transparent 1px), linear-gradient(90deg, ${theme.border} 1px, transparent 1px)`,
                  backgroundSize: '20px 20px',
                }}
              />
              {/* Replace this block with: <img src="/logo.png" alt="SabayPH mascot" className="absolute inset-0 h-full w-full object-contain p-8" /> */}
              <div className="absolute inset-0 flex flex-col items-center justify-center p-8">
                <div
                  className="mb-4 flex h-32 w-32 items-center justify-center rounded-full"
                  style={{ background: theme.surfaceAlt, border: `4px solid ${theme.text}` }}
                >
                  {currentCategory ? (
                    <currentCategory.Icon size={64} strokeWidth={1.5} style={{ color: theme.primary }} />
                  ) : (
                    <HeartHandshake size={64} strokeWidth={1.5} style={{ color: theme.primary }} />
                  )}
                </div>
                <p className="font-pixel text-2xl" style={{ color: theme.text }}>
                  TARA, SABAY TAYO!
                </p>
                <p className="mt-2 text-sm" style={{ color: theme.textMuted }}>
                  Drop your logo / mascot image here
                </p>
              </div>
              <div className="absolute right-4 top-4">
                <PixelHeart color={theme.accent} size={20} />
              </div>
              <div className="absolute bottom-4 left-4">
                <PixelPlus color={theme.highlight} size={14} />
              </div>
            </div>
            <div
              className="absolute -bottom-4 -right-4 rounded-full px-4 py-2 font-pixel text-lg shadow-lg"
              style={{ background: theme.accent, color: '#F1EDE1' }}
            >
              SABAY!
            </div>
          </div>
        </div>
      </section>

      {/* ============ CATEGORY TOGGLE ============ */}
      <section id="categories" className="px-6 py-20 lg:px-12">
        <div className="mx-auto max-w-7xl">
          <div className="mb-10 flex flex-col items-start justify-between gap-4 md:flex-row md:items-end">
            <div>
              <p
                className="font-pixel text-base uppercase tracking-wide"
                style={{ color: theme.accent }}
              >
                Pick your vibe
              </p>
              <h2
                className="font-display mt-2 text-4xl font-bold leading-tight sm:text-5xl"
                style={{ color: theme.text }}
              >
                Six ways to find<br />your people.
              </h2>
            </div>
            <p className="max-w-md text-base" style={{ color: theme.textMuted }}>
              Tap any category to preview the experience. Rotary is live —
              the rest are launching soon, one by one.
            </p>
          </div>

          <div className="grid grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-7">
            <button
              onClick={() => setActiveCategory('heritage')}
              className="group relative flex flex-col items-center justify-center rounded-2xl p-4 transition-all hover:scale-[1.02]"
              style={{
                background: activeCategory === 'heritage' ? theme.text : theme.surface,
                color: activeCategory === 'heritage' ? theme.bg : theme.text,
                border: `2px solid ${theme.text}`,
                minHeight: '180px',
              }}
            >
              <Sparkles size={32} strokeWidth={1.5} />
              <p className="font-display mt-3 text-lg font-bold">Default</p>
              <p className="font-pixel text-sm opacity-80">HERITAGE</p>
            </button>

            {CATEGORIES.map((cat) => {
              const isActive = activeCategory === cat.id;
              return (
                <button
                  key={cat.id}
                  onClick={() => setActiveCategory(cat.id)}
                  className="group relative flex flex-col items-center justify-center rounded-2xl p-4 transition-all hover:scale-[1.02]"
                  style={{
                    background: isActive ? theme.primary : theme.surface,
                    color: isActive ? theme.bg : theme.text,
                    border: `2px solid ${isActive ? theme.primary : theme.border}`,
                    minHeight: '180px',
                  }}
                >
                  {cat.status === 'live' && (
                    <Badge
                      className="absolute -top-2 right-3 rounded-full px-2 py-0.5 text-[10px] font-bold"
                      style={{ background: theme.accent, color: '#F1EDE1', border: 'none' }}
                    >
                      LIVE
                    </Badge>
                  )}
                  {cat.status === 'soon' && (
                    <span
                      className="font-pixel absolute -top-2 right-3 rounded-full px-2 py-0.5 text-[10px]"
                      style={{
                        background: isActive ? theme.bg : theme.surfaceAlt,
                        color: isActive ? theme.text : theme.textMuted,
                      }}
                    >
                      SOON
                    </span>
                  )}
                  <cat.Icon size={32} strokeWidth={1.5} />
                  <p className="font-display mt-3 text-lg font-bold">{cat.name}</p>
                  <p className="font-pixel text-sm opacity-80">{cat.tagline.toUpperCase()}</p>
                </button>
              );
            })}
          </div>

          {activeCategory !== 'heritage' && currentCategory && (
            <div
              className="mt-10 grid gap-6 rounded-3xl p-8 lg:grid-cols-2 lg:items-center lg:p-12"
              style={{
                background: theme.surface,
                border: `2px solid ${theme.border}`,
              }}
            >
              <div>
                <div className="mb-4 flex items-center gap-3">
                  <currentCategory.Icon size={28} style={{ color: theme.primary }} />
                  <span className={`rounded-full px-3 py-1 text-xs font-bold ${theme.badge}`}>
                    {currentCategory.status === 'live' ? 'AVAILABLE NOW' : 'COMING SOON'}
                  </span>
                </div>
                <h3 className="font-display text-3xl font-bold sm:text-4xl" style={{ color: theme.text }}>
                  {currentCategory.name} rooms,<br />the SabayPH way.
                </h3>
                <p className="mt-4 text-base leading-relaxed" style={{ color: theme.textMuted }}>
                  {categoryCopy(currentCategory.id)}
                </p>
                <div className="mt-6 flex items-center gap-3">
                  {currentCategory.status === 'live' ? (
                    <Button
                      className="rounded-full"
                      style={{ background: theme.primary, color: theme.bg, border: 'none' }}
                    >
                      Get started
                      <ArrowRight className="ml-2 h-4 w-4" />
                    </Button>
                  ) : (
                    <Button
                      variant="outline"
                      className="rounded-full"
                      style={{ borderColor: theme.text, color: theme.text, background: 'transparent' }}
                      onClick={() => document.getElementById('waitlist')?.scrollIntoView({ behavior: 'smooth' })}
                    >
                      Notify me when it launches
                    </Button>
                  )}
                </div>
              </div>
              <CategoryMascot category={currentCategory} theme={theme} />
            </div>
          )}
        </div>
      </section>

      {/* ============ FEATURES ============ */}
      <section id="features" className="px-6 py-20 lg:px-12" style={{ background: theme.surfaceAlt }}>
        <div className="mx-auto max-w-7xl">
          <div className="mb-12 max-w-2xl">
            <p className="font-pixel text-base uppercase tracking-wide" style={{ color: theme.accent }}>
              What you get
            </p>
            <h2 className="font-display mt-2 text-4xl font-bold leading-tight sm:text-5xl" style={{ color: theme.text }}>
              Built for real-world coordination, not endless scrolling.
            </h2>
          </div>

          <div className="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            {FEATURES.map((f, i) => (
              <div
                key={i}
                className="rounded-2xl p-6 transition-all hover:-translate-y-1"
                style={{
                  background: theme.surface,
                  border: `2px solid ${theme.border}`,
                }}
              >
                <div
                  className="mb-4 flex h-12 w-12 items-center justify-center rounded-xl"
                  style={{ background: theme.surfaceAlt, color: theme.primary }}
                >
                  <f.Icon size={24} strokeWidth={1.5} />
                </div>
                <h3 className="font-display text-xl font-bold" style={{ color: theme.text }}>
                  {f.title}
                </h3>
                <p className="mt-2 text-sm leading-relaxed" style={{ color: theme.textMuted }}>
                  {f.body}
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* ============ TRUST & SAFETY ============ */}
      <section id="trust" className="px-6 py-20 lg:px-12">
        <div className="mx-auto max-w-7xl">
          <div className="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div>
              <p className="font-pixel text-base uppercase tracking-wide" style={{ color: theme.accent }}>
                Trust comes first
              </p>
              <h2 className="font-display mt-2 text-4xl font-bold leading-tight sm:text-5xl" style={{ color: theme.text }}>
                Going with strangers shouldn&apos;t feel like one.
              </h2>
              <p className="mt-6 text-lg leading-relaxed" style={{ color: theme.textMuted }}>
                Every SabayPH room is built on verified identity, reputation history,
                and approval controls — so organizers stay in charge and members stay safe.
              </p>
              <ul className="mt-8 space-y-4">
                {TRUST_ITEMS.map((item, i) => (
                  <li key={i} className="flex items-start gap-3">
                    <div
                      className="mt-0.5 flex h-6 w-6 flex-shrink-0 items-center justify-center rounded-full"
                      style={{ background: theme.primary, color: theme.bg }}
                    >
                      <Check size={14} strokeWidth={3} />
                    </div>
                    <div>
                      <p className="font-display font-bold" style={{ color: theme.text }}>{item.title}</p>
                      <p className="text-sm" style={{ color: theme.textMuted }}>{item.body}</p>
                    </div>
                  </li>
                ))}
              </ul>
            </div>
            <div
              className="relative aspect-[4/5] overflow-hidden rounded-3xl p-8"
              style={{
                background: theme.surface,
                border: `3px solid ${theme.text}`,
                boxShadow: `8px 8px 0 ${theme.text}`,
              }}
            >
              <div
                className="absolute inset-0 opacity-20"
                style={{
                  backgroundImage: `radial-gradient(circle, ${theme.border} 1.5px, transparent 1.5px)`,
                  backgroundSize: '24px 24px',
                }}
              />
              <div className="relative flex h-full flex-col justify-between">
                <div>
                  <Shield size={48} style={{ color: theme.primary }} />
                  <p className="font-pixel mt-4 text-lg" style={{ color: theme.accent }}>VERIFIED MEMBER</p>
                  <p className="font-display mt-2 text-3xl font-bold leading-tight" style={{ color: theme.text }}>
                    Identity checked.<br />Reputation earned.
                  </p>
                </div>
                <div className="flex items-center gap-2">
                  {[...Array(5)].map((_, i) => (
                    <PixelHeart key={i} color={theme.accent} size={20} />
                  ))}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* ============ TAGLINE / MANIFESTO BAND ============ */}
      <section
        className="px-6 py-24 lg:px-12"
        style={{
          background: theme.text,
          color: theme.bg,
          transition: 'all 600ms ease',
        }}
      >
        <div className="mx-auto max-w-5xl text-center">
          <div className="mb-6 flex justify-center gap-2">
            <PixelHeart color={theme.accent} size={20} />
            <PixelPlus color={theme.highlight} size={16} />
            <PixelHeart color={theme.accent} size={20} />
          </div>
          <p
            className="font-display text-4xl font-extrabold leading-[1.1] sm:text-6xl lg:text-7xl"
            style={{ color: theme.bg }}
          >
            <span style={{ color: theme.highlight }}>Sabay-sabay</span> tayo.<br />
            Mas masaya kapag kasama.
          </p>
          <p className="mx-auto mt-8 max-w-2xl text-lg opacity-80" style={{ color: theme.bg }}>
            We&apos;re building the trusted way Filipinos coordinate real-world adventures —
            from your barangay to the next island over.
          </p>
        </div>
      </section>

      {/* ============ WAITLIST ============ */}
      <section id="waitlist" className="px-6 py-20 lg:px-12">
        <div className="mx-auto max-w-3xl text-center">
          <p className="font-pixel text-base uppercase tracking-wide" style={{ color: theme.accent }}>
            Be the first kasama
          </p>
          <h2 className="font-display mt-2 text-4xl font-bold leading-tight sm:text-5xl" style={{ color: theme.text }}>
            Join the SabayPH waitlist.
          </h2>
          <p className="mt-4 text-lg" style={{ color: theme.textMuted }}>
            Get early access, exclusive launch perks, and a verified badge from day one.
          </p>

          {!submitted ? (
            <form onSubmit={handleSubmit} className="mx-auto mt-8 flex max-w-md flex-col gap-3 sm:flex-row">
              <Input
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="your@email.com"
                required
                className="h-12 rounded-full border-2 px-5 text-base"
                style={{
                  background: theme.surface,
                  borderColor: theme.border,
                  color: theme.text,
                }}
              />
              <Button
                type="submit"
                className="h-12 rounded-full px-7 text-base font-medium"
                style={{ background: theme.primary, color: theme.bg, border: 'none' }}
              >
                Join waitlist
                <ArrowRight className="ml-1 h-4 w-4" />
              </Button>
            </form>
          ) : (
            <div
              className="mx-auto mt-8 max-w-md rounded-2xl p-6"
              style={{ background: theme.surface, border: `2px solid ${theme.primary}` }}
            >
              <div className="mx-auto mb-3 flex h-10 w-10 items-center justify-center rounded-full" style={{ background: theme.primary }}>
                <Check size={20} strokeWidth={3} style={{ color: theme.bg }} />
              </div>
              <p className="font-display text-xl font-bold" style={{ color: theme.text }}>
                Salamat, kasama!
              </p>
              <p className="mt-1 text-sm" style={{ color: theme.textMuted }}>
                You&apos;re on the list. We&apos;ll be in touch.
              </p>
            </div>
          )}

          <p className="mt-6 text-xs" style={{ color: theme.textMuted }}>
            No spam. Unsubscribe anytime. We respect your inbox.
          </p>
        </div>
      </section>

      {/* ============ FOOTER ============ */}
      <footer
        className="px-6 py-12 lg:px-12"
        style={{
          background: theme.surfaceAlt,
          borderTop: `1px solid ${theme.border}`,
          transition: 'all 600ms ease',
        }}
      >
        <div className="mx-auto max-w-7xl">
          <div className="grid gap-8 md:grid-cols-4">
            <div className="md:col-span-2">
              <div className="flex items-center gap-2">
                <div
                  className="flex h-9 w-9 items-center justify-center rounded-lg"
                  style={{ background: theme.primary, color: theme.bg }}
                >
                  <span className="font-display text-lg font-bold">S</span>
                </div>
                <span className="font-display text-xl font-bold" style={{ color: theme.text }}>
                  Sabay<span style={{ color: theme.accent }}>PH</span>
                </span>
              </div>
              <p className="mt-3 max-w-sm text-sm" style={{ color: theme.textMuted }}>
                A trusted coordination platform for real-world group activity. Built in Mindanao, made for the Philippines.
              </p>
            </div>
            <div>
              <p className="font-display text-sm font-bold uppercase tracking-wide" style={{ color: theme.text }}>
                Product
              </p>
              <ul className="mt-3 space-y-2 text-sm" style={{ color: theme.textMuted }}>
                <li><a href="#categories" className="hover:opacity-70">Categories</a></li>
                <li><a href="#features" className="hover:opacity-70">Features</a></li>
                <li><a href="#trust" className="hover:opacity-70">Trust & Safety</a></li>
              </ul>
            </div>
            <div>
              <p className="font-display text-sm font-bold uppercase tracking-wide" style={{ color: theme.text }}>
                Company
              </p>
              <ul className="mt-3 space-y-2 text-sm" style={{ color: theme.textMuted }}>
                <li><a href="#" className="hover:opacity-70">About</a></li>
                <li><a href="#" className="hover:opacity-70">Contact</a></li>
                <li><a href="#" className="hover:opacity-70">Privacy</a></li>
              </ul>
            </div>
          </div>
          <div
            className="mt-10 flex flex-col items-start justify-between gap-3 border-t pt-6 sm:flex-row sm:items-center"
            style={{ borderColor: theme.border }}
          >
            <p className="text-xs" style={{ color: theme.textMuted }}>
              © {new Date().getFullYear()} SabayPH. Made with <PixelHeart color={theme.accent} size={10} /> in the Philippines.
            </p>
            <p className="font-pixel text-sm" style={{ color: theme.accent }}>
              TARA, SABAY TAYO!
            </p>
          </div>
        </div>
      </footer>
    </div>
  );
}

// ---------- DATA ----------
const FEATURES = [
  { Icon: Users, title: 'Rooms, not feeds', body: 'Every plan lives in its own room. Group chat, itinerary, attendance — all in one place.' },
  { Icon: Shield, title: 'Verified members', body: 'ID checks and reputation history mean you always know who you\'re going with.' },
  { Icon: MapPin, title: 'Route matching', body: 'Find people heading the same way and split the sakay automatically.' },
  { Icon: HeartHandshake, title: 'Organizer tools', body: 'Waitlists, approval filters, recurring schedules — built for the people who run things.' },
  { Icon: Sparkles, title: 'Trusted badges', body: 'Earn reputation marks for showing up, hosting well, and being a good kasama.' },
  { Icon: Coffee, title: 'Local perks', body: 'Partner cafés, vans, and resorts give SabayPH members exclusive discounts.' },
];

const TRUST_ITEMS = [
  { title: 'Verified identity', body: 'Government ID checks and selfie verification for every host.' },
  { title: 'Reputation that follows you', body: 'Reviews and attendance history travel with your profile across all rooms.' },
  { title: 'Organizer-led approval', body: 'Hosts choose who joins. Filter by age, verification level, or experience.' },
  { title: 'Reportable, accountable', body: 'In-app reporting with real moderators — not bots — reviewing every case.' },
];

function categoryCopy(id) {
  const copy = {
    rotary: 'Coordinate Rotary Club service projects, fundraisers, and chapter meetings — all in one trusted space. Track attendance, manage RSVPs, and keep your chapter active and engaged.',
    travel: 'Find verified travel kasama for trips across the Philippines. From Siargao to Sagada, never go alone again.',
    hiking: 'Connect with experienced hikers and mountaineers. Skill-level filters, gear lists, and trusted trail buddies.',
    gaming: 'Host tournaments, find squads, and organize LAN nights. Bracket tools, team balancing, and prize tracking included.',
    rideshare: 'Split rides, fuel costs, and routes with verified locals heading the same way. Safer than hailing strangers.',
    cafe: 'Discover meet-ups at the country\'s best cafés. Book a seat, find your community, and enjoy partner discounts.',
    volunteer: 'Join community service drives, donation runs, and barangay initiatives organized by trusted NGOs and groups.',
  };
  return copy[id] || '';
}
```

---

## 7. Wire It Into the App

### 7.1 Replace `src/App.jsx`

```jsx
import SabayPHLanding from './SabayPHLanding'

function App() {
  return <SabayPHLanding />
}

export default App
```

### 7.2 Delete unused files

- Delete `src/App.css`

---

## 8. Run It

```bash
npm run dev
```

Open `http://localhost:5173` in the browser. Verify:

1. The page loads with the Heritage (cream/blue/red) theme by default.
2. Scrolling reveals: Navigation, Hero, Category Toggle (8 buttons including "Default"), Features (6 cards), Trust & Safety, dark Tagline band, Waitlist form, Footer.
3. Clicking any category card re-themes the entire page smoothly. Rotary has a red "LIVE" badge; others show a "SOON" tag.
4. Below the category grid, a detail preview card appears when any category other than Default is selected.
5. The waitlist form submits to local state and shows a "Salamat, kasama!" confirmation.

---

## 9. Final Folder Structure

```
sabayph/
├── src/
│   ├── components/
│   │   └── ui/
│   │       ├── button.jsx
│   │       ├── input.jsx
│   │       └── badge.jsx
│   ├── lib/
│   │   └── utils.js
│   ├── App.jsx
│   ├── SabayPHLanding.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── jsconfig.json
├── package.json
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

---

## 10. Next Steps (Out of Scope for This Spec — Do Not Implement Unless Asked)

- Wire the waitlist form to a real backend (Resend, Loops, ConvertKit, or a Google Form).
- Replace the hero mascot placeholder with the actual logo at `public/logo.png` — edit the marked comment block in `SabayPHLanding.jsx`.
- Replace the `<CategoryMascot />` placeholder with real generated mascot images at `public/mascots/{categoryId}.png`.
- Build a mobile menu drawer (the `Menu` icon button in the nav is currently a stub).
- Add SEO meta tags and Open Graph images in `index.html`.

---

## 11. Critical Rules for the Agent

1. **Do not** swap Tailwind v3 for v4. The setup will break.
2. **Do not** install the shadcn CLI. The three component files above are sufficient.
3. **Do not** add TypeScript. The whole project is JavaScript.
4. **Do not** modify the `THEMES` object color values without explicit instruction — they are sourced from the official logo.
5. **Do not** remove the Filipino-language accents (sabay, kasama, akyat, sakay, kape, tulong, salamat, tara). They are core to the brand voice.
6. **Do not** add libraries that are not listed in Section 2. Keep dependencies minimal.

End of spec.
