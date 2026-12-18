# inventarization (Inverse): სესიის შეჯამება
(handover, დაწერილია 2026-12-18 git ისტორიიდან და README-დან. წყარო: `/opt/projects/knowledge/_src/inventarization`.)

## 0. პროექტის ბარათი
- **Repo:** `easyvibesuxui-sketch/inventarization`, ბრენჩი `claude/new-session-rcwhz3` (HEAD `7ff9137`). ეს ერთადერთი ბრენჩია; `main` არ არსებობს. README-ს მიხედვით production ბრენჩიც ესაა.
- **ისტორია:** 28 commit, `6a67ea4` (2026-09-10) → `7ff9137` (2026-09-25).
- **PR:** არ არის (`refs/pull/*` ცარიელია).
- **Live:** https://inverse-xi.vercel.app (README-ში წერია; `curl` → 307 `/ka`-ზე, `/ka` → 200). README-ს მიხედვით ეს Vercel ანგარიში ძველია და მისგან გადასვლა იგეგმება (იხ. სექცია 5).
- **Stack:** Next.js 16.3.4 (App Router, Server Actions), React 19.2.8, TypeScript, Tailwind CSS v4, Supabase (Postgres, RLS, Storage, Auth), Claude vision (`claude-opus-5`, `@anthropic-ai/sdk`), Zod 4.
- **გაშვება:** `npm install` → `cp .env.example .env.local` (Supabase URL/anon key, Anthropic key) → `npm run dev`. სქემა: `supabase link --project-ref <ref>` → `supabase db push`. ტესტები: `npm test` (18 unit ტესტი: pricing 10, grading 8), `npm run test:rls` (tenant isolation, `$DATABASE_URL`-ზე), `npm run typecheck`, `npm run lint`.
- **ცვლადები** (მხოლოდ სახელები): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `ANTHROPIC_API_KEY`. მათ გარეშე საჯარო საიტი მუშაობს, აპის გვერდები `/login`-ზე გადადის.
- **დიზაინის ასლი:** `/opt/projects/knowledge/artifacts/` ქვეშ ცალკე ასლი არ არის.

## 1. მიზანი
README-ს მიხედვით repo-ში ორი რამეა:
1. საჯარო საიტი Inverse-ისთვის. Inverse თბილისის კომპანიაა, რომელიც ინვენტარიზაციას და აუდიტს აკეთებს. ცხრა გვერდი, ქართულად და ინგლისურად.
2. აპლიკაცია: multi-tenant ინვენტარის ინსტრუმენტი, რომელშიც თაროს ფოტოს AI ამოწმებს. საიტზე წერია, რომ 2026 წლის პილოტისთვის მზადდება.
ორი brief იყო: services brief (რას ყიდის კომპანია დღეს) და product handoff brief (რა ინსტრუმენტი შენდება). README წერს, რომ არც ერთი მეორეს არ აუქმებს. თავად brief-ები repo-ში არ არის. კლიენტთან ურთიერთობის დეტალები (ვინ არის კონტაქტი, ფასი, ვადები) უცნობია.

## 2. რა გაკეთდა
საჯარო საიტი (`src/app/[locale]/`, `/ka` და `/en`, `/` → `/ka`):
- 9 გვერდი: Home, Services, About, Platform, Pricing, Team, Careers, News, Contact.
- მთავარ გვერდზე კლიენტების სექცია: 9 კლიენტი ტექსტად (ლოგოები არ მიუციათ), hero-ს ქვემოთ (`1afa28b`).
- Pricing კალკულატორი, რომელიც გამოყენების მიხედვით ყველაზე იაფ გეგმას ირჩევს.
- საკონტაქტო ფორმა → ცხრილი `contact_requests`.
- „Sign in“ ლინკი footer-შია, header-ში არა (`7b70c88`).
- Hero-ში ერთი ვიდეო-ობიექტი (`ribbon`, გამჭვირვალე ზოლი სივრცეში ბრუნავს), სექციებში 3 საწყობის კლიპი (`aisle`, `scan`, `racks`).

