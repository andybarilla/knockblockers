# Knock Blockers Astro Site Conversion — Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Convert knockblockers.com from PHP to an Astro 5 static site, cloning the Tinker's Damn site architecture and reskinning with Knock Blockers branding.

**Architecture:** Static site generation with Astro 5, Tailwind CSS 4, MDX blog posts, Bandsintown API for shows, Bandcamp/YouTube embeds. Components cloned from `../tinkersdamn` and reskinned with red/black/white palette, Lato + Libre Franklin fonts, flat card styling.

**Tech Stack:** Astro 5, Tailwind CSS 4, TypeScript, MDX, astro-embed, astro-social-share

**Spec:** `docs/superpowers/specs/2026-03-11-astro-site-conversion-design.md`

---

## Chunk 1: Project Scaffolding & Core Layout

### Task 1: Initialize Astro project

**Files:**
- Create: `package.json`
- Create: `astro.config.mjs`
- Create: `tsconfig.json`

- [ ] **Step 1: Create package.json**

```json
{
  "name": "knockblockers",
  "type": "module",
  "version": "0.0.1",
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "astro": "astro"
  },
  "dependencies": {
    "@astrojs/mdx": "^4.3.7",
    "@tailwindcss/vite": "^4.1.14",
    "astro": "^5.14.6",
    "astro-embed": "^0.9.1",
    "astro-social-share": "^2.2.0",
    "tailwindcss": "^4.1.14"
  }
}
```

Write to `package.json`.

- [ ] **Step 2: Create astro.config.mjs**

```javascript
// @ts-check
import { defineConfig } from "astro/config";
import tailwindcss from "@tailwindcss/vite";
import mdx from "@astrojs/mdx";

// https://astro.build/config
export default defineConfig({
  vite: {
    plugins: [tailwindcss()],
  },
  integrations: [mdx()],
});
```

- [ ] **Step 3: Create tsconfig.json**

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

- [ ] **Step 4: Install dependencies**

Run: `npm install`
Expected: `node_modules` created, `package-lock.json` generated.

- [ ] **Step 5: Commit**

```bash
git add package.json package-lock.json astro.config.mjs tsconfig.json
git commit -m "feat: initialize Astro project with Tailwind and MDX"
```

---

### Task 2: Copy assets and create favicon

**Files:**
- Create: `src/assets/simplelogo.png`
- Create: `public/favicon.svg`

- [ ] **Step 1: Create directories and copy logo**

```bash
mkdir -p src/assets public
cp ../knock-blockers-web/static/img/simplelogo.png src/assets/
```

- [ ] **Step 2: Create favicon.svg**

The current site uses `.ico` favicons. Create a simple SVG favicon for the new site.

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
  <rect width="32" height="32" rx="4" fill="#BE1E2D"/>
  <text x="50%" y="55%" text-anchor="middle" dominant-baseline="middle" font-family="sans-serif" font-weight="900" font-size="18" fill="white">KB</text>
</svg>
```

Write to `public/favicon.svg`.

- [ ] **Step 3: Commit**

```bash
git add src/assets/ public/
git commit -m "feat: add logo and favicon assets"
```

---

### Task 3: Create global CSS with Knock Blockers theme

**Files:**
- Create: `src/styles/global.css`

- [ ] **Step 1: Write global.css**

This replaces the Tinker's Damn color scheme with Knock Blockers branding. Key differences:
- White background instead of dark
- Red (#BE1E2D) primary instead of green
- Lato + Libre Franklin instead of Inter + Playfair Display
- No glassmorphism, glow effects, or animated backgrounds
- H1 uses the houndstooth/checkerboard diagonal pattern from the current site's `main.css` (four overlapping linear-gradients at 45deg/-45deg with black on a red background)
- H2 uses black background with white text

```css
@import "tailwindcss";

@theme {
    --font-sans: 'Lato', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    --font-display: 'Libre Franklin', Georgia, serif;

    --color-kb-red: #BE1E2D;
    --color-kb-red-dark: #A00D1F;
    --color-kb-red-50: #fef2f2;
    --color-kb-red-100: #fee2e2;
    --color-kb-red-200: #fecaca;
    --color-kb-red-300: #fca5a5;
    --color-kb-red-400: #f87171;
    --color-kb-red-500: #BE1E2D;
    --color-kb-red-600: #A00D1F;
    --color-kb-red-700: #8B0A1A;
    --color-kb-red-800: #6B0815;
    --color-kb-red-900: #4A0510;
}

