

---

# 🚀 GDSC-UTAMU Website – Exact 10-Week Phase-by-Phase Development Timeline

*(Works perfectly with the given MVC + Docker folder structure)*

---

## 🧱 **Phase 0 – Foundation (Must be 100% Perfect)**

**Week 0–1**
**🎯 Goal:** Repo + Docker + DB + Tailwind + Auth skeleton running locally

**📂 Files / Directories to Populate**

```
gdsc-utamu-website/
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── prisma/schema.prisma
├── src/app.js
├── src/config/database.js
└── src/views/layouts/main.ejs
```

**🛠️ Key Activities & Commands**

* Create repo & invite team
* `docker-compose up --build` runs successfully
* `npx prisma studio` opens and connects
* Home page with Tailwind shows “**GDSC UTAMU**”

---

## 🔐 **Phase 1 – Authentication & RBAC**

**Week 1–2**
**🎯 Goal:** Register / Login / Google OAuth / Admin middleware working

**📂 Files / Directories to Populate**

```
src/config/passport.js
src/controllers/authController.js
src/routes/auth.js
src/middleware/auth.js
src/views/auth/*
prisma/schema.prisma (User model + role enum)
```

**🛠️ Key Activities**

* `npx prisma migrate` + seed super admin
* Login → session/JWT works
* `/admin` redirects if not admin

---

## 🌐 **Phase 2 – Public Website (Static → Dynamic)**

**Week 2–3**
**🎯 Goal:** All public pages live and beautiful (Home, About, Projects, Events, Blog, Gallery, Contact)

**📂 Files / Directories to Populate**

```
src/views/public/*
src/views/partials/*
src/controllers/homeController.js
src/controllers/projectController.js
src/routes/public.js
src/public/images/*
```

**🛠️ Key Activities**

* Server-rendered SEO-friendly pages
* Fully responsive on mobile
* Navbar & footer consistent

---

## 🧭 **Phase 3 – Admin Dashboard Skeleton + Navigation**

**Week 3–4**
**🎯 Goal:** `/admin` dashboard accessible only to admins with sidebar

**📂 Files / Directories to Populate**

```
src/views/layouts/admin.ejs
src/views/admin/dashboard.ejs
src/routes/admin.js
src/public/css/tailwind.css
```

**🛠️ Key Activities**

* Stats cards (total users, events, projects)
* Beautiful sidebar using Tailwind + Alpine.js

---

## 💡 **Phase 4 – Projects Module (Full CRUD)**

**Week 4–5**
**🎯 Goal:** Public can view/filter projects; Admin can create/edit/delete

**📂 Files / Directories to Populate**

```
src/controllers/projectController.js
src/controllers/admin/projectAdminController.js
src/views/public/projects.ejs
src/views/public/project-detail.ejs
src/views/admin/projects/*
src/routes/api.js
```

**🛠️ Key Activities**

* Models: `Project`, `ProjectCategory`
* Cloudinary upload working
* Live after admin approval

---

## 📅 **Phase 5 – Events Module + RSVP System**

**Week 5–6**
**🎯 Goal:** Event calendar + detail page + RSVP button (stores in DB)

**📂 Files / Directories to Populate**

```
src/controllers/eventController.js
src/controllers/admin/eventAdminController.js
src/views/public/events.ejs
src/views/public/event-detail.ejs
src/views/admin/events/*
```

**🛠️ Key Activities**

* Models: `Event`, `RSVP` relation
* Past/Upcoming filter
* Admin sees RSVP list

---

## ✍️ **Phase 6 – Blog Module (Markdown or TinyMCE)**

**Week 6–7**
**🎯 Goal:** Public blog with categories + Admin WYSIWYG editor

**📂 Files / Directories to Populate**

```
src/controllers/blogController.js
src/controllers/admin/blogAdminController.js
src/views/public/blog*.ejs
src/views/admin/blog/*
```

**🛠️ Key Activities**

* Models: `BlogPost`, `Category`
* Add TinyMCE or EasyMDE script
* Slug-based URLs + optional comments

---

## 🖼️ **Phase 7 – Gallery + Newsletter + Contact**

**Week 7–8**
**🎯 Goal:** Gallery grid + newsletter signup + contact → email

**📂 Files / Directories to Populate**

```
src/controllers/galleryController.js
src/controllers/contactController.js
src/utils/sendMail.js
src/views/public/gallery.ejs
```

**🛠️ Key Activities**

* Models: `GalleryImage`, `Subscriber`, `ContactMessage`
* Cloudinary multi-upload
* Newsletter via Resend/Mailchimp
* Contact form → email + DB

---

## 🧠 **Phase 8 – Polish, Security & Performance**

**Week 8–9**
**🎯 Goal:** Production-ready quality

**🛠️ Key Activities**

* Add Helmet, rate limiting, CORS
* Input validation (Zod) in `src/middleware/validate.js`
* Pagination + image optimization
* Full responsive testing + SEO meta tags
* Run **Lighthouse → 90+ score on mobile**

---

## 🌍 **Phase 9 – Testing, Documentation & Deployment**

**Week 9–10**
**🎯 Goal:** Live on the Internet forever

**🛠️ Key Activities**

* Add `README.md` with Docker commands & env vars
* GitHub Actions workflow (test + deploy)
* Deploy to Render / Railway (free tier)
* Buy domain `gdscutamu.com` → point to deployment
* Handover doc for next GDSC lead

**✅ Deliverable:** Live site → [https://gdscutamu.com](https://gdscutamu.com)
**💻 Local run:** `docker-compose up --build` → works in 2 minutes

---

## 🗓️ **Weekly Rhythm (Keep This)**

| Day           | Focus                                        |
| ------------- | -------------------------------------------- |
| **Monday**    | Planning & task assignment (GitHub Projects) |
| **Wednesday** | Stand-up + PR reviews                        |
| **Friday**    | Demo what’s working (2-min Loom recording)   |
| **Sunday**    | Merge Day (approve & deploy)                 |

---