აპლიკაცია (`src/app/(app)/`, ჯერ მხოლოდ ინგლისურად):
- Dashboard (მარაგის ცხრილი, დაბალი მარაგის გაფრთხილება, ბოლო შემოწმებები), Products (ლოკაციით ფილტრი, რაოდენობის inline რედაქტირება), Locations, Verify (კამერით კადრის გადაღება), Checks (შედეგები, ფოტო signed URL-ით), Settings („Load demo catalogue“).
- Login (email/password), onboarding (workspace-ის შექმნა), როლები `owner/admin/member/viewer`.
- `src/app/api/verify/route.ts`: ატვირთვა → ანალიზი → შენახვა.

ბაზა (`supabase/migrations/0001`–`0010`): `companies`, `user_profiles`, `locations`, `categories`, `products`, `inventory_levels`, `inventory_checks`, `inventory_check_items`, `contact_requests`; view-ები `product_stock`, `location_stock`, `check_summary`; private bucket `inventory-checks`. ტესტი `supabase/tests/rls_isolation.sql`.

მთავარი ეტაპები: `6a67ea4` საწყისი აპი (სქემა, RLS, AI შემოწმება, dashboard, pricing) · `ac45ccf` ორენოვანი მარკეტინგის საიტი · `aef7d72` „ink on paper“ რედიზაინი · `33a7ea2` საიტი გადაკეთდა მომსახურების კომპანიად · `d281c00` pricing დაბრუნდა, Platform გვერდი · `092976d`–`42f944e` ვიდეო ფონის ექსპერიმენტები · `36d2959` რედიზაინი კლიენტის reference-ით (bitnomial.com) · `f06bdb1` 12px radius · `1afa28b` კლიენტები · `09b371c`, `9ecc982`–`8752d66` hero ობიექტი · `7ff9137` README განახლდა.

## 3. გადაწყვეტილებები
- Tenant isolation Postgres-შია, აპის კოდში არა: RLS ყველა ცხრილზე `public.auth_company_id()`-ით, composite foreign key-ები (`0002_tenant_integrity.sql`), `FORCE ROW LEVEL SECURITY`. ახალი კომპანია იქმნება მხოლოდ `create_company_for_current_user()`-ით; `companies`-ს INSERT policy არ აქვს.
- Claude ვიდეოს არ კითხულობს, მხოლოდ სტატიკურ კადრს. ოპერატორი კადრს აჩერებს და ზუსტად ის კადრი მიდის ანალიზზე.
- „მოდელი ხედავს, კოდი წყვეტს“: Claude აბრუნებს მხოლოდ რაოდენობას, confidence-ს და `identifiable`-ს (Zod structured output). მწვანე/ყვითელი/წითელი ვერდიქტი `grade.ts`-ში ითვლება. ასე წესი ტესტირებადია და prompt-ის შეცვლა არ სჭირდება.
- ერთნაირად გამოსახული ვარიანტები ბარკოდის სკანზე იგზავნება, გამოცნობა არ ხდება. პროდუქტს აქვს ველი `visual_notes`, რომელიც მოდელს ეუბნება, რა ერევა ერთმანეთში.
- რაოდენობა მარაგში ავტომატურად არ იწერება. „Apply counts to stock“ ადამიანის ღილაკია და ბარკოდზე მონიშნულს გამოტოვებს.
- ტექსტები ერთ ლექსიკონშია (`src/lib/i18n/dictionaries.ts`): `en` ძირითადი ფორმაა, `ka` მასზე type-ით მოწმდება. გასაღები თუ აკლია, build ვარდება.
- დიზაინი ბევრჯერ შეიცვალა: მუქი + ცისფერი AI-landing სტილი კლიენტმა უარყო (`aef7d72`) → ქაღალდი და მელანი → ვიდეო ფონი → კლიენტის reference-ით (bitnomial.com-ის ეკრანის ჩანაწერი) სამი ფონი და ერთი აქცენტი (`36d2959`).
- სამი ფონი: თეთრი `#fdfdfd`, ნაცრისფერი `#e5e5e5`, თითქმის შავი `#121212` (`tone-paper` / `tone-sunk` / `tone-ink`). ერთი აქცენტი: vermilion `#fb694b`. აქცენტზე ტექსტი შავია, რადგან თეთრს 2.9:1 კონტრასტი აქვს და WCAG-ს ვერ აკმაყოფილებს.
- კუთხეები: კლიენტს 12px უნდა (`f06bdb1`). ერთი token `--radius-control` / `--radius-media`. Hairline ხაზები, ბადე და ტექსტური ლინკები კუთხოვანი რჩება.
- ფონტები: ტექსტი Helvetica Neue Georgian (self-hosted woff2), სათაურები BPG Paata Cond Caps. სათაურის ფონტს ლარის ნიშანი არ აქვს, ამიტომ ფასები ყოველთვის ტექსტის ფონტითაა.
- Pricing დროებითია, კომერციული დასტური არ აქვს. ციფრები მხოლოდ `src/lib/pricing.ts`-შია.
- Sign in footer-შია, რადგან პლატფორმა შიდა ინსტრუმენტია პილოტში და საჯაროდ არ იყიდება.
- ვიდეოს `autoplay` ატრიბუტი არ აქვს: ბრაუზერი მას სკრიპტამდე ასრულებს და reduced-motion-ს გვერდს აუვლიდა. Playback სკრიპტიდან იწყება.
- Hero ობიექტის ფონი ზუსტად `#fdfdfd`-მდეა დაყვანილი. README-ს წესი: ყოველ ახალ კლიპს იგივე დამუშავება სჭირდება, თორემ გვერდზე ლაქა დარჩება.
- სურათები და კლიპები Kling AI-თი გაკეთდა (`a5273f9`). შემდეგ კლიპები ხელახლა გადაიღეს tier-ზე, რომელიც watermark-ს არ სვამს (`d3e3887`).

