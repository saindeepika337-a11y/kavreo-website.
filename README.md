# Kavreo: website + admin + CRM + chatbot
Next.js 14 · TypeScript · Tailwind · Framer Motion · Supabase (free tier) · Resend (optional)

## Apply to your existing project
Extract this zip over your project folder (it keeps the same structure, `.git` is NOT included). Then run `npm install` (new deps: @supabase/supabase-js, @supabase/ssr, zod). Review with `git status` / `git diff` before committing.
Public pages moved into `src/app/(site)/`; URLs are unchanged.

## One-time Supabase setup (free)
1. supabase.com > New project.
2. SQL Editor: run `supabase/migrations/001_init.sql` (once), then `supabase/seed.sql`.
3. Authentication > Providers > Email: **disable "Allow new users to sign up"**.
4. Authentication > Users > Add user: create the Owner and the Admin (email + strong password).
5. SQL Editor, give them access (nobody without a profiles row can enter /admin):
   `insert into profiles (id,email,role) select id,email,'owner' from auth.users where email='OWNER_EMAIL';`
   `insert into profiles (id,email,role) select id,email,'admin' from auth.users where email='ADMIN_EMAIL';`
6. Copy `.env.example` to `.env.local` and fill the Supabase URL, anon key and service-role key (Project Settings > API).
   Add the same variables in Vercel. The service-role key must never start with NEXT_PUBLIC_.
7. `npm run dev`, then open /admin/login.

## Email notifications (optional)
Create a Resend account, set RESEND_API_KEY, NOTIFY_EMAIL_TO, EMAIL_FROM. Leads are always saved; email failures are logged, not shown to visitors. With the default onboarding@resend.dev sender, Resend only delivers to your own account email until you verify a domain.

## What is where
- Public: `src/app/(site)/*` (home, about, services, services/[slug], portfolio, portfolio/[slug], pricing, blog, blog/[slug], contact, privacy, terms)
- Admin: `src/app/admin/*` (login, overview, leads CRM, services, packages, portfolio, blog, testimonials, chatbot FAQs, media, analytics, settings, logs)
- API: `src/app/api/{contact,chat,track}`; helpers in `src/lib`
- Content comes from Supabase; `src/data/seed.json` is only a fallback when Supabase is not configured.

## Hero background video
The home page hero plays a muted, looping, full-screen background video from **`public/videos/hero.mp4`**.
1. Replace that file with your video (keep the name `hero.mp4`). Tips: 1280x720 or 1920x1080, H.264, 5-15 s seamless loop, no audio needed, under ~5 MB.
2. Optional: host it elsewhere and paste the URL in Admin > Settings (`hero_video_url`).
3. The shipped `hero.mp4` is an abstract stand-in so the page works out of the box. Overwrite it.
Behaviour: poster + animated gradient always sit underneath (never blank); the video fades in once loaded; it pauses off-screen; it is skipped for visitors with reduced-motion or Data Saver; a missing/broken file silently falls back to the poster.

## Static images (all included)
Generated on-brand illustrations live in `public/images/` (projects, people, blog, services, brand). To use real photos, overwrite a file with the same name, or change the path in `src/data/seed.json` / Admin. Regenerate originals with `npm run images`.
After editing `seed.json`, run `npm run seed:sql` and paste `supabase/seed.sql` into the Supabase SQL editor. Run `supabase/migrations/002_media_and_content.sql` once (adds testimonial photos, renames old demo URLs).

## Animations
Scroll progress bar, word-by-word headings, animated hero (video, mesh, drifting shapes, drawing line), service ticker, count-up stats, cursor spotlight on services, 3D tilt cards, magnetic buttons, self-drawing process timeline, auto-rotating testimonials. All respect `prefers-reduced-motion`.

## Testing
- `npm test`: 226 unit/component/API tests (Vitest + Testing Library).
- `npm run build && npm run test:smoke`: boots the production server and runs 470+ HTTP checks (every page, link, image, the video + Range requests, SEO tags, 404s, admin protection, API behaviour).
- `npm run check` runs typecheck, lint, tests, build and smoke test in one go.

## Before you launch (sample content to replace)
- Testimonials, client projects, team roles, package prices, blog posts and the founder story are **sample content** written to complete the design. Replace them with real, approved content (fake reviews can breach advertising rules). Admin > Testimonials has an "is placeholder" flag; unticking it hides the "Sample feedback" note.
- Contact email defaults to hello@kavreo.com and social links to kavreo handles. Set real values in Admin > Settings or `.env.local`. WhatsApp stays hidden until you set a number.
- Privacy Policy and Terms are general templates: have them reviewed legally.

## Not included / manual
- Real logo (current one is a simple wordmark).
- Uploads are images only, max 3.5 MB (Vercel's request-size limit).
- Rate limiting is in-memory per server instance (best-effort).
- Build, lint, 226 tests and the smoke test pass, but it has not been tested against a live Supabase project or viewed in a real browser. Check the hero video and animations visually on desktop and phone after deploying.
