# WeatherNow — Aplikasi Informasi Cuaca Berbasis Android

**WeatherNow** adalah aplikasi Android modern untuk memantau kondisi cuaca terkini dan prakiraan cuaca secara real-time di berbagai kota. Aplikasi ini dibangun menggunakan **Kotlin**, **Jetpack Compose**, dan **Material Design 3** dengan arsitektur **MVVM**, serta terintegrasi langsung dengan layanan API gratis **Open-Meteo**.

---

## Tentang Aplikasi

WeatherNow dirancang untuk membantu pengguna mendapatkan informasi cuaca yang akurat, cepat, dan mudah dibaca dari perangkat Android. Pengguna dapat mencari nama kota di seluruh dunia, memantau suhu saat ini beserta detail atmosfer, melihat prakiraan cuaca per jam dan mingguan, menyimpan daftar kota favorit untuk akses cepat, serta menyesuaikan tampilan tema, satuan suhu, dan bahasa aplikasi sesuai preferensi.

### Tujuan dan Manfaat
- Menyajikan informasi cuaca terkini secara langsung (*real-time*) tanpa memerlukan konfigurasi API key.
- Membantu perencanaan aktivitas harian maupun mingguan melalui prakiraan cuaca 24 jam dan 7 hari ke depan.
- Mempermudah pemantauan cuaca di beberapa kota sekaligus melalui fitur **Kota Favorit** yang tersimpan secara lokal.
- Memberikan pengalaman pengguna yang nyaman pada berbagai kondisi pencahayaan melalui dukungan **Light Mode** dan **Dark Mode**, serta pilihan **Bahasa Indonesia** dan **English**.

---

## Preview Aplikasi

Berikut adalah tampilan utama (**Beranda / Home Screen**) aplikasi WeatherNow yang diambil langsung dari perangkat Android Emulator:

| Dark Mode (Utama) | Light Mode |
| :---: | :---: |
| ![WeatherNow Home Dark](docs/screenshots/home-dark.png) | ![WeatherNow Home Light](docs/screenshots/home-light.png) |

---

## Fitur Aplikasi

Seluruh fitur berikut telah diimplementasikan pada source code aplikasi:

- **Informasi Cuaca Terkini**: Menampilkan nama kota, wilayah/negara, tanggal terlokalisasi, waktu pembaruan terakhir, suhu utama, suhu yang dirasakan (*Feels Like*), ikon cuaca, serta deskripsi kondisi cuaca (kode WMO).
- **Metrik Cuaca Lengkap**: Menampilkan kartu metrik **Kelembapan (%)**, **Kecepatan Angin (km/j)**, dan **Suhu Terasa (°C / °F)** beserta indikator statusnya.
- **Pencarian Kota Real-Time**: Kolom pencarian interaktif dengan tombol **Cari**, ikon hapus teks (*Clear*), *dropdown* hasil pencarian kota beserta detail wilayah/negara, serta penanganan error (input kosong, kota tidak ditemukan, atau gangguan jaringan).
- **Prakiraan Cuaca 24 Jam**: Daftar prakiraan per jam ke depan yang dapat digulir secara horizontal (*horizontal scrollable list*) lengkap dengan penanda waktu saat ini (`Sekarang` / `Now`).
- **Prakiraan Cuaca 7 Hari**: Ringkasan prakiraan harian di Beranda serta daftar 7 hari interaktif di halaman Prakiraan yang menampilkan suhu maksimum, minimum, ikon, dan deskripsi cuaca.
- **Kota Favorit**:
  - **Menambahkan Kota ke Favorit**: Mengetuk tombol ikon hati pada kartu cuaca utama di Beranda.
  - **Daftar Kota Favorit**: Menampilkan kota tersimpan lengkap dengan suhu dan kondisi cuaca terkini secara paralel; mengetuk kartu kota akan langsung menampilkan cuaca kota tersebut di Beranda.
  - **Menghapus Kota Favorit**: Mengetuk ikon tempat sampah pada masing-masing kartu untuk menghapus kota satu per satu secara instan dan persisten di penyimpanan lokal.
- **Pengaturan Aplikasi**:
  - **Tampilan Tema**: Pilihan **Light Mode**, **Dark Mode**, dan **System Default**.
  - **Satuan Suhu**: Pilihan **Celsius (°C)** dan **Fahrenheit (°F)**.
  - **Bahasa Aplikasi**: Pilihan **Bahasa Indonesia** dan **English** yang langsung memperbarui seluruh teks UI, deskripsi kondisi cuaca, serta format tanggal tanpa perlu me-restart aplikasi.
  - **Informasi Aplikasi**: Menampilkan versi aplikasi (`1.0.0`), deskripsi singkat, tim pengembang, sumber data cuaca (`Open-Meteo`), dan kategori aplikasi.

