Flutter Development SOP  **v7.0 — The Definitive Edition**

🚀

**ALUR DEVELOPMENT FLUTTER**

**END-TO-END**

v7.0 — The Definitive Edition

Standard Operating Procedure (SOP) Arsitektur Flutter

Berlaku untuk: Tim Solo, Tim Kecil (2–5), dan Enterprise


# **📌 CARA MEMBACA DOKUMEN INI**
Dokumen ini dirancang untuk berbagai skala tim. Tidak semua item wajib diikuti 100%. Gunakan tabel berikut sebagai panduan:

|**Skala Tim**|**Solo / MVP**|**Tim Kecil (2–5)**|**Enterprise (5+)**|
| :- | :- | :- | :- |
|**Phase 0–3**|Esensial — wajib semua|Wajib semua|Wajib semua|
|**Phase 4**|Wajib, sederhanakan checklist|Wajib penuh|Wajib penuh + ADR|
|**Phase 5–6**|Skip i18n, golden test opsional|Wajib sebelum release|Wajib penuh|
|**Phase 7–8**|GitHub Actions tanpa Fastlane|Fastlane + Firebase App Dist.|Full pipeline + Vault + SLA|


# **🧭 GAMBARAN BESAR (BIG PICTURE)**
Alur ini bersifat iteratif, bukan linear. Phase 4 adalah inti yang akan diulang berkali-kali. Phase lain adalah fondasi yang dibangun sekali tapi diperbaiki saat app berkembang.

|**Phase 0**|Pre-Development — Kapasitas, Risiko & Kontrak|
| :- | :- |
|**Phase 1**|Bootstrapping — Scaffolding, Policy & Branding|
|**Phase 2**|Core Infrastructure — Triple Safety Net & DB Migration|
|**Phase 3**|Foundation Features — Auth, Session Lock & Lifecycle|
|**Phase 4 🔁**|Feature Development — Iteratif + Strict PR Checklist|
|**Phase 5**|Scaling & Hardening — Resiliensi, Size Opt & Privacy|
|**Phase 6**|Quality Assurance — Pipeline Efisien & Docker Golden Test|
|**Phase 7**|CI/CD & Release — Secret Matrix, Cost Opt & Rollback|
|**Phase 8**|Post-Release — SLA, Deprecation Plan & Iterate|




|<p>**PHASE 0  PRE-DEVELOPMENT**</p><p>Menyelaraskan bisnis, memitigasi risiko, dan menetapkan aturan kerja sebelum menulis satu baris kode.</p>|
| :- |

## **Tujuan**
Meminimalisir re-work yang mahal. Keputusan yang dibuat di sini berdampak ke seluruh siklus hidup aplikasi.

## **Yang Harus Diselesaikan**
- Requirement Gathering — Definisikan MVP dan batasan fitur dengan jelas.
- UI/UX Design (Figma) — Desain mencakup semua state: Idle, Loading, Error, Empty, Success.
  - Pastikan asset branding (icon, splash) sudah FINAL. Jangan mulai Phase 1 dengan placeholder.
- API Contract Definition — Berdasarkan dokumen OpenAPI/Swagger: endpoint, DTO, HTTP status codes.
- Architecture & Tech Stack Decision — Pilih SATU sistem DI:
  - Opsi A: Riverpod + code generation (riverpod\_generator). Riverpod sudah merupakan DI, jangan tambahkan GetIt.
  - Opsi B: GetIt + Injectable + BLoC. Konsisten, jangan campur dengan Riverpod.
  - Pilih Local DB: Drift (relasional, SQL) | Isar (NoSQL, cepat) | Hive (ringan, simple).
- Database Schema Design — Relasi entitas, tipe data, strategi caching (Cache-first / Network-first).
- Risk Assessment & Technical Spike — Untuk integrasi baru (Payment Gateway, WebRTC, BLE, dsb), wajib timebox riset 1–2 hari. Dokumentasikan hasilnya di DECISIONS.md.
- Estimation & Capacity Planning — Definisikan story point, kapasitas tim per sprint, dan timeline kasar. Tanpa ini, scope creep tak terkendali.
- Analytics Event Schema — Tentukan naming convention sejak awal (e.g., category\_action\_object: checkout\_button\_tap). Data analytics berantakan jika ini dilakukan terlambat.
- Version Control Strategy — Tentukan branching strategy: Gitflow (feature/develop/main) atau Trunk-based.
- Definition of Done (DoD) — Fitur dianggap selesai jika:
  - Semua state (loading/error/empty/success) di-handle di UI.
  - Test (unit + widget) sudah ada dan lolos.
  - Lolos lint (flutter analyze --fatal-infos).
  - Code review oleh minimal 1 orang lain (untuk tim).
  - Tidak ada TODO/FIXME yang belum di-resolve.
  - Sudah di-demo ke PO/stakeholder (untuk tim).
  - UI sudah ditest di layar kecil (360dp).




