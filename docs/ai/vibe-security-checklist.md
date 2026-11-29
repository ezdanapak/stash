---
tags:
  - ai
  - claude
  - უსაფრთხოება
  - პრომპტები
---

# Vibe-coded აპლიკაციის 27-პუნქტიანი უსაფრთხოების ჩეკლისტი

!!! info "წყარო"
    [Google Doc](https://docs.google.com/document/d/19LjaVYla_p7XDco-b452dH9kyUAaTXSk0OGyxbxJj4c/edit) · შენახულია: 2026-11-29

    27 შემოწმება 5 ფენად და Claude Code-ის მზა პრომპტი, რომლითაც საკუთარ აპლიკაციას გაშვებამდე ამოწმებ.

!!! warning "მთავარი წესი"
    ჩეკლისტი და პრომპტი მხოლოდ **საკუთარი** აპლიკაციისა და კოდის დასაცავადაა. ყოველთვის ცალკე branch-ზე იმუშავე და ცვლილებები სატესტო გარემოში გადაამოწმე, სანამ მთავარ საიტზე ატვირთავ.

## რატომ შეიძლება „მომუშავე“ AI აპლიკაცია სრულიად დაუცველი იყოს

ჯერ ხუთი მარტივი ცნება:

ბრაუზერი (Frontend) და სერვერი (Backend)
:   ბრაუზერი ის ეკრანია, რომელსაც მომხმარებელი ხედავს. მცოდნე სტუმარს იქ ღილაკების, ფასებისა და კოდის ნახვა და შეცვლა შეუძლია. სერვერს კი მხოლოდ შენ აკონტროლებ, ამიტომ საიდუმლო გასაღებები, ფასის დათვლა და უფლებების შემოწმება ყოველთვის სერვერზე უნდა ხდებოდეს.

API გასაღები
:   აპლიკაციის „პინ-კოდი“, რომლითაც ის Stripe-ს, OpenAI-ს, Claude-ს ან ბაზას უკავშირდება. თუ ბრაუზერში მოხვდა, სხვას შეუძლია შენი ხარჯით ისარგებლოს.

გარემოს ცვლადი (`.env`)
:   დაფარული ფაილი სერვერზე, სადაც საიდუმლო გასაღებები ინახება ისე, რომ კოდში ღიად არ ეწეროს.

Git-ის ისტორია
:   კოდის „შავი ყუთი“, რომელიც ყველა ძველ commit-ს იმახსოვრებს. თუ გასაღები ერთხელ ჩაწერე და მეორე დღეს წაშალე, ის ისტორიაში მაინც რჩება.

ბაზა და `/admin`
:   ბაზაში მომხმარებლების ანგარიშები და შეკვეთები ინახება, მართვის პანელზე წვდომა კი მხოლოდ ადმინისტრატორს უნდა ჰქონდეს.

AI-ით სწრაფად აწყობისას (*vibe coding*) მოდელი ჯერ იმას ცდილობს, რომ ფუნქცია ამუშავდეს: ღილაკი რეაგირებდეს, ფორმა იგზავნებოდეს, გვერდი ლამაზად ჩანდეს. თუ უსაფრთხოებას ცალკე არ სთხოვ, ხშირად სწორედ ყველაზე კრიტიკული ნაწილები რჩება გარეთ: API გასაღებები, ღია ადმინის გვერდები, შეუმოწმებელი ფასები და ძველ ისტორიაში დარჩენილი საიდუმლოებები.

## 27 შემოწმება 5 ფენად

=== "1 · იდენტობა და წვდომა"

    **ნამდვილად ის შედის ანგარიშში, ვისიც ეს ანგარიშია, და აქვს თუ არა ამ გვერდის ნახვის უფლება?**

    1. **გამართული ავტორიზაცია.** რეგისტრაცია და შესვლა გადამოწმებულ სისტემაზე ააწყვე (Supabase Auth, Clerk, Auth.js) და არა ნაჩქარევად, ხელით დაწერილ ლოგიკაზე. ადმინის ანგარიშებს ორფაქტორიანი დაცვა (MFA) დაუმატე.
    2. **პაროლების ჰეშირება.** პაროლი ბაზაში ჩვეულებრივი ტექსტით არასდროს უნდა ინახებოდეს. გამოიყენე **bcrypt** ან **Argon2id** უნიკალური salt-ით.
    3. **ადმინის გვერდების ჩაკეტვა სერვერზე.** „Admin“ ღილაკის დამალვა დაცვა არ არის: ნებისმიერს შეუძლია ხელით ჩაწეროს `/admin`. სერვერმა ყოველ მოთხოვნაზე უნდა შეამოწმოს ადმინის როლი და სხვა შემთხვევაში `403 Forbidden` დააბრუნოს.
    4. **დაცული სესიის ქუქიები.** სესიის ქუქის სამი დროშა სჭირდება: `HttpOnly` (სკრიპტი ვერ წაიკითხავს), `Secure` (მხოლოდ HTTPS-ით) და `SameSite=Strict` ან `Lax` (უცხო საიტიდან არ გაიგზავნება).
    5. **ვადაგასვლადი, ერთჯერადი აღდგენის ბმულები.** პაროლის აღდგენის ბმულს მოკლე ვადა (მაგ. **15 წუთი**) დაუყენე და ერთი გამოყენების შემდეგ გააუქმე.

=== "2 · საიდუმლოებები და კონფიგურაცია"

    **გატეხვის ყველაზე ხშირი მიზეზი რთული ხვრელი კი არა, შემთხვევით ღიად დატოვებული გასაღები ან ფაილია.**

    6. **API გასაღებები მხოლოდ სერვერზე.** Stripe-ის, OpenAI/Anthropic-ისა და ბაზის სერვისის გასაღებები ბრაუზერის კოდში არასდროს უნდა მოხვდეს.
    7. **გარემოს ცვლადები.** `.env` აუცილებლად `.gitignore`-ში უნდა იყოს. საიდუმლო გასაღებს წინ `NEXT_PUBLIC_` ან `VITE_` არ უნდა ჰქონდეს, რადგან ასეთი პრეფიქსით ყველაფერი ბრაუზერში ჩანს.
    8. **Debug რეჟიმის გამორთვა.** გაშვებულ საიტზე შეცდომის დეტალური ეკრანი შიდა ფაილებსა და ბაზის სტრუქტურას აჩენს. დააყენე `DEBUG=false`, მომხმარებელს მარტივი ტექსტი აჩვენე, დეტალები კი სერვერის ლოგში შეინახე.
    9. **ღია ფაილების დაბლოკვა.** `/.env`, `/.git/config`, `/backup.sql` და `/node_modules/` ბრაუზერით არ უნდა იხსნებოდეს. სერვერმა `403` ან `404` უნდა დააბრუნოს.
    10. **Git-ის ისტორიის სკანირება.** წაშლილი გასაღები ძველ commit-ებში მაინც რჩება. მთელი ისტორია შეამოწმე GitHub Secret Scanning-ით, gitleaks-ით ან [TruffleHog](security-repos.md#კლასიკური-სკანერები)-ით.
    11. **გაჟონილი გასაღების შეცვლა.** თუ გასაღები ერთხელ მაინც მოხვდა ბრაუზერში, ჩატში ან Git-ში, ფაილიდან წაშლა არ კმარა. პროვაიდერის პანელში ძველი გააუქმე (*Revoke*) და ახალი შექმენი.

=== "3 · მონაცემები და გადახდები"

    **არასდროს ენდო იმას, რაც ბრაუზერიდან მოდის: არც ფორმის ტექსტს, არც ფაილს და მით უმეტეს არც ფასს.**

    12. **ფორმების სერვერული ვალიდაცია.** ბრაუზერის შეტყობინება „ველი სავალდებულოა“ მხოლოდ მოხერხებულობაა. სერვერმა ყველა ველის ტიპი, სიგრძე და ფორმატი თავიდან უნდა შეამოწმოს (Zod, Pydantic).
    13. **XSS დაცვა.** მომხმარებლის ტექსტი ჩვეულებრივ ტექსტად უნდა გამოჩნდეს და არა გაშვებად კოდად. მოერიდე `innerHTML`-სა და `dangerouslySetInnerHTML`-ს. სადაც HTML აუცილებელია, DOMPurify-ით გაწმინდე.
    14. **პარამეტრიზებული მოთხოვნები.** მომხმარებლის ტექსტი SQL-ში პირდაპირ არ ჩააწებო. გამოიყენე პარამეტრები (`WHERE id = $1`) ან ORM (Prisma, Drizzle).
    15. **CSRF დაცვა.** უცხო საიტმა შენი ღია სესიით შეიძლება ჩუმად გაგზავნოს მოთხოვნა, მაგალითად პაროლის შესაცვლელად. ყველა ცვლილების მოთხოვნას (POST, PUT, DELETE) anti-CSRF ტოკენი და SameSite ქუქი სჭირდება.
    16. **ფაილების ატვირთვის შეზღუდვა.** დაუშვი მხოლოდ კონკრეტული ფორმატები (`.jpg`, `.png`, `.webp`), შიგთავსის მიხედვით და არა მხოლოდ სახელით. დააწესე ზომის ზღვარი (მაგ. **5 MB**) და დაბლოკე გაშვებადი ფაილები (`.exe`, `.sh`, `.html`, სკრიპტიანი `.svg`).
    17. **ფასის სერვერული შემოწმება.** თუ ბრაუზერი სერვერს `price: 49.00`-ს უგზავნის, მომხმარებელს მისი `0.01`-ზე გადაკეთება შეუძლია. ბრაუზერმა მხოლოდ პროდუქტის ID და რაოდენობა უნდა გაგზავნოს, ფასი სერვერმა ბაზიდან უნდა აიღოს, გადახდა კი ხელმოწერილი **Stripe Webhook**-ით დადასტურდეს.

=== "4 · ქსელი, ბაზა, ტრანსპორტი"

    **იცავს გზას მომხმარებლიდან სერვერამდე და ბაზამდე, და აჩერებს ბოტებს.**

    18. **ბაზის დახურვა.** ბაზა პირდაპირ ინტერნეტში არ უნდა იყოს ღია. Supabase-ზე ან PostgreSQL-ზე ყველა ცხრილზე ჩართე **Row-Level Security (RLS)**, რომ თითოეულმა მომხმარებელმა მხოლოდ საკუთარი ჩანაწერები ნახოს.
    19. **სავალდებულო HTTPS.** მთელი საიტი და API მხოლოდ `https://`-ით უნდა მუშაობდეს, `http://` კი ავტომატურად გადამისამართდეს (Vercel და Cloudflare ამას ერთი დაჭერით აკეთებენ).
    20. **მოთხოვნების ლიმიტი.** `/login`-ს, პაროლის აღდგენასა და საჯარო API-ს ლიმიტი დაუწესე (მაგ. **წუთში 5 მცდელობა**, შემდეგ `429 Too Many Requests`). ეს აჩერებს პაროლების მასობრივ გამოცნობას და ბოტების მიერ AI API-ს ბალანსის დაცლას.
    21. **CORS-ის შეზღუდვა.** ავტორიზაციასთან ერთად `Access-Control-Allow-Origin: *` არასდროს დატოვო. მიუთითე მხოლოდ შენი დომენი.
    22. **უსაფრთხოების ჰედერები.** `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` და `Referrer-Policy`.

=== "5 · პაკეტები, მონიტორინგი, გადამოწმება"

    **აპლიკაციის დიდი ნაწილი გარე ბიბლიოთეკებია. ეს ფენა მათ ასუფთავებს და საბოლოო ანგარიშს გაძლევს.**

    23. **საეჭვო აქტივობის ლოგირება.** ჩაიწერე წარუმატებელი შესვლების სერიები, `/admin`-ზე მცდელობები და უჩვეულო პიკები, მაგრამ ლოგში არასდროს ჩაწერო პაროლი, ტოკენი ან ბარათის მონაცემი.
    24. **მოწყვლადი პაკეტების განახლება.** გაშვებამდე გაუშვი `npm audit` ან `pip-audit` და ხარვეზიანი ბიბლიოთეკები განაახლე.
    25. **გამოუყენებელი პაკეტების წაშლა.** vibe coding-ის შემდეგ ხშირად რჩება ექსპერიმენტული ბიბლიოთეკები. ნაკლები კოდი ნაკლებ ხვრელს ნიშნავს.
    26. **სრული რევიუ.** მარტო ერთი ფაილი არ შეამოწმო: ერთად გადახედე ყველა ფენას.
    27. **ავტომატური ტესტები და ანგარიში.** ყოველი გასწორების შემდეგ ტესტები გაუშვი და მოითხოვე ცხრილი: რა იპოვა, რა შეიცვალა, რა დარჩა ღია. მიზანი: **ღია კრიტიკული/მაღალი ხარვეზი = 0**.

## მზა პრომპტი Claude Code-ისთვის

**ნაბიჯი 1.** პროექტის საქაღალდეში ცალკე branch შექმენი, რომ მთავარი კოდი ხელუხლებელი დარჩეს:

```bash
git checkout -b security-audit-prelaunch
```

**ნაბიჯი 2.** პროექტში გაუშვი `claude` და ჩასვი მთლიანი პრომპტი:

```text
You are performing a 100% DEFENSIVE pre-launch security review of MY OWN application codebase before production launch. Do NOT push to remote, do NOT deploy, and do NOT run tests against any external or production server.

Audit the entire repository systematically across all 5 defensive layers and all 27 checks below:

LAYER 1 — IDENTITY & ACCESS
1. Proper Authentication (verified auth provider, MFA readiness for admins, no auth bypass).
2. Password Hashing (bcrypt or Argon2id with unique salts; zero plaintext or weak MD5/SHA1 hashes).
3. Admin Route Lockdown (server-side role checks on every /admin page and admin API route, returning 403 for non-admins).
4. Session Cookie Security (HttpOnly, Secure, SameSite=Strict or Lax on all auth cookies).
5. Expiring One-Time Password Reset Links (short TTL e.g. 15 min, cryptographically random token, invalidated after single use).

LAYER 2 — SECRETS & CONFIG
6. Hide API Keys (zero private API/service keys in client/frontend code or public bundles).
7. Environment Variables (.env in .gitignore; no secret keys prefixed with NEXT_PUBLIC_ or VITE_; validate required env vars at startup).
8. Disable Production Debug Mode (DEBUG=false in prod; generic user-facing error responses; zero leaked stack traces).
9. Check Exposed Files (ensure /.env, /.git/config, /backup.sql, /node_modules/ are never publicly served; return 403/404).
10. Scan Git History for Leaked Secrets (inspect git log/history for accidentally committed API keys, tokens, or .env files).
11. Compromised Key Rotation Checklist (flag any exposed key immediately so I can revoke and rotate it at the provider dashboard).

LAYER 3 — INPUT, QUERIES & PAYMENTS
12. Server-Side Form Validation (validate types, lengths, formats, and required fields on the backend for every endpoint).
13. XSS Protection (escape untrusted user input; flag unsafe innerHTML / dangerouslySetInnerHTML; sanitize rich text if required).
14. Parameterized Queries (verify every SQL/database query uses prepared statements or safe ORM bindings; zero string concatenation).
15. CSRF Protection (verify anti-CSRF tokens + SameSite cookies on all cookie-authenticated state-changing routes).
16. File Upload Restrictions (enforce server-side allow-list of file types/MIME/magic bytes, max file size e.g. 5 MB, block executables).
17. Server-Side Price & Payment Verification (never trust client-sent prices/totals/discounts; calculate prices from server DB and verify signed payment webhooks).

LAYER 4 — NETWORK, DATABASE & TRANSPORT
18. Database Security (private network/least privilege; verify Row-Level Security / RLS policies on all Supabase/Postgres tables).
19. Enforce HTTPS (redirect HTTP to HTTPS; secure cookie/HSTS readiness).
20. Rate Limiting (throttle login, signup, password reset, and public API routes, returning 429 Too Many Requests).
21. Restrict CORS (explicit allow-list of my own domain only; never wildcard * combined with credentials).
22. Security Headers (Content-Security-Policy, Strict-Transport-Security, X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Referrer-Policy).

LAYER 5 — DEPENDENCIES, MONITORING & VERIFICATION
23. Logging & Monitoring (log failed logins, permission denials, and anomalies while strictly redacting passwords, tokens, and secrets).
24. Update Vulnerable Dependencies (run npm audit / pip-audit or equivalent and flag/fix known vulnerable packages).
25. Remove Unused Packages (identify unused dependencies in package.json / lockfile to shrink attack surface).
26. Thorough Cross-Layer Security Review (verify fixes do not break existing app functionality or introduce regressions).
27. Automated Defensive Tests & Final Report (write/run local automated tests verifying the protections hold).

WORKFLOW RULES:
- Phase 1: Produce a prioritized audit table (Check #1-#27 | Status: PASS / FAIL / N/A | Severity | Exact File & Line | Plain-language Risk) BEFORE editing any files.
- Phase 2: Wait for my confirmation, then apply clean, minimal fixes strictly on this branch without changing unrelated code.
- Phase 3: Run the existing test suite plus new defensive security tests locally, and finish with a clear summary report: Total Findings / Fixed / Still Open / Manual Dashboard Actions Required (such as key rotation or hosting settings).
```

!!! tip "რატომ სამი ფაზა"
    პირველ ფაზაში Claude არაფერს ცვლის, მხოლოდ სიას გიწერს: სად რა პრობლემაა. მეორე ფაზაში, შენი თანხმობით, ცალკე branch-ზე მინიმალურ ცვლილებებს აკეთებს. მესამეში ტესტებს უშვებს და ანგარიშს გაძლევს, მათ შორის იმის შესახებ, რა უნდა შეცვალო ხელით პროვაიდერის პანელში (მაგ. გასაღების შეცვლა).

    უფრო ღრმა, დამოუკიდებლად გადამოწმებული აუდიტისთვის → [Security Audit Skill](security-audit-skill.md).

## რას აკეთებს AI აუდიტი და რას ვერა

- **კარგად აკეთებს:** წუთებში პოულობს გავრცელებულ შეცდომებს: დაუცველ `/admin`-ს, ბრაუზერში მოხვედრილ გასაღებს, გამორთულ RLS-ს, მოძველებულ პაკეტებს, გამოტოვებულ ჰედერებს და ბრაუზერიდან აღებულ ფასს.
- **სრულად ვერ ცვლის ადამიანს:** AI შემოწმება 100%-იანი გარანტია არ არის. შეიძლება გამორჩეს რთული ბიზნეს-ლოგიკის ხარვეზი, ჰოსტინგის პანელში არასწორი უფლება ან ცვლილება, რომელიც რომელიმე ფუნქციას არღვევს.

!!! danger "გაშვებამდე"
    თუ აპლიკაცია რეალურ გადახდებს, ფინანსურ, სამედიცინო ან სენსიტიურ პერსონალურ მონაცემებს ეხება, AI აუდიტი პირველ ფილტრად გამოიყენე, მაგრამ გაშვებამდე კვალიფიციური უსაფრთხოების სპეციალისტიც ჩართე.

## შემაჯამებელი ცხრილი

| № | ფენა | შემოწმება | რას იცავს | რით მოწმდება |
| :-: | --- | --- | --- | --- |
| 1 | იდენტობა | ავტორიზაცია + MFA | სხვის ანგარიშში უცხო ვერ შედის | Auth პროვაიდერი + MFA ადმინზე |
| 2 | იდენტობა | პაროლების ჰეშირება | ბაზის გაჟონვისას პაროლები არ იკითხება | bcrypt / Argon2id |
| 3 | იდენტობა | `/admin`-ის ჩაკეტვა | ჩვეულებრივი მომხმარებელი ადმინში ვერ შედის | სერვერზე როლის შემოწმება (403) |
| 4 | იდენტობა | სესიის ქუქიები | სესიის ბილეთს სკრიპტი ვერ იპარავს | HttpOnly + Secure + SameSite |
| 5 | იდენტობა | აღდგენის ბმულის ვადა | ძველი ბმული აღარ მუშაობს | 15 წთ + ერთჯერადი |
| 6 | საიდუმლოებები | API გასაღებების დამალვა | ბრაუზერში გასაღები არ ჩანს | Frontend bundle + სერვერის კოდი |
| 7 | საიდუმლოებები | `.env` ცვლადები | საიდუმლოება Git-სა და კლიენტში არ ხვდება | `.gitignore` + ჰოსტინგის Env Vars |
| 8 | საიდუმლოებები | Debug-ის გამორთვა | შეცდომის ეკრანი შიდა კოდს არ აჩენს | `DEBUG=false` + ზოგადი შეტყობინება |
| 9 | საიდუმლოებები | ღია ფაილები | `/.env`, `/.git/config`, `/backup.sql` დაკეტილია | 403 / 404 |
| 10 | საიდუმლოებები | Git-ის ისტორია | ძველ commit-ებში დარჩენილი გასაღებები ჩანს | Secret Scanning / gitleaks |
| 11 | საიდუმლოებები | გაჟონილი გასაღების შეცვლა | ძველი გასაღები უვარგისი ხდება | Revoke + ახალი გასაღები |
| 12 | მონაცემები | სერვერული ვალიდაცია | ბრაუზერის გვერდის ავლით ცუდი მონაცემი ვერ გადის | Zod / Pydantic |
| 13 | მონაცემები | XSS | კომენტარის სკრიპტი სხვასთან არ ეშვება | Auto-escape / DOMPurify |
| 14 | მონაცემები | პარამეტრიზებული SQL | ტექსტი ბაზის ბრძანებად ვერ იქცევა | `$1` / ORM |
| 15 | მონაცემები | CSRF | უცხო საიტი შენი სახელით ვერაფერს აგზავნის | Anti-CSRF ტოკენი + SameSite |
| 16 | მონაცემები | ფაილების ატვირთვა | მავნე ან უზარმაზარი ფაილი ვერ ხვდება | Allow-list + 5 MB |
| 17 | მონაცემები | ფასის შემოწმება | ფასის 1 ცენტზე გადაკეთება არ მუშაობს | ბაზის ფასი + Stripe Webhook |
| 18 | ქსელი/ბაზა | ბაზის დახურვა + RLS | მომხმარებელი მხოლოდ საკუთარს ხედავს | Supabase RLS + პირადი ქსელი |
| 19 | ქსელი/ბაზა | HTTPS | ტრაფიკი დაშიფრულია | Vercel / Cloudflare redirect |
| 20 | ქსელი/ბაზა | Rate limit | ბოტები პაროლსა და API-ს ვერ ტვირთავენ | 5/წთ → 429 |
| 21 | ქსელი/ბაზა | CORS | უცხო საიტები შენს API-ს ვერ იძახებენ | მხოლოდ შენი დომენი |
| 22 | ქსელი/ბაზა | HTTP ჰედერები | ბრაუზერი უცხო სკრიპტებსა და ჩარჩოებს ბლოკავს | CSP, HSTS, X-Frame-Options, nosniff |
| 23 | მონიტორინგი | ლოგირება | შეტევის მცდელობა დროულად ჩანს | ლოგები პაროლების გარეშე |
| 24 | პაკეტები | მოწყვლადი პაკეტები | ცნობილი ხარვეზები სწორდება | npm audit / pip-audit / Dependabot |
| 25 | პაკეტები | ზედმეტი პაკეტები | მცირდება რისკის ზედაპირი | `package.json`-ის წმენდა |
| 26 | გადამოწმება | სრული რევიუ | 5-ვე ფენა ერთად მოწმდება | Claude Code-ის 3-ფაზიანი პრომპტი |
| 27 | გადამოწმება | ტესტები და ანგარიში | მტკიცდება, რომ გასწორება მუშაობს | ლოკალური ტესტები + Open = 0 |

## სასარგებლო ბმულები

- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — ვებ-უსაფრთხოების საერთაშორისო სტანდარტი
- [Supabase Row-Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Vercel Environment Variables](https://vercel.com/docs/projects/environment-variables)
- [Stripe Webhooks](https://docs.stripe.com/webhooks)
- [Cloudflare SSL / HTTPS](https://developers.cloudflare.com/ssl/)
