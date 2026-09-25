# Inverse

Two things live in this repository:

1. **The public site** — the marketing site for Inverse, an inventory counting
   and audit consultancy in Tbilisi. Nine pages, Georgian and English.
2. **The application** — the signed-in, multi-tenant inventory tool with its
   AI photo-verification step. The site's Platform and News pages describe it;
   it is in pilot preparation for 2026 and is used inside the service work
   until then.

Both come from the same product: the services brief describes what the company
sells today, the handoff brief describes the tool being built behind it. Neither
supersedes the other.

## Stack

| Layer           | Choice                                           |
| --------------- | ------------------------------------------------ |
| Framework       | Next.js 16 (App Router, Server Actions)          |
| Database & auth | Supabase (Postgres, RLS, Storage)                |
| Vision          | Claude (`claude-opus-5`) via `@anthropic-ai/sdk` |
| Styling         | Tailwind CSS v4                                  |

## Getting started

```bash
npm install
cp .env.example .env.local   # fill in Supabase URL/anon key and your Anthropic API key
npm run dev
```

Apply the database schema to a Supabase project, in order:

```bash
supabase link --project-ref <your-project-ref>
supabase db push            # runs supabase/migrations/*.sql
```

Then sign up in the app, name your workspace, and use **Settings → Load demo catalogue**
to get a shelf worth verifying without importing anything real.

### Scripts

| Command             | What it does                                     |
| ------------------- | ------------------------------------------------ |
| `npm run dev`       | Development server                               |
| `npm run build`     | Production build                                 |
| `npm run typecheck` | `tsc --noEmit`                                   |
| `npm run lint`      | ESLint                                           |
| `npm test`          | Unit tests (pricing rules, verification grading) |
| `npm run test:rls`  | Tenant-isolation test against `$DATABASE_URL`    |

## Architecture

### Tenant isolation

Every tenant table carries `company_id` and is protected by Row Level Security, so
isolation is enforced by Postgres rather than by application code. Three things work
together:

1. **Policies** scope every read and write to `public.auth_company_id()` — a
   `SECURITY DEFINER` helper that resolves the caller's company from `user_profiles`
   without recursing into its own policy.
2. **Composite foreign keys** (`0002_tenant_integrity.sql`) mean a row cannot reference a
   parent belonging to another tenant, even if a writer tries.
3. **`FORCE ROW LEVEL SECURITY`** applies the policies to the table owner too.

`supabase/tests/rls_isolation.sql` proves this holds: two tenants, cross-tenant reads and
writes, a read-only viewer, and the "one company per user" rule. Run it against any
database with the migrations applied.

New tenants are created only through `create_company_for_current_user()` — `companies` has
no `INSERT` policy at all.

### The verification flow

```
capture a still  →  upload to private storage  →  Claude counts what it sees
                                                        ↓
       inventory_check_items  ←  grade()  ←  structured JSON observations
```

Two decisions are worth knowing about:

**Claude reads static images, not video.** The flow is deliberately capture-then-analyze:
the operator freezes one frame and that exact frame is analysed. The camera panel works
with a phone's rear camera or a head-worn camera; there is no continuous stream to keep in
sync.

**The model perceives; the code judges.** Claude returns only what it saw — a count, a
confidence, and whether the item was separable from its look-alikes — via a Zod-typed
structured output. `src/lib/verification/grade.ts` turns that into the green/amber/red
verdict. Keeping the rule in code means it is testable, explainable to a customer, and
changeable without re-prompting.

Because of that split, look-alike variants never get a confident wrong answer. Two
hairbrushes from the same line that differ only in size come back flagged for a barcode
scan, with the candidate SKUs named. Each product carries a `visual_notes` field that is
fed to the model precisely so it knows which items are easy to confuse.

Counts are never written back automatically — **Apply counts to stock** on a check is an
explicit human action, and it skips anything flagged for a barcode.

### Languages

The public site is Georgian and English, served from `/ka` and `/en`; `/`
redirects to Georgian. Every string lives in `src/lib/i18n/dictionaries.ts`,
where `en` is the shape of record and `ka` is typed against it — a missing or
misspelled key fails the build rather than rendering as blank space.

Page metadata is built once in `src/lib/i18n/page-meta.ts`, so every page gets
the same canonical/hreflang shape without repeating it seven times.

The signed-in app is English for now.

### Look and motion