|<p>**PHASE 1  INITIALIZATION & BOOTSTRAPPING**</p><p>Membangun scaffolding standar industri dan menegakkan disiplin repo sejak hari pertama.</p>|
| :- |

## **Project Initialization**
- Jalankan flutter create --org com.namacompany app\_name.
- Struktur folder Clean Architecture:

lib/core/         — Konstanta, tema, utils, error, network

lib/data/         — Model DTO, DataSource, Repository Implementation

lib/domain/       — Entity, Repository Interface, Use Case

lib/presentation/ — Screens, Widgets, State/Provider/Bloc

## **Branding & Asset Setup**
- Setup flutter\_native\_splash dan flutter\_launcher\_icons.

**⚠ CATATAN:** Jangan jalankan ini dengan asset placeholder. Meregenerasi native files di tengah development bisa conflict dengan perubahan manual di android/ios folder. Tunggu asset FINAL dari desainer.

## **Environment Configuration**
- Gunakan --dart-define-from-file=config.dev.json / config.prod.json atau inject dari CI/CD.

**⚠ CATATAN:** Jangan gunakan .env file. File .env rawan commit ke VCS secara tidak sengaja. Jika terpaksa, pastikan .gitignore sudah benar dan gunakan flutter\_dotenv hanya untuk development lokal.

## **Repository Policies**
- pubspec.lock — Untuk aplikasi (bukan package), WAJIB commit ke VCS. Ini menjamin reproducible build antar developer dan CI.
- Static Analysis — Terapkan very\_good\_analysis di analysis\_options.yaml.
- Pre-commit Hook — Setup lefthook atau husky untuk menjalankan:
  - dart format --set-exit-if-changed (format check)
  - dart fix --apply (auto fix)
  - commitlint — WAJIB enforce Conventional Commits format (feat:, fix:, chore:, docs:, dll) agar changelog otomatis di Phase 7 benar-benar works. Tanpa ini, changelog akan berisi pesan commit yang berantakan.

## **Setup Awal**
- Design System & Theming — Abstraksi warna, typography, spacing ke AppTheme dan AppColors. Gunakan ThemeExtension untuk custom token.
- Routing & Deep Link Setup — Definisi path, nested routes (go\_router), dan base parsing URL untuk Deep Link / Universal Link.

**⚠ CATATAN:** iOS wajib host file apple-app-site-association di domain Anda dengan SSL valid. Tanpa ini, universal link akan fallback ke browser.

- State & DI Setup — Inisialisasi ProviderContainer (Riverpod) atau GetIt.instance (GetIt) di main.dart.
- Base Dependencies — Daftarkan paket utama di pubspec.yaml. Penginstansiasi objeknya dilakukan di Phase 2.




|<p>**PHASE 2  CORE INFRASTRUCTURE**</p><p>Membangun lapisan bawah, error boundary modern, dan fondasi monitoring. Fokus setup, bukan implementasi fitur.</p>|
| :- |

## **Network Layer (Dio)**
- Base Dio instance: timeout konfigurabel, base URL dari environment.
- Interceptors:
  - Logging Interceptor — hanya aktif di debug mode.
  - Auth Interceptor — inject Bearer Token ke setiap request header.
  - Error Interceptor — map HTTP error ke custom Exception/Failure.

## **Connectivity Checker**
- Gunakan internet\_connection\_checker\_plus, BUKAN connectivity\_plus.

**⚠ CATATAN:** connectivity\_plus hanya mengecek apakah perangkat terhubung ke network interface (WiFi/data). Tidak menjamin ada koneksi internet aktif. Skenario WiFi tanpa internet (captive portal) akan lolos. internet\_connection\_checker\_plus melakukan ping aktual ke server.

- Tambahkan fallback retry logic di Dio interceptor untuk kasus ini.

## **Security Layer**
- flutter\_secure\_storage — untuk menyimpan token dan credential sensitif.

**⚠ CATATAN:** Android API < 23: flutter\_secure\_storage menggunakan enkripsi yang lebih lemah (tidak berbasis Keystore hardware). Tetapkan minSdkVersion secara sadar dan dokumentasikan risikonya di DECISIONS.md.

