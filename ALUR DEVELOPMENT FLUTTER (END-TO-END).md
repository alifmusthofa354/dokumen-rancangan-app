# 🚀 ALUR DEVELOPMENT FLUTTER (END-TO-END) v6.0
*The Ultimate Enterprise-Grade SOP (Final Edition)*

**🧭 GAMBARAN BESAR (BIG PICTURE)**
Pre-Dev (Kapasitas & Spike) ➔ Bootstrapping (Scaffolding & Policy) ➔ Core Infra (Double Safety Net & DB) ➔ Foundation (Auth, Idle Lock, Lifecycle) ➔ Feature Dev (Strict Checklist & DB Migration) ➔ Hardening (Size Opt & Image Compress) ➔ QA (Docker Golden Test) ➔ CI/CD (Selective Matrix & Branch Protection) ➔ Post-Release (SLA & Deprecation Plan).

---

### 📋 PHASE 0 — PRE-DEVELOPMENT
**Tujuan:** Menyelaraskan bisnis, mitigasi risiko, dan menetapkan kapasitas tim.

*   **Requirement Gathering:** Definisikan MVP dan batasan fitur.
*   **UI/UX Design (Figma):** Termasuk definisi state: *Idle, Loading, Error, Empty, Success*. **(Pastikan asset branding sudah FINAL sebelum masuk Phase 1).**
*   **API Contract Definition:** Berdasarkan dokumen OpenAPI/Swagger.
*   **Architecture & Tech Stack Decision:** Pilih **satu** DI (Riverpod * atau GetIt+BLoC). Pilih Local DB (Isar/Hive/Drift).
*   **Database Schema Design:** Relasi entitas dan strategi caching.
*   **Risk Assessment & Technical Spike:** *Timebox* riset (1-2 hari) untuk integrasi baru (Payment, WebRTC) agar estimasi tidak meleset.
*   **Estimation & Capacity Planning:** Definisikan *Story Point*, kapasitas tim per sprint, dan timeline kasar. Tanpa ini, *scope creep* tak terkendali.
*   **Version Control & DoD:** Tetapkan *branching strategy* (Gitflow) dan kapan suatu fitur dianggap "Selesai" (*Definition of Done*).
*   **Analytics Event Schema:** Definisikan *naming convention* sejak awal (e.g., `category_action_object`) agar data tidak berantakan di masa depan.

---

### 🧱 PHASE 1 — INITIALIZATION & BOOTSTRAPPING
**Tujuan:** Membangun *scaffolding*, branding final, dan menegakkan disiplin repo.