---

## Teknologi yang Digunakan

Berdasarkan pemeriksaan `gradle/libs.versions.toml`, `app/build.gradle.kts`, dan source code project (`com.example.weathernow`):

| Komponen | Teknologi / Library | Versi / Detail |
|---|---|---|
| **Bahasa Pemrograman** | Kotlin | `2.2.10` (JVM Target 11) |
| **UI Toolkit** | Jetpack Compose + Material Design 3 | Compose BOM `2026.02.01`, `material3`, `material-icons-extended` |
| **Arsitektur** | MVVM (Model–View–ViewModel) + Repository | `AndroidViewModel`, `WeatherRepository`, `WeatherUiState` |
| **Concurrency & State** | Kotlin Coroutines & StateFlow | `viewModelScope`, `Dispatchers.IO`, `async`/`awaitAll`, `StateFlow` |
| **Networking** | Retrofit & OkHttp + Gson | Retrofit `2.11.0`, `converter-gson` `2.11.0`, OkHttp `logging-interceptor` `4.12.0` |
| **Navigasi** | Jetpack Navigation Compose | `navigation-compose` `2.8.7` (`NavHost` & `NavigationBar`) |
| **Penyimpanan Lokal** | Jetpack DataStore Preferences | `datastore-preferences` `1.1.2` + serialisasi JSON via Gson |
| **API Data Cuaca** | Open-Meteo API | Geocoding API & Weather Forecast API |
| **Build Configuration** | Android Gradle Plugin (AGP) | `9.5.2` (`minSdk 24`, `compileSdk 37`, `targetSdk 37`) |
| **Unit Testing** | JUnit 4 | `junit` `4.13.2` |

---

## API Integration

WeatherNow mengambil seluruh data geografis dan cuaca secara langsung melalui dua endpoint REST API dari **Open-Meteo** (gratis dan tanpa memerlukan API key):

1. **Open-Meteo Geocoding API** — Mencari daftar kota beserta koordinat (`latitude` dan `longitude`), negara, serta provinsi/wilayah berdasarkan kueri nama kota.
   - Endpoint: `https://geocoding-api.open-meteo.com/v1/search`
   - Implementasi: [`GeocodingApiService.kt`](app/src/main/java/com/example/weathernow/data/remote/GeocodingApiService.kt)
   - Dokumentasi resmi: https://open-meteo.com/en/docs/geocoding-api

2. **Open-Meteo Forecast API** — Mengambil data cuaca saat ini (`temperature_2m`, `relative_humidity_2m`, `apparent_temperature`, `weather_code`, `wind_speed_10m`), prakiraan per jam (`hourly`), dan prakiraan harian 7 hari (`daily`) berdasarkan koordinat kota terpilih.
   - Endpoint: `https://api.open-meteo.com/v1/forecast`
   - Implementasi: [`WeatherApiService.kt`](app/src/main/java/com/example/weathernow/data/remote/WeatherApiService.kt)
   - Dokumentasi resmi: https://open-meteo.com/en/docs

### Alur Pengambilan & Penampilan Data
1. `RetrofitClient` menyediakan instance Retrofit dengan `GsonConverterFactory` dan `HttpLoggingInterceptor` (timeout 15 detik).
2. `WeatherRepository` mengeksekusi panggilan API pada `Dispatchers.IO`, memetakan DTO respons JSON menjadi model domain (`WeatherDashboardData`, `CurrentWeather`, `HourlyForecastItem`, `DailyForecastItem`), serta menerjemahkan kode cuaca WMO melalui `WeatherCodeHelper`.
3. `WeatherViewModel` mengelola state reaktif menggunakan `StateFlow` (`WeatherUiState.Loading`, `WeatherUiState.Success`, `WeatherUiState.Error`, dan `SearchUiState`).
4. Komponen UI Jetpack Compose mengonsumsi state secara *lifecycle-aware* melalui `collectAsStateWithLifecycle()`.

---

## Tampilan Halaman Aplikasi

