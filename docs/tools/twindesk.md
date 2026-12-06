---
tags:
  - ხელსაწყოები
  - linux
  - android
---

# TwinDesk — ერთი მაუსი და კლავიატურა ყველა ეკრანზე

!!! info "წყარო"
    [Google Doc](https://docs.google.com/document/d/18PNoDTjy85m5OvrTFHyFirmXa1QBnV1EIjz7Cx6CVRY/edit) · გზამკვლევი არაკოდერებისთვის · შენახულია: 2026-12-06

!!! warning "გადმოწერა მხოლოდ ოფიციალური წყაროდან"
    TwinDesk ხელმოუწერელი აპია (დამოუკიდებელი ავტორი). ფაილი გადმოწერე **მხოლოდ** [GitHub Releases](https://github.com/InukaAsith/TwinDesk/releases/latest)-დან და არა უცხო საიტებიდან. რეპო: [InukaAsith/TwinDesk](https://github.com/InukaAsith/TwinDesk) (GPL-3.0). ოფიციალური საიტი: [twin-desk.vercel.app](https://twin-desk.vercel.app).

## მოკლე ლექსიკონი

პროგრამული KVM
:   აპი, რომელიც ერთ მაუსსა და კლავიატურას რამდენიმე კომპიუტერს შორის ანაწილებს, კაბელების გადართვის გარეშე.

Peer-to-Peer
:   მოწყობილობები პირდაპირ ესაუბრებიან ერთმანეთს (Wi-Fi, USB, Bluetooth), შუამავალი ღრუბლის გარეშე.

TLS / AES-256-GCM
:   დაშიფვრა, რომელშიც იფუთება მაუსის მოძრაობა, აკრეფილი ტექსტი და ფაილები, რომ ქსელში სხვამ ვერ წაიკითხოს.

ხელმოუწერელი აპი
:   ავტორს არ გადაუხდია Apple-ის ან Microsoft-ის წლიური ლიცენზია, ამიტომ პირველ გაშვებაზე გაფრთხილება ჩნდება. ვირუსს არ ნიშნავს.

FullKVM (Professional)
:   Windows-ის უფასო გაფართოებული ვერსია — სისტემურ სერვისად მუშაობს და დაბლოკილ ეკრანზეც მოქმედებს.

Wireless Debugging
:   Android-ის პარამეტრი, რომელიც კომპიუტერს ტელეფონის ეკრანის, აპებისა და კამერის უსადენოდ მართვის უფლებას აძლევს.

Tailscale
:   უფასო პროგრამა, რომელიც სახლის კომპიუტერსა და გარე ლეპტოპს ინტერნეტით ისე აკავშირებს, თითქოს ერთ Wi-Fi-ზე იყვნენ.

## რა არის და როგორ მუშაობს

მაგიდაზე რამდენიმე მოწყობილობა (Windows, MacBook, Android) ერთ სამუშაო სივრცედ ერთიანდება. კურსორს ერთი ეკრანის კიდიდან გაიყვან და ის მეორე კომპიუტერზე გადადის, კლავიატურაც იქ იწყებს წერას. დაკოპირებულ ტექსტს ან სქრინშოტს პირდაპირ მეორე მანქანაზე სვამ, ფაილებს მაუსით გადაათრევ, აპს ცალკე ფანჯარაში ხსნი, Android-ის ზარებსა და შეტყობინებებს კომპიუტერიდან პასუხობ, კამერას კი Zoom/Meet-ში იყენებ.

- **100% უფასო** (GPL-3.0): არც რეგისტრაცია, არც ბარათი, არც ღრუბელი.
- **10-მდე მოწყობილობა** ერთდროულად.
- სწრაფი **Rust UDP (tdv2)** არხი — კურსორი რბილად დადის.

## დაყენება

=== "Windows 10/11"

    GitHub Releases-ზე სამი უფასო ვარიანტია:

    - **Professional (FullKVM) — რეკომენდებული:** სისტემური სერვისი (ადმინის უფლებით). კურსორი არ იყინება Lock Screen-ზე, UAC-ფანჯარაზე და Ctrl+Alt+Del-ზე; კომპიუტერს ტელეფონის თითის ანაბეჭდით/Face ID-ით განბლოკავ.
    - **Standard (x64/ARM64):** მომხმარებლის რეჟიმი, სწრაფი დაყენება. კურსორი ჩერდება UAC-ფანჯრის ამოვარდნისას.
    - **Portable (.exe):** დაუყენებლად გაშვებადი, დასატესტად.

    პირველ გაშვებაზე Firewall-ს დააჭირე **Allow**. წესი ყველა პროფილზე (Public-ზეც) ემატება, ამიტომ უცხო კაფეს Wi-Fi-ზე აპი ჯობს დახურო. **Windows on ARM**-ზე მაუსი/ფაილები/clipboard მუშაობს, ვირტუალური ეკრანი (Extend) — ჯერ არა.

=== "macOS 13+"

    **გზა A — Homebrew (ყველაზე სუფთა):**

    ```sh
    brew install --cask inukaasith/twindesk/twindesk
    ```

    ამ გზით კარანტინის შეტყობინება ხშირად საერთოდ არ ჩნდება.

    **გზა B — .dmg (ტერმინალის გარეშე):** Releases-დან გადმოწერე `arm64.dmg` (Apple Silicon: M1–M4) ან `x64_Intel.dmg`, გახსენი და ხატულა გადაათრიე `Applications`-ში.

    **3 აუცილებელი უფლება** (System Settings › Privacy & Security): `Screen Recording`, `Accessibility`, `Input Monitoring`. ამის გარეშე კურსორი და კლავიატურა არ იმუშავებს.

=== "Linux"

    x86_64 და ARM64. ყველაზე მარტივი — `.AppImage` (დაუყენებლად). Ubuntu/Debian-ზე:

    ```sh
    sudo apt install ./TwinDesk-*.deb
    ```

    NixOS:

    ```sh
    nix run github:InukaAsith/TwinDesk
    ```

    **Wayland:** დაყენების შემდეგ ერთხელ გამოდი და თავიდან შედი (Logout/Login), რომ `input` ჯგუფის უფლება ჩაირთოს. ფაილების გარეთ გადათრევა და აპების სხვა მანქანაზე ცალკე ფანჯარაში გახსნა ამ ეტაპზე მხოლოდ **Xorg (X11)**-ზე მუშაობს; X11-ის ვირტუალური ეკრანი NVIDIA-ს დრაივერზე მხარდაჭერილი არ არის.

## ხელმოუწერელი აპის გაფრთხილებები

=== "macOS — Gatekeeper"

    - **„developer cannot be verified“:** System Settings › Privacy & Security, ჩამოსქროლე და TwinDesk-ის გვერდით დააჭირე **Open Anyway**, შეიყვანე პაროლი.
    - **„TwinDesk is damaged“:** ფაილი დაზიანებული არ არის — macOS-მა კარანტინის ეტიკეტი მიაკრა. ტერმინალში:

    ```sh
    xattr -dr com.apple.quarantine /Applications/TwinDesk.app
    ```

=== "Windows — SmartScreen"

    - **SmartScreen (ლურჯი ფანჯარა):** `More info` → `Run anyway`.
    - **Defender-ის ცრუ განგაში** (მაგ. `Wacatac.B!ml`): დარწმუნდი, რომ ფაილი ოფიციალური Releases-დანაა, შემდეგ დაუშვი Protection history-დან.

    !!! danger "Windows 11 Smart App Control — არ გამორთო დაუფიქრებლად"
        ეს მკაცრი დაცვა ხელმოუწერელ აპს ბლოკავს და „Run anyway“ ღილაკს საერთოდ არ გაძლევს. მისი გამორთვა **შეუქცევადია**: ხელახლა ჩართვა მხოლოდ Windows-ის სრული გადაყენებით შეიძლება. თუ ეს დაცვა მნიშვნელოვანია, TwinDesk სხვა მოწყობილობაზე დატესტე ან დაელოდე ხელმოწერილ ვერსიას.

## დაწყვილება (6-ნიშნა TLS კოდი)

1. ორივე მოწყობილობა ერთ Wi-Fi-ზე (ან USB/Bluetooth).
2. გახსენი TwinDesk ორივეგან — თავად პოულობს მეზობელს (UDP პორტი 47801), ან QR კოდი დაასკანერე.
3. `Pair` — ორივე ეკრანზე **6-ნიშნა კოდი** გამოჩნდება.
4. შეადარე: თუ ემთხვევა, დაადასტურე ორივე მხარეს. მოწყობილობები სამუდამოდ დამახსოვრდება.

- **ავტო-ბლოკი:** 10 წუთში 5 არასწორი მცდელობა → ბლოკი; დაუდასტურებელი კავშირი 70 წამში იხურება.
- **დაშიფვრა:** TLS არხი (TCP 47800), მაუსი/კლავიატურა AES-256-GCM-ით (tdv2 UDP), ფაილები SHA-256 შემოწმებით. `fxPlain` გადამრთველი ფაილებს დაუშიფრავად გზავნის — ჩვეულებრივ გამორთული დატოვე.
- **ტოკენების ნიუანსი:** დაწყვილების გასაღებები უბრალო ფაილებადაა (`%APPDATA%\MacShare`, `~/Library/Application Support/MacShare`, `~/.config/MacShare`), და არა Keychain/Credential Manager-ში. საჯარო კომპიუტერი არ დააწყვილო.
- **ერთადერთი გარე კავშირი:** ტელემეტრია არ აქვს; მხოლოდ GitHub-ზე ვერსიის შემოწმება, რომელიც გამოირთვება (General › Updates).

## ტელეფონის მიერთება

=== "Android"

    APK პირდაპირ [Releases](https://github.com/InukaAsith/TwinDesk/releases/latest)-დან (Play Store-ში არ არის).

    - **დონე 1 (Android 10+):** ფაილები, clipboard, ფოტოები, ზარებზე პასუხი, SMS და შეტყობინებები (WhatsApp, Instagram, Telegram). *Windows ვერ გაუშვებს შემოსული ზარის ხმას Bluetooth-ყურსასმენში — გამოიყენე დინამიკი ან კაბელიანი.*
    - **დონე 2 (Android 11+, `-full.apk` + Wireless Debugging):** ეკრანის გაზიარება, აპები ცალკე ფანჯარაში, მართვა მაუსით/კლავიატურით, კამერა (720p–4K) ვიდეოზარებში (`TwinDesk Camera`).

    **Wireless Debugging:** Settings › About phone → `Build number`-ს 7-ჯერ დააჭირე → Developer options → ჩართე `Wireless debugging` → `Pair device with pairing code`. **Xiaomi/Redmi/POCO:** დამატებით ჩართე `USB debugging (Security settings)`, თორემ ეკრანს ნახავ, მაგრამ მაუსით ვერ მართავ. Android 13+-ზე, თუ გადამრთველი დაბლოკილია: Settings › Apps › TwinDesk › ⋮ → `Allow restricted settings`.

=== "iPhone / iPad (iOS 16+)"

    - **გზა 1 — Web (0 ინსტალაცია):** ერთ Wi-Fi-ზე Safari-ში გახსენი `http://twindesk.local` → Share → `Add to Home Screen`. ეკრანის გაზიარება (iPad-ზე Apple Pencil-იც), ფაილები, clipboard, მართვა, კამერა/მიკ. ბონუსი: Windows/Linux ავტომატურად ხდება **AirPlay მიმღები**.
    - **გზა 2 — Native (.ipa, ~4.3 MB):** [AltStore](https://altstore.io)/[SideStore](https://sidestore.io) ან PC-ის `Install on iPhone`, უფასო Apple ID-ით. უფასო ID ყოველ 7 დღეში refresh-ს ითხოვს.

    !!! note "რას ვერ აკეთებს iPhone (Apple-ის აკრძალვა)"
        iOS-ის გამო ვერც TwinDesk და ვერც სხვა აპი ვერ პასუხობს ზარებს კომპიუტერიდან, ვერ სინქრონიზებს SMS/iOS შეტყობინებებს, ვერ იღებს წვდომას მთელ მეხსიერებაზე და ვერ გადაიყვანს მაუსს iPhone-ის ეკრანზე.

## ყოველდღიური გამოყენება

- **საერთო clipboard** (ტექსტი + 10 MB-მდე სურათი): `Win+Shift+S` Windows-ზე → `Cmd+V` Mac-ზე. პაროლების მენეჯერების დაკოპირებულ პაროლებს ავტომატურად ტოვებს.
- **ფაილები / TwinDesk Drive:** გადაათრიე კიდეზე, ან `Ctrl+Alt+C` / `Ctrl+Alt+V`. fx2 პარალელურად 16 ფაილამდე გადასცემს. ერთი საქაღალდის მუდმივი სინქრონისთვის — TwinDesk Drive.
- **აპი ცალკე ფანჯარაში / ReZume:** აპი მეორე მანქანაზე ცალკე ფანჯარაში; `Right Ctrl` (Win) / `Right Cmd` (Mac) — ფანჯარას მეორე კომპიუტერზე გადაათრევ. ReZume ბრაუზერის ჩანართს/ვიდეოს ერთი კლიკით გადასცემს.
- **ავარიული დაბრუნება:** `Ctrl+Alt+Cmd+Esc` — კურსორი მთავარ ეკრანზე ბრუნდება.

!!! warning "გულწრფელი რეალობა — ჯერ ახალგაზრდა პროექტია"
    TwinDesk ~7 კვირისაა (დაიწყო 2026 ოქტომბერში), ძირითადად ერთი დამოუკიდებელი დეველოპერი ავითარებს. განახლებები სწრაფია, მაგრამ ~45 ღია ხარვეზია:

    - Windows-ის Sleep/Wake-ის შემდეგ კლავიატურამ შეიძლება კავშირი დაკარგოს.
    - Mac↔Android Wi-Fi ზოგ მოწყობილობაზე ~20–22 წუთში წყდება (სცადე USB).
    - clipboard-ის დროებითი შეფერხება, macOS-ზე ფოკუსის ხარვეზი, Wayland-ზე fractional scaling-ის ბუნდოვანება.
    - აპი ცალკე ფანჯარაში მუშაობს ორ მოწყობილობას შორის, არა მთელ 10-მოწყობილობიან ქსელში.

    კრიტიკულად შეუფერხებელი გარემოსთვის გაითვალისწინე, რომ აქტიურად განვითარებადი პროექტია; პერიოდულად განაახლე.

## Wi-Fi-ის გარეთ — Tailscale

TwinDesk ღრუბელს არ იყენებს, ამიტომ ჩვეულებრივ მოწყობილობები მხოლოდ ერთ ქსელში ხედავენ ერთმანეთს. გარედან კავშირისთვის ყველაზე მარტივი უფასო გზა — **Tailscale**:

1. [tailscale.com/download](https://tailscale.com/download) — დააყენე ორივე მოწყობილობაზე.
2. ორივეგან შედი **ერთსა და იმავე ანგარიშში** (Google/Apple/Microsoft/GitHub).
3. ჩართე — თითოეული მიიღებს პირად `100.x.x.x` მისამართს.
4. დააკოპირე სახლის კომპიუტერის `100.x.x.x` და ჩასვი გარე მოწყობილობის TwinDesk-ის ხელით დაკავშირების ველში.

```sh
tailscale ip -4
```

TwinDesk-ის TLS დაშიფვრა Tailscale-ის გვირაბშიც სრულად მოქმედებს. გამოცდილებისთვის არსებობს არასავალდებულო self-hosted `relay/twindesk-relay.js` (Node 16+, პორტი 47100), ნაგულისხმევად გამორთული.

## Cheat-sheet

| თემა | მოქმედება | ნიუანსი |
| --- | --- | --- |
| გადმოწერა | [GitHub Releases](https://github.com/InukaAsith/TwinDesk/releases/latest) | უფასო, ანგარიშის გარეშე |
| Windows | FullKVM + Firewall Allow | Standard ჩერდება UAC/Lock-ზე |
| macOS | `brew install --cask inukaasith/twindesk/twindesk` | 3 უფლება Privacy & Security-ში |
| Linux | `sudo apt install ./TwinDesk-*.deb` | drag/app-windows → Xorg |
| Mac გაფრთხილება | `xattr -dr com.apple.quarantine /Applications/TwinDesk.app` | ან Open Anyway |
| Win გაფრთხილება | SmartScreen: More info → Run anyway | Smart App Control არ გამორთო! |
| დაწყვილება | Pair → 6-ნიშნა კოდი | 5 შეცდომა = 10 წთ ბლოკი |
| Android | Build number ×7 → Wireless debugging | Xiaomi: USB debugging (Security) |
| iPhone | `http://twindesk.local` ან AltStore | iOS ბლოკავს ზარებს/SMS/მაუსს |
| კონტროლი | დაბრუნება `Ctrl+Alt+Cmd+Esc` | ფანჯარა: Right Ctrl/Cmd |
| Wi-Fi-ის გარეთ | Tailscale, ერთი ანგარიში, `100.x.x.x` | პირადი გვირაბი + TLS |
