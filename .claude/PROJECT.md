# PROJECT.md — Cogniti.id Website V2

## Overview

Cogniti.id V2 adalah **digital headquarters publik** yang dirancang bukan sebagai company profile biasa, melainkan sebagai pengalaman imersif yang memposisikan Cogniti sebagai **Intelligence Infrastructure Company**.

Website ini harus menciptakan tiga reaksi berurutan pada pengunjung:
> **Curiosity → Trust → Action**

---

## Tujuan Proyek

### Primary Goal
Menghasilkan konversi berkualitas tinggi:
- Meeting request
- Partnership inquiry
- Investor / strategic conversation
- Career application

### Secondary Goal
Membangun positioning premium dan eksklusif sebagai pemimpin kategori baru: **intelligence infrastructure**.

---

## Core Positioning

| Aspek | Arahan |
|---|---|
| Bukan | Software house, vendor tender, katalog produk |
| Adalah | Intelligence Infrastructure Company |
| Tone | Visionary, precise, premium, tidak lebay |
| Kesan | Misterius, sophisticated, futuristic, serius |

---

## Target Audience

| Segmen | Kebutuhan | Pendekatan Website |
|---|---|---|
| Government / BUMN | Mitra strategis yang terlihat serius | Bahasa visioner, deployment category, no hard selling |
| Enterprise | Solusi visibility & decision support | Narasi data, complexity, decision, action |
| Investor | Melihat ambisi besar dan kategori pasar | Positioning intelligence infrastructure |
| Strategic Partner | Memahami arah kolaborasi tanpa membuka IP | Selected deployment categories + CTA partnership |
| Talent | Bergabung dengan sesuatu yang besar | Careers section dengan tone "Build What Comes Next" |

---

## Conversion Goals

1. **Request a Meeting** — CTA utama di Hero
2. **Partnership Inquiry** — via Contact form (inquiry type: Partnership)
3. **Investor / Strategic Conversation** — via Contact form (inquiry type: Investor)
4. **Career Application** — via Careers section
5. **General Contact** — via Contact form

---

## Struktur Halaman (Sitemap)

```
/               → Homepage (main immersive journey)
/philosophy     → Manifesto mendalam (Phase 2, opsional)
/careers        → Daftar posisi aktif dari CMS
/contact        → Form singkat + lead routing
/perspectives   → Thought leadership / insights (Phase 2)
```

---

## Non-Negotiable Rules

- ❌ Jangan tampilkan nama produk internal: JENNA, Desa+, Medusa, HIConnect
- ❌ Jangan tampilkan screenshot dashboard atau aplikasi
- ❌ Jangan buat pricing section
- ❌ Jangan pakai template SaaS umum
- ❌ Jangan terlalu banyak neon/gradient
- ❌ Jangan pakai stock photo corporate generik
- ❌ Jangan membuat website terasa seperti vendor tender
- ✅ Semua copy utama harus pendek, berani, dan mudah dipindai
- ✅ CMS harus memungkinkan edit konten tanpa deploy ulang
- ✅ Website harus tetap bagus di mobile (3D disederhanakan)

---

## Development Phases

| Phase | Scope | Output |
|---|---|---|
| 1 — Foundation | Next.js setup, Tailwind, routing, CMS schema, base layout, global settings | Working skeleton dengan CMS connection |
| 2 — Core Content | Hero, manifesto, challenge, shift, philosophy, careers, contact | Complete content-driven page |
| 3 — Motion | GSAP/Lenis timeline, micro interactions, transitions | Premium scroll experience |
| 4 — Living Architecture | R3F network visualization + fallback version | Centerpiece visual completed |
| 5 — Backend Workflow | Lead storage, status, email notification, CRM integration | Operational CMS and lead flow |
| 6 — QA & Launch | Responsive, SEO, analytics, performance, accessibility | Production-ready launch |

---

## Tracking Events

| Event | Trigger |
|---|---|
| `cta_request_meeting_click` | Hero CTA diklik |
| `contact_form_submit` | Contact form berhasil dikirim |
| `career_apply_click` | Apply button diklik |
| `deployment_card_view` | Deployment card masuk viewport |
| `scroll_depth_75` | User mencapai 75% kedalaman halaman |
| `inquiry_type_selected` | User memilih inquiry type di form |
