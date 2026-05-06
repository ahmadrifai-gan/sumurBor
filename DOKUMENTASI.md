# Sumur Bor Bali - Website Documentation

## 📋 Tentang Proyek
Website untuk memperkenalkan usaha pengeboran sumur "Sumur Bor Bali" dengan tampilan profesional, responsif, dan user-friendly.

## 📁 Struktur File

```
sumur-bor/
├── src/
│   ├── components/
│   │   ├── Header.astro          # Header/Navbar dengan navigation
│   │   ├── Footer.astro          # Footer dengan informasi kontak
│   │   ├── Hero.astro            # Hero section yang reusable
│   │   ├── ServiceCard.astro     # Card component untuk layanan
│   │   └── Welcome.astro         # Komponen welcome (bisa dihapus)
│   │
│   ├── layouts/
│   │   └── Layout.astro          # Main layout dengan global styles
│   │
│   ├── pages/
│   │   ├── index.astro           # Halaman Beranda
│   │   ├── tentang.astro         # Halaman Tentang Kami
│   │   ├── layanan.astro         # Halaman Detail Layanan
│   │   ├── galeri.astro          # Halaman Galeri Proyek
│   │   └── kontak.astro          # Halaman Kontak
│   │
│   └── assets/
│       ├── gambar/               # Folder untuk gambar
│       └── vidio/                # Folder untuk video
│
├── public/                        # Static assets (favicon, dll)
├── astro.config.mjs              # Konfigurasi Astro
├── tsconfig.json                 # TypeScript configuration
├── package.json                  # Dependencies dan scripts
└── README.md                      # File dokumentasi ini
```

## 🎨 Warna & Design System

Warna utama yang digunakan dalam website:
- **Primary Color**: `#0066cc` (Biru)
- **Secondary Color**: `#00a3ff` (Biru muda)
- **Dark Color**: `#1a1a1a` (Hitam)
- **Light Color**: `#f5f5f5` (Putih gading)
- **Text Color**: `#333` (Abu-abu gelap)

## 📄 Halaman & Konten

### 1. **Beranda (index.astro)**
- Hero section dengan call-to-action
- Bagian layanan dengan 4 service cards
- Statistik prestasi perusahaan
- Bagian "Mengapa Memilih Kami"
- Call-to-action section terakhir

### 2. **Tentang Kami (tentang.astro)**
- Sejarah perusahaan
- Misi, Visi, dan Nilai perusahaan
- Tim profesional dengan avatar
- Deskripsi detail setiap anggota tim

### 3. **Layanan (layanan.astro)**
- Detail 4 layanan utama dengan fitur
- Paket harga (Dasar, Standar, Premium)
- Proses pengeboran 6 langkah
- Responsive pricing cards

### 4. **Galeri (galeri.astro)**
- Grid galeri dengan 8+ proyek
- Info detail setiap proyek (lokasi, deskripsi)
- Statistik pencapaian perusahaan
- Call-to-action untuk kontak

### 5. **Kontak (kontak.astro)**
- Form kontak lengkap
- Informasi kontak: alamat, telepon, email, WhatsApp
- Jam operasional
- Lokasi kantor (placeholder map)
- FAQ section dengan 6 pertanyaan umum

## 🚀 Cara Menjalankan

### Development Mode
```bash
npm run dev
```
Website akan berjalan di `http://localhost:3000`

### Build untuk Production
```bash
npm run build
```
Hasil build akan tersimpan di folder `dist/`

### Preview Production Build
```bash
npm run preview
```

## 🔧 Komponen Utama

### Header.astro
- Logo dengan nama bisnis
- Navigation menu (Beranda, Tentang, Layanan, Galeri, Kontak)
- Sticky header saat scroll
- Responsive untuk mobile

### Footer.astro
- Informasi perusahaan singkat
- Menu layanan links
- Informasi kontak
- Jam operasional
- Copyright

### Hero.astro
- Full-width section dengan background gradient
- Customizable title, subtitle, dan CTA
- Animation saat loading
- Props yang flexible

### ServiceCard.astro
- Card component untuk menampilkan layanan
- Icon, judul, dan deskripsi
- Hover effect
- Responsive grid

## 📝 Customization Tips

### Mengubah Kontak
Edit kontak di lokasi:
- **Header.astro**: Untuk navigasi links
- **Footer.astro**: Informasi kontak di footer
- **kontak.astro**: Halaman kontak lengkap

### Menambah Layanan
1. Edit `index.astro` dan `layanan.astro`
2. Tambah `<ServiceCard>` component baru
3. Update jumlah grid columns di CSS jika diperlukan

### Menambah Galeri
1. Upload gambar ke `src/assets/gambar/`
2. Duplikat `.gallery-item` div di `galeri.astro`
3. Update informasi proyek

### Mengubah Warna
Edit CSS variables di `Layout.astro`:
```css
:root {
  --primary-color: #0066cc;  /* Ubah warna utama di sini */
  --secondary-color: #00a3ff; /* Ubah warna sekunder di sini */
  /* dll... */
}
```

## 📱 Responsive Design

Website sudah responsive untuk:
- 📱 Mobile (< 500px)
- 📱 Tablet (500px - 768px)
- 💻 Desktop (> 768px)

Breakpoint utama:
- `@media (max-width: 768px)`
- `@media (max-width: 500px)` 

## 🔐 SEO & Meta

Setiap halaman memiliki:
- Title yang deskriptif
- Meta description
- Meta keywords
- Lang attribute: `id` (Bahasa Indonesia)

## 📦 Dependencies

- **Astro**: ^6.2.2 - Static site generator
- **Node.js**: >=22.12.0

## 💡 Tips Pengembangan

1. **Tambah Image**: Gunakan folder `src/assets/gambar/`
2. **Tambah Video**: Gunakan folder `src/assets/vidio/`
3. **Styling**: Gunakan `<style is:scoped>` untuk component styles
4. **Global CSS**: Taruh di `Layout.astro` dengan `<style is:global>`
5. **Font**: Default menggunakan 'Segoe UI', Tahoma, Geneva

## 🎯 Next Steps

1. **Tambahkan gambar asli** di folder `src/assets/gambar/`
2. **Update informasi kontak** dengan data real Anda
3. **Sesuaikan harga dan deskripsi** layanan
4. **Tambah testimonial pelanggan** (optional)
5. **Setup form handler** untuk contact form
6. **Deploy ke hosting** (Vercel, Netlify, dsb)

## 📞 Support

Untuk bantuan lebih lanjut, silakan hubungi tim development atau dokumentasi resmi Astro di https://docs.astro.build

---

**Dibuat dengan ❤️ untuk Sumur Bor Bali**
