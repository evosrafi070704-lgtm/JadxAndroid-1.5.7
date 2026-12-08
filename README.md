<div align="center">

# 📱 JadxAndroid 1.5.7

**Decompile APK langsung dari HP — dibangun dari jadx 1.5.7**

[![Build Debug APK 1.5.7](https://github.com/evosrafi070704-lgtm/JadxAndroid-1.5.7/actions/workflows/build-debug-apk-157.yml/badge.svg)](https://github.com/evosrafi070704-lgtm/JadxAndroid-1.5.7/actions/workflows/build-debug-apk-157.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](jadx-1.5.7/LICENSE)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![minSdk](https://img.shields.io/badge/minSdk-26-brightgreen)
![jadx](https://img.shields.io/badge/jadx-1.5.7-orange)
![Status](https://img.shields.io/badge/status-eksperimen-yellow)

[Status](#-status-proyek) •
[Fitur](#-fitur) •
[Cara pakai](#-cara-memakai-aplikasi) •
[Build APK](#-build-apk-lewat-github-actions) •
[Masalah umum](#-pemecahan-masalah) •
[Lisensi](#-lisensi)

</div>

---

## 🚦 Status proyek

> [!WARNING]
> **Eksperimen.** jadx 1.5.7 yang dipakai di sini adalah versi **resmi untuk PC** (CLI dan GUI),
> bukan port Android. Proses build dan aplikasinya belum terbukti berjalan.
> Kalau gagal, pakai repo `JadxAndroid-1.4.7` yang memakai fork jadx khusus Android.

| Bagian | Status | Keterangan |
|---|:---:|---|
| Ekstrak zip ke repo | ✅ | Sudah diuji di sandbox |
| Pembuatan proyek Android | ✅ | Sudah diuji di sandbox |
| Build library jadx 1.5.7 | ❓ | Belum diuji di GitHub Actions |
| Build APK debug | ❓ | Belum diuji di GitHub Actions |
| Aplikasi berjalan di HP | ❓ | Belum diuji, bisa crash karena jadx 1.5.7 tidak dirancang untuk Android |

Perbarui tabel ini setelah build pertama selesai.

### Beda dengan versi 1.4.7

| | JadxAndroid 1.4.7 | JadxAndroid 1.5.7 (repo ini) |
|---|---|---|
| Sumber jadx | Fork Android (`jadx-android`) | jadx resmi untuk PC |
| Bentuk library | AAR (`com.android.library`) | JAR biasa (Java) |
| Sistem build jadx | Gradle 8.1.1 (Groovy) | Gradle 9.7.1 (Kotlin DSL) |
| Pembungkus aplikasi | Modul `app` di dalam proyek jadx | Proyek Android terpisah |
| minSdk | 21 | 26 |
| Package | `io.jadx.androidapp` | `io.jadx.androidapp157` |
| Status | Build berhasil | Eksperimen |

Karena package-nya beda, kedua aplikasi bisa terpasang di HP yang sama.

---

## ✨ Fitur

| | Fitur | Keterangan |
|---|---|---|
| 🔍 | Decompile di HP | Mengubah bytecode Dalvik (`.dex`) dari APK menjadi kode Java |
| 📂 | Pilih file lewat file picker | Memakai pemilih file bawaan Android, tanpa izin penyimpanan tambahan |
| 🧾 | Laporan hasil | Menampilkan jumlah error decompile dan lokasi hasil |
| 📦 | Ekspor ZIP | Simpan seluruh hasil sebagai satu file ZIP ke folder pilihan Anda |
| ☁️ | Build tanpa komputer | APK dibuat sepenuhnya oleh GitHub Actions |

> [!NOTE]
> jadx tidak selalu bisa mendecompile 100% kode. Sebagian method bisa gagal atau
> menghasilkan kode yang tidak rapi, ini normal untuk semua decompiler.

---

## 📱 Cara memakai aplikasi

1. Buka aplikasi **Jadx Android 1.5.7**.
2. Tekan **Pilih APK / DEX / ZIP**, lalu pilih file yang mau di-decompile.
3. Tunggu sampai muncul tulisan **Selesai**. File besar bisa memakan beberapa menit.
4. Tekan **Simpan hasil sebagai ZIP**, lalu pilih folder tujuan, misalnya Download.

Hasil decompile berisi kode Java (folder `sources`) dan resource (folder `resources`).

### Format input

| Format | Didukung | Catatan |
|---|:---:|---|
| `.apk` | ✅ | Format utama |
| `.dex` | ✅ | File dex tunggal |
| `.zip` berisi file `.dex` | ✅ | Zip yang memuat `classes.dex` dan sejenisnya |
| `.jar` / `.class` | ❌ | Butuh plugin `jadx-java-input`, belum disertakan |
| `.aab` / `.aar` | ❌ | Butuh plugin input tambahan, belum disertakan |
| `.xapk` / `.apkm` / `.apks` | ❌ | Butuh plugin input tambahan, belum disertakan |

Jadx resmi sebenarnya mendukung format yang lebih banyak. Aplikasi ini hanya menyertakan plugin
`jadx-dex-input` supaya build tetap ringan dan sederhana.

---

## 🧰 Teknologi

| Komponen | Versi | Dipakai untuk |
|---|---|---|
| jadx | 1.5.7 | Mesin decompiler |
| Gradle (build jadx) | 9.7.1 | Dari `gradlew` bawaan jadx |
| Gradle (build aplikasi) | 8.11.1 | Dipasang oleh GitHub Actions |
| Android Gradle Plugin | 8.7.3 | Membangun APK |
| JDK | 17 | Build jadx dan aplikasi |
| compileSdk | 35 | Kompilasi aplikasi |
| targetSdk | 34 | Perilaku aplikasi di Android baru |
| minSdk | 26 | Android 8.0 ke atas |
| Build-tools | 35.0.0 | Pengemasan APK |

### Plugin jadx yang disertakan

| Plugin | Fungsi | Disertakan |
|---|---|:---:|
| `jadx-core` | Mesin utama decompiler | ✅ |
| `jadx-input-api` | API untuk plugin input | ✅ |
| `jadx-zip` | Pembaca zip milik jadx | ✅ |
| `jadx-dex-input` | Membaca `.dex` dan `.apk` | ✅ |
| `jadx-java-input` | Membaca bytecode Java | ❌ |
| `jadx-smali-input` | Input file smali | ❌ |
| `jadx-xapk-input`, `jadx-apkm-input`, `jadx-apks-input` | Input paket split APK | ❌ |
| `jadx-aab-input` | Input Android App Bundle | ❌ |
| `jadx-cli`, `jadx-gui` | Aplikasi PC (baris perintah dan jendela) | ❌ |

---

## 🚀 Build APK lewat GitHub Actions

Semua dikerjakan di GitHub, tanpa komputer.

```mermaid
flowchart LR
    A[jadx-1.5.7.zip] --> B[extract-zip-157.yml]
    B --> C[Folder jadx-1.5.7]
    C --> D[build-debug-apk-157.yml]
    D --> E[JAR jadx]
    E --> F[Proyek Android]
    F --> G[JadxAndroid-1.5.7-debug.apk]
```

### Workflow

| File | Tugas | Jalan saat | Hasil |
|---|---|---|---|
| `extract-zip-157.yml` | Mengekstrak zip jadx 1.5.7 dan meng-commit source-nya | File ini di-commit, atau tombol **Run workflow** | Folder `jadx-1.5.7/` |
| `build-debug-apk-157.yml` | Membangun JAR jadx, membuat proyek Android, lalu membangun APK debug | File ini di-commit, atau tombol **Run workflow** | Artifact dan Release `jadx-1.5.7` |

Kedua file disimpan di folder `.github/workflows/`.

### Langkah

1. Upload `jadx-1.5.7.zip` ke repo (nama `jadx-1_5_7.zip` juga dikenali).
2. Buat `.github/workflows/extract-zip-157.yml`. Tunggu sampai hijau di tab **Actions**, lalu cek folder `jadx-1.5.7/` muncul di tab **Code**.
3. Buat `.github/workflows/build-debug-apk-157.yml`. Build langsung jalan.
4. Kalau hijau, buka **Releases** → `jadx-1.5.7` → **Assets**, lalu unduh `JadxAndroid-1.5.7-debug.apk`.

> [!TIP]
> Saat memasang APK, Android akan meminta izin **Install dari sumber tidak dikenal**.
> Ini normal untuk APK di luar Play Store.

### Tahapan di dalam build

| No | Langkah | Fungsi |
|:---:|---|---|
| 1 | Cek source | Memastikan `jadx-1.5.7/gradlew` ada |
| 2 | Set up JDK 17 | Java untuk Gradle |
| 3 | Set up Android SDK | Memasang platform 35 dan build-tools 35.0.0 |
| 4 | Set up Gradle 8.11.1 | Gradle untuk proyek Android |
| 5 | Build library jadx | Menjalankan build resmi jadx dan mengumpulkan JAR |
| 6 | Cek jar hasil build | Memastikan `jadx-core` dan `jadx-dex-input` terbentuk |
| 7 | Buat proyek Android | Menulis proyek `jadx-app` dan menyalin JAR ke `libs/` |
| 8 | Build debug APK | Menjalankan `assembleDebug` |
| 9 | Ganti nama APK | Menjadi `JadxAndroid-1.5.7-debug.apk` |
| 10 | Upload | Ke Artifacts dan ke Release `jadx-1.5.7` |

### Identitas aplikasi

| | |
|---|---|
| Nama aplikasi | Jadx Android 1.5.7 |
| Package | `io.jadx.androidapp157` |
| Nama file APK | `JadxAndroid-1.5.7-debug.apk` |
| Tag Release | `jadx-1.5.7` |
| Tipe build | Debug (ditandatangani dengan debug key) |

---

## 📁 Struktur repo

```
.
├── .github/
│   └── workflows/
│       ├── extract-zip-157.yml        ← ekstrak zip
│       └── build-debug-apk-157.yml    ← bangun APK debug
├── jadx-1.5.7/                        ← source jadx resmi (hasil ekstrak)
│   ├── jadx-core/
│   ├── jadx-plugins/
│   ├── gradlew
│   ├── LICENSE
│   └── NOTICE
├── jadx-1.5.7.zip                     ← zip asli
└── README.md
```

Folder `jadx-libs/` dan `jadx-app/` tidak ada di repo. Keduanya dibuat sementara oleh workflow saat build.

---

## ❓ Pemecahan masalah

| Gejala | Kemungkinan penyebab | Solusi |
|---|---|---|
| Extract gagal: *Zip jadx 1.5.7 tidak ditemukan* | Zip belum diupload, atau namanya tidak mengandung `1.5.7` / `1_5_7` | Upload zip dengan nama seperti `jadx-1.5.7.zip` |
| Build gagal: *jadx-1.5.7/gradlew tidak ada* | Source belum diekstrak | Jalankan workflow **Extract jadx 1.5.7** dulu |
| Extract gagal saat `git push` (permission denied) | GitHub Actions tidak boleh menulis ke repo | **Settings** → **Actions** → **General** → **Workflow permissions** → **Read and write permissions** |
| Gradle gagal: *Could not find or load main class GradleWrapperMain* | `gradle-wrapper.jar` tidak ikut ter-commit | Jalankan ulang **Extract jadx 1.5.7**, workflow sudah memaksa jar ini ikut ter-commit |
| *requires JDK 17 or later* | Workflow memakai JDK di bawah 17 | Pastikan `java-version: 17` |
| Gagal di langkah *Build library jadx* | Build resmi jadx bermasalah, atau versi Gradle tidak cocok | Kirim log langkah itu untuk dianalisis |
| Gagal di langkah *Build debug APK* (dexing, *D8*, *R8*, *Duplicate*) | JAR jadx desktop tidak cocok dijadikan aplikasi Android | Kirim log langkah itu, atau pakai repo versi 1.4.7 |
| Aplikasi terbuka tapi menampilkan *GAGAL: NoSuchMethodError* atau *ClassNotFoundException* | jadx 1.5.7 memakai fitur Java yang tidak ada di Android | Tidak bisa diperbaiki dari sisi workflow, pakai versi 1.4.7 |
| *GAGAL: OutOfMemoryError* | File terlalu besar untuk memori HP | Coba APK yang lebih kecil |
| *App not installed* | Versi lama dengan tanda tangan berbeda sudah terpasang | Hapus aplikasi lama, lalu pasang ulang |
| Langkah *Upload APK ke Release* gagal | Izin tulis Actions belum aktif | Aktifkan **Read and write permissions** seperti di atas |

<details>
<summary><b>Kenapa memakai dua versi Gradle?</b></summary>

jadx 1.5.7 mewajibkan Gradle 9.7.1 lewat `gradlew` miliknya. Proyek Android memakai Android Gradle
Plugin 8.7.3 yang paling cocok dengan Gradle 8.x. Jadi jadx dibangun dengan Gradle miliknya sendiri,
lalu aplikasi Android dibangun terpisah dengan Gradle 8.11.1. Dengan cara ini tidak ada file build
jadx yang perlu diubah.

</details>

<details>
<summary><b>Kenapa source diekstrak ke subfolder?</b></summary>

Supaya isi repo tetap rapi dan tidak tercampur dengan README atau file lain di root.
Folder bawaan zip (`jadx-1.5.7/`) dipertahankan apa adanya.

</details>

<details>
<summary><b>Kenapa minSdk 26, bukan 21?</b></summary>

jadx 1.5.7 memakai API Java yang baru tersedia di Android 8.0 (API 26) ke atas, seperti
`java.nio.file`. Dengan minSdk 26, tidak perlu pustaka desugaring tambahan.

</details>

<details>
<summary><b>Kenapa APK-nya debug, bukan release?</b></summary>

APK debug otomatis ditandatangani dengan debug key sehingga bisa langsung dipasang tanpa membuat
keystore. Karena debug key dibuat baru di setiap build, versi baru tidak bisa menimpa versi lama.
Hapus aplikasi lama dulu sebelum memasang yang baru.

</details>

---

## ⚖️ Catatan penggunaan

Gunakan aplikasi ini hanya untuk APK milik Anda sendiri atau yang Anda punya izin untuk
menganalisisnya. Hormati hak cipta dan hukum yang berlaku di tempat Anda.

---

## 🙏 Kredit

| Proyek | Oleh | Peran |
|---|---|---|
| [jadx](https://github.com/skylot/jadx) | Skylot dan kontributor | Pembuat decompiler |

---

## 📄 Lisensi

Proyek ini dirilis di bawah **Apache License, Version 2.0**.
Teks lengkap lisensi ada di file [jadx-1.5.7/LICENSE](jadx-1.5.7/LICENSE).

```
Copyright 2015, Skylot

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

Lihat juga file [jadx-1.5.7/NOTICE](jadx-1.5.7/NOTICE) untuk lisensi pustaka pihak ketiga yang dipakai.