- Certificate Pinning — Wajib (Mandatory) untuk app Fintech, Healthcare, dan B2B Enterprise yang menangani data sensitif. Opsional hanya untuk MVP non-kritis atau app internal tanpa data pribadi.
- Device Integrity — Pertimbangkan play\_integrity\_api (Android) dan DeviceCheck (iOS) untuk mendeteksi emulator/root/jailbreak jika menangani token sensitif.

**⚠ CATATAN:** play\_integrity\_api memiliki quota limit 10.000 request/hari untuk tier gratis. Rencanakan quota increase ke Google jika MAU tinggi. DeviceCheck iOS membutuhkan server-side validation — tidak bisa pure client-side.

## **Local Database Setup**
- Inisialisasi instance Key-Value storage (shared\_preferences untuk flag non-sensitif) dan Relational/NoSQL DB.
- Database Migration Strategy — WAJIB definisikan schema versioning SEKARANG:
  - Drift: gunakan Drift migrations dengan schemaVersion.
  - Isar: gunakan Isar schema versions.

**⚠ CATATAN:** Jika migration diabaikan, update app akan crash untuk user lama yang masih punya data lama di device. Ini salah satu bug yang paling sulit di-debug di production.

## **Error Handling System (Modern Double Safety Net)**
**⚠ CATATAN:** Sejak Flutter 3.3+, membungkus runApp() dengan runZonedGuarded() tidak lagi direkomendasikan karena masalah zone-mismatch dengan async error. Gunakan dua handler berikut:

**Implementasi di main.dart:**

void main() async {

`  `WidgetsFlutterBinding.ensureInitialized();

`  `await Firebase.initializeApp();

`  `// Handler 1: Error synchronous di widget tree

`  `FlutterError.onError = (details) {

`    `FirebaseCrashlytics.instance.recordFlutterFatalError(details);

`  `};

`  `// Handler 2: Error asynchronous di luar widget tree

`  `PlatformDispatcher.instance.onError = (error, stack) {

`    `FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);

`    `return true;

`  `};

`  `runApp(const MyApp());

}

- Definisi class Failure: ServerFailure, NetworkFailure, CacheFailure, ValidationFailure.

## **Modern Result Type (Dart 3 Native)**
- Gunakan sealed class Dart 3 native, bukan Either<Failure, T> dari fpdart/dartz.

**Implementasi yang benar:**

// BENAR: Dart 3 sealed class

sealed class Result<T> {}

final class Success<T> extends Result<T> {

`  `final T data;

`  `const Success(this.data);

}

final class Failure<T> extends Result<T> {

`  `final AppFailure failure;

`  `const Failure(this.failure);

}

// Konsumsi dengan switch expression (exhaustive, compile-safe):

final result = await useCase.execute();

return switch (result) {

`  `Success(:final data) => state = AsyncData(data),

`  `Failure(:final failure) => state = AsyncError(failure, StackTrace.current),

};

**⚠ CATATAN:** Sintaks case Success, case Failure di dalam body sealed class adalah TIDAK VALID di Dart. Gunakan pola di atas: subclass terpisah dengan final class extends.

## **Monitoring & Logging**
- Crashlytics SDK — WAJIB di-attach dan diinisialisasi di Phase ini. Tujuannya agar crash dari environment development dan staging sudah tercatat, bukan hanya production.
- Logging System — Wrapper logger (misal: logger package) yang secara otomatis disable di production build.
- Base UI Components — CustomTextField, PrimaryButton, LoadingIndicator, ErrorWidget yang reusable.




|<p>**PHASE 3  FOUNDATION FEATURES**</p><p>Membangun flow kritis pertama yang menguji integritas Core Infrastructure.</p>|
| :- |

## **Authentication Flow**
- Login / Register / Logout — menggabungkan UI + State + API + Secure Storage.
- Token Management — simpan Access Token & Refresh Token, handle expiry.
- Token Refresh Concurrency Lock — WAJIB implementasikan Request Queue + Refresh Lock:
  - Saat API mengembalikan 401, lock mekanisme refresh.
  - Semua request lain yang datang bersamaan masuk ke antrian.
  - Setelah token baru didapat, semua request di antrian di-retry sekaligus.
  - Jangan biarkan multiple refresh berjalan bersamaan — akan menyebabkan race condition.

## **Keamanan Sesi**
- Biometric Authentication — Setup local\_auth (Fingerprint / Face ID) jika app masuk kategori keamanan tinggi (Fintech, Healthcare).
- Session Timeout / Idle Lock — Implementasi timer untuk expire sesi setelah X menit tidak ada aktivitas.