## 4. ტექნიკური დეტალები
- Verification flow: still კადრი → private Storage (`<company_id>/<check_id>.<ext>`) → Claude (`VISION_MODEL = 'claude-opus-5'`, `max_tokens 8000`) → JSON observations → `grade()` → `inventory_check_items`.
- `grade.ts`: `CONFIDENCE_FLOOR = 0.6`. ჩანაწერში არ არის → `unknown`; `identifiable = false` → `partial` + `needsBarcode`; confidence < 0.6 → `partial`; დანარჩენი → `match` ან `mismatch`.
- Enum-ები: `company_plan` (free/starter/growth/enterprise), `user_role` (owner/admin/member/viewer), `location_kind`, `check_status` (pending/analyzing/completed/failed), `match_status` (match/partial/mismatch/unknown).
- Pricing (`pricing.ts`, placeholder): Free 0 ₾ (100 SKU, 1 ლოკაცია, 2 მომხმარებელი, 20 შემოწმება) · Starter 79 ₾ (1 000 / 3 / 5 / 200) · Growth 249 ₾ (10 000 / 15 / 25 / 1 500) · Enterprise შეთანხმებით. ზედმეტი შემოწმება 0,35 ₾, წლიურ გადახდაზე 20% ფასდაკლება.
- `contact_requests`: ანონიმს მხოლოდ ჩაწერა შეუძლია, SELECT policy არ აქვს. ტესტი ამასაც ამოწმებს.
- `src/proxy.ts`: matcher-ი სტატიკურ ფაილებს (მედია, ფონტები) გამორიცხავს. ადრე `/video/*.mp4` `/login`-ზე გადადიოდა (`092976d`). `isSupabaseConfigured()` proxy-ს, `requireSession()`-ს და auth action-ებს იცავს.
- Tokens (`src/app/globals.css`): `--color-paper #fdfdfd`, `--color-paper-sunk #e5e5e5`, `--color-ink #121212`, `--color-accent #fb694b`, `--color-accent-deep #e04c2c`, ვერდიქტები `--color-match #2f6b41`, `--color-review #8a6415`, `--color-mismatch #a33227`, `--radius-control` / `--radius-media 0.75rem`. Breakpoint: 48rem.
- ხაფანგი (README): `.tone-ink` ფონს ლიტერალით სვამს, `var(--color-ink)`-ით არა, რადგან იმავე წესში ამ token-ს თავიდან განსაზღვრავს. token-ით თეთრ სექციაზე თეთრი ტექსტი გამოვა.
- მოძრაობა: `Rise` (CSS, პირველ paint-ზე, hero-სთვის) და `Reveal` (IntersectionObserver, fold-ის ქვემოთ). ორივე ითიშება `prefers-reduced-motion`-ზე; `<noscript>` ყველაფერს აჩენს. Grain: ერთი სტატიკური SVG, `mix-blend-mode: multiply`.
- ვიდეო: `public/video` ~6 MB, H.264 + VP9, loop = კლიპი + მისი რევერსი. საწყობის კლიპები მხოლოდ სქროლისას უკრავს და გაჩერებიდან 400ms-ში ჩერდება. ყველას აქვს landscape და portrait ვერსია, ეკრანის პროპორციით ირჩევა (hero ობიექტს მხოლოდ landscape აქვს).
- `.prettierrc.json`: single quotes, 100 სვეტი. `AGENTS.md` აფრთხილებს, რომ ეს Next.js-ის ახალი ვერსიაა და `node_modules/next/dist/docs/` უნდა წაიკითხო.