### 1. Home Screen (Beranda)
Menampilkan header aplikasi **WeatherNow**, tombol *refresh*, kolom pencarian kota, kartu utama informasi cuaca bergradasi biru dengan tombol favorit dan waktu pembaruan, tiga kartu metrik (**Kelembapan**, **Kec. Angin**, **Terasa**), serta ringkasan **Prakiraan Cuaca 7 Hari**.

| Dark Mode | Light Mode |
| :---: | :---: |
| ![Home Screen Dark](docs/screenshots/home-dark.png) | ![Home Screen Light](docs/screenshots/home-light.png) |

### 2. Forecast Screen (Prakiraan)
Menampilkan **Prakiraan 24 Jam ke Depan** dalam daftar gulir horizontal (`LazyRow`), kartu detail hari terpilih (**Hari Ini** beserta suhu maksimum & minimum), serta daftar **Prakiraan 7 Hari** yang dapat dipilih pengguna.

| Prakiraan 24 Jam & Detail (Dark) | Daftar 7 Hari Lengkap (Dark) | Halaman Prakiraan (Light) |
| :---: | :---: | :---: |
| ![Forecast Dark](docs/screenshots/forecast-dark.png) | ![Forecast 7 Days Dark](docs/screenshots/forecast-7days-dark.png) | ![Forecast Light](docs/screenshots/forecast-light.png) |

### 3. Favorite Cities (Kota Favorit)
Menampilkan daftar kota yang telah ditandai sebagai favorit lengkap dengan suhu dan kondisi cuaca terkini, opsi mengetuk kota untuk melihat detail lengkap di Beranda, serta ikon tempat sampah untuk menghapus kota favorit satu per satu.

| Dark Mode | Light Mode |
| :---: | :---: |
| ![Favorites Dark](docs/screenshots/favorites-dark.png) | ![Favorites Light](docs/screenshots/favorites-light.png) |

### 4. Settings (Pengaturan)
Menyediakan pengaturan **Tampilan Tema**, **Satuan Suhu** (`°C` / `°F`), **Bahasa Aplikasi** (`Bahasa Indonesia` / `English`), serta kartu **Informasi Aplikasi**.

| Pengaturan (Dark Mode) | Informasi Aplikasi (Dark Mode) | Pengaturan (Light Mode) |
| :---: | :---: | :---: |
| ![Settings Dark](docs/screenshots/settings-dark.png) | ![Settings App Info Dark](docs/screenshots/settings-info-dark.png) | ![Settings Light](docs/screenshots/settings-light.png) |

---

## Dukungan Tema (Light Mode & Dark Mode)

WeatherNow menerapkan sistem tema Material Design 3 melalui [`Theme.kt`](app/src/main/java/com/example/weathernow/ui/theme/Theme.kt) dan [`Color.kt`](app/src/main/java/com/example/weathernow/ui/theme/Color.kt) yang dapat diatur menjadi **Light Mode**, **Dark Mode**, atau **System Default** dan tersimpan secara persisten di DataStore:

- **Dark Mode**: Menggunakan latar belakang navy gelap (`#0A192F`), permukaan kartu (`#132742` dan `#1B3659`), teks terang (`#F0F4F8`), serta aksen biru cyan (`#38A4D8`) untuk kontras yang nyaman di mata.
- **Light Mode**: Menggunakan latar belakang biru sangat terang (`#F5F8FC`), permukaan kartu putih bersih (`#FFFFFF`), teks navy gelap (`#102A43`), serta aksen biru (`#247BA0`).
- Warna *status bar* dan *navigation bar* sistem Android ikut menyesuaikan tema aktif secara otomatis melalui `WindowCompat.getInsetsController`.

---

## Multi-bahasa

WeatherNow mendukung dua bahasa yang dapat diganti langsung dari menu **Pengaturan**:
- **Bahasa Indonesia** (`values-id/strings.xml` dan `values-in/strings.xml`, default aplikasi).
- **English** (`values/strings.xml`).

Perubahan bahasa diterapkan secara langsung (*instant reactive update*) menggunakan `CompositionLocalProvider(LocalConfiguration, LocalContext)` pada `MainActivity.kt`, diikuti pembaruan otomatis untuk deskripsi kondisi cuaca (`WeatherCodeHelper.kt`), format nama hari dan tanggal (`WeatherRepository.kt`), serta pesan loading dan error (`WeatherViewModel.kt`).

---

## Responsive Design

