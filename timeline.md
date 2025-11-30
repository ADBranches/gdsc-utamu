GDSC-UTAMU Website – Exact 10-Week Phase-by-Phase Development Timeline(Works perfectly with the tree structure I gave you earlier)Phase
Week
Goal (Deliverable that works when demoed)
Exact Files/Directories You Must Populate in This Phase
Key Activities & Commands
Phase 0 – Foundation (Must be 100% perfect)
Week 0–1
Repo + Docker + DB + Tailwind + Auth skeleton running locally
gdsc-utamu-website/<br>├── Dockerfile<br>├── docker-compose.yml<br>├── .env.example<br>├── package.json<br>├── tailwind.config.js<br>├── postcss.config.js<br>── prisma/schema.prisma<br>├── src/app.js<br>├── src/config/database.js<br>└── src/views/layouts/main.ejs
• Create repo & invite team  
• docker-compose up --build works  
• npx prisma studio opens  
• Home page with Tailwind shows “GDSC UTAMU”
Phase 1 – Authentication & RBAC
Week 1–2
Register / Login / Google OAuth / Admin middleware working
Add/populate: 
src/config/passport.js 
src/controllers/authController.js 
src/routes/auth.js 
src/middleware/auth.js 
src/views/auth/* 
prisma/schema.prisma (User model + role enum)
• Prisma migrate + seed super admin 
• Login → session/JWT works 
• /admin redirects if not admin
Phase 2 – Public Website (Static → Dynamic)
Week 2–3
All public pages live and beautiful (Home, About, Projects, Events, Blog, Gallery, Contact)
Add/populate: 
src/views/public/* 
src/views/partials/* 
src/controllers/homeController.js, projectController.js, etc. 
src/routes/public.js 
src/public/images/*
• Server-rendered, SEO-friendly pages 
• Responsive on mobile 
• Navbar & footer consistent
Phase 3 – Admin Dashboard Skeleton + Navigation
Week 3–4
/admin dashboard accessible only to admins with sidebar
Add/populate: 
src/views/layouts/admin.ejs 
src/views/admin/dashboard.ejs 
src/routes/admin.js (protected) 
src/public/css/tailwind.css fully built
• Stats cards (total users, events, etc.) 
• Beautiful sidebar using Tailwind + Alpine.js
Phase 4 – Projects Module (Full CRUD)
Week 4–5
Public can view + filter projects ; Admin can Create / Edit / Delete
Models: Project, ProjectCategory 
Files: 
src/controllers/projectController.js (public) 
src/controllers/admin/projectAdminController.js 
src/views/public/projects.ejs + project-detail.ejs 
src/views/admin/projects/* 
src/routes/api.js (for filters)
• Cloudinary upload working 
• Live on site after admin approves
Phase 5 – Events Module + RSVP System
Week 5–6
Event calendar, detail page, RSVP button (stores in DB)
Models: Event 
Files: 
src/controllers/eventController.js 
src/controllers/admin/eventAdminController.js 
src/views/public/events.ejs + event-detail.ejs 
src/views/admin/events/* 
Add RSVP table + relation
• Past/upcoming filter 
• Admin sees RSVP list
Phase 6 – Blog Module (Markdown or TinyMCE)
Week 6–7
Public blog with categories ; Admin WYSIWYG editor
Models: BlogPost, Category 
Files: 
src/controllers/blogController.js 
src/controllers/admin/blogAdminController.js 
src/views/public/blog*.ejs 
src/views/admin/blog/* 
Add TinyMCE or EasyMDE script
• Slug-based URLs 
• Optional comments (Disqus or custom)
Phase 7 – Gallery + Newsletter + Contact
Week 7–8
Gallery grid, newsletter signup, contact → email
Models: GalleryImage, Subscriber, ContactMessage 
Files: 
src/controllers/galleryController.js 
src/controllers/contactController.js 
src/utils/sendMail.js 
src/views/public/gallery.ejs 
Add Resend API key
• Cloudinary multi-upload 
• Newsletter via Resend/Mailchimp 
• Contact form → email + DB
Phase 8 – Polish, Security & Performance
Week 8–9
Production-ready quality
• Helmet, rate limiting, CORS 
• Input validation (Zod) in src/middleware/validate.js 
• Pagination everywhere 
• Image optimization 
• Full responsive testing 
• SEO meta tags
Run Lighthouse → 90+ score on mobile
Phase 9 – Testing, Documentation & Deployment
Week 9–10
Live on the internet forever
• Add README.md (with docker commands & env vars) 
• GitHub Actions workflow (test + deploy) 
• Deploy to Render or Railway (free tier) 
• Buy domain gdscutamu.com → point to deployment 
• Handover doc for next GDSC lead
Site live at https://gdscutamu.com 
Anyone with Docker can run it locally in 2 minutes

Weekly Rhythm (Keep This)Monday → Planning & task assignment (GitHub Projects)
Wednesday → Stand-up + PR reviews
Friday → Demo what’s working (record 2-min loom)
Sunday → Merge Day
