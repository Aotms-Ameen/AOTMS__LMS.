# PROJECT BRIEF — AOTMS LMS (Learning Management System)

> Read this file first. It is the shared context for every developer and every AI coding assistant
> (Claude, ChatGPT / Codex, Copilot, etc.) working in this repository.
> Keep it short and current. Update it when a module, rule or deployment step changes.

---

## 1. What this is

The **AOTMS Learning Management System**, used by **Academy Of Tech Masters**, Vijayawada, for its IT training
courses (Python, Web Development, Data Science, Data Analytics, Cybersecurity, Java Full Stack, AI, Personality
Development), and offered as a product by AOTMS Global Pvt. Ltd.

Students get course content, live projects and certification through the LMS.

- **Owner:** Ameen Sayyed (Founder & CEO, AOTMS / AOTMS Global Pvt. Ltd.) — GitHub `Aotms-Ameen`.
- **Company website:** www.aotms.com · Contact: Ameen@aotms.com

---

## 2. Tech stack and layout

| Layer | Technology | Folder |
|---|---|---|
| Web app | Vite + React 19, TypeScript, shadcn/ui, Tailwind CSS 3, TanStack Query, GSAP, Three.js | `Frontend/` |
| Backend API | Node.js, Express 5, Mongoose 9 (MongoDB), Socket.IO, Cloudinary, Nodemailer | `Backend/` |
| Process manager | PM2 cluster (`ecosystem.config.js`) | `Backend/` |
| Reverse proxy | Nginx | `nginx/` |
| Containers | Docker Compose | `docker-compose.yml` |

### Deployment
`.github/workflows/deploy.yml` deploys the backend to the **Hostinger VPS** over SSH.
**Push to `main` = production deploy.** Add `[skip ci]` to docs-only commits.

---

## 3. Product and business notes

- Course facts (fees, duration, curriculum) must come from one source of truth, never be typed into pages by hand.
- All AOTMS courses are 90 days. Never promise a "job guarantee" — say placement support and guidance.
- Student data (names, phone numbers, progress, payments) is personal data under India's DPDP Act.

---

## 4. Brand

| Token | Value |
|---|---|
| Brand blue | `#0574CC` |
| Brand orange | `#F15A24` |
| Navy (text) | `#0B2545` |
| Headings | Montserrat (bold) |
| Body | Inter |

Use the blue-to-orange logo gradient only as a thin accent, not as a background wash.

---

## 5. Rules for everyone (humans and AI)

1. **Never commit secrets.** API keys, tokens, passwords, `.env` files, SSH keys and service-account JSON
   stay out of Git. Only `.env.example` files with empty values belong here.
2. **Never commit personal or customer data** (lead lists, phone numbers, payslips, invoices, receipts).
   Use sample data for tests.
3. **Work on a branch, never directly on `main`.** Open a Pull Request with what changed and how it was tested.
4. **Pull the latest `main` before starting.** Only one person / AI should change the same area at a time.
5. **Follow the existing structure and code style.** Don't rewrite working parts that the task didn't ask for.
6. **Payments and messaging:** never charge real money or message real customers from tests. Use test / sandbox keys.
7. **Don't break logged-in students:** changes to login, sessions or course access need testing on a staging copy first.

Update this brief when you add a module, change a rule or change how deployment works.

---

## 6. Related repositories (GitHub `Aotms-Ameen`)

| Repo | What it is |
|---|---|
| `CRM-Customer-Relationship-Management-` | AOTMS CRM (crm.aotms.com) — web, backend, mobile app |
| `AI_Calling` | AI voice-calling platform (aotms.si) |
| `whatsappaotms` | Managed WhatsApp automation SaaS (whatsapp.aotms.com) |
| `Aotms-com` | AOTMS Global company website (www.aotms.com) |
| `ERP` | Restaurant ERP (Biryani Box) and related projects |
| `AOTMS__LMS.` | AOTMS Learning Management System |
| `acadamicoftechmasters` | Academy Of Tech Masters institute website |
| `aotms_Product_Page` | AOTMS products showcase page |
| `Hunterz` | Client project — Hunterz Car Accessories website + store |
