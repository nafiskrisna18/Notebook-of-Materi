# 📚 Notebook-of-Materi

**Notebook-of-Materi** adalah portal materi pembelajaran berbasis web statis (*single-file*) yang dirancang dengan antarmuka modern, responsif, dan ringan. Web ini memudahkan akses terpusat ke berbagai format bahan ajar seperti **Dokumen (DOCX)**, **Presentasi (PPTX)**, dan **Web Interaktif (HTML)**.

Dibangun tanpa *framework* atau *dependency* eksternal yang berat (Vanilla HTML, CSS, dan JavaScript), sehingga cepat dimuat dan tetap berfungsi dengan baik saat digunakan secara *offline*.

---

## ✨ Fitur Utama

- **Dashboard & Ringkasan Statistik**: Menampilkan total mata pelajaran serta jumlah file per format (`DOCX`, `PPTX`, `HTML`) secara otomatis.
- **Tema Terang & Gelap (Dark Mode)**: Dilengkapi tombol *toggle* tema dengan fitur *anti-FOUC* (tidak berkedip saat dimuat), mengikuti preferensi sistem, dan tersimpan di `localStorage`.
- **Jam & Tanggal Real-Time**: Menampilkan waktu langsung dengan format Indonesia beserta sapaan dinamis (Pagi/Siang/Sore/Malam).
- **Pencarian Global & Filter Kategori**:
  - Cari judul atau nama file di seluruh mata pelajaran dari halaman beranda.
  - Tekan tombol `/` pada *keyboard* untuk fokus cepat ke kolom pencarian.
  - Filter materi per format (`Semua`, `DOCX`, `PPTX`, `HTML`) di halaman detail.
- **Pratinjau Web Interaktif (Modal Iframe)**: File `.html` dapat langsung dibuka di dalam modal pratinjau tanpa berpindah halaman, lengkap dengan mode **Layar Penuh** dan tombol **Tab Baru**.
- **Navigasi Berbasis Hash (`#`)**: Mendukung tombol *Back/Forward* pada browser serta akses langsung ke mata pelajaran tertentu (misalnya `index.html#informatika`).
- **Aksesibilitas & Responsif**: Mendukung navigasi keyboard (`Esc` untuk menutup modal), *breadcrumb*, tombol *Scroll to Top*, dan pengaturan `prefers-reduced-motion`.

---

## 📖 Daftar Mata Pelajaran & Materi

Saat ini portal mencakup **3 mata pelajaran** dengan total **53 file materi**:

| Mata Pelajaran | Deskripsi | DOCX | PPTX | HTML | Total |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Informatika** | Ilmu Komputer, Algoritma, dan Teknologi Informasi | 1 | 10 | 10 | **21** |
| **KKA** | Koding dan Kecerdasan Artifisial | 1 | 7 | 7 | **15** |
| **DDPK-TJKT** | Dasar-dasar Program Keahlian Teknik Jaringan Komputer dan Telekomunikasi | 1 | 8 | 8 | **17** |
| **Total** | | **3** | **25** | **25** | **53** |

---

## 📁 Struktur Folder

Pastikan struktur direktori lokal atau repositori GitHub sesuai dengan konfigurasi di dalam `index.html` (perhatikan huruf besar/kecil atau *case-sensitive*):

```text
Notebook-of-Materi/
├── index.html
├── Informatika/
│   ├── dokumen-informatika.docx
│   ├── pptx/
│   │   ├── materi-00.pptx
│   │   ├── materi-01.pptx
│   │   └── ... (hingga materi-09.pptx)
│   └── web/
│       ├── umum.html
│       ├── bab1.html
│       └── ... (hingga bab9.html)
├── KKA/
│   ├── dokumen-kka.docx
│   ├── pptx/
│   │   ├── materi-00.pptx
│   │   └── ... (hingga materi-06.pptx)
│   └── web/
│       ├── umum.html
│       └── ... (hingga bab6.html)
└── DDPK-TJKT/
    ├── dokumen-ddpk-tjkt.docx
    ├── pptx/
    │   ├── materi-00.pptx
    │   └── ... (hingga materi-07.pptx)
    └── web/
        ├── umum.html
        └── ... (hingga bab7.html)
```

---

## 🚀 Cara Menjalankan

### 1. Secara Lokal
1. *Clone* atau unduh repositori ini:
   ```bash
   git clone https://github.com/nafiskrisna18/Notebook-of-Materi.git
   ```
2. Buka file `index.html` langsung di browser, **atau** gunakan ekstensi **Live Server** di VS Code agar fitur pratinjau *iframe* HTML berjalan lebih optimal.

### 2. Deploy ke GitHub Pages
1. Buka tab **Settings** pada repositori GitHub Anda.
2. Masuk ke menu **Pages** di sidebar kiri.
3. Pada bagian **Build and deployment**, pilih **Source: Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu beberapa saat hingga web aktif di `https://nafiskrisna18.github.io/Notebook-of-Materi/`.

---

## ⚙️ Kustomisasi Data Materi

Seluruh daftar file diatur secara terpusat di dalam array `MATERI_DATA` pada bagian `<script>` di file `index.html`. Anda dapat menambah, menghapus, atau mengubah materi dengan format berikut:

```javascript
{
  type: "docx" | "pptx" | "html",
  title: "Judul Tampilan di Kartu",
  file: "path/relatif/ke/file.ext"
}
```

---

## 🛠️ Teknologi yang Digunakan

- **HTML5** (Struktur semantik & modal dialog)
- **CSS3** (Custom Properties / Design Tokens, CSS Grid, Flexbox, animasi transisi)
- **Vanilla JavaScript (ES6+)** (Rendering dinamis, filter, pencarian, *hash routing*, manajemen tema)
- **Google Fonts** (*Plus Jakarta Sans* dengan *fallback* font sistem)
- **Inline SVG** (Ikon tanpa dependensi CDN eksternal)

---

## 📄 Lisensi

Proyek ini bebas digunakan dan dimodifikasi untuk keperluan pembelajaran.