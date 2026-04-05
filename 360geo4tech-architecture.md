# 360Geo4Tech — Website Project Architecture
## Full Stack Design · Scalable to 1000+ Users

---

## 1. Project Overview

| Item | Detail |
|---|---|
| Client | Amit Kumar Rohilla — 360Geo4Tech Pvt. Ltd. |
| Purpose | Lead generation, service showcase, enquiry management |
| Phase 1 Scale | 100 customers, 10 concurrent users |
| Phase 2 Scale | 1,000+ customers, 100+ concurrent users |
| Tech Philosophy | Lean now, scale without rewrite |

---

## 2. Tech Stack

### Frontend
```
Framework:    Next.js 14 (App Router)
Styling:      Tailwind CSS + custom CSS (glassmorphic theme)
Animations:   Framer Motion
Forms:        React Hook Form + Zod validation
State:        Zustand (lightweight, no Redux overhead)
Hosting:      Vercel (auto-scaling, edge CDN, zero config)
```

### Backend
```
Runtime:      Node.js 20 LTS
Framework:    Express.js (or Next.js API Routes for simplicity)
Auth:         JWT + bcrypt (admin panel only)
Email:        Nodemailer + Gmail SMTP (Phase 1) → SendGrid (Phase 2)
File Upload:  Multer → AWS S3 (for project portfolio images)
Hosting:      Railway.app or Render.com (Phase 1) → AWS EC2 (Phase 2)
```

### Database
```
Primary DB:   PostgreSQL (via Supabase — managed, free tier → pay-as-scale)
ORM:          Prisma
Caching:      Redis (Phase 2, for session + rate limiting)
```

### Infrastructure (Phase 1 — MVP)
```
Frontend:  Vercel (free tier covers 100 users easily)
Backend:   Railway.app ($5/mo) OR Next.js API routes (zero extra cost)
Database:  Supabase free tier (500MB, 50k rows — plenty for Phase 1)
Email:     Gmail SMTP (500 emails/day free)
Domain:    www.360geo4tech.com (existing)
SSL:       Automatic via Vercel/Cloudflare
```

---

## 3. System Architecture Diagram

```
                   ┌─────────────────────────────────────┐
                   │         CLIENT BROWSERS              │
                   │   Desktop / Mobile / Tablet          │
                   └──────────────┬──────────────────────┘
                                  │ HTTPS
                   ┌──────────────▼──────────────────────┐
                   │         VERCEL CDN EDGE              │
                   │    (Global, ~50ms anywhere)          │
                   └──────────────┬──────────────────────┘
                                  │
              ┌───────────────────┼────────────────────┐
              │                   │                    │
    ┌─────────▼────────┐ ┌────────▼───────┐ ┌─────────▼──────┐
    │  Next.js Pages   │ │  API Routes    │ │  Static Assets  │
    │  (SSG/SSR)       │ │  /api/enquiry  │ │  Images, Fonts  │
    │  Home, Services  │ │  /api/contact  │ │  (S3 + CDN)     │
    │  About, Training │ │  /api/admin    │ └────────────────┘
    └──────────────────┘ └────────┬───────┘
                                  │
                   ┌──────────────▼──────────────────────┐
                   │         BACKEND SERVICES             │
                   │   Express / Next.js API              │
                   │                                      │
                   │  • Enquiry Handler                   │
                   │  • Email Notification Service        │
                   │  • Admin Auth (JWT)                  │
                   │  • Lead Scoring (simple rules)       │
                   └──────────────┬──────────────────────┘
                                  │
              ┌───────────────────┼────────────────────┐
              │                   │                    │
    ┌─────────▼────────┐ ┌────────▼───────┐ ┌─────────▼──────┐
    │   PostgreSQL      │ │  Nodemailer    │ │     AWS S3      │
    │   (Supabase)      │ │  Email Service │ │  (Portfolio     │
    │                   │ │                │ │   Images)       │
    │  • enquiries      │ │  → Client      │ └────────────────┘
    │  • leads          │ │  → Admin alert │
    │  • projects       │ └────────────────┘
    │  • admin_users    │
    └──────────────────┘
```

---

## 4. Database Schema (PostgreSQL / Prisma)