The site is built to a reference the client supplied — a screen recording of
bitnomial.com. Its variation does not come from imagery; it comes from the page
**stepping between grounds**, with a single hot accent.

- **Three grounds.** White `#fdfdfd`, grey `#e5e5e5`, near-black `#121212`.
  Every section declares which one it stands on (`tone-paper` / `tone-sunk` /
  `tone-ink`). The dark tone inverts the whole ramp rather than only the
  background, so type, rules and muted text follow without each block knowing
  where it landed. The home page runs paper → ink → grey → clip → grey → paper
  → ink → clip → grey.

  One trap worth remembering: `.tone-ink` sets its background from a literal,
  not `var(--color-ink)`, because it redefines that token in the same rule and a
  custom property resolves before it is used on the element that redefines it.
  Using the token there paints a white section with white type on it.

- **One accent**, the reference's vermilion `#fb694b`. It carries only what the
  reader is meant to act on and the index numbers that count a list. Its labels
  are set in **ink, not white** — white on this vermilion is 2.9:1 and fails at
  every size, which is the reference's own solution.
- **The column grid is drawn** — six hairlines running the full height of a
  section, so the page reads as ruled paper rather than type floating in space.
- **Two typefaces.** Helvetica Neue Georgian (Light/Roman/Bold, self-hosted
  woff2 in `src/app/fonts/`) sets body text; BPG Paata Cond Caps sets headings,
  the bracketed standfirsts and the small caps labels. The client holds the
  Helvetica licence and asked for it specifically. The display face has **no
  lari sign**, so prices are always set in the body face.
- **Rounding is 12px**, one decision in `--radius-control` / `--radius-media`,
  which everything clickable, typed into or looked at points at. Structural
  hairline rules and the drawn grid stay square, and so do underlined text
  links — they are links, not boxes.
- **Grain** is one fixed SVG turbulence tile at `mix-blend-mode: multiply`.
  Deliberately static: an animated full-viewport blended layer forces the whole
  page to re-composite every frame and measurably starves the scroll
  transitions.
- **Motion is quiet** — a short fade and a few pixels of travel. Above the fold
  uses `Rise`, a pure CSS animation that runs on first paint so the hero never
  waits for hydration. Below the fold uses `Reveal`, an IntersectionObserver
  that toggles one class and disconnects. Both are disabled under
  `prefers-reduced-motion`, and a `<noscript>` rule unhides everything when
  scripting is off.
- **One photograph**, in the section about look-alike variants — two
  indistinguishable pale boxes on a shelf, which is the point that passage is
  making.

### The moving picture

Two different things, and they behave differently on purpose.

**The hero object** (`ribbon`) is a translucent band turning slowly in space. It
is the one clip that starts on its own. It carries **no `autoplay` attribute**
even so: the browser honours that attribute before any script runs, so a reader
who asked for reduced motion would get the animation regardless. Playback starts
from the effect instead, behind the same gate as everything else.

Its ground is graded to exactly `#fdfdfd`, the page's paper. The raw clip came
back on mid-grey with a cast shadow on an implied floor; lifting the input white
point to the background's own level clips the ground to white and takes the
shadow with it, and the saturation lost to that lift is put back. Matched, it
leaves nothing behind but the object. **Any future clip needs the same
treatment** — a clip whose ground is even sixteen levels off the page leaves a
visible block wherever it is placed.

- **Wide screens:** a right-hand panel, `object-fit: contain`, faded in from the
  left so the headline clears it.
- **Narrow screens:** centred in the hero and scaled past its width, so it runs
  _behind_ the headline and paragraph and bleeds off both sides, held at half
  opacity so the type stays the thing you read first. `contain` there too —
  cropping a wide clip to fill a tall phone blows the object up until it floods
  the hero.

**Three warehouse clips** (`aisle`, `scan`, `racks`) sit behind individual
sections and **play only while the reader is scrolling**, settling 400ms after
they stop. A visitor who never reaches a section never decodes a frame; a hidden
tab stops them; reduced motion never starts them.

Every clip is cut **both ways round** — landscape and portrait — and the screen
picks by aspect ratio at mount, re-picking on rotation. This matters more than
it sounds: `object-fit: cover` on a 16:9 frame in a portrait viewport keeps
roughly the middle quarter of its width and magnifies it, which throws the
composition away and returns a soft grey field. Nothing is rendered until the
orientation is known, so exactly one set is ever fetched — rendering a guess
first makes a phone download one set, discard it on hydration and download the
other.