**⚠ CATATAN:** Ini adalah Foundation Feature, bukan afterthought. Jika di-bolt-on belakangan, implementasinya akan berantakan karena harus menyentuh banyak layer: state, routing, local storage, dan UI. Lakukan sekarang.

## **Route Guards & Navigation**
- Route Guards — logic redirect di router berdasarkan authStatus. Jika unauthenticated, redirect ke /login.
- App Lifecycle Handling — Implementasi WidgetsBindingObserver untuk:
  - AppLifecycleState.paused — pause network calls, serialize state penting ke local storage.
  - AppLifecycleState.resumed — refresh token jika mendekati expiry, restore state.

## **State Restoration**
**⚠ CATATAN:** RestorationMixin mengalami isu stabilitas di Flutter 3.10+ untuk skenario OS kill di iOS. Jangan andalkan ini untuk survival state saat app di-kill OS.

- Gunakan kombinasi berikut untuk state restoration yang reliable:
  - AppLifecycleState.paused → serialize state kritis ke local storage via json.encode.
  - AppLifecycleState.resumed / initState → baca kembali dari local storage dan restore.
  - PageStorage — gunakan untuk mempertahankan scroll position saat user navigasi antar tab/halaman DALAM satu sesi (app tidak di-kill). Tidak cocok untuk survival OS kill.

## **Push Notification & Deep Link**
- Push Notification (FCM) — handling permission, registrasi FCM Token, dan payload routing untuk tiga state: Foreground, Background, dan Terminated.
- Deep Link Routing Logic — implementasi logic yang mengarahkan URL spesifik ke halaman tujuan di dalam app.

## **In-App Update**
- Integrasi Play Core Library (Android) dan AppStoreKit (iOS).
- Forced Update — blokir user sampai update. Gunakan untuk breaking API change (saat endpoint lama di-sunset).
- Flexible Update — download di background, user tetap bisa menggunakan app. Gunakan untuk penambahan fitur biasa.

## **Onboarding & Navigasi Utama**
- Onboarding Flow — sequence page yang hanya muncul sekali, di-cek via Key-Value storage.
- Main Navigation Shell — scaffold utama dengan BottomNavigationBar atau Drawer yang membungkus child routes.




|<p>**PHASE 4  FEATURE DEVELOPMENT**</p><p>Siklus iteratif membangun fitur bisnis. Phase ini diulang untuk setiap fitur baru.</p>|
| :- |

*Pendekatan Bottom-Up: mulai dari aturan bisnis (Domain), baru implementasi (Data), baru tampilan (Presentation). Ini memaksa berpikir tentang kontrak bisnis sebelum detail teknis.*

## **Siklus Tiap Fitur**
### **1. Domain Layer — Aturan Bisnis**
- Entity — Model data murni. Tidak punya fromJson/toJson. Immutable (gunakan freezed atau Dart 3 const class).
- Repository Interface — Kontrak abstrak: Future<Result<List<ProductEntity>>> getProducts().
- Use Case — Satu class, satu fungsi bisnis. Contoh: GetProductsUseCase memanggil repository.

### **2. Data Layer — Akses Data**
- Model DTO — Model dengan fromJson/toJson via json\_serializable + build\_runner.
- Remote Data Source — Kumpulan fungsi pemanggilan API Dio spesifik untuk fitur ini.
- Local Data Source — Fungsi akses/simpan data ke Local DB untuk fitur ini.
- Repository Implementation — Mengimplementasi interface dari Domain. Orkestrasi Remote vs Local (cek cache dulu, jika kosong panggil API, simpan cache, kembalikan data).

### **3. Presentation Layer — UI & State**
- State/Notifier/Bloc — Menyimpan state UI (misal: AsyncValue<List<Product>>) dan memanggil Use Case.
- Screen — Widget halaman utama yang membaca state dan merender UI.
- Widgets — Komponen UI spesifik untuk fitur ini.

### **4. Shift-Left Testing (Wajib di Phase Ini)**
- Unit Test — Tes Use Case dan Repository. Mock DataSource menggunakan mocktail.

**⚠ CATATAN:** Gunakan mocktail, BUKAN mockito. mockito memerlukan code generation (@GenerateMocks) yang sering conflict dengan freezed dan riverpod\_generator saat build\_runner dijalankan.

- Widget Test — Tes satu komponen UI: render benar, trigger tombol mengubah state.

### **5. Code Generation & Wiring**
- Jalankan: dart run build\_runner build --delete-conflicting-outputs
- Daftarkan UseCase, DataSource, dan Repository ke DI (GetIt atau Riverpod Provider).

