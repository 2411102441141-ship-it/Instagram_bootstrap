# README — Tugas Profil Instagram (Bootstrap Grid)

## 1. Mengapa memilih konfigurasi col-* tertentu untuk tiap breakpoint?
- **col-12 (Mobile):** 1 gambar per baris → agar jelas, tidak sesak.  
- **col-sm-6 (Tablet Kecil):** 2 gambar per baris → memanfaatkan ruang ekstra.  
- **col-md-4 (Tablet):** 3 gambar per baris → seimbang, umum dipakai di Instagram.  
- **col-lg-3 (Desktop):** 4 gambar per baris → konten lebih banyak terlihat sekaligus, kurangi scrolling.  

---

## 2. Bagaimana tombol "Edit Profile" tetap mudah dijangkau di mobile?
- **Flexbox Utilities (d-flex, flex-grow-1):** tombol melebar otomatis memenuhi lebar layar → target sentuh besar dan mudah ditekan.  
- **Urutan dengan order-*:** tombol "Edit Profil" memakai `order-2 order-sm-1`:  
  - Mobile → muncul di urutan kedua.  
  - Tablet ke atas → berpindah jadi urutan pertama.  
  → Menjamin tombol aksi utama selalu strategis sesuai ukuran layar.  

---

## 3. Jika postingan bertambah jadi 50, apa potensi masalah & solusi grid?
- **Masalah Kinerja:** halaman lambat karena 50 gambar besar.  
- **Masalah UX:** scrolling terlalu panjang.  
- **Solusi Grid:** Bootstrap grid tetap rapi & responsif otomatis → tinggal tambah `<div class="col-...">`.  
- **Solusi Tambahan:** gunakan *Lazy Loading* untuk efisiensi muat gambar, atau *Infinite Scroll* / *Pagination* agar UX lebih nyaman.  