Each clip ships as H.264 and VP9 and loops seamlessly (the source is
concatenated with its own reverse). All of `public/video` is about 6 MB, but a
given device loads one orientation of one or two clips.

### Layout

```
src/
  app/
    [locale]/         public site: home, services, about, platform, pricing,
                      team, careers, news, contact (ka + en)
    (app)/            signed-in shell: dashboard, products, locations, verify, checks, settings
    api/verify/       upload → analyze → persist, the one server route
    login/ onboarding/
  lib/
    i18n/             locales, the two dictionaries, shared page metadata
    pricing.ts        platform plan figures and the calculator's rule
    supabase/         browser, server and proxy clients
    verification/     prompt, schema, analysis call, grading
  components/
    marketing/        header, footer, language switcher, mobile nav,
                      section (the three grounds), page shell, band-video,
                      contact form, grain, Rise/Reveal motion
  images/             photography (webp)
  app/fonts/          self-hosted body and display faces
public/
  video/              six warehouse cuts + the hero object, each with a poster
supabase/
  migrations/         schema, integrity, RLS, storage, RPCs, views, grants,
                      contact requests
  tests/              tenant isolation
```

## Deployment

The site is a stock Next.js app; Vercel builds it from the repository with no
special configuration. The production branch is `claude/new-session-rcwhz3` —
there is no `main` in this repository.

Environment variables it expects, all optional for the public site and required
for the signed-in half:

| Variable                        | Used by                              |
| ------------------------------- | ------------------------------------ |
| `NEXT_PUBLIC_SUPABASE_URL`      | browser, server and proxy clients    |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | the same                             |
| `SUPABASE_SERVICE_ROLE_KEY`     | the verify route, for Storage writes |
| `ANTHROPIC_API_KEY`             | the verification call                |

Without them the public site still renders: `isSupabaseConfigured()` gates the
proxy, `requireSession()` and the auth actions, so a deployment with no Supabase
project serves the marketing pages and sends the app routes to `/login` instead
of throwing.

**Current state.** The live site is `https://inverse-xi.vercel.app`, deployed
from a Vercel account that is being moved away from. The replacement account
(`katsitadzeggg-1422's projects`) is empty, and linking the repository to it
fails with `repo_no_access`: its GitHub identity has no access to
`easyvibesuxui-sketch/inventarization`. Connecting that GitHub account in Vercel,
or granting the Vercel GitHub App access to the repository, is the one
outstanding step — after which the project links and auto-deploys on push as
before.

## Status against the project handoff

Done:

- The public site: nine pages in Georgian and English, with a contact form
- A clients section on the home page, nine named clients in both locales
- Platform page and pricing calculator, drawn from the product handoff brief
- Multi-tenant schema and RLS policies, with an isolation test
- Verification app on real backend storage — private Supabase Storage bucket plus
  `inventory_checks` / `inventory_check_items`, no `localStorage`
- Dashboard: stock table, low-stock alerts, location filter, verification status

Deliberately unfinished:

- **Platform pricing is provisional** pending commercial sign-off. The figures
  live in `src/lib/pricing.ts`, so changing them updates the calculator and the
  plan table together. Counting services are quoted per engagement and are not
  priced on the site.
- **Barcode reading** — the schema, the model contract and the UI all carry the
  `needs_barcode` flag, and products have a `barcode` column, but no scanner is wired up.
  Deciding the capture approach is still an open item.
- **Stripe** — `companies` reserves `stripe_customer_id` and `stripe_subscription_id`;
  no checkout, webhooks or plan enforcement yet.
- **Team invitations** — an owner or admin can see the team, but there is no invite flow.
- **The signed-in app has not had a design pass** on the current palette; its
  colour tokens were migrated mechanically so it stays coherent, and its
  corners now point at the same radius token as the site. The sign-in page is
  the exception — it is the bridge from the public site, so it borrows the
  site's vocabulary. The entrance to it sits in the site footer rather than the
  header: the platform is an internal tool in pilot, not a public product.
- **The English client names are transliterations** and want a check before
  launch — `Skutskuti` in particular, which may well be styled some other way in
  Latin. The three descriptive names are translated rather than transliterated.
- **No portrait cut of the hero object** exists; it is pinned to the landscape
  cut at both sizes, which the composition suits. The three warehouse clips do
  have both.