## **PR Checklist — Strict (Wajib Semua Tercentang Sebelum Merge)**
- Semua state (loading/error/empty/success) sudah di-handle di UI
- Tidak ada Hardcoded Secret (API Key, token, credential)  **[BLOCKER]**  — Jangan merge sampai dibersihkan
- Tidak ada Hardcoded UI String (teks yang langsung ditulis di widget)  **[WARNING]**  — Pindahkan ke l10n jika app multi-bahasa
- Error state sudah punya pesan Human-Readable (bukan raw Exception.toString())
- Analytics Event untuk fitur ini sudah didefinisikan sesuai schema dari Phase 0
- Semua widget yang punya controller/stream sudah di-dispose dengan benar
- Apakah perubahan ini butuh Database Migration?  **[BLOCKER jika ya dan tidak ada migration]**  — Tambah migration di Drift/Isar sebelum merge
- UI sudah ditest di layar kecil (360dp lebar)  **[WARNING]**  — Banyak device low-end di Indonesia rentan overflow




|<p>**PHASE 5  SCALING & HARDENING**</p><p>Meningkatkan resiliensi app terhadap kondisi edge-case di perangkat dan jaringan nyata.</p>|
| :- |

## **Offline & Background Sync**
- Offline-First / Cache Strategy — Jika jaringan hilang (deteksi via internet\_connection\_checker\_plus), tampilkan data dari Local DB dan banner 'Anda sedang offline'.
- Background Task — Gunakan workmanager untuk sync yang butuh berjalan saat app di background.

**⚠ CATATAN:** iOS: workmanager sangat dibatasi (~30 detik, tidak dijamin berjalan). Untuk sync kritis di iOS, arsitektur yang benar adalah: (1) Server-initiated via Silent Push Notification, ATAU (2) Deferred sync — antrian aksi offline yang di-push saat app kembali ke foreground. background\_fetch bisa digunakan tapi intervalnya ditentukan OS (minimum ~15 menit) dan tidak deterministik.

- Advanced Error Recovery — Retry logic pada API call (paket retry) dan Pull-to-Refresh pada list.

## **Feature Flags & Remote Config**
- Setup firebase\_remote\_config untuk:
  - A/B Testing — uji dua varian UI/fitur pada subset user.
  - Gradual Rollout — aktifkan fitur secara bertahap (10% → 50% → 100%).
  - Kill Switch — matikan fitur bermasalah tanpa rilis ulang ke Store.
  - Flag Debt Management — Jadwalkan pembersihan feature flag yang sudah tidak dipakai. Flag yang menumpuk menjadi technical debt yang membingungkan.

## **Image & Memory Management**
- Cache Limiting — cached\_network\_image WAJIB di-set maxCacheObjects dan maxCacheSize. Tanpa ini, cache gambar bisa memenuhi storage perangkat low-end dan menyebabkan OOM crash.
- Client-Side Compression — Wajib kompres gambar di client (flutter\_image\_compress) sebelum upload. Hemat kuota user dan storage server. Sering dilupakan sampai server storage bengkak atau user komplain upload lambat.

## **App Size Optimization**
- Aktifkan --split-debug-info=symbols/ dan --tree-shake-icons saat build release.
- Gunakan deferred loading (import 'package:x' deferred as x) untuk fitur/modul yang sangat besar.

**⚠ CATATAN:** File .symbols hasil --split-debug-info WAJIB diarsipkan per versi (di S3, GitHub Releases, atau CI Artifacts). Tanpa file ini, stack trace dari Crashlytics tidak bisa di-decode dan bug production tidak bisa di-debug.

*Ukuran APK sangat berpengaruh ke install rate di Indonesia. Setiap 10MB tambahan bisa menurunkan konversi install secara signifikan di segmen pengguna device low-end.*

## **UI & Compliance**
- Responsive & Adaptive UI — Implementasi breakpoints (Mobile vs Tablet) menggunakan LayoutBuilder, bukan MediaQuery.size secara langsung.
- Accessibility (a11y) — Pastikan Color Contrast Ratio memenuhi standar WCAG AA. Tambahkan Semantics widget pada elemen interaktif penting.
- Internationalization (i18n) — Implementasi flutter\_localizations dan file .arb untuk multi-bahasa jika diperlukan.
- Privacy & Compliance (PDP/GDPR) — Consent banner, analytics opt-out, dan persiapan App Privacy Label untuk Play Store / App Store.
- Security Audit — Cek: tidak ada hardcoded secret, log tidak mencetak data sensitif, aktifkan --obfuscate di build release.