## 5. რა დარჩა
- Vercel-ის ახალ ანგარიშზე გადატანა: repo-ს მიბმა ვარდება `repo_no_access`-ით, რადგან ახალი ანგარიშის GitHub-ს repo-ზე წვდომა არ აქვს. საჭიროა GitHub ანგარიშის მიერთება Vercel-ში ან Vercel GitHub App-ისთვის წვდომის მიცემა (README).
- Pricing დროებითია, კომერციული დასტური სჭირდება.
- ბარკოდის წაკითხვა: ველი `needs_barcode` და სვეტი `barcode` არის, სკანერი არ არის მიერთებული. როგორ გადაიღონ, გადაწყვეტილი არ არის.
- Stripe: `stripe_customer_id`, `stripe_subscription_id` დაჯავშნილია, checkout და webhook-ები არ არის.
- გუნდის მოწვევა არ არის.
- აპს (sign-in-ის გარდა) ახალ პალიტრაზე დიზაინის pass არ გაუვლია.
- კლიენტების ინგლისური სახელები ტრანსლიტერაციაა და შესამოწმებელია, განსაკუთრებით „Skutskuti“.
- Helvetica-ს ლიცენზია: commit-ებში წინააღმდეგობაა. `ca33f04` წერს, რომ ლიცენზია მხოლოდ desktop-ისთვისაა და ფონტი შეცვალა Noto Sans Georgian-ით; `33a7ea2` ფონტი დააბრუნა და წერს, რომ ლიცენზიის საკითხი უკვე მოგვარებული იყო. README: კლიენტს აქვს ლიცენზია. რეალური პირობები უცნობია.
- Helvetica-ს woff2 ფაილები git ისტორიაშიცაა. ისტორიიდან წაშლას force-push სჭირდება და repo-ს მფლობელის ნებართვა (`ca33f04`).
- რეალური Supabase პროექტი რომელია და რა მდგომარეობაშია, უცნობია.

## 6. ტერმინები
Inverse — კლიენტის კომპანია (ინვენტარიზაცია და აუდიტი, თბილისი). Tenant — ერთი კომპანია (workspace) აპში. RLS (Row Level Security) — Postgres-ის წესი, რომელიც ყოველ მომხმარებელს მხოლოდ თავისი კომპანიის სტრიქონებს აჩვენებს. SECURITY DEFINER — ფუნქცია, რომელიც შემქმნელის უფლებით მუშაობს. SKU — პროდუქტის ერთეული/კოდი. Verification / check — თაროს ფოტოს შემოწმება. Match / partial / mismatch / unknown — ემთხვევა / გადასამოწმებელია / არ ემთხვევა / ჩანაწერში არ არის. Look-alike variants — ვარიანტები, რომლებიც ფოტოზე ერთნაირად ჩანს. Grounds — სექციის სამი ფონი. Vermilion — ნარინჯისფერ-წითელი აქცენტი. Server Actions — Next.js-ის სერვერული ფუნქციები ფორმებისთვის. Signed URL — დროებითი ბმული private ფაილზე.
