# Knock Blockers Astro Site Conversion

## Overview

Convert knockblockers.com from a PHP site to an Astro 5 static site, using the Tinker's Damn Astro site (`../tinkersdamn`) as a structural template. Same component architecture, reskinned with the Knock Blockers brand identity and lightly modernized.

## Tech Stack

- Astro 5 with static site generation (SSG)
- Tailwind CSS 4 via `@tailwindcss/vite`
- TypeScript (strict)
- MDX for blog content (`@astrojs/mdx`)
- `astro-embed` for YouTube embeds
- `astro-social-share` for social sharing on posts
- Astro View Transitions (`<ClientRouter />`)
- Google Fonts: Lato (body), Libre Franklin (headings)

## Pages

| Route | Purpose | Content source |
|---|---|---|
| `/` | Home | Hero + blog feed |
| `/posts/[id]` | Blog post (dynamic, `getStaticPaths()`) | MDX from `/data/posts/`, `id` = filename slug (e.g., `post-1`) |
| `/shows` | Shows | Bandsintown API |
| `/music` | Music | Bandcamp embedded player |
| `/videos` | Videos | YouTube embeds |
| `/about` | About | Band bio, social links, YouTube playlist |
| `/booking` | Booking | Static contact info |
| `/404` | Not found | Static error page |

## Component Architecture

Cloned from Tinker's Damn, reskinned:

| Component | Purpose | Changes from Tinker's Damn |
|---|---|---|
| `Layout.astro` | Main layout: `<head>` (title, meta, OG tags, favicon), header, content, sidebar | KB brand colors, fonts, meta |
| `Header.astro` | Logo (`simplelogo.png` from current site) + scroll-based color transition | KB logo, red color scheme |
| `Navigation.astro` | Sticky nav, mobile hamburger | Red gradient nav, updated links (Shows, Music, Videos, About, Booking) |
| `Hero.astro` | Hero section with band name and CTA | KB band photo (from `/promo/` in source site), no parallax |
| `Post.astro` | Blog card with social share | Flat card style with red accents, white bg |
| `Sidebar.astro` | Bandsintown mailing list widget | KB artist widget |
| `ShowsCalendar.astro` | Shows calendar fetching from Bandsintown API | Renamed from Tinker's Damn `Bandcamp.astro` (was a misnomer there) |
| `MarkdownPostLayout.astro` | Layout for individual blog posts: renders title, date, author, tags, content, social share | Same structure as Tinker's Damn, reskinned |

**Not carried over from Tinker's Damn:**
- `PromoHero.astro` (popup promo modal)
- `Gallery.astro` (unused)

## Content Collections

```typescript
// content.config.ts
defineCollection({
  loader: glob({ pattern: "**/*.{md,mdx}", base: "./data/posts" }),
  schema: z.object({
    title: z.string(),
    pubDate: z.coerce.date(),
    description: z.string(),
    author: z.string(),
    tags: z.array(z.string()),
  }),
});
```

One starter blog post to be created at launch (welcome/announcement).

## Visual Design

### Approach: Faithful port, lightly modernized

Keep the current knockblockers.com brand identity but adopt subtle modern touches from the Tinker's Damn site (hover effects, transitions, rounded cards).

### Color Palette

| Token | Value | Usage |
|---|---|---|
| `primary` | `#BE1E2D` | Accent, links, dates, active states |
| `primary-dark` | `#A00D1F` | Nav gradient start, hover states |
| Background | `#ffffff` | Page background |
| Text | `#333333` | Body text |
| Text light | `#666666` | Secondary text |
| Border | `#cccccc` / `#eeeeee` | Card borders, hover backgrounds |
| Black | `#000000` | H2 backgrounds, header |

### Typography

- **Body:** Lato (Google Fonts), weights 300-900
- **Headings:** Libre Franklin (Google Fonts), weight 900

### Distinctive Styling (ported from current site)

- **H1:** Houndstooth/checkerboard diagonal pattern using four overlapping `linear-gradient(45deg/-45deg)` layers with black on a `#BE1E2D` red background (50px tiles), white text with `-webkit-text-stroke: 1px black`, text-shadow for depth. Pattern copied directly from current site's `main.css`.
- **H2:** `background: #000`, `color: #fff`, padding
- **Nav:** `background: linear-gradient(to right, #A00D1F, #BE1E2D)`, white text

### Modernizations from Tinker's Damn

- `hover-lift` — subtle `translateY(-2px)` + shadow change on card hover
- Smooth CSS transitions (0.2-0.3s) on nav links and interactive elements
- Slightly rounded card borders (`border-radius: 8px`)
- Scroll-based header color transition
- View Transitions for smooth page navigation