*   **Project Initialization:** `flutter create` dengan struktur Clean Architecture.
*   **Branding Setup:** Generate `flutter_native_splash` & `flutter_launcher_icons`. *(Caveat: Jangan gunakan asset placeholder. Tunggu sampai desainer memberikan asset FINAL untuk menghindari konflik native files di tengah jalan).*
*   **Environment Configuration:** Gunakan `--dart-define-from-file=config.json` atau inject dari CI. **Jangan gunakan `.env`**.
*   **`pubspec.lock` Commit Policy:** Untuk aplikasi, **wajib commit `pubspec.lock`** ke VCS untuk menjamin *reproducible build*.
*   **Static Analysis & Pre-commit Hook:** Terapkan `very_good_analysis`. Setup *pre-commit hook* untuk `dart format` dan `dart fix --apply`.
*   **Design System & Theming:** Abstraksi warna, *typography*, dan *spacing`.
*   **Routing & Deep Link Setup:** Definisi path dan base parsing untuk Deep Link. *(Catatan Backend: iOS wajib host file `apple-app-site-association` di server dengan SSL valid, jika tidak akan fallback ke browser).*
*   **State & DI Setup:** Inisialisasi *ProviderContainer* atau *Service Locator*.
*   **Base Dependencies Setup:** Daftarkan paket utama di `pubspec.yaml` *(Penginstansiasi objeknya dilakukan di Phase 2).*

---

### ⚙️ PHASE 2 — CORE INFRASTRUCTURE
**Tujuan:** Membangun lapisan bawah, *error boundary*, dan arsitektur error modern.

*   **Network Layer (Dio Setup):** Base instance ➔ Interceptors (Logging, Auth, Error Mapping).
*   **Connectivity Checker:** Gunakan `internet_connection_checker_plus` + fallback *retry logic* di Dio (bukan `connectivity_plus` yang hanya cek *interface*).
*   **Security Layer:**
    *   Setup `flutter_secure_storage`. *(Catatan Android: Di API < 23, enkripsi lebih lemah. Wajib tetapkan `minSdkVersion` dengan sadar dan dokumentasikan risikonya).*
    *   **Certificate Pinning:** **Wajib (Mandatory)** untuk app Fintech/Healthcare/B2B. Skip hanya untuk MVP non-kritis.
    *   **Device Integrity:** Pertimbangkan `play_integrity_api` (Android) & `DeviceCheck` (iOS) untuk deteksi emulator/root/jailbreak jika menangani token sensitif.
*   **Local Database Setup:** Inisialisasi DB + **Database Migration Strategy** (e.g., `Drift migrations` / `Isar schema versions`) agar update app tidak *crash* user lama.
*   **Error Handling System (Modern Double Safety Net):**
    *   *Catatan: Sejak Flutter 3.3, `runZonedGuarded` tidak lagi direkomendasikan untuk membungkus `runApp()` karena masalah *zone-mismatch*.*
    *   Gunakan pemisahan ini di `main.dart`:
        1. `FlutterError.onError` (Menangkap error *synchronous* di *widget tree*).
        2. `PlatformDispatcher.instance.onError` (Menangkap error *asynchronous* di luar *widget tree*).
*   **Modern Result Type:** Ganti `Either<Failure, T>` (dari `fpdart`/`dartz`) dengan **Dart 3 `sealed class`** native (e.g., `sealed class Result<T> { case Success, case Failure }`). Lebih ringan, zero dependency, dan *type-safe*.
*   **Monitoring Setup (Crashlytics):** SDK di-*attach* sekarang agar *stack trace* staging tercatat.
*   **Logging System & Base UI Components:** Wrapper logger + Komponen *stateless* umum.

---

### 🏗️ PHASE 3 — FOUNDATION FEATURES
**Tujuan:** Membangun *flow* kritis, keamanan sesi, dan manajemen siklus hidup OS.

*   **Authentication Flow:** Login/Register/Logout + **Token Refresh Concurrency Lock**.
*   **Biometric Authentication:** Setup `local_auth` (Fingerprint/Face ID) untuk kategori keamanan tinggi.
*   **Session Timeout / Idle Lock:** Implementasi timer untuk meng-*expire* sesi setelah X menit tidak aktif. Ini *Foundation Feature* wajib untuk Fintech/Enterprise, jangan di-*bolt-on* belakangan.
*   **Route Guards & Redirection:** Logic redirect berdasarkan `authStatus`.
*   **App Lifecycle Handling:** Implementasi `WidgetsBindingObserver` untuk *pause* network saat background, *refresh* saat resume.
*   **State Restoration Strategy:** Jangan gunakan `RestorationMixin` (sudah *deprecated*/tidak stabil di Flutter 3.10+ untuk *background kill* iOS). Gunakan **`PageStorage` + custom serialization** (`json.encode` ke *local storage*) untuk menyimpan posisi *scroll* dan state terakhir.
*   **Push Notification (FCM):** Permission, token registrasi, payload routing.
*   **In-App Update Setup:** Integrasi Play Core / AppStoreKit.
    *   *Forced Update:* Blokir user (untuk *breaking API change*).
    *   *Flexible Update:* Download background, user tetap bisa pakai (untuk fitur tambahan).
*   **Onboarding & Main Navigation Shell:** Sequence page + *BottomNavigationBar*.

---

### 🔄 PHASE 4 — FEATURE DEVELOPMENT (Siklus Iteratif + Strict Checklist)
**Tujuan:** Membangun fitur bisnis dengan kualitas PR yang sangat tinggi.

**1. Domain Layer:** Entity ➔ Repository Interface ➔ Use Case.
**2. Data Layer:** Model DTO (code gen) ➔ Data Sources ➔ Repository Implementation.
**3. Presentation Layer:** State/Notifier ➔ Screen & Widgets.
**4. Shift-Left Testing:** Unit Test & Widget Test (Gunakan **`mocktail`** untuk menghindari konflik code gen).

**5. STRICT PR CHECKLIST (Wajib centang sebelum merge):**
*   [ ] Apakah semua state (loading/error/empty/success) sudah di-handle?
*   [ ] Apakah ada **Hardcoded Secret**? *(Severity: BLOCKER).*
*   [ ] Apakah ada **Hardcoded UI String**? *(Severity: WARNING - pindahkan ke l10n).*
*   [ ] Apakah error state punya pesan yang **Human-Readable**?
*   [ ] Apakah **Analytics Event** sudah didefiniskan sesuai schema?
*   [ ] Apakah widget di-*dispose* dengan benar?
*   [ ] **Apakah perubahan ini butuh Database Migration?** *(Jika ada field baru di Isar/Drift dan lupa migration, app user lama akan crash).*
*   [ ] **Apakah UI sudah di-test di layar kecil (360dp)?** *(Banyak device low-end di Indonesia yang overflow di layout emulator).*

---

### 🛡️ PHASE 5 — SCALING & HARDENING
**Tujuan:** Meningkatkan resiliensi, mengamankan memori, dan mengoptimalkan ukuran/payload.

*   **Offline-First / Cache Strategy:** Fallback ke Local DB. Tampilkan banner offline.
*   **Background Task / Workmanager:** *(Caveat iOS: `workmanager` sangat terbatas ~30 detik dan tidak dijamin jalan). Gunakan `background_fetch` + *Silent Push* sebagai fallback, atau terapkan arsitektur *deferred sync* saat app kembali foreground.*
*   **Advanced Error Recovery:** *Retry logic* dan *Pull-to-Refresh*.
*   **Feature Flags / Remote Config:** A/B testing dan *kill switch* tanpa rilis ulang.
*   **Image Handling:**
    *   **Cache Limiting:** `cached_network_image` wajib set `maxCacheObjects` dan `maxCacheSize` (cegah OOM di *low-end*).
    *   **Client-Side Compression:** Wajib kompres gambar di client (e.g., `flutter_image_compress`) sebelum upload ke server untuk hemat kuota dan storage.
*   **App Size Optimization:** Implementasi `--split-debug-info`, `--tree-shake-icons`, dan *deferred loading*. *(Catatan: File `.symbols` hasil obfuscate wajib diarsipkan per versi di S3/Artifacts supaya stack trace Crashlytics bisa di-decode kapan saja).*
*   **Responsive & Adaptive UI:** *Breakpoints* via `LayoutBuilder`.
*   **Accessibility (a11y) & i18n:** WCAG Contrast, `Semantics`, dan arb files.
*   **Privacy & Compliance (PDP/GDPR):** Consent banner, *analytics opt-out*, *App Privacy Label*.
*   **Security Audit:** Cek *hardcoded secret*, log sensitif, aktifkan `--obfuscate`.

---

### 🧪 PHASE 6 — QUALITY ASSURANCE
**Tujuan:** Validasi otomatis dengan pipeline efisien dan lingkungan yang konsisten.

*   **Test Data Strategy:** Sediakan *Mock Server* (Mockoon) atau *Fixture Files*, jangan bergantung ke backend real.
*   **Golden Tests (Screenshot Tests):** Untuk deteksi *visual regression*.
    *   *(Caveat: Golden test sangat sensitif terhadap font rendering per OS. Baseline macOS akan *fail* di Linux CI).*
    *   **Solusi:** Gunakan `golden_toolkit` + load font eksplisit, dan **wajib jalankan di Docker container yang konsisten** (e.g., `cirrusci/flutter`), atau gunakan package *platform-agnostic* seperti `alchemist`.
    *   *Aturan:* Generate baseline `--update-goldens` di lokal sekali, lalu commit ke repo.
*   **Automated Accessibility Test:** Gunakan `SemanticsChecker`.
*   **Integration Test:** Alur end-to-end melewati beberapa screen.
*   **Performance & Memory Check:** DevTools (Eliminasi *rebuild*, wajib `const`, *Lazy Loading*, cek *Stream dispose*).
*   **Strict Pipeline Order (Murah ke Mahal):** `Static Analysis` ➔ `Unit/Widget Test` ➔ `Golden Test` ➔ `A11y Test` ➔ `Integration Test` ➔ `Performance/Memory` ➔ `Coverage Report`.

---

### 🚀 PHASE 7 — CI/CD & RELEASE
**Tujuan:** Otomasi total, keamanan *secret*, dan **optimalisasi biaya runner**.

*   **Branch Protection Rules:** Wajib aktifkan di GitHub/GitLab: *Require PR review*, *Require status checks (CI pass)*, *No force push*. Tanpa ini, pipeline bisa di-*bypass*.
*   **Secret Management di CI:** Wajib gunakan *GitHub Secrets* / *Vault*. Dilarang keras hardcode *Keystore/Cert* di YAML.
*   **Selective Build Matrix (Cost Optimization):** Jangan build semua flavor di setiap PR.
    *   *PR ke `develop`* ➔ Hanya build & test flavor **Dev** dan **Staging** (Hemat kuota CI).
    *   *Merge ke `main` / Pembuatan Tag (v1.x.x)* ➔ Baru CI mem-build flavor **Production**.
*   **CI Cache Strategy:** Wajib setup explicit caching di GitHub Actions untuk `.pub-cache`, `.dart_tool/build`, `~/.gradle` (Android), dan `~/Library/Caches/CocoaPods` (iOS). Ini memangkas waktu CI dari ~12 menit ke ~4 menit.
*   **Fastlane Integration & Code Signing:** Gunakan Fastlane + `fastlane match` (iOS) / `action-keystore` (Android).
*   **App Size Gating:** Tambahkan script di CI untuk membandingkan ukuran `.aab`/`.ipa`. **Blokir PR** jika ukuran tiba-tiba bengkak > X MB.
*   **Semantic Versioning (SemVer):** Auto-*bump* **MAJOR.MINOR.PATCH** di CI.
*   **Dependency Auto-Update:** Setup `Dependabot` atau `Renovate` untuk cek *vulnerability* dan auto-PR.
*   **Staging & UAT:** Upload ke Firebase App Distribution / TestFlight.
*   **Production Release & Rollback:** Upload ke Store. Manfaatkan *Staged Rollout* (siapkan tombol *halt* jika Crashlytics spike).
*   **Changelog Generation:** Otomatis dari *commit messages*.

---

### 📊 PHASE 8 — POST-RELEASE
**Tujuan:** Reaksi cepat, koordinasi backend, dan pemantauan berkelanjutan.

*   **Alerting Webhook:** Setup *webhook* (Slack/Teams) dari Crashlytics untuk notifikasi real-time `fatal crash > X users`. Jangan rely pada cek manual.
*   **Crash & Performance Monitoring:** Pantau *Stack Trace* (pastikan mapping file ter-*obfuscate* bisa di-*decode*), *Trace* API, *Cold Start*.
*   **API Deprecation Plan / Minimum Supported Version:** Koordinasi dengan Backend. Kapan API v1 di-*sunset*? App di Play Store tidak langsung diupdate user. Wajib ada kesepakatan *Minimum Supported App Version* antara BE dan Mobile.
*   **SLA (Service Level Agreement):** Tetapkan di awal (e.g., Blocker = 2 Jam, Major = 1 Sprint). Tanpa ini, "hotfix" akan ditunda.
*   **Store Rating Management:** Respon aktif terhadap *review negatif* di Play Store/App Store (sangat berpengaruh ke konversi).
*   **Dependency Security Audit:** Rutin scan `flutter pub deps --json` via Snyk.
*   **Iterate:** Ambil *backlog* ➔ Kembali ke **PHASE 4**.

---

### 💡 RULE OF THUMB (TEKNIS, PROSES, & MINDSET)

**1. Arsitektur & Coding Modern**
*   **Dart 3 Native Pattern > Third-Party Package:** Gunakan `sealed class` untuk `Result/Failure`, gunakan `switch expression`. Minimalisir dependensi luar.
*   **Zero-Conflict Mocking:** Gunakan `mocktail` untuk testing, bukan `mockito`.
*   **Strict Cache Limit:** Selalu batasi cache gambar/file. Perangkat *low-end* adalah musuh utama.
*   **Double Safety Net di `main.dart`:** `FlutterError.onError` + `PlatformDispatcher.instance.onError` adalah standar mutlak penanganan error akar.

**2. Proses & Kolaborasi**
*   **PR Checklist adalah Hukum:** Blokir *secret*, warning *string*, wajib cek *DB Migration* dan *resolusi layar kecil*.
*   **Safe Hotfix Workflow:** `hotfix/*` ➔ **Minimal Smoke Test (QA pass)** ➔ merge ke `main` & `develop` ➔ tag version ➔ *Staged Rollout* ➔ Monitor. **(Dilarang skip QA langsung push Production).**
*   **Shift-Left Mentalitas:** Test adalah bagian dari "Koding", bukan "Tahap Akhir".

**3. Dokumentasi**
*   **Documentation is Code:** Wajib sediakan `ARCHITECTURE.md` (peta arsitektur), `DECISIONS.md` / ADR (alasan pemilihan teknologi/spike results), dan `ONBOARDING.md`. Ini akan menghemat ratusan jam diskusi teknis tim.
