---
tags:
  - ბმულები
---

# ბმულები

ფორმატი: `- [სახელი](url) — რატომ შევინახე #ტეგი`

## AI / Claude

- [Claude Plugins Official](https://github.com/anthropics/claude-plugins-official) — Anthropic-ის ოფიციალური პლაგინების კატალოგი #claude
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) — MCP-სერვერების დიდი სია ([ვებ-ვერსია](https://glama.ai/mcp/servers)) #mcp
- სრული სია → [ai/claude-40-repos.md](ai/claude-40-repos.md)
- AI ინსტრუმენტების კრებული → [ai/ai-tools.md](ai/ai-tools.md)
- [Security Audit Skill](https://github.com/cloudflare/security-audit-skill) — Cloudflare-ის სქილი კოდის უსაფრთხოების აუდიტისთვის, დაწვრილებით → [ai/security-audit-skill.md](ai/security-audit-skill.md) #claude #უსაფრთხოება

## GIS / QGIS

- [GIS GEORGIA](https://sites.google.com/view/gisgeo) — ქართული GIS საიტი, ფაილები და მასალები #gis
- [Worldview](https://chromewebstore.google.com/detail/worldview/aflbpeobpgdpibcfhkkjhaonbbpkmefg) — Chrome-ის გაფართოება Esri UK-სგან: ყოველ ახალ ჩანართზე მსოფლიოს ლამაზი ადგილის სატელიტურ სურათს აჩვენებს #gis #სატელიტი #chrome
- [QGIS.GE Launcher](https://chromewebstore.google.com/detail/qgisge-launcher-%E2%80%94-quick-l/jgkiimlahompefhiafnopccehdbmcego) — Chrome-ის გაფართოება: qgis.ge-ის საიტები და GitHub-ის რეპოები ერთი დაჭერით, ხელსაწყოთა ზოლიდან; სია რედაქტირებადია, თვალთვალის გარეშე ([GitHub](https://github.com/GIS-GEORGIA/qgis-ge-launcher)) #gis #qgis #chrome

## OSINT / GEOINT

- [OSINTEL](https://osintel.ge/) — ქართული OSINT/GEOINT სასწავლო პლატფორმა: მისიები და პრაქტიკული დავალებები ლოკაციის იდენტიფიკაციაზე, ანალიტიკასა და გამოძიებაზე #osint #geoint #სასწავლო

## ვიდეო / მედია

- [GetClip](https://getclip.cc/ka/) — ვიდეოს გადმოწერა YouTube-იდან, TikTok-იდან, Instagram-იდან, Facebook-იდან, X-იდან, Twitch-იდან და სხვა საიტებიდან: HD, 4K და MP3, უფასოდ და რეგისტრაციის გარეშე #ვიდეო #გადმოწერა

## წიგნები / ბიბლიოთეკები

- [Anna's Archive](https://annas-archive.is/) — წიგნების, სახელმძღვანელოებისა და სამეცნიერო სტატიების საძიებო კატალოგი; „ჩრდილოვანი ბიბლიოთეკების“ (LibGen, Z-Library, Sci-Hub და სხვ.) აგრეგატორი #წიგნები #pdf
- [Shadow Libraries → Anna's Archive](https://shadowlibraries.github.io/DirectDownloads/AnnasArchive/) — გზამკვლევი Anna's Archive-ზე: მოქმედი მისამართები (mirror-ები) და პირდაპირი გადმოწერის ინსტრუქცია #წიგნები

!!! warning "დომენები ხშირად იცვლება"
    Anna's Archive-ის მისამართი პერიოდულად იცვლება და ყალბი ასლებიც არსებობს. თუ ბმული არ მუშაობს ან საეჭვოდ გამოიყურება, მოქმედი მისამართი Shadow Libraries-ის გვერდზე გადაამოწმე. არაფერი გადმოწერო, რაც `.exe` ან სხვა პროგრამაა.

## უსაფრთხოება / პაროლები

- [Dazy](https://github.com/AleMizandari/Dazy) — source-available (არაკომერციული, PolyForm Noncommercial 1.0.0) WAF და reverse proxy Rust-ზე, Cloudflare Pingora-ს ბაზაზე: SQLi/XSS/SSRF/Log4Shell ამოცნობა, bot detection (JA3/JA4), DDoS დაცვა kernel-ში (nftables), PoW challenge, rate limiting, cache #უსაფრთხოება #waf #rust

    ??? note "კოდის მოკლე მიმოხილვა (2026-12-07)"
        **ხარისხი მაღალია:** სუფთა, ძალიან კარგად დოკუმენტირებული Rust (~55k ხაზი, 11 crate), გააზრებული კონკურენტულობა (atomic CAS, striped მრიცხველები, bounded ქეშები) და ტესტირებადი დიზაინი. პიპლაინი სწორი რიგითაა: shield → კლიენტის იდენტიფიკაცია → challenge → rules → rate limit → content inspection.

        **გასათვალისწინებელი:**

        - ამოცნობის ბირთვი (`waap` crate) [open-appsec](https://github.com/openappsec/openappsec)-ის WAAP ენჯინის **Rust-port-ია** (Apache-2.0) და მისსავე მოდელს კითხულობს — NOTICE-ში პატიოსნად წერია. ორიგინალურია Rust-ზე გადაწერა, monotonic gradient-boosted trees, DDoS shield, bot/sensor და proxy-ინტეგრაცია.
        - გამოცხადებული ციფრები (≈99% ამოცნობა, <0.1% false positive) dataset-სა და მგრძნობელობაზეა დამოკიდებული; რეპოს „ჭირვეულ“ benchmark-ზე false positive ~16%-მდე ადის.
        - ლიცენზია **არაკომერციულია** — კომერციული გამოყენება აკრძალულია.
- [12 რეპო AI-ით დაწერილი კოდის შესამოწმებლად](ai/security-repos.md) — Strix, Trivy, Nuclei, Semgrep, TruffleHog და სხვა, ერთ გვერდზე #უსაფრთხოება #github
- [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) — Claude Code-ის 83 skill bug hunting-ისა და red-team სამუშაოსთვის, დაწვრილებით → [ai/security-repos.md](ai/security-repos.md#დამატებით-bug-bounty-სთვის) #claude #უსაფრთხოება #bugbounty
- [Bitwarden](https://chromewebstore.google.com/detail/bitwarden-password-manage/nngceckbapebfimnlniiiahkandclblb) — ღია კოდის პაროლების მენეჯერი: ძლიერი პაროლების გენერაცია, დაშიფრული საცავი, სინქრონიზაცია ყველა მოწყობილობაზე, passkey-ები და 2FA; პირადი გამოყენებისთვის უფასოა ([bitwarden.com](https://bitwarden.com/)) #უსაფრთხოება #პაროლები #chrome

## Linux

- [Tetheron](https://github.com/tetheron/tetheron) — Android ტელეფონის Linux-დესკტოპთან დაკავშირება შენივე ქსელით (ანგარიშისა და შუამავალი სერვერის გარეშე): შეტყობინებები, SMS/MMS, ზარები, ფაილები, clipboard და ეკრანის mirror-ი. Microsoft Phone Link-ის ანალოგი Linux-ისთვის #linux #android
- [TwinDesk](tools/twindesk.md) — software KVM: ერთი მაუსი/კლავიატურა რამდენიმე კომპიუტერსა და ტელეფონზე (Win/Mac/Linux/Android), ქართული გზამკვლევით #linux #ხელსაწყოები

## სხვა
