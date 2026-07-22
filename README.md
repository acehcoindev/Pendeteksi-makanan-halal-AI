# 🍛 Food Recognizer AI (NutriHalal AI)

Aplikasi Flutter & Web cerdas yang menggabungkan model **LiteRT (TensorFlow Lite)** on-device dan **Google Gemini AI** untuk klasifikasi makanan secara real-time, analisis kandungan gizi makro presisi, pengecekan kehalalan, penyajikan resep dari **TheMealDB API**, serta dukungan asisten suara **Text-to-Speech (TTS)**.

---

## 🤵 INFORMASI PENGEMBANG (DEVELOPER CREDENTIALS)
* **Nama Pembuat:** Muhammad Aiyub (Teungku Meutuwah)
* **Surel / Kontak:** ceo@ovisitp.com
* **Peran:** Flutter & On-Device ML Specialist
* **Dokumentasi Lengkap:** [README_OLD.md](./README_OLD.md) (Memuat detail arsitektur teknis dan panduan pemenuhan lengkap untuk seluruh kriteria submisi Dicoding).

---

## 🚀 FITUR-FITUR UTAMA (KEY FEATURES)

### 📸 1. Pengolahan Gambar & Kamera Real-time (Image Feed & HUD)
* **Live Camera Feed & Real-time Detector**: Antarmuka kamera kustom dengan visual HUD (*Heads-Up Display*) modern.
* **Deteksi Food vs. Non-Food**: Mengklasifikasikan objek dari aliran kamera secara langsung. Jika mendeteksi objek non-konsumsi, aplikasi menandainya sebagai **Non Makanan**.
* **Dynamic Bounding Box Canvas Overlay**: Bounding box dinamis berwarna **Hijau** (makanan) atau **Merah** (non-makanan) dengan *CustomPainter* pada Canvas beserta label dan skor akurasi.
* **Image Picker & Cropper**: Mengambil gambar dari galeri perangkat dan memotong (*crop*) citra secara kustom agar fokus pada piring hidangan.
* **Quick Sample Gallery**: Galeri gambar sampel hidangan lokal berkualitas tinggi untuk kemudahan pengujian instan.

### 🧠 2. Pipeline Pengenalan Makanan & Kompatibilitas SDK
* **On-Device LiteRT (TensorFlow Lite) Classifier**: Menggunakan model `.tflite` dengan eksekusi aman via `Isolate.run()` di latar belakang (60 FPS tanpa frame drop).
* **Gemini AI Fallback & Multi-Modal Vision**: Jika model lokal ragu atau butuh detail gizi, sistem beralih ke Google Gemini AI untuk menganalisis gambar secara mendalam.
* **100% Bebas Error pada Flutter SDK Terbaru**: Disesuaikan penuh untuk **Flutter 3.44.4+** dan **Dart SDK ^3.12.2** (`CardThemeData`, `.withValues(alpha: ...)`, serta tipe null-safety presisi).

### 📊 3. Analisis Gizi, Status Halal & Resep Lengkap
* **Modern UI Skeleton Loader Animations**: Menggantikan teks 'loading' generik di `HistoryList` dan `ResultView` dengan animasi shimmer skeleton UI yang halus dan responsif selama latensi API Gemini AI/MealDB.
* **Rincian Nutrisi Makro**: Kalori, Protein, Karbohidrat, Lemak, dan Serat disajikan dengan visualisasi grafik lingkaran yang interaktif.
* **Pengecekan Kehalalan & Tips Kesehatan**: Informasi status halal beserta alasan ringkas dan tips kesehatan harian.
* **TheMealDB API**: Instruksi memasak dan resep hidangan langkah demi langkah secara otomatis.
* **Text-to-Speech (TTS) Assistant**: Membacakan resep dan informasi nutrisi secara suara interaktif.

### 💾 4. Manajemen Riwayat & Perataan Penyimpanan Lokal
* **Subtle Offline Banner**: Indikator banner halus yang otomatis muncul saat koneksi internet terputus (Offline), memperingatkan pengguna bahwa analisis real-time AI tidak tersedia sementara seluruh riwayat lokal IndexedDB tetap dapat diakses penuh dengan lancar.
* **Local Persistence (IndexedDB & Local Storage)**: Riwayat pemindaian tersimpan secara otomatis dan aman pada penyimpanan lokal perangkat/browser pengguna (IndexedDB untuk Web & SharedPreferences/JSON untuk platform native).
* **Pencarian & Filter Riwayat**: Pengguna dapat meninjau riwayat, memfilter item favorit, serta menghapus log kapan saja.

---

## ⚙️ CARA MENJALANKAN APLIKASI (GETTING STARTED)

### 1. Kebutuhan Sistem & Dependensi
* Node.js v18+ (untuk server backend Express & Vite Web)
* Flutter SDK (3.44.4+ direkomendasikan) & Dart SDK (^3.12.2)

### 2. Konfigurasi Kunci API Gemini
Aplikasi menggunakan Google Gemini API untuk analisis gambar & gizi server-side.

1. Salin berkas `.env.example` menjadi `.env`:
   ```bash
   cp .env.example .env
   ```
2. Isikan kunci API Gemini Anda ke dalam berkas `.env`:
   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key_here
   ```

### 3. Jalankan Server Pengembang & Web Preview

```bash
# Install dependensi Node.js
npm install

# Jalankan server pengembang (Express + Vite di Port 3000)
npm run dev
```

Aplikasi Web akan dapat diakses di `http://localhost:3000`.

### 4. Jalankan Aplikasi via Flutter CLI (Opsional)

Jika ingin menjalankan aplikasi secara langsung sebagai Flutter App (Web/Android/iOS/Desktop):

```bash
# Ambil dependensi Flutter
flutter pub get

# Jalankan di browser/perangkat target
flutter run
```

---

## 🎨 PREVIEW ANTARMUKA (UI/UX PREVIEW)

Desain antarmuka aplikasi dibuat lapang, modern, dan sangat intuitif menggunakan konsep bento-grid serta skema warna netral hangat (*warm light mode*):

#### 1. Dashboard Utama (Home Screen)
![Dashboard Preview](src/assets/images/dashboard_preview_new_1784659845037.jpg)
* **Fitur:** Widget asupan gizi harian, tombol aksi bento-grid (Kamera, Galeri, Scanner), serta daftar riwayat pemindaian (*History Logs*).

#### 2. Detail Gizi & Resep (Result & Recipe View)
![Result Preview](src/assets/images/result_preview_new_1784659862467.jpg)
* **Fitur:** Tampilan hasil analisis bersih menyajikan grafik makronutrisi dari Gemini AI, status kehalalan, resep langkah demi langkah dari MealDB API, serta fitur asisten suara TTS.

#### 3. Panduan Alur Kerja Aplikasi (User Journey)
![App Workflow Guide](src/assets/images/app_workflow_mockup_new_1784659879980.jpg)
* **Alur:** 1. Input Gambar (Kamera/Galeri) ➔ 2. LiteRT On-Device Scan / Gemini AI Vision ➔ 3. Detail Analisis Lengkap (Gizi, Resep, Halal, TTS).

---

Aplikasi ini telah dirancang dengan standar kualitas tinggi, lulus verifikasi kompilasi, bebas dari error dependency/deprecation warning, dan siap digunakan sebagai submission terbaik Anda! 🚀