```sql
-- Enquiries from contact form
CREATE TABLE enquiries (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name          VARCHAR(100) NOT NULL,
  company       VARCHAR(100),
  email         VARCHAR(150) NOT NULL,
  phone         VARCHAR(20),
  service       VARCHAR(100),
  message       TEXT,
  status        ENUM('new','contacted','quoted','closed','lost') DEFAULT 'new',
  source        VARCHAR(50) DEFAULT 'website',
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  updated_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Projects / Portfolio (admin-managed)
CREATE TABLE projects (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title         VARCHAR(200) NOT NULL,
  client        VARCHAR(100),
  location      VARCHAR(100),
  sector        VARCHAR(80),
  service_type  VARCHAR(100),
  description   TEXT,
  image_urls    TEXT[],
  featured      BOOLEAN DEFAULT false,
  year          INT,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Admin users (for CMS dashboard)
CREATE TABLE admin_users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         VARCHAR(150) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name          VARCHAR(100),
  role          ENUM('super_admin','editor') DEFAULT 'editor',
  last_login    TIMESTAMPTZ,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Email log (track notifications)
CREATE TABLE email_log (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  enquiry_id    UUID REFERENCES enquiries(id),
  type          VARCHAR(50),
  recipient     VARCHAR(150),
  status        ENUM('sent','failed') DEFAULT 'sent',
  sent_at       TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 5. API Endpoints

### Public APIs
```
POST   /api/enquiry          Submit contact form
GET    /api/services         List all services (static, cached)
GET    /api/projects         List portfolio projects (paginated)
GET    /api/projects/:id     Single project detail
```

### Admin APIs (JWT protected)
```
POST   /api/admin/login      Admin login
GET    /api/admin/enquiries  List all enquiries (filter, search, sort)
PATCH  /api/admin/enquiries/:id  Update status / add note
GET    /api/admin/dashboard  Stats: new leads, conversion rate
POST   /api/admin/projects   Add portfolio project
PATCH  /api/admin/projects/:id  Edit project
DELETE /api/admin/projects/:id  Remove project
```

---

## 6. Page Structure (Frontend)

```
/                    → Landing (Hero + Stats + Services preview + CTA)
/services            → All 14 services with detail cards
/services/[slug]     → Individual service detail page (SEO)
/about               → Amit's profile, team, company story
/projects            → Portfolio grid (filter by sector/service)
/projects/[slug]     → Individual project case study
/training            → Training programme page with application form
/contact             → Full contact page + embedded map
/admin               → Protected admin dashboard
/admin/enquiries     → Lead management table
/admin/projects      → Portfolio CMS
```

---

## 7. Admin Dashboard Features

A simple internal CRM for Amit to manage leads:

- **Enquiry Table**: View all form submissions with status tags (New / Contacted / Quoted / Closed)
- **Quick Actions**: Mark status, add internal notes, one-click email reply
- **Stats Cards**: Total leads this month, conversion %, most requested service
- **Email Alerts**: Auto-notify Amit's Gmail on every new enquiry
- **Project CMS**: Upload portfolio images, add project descriptions, toggle featured status

---

## 8. Scalability Roadmap

### Phase 1 — Now (100 users, ~₹0–₹1,500/mo infra)
```
✓ Vercel Free  →  Frontend (0 cost)
✓ Supabase Free  →  Database (0 cost)
✓ Railway Starter  →  Backend (₹400/mo or use Next.js API routes free)
✓ Gmail SMTP  →  Email (free, 500/day)
✓ AWS S3 Free tier  →  Images (5GB free)
Total: ~₹400–₹800/month
```

### Phase 2 — Growth (1,000 users, ~₹3,000–₹8,000/mo)
```
→ Vercel Pro  →  Better analytics + preview URLs
→ Supabase Pro ($25/mo)  →  8GB DB + backups
→ Redis (Upstash)  →  Rate limiting + session caching
→ SendGrid  →  Reliable transactional email (1,000/day free)
→ Cloudflare  →  DDoS protection, caching, WAF
```

### Phase 3 — Enterprise (10,000+ users)
```
→ AWS EC2 + RDS  →  Full control over infra
→ Docker + Kubernetes  →  Container orchestration
→ CDN: CloudFront  →  Global asset delivery
→ Elasticsearch  →  Full-text project/service search
```

---

## 9. SEO Strategy

Since this is a B2B service site, SEO is critical:

- **SSG (Static Site Gen)** for all service pages — pre-rendered at build time → fast Lighthouse scores
- **Structured Data (JSON-LD)** — LocalBusiness, Service schema for Google rich results
- **Service slug pages** — `/services/3d-laser-scanning-india`, `/services/scan-to-bim` → keyword-targeted
- **Sitemap** — Auto-generated via next-sitemap
- **Meta per page** — Custom title/description per service and project
- **Core Web Vitals** — Optimized images (next/image), minimal JS, lazy loading

---

## 10. Development Timeline

| Week | Deliverable |
|---|---|
| 1 | Project setup, DB schema, Next.js scaffolding |
| 2 | Landing page + Services pages (UI complete) |
| 3 | Contact form + Email notification + Admin login |
| 4 | Admin dashboard (enquiry table, status management) |
| 5 | Portfolio CMS + Project pages |
| 6 | SEO, Performance audit, mobile testing |
| 7 | Staging deployment + Client review |
| 8 | Go live on www.360geo4tech.com |

---

## 11. Recommended Team

For Phase 1, this can be handled by:
- **1 Full-Stack Developer** (Next.js + PostgreSQL) — 6–8 weeks
- **1 Designer** (optional, UI is provided) — 1–2 weeks
- **Amit / admin** — Content, portfolio images, copy review

---

## 12. Security Checklist

- [ ] Input validation on all form fields (Zod)
- [ ] Rate limiting on `/api/enquiry` (max 5/IP/hour)
- [ ] CAPTCHA (hCaptcha) on contact form to block spam
- [ ] JWT expiry: 1hr access token + 7d refresh
- [ ] HTTPS enforced (Vercel handles SSL automatically)
- [ ] SQL injection protected via Prisma ORM (parameterized queries)
- [ ] Environment variables for all secrets (never in code)
- [ ] CORS whitelist: only www.360geo4tech.com

---

*Document prepared for 360Geo4Tech Pvt. Ltd. — Gurugram, Haryana*
