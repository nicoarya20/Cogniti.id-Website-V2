# DESIGN.md — Cogniti.id Website V2

## Design Philosophy

Website ini bukan company profile. Website ini adalah **manifesto visual** dari sebuah perusahaan yang sedang membangun kategori baru.

> Pengunjung tidak boleh merasa sedang *browsing katalog produk*.  
> Mereka harus merasa sedang *memasuki lapisan publik dari perusahaan yang membangun intelligence infrastructure*.

**Inspirasi visual:** Apple Vision Pro, OpenAI, Tesla AI, Anduril, Stripe Sessions, Nothing.

---

## Color System

| Token | Hex | Penggunaan |
|---|---|---|
| `--color-bg-primary` | `#050816` | Background utama — dominasi 85% visual |
| `--color-text-primary` | `#FFFFFF` | Headline dan body utama |
| `--color-accent-primary` | `#00D8FF` | CTA, glow, node highlight, link aktif |
| `--color-accent-rare` | `#8F5CFF` | Highlight sangat terbatas — **maks 5% dari total visual** |
| `--color-text-muted` | `#AAB4C0` | Body secondary, metadata, caption |

### Prinsip Warna
- Background gelap mendominasi — jangan terlalu banyak elemen terang
- Accent cyan (`#00D8FF`) hanya untuk elemen interaktif dan focal point
- Accent ungu (`#8F5CFF`) adalah "rare signal" — gunakan sparingly
- **Hindari** gradient ramai, neon berlebih, atau warna-warni gaming

---

## Typography

### Arah Umum
- Headline: **besar, pendek, confident** — tidak lebih dari 5–6 kata per baris ideal
- Body: **pendek** — tidak ada paragraf panjang, maks 2–3 kalimat per blok
- Whitespace: **besar** — biarkan konten bernafas
- Bahasa: visionary, precise, premium — hindari jargon teknis di halaman utama

### Hierarchy
| Level | Penggunaan | Sifat |
|---|---|---|
| Display / Hero | Headline utama setiap section | Sangat besar, weight bold/black |
| H2 | Section subheadline | Besar, weight semibold |
| Body | Deskripsi singkat, microcopy | Regular/light, line-height lega |
| Label | Small category label, metadata | Uppercase, letter-spacing lebar |
| Caption | Node microcopy, keterangan kecil | Muted color, small size |

### Font Recommendation
- Pilih typeface yang **geometric sans-serif** atau **variable font** dengan karakter futuristic
- Hindari system fonts generik (Arial, Georgia, dll)
- Pertimbangkan: Inter, Space Grotesk, Syne, atau Neue Haas Grotesk

---

## Spacing & Layout

- Grid: 12 kolom, dengan gutter lebar
- Max content width: `1280px` atau `1440px` untuk layar besar
- Section padding vertical: minimal `120px` desktop, `80px` mobile
- Hindari layout yang terlalu padat — whitespace adalah bagian dari desain

---

## Homepage Sections — UI Direction

### Section 1: Hero
- Full-screen dark environment
- Small label: `COGNITI` (uppercase, letter-spaced, muted)
- Headline besar muncul perlahan dari gelap
- Dua CTA: **Request a Meeting** (primary, accent cyan) & **Explore Our Philosophy** (ghost/text)
- Subtitle pendek di bawah headline
- Background: subtle particles bereaksi terhadap cursor

### Section 2: Manifesto
- Satu kalimat per viewport (pinned scroll section)
- Font besar, centered atau left-aligned
- Background mulai membentuk jaringan partikel halus
- Tidak ada elemen UI lain — teks adalah segalanya

### Section 3: The Challenge
- Tiga panel: Government / Enterprise / Communities
- Kinetic typography besar per panel
- **Tidak ada** stock photo, tidak ada screenshot dashboard
- Panel reveal on scroll, stagger animation

### Section 4: The Shift
- Flow kata: `Information → Context → Intelligence → Decision → Action`
- Setiap kata morph/transform menjadi kata berikutnya saat scroll
- Pinned section dengan GSAP timeline
- Di background: node network semakin terstruktur