### Not carried over from Tinker's Damn

- Glassmorphism (`.glass`, `.glass-dark`)
- Neon glow effects (`.shadow-glow`)
- Text gradient classes
- Parallax scroll
- Animated backgrounds (grid/wave patterns)

### SEO & Meta

`Layout.astro` handles `<head>` content:
- Dynamic `<title>` per page (e.g., "Shows - Knock Blockers")
- Meta description per page
- Open Graph tags (title, description, image)
- Favicon (reuse existing favicon set from current site)

## Integrations

### Bandsintown (Shows)

- **Artist name:** `Knock Blockers` (URL-encoded)
- **App ID:** `e4f9ac5817e5715127514c7f11f06afd`
- Fetch from `https://rest.bandsintown.com/artists/Knock%20Blockers/events?app_id=e4f9ac5817e5715127514c7f11f06afd`
- Parameters: `date=upcoming` for upcoming, `date=past` for past shows
- Display upcoming + past shows with skeleton loading
- Sidebar mailing list widget (Bandsintown iframe, branded with KB colors)

### Bandcamp (Music)

- **Album ID:** `3574260179`
- **Embed URL:** `https://bandcamp.com/EmbeddedPlayer/album=3574260179/size=large/bgcol=ffffff/linkcol=BE1E2D/tracklist=true/transparent=true/`
- **Dimensions:** 350px wide, 470px tall
- Note: `linkcol` changed from original blue (`0687f5`) to brand red (`BE1E2D`), and `tracklist` enabled for better UX
- **Album link:** `http://knockblockers.bandcamp.com/album/rocket-surgery`

### YouTube (Videos + About)

- **Playlist ID:** `PLpI0p-m739kFGI-stK1ZJ11eid1ailnBO`
- **Embed URL:** `https://www.youtube.com/embed/videoseries?list=PLpI0p-m739kFGI-stK1ZJ11eid1ailnBO`
- `/videos` page: embedded playlist
- `/about` page: embedded playlist
- MDX posts can embed individual videos via `astro-embed` `<YouTube />` component

### Social

- Mastodon: [@knockblockers@skastodon.com](https://skastodon.com/@knockblockers), [@grampska@skastodon.com](https://skastodon.com/@grampska)
- Bandcamp: [knockblockers.bandcamp.com](http://knockblockers.bandcamp.com)
- Email: band@knockblockers.com
- Social share on blog posts: Facebook, Twitter, Reddit, WhatsApp, Threads, Bluesky

## About Page Content (migrated from current index.php)

> **The Knock Blockers** combine their assorted ska influences including first wave, two-tone, and punk ska as well as other genres such as rockabilly and swing to come up with their skankabilly sound. They've opened for national acts such as Reverend Horton Heat, The Toasters, Voodoo Glow Skulls, Reel Big Fish, and Three Bad Jacks.
>
> In November of 2017, they released their first EP, Rocket Surgery.
>
> **The Knock Blockers** are Andy on bass, Courtney on keys, Paul on the drums, Phil on guitar, and the collective Loafer Brigade in the horn section (bone, sax, and trumpet). They formed in Colorado Springs in 2017.

## Dropped from Current Site

- Facebook Pixel tracking — no analytics
- MP3 player (`/player.php`) — migrating to rsync for band practice sharing
- Local `/mp3s/`, `/promo/`, `/setlists/` directories
- PHP backend

## Assets

- **Logo:** `simplelogo.png` from current site (`/static/img/simplelogo.png`) — copy to `/src/assets/`
- **Hero image:** Select a band photo from current site's `/promo/` directory — copy to `/src/assets/`
- **Favicons:** Copy existing favicon set from current site

## File Structure

```
/src
├── pages/
│   ├── index.astro
│   ├── posts/[id].astro
│   ├── shows.astro
│   ├── music.astro
│   ├── videos.astro
│   ├── about.astro
│   ├── booking.astro
│   └── 404.astro
├── layouts/
│   ├── Layout.astro
│   └── MarkdownPostLayout.astro
├── components/
│   ├── Header.astro
│   ├── Navigation.astro
│   ├── Hero.astro
│   ├── Post.astro
│   ├── Sidebar.astro
│   └── ShowsCalendar.astro
├── data/
│   └── posts/
│       └── post-1.mdx
├── assets/
│   ├── simplelogo.png
│   └── (hero image, favicons)
├── styles/
│   └── global.css
└── content.config.ts
```

## Reference Sites

- **Source:** `../knock-blockers-web` (current PHP site)
- **Template:** `../tinkersdamn` (Tinker's Damn Astro site)