|<p>**PHASE 6  QUALITY ASSURANCE**</p><p>Validasi otomatis menyeluruh dengan pipeline yang efisien (urutan dari murah ke mahal).</p>|
| :- |

## **Test Data Strategy**
- Sediakan Mock Server (Mockoon atau JSON Server) atau Fixture Files (file JSON statis) untuk integration test.
- Jangan bergantung ke backend real untuk automated test. Backend yang tidak stabil akan membuat test flaky (kadang lulus, kadang tidak) yang merusak kepercayaan tim terhadap CI.

## **Golden Tests (Screenshot / Visual Regression Tests)**
- Tujuan: mendeteksi perubahan visual yang tidak disengaja saat refactor atau update Design System.
- Gunakan golden\_toolkit + load font secara eksplisit, atau package alchemist (platform-agnostic).

**⚠ CATATAN:** Golden test SANGAT sensitif terhadap font rendering per OS. Baseline yang di-generate di macOS akan FAIL di Linux CI karena perbedaan font rendering engine. Solusi wajib: jalankan golden test di Docker container yang konsisten (misalnya image cirrusci/flutter di GitHub Actions).

- Aturan: generate baseline --update-goldens di lokal sekali, commit ke repo. Jangan pernah jalankan --update-goldens di CI.

## **Automated Accessibility Test**
- Gunakan SemanticsChecker dari flutter\_test untuk memastikan widget kritis memenuhi standar a11y secara otomatis dalam CI.

## **Integration Test**
- Tes alur end-to-end yang melewati beberapa screen sekaligus menggunakan package integration\_test.
- Fokus pada user journey kritis: Login, Checkout, Submit Form — alur yang jika rusak langsung berdampak ke bisnis.

## **Strict Pipeline Order (Wajib Diikuti)**
Jalankan dari yang paling murah/cepat ke paling mahal/lambat. Jika tahap awal gagal, hentikan — jangan habiskan waktu CI untuk tahap berikutnya.

|**#**|**Tahap**|**Tool**|**Alasan Urutan**|
| :- | :- | :- | :- |
|**1**|**Static Analysis**|flutter analyze --fatal-infos|Paling cepat, tanpa menjalankan kode|
|**2**|**Unit & Widget Test**|flutter test|Cepat, cakupan luas per komponen|
|**3**|**Golden Test**|flutter test (Docker)|Butuh environment konsisten|
|**4**|**A11y Test**|SemanticsChecker|Bergantung pada widget tree yang di-render|
|**5**|**Integration Test**|integration\_test|Paling lambat, perlu emulator/device|
|**6**|**Performance & Memory**|Flutter DevTools|Dilakukan manual atau dengan profiler|
|**7**|**Coverage Report**|flutter test --coverage|Summarize semua hasil test di atas|

## **Performance & Memory**
- Eliminasi unnecessary rebuilds menggunakan Widget Rebuild pane di DevTools.
- Wajib gunakan const constructor pada semua widget statis.
- Implementasi Lazy Loading: ListView.builder, SliverList — jangan gunakan Column berisi banyak widget.
- Memory Leak Check: gunakan DevTools Memory tab, pastikan semua Stream dan AnimationController di-dispose saat screen di-pop.
- Code Coverage: tentukan baseline minimum (rekomendasi: 60%) via flutter test --coverage. Generate laporan HTML dengan genhtml.




|<p>**PHASE 7  CI/CD & RELEASE**</p><p>Otomasi total dari validasi kode hingga distribusi ke Store, dengan optimasi biaya dan keamanan secret.</p>|
| :- |

## **Perlindungan Repository**
- Branch Protection Rules — WAJIB aktifkan di GitHub/GitLab untuk branch main dan develop:
  - Require at least 1 PR review sebelum merge.
  - Require status checks (CI pass) sebelum merge.
  - Disallow force push.

**⚠ CATATAN:** Tanpa branch protection, semua pipeline CI bisa di-bypass dengan push langsung ke main. Ini membuat seluruh otomasi tidak berguna.

## **Secret Management**
- WAJIB gunakan GitHub Secrets, HashiCorp Vault, atau environment variables dari CI provider.
- DILARANG KERAS menyimpan Keystore, Certificate, atau API Key di YAML file atau di dalam repository.

## **Selective Build Matrix (Cost Optimization)**
- Jangan build semua flavor di setiap PR — ini pemborosan kuota CI:
  - PR ke develop → hanya build & test flavor Dev dan Staging.
  - Merge ke main / pembuatan Tag (v1.x.x) → CI baru build flavor Production.

