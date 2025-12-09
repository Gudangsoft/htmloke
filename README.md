# 🎓 Template Website Sekolah - SMA Nusantara

Template website sekolah modern yang responsif dan lengkap, dibuat dengan HTML5 dan CSS3 murni (tanpa framework). Cocok untuk website SMA/SMK/Sekolah Menengah.

## 📋 Daftar Isi
- [Fitur](#fitur)
- [Struktur File](#struktur-file)
- [Halaman yang Tersedia](#halaman-yang-tersedia)
- [Cara Menggunakan](#cara-menggunakan)
- [Kustomisasi](#kustomisasi)
- [Komponen & Penjelasan Kode](#komponen--penjelasan-kode)
- [Browser Support](#browser-support)

---

## ✨ Fitur

✅ **5 Halaman Lengkap** - Beranda, Tentang, Program, Galeri, Kontak  
✅ **Responsive Design** - Tampil sempurna di desktop, tablet, dan mobile  
✅ **Modern UI/UX** - Desain bersih dengan gradient dan efek hover  
✅ **CSS Variables** - Mudah mengubah tema warna  
✅ **Semantic HTML** - Struktur kode yang rapi dan SEO-friendly  
✅ **Form Validasi** - Formulir pendaftaran & kontak dengan validasi  
✅ **Komentar Lengkap** - Setiap kode diberi penjelasan detail  
✅ **No Dependencies** - Tidak perlu library/framework eksternal  

---

## 📁 Struktur File

```
web-sekolah-template/
│
├── index.html          # Halaman beranda (homepage)
├── tentang.html        # Halaman profil & sejarah sekolah
├── program.html        # Halaman program akademik & ekstrakurikuler
├── galeri.html         # Halaman galeri foto kegiatan
├── kontak.html         # Halaman kontak & formulir pendaftaran
├── README.md           # Dokumentasi project (file ini)
│
├── css/
│   └── styles.css      # Stylesheet utama dengan komentar lengkap
│
├── js/
│   └── (kosong - untuk file JavaScript custom Anda)
│
└── images/
    └── (kosong - untuk menyimpan foto/gambar)
```

---

## 📄 Halaman yang Tersedia

### 1. **index.html** - Beranda
**Konten:**
- Hero section dengan tagline sekolah
- Sambutan Kepala Sekolah
- 6 keunggulan sekolah (card layout)
- Berita & pengumuman terbaru
- Footer dengan 3 kolom informasi

**Fungsi Utama:**
- Landing page yang menarik untuk first impression
- Menampilkan highlight informasi sekolah
- CTA (Call-to-Action) untuk pendaftaran

---

### 2. **tentang.html** - Tentang Kami
**Konten:**
- Profil sekolah dengan statistik (40+ tahun, 5000+ alumni)
- Visi & Misi sekolah
- Timeline sejarah sekolah (5 milestone)
- 8 fasilitas utama sekolah
- Struktur organisasi (tabel)

**Fungsi Utama:**
- Membangun kredibilitas dan kepercayaan
- Menjelaskan filosofi dan nilai-nilai sekolah
- Menampilkan fasilitas lengkap

---

### 3. **program.html** - Program Sekolah
**Konten:**
- 3 peminatan akademik (IPA, IPS, Bahasa)
- 20+ ekstrakurikuler (4 kategori)
- 6 program unggulan (Olimpiade, Bilingual, dll)
- Jadwal kegiatan tahunan (tabel)

**Fungsi Utama:**
- Menjelaskan pilihan jurusan dan kurikulum
- Showcase aktivitas siswa di luar kelas
- Menampilkan program differensiasi sekolah

---

### 4. **galeri.html** - Galeri Foto
**Konten:**
- 30+ placeholder foto dalam 4 kategori:
  - Akademik (6 foto)
  - Ekstrakurikuler (8 foto)
  - Acara spesial (8 foto)
  - Fasilitas (6 foto)
- Overlay dengan deskripsi saat hover
- Link ke media sosial

**Fungsi Utama:**
- Visual showcase kegiatan dan fasilitas
- Membangun engagement melalui foto
- Placeholder siap diganti dengan foto asli

---

### 5. **kontak.html** - Kontak & Pendaftaran
**Konten:**
- Informasi kontak lengkap (alamat, telepon, email)
- Placeholder Google Maps
- Formulir pendaftaran siswa baru (12 field)
- Formulir kontak umum (4 field)
- 6 FAQ (Frequently Asked Questions)

**Fungsi Utama:**
- Memudahkan calon siswa mendaftar
- Menjawab pertanyaan umum
- Konversi visitor menjadi pendaftar

---

## 🚀 Cara Menggunakan

### Metode 1: Buka Langsung di Browser
1. Extract folder `web-sekolah-template`
2. Double-click file `index.html`
3. Website akan terbuka di browser default Anda

### Metode 2: Menggunakan Live Server (Recommended)
```powershell
# Jika sudah install Python
cd web-sekolah-template
python -m http.server 8000

# Buka browser: http://localhost:8000
```

### Metode 3: Menggunakan VS Code Live Server
1. Install extension "Live Server" di VS Code
2. Buka folder `web-sekolah-template` di VS Code
3. Klik kanan `index.html` → "Open with Live Server"

---

## 🎨 Kustomisasi

### 1. Mengubah Warna Tema
Edit file `css/styles.css`, bagian CSS Variables:

```css
:root {
  --primary-color: #1e40af;      /* Biru primary */
  --secondary-color: #3b82f6;    /* Biru terang */
  --accent-color: #10b981;       /* Hijau aksen */
  /* ... ubah sesuai keinginan */
}
```

**Contoh tema lain:**
- **Merah:** `--primary-color: #dc2626;`
- **Hijau:** `--primary-color: #059669;`
- **Ungu:** `--primary-color: #7c3aed;`

---

### 2. Mengganti Nama & Informasi Sekolah
Cari dan replace di semua file HTML:
- `SMA Nusantara` → Nama sekolah Anda
- `Jl. Pendidikan No. 123` → Alamat sekolah Anda
- `(021) 1234-5678` → Nomor telepon Anda
- `info@smanusantara.sch.id` → Email sekolah Anda

**Cara cepat (VS Code):**
1. Tekan `Ctrl + Shift + F` (Find in Files)
2. Ketik "SMA Nusantara"
3. Ganti semua dengan nama sekolah Anda

---

### 3. Menambahkan Foto/Gambar
1. Simpan foto di folder `images/`
2. Edit file HTML, ganti placeholder dengan:
   ```html
   <img src="images/nama-foto.jpg" alt="Deskripsi">
   ```

**Contoh untuk galeri:**
```html
<!-- Sebelum (placeholder) -->
<div class="placeholder-img">📸</div>

<!-- Sesudah (foto asli) -->
<img src="images/kegiatan-olahraga.jpg" alt="Kegiatan Olahraga">
```

---

### 4. Menghubungkan Form ke Backend
Edit file `kontak.html`, bagian JavaScript `handleFormSubmit()`:

```javascript
// Uncomment dan sesuaikan dengan endpoint API Anda
fetch('/api/submit-form', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(data)
})
.then(response => response.json())
.then(result => {
  alert('Formulir berhasil dikirim!');
})
```

**Backend options:**
- **PHP:** Buat file `submit.php` untuk handle POST request
- **Node.js:** Gunakan Express.js dengan endpoint POST
- **Google Forms:** Embed Google Forms sebagai alternatif
- **Email Service:** Gunakan EmailJS atau FormSpree

---

## 🧩 Komponen & Penjelasan Kode

### 1. Header & Navigation
**File:** Semua halaman HTML  
**Lokasi:** Tag `<header class="site-header">`

**Fitur:**
- Sticky header (tetap di atas saat scroll)
- Responsive menu (hamburger menu di mobile)
- Active state untuk halaman aktif

**CSS Terkait:**
```css
.site-header {
  position: sticky;    /* Header tetap di atas */
  top: 0;
  z-index: 1000;      /* Di atas elemen lain */
}
```

---

### 2. Hero Section
**File:** `index.html`, semua halaman  
**Lokasi:** Tag `<section class="hero">`

**Fitur:**
- Background gradient yang menarik
- CTA buttons dengan efek hover
- Typography yang jelas dan mudah dibaca

**CSS Terkait:**
```css
.hero {
  background: linear-gradient(135deg, #3b82f6, #8b5cf6);
  padding: 4rem 0;
}
```

---

### 3. Grid Layout (Card System)
**File:** Semua halaman  
**Lokasi:** Class `.grid` dan `.card`

**Fitur:**
- Auto-responsive (3 kolom → 2 kolom → 1 kolom)
- Card dengan shadow dan hover effect
- Flexibel untuk berbagai konten

**CSS Terkait:**
```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  /* Auto adjust kolom berdasarkan lebar */
}
```

---

### 4. Form Components
**File:** `kontak.html`  
**Lokasi:** Class `.form-group`

**Fitur:**
- Input dengan validasi HTML5 (required, type)
- Focus state yang jelas (border + shadow)
- Label dan placeholder informatif

**CSS Terkait:**
```css
.form-group input:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(30, 64, 175, 0.1);
}
```

---

### 5. Gallery Grid
**File:** `galeri.html`  
**Lokasi:** Class `.gallery-grid` dan `.gallery-item`

**Fitur:**
- Grid responsif 3-4 kolom
- Hover overlay dengan deskripsi
- Aspect ratio 4:3 untuk konsistensi

**CSS Terkait:**
```css
.gallery-item:hover img {
  transform: scale(1.1);  /* Zoom effect */
}

.gallery-overlay {
  transform: translateY(100%);  /* Hidden by default */
}

.gallery-item:hover .gallery-overlay {
  transform: translateY(0);     /* Show on hover */
}
```

---

### 6. Responsive Design
**File:** `css/styles.css`  
**Lokasi:** `@media` queries

**Breakpoints:**
- **Desktop:** > 768px (default)
- **Tablet:** ≤ 768px
- **Mobile:** ≤ 480px

**Contoh:**
```css
@media (max-width: 768px) {
  .main-nav ul {
    flex-direction: column;  /* Stack vertical */
  }
  
  .grid {
    grid-template-columns: 1fr;  /* Single column */
  }
}
```

---

### 7. CSS Variables (Custom Properties)
**File:** `css/styles.css`  
**Lokasi:** `:root { }`

**Keuntungan:**
- Mudah mengubah tema warna
- Konsisten di seluruh halaman
- Dapat diubah via JavaScript

**Penggunaan:**
```css
/* Define */
:root {
  --primary-color: #1e40af;
}

/* Use */
.btn {
  background: var(--primary-color);
}
```

---

## 🌐 Browser Support

Template ini kompatibel dengan:
- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Opera 76+

**Fitur modern yang digunakan:**
- CSS Grid & Flexbox
- CSS Variables
- CSS Transitions
- HTML5 Semantic Elements

---

## 📝 Catatan Penting

### 1. Placeholder Content
Semua konten (teks, angka, foto) adalah contoh/placeholder. Sesuaikan dengan data sekolah Anda yang sebenarnya.

### 2. Form Handling
Form saat ini hanya menampilkan alert. Untuk production:
- Hubungkan ke backend (PHP/Node.js)
- Atau gunakan service seperti FormSpree, EmailJS
- Implementasi CAPTCHA untuk keamanan

### 3. SEO Optimization
Untuk SEO yang lebih baik, tambahkan:
- Meta tags Open Graph (untuk social media)
- Sitemap.xml
- Robots.txt
- Google Analytics
- Schema.org markup

### 4. Performance
Untuk performa optimal:
- Kompres gambar (gunakan WebP format)
- Minify CSS & JavaScript
- Implementasi lazy loading untuk gambar
- Gunakan CDN untuk hosting

### 5. Accessibility
Template sudah menggunakan:
- Semantic HTML
- Alt text untuk gambar (placeholder)
- Proper heading hierarchy
- Aria labels untuk navigasi

Untuk aksesibilitas lebih baik:
- Test dengan screen reader
- Pastikan contrast ratio cukup
- Keyboard navigation support

---

## 🛠️ Pengembangan Lanjutan

### Fitur yang Bisa Ditambahkan:
1. **Search Functionality** - Pencarian konten
2. **Blog/News Section** - Artikel berita sekolah
3. **Alumni Directory** - Database alumni
4. **E-Learning Portal** - Sistem pembelajaran online
5. **Payment Gateway** - Pembayaran SPP online
6. **Multi-language** - Bahasa Indonesia & Inggris
7. **Dark Mode** - Tema gelap
8. **Chatbot** - Customer service otomatis

### JavaScript Enhancements:
1. Smooth scroll animation
2. Image lightbox untuk galeri
3. Form validation yang lebih advanced
4. Loading animation
5. Scroll reveal effects

---

## 📧 Support & Kontribusi

Template ini dibuat untuk tujuan edukasi dan dapat digunakan secara gratis untuk project sekolah.

**Untuk pertanyaan atau issue:**
- Buat issue di repository (jika di GitHub)
- Atau hubungi developer

**Lisensi:** Free to use (MIT License)

---

## 🎉 Kesimpulan

Template ini menyediakan foundation yang solid untuk website sekolah. Dengan kustomisasi yang tepat, Anda bisa membuat website profesional tanpa perlu framework yang kompleks.

**Langkah selanjutnya:**
1. ✅ Ganti placeholder content dengan data asli
2. ✅ Upload foto/gambar ke folder `images/`
3. ✅ Sesuaikan warna tema dengan identitas sekolah
4. ✅ Hubungkan form ke backend
5. ✅ Deploy ke hosting (Netlify, Vercel, atau cPanel)

**Selamat membuat website sekolah! 🚀**

---

*Last updated: December 2025*