### Section 5: Living Architecture *(Centerpiece)*
- 3D node network interaktif (React Three Fiber)
- Node labels: Citizen, Operations, Knowledge, Infrastructure, Intelligence, Decision, Action
- Mouse interaction: node glow saat hover, sedikit mengikuti cursor
- Scroll interaction: camera masuk dan keluar dari network
- Node tertentu menyala saat copy berubah
- Microcopy muncul di samping node yang aktif

### Section 6: Selected Deployments
- Card grid — 5 kategori: Public Services, Infrastructure, Logistics, Hospitality, Communities
- Setiap card: category label, headline bold, body singkat, region tag
- **Tidak ada** client logo, project name, screenshot, atau pricing
- Cards emerge dari node network (animasi)

### Section 7: Philosophy
- Pinned text reveal — 7 kalimat pendek satu per satu
- Sangat minimal, tidak ada visual noise
- Akhiri dengan satu titik cahaya yang mengarah ke CTA

### Section 8: Careers
- Headline: **Build What Comes Next**
- Job cards dari CMS — 4 posisi utama
- Setiap card: role title, overview singkat, key requirements, tombol Apply
- Tone: ajakan misi, bukan job posting biasa

### Section 9: Contact
- Form pendek: Name, Organization, Email, Inquiry Type (dropdown), Message
- Tombol: **Start The Conversation** (accent cyan, full-width atau wide)
- Background: network fades into one glowing CTA point
- Success state: pesan konfirmasi singkat dan elegan

---

## Component Design Guidelines

### Buttons
```
Primary CTA:
  background: #00D8FF
  color: #050816 (dark text on light bg)
  border-radius: minimal (4–6px) atau fully rounded
  hover: glow effect, slight scale up

Ghost / Secondary CTA:
  background: transparent
  border: 1px solid rgba(255,255,255,0.3)
  color: #FFFFFF
  hover: border brightens, subtle bg fill
```

### Cards (Deployment, Careers)
```
background: rgba(255,255,255,0.04) — glass morphism subtle
border: 1px solid rgba(255,255,255,0.08)
border-radius: 12–16px
hover: border brightens to accent color, subtle glow
```

### Node Labels (Living Architecture)
```
font: uppercase, letter-spaced, small
color: #AAB4C0 (muted) → #00D8FF saat aktif
background: subtle dark pill
```

### Form Fields
```
background: rgba(255,255,255,0.05)
border: 1px solid rgba(255,255,255,0.12)
focus border: #00D8FF
color: #FFFFFF
placeholder: #AAB4C0
```

---

## Motion Design Principles

1. **Subtle** — animasi harus terasa alami, bukan ramai
2. **Purposeful** — setiap animasi punya maksud naratif, bukan dekoratif semata
3. **Smooth** — easing curves yang halus, hindari bounce/elastic yang berlebihan
4. **Performant** — jangan korbankan performa demi efek visual
5. **Accessible** — selalu hormati `prefers-reduced-motion`

### Easing Recommendations
```
Standard transitions: cubic-bezier(0.25, 0.1, 0.25, 1)
Entrance: cubic-bezier(0, 0, 0.2, 1) — ease-out
Exit: cubic-bezier(0.4, 0, 1, 1) — ease-in
Emphasis: cubic-bezier(0.4, 0, 0.2, 1) — ease-in-out
```

---

## Mobile Considerations

- 3D Living Architecture disederhanakan menjadi versi 2D atau static visual
- Typography scale turun proporsional tapi tetap impactful
- Scroll-based animations tetap berjalan tapi lebih ringan
- CTA selalu visible dan accessible
- Form fields ukuran cukup besar untuk tap (min 48px touch target)

---

## What to Avoid

| ❌ Jangan | ✅ Sebaliknya |
|---|---|
| Template SaaS generik | Custom layout yang terasa unik |
| Terlalu banyak neon/gradient | Accent sparingly, dominan gelap |
| Stock photo corporate | No photo — hanya tipografi dan 3D/particles |
| Screenshot produk/dashboard | Abstraksi visual (node, particles, flows) |
| Paragraf copy panjang | Kalimat pendek, bold, scannable |
| Warna-warni gaming | Dark premium, monokromatik dengan satu accent |
| Terasa seperti vendor tender | Terasa seperti membaca manifesto masa depan |