@layer base {
    body {
        background: #ffffff;
        color: #333333;
        font-family: var(--font-sans);
        font-weight: 400;
        min-height: 100vh;
    }

    h1, h2, h3, h4, h5, h6 {
        font-family: var(--font-display);
    }

    h1 {
        font-weight: 900;
        text-align: center;
        text-transform: uppercase;
        font-size: clamp(2rem, 5vw, 3rem);
        color: white;
        -webkit-text-stroke: 1px black;
        text-shadow:
            3px 3px 0 #000,
            -1px -1px 0 #000,
            1px -1px 0 #000,
            -1px 1px 0 #000,
            1px 1px 0 #000;
        background-image:
            linear-gradient(45deg, #000 25%, transparent 25%),
            linear-gradient(-45deg, #000 25%, transparent 25%),
            linear-gradient(45deg, transparent 75%, #000 75%),
            linear-gradient(-45deg, transparent 75%, #000 75%);
        background-size: 50px 50px;
        background-position: 0 0, 25px 0, 25px -25px, 0px 25px;
        background-color: #BE1E2D;
        padding: 0.5rem;
        margin: 0 -1.25rem 1rem -1.25rem;
    }

    h2 {
        font-family: var(--font-display);
        font-weight: 900;
        text-transform: uppercase;
        background-color: black;
        color: white;
        padding: 0.5rem;
        margin: 0.5rem -1.25rem 0.5rem -1.25rem;
        font-size: clamp(1.25rem, 3vw, 1.75rem);
    }

    h3 {
        color: #333333;
        font-size: clamp(1.25rem, 2.5vw, 1.75rem);
        font-weight: 700;
    }

    p {
        font-weight: 400;
        font-size: clamp(1rem, 1.25vw, 1.125rem);
        line-height: 1.7;
        padding: 0.5em 0;
    }

    a {
        color: #BE1E2D;
        text-decoration: none;
        transition: color 0.2s ease;
    }

    a:hover {
        color: #A00D1F;
    }
}

@layer utilities {
    .hover-lift {
        transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .hover-lift:hover {
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    .font-display {
        font-family: var(--font-display);
    }

    .font-body {
        font-family: var(--font-sans);
    }

    /* Reset heading styles for non-content contexts (sidebar, etc.) */
    .heading-reset {
        background: transparent;
        color: #333333;
        -webkit-text-stroke: 0;
        text-shadow: none;
        text-transform: none;
        padding: 0;
        margin: 0;
        font-size: 1rem;
    }
}
```

- [ ] **Step 2: Verify build compiles**

Run: `npx astro check` (may not work yet without pages — that's fine)

- [ ] **Step 3: Commit**

```bash
git add src/styles/global.css
git commit -m "feat: add Knock Blockers Tailwind theme and global CSS"
```

---

### Task 4: Create BaseHead component

**Files:**
- Create: `src/components/BaseHead.astro`

- [ ] **Step 1: Write BaseHead.astro**

Shared `<head>` content used by both Layout.astro and the custom home page layout. Prevents duplication.

```astro
---
import { ClientRouter } from 'astro:transitions';

interface Props {
    title?: string;
    description?: string;
}

const { title = 'Knock Blockers', description = 'Ska punk from Colorado Springs' } = Astro.props;
const pageTitle = title === 'Knock Blockers' ? title : `${title} - Knock Blockers`;
---
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width"/>
<link rel="icon" href="/favicon.svg" type="image/svg+xml"/>
<meta name="generator" content={Astro.generator}/>
<title>{pageTitle}</title>
<meta name="description" content={description}/>
<meta property="og:title" content={pageTitle}/>
<meta property="og:description" content={description}/>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lato:wght@300;400;700;900&family=Libre+Franklin:wght@900&display=swap" rel="stylesheet">
<ClientRouter />
```

- [ ] **Step 2: Commit**

```bash
git add src/components/BaseHead.astro
git commit -m "feat: add BaseHead component for shared head content"
```

---

### Task 5: Create Layout component

**Files:**
- Create: `src/layouts/Layout.astro`

- [ ] **Step 1: Write Layout.astro**

Uses BaseHead for shared `<head>` content. Adapts Tinker's Damn Layout with KB branding.

```astro
---
import '../styles/global.css';
import BaseHead from '../components/BaseHead.astro';
import Header from "../components/Header.astro";
import Sidebar from "../components/Sidebar.astro";

interface Props {
    title?: string;
    description?: string;
}

const { title, description } = Astro.props;
---
<!doctype html>
<html lang="en">
<head>
    <BaseHead title={title} description={description} />
</head>
<body>
<Header/>
<div class="flex flex-col lg:flex-row">
    <div class="p-5 lg:max-w-6xl md:max-w-4xl w-full mx-auto">
        <slot/>
    </div>
    <div class="w-full lg:w-72 px-5 lg:px-0">
        <Sidebar />
    </div>
</div>
</body>
</html>
```

Note: This file depends on Header and Sidebar components which will be created in the next tasks. The dev server will error until those are created — that's expected.

- [ ] **Step 2: Commit**

```bash
git add src/layouts/Layout.astro
git commit -m "feat: add main Layout component with KB branding"
```

---

### Task 6: Create Header component

**Files:**
- Create: `src/components/Header.astro`

- [ ] **Step 1: Write Header.astro**

Adapted from Tinker's Damn. Key changes: KB logo, red color scheme for scroll transition, no parallax.

```astro
---
import Navigation from './Navigation.astro';
import logo from '../assets/simplelogo.png';
import { Image } from 'astro:assets';

interface Props {
    showLogo?: boolean;
}

const { showLogo = true } = Astro.props;
---
<header id="site-header" class="transition-all duration-300">
    {showLogo && (
        <div class="logo-container flex justify-center py-4">
            <a href="/">
                <Image src={logo} alt="Knock Blockers" width={400} class="max-w-full h-auto" />
            </a>
        </div>
    )}
    <Navigation />
</header>

<script>
    function initHeader() {
        const header = document.getElementById('site-header');
        if (!header) return;

        const scrollThreshold = 200;

        window.addEventListener('scroll', () => {
            if (window.scrollY > scrollThreshold) {
                header.classList.add('header-scrolled');
            } else {
                header.classList.remove('header-scrolled');
            }
        }, { passive: true });
    }

    document.addEventListener('DOMContentLoaded', initHeader);
    document.addEventListener('astro:page-load', initHeader);
</script>

<style>
    .header-scrolled {
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    }
</style>
```

- [ ] **Step 2: Commit**

```bash
git add src/components/Header.astro
git commit -m "feat: add Header component with logo and scroll behavior"
```

---

### Task 7: Create Navigation component

**Files:**
- Create: `src/components/Navigation.astro`

- [ ] **Step 1: Write Navigation.astro**

Adapted from Tinker's Damn. Key changes: red gradient instead of purple/green, KB nav links, simplified styling.

```astro
---
const navLinks = [
    { href: '/shows', label: 'Shows' },
    { href: '/music', label: 'Music' },
    { href: '/videos', label: 'Videos' },
    { href: '/about', label: 'About' },
    { href: '/booking', label: 'Booking' },
];
---
<nav id="main-nav" class="nav-bar sticky top-0 z-50">
    <!-- Desktop nav -->
    <ul class="hidden md:flex justify-end list-none m-0">
        {navLinks.map(link => (
            <li>
                <a href={link.href} class="nav-link block px-6 py-4 text-white font-bold transition-colors duration-200 hover:bg-kb-red-dark">
                    {link.label}
                </a>
            </li>
        ))}
    </ul>

    <!-- Mobile hamburger -->
    <div class="md:hidden flex justify-between items-center px-4 py-3">
        <span class="text-white font-bold text-lg">Menu</span>
        <button id="mobile-menu-btn" class="text-white p-2" aria-label="Toggle menu">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
        </button>
    </div>

    <!-- Mobile menu -->
    <ul id="mobile-menu" class="md:hidden hidden list-none m-0">
        {navLinks.map(link => (
            <li>
                <a href={link.href} class="block px-6 py-4 text-white text-center font-bold border-t border-white/10 transition-colors duration-200 hover:bg-kb-red-dark">
                    {link.label}
                </a>
            </li>
        ))}
    </ul>
</nav>

<script>
    function initMobileMenu() {
        const btn = document.getElementById('mobile-menu-btn');
        const menu = document.getElementById('mobile-menu');
        if (!btn || !menu) return;

        btn.addEventListener('click', () => {
            menu.classList.toggle('hidden');
        });
    }

    document.addEventListener('DOMContentLoaded', initMobileMenu);
    document.addEventListener('astro:page-load', initMobileMenu);
</script>

<style>
    .nav-bar {
        background: linear-gradient(90deg, #A00D1F 0%, #BE1E2D 35%, #BE1E2D 100%);
    }
</style>
```

- [ ] **Step 2: Commit**

```bash
git add src/components/Navigation.astro
git commit -m "feat: add Navigation component with red gradient and mobile menu"
```

---

### Task 8: Create Sidebar component

**Files:**
- Create: `src/components/Sidebar.astro`

- [ ] **Step 1: Write Sidebar.astro**

Simplified from Tinker's Damn. Bandsintown mailing list widget for Knock Blockers. No glassmorphism or glow effects. Uses `heading-reset` utility to override global h3 styles cleanly.

```astro
---
---
<aside class="sidebar lg:sticky lg:top-20 mt-8 lg:mt-0">
    <div class="border border-gray-200 rounded-lg p-4 bg-gray-50">
        <h3 class="heading-reset text-lg font-bold text-center mb-4">Stay Connected</h3>
        <p class="text-sm text-gray-600 text-center mb-4">Sign up for updates on shows and releases.</p>
        <div class="flex justify-center">
            <iframe
                src="https://www.bandsintown.com/artist-subscribe/Knock%20Blockers?bg_color=%23FFFFFF&text_color=%23333333&link_color=%23BE1E2D"
                style="width: 100%; max-width: 300px; height: 120px; border: 0;"
                title="Knock Blockers mailing list signup"
            ></iframe>
        </div>
    </div>
</aside>
```

- [ ] **Step 2: Commit**

```bash
git add src/components/Sidebar.astro
git commit -m "feat: add Sidebar component with Bandsintown mailing list"
```

---

### Task 9: Create placeholder index page and verify dev server

**Files:**
- Create: `src/pages/index.astro`

- [ ] **Step 1: Write a minimal index.astro**

```astro
---
import Layout from '../layouts/Layout.astro';
---
<Layout title="Home" description="Knock Blockers - Ska punk from Colorado Springs">
    <h1>Knock Blockers</h1>
    <p>Site coming soon.</p>
</Layout>
```

- [ ] **Step 2: Start dev server and verify**

Run: `npx astro dev`
Expected: Server starts on `localhost:4321`. Navigate to it and confirm:
- Logo displays
- Red gradient navigation bar renders
- Sidebar shows
- H1 has the diagonal houndstooth pattern (red background with black diamond pattern)
- White background, correct fonts (Lato body, Libre Franklin headings)

- [ ] **Step 3: Commit**

```bash
git add src/pages/index.astro
git commit -m "feat: add placeholder home page and verify dev server"
```

---

## Chunk 2: Content Pages

### Task 10: Create Shows page with Bandsintown integration

**Files:**
- Create: `src/components/ShowsCalendar.astro`
- Create: `src/pages/shows.astro`

- [ ] **Step 1: Write ShowsCalendar.astro**

Adapted from Tinker's Damn `Bandcamp.astro` (renamed for clarity). Key changes: KB red accent color for calendar dates, white background card style, no glow effects on hover.

```astro
---
const {upcoming = true, calendarBgColor = 'bg-red-600'} = Astro.props;

const bandName = encodeURIComponent('Knock Blockers');
const appId = 'e4f9ac5817e5715127514c7f11f06afd';

const params = new URLSearchParams();
params.append('app_id', appId);
params.append('date', upcoming ? "upcoming" : "past");

const days = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];
const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];

const url = `https://rest.bandsintown.com/artists/${bandName}/events?${params}`;
const response = await fetch(url);
const data = await response.json();

const formatDescription = (description: string): string => {
    if (!description) return '';
    const urlRegex = /((https?:\/\/[^\s<]+))/g;
    const withLinks = description.replace(urlRegex, `<a href="$1" target="_blank" rel="noopener noreferrer" class="text-kb-red hover:text-kb-red-dark">$1</a>`);
    return withLinks.replace(/(?:\r\n|\r|\n)/g, '<br>');
}

const uniqueId = `shows-${upcoming ? 'upcoming' : 'past'}`;
---
<!-- Loading skeleton -->
<div id={`skeleton-${uniqueId}`} class="skeleton-container space-y-4">
    {[1, 2, 3].map(() => (
        <div class="skeleton-item border border-gray-200 rounded-lg animate-pulse">
            <div class="flex gap-4 p-4">
                <div class="bg-gray-200 w-20 h-24 rounded"></div>
                <div class="flex-1 space-y-3">
                    <div class="bg-gray-200 h-6 w-3/4 rounded"></div>
                    <div class="bg-gray-200 h-4 w-1/2 rounded"></div>
                    <div class="bg-gray-200 h-4 w-2/3 rounded"></div>
                </div>
            </div>
        </div>
    ))}
</div>

<!-- Actual data -->
<div id={uniqueId} style="display: none;">
{data.length === 0 ? (
    <p class="text-center text-gray-500">No {upcoming ? "upcoming" : "past"} shows found.</p>
) : (
    <ul class="space-y-4 list-none p-0">
        {data.slice(0).reverse().map((show, index) => (
            <li class="border border-gray-200 rounded-lg show-item hover-lift" style={`animation-delay: ${index * 0.1}s`}>
                <div class="flex flex-col md:flex-row gap-4">
                    <div class={`${calendarBgColor} text-white w-full md:w-20 flex items-center justify-center md:min-w-20 rounded-t-lg md:rounded-l-lg md:rounded-tr-none`}>
                        <div class="flex md:flex-col text-center w-full gap-2 md:gap-0 justify-center py-2 md:py-0">
                            <div class="font-bold">{days[new Date(show.datetime).getDay()]}</div>
                            <div class="text-4xl font-bold">{new Date(show.datetime).getDate()}</div>
                            <div class="font-bold">{months[new Date(show.datetime).getMonth()]}</div>
                            {new Date(show.datetime).getFullYear() !== new Date().getFullYear() &&
                                <div class="font-bold">{new Date(show.datetime).getFullYear()}</div>}
                        </div>
                    </div>
                    <div class="flex-1 px-4 pb-4 md:px-0 md:pb-0 md:py-3">
                        <div class="text-lg font-bold">
                            <a href={show.url} class="text-kb-red hover:text-kb-red-dark">{show.venue.name}</a>
                        </div>
                        {show.lineup.length > 1 && (
                            <div class="text-sm">
                                <span class="font-bold pr-2">Lineup:</span> {show.lineup?.join(', ')}
                            </div>
                        )}
                        {show.venue.street_address && <p class="!p-0 text-sm text-gray-600">{show.venue.street_address}</p>}
                        <p class="!p-0 text-sm text-gray-600">{show.venue.city}, {show.venue.region || show.venue.country}</p>
                        {show.description &&
                            <div class="text-gray-500 text-sm mt-2" set:html={formatDescription(show.description)}></div>}
                    </div>
                </div>
            </li>
        ))}
    </ul>
)}
</div>

<style>
    @keyframes fadeSlideIn {
        from { opacity: 0; transform: translateY(20px); }
        to { opacity: 1; transform: translateY(0); }
    }
    .show-item {
        animation: fadeSlideIn 0.6s ease-out forwards;
        opacity: 0;
    }
    .show-item:hover {
        border-color: #BE1E2D;
    }
</style>

<script define:vars={{ uniqueId }}>
    function showContent() {
        setTimeout(() => {
            const skeleton = document.getElementById(`skeleton-${uniqueId}`);
            const content = document.getElementById(uniqueId);
            if (skeleton && content) {
                skeleton.style.display = 'none';
                content.style.display = 'block';
            }
        }, 800);
    }
    document.addEventListener('DOMContentLoaded', showContent);
    document.addEventListener('astro:page-load', showContent);
</script>
```

- [ ] **Step 2: Write shows.astro**

```astro
---
import Layout from '../layouts/Layout.astro';
import ShowsCalendar from '../components/ShowsCalendar.astro';
---
<Layout title="Shows" description="Upcoming and past Knock Blockers shows">
    <h1>Events</h1>

    <h2>Upcoming Shows</h2>
    <ShowsCalendar upcoming={true} calendarBgColor="bg-red-600" />

    <h2 class="mt-8">Past Shows</h2>
    <ShowsCalendar upcoming={false} calendarBgColor="bg-gray-600" />
</Layout>
```

- [ ] **Step 3: Verify in dev server**

Run: `npx astro dev`
Navigate to `http://localhost:4321/shows`
Expected: Skeleton loading appears briefly, then shows list loads with red calendar dates for upcoming, gray for past.

- [ ] **Step 4: Commit**

```bash
git add src/components/ShowsCalendar.astro src/pages/shows.astro
git commit -m "feat: add Shows page with Bandsintown integration"
```

---

### Task 11: Create Music page

**Files:**
- Create: `src/pages/music.astro`

- [ ] **Step 1: Write music.astro**

Note: The spec's Bandcamp embed uses `linkcol=0687f5` (blue) and `tracklist=false` from the original site. We change `linkcol` to `BE1E2D` (red) to match the new brand, and enable `tracklist=true` to show all tracks. These are intentional improvements over the original.

```astro
---
import Layout from '../layouts/Layout.astro';
---
<Layout title="Music" description="Listen to Knock Blockers - Rocket Surgery EP">
    <h1>Music</h1>
    <div class="flex justify-center my-8">
        <iframe
            seamless
            src="https://bandcamp.com/EmbeddedPlayer/album=3574260179/size=large/bgcol=ffffff/linkcol=BE1E2D/tracklist=true/transparent=true/"
            style="border: 0; width: 350px; height: 470px;"
            title="Rocket Surgery by Knock Blockers"
        >
            <a href="http://knockblockers.bandcamp.com/album/rocket-surgery">Rocket Surgery by Knock Blockers</a>
        </iframe>
    </div>
</Layout>
```

- [ ] **Step 2: Verify in dev server**

Navigate to `http://localhost:4321/music`
Expected: Bandcamp player renders centered with red link color and visible tracklist.

- [ ] **Step 3: Commit**

```bash
git add src/pages/music.astro
git commit -m "feat: add Music page with Bandcamp embed"
```

---

### Task 12: Create Videos page

**Files:**
- Create: `src/pages/videos.astro`

- [ ] **Step 1: Write videos.astro**

```astro
---
import Layout from '../layouts/Layout.astro';
---
<Layout title="Videos" description="Watch Knock Blockers videos">
    <h1>Videos</h1>
    <div class="videos-container my-4">
        <div class="video-wrapper">
            <iframe
                allow="autoplay; encrypted-media"
                allowfullscreen
                src="https://www.youtube.com/embed/videoseries?list=PLpI0p-m739kFGI-stK1ZJ11eid1ailnBO"
                title="Knock Blockers Videos"
            ></iframe>
        </div>
    </div>
</Layout>

<style>
    .video-wrapper {
        position: relative;
        padding-bottom: 56.25%;
        height: 0;
        overflow: hidden;
        margin-top: 0.5em;
    }
    .video-wrapper iframe {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        border: 0;
    }
</style>
```

- [ ] **Step 2: Verify in dev server**

Navigate to `http://localhost:4321/videos`
Expected: YouTube playlist renders in responsive container.

- [ ] **Step 3: Commit**

```bash
git add src/pages/videos.astro
git commit -m "feat: add Videos page with YouTube playlist"
```

---

### Task 13: Create About page

**Files:**
- Create: `src/pages/about.astro`

- [ ] **Step 1: Write about.astro**

Content migrated directly from current site's `index.php`. Includes Bandcamp link per spec's social links section.

```astro
---
import Layout from '../layouts/Layout.astro';
---
<Layout title="About" description="About the Knock Blockers - Ska punk from Colorado Springs">
    <h1>About</h1>

    <p><strong>The Knock Blockers</strong> combine their assorted ska influences
    including first wave, two-tone, and punk ska as well as other genres such as
    rockabilly and swing to come up with their skankabilly sound. They've
    opened for national acts such as Reverend Horton Heat, The Toasters,
    Voodoo Glow Skulls, Reel Big Fish, and Three Bad Jacks.</p>

    <p>In November of 2017, they released their first EP, Rocket Surgery.</p>

    <div class="video-wrapper my-4">
        <iframe
            allow="autoplay; encrypted-media"
            allowfullscreen
            src="https://www.youtube.com/embed/videoseries?list=PLpI0p-m739kFGI-stK1ZJ11eid1ailnBO"
            title="Knock Blockers Videos"
        ></iframe>
    </div>

    <p><strong>The Knock Blockers</strong> are Andy on bass, Courtney on keys,
    Paul on the drums, Phil on guitar, and the collective Loafer Brigade in the
    horn section (bone, sax, and trumpet). They formed in Colorado Springs in
    2017.</p>

    <p>Follow <a rel="me" href="https://skastodon.com/@knockblockers">Knock Blockers</a>
    and <a rel="me" href="https://skastodon.com/@grampska">Andy</a> on Mastodon.
    Listen on <a href="http://knockblockers.bandcamp.com">Bandcamp</a>.</p>
</Layout>

<style>
    .video-wrapper {
        position: relative;
        padding-bottom: 56.25%;
        padding-top: 30px;
        height: 0;
        overflow: hidden;
    }
    .video-wrapper iframe {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        border: 0;
    }
</style>
```

- [ ] **Step 2: Verify in dev server**

Navigate to `http://localhost:4321/about`
Expected: Band bio text, YouTube playlist, social links (Mastodon + Bandcamp) all render. Links are red.

- [ ] **Step 3: Commit**

```bash
git add src/pages/about.astro
git commit -m "feat: add About page with band bio and YouTube playlist"
```

---

### Task 14: Create Booking page

**Files:**
- Create: `src/pages/booking.astro`

- [ ] **Step 1: Write booking.astro**

```astro
---
import Layout from '../layouts/Layout.astro';
---
<Layout title="Booking" description="Book the Knock Blockers for your event">
    <h1>Booking</h1>

    <p>Want the Knock Blockers to play your event? We play a mix of originals
    and covers spanning ska, rockabilly, and punk.</p>

    <p>For booking inquiries, reach out to us at
    <a href="mailto:band@knockblockers.com">band@knockblockers.com</a>.</p>
</Layout>
```

- [ ] **Step 2: Verify in dev server**

Navigate to `http://localhost:4321/booking`
Expected: Booking info renders with email link in red.

- [ ] **Step 3: Commit**

```bash
git add src/pages/booking.astro
git commit -m "feat: add Booking page with contact info"
```

---

### Task 15: Create 404 page

**Files:**
- Create: `src/pages/404.astro`

- [ ] **Step 1: Write 404.astro**

```astro
---
import Layout from '../layouts/Layout.astro';
---
<Layout title="Not Found" description="Page not found">
    <h1>404</h1>
    <p class="text-center">The page you're looking for doesn't exist. Maybe check out our <a href="/shows">upcoming shows</a>?</p>
</Layout>
```

- [ ] **Step 2: Commit**

```bash
git add src/pages/404.astro
git commit -m "feat: add 404 page"
```

---

## Chunk 3: Blog System & Home Page

### Task 16: Set up content collections

**Files:**
- Create: `src/content.config.ts`
- Create: `data/posts/post-1.mdx`

- [ ] **Step 1: Create data directory**

```bash
mkdir -p data/posts
```

- [ ] **Step 2: Write content.config.ts**

```typescript
import { defineCollection, z } from 'astro:content';
import { glob } from 'astro/loaders';

const blog = defineCollection({
    loader: glob({ pattern: "**/*.{md,mdx}", base: "./data/posts" }),
    schema: z.object({
        title: z.string(),
        pubDate: z.coerce.date(),
        description: z.string(),
        author: z.string(),
        tags: z.array(z.string()),
    })
});

export const collections = { blog };
```

- [ ] **Step 3: Create starter blog post**

Write to `data/posts/post-1.mdx`:

```mdx
---
title: 'Welcome to the New Site'
pubDate: 2026-03-11
description: 'The Knock Blockers have a brand new website built with Astro.'
author: 'Andy'
tags: ["news"]
---
import { YouTube } from 'astro-embed';

We've rebuilt knockblockers.com from the ground up. Same band, fresh site.

Check out our [upcoming shows](/shows), listen to [Rocket Surgery](/music), or watch some [videos](/videos).

Stay tuned for more updates!
```

Note: The `import { YouTube } from 'astro-embed'` line demonstrates that MDX posts can embed YouTube videos using `<YouTube id="VIDEO_ID" />`. This starter post doesn't use it, but the import is included to verify the integration works.

- [ ] **Step 4: Commit**

```bash
git add src/content.config.ts data/posts/post-1.mdx
git commit -m "feat: add blog content collection with starter post"
```

---

### Task 17: Create Post component

**Files:**
- Create: `src/components/Post.astro`

- [ ] **Step 1: Write Post.astro**

Adapted from Tinker's Damn. Key changes: white card with border instead of dark glassmorphism, red accent color, light hover effect.

```astro
---
import {getEntry, render} from 'astro:content';
import {
    FacebookShareButton,
    RedditShareButton,
    ThreadsShareButton,
    TwitterShareButton,
    WhatsAppShareButton,
    BlueskyShareButton,
    SocialShare
} from "astro-social-share";

const {id} = Astro.props;
const BUTTONS = [
    FacebookShareButton,
    TwitterShareButton,
    RedditShareButton,
    WhatsAppShareButton,
    ThreadsShareButton,
    BlueskyShareButton
];

const post = await getEntry('blog', id);
const {Content} = await render(post);
---
<div class="post-card border border-gray-200 rounded-lg p-6 mb-6 bg-white transition-all duration-300 hover-lift">
    <div class="text-2xl font-bold text-center mb-2">
        <a href={`/posts/${post?.id}`} class="text-kb-red hover:text-kb-red-dark transition-colors duration-200 font-display">
            {post?.data.title}
        </a>
    </div>
    <div class="text-sm text-gray-500 text-center mb-6">{new Date(post?.data?.pubDate).toLocaleDateString()}</div>

    <div class="post-content">
        <Content/>
    </div>

    <div class="flex justify-center gap-2 pt-6 border-t border-gray-200 mt-6">
        <span class="text-gray-400 text-sm">Share</span>
        <SocialShare
            buttons={BUTTONS}
            description={post?.data?.description}
            title={post?.data?.title} />
    </div>
</div>

<style>
    .post-card:hover {
        border-color: #BE1E2D;
    }

    .post-content :global(p) {
        margin-bottom: 0.5rem;
        color: #333333;
    }

    .post-content :global(a) {
        color: #BE1E2D;
        border-bottom: 1px solid transparent;
        transition: border-color 0.2s;
    }

    .post-content :global(a:hover) {
        border-bottom-color: #BE1E2D;
    }
</style>

<slot name="astro-social-share-css">
    <style is:global>
        .astro-social-share {
            margin: 0;
            height: 18px;
        }
        .astro-social-share a {
            text-decoration: none;
            margin-right: 10px;
            transition: transform 0.2s ease, opacity 0.2s ease;
            display: inline-block;
        }
        .astro-social-share a:hover {
            transform: translateY(-2px);
            opacity: 0.8;
        }
        .astro-social-share svg {
            height: 18px;
            fill: #333333;
        }
    </style>
</slot>
```

- [ ] **Step 2: Commit**

```bash
git add src/components/Post.astro
git commit -m "feat: add Post component with social sharing"
```

---

### Task 18: Create individual post page

**Files:**
- Create: `src/pages/posts/[id].astro`

- [ ] **Step 1: Write posts/[id].astro**

Uses `getStaticPaths()` to generate routes for all blog posts. Passes actual post title and description to Layout for correct `<title>` and meta tags.

```astro
---
import { getCollection, getEntry } from 'astro:content';
import Post from '../../components/Post.astro';
import Layout from '../../layouts/Layout.astro';

export async function getStaticPaths() {
    const posts = await getCollection('blog');
    return posts.map(post => ({
        params: { id: post.id },
    }));
}

const { id } = Astro.params;
const post = await getEntry('blog', id);
---
<Layout title={post?.data.title} description={post?.data.description}>
    <Post id={id} />
</Layout>
```

- [ ] **Step 2: Verify in dev server**

Navigate to `http://localhost:4321/posts/post-1`
Expected: Starter blog post renders with title, date, content, and social share buttons. Browser tab shows "Welcome to the New Site - Knock Blockers".

- [ ] **Step 3: Commit**

```bash
git add src/pages/posts/
git commit -m "feat: add dynamic blog post pages"
```

---

### Task 19: Create Hero component

**Files:**
- Create: `src/components/Hero.astro`

- [ ] **Step 1: Write Hero.astro**

Simplified from Tinker's Damn. No parallax, no PromoHero trigger. KB branding with red accent. Uses the logo as the hero image since no band photo is currently available in the repo. A band photo can be added to `src/assets/` later and swapped in.

```astro
---
import logo from '../assets/simplelogo.png';
import { Image } from 'astro:assets';
---
<section class="hero-section relative flex items-center justify-center bg-black text-white overflow-hidden" style="min-height: 60vh;">
    <div class="hero-content text-center z-10 px-4">
        <Image src={logo} alt="Knock Blockers" width={500} class="mx-auto mb-6 max-w-full h-auto" />
        <p class="text-lg text-gray-300 mb-8">Ska punk from Colorado Springs</p>
        <div class="flex gap-4 justify-center flex-wrap">
            <a href="/shows" class="hero-btn-primary px-6 py-3 rounded font-bold text-white transition-all duration-200">
                Upcoming Shows
            </a>
            <a href="/music" class="hero-btn-secondary px-6 py-3 rounded font-bold border-2 border-white text-white transition-all duration-200 hover:bg-white hover:text-black">
                Listen
            </a>
        </div>
    </div>
</section>

<style>
    .hero-btn-primary {
        background: linear-gradient(90deg, #A00D1F, #BE1E2D);
    }
    .hero-btn-primary:hover {
        background: linear-gradient(90deg, #BE1E2D, #A00D1F);
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(190, 30, 45, 0.4);
    }
</style>
```

- [ ] **Step 2: Commit**

```bash
git add src/components/Hero.astro
git commit -m "feat: add Hero component with KB branding"
```

---

### Task 20: Update Home page with Hero and blog feed

**Files:**
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Rewrite index.astro**

Follows the Tinker's Damn pattern: custom layout (not using Layout component) with Hero, then content + sidebar. Uses BaseHead to share `<head>` content with Layout.

```astro
---
import '../styles/global.css';
import BaseHead from "../components/BaseHead.astro";
import Header from "../components/Header.astro";
import Sidebar from "../components/Sidebar.astro";
import { getCollection } from 'astro:content';
import Post from "../components/Post.astro";
import Hero from "../components/Hero.astro";

const allPosts = (await getCollection('blog'))
    .sort((a, b) => b.data.pubDate.getTime() - a.data.pubDate.getTime());
---
<!doctype html>
<html lang="en">
<head>
    <BaseHead title="Knock Blockers" description="Ska punk from Colorado Springs" />
</head>
<body>

<!-- Full-width Hero Section -->
<Hero/>

<div id="navigation-start">
    <Header showLogo={false}/>
</div>

<!-- Regular content with sidebar layout -->
<div class="flex flex-col lg:flex-row">
    <div class="p-5 lg:max-w-6xl md:max-w-4xl w-full mx-auto">
        {allPosts.map((post, index) => (
            <div style={`animation-delay: ${index * 0.1}s`}>
                <Post id={post.id} />
            </div>
        ))}
    </div>
    <div class="w-full lg:w-72 px-5 lg:px-0">
        <Sidebar/>
    </div>
</div>

</body>
</html>
```

- [ ] **Step 2: Verify in dev server**

Navigate to `http://localhost:4321/`
Expected: Hero section with logo, tagline, and CTA buttons. Below: navigation bar, blog post cards in main area, sidebar with mailing list.

- [ ] **Step 3: Commit**

```bash
git add src/pages/index.astro
git commit -m "feat: update home page with Hero and blog feed"
```

---

## Chunk 4: Final Polish

### Task 21: Add .gitignore

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: Write .gitignore**

```
# Astro
dist/
.astro/

# Node
node_modules/

# Environment
.env
.env.*

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/

# Superpowers brainstorm sessions
.superpowers/
```

- [ ] **Step 2: Commit**

```bash
git add .gitignore
git commit -m "feat: add .gitignore"
```

---

### Task 22: Full site verification

- [ ] **Step 1: Run TypeScript check**

Run: `npx astro check`
Expected: No TypeScript errors. If there are errors, fix them before proceeding.

- [ ] **Step 2: Build the site**

Run: `npx astro build`
Expected: Build succeeds, outputs to `dist/`.

- [ ] **Step 3: Preview the built site**

Run: `npx astro preview`
Expected: Site serves from `dist/` on `localhost:4321`.

- [ ] **Step 4: Verify all pages**

Navigate to each page and confirm:
- `/` — Hero + blog feed + sidebar
- `/shows` — Bandsintown upcoming/past events load
- `/music` — Bandcamp player renders
- `/videos` — YouTube playlist renders
- `/about` — Band bio, YouTube playlist, Mastodon + Bandcamp social links
- `/booking` — Contact info with email link
- `/posts/post-1` — Blog post with social share, correct page title in browser tab
- `/404` — Error page renders

- [ ] **Step 5: Verify responsive design**

Resize browser to mobile width and confirm:
- Navigation collapses to hamburger menu
- Layout stacks vertically (sidebar below content)
- Hero section is readable on small screens
- Show cards stack properly

- [ ] **Step 6: Verify View Transitions**

Click between pages (e.g., Shows → Music → About) and confirm:
- Pages transition smoothly without full-page reload
- Navigation state updates correctly
- No flickering or broken transitions

- [ ] **Step 7: Final commit if any fixes were needed**

```bash
git add -A
git commit -m "fix: address issues found during site verification"
```

---

## Summary

| Chunk | Tasks | What it delivers |
|---|---|---|
| 1: Scaffolding & Layout | Tasks 1-9 | Working Astro project with correct theme, BaseHead, layout, nav, header, sidebar, and a placeholder page |
| 2: Content Pages | Tasks 10-15 | All 6 content pages: Shows, Music, Videos, About, Booking, 404 |
| 3: Blog System & Home | Tasks 16-20 | Content collections, blog posts, Post component, Hero, and the full home page |
| 4: Final Polish | Tasks 21-22 | .gitignore, TypeScript check, full build verification, View Transitions test |