Tata letak aplikasi dirancang menggunakan Compose `Scaffold` dengan dukungan `enableEdgeToEdge()`, pengaturan `WindowInsets` (`NavigationBarDefaults.windowInsets`), serta area konten yang dapat digulir secara vertikal (`verticalScroll(rememberScrollState())` dan `LazyColumn`). Pada pengujian rotasi layar **Portrait** dan **Landscape**:
- Seluruh elemen header, kolom pencarian, tombol **Cari**, kartu informasi cuaca, dan *Bottom Navigation Bar* tampil utuh tanpa teks bertumpuk atau terpotong.
- Pada orientasi **Landscape**, konten halaman tetap dapat di-scroll dengan lancar dari atas hingga bagian bawah di dalam area antara header dan *Bottom Navigation Bar*.

| Portrait Mode | Landscape Mode |
| :---: | :---: |
| ![Home Portrait](docs/screenshots/home-portrait.png) | ![Home Landscape](docs/screenshots/home-landscape.png) |

---

## Struktur Folder Project

```text
WeatherNow/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/example/weathernow/
│       │   │   ├── MainActivity.kt
│       │   │   ├── data/
│       │   │   │   ├── local/
│       │   │   │   │   └── PreferencesManager.kt
│       │   │   │   ├── model/
│       │   │   │   │   ├── GeocodingModels.kt
│       │   │   │   │   └── WeatherModels.kt
│       │   │   │   ├── remote/
│       │   │   │   │   ├── GeocodingApiService.kt
│       │   │   │   │   ├── RetrofitClient.kt
│       │   │   │   │   └── WeatherApiService.kt
│       │   │   │   └── repository/
│       │   │   │       ├── WeatherCodeHelper.kt
│       │   │   │       └── WeatherRepository.kt
│       │   │   ├── ui/
│       │   │   │   ├── components/
│       │   │   │   │   ├── CitySearchBar.kt
│       │   │   │   │   ├── ForecastItem.kt
│       │   │   │   │   ├── WeatherHeroCard.kt
│       │   │   │   │   └── WeatherMetricCard.kt
│       │   │   │   ├── navigation/
│       │   │   │   │   ├── Screen.kt
│       │   │   │   │   └── WeatherBottomBar.kt
│       │   │   │   ├── screens/
│       │   │   │   │   ├── FavoritesScreen.kt
│       │   │   │   │   ├── ForecastScreen.kt
│       │   │   │   │   ├── HomeScreen.kt
│       │   │   │   │   └── SettingsScreen.kt
│       │   │   │   └── theme/
│       │   │   │       ├── Color.kt
│       │   │   │       ├── Theme.kt
│       │   │   │       └── Type.kt
│       │   │   └── viewmodel/
│       │   │       └── WeatherViewModel.kt
│       │   └── res/
│       │       ├── values/strings.xml
│       │       ├── values-id/strings.xml
│       │       └── values-in/strings.xml
│       └── test/java/com/example/weathernow/
│           ├── ExampleUnitTest.kt
│           └── WeatherModelsTest.kt
├── docs/
│   └── screenshots/
│       ├── favorites-dark.png
│       ├── favorites-light.png
│       ├── forecast-7days-dark.png
│       ├── forecast-dark.png
│       ├── forecast-light.png
│       ├── home-dark.png
│       ├── home-landscape.png
│       ├── home-light.png
│       ├── home-portrait.png
│       ├── settings-dark.png
│       ├── settings-info-dark.png
│       └── settings-light.png
├── gradle/
│   └── libs.versions.toml
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

---

## Cara Menjalankan Aplikasi

1. **Clone repository**
   ```bash
   git clone https://github.com/najwapuspa/WeatherNow.git
   ```
2. **Buka project melalui Android Studio**
   - Pilih menu **File > Open...** dan arahkan ke folder hasil clone `WeatherNow`.
3. **Tunggu Gradle Sync**
   - Pastikan koneksi internet aktif agar Android Studio dapat mengunduh dependensi dan menyelesaikan **Gradle Sync** tanpa error.
4. **Hubungkan emulator atau perangkat Android**
   - Gunakan **Android Emulator** atau perangkat Android fisik (minimum **Android 7.0 / API Level 24**) dengan akses internet aktif untuk memuat data dari Open-Meteo API.
5. **Jalankan aplikasi**
   - Klik tombol **Run (`▶`)** di Android Studio, atau jalankan perintah build melalui terminal:
     ```bash
     ./gradlew assembleDebug
     ```

---

## Identitas Developer

- **Nama**: Salwa Najwa Puspa
- **Project**: WeatherNow
- **Repository**: [https://github.com/najwapuspa/WeatherNow](https://github.com/najwapuspa/WeatherNow)