## **CI Cache Strategy**
- Setup explicit caching di GitHub Actions untuk mempercepat pipeline:

Cache keys:

.pub-cache           — Dart/Flutter packages

.dart\_tool/build     — build\_runner output

`  `~/.gradle            — Android Gradle cache

`  `~/Library/Caches/CocoaPods — iOS CocoaPods cache

*Dengan cache yang tepat, waktu CI bisa turun dari ~12 menit ke ~4 menit.*

## **Build & Signing**
- Fastlane Integration — Gunakan Fastlane sebagai abstraksi build. CI hanya menjalankan fastlane deploy\_staging atau fastlane deploy\_prod.
- Code Signing:
  - iOS: fastlane match untuk mengelola Certificate dan Provisioning Profile dari vault.
  - Android: action-keystore atau Fastlane supply untuk mengelola Keystore.
- App Size Gating — Tambahkan script di CI untuk membandingkan ukuran .aab/.ipa dengan build sebelumnya. Blokir PR/Release jika ukuran tiba-tiba bengkak > threshold (misal: +5MB). Ini indikator asset tidak terkompresi atau dependency besar yang tidak sengaja masuk.

## **Versioning & Changelog**
- Semantic Versioning (SemVer) — Ikuti format MAJOR.MINOR.PATCH+buildNumber (e.g., 1.2.4+12):
  - MAJOR — breaking change atau redesign besar.
  - MINOR — fitur baru yang backward-compatible.
  - PATCH — bug fix.
  - Otomatisasi bumping versi di pubspec.yaml di CI menggunakan script atau tool seperti cider.
- Changelog Generation — Generate otomatis dari commit messages menggunakan conventional-changelog atau git-cliff.

**⚠ CATATAN:** Changelog otomatis hanya benar jika tim sudah menggunakan Conventional Commits (feat:, fix:, chore:) yang di-enforce via commitlint di Phase 1. Tanpa ini, changelog akan berisi pesan commit yang berantakan dan tidak informatif.

## **Deployment Pipeline**
- Dependency Auto-Update — Setup Dependabot atau Renovate untuk auto-cek pubspec outdated, buat PR update, dan jalankan CI Gate secara otomatis.
- Staging & UAT:
  - Upload artifact ke Firebase App Distribution (Android) / TestFlight (iOS) via Fastlane.
  - UAT mencakup: test case document, sign-off criteria (siapa yang approve), defect tracking (masuk ke Jira/Linear), dan scope regression test.
- Production Release — Upload final .aab/.ipa ke Google Play Console / App Store Connect.
- Rollback Strategy — Manfaatkan Staged Rollout di Play Console (rilis ke 10% → 50% → 100%). Siapkan rencana halt jika Crashlytics menunjukkan spike error di awal rilis.




|<p>**PHASE 8  POST-RELEASE**</p><p>Reaksi cepat terhadap insiden, pemantauan berkelanjutan, dan iterasi berdasarkan data nyata.</p>|
| :- |

## **Monitoring & Alerting**
- Alerting Webhook — Setup webhook (Slack/Teams/Discord) dari Firebase Crashlytics. Tim WAJIB mendapat notifikasi real-time jika terjadi new fatal crash yang memengaruhi > X user. Jangan mengandalkan cek manual.
- Crash Monitoring — Pantau Non-Fatal dan Fatal exceptions. Pastikan file .symbols dari Phase 5 ter-arsip dengan benar agar stack trace ter-obfuscate bisa di-decode.
- Performance Monitoring — Pantau: durasi API call, Cold Start time, dan Screen Rendering (frame rates) via Firebase Performance.
- Analytics Tracking — Pantau User Journey. Verifikasi bahwa semua event yang didefinisikan di Phase 0 dan di-implement di Phase 4 benar-benar tercatat dengan format yang benar.

## **SLA & Bug Management**
- SLA (Service Level Agreement) — Tetapkan dan komunikasikan ke seluruh tim:

|**Blocker**|App tidak bisa digunakan sama sekali. Response time: 2 jam.|
| :- | :- |
|**Major**|Fitur kritis rusak. Response time: masuk sprint berikutnya.|
|**Minor**|Fitur non-kritis, ada workaround. Response time: backlog.|

- Bug Triage — Klasifikasikan setiap laporan bug ke level di atas sebelum assign ke developer.
- Safe Hotfix Workflow:
  - Buat branch hotfix/nama-bug dari main.
  - Fix bug, tulis minimal smoke test untuk kasus tersebut.
  - QA pass (minimal smoke test) — DILARANG skip langsung ke production.
  - Merge ke main DAN develop.
  - Tag versi patch baru (misal: v1.2.5).
  - Deploy via Staged Rollout, pantau Crashlytics 24 jam pertama.

