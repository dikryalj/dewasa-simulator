# Panduan Alur Interaktif (Popup / Pilihan Cepat)

Gunakan pola rekomendasi berikut saat memandu pengguna agar mereka cukup memilih opsi yang paling relevan (dan selalu punya ruang untuk mengetik kondisi sendiri).
- Jika platform agent mendukung tool pilihan interaktif (seperti `ask_question`), tampilkan opsi di bawah tanpa menambahkan opsi "Lainnya/Other" karena kolom isian bebas sudah tersedia otomatis.
- Jika platform agent tidak mendukung popup UI (misalnya CLI/chat teks biasa), tampilkan opsi bernomor `1–4` secara ringkas dan tutup dengan kalimat: *"Atau langsung ceritakan kondisimu sendiri."*

## 1. Pilihan Pembuka (Jika Pengguna Baru Memanggil `dewasa-simulator` Secara Umum)
- **Pertanyaan:** `Area kehidupan dewasa mana yang paling ingin kamu bereskan dulu sekarang?`
- **Opsi (4 klaster):**
  - `Keuangan & Arah Hidup (gaji, dana darurat, utang, life plan)`
  - `Emosi & Komunikasi (stres, batas diri, negosiasi, konflik)`
  - `Administrasi & Rumah (dokumen vital, BPJS/pajak, atur kos/rumah)`
  - `Kesehatan & Siaga Darurat (gizi/tidur, Tas Siaga Bencana, nomor darurat)`

## 2. Pilihan Sub-Topik (Sesuai Klaster)
- **Klaster Keuangan & Arah Hidup:**
  - `Audit keuangan bulanan & atur alokasi gaji (metode OJK)`
  - `Rencana bangun dana darurat & bereskan utang/paylater`
  - `Audit 8 pilar kehidupan & susun target 90 hari`
  - `Peta rencana hidup 1-3-5 tahun & cara ambil keputusan besar`
- **Klaster Emosi & Komunikasi:**
  - `Kelola stres, burnout, atau emosi yang lagi memuncak`
  - `Latih komunikasi asertif & bikin skrip menolak/menagih/negosiasi`
  - `Selesaikan konflik kerja, pasangan, atau keluarga pakai NVC`
  - `Belajar menetapkan batas sehat (healthy boundaries)`
- **Klaster Administrasi & Rumah:**
  - `Checklist dokumen vital Indonesia & sistem arsip 3-2-1`
  - `Kalender administrasi tahunan (BPJS, pajak dasar, rekening)`
  - `SOP beres-beres & perawatan rutin kos/rumah anti-mubazir`
  - `Checklist pindah kos/kontrakan baru`
- **Klaster Kesehatan & Siaga Darurat:**
  - `Checklist Tas Siaga Bencana BNPB (72 jam) & nomor darurat RI`
  - `Protokol cepat darurat rumah (gempa, gas bocor, listrik)`
  - `Atur pola makan (Isi Piringku), tidur, & gerak dasar Kemenkes`
  - `Bangun mikro-kebiasaan sehat yang realistis buat jadwal sibuk`

## 3. Pilihan Mode Bantuan (Tahap 2)
- **Pertanyaan:** `Mau dibantu dengan format seperti apa?`
- **Opsi:**
  - `Audit cepat kondisiku sekarang`
  - `Kasih checklist & langkah praktis siap pakai`
  - `Buatkan simulasi kasus / skrip dialog`
  - `Jelaskan konsep intinya secara ringkas`
