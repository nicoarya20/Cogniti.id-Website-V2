# ARCHITECTURE.md — Cogniti.id Website V2

## Tech Stack

### Frontend
| Layer | Technology | Alasan |
|---|---|---|
| Framework | Next.js 15 + React | SEO, performance, scalable |
| Styling | Tailwind CSS | Cepat, konsisten, mudah maintain |
| Animation | GSAP + Framer Motion | GSAP untuk scroll timeline kompleks; Framer untuk micro interaction |
| Smooth Scroll | Lenis | Scroll premium dan smooth |
| 3D / Visual | React Three Fiber + Three.js | Living Architecture & particle/node system |

### Backend & CMS
| Layer | Technology | Catatan |
|---|---|---|
| CMS (Utama) | Sanity CMS | Headless CMS, realtime preview, developer-friendly |
| CMS (Alternatif) | Directus / Strapi | Jika ingin self-host dan kontrol DB penuh |
| Hosting | Vercel | Natural fit untuk Next.js |
| Analytics | PostHog | Event tracking, funnel, visitor behavior |
| CRM / Automation | HubSpot atau Notion + Make | Lead management awal |

---

## Struktur Direktori (Rekomendasi)

```
cogniti-web/
├── app/                        # Next.js App Router
│   ├── (site)/
│   │   ├── page.tsx            # Homepage
│   │   ├── careers/
│   │   │   └── page.tsx
│   │   ├── contact/
│   │   │   └── page.tsx
│   │   └── philosophy/         # Phase 2
│   │       └── page.tsx
│   ├── api/
│   │   ├── contact/
│   │   │   └── route.ts        # Handle form submission → CMS/CRM
│   │   └── careers/
│   │       └── route.ts
│   └── layout.tsx
│
├── components/
│   ├── sections/               # Homepage sections
│   │   ├── Hero.tsx
│   │   ├── Manifesto.tsx
│   │   ├── Challenge.tsx
│   │   ├── TheShift.tsx
│   │   ├── LivingArchitecture.tsx
│   │   ├── Deployments.tsx
│   │   ├── Philosophy.tsx
│   │   ├── Careers.tsx
│   │   └── Contact.tsx
│   ├── ui/                     # Reusable UI components
│   │   ├── Button.tsx
│   │   ├── NodeLabel.tsx
│   │   ├── DeploymentCard.tsx
│   │   └── CareerCard.tsx
│   ├── three/                  # R3F / Three.js components
│   │   ├── ParticleField.tsx
│   │   ├── NodeNetwork.tsx
│   │   └── DataFlowLines.tsx
│   └── layout/
│       ├── Navbar.tsx
│       └── Footer.tsx
│
├── lib/
│   ├── sanity/
│   │   ├── client.ts
│   │   ├── queries.ts
│   │   └── schemas/            # CMS schema definitions
│   ├── animations/
│   │   ├── gsap.ts             # GSAP timeline configs
│   │   └── variants.ts         # Framer Motion variants
│   └── analytics.ts            # PostHog event helpers
│
├── public/
│   ├── fonts/
│   └── fallback/               # Static fallback untuk low-end devices
│
└── sanity/                     # Sanity Studio (jika embedded)
    └── schemas/
```

---

## CMS Schema Modules

### 1. Global Settings
```
Fields: company name, email, social links, footer text,
        SEO default, OpenGraph image
```

### 2. Homepage Content
```
Fields: hero headline/subheadline/CTAs, manifesto lines[],
        challenge cards[], shift content, philosophy statements[]
```

### 3. Deployment Categories
```
Fields: category, description, region, visibility (bool), order (int)
```

### 4. Career Management
```
Fields: title, department, type, location, overview,
        responsibilities[], requirements[], status (open/closed), order
```

### 5. Lead Management
```
Fields: name, organization, email, inquiry_type, message,
        source, status, notes, created_at
Status options: New → Contacted → Qualified → Meeting Scheduled → Closed → Archived
```

### 6. Perspectives / Insights *(Phase 2)*
```
Fields: title, slug, excerpt, content (rich text), category,
        author, published_date, SEO metadata
```

### 7. Media Library
```
Assets: logo, OpenGraph image, background assets, optional illustrations
```

---

## Future-Ready Modules *(Struktur disiapkan, UI belum dibangun)*

- Investor Room
- Partner Portal
- Client Portal
- Knowledge Center

---

## API Flow — Contact Form

```
User mengisi form
    ↓
POST /api/contact
    ↓
Validasi input (server-side)
    ↓
Simpan ke Sanity Lead Management
    ↓
Trigger email notification (Resend / SendGrid)
    ↓
Optional: Push ke HubSpot / Notion via Make webhook
    ↓
Return success response → tampilkan success message
```

---

## SEO Requirements

- Dynamic metadata dari CMS (per page)
- OpenGraph + Twitter Card
- `sitemap.xml` auto-generated
- `robots.txt`
- JSON-LD Organization structured data
- Clean semantic HTML headings (h1 → h6)
- Canonical URL

---

## Performance Targets

| Metric | Target |
|---|---|
| Desktop Lighthouse | ≥ 90 |
| Mobile Lighthouse | ≥ 85 |
| 3D Assets | Lazy-loaded |
| Reduced Motion | `prefers-reduced-motion` dihormati |
| Low-end Device | Fallback static visual tersedia |

---

## Animation Architecture

| Scroll Stage | Behavior | Implementation |
|---|---|---|
| Hero | Text emerges from darkness, subtle particles | Framer Motion entrance + R3F/canvas particles |
| Hero → Manifesto | Headline dissolves into particles | GSAP timeline tied to scroll progress |
| Manifesto | One statement per viewport, pinned | Pinned section, opacity transitions |
| Challenge | Three panels reveal, kinetic typography | Framer Motion stagger |
| The Shift | Words morph: Information → Context → Intelligence → Decision → Action | GSAP text morph / controlled state |
| Living Architecture | 3D node network expands, data flows between nodes | React Three Fiber + shader/glow lines |
| Deployments | Cards emerge from selected network nodes | GSAP + Framer Motion |
| Philosophy | Minimal statement reveal, pinned | Pinned fade sequence |
| Contact | Network fades into one glowing CTA point | Final GSAP transition |