## **Koordinasi & Maintenance**
- Store Rating Management — Respon aktif terhadap review negatif di Play Store / App Store. Setiap review negatif yang tidak direspon menurunkan konversi install secara signifikan.
- API Deprecation Plan / Minimum Supported Version — Koordinasi dengan tim backend. Kapan API v1 di-sunset? App yang sudah di Play Store tidak langsung di-update semua user. Wajib ada kesepakatan minimum supported app version antara backend dan mobile sebelum endpoint lama dimatikan.
- A/B Test Result Review — Tentukan kapan A/B test dianggap conclusive (berdasarkan sample size statistik). Siapa yang berwenang memutuskan rollout 100% atau kill fitur? Bersihkan feature flag yang sudah tidak dipakai segera setelah keputusan dibuat.
- Dependency Security Audit — Rutin (rekomendasi: bulanan) jalankan flutter pub deps --json via Snyk atau Dependabot untuk mendeteksi vulnerability pada dependency.
- Document Maintenance — Dokumen SOP ini WAJIB di-review ulang setiap major Flutter release. Tunjuk satu orang sebagai owner dokumen yang bertanggung jawab atas pembaruan.
- Iterate — Ambil backlog fitur/fix dari hasil monitoring dan feedback → kembali ke Phase 4.



# **💡 RULE OF THUMB**
Prinsip-prinsip berikut bukan teori — ini adalah pelajaran dari kegagalan nyata di production.

## **1. Arsitektur & Coding Modern**
- Dart 3 Native Pattern > Third-Party Package — Gunakan sealed class + switch expression untuk Result type. Minimalisir dependensi eksternal untuk pola yang sudah tersedia natively.
- Satu DI, Konsisten — Riverpod saja, atau GetIt saja. Jangan campur. Duplikasi DI = memory leak yang sulit dilacak.
- Zero-Conflict Mocking — Selalu gunakan mocktail untuk testing, bukan mockito, untuk menghindari konflik code generation.
- Jangan Optimize Premature — Fokus ke arsitektur yang bersih dan const constructor. Lakukan profiling DevTools hanya jika ada keluhan nyata soal jank atau memory spike.
- Strict Cache Limit — Selalu batasi ukuran cache gambar dan file. Perangkat low-end adalah pengguna mayoritas di Indonesia.
- Double Safety Net di main.dart — FlutterError.onError + PlatformDispatcher.instance.onError adalah standar mutlak. Bukan runZonedGuarded.

## **2. Proses & Kolaborasi**
- PR Checklist adalah Hukum — Tidak ada pengecualian. Jika ada item yang tidak bisa dicentang, jelaskan alasannya di deskripsi PR dan dapatkan approval eksplisit.
- Shift-Left Mentalitas — Test ditulis bersamaan dengan kode fitur, bukan di akhir sprint. Test adalah bagian dari Definition of Done, bukan pekerjaan tambahan.
- Hotfix Tidak Boleh Skip QA — Sekecil apapun hotfix, minimal satu smoke test harus lulus sebelum push ke production. Hotfix yang terburu-buru sering menciptakan bug baru.
- Changelog Otomatis Butuh Disiplin Commit — Conventional Commits (feat:, fix:) harus menjadi kebiasaan tim, bukan pilihan. Enforce via commitlint sejak hari pertama.

## **3. Dokumentasi**
- Documentation is Code — Tiga dokumen wajib di root repository:
  - ARCHITECTURE.md — Peta arsitektur app: folder structure, alur data, diagram dependency.
  - DECISIONS.md (ADR) — Alasan di balik keputusan teknis: kenapa Riverpod bukan BLoC, kenapa Drift bukan Isar, hasil technical spike. Ini mencegah keputusan yang sama diperdebatkan ulang.
  - ONBOARDING.md — Panduan setup lokal dari nol untuk developer baru. Idealnya, developer baru bisa running app dalam 30 menit hanya dengan dokumen ini.
- SOP ini Butuh Owner — Tunjuk satu orang yang bertanggung jawab memperbarui dokumen ini setiap kali ada perubahan Flutter major atau package penting yang deprecated.



Flutter Development SOP v7.0 — The Definitive Edition

Review ulang setiap major Flutter release. Owner dokumen bertanggung jawab atas pembaruan.
Halaman 	 Review ulang tiap major Flutter release
