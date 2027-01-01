# Dewasa Simulator

> Hidup dewasa sering terasa seperti game simulator yang tidak ada tutorialnya. **Dewasa Simulator** adalah *AI Agent Skill* berbahasa Indonesia berbasis riset dan standar resmi (OJK, Kemenkes RI, BNPB, OECD, CFPB) yang mengubah AI agent kamu (**Gemini**, **Claude**, **Codex**, **Cursor**, dll.) menjadi mentor praktis untuk 8 pilar kehidupan dewasa.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skills Compatible](https://img.shields.io/badge/Agent%20Skills-Compatible-blue.svg)](skills/dewasa-simulator/SKILL.md)

---

## Kenapa Skill Ini Dibuat?

Banyak hal penting di dunia nyata—seperti atur gaji tanpa boncos, keluar dari jeratan paylater, simpan dokumen vital (KTP/KK/NPWP/BPJS), menolak permintaan kantor secara sopan, sampai isi Tas Siaga Bencana—jarang diajarkan di bangku sekolah atau kuliah.

Alih-alih memberi jawaban generik yang panjang dan menggurui, **Dewasa Simulator** memandu kamu secara interaktif dengan 4 mode praktis:
1. **Audit Cepat** — cek kondisi saat ini lewat 3–5 pertanyaan terukur.
2. **Checklist / SOP Praktis** — langkah konkret yang bisa langsung dikerjakan hari ini.
3. **Simulasi & Skrip** — contoh dialog siap pakai (menolak kerjaan tambahan, menagih utang dengan sopan, negosiasi, batas sehat ke keluarga).
4. **Belajar Konsep Ringkas** — inti materi berbasis riset tanpa bertele-tele.

---

## 8 Pilar yang Tercakup

| No | Pilar | Topik Utama |
| :-: | :--- | :--- |
| 1 | **Literasi Keuangan** | Rasio sehat OJK, alokasi gaji (40-30-20-10 / 50-30-20), dana darurat, strategi bebas utang/paylater |
| 2 | **Kecerdasan Emosional** | Model Salovey-Mayer, teknik jeda 90 detik, audit lingkaran kendali, cek HALT, batas sehat |
| 3 | **Administrasi Pribadi (RI)** | Daftar dokumen vital (KTP, KK, NPWP, BPJS, ijazah), sistem arsip 3-2-1, kalender administrasi tahunan |
| 4 | **Komunikasi Asertif** | Framework NVC (OFNR), skrip menolak halus, menagih utang, negosiasi & penyelesaian konflik |
| 5 | **Manajemen Rumah & Kos** | Ritme perawatan harian–6 bulanan, belanja anti-mubazir, checklist sebelum pindah kos/kontrakan |
| 6 | **Kesiapsiagaan Darurat** | Daftar nomor darurat resmi Indonesia (112, 118/119, 110, 113, SEJIWA), Tas Siaga Bencana BNPB 72 jam |
| 7 | **Kesehatan Dasar** | Pedoman Isi Piringku & CERDIK Kemenkes RI, *sleep hygiene*, mikro-kebiasaan anti-burnout |
| 8 | **Perencanaan Hidup** | Audit Roda Kehidupan 8 pilar, fokus 90 hari, peta 1–3–5 tahun, prinsip keputusan anti-FOMO |

---

## Keamanan & Anti-Halusinasi Bawaan

- **Step 0 Crisis Triage:** Jika pengguna berada dalam kondisi darurat medis, bencana, krisis kesehatan jiwa, atau sengketa hukum aktif, skill otomatis menghentikan alur kurikulum dan langsung menampilkan langkah keselamatan + nomor darurat resmi RI (**112**, **118/119**, **119 ext. 8 SEJIWA**).
- **Label Tingkat Kepastian:** Setiap saran diberi label jujur agar pengguna tahu dasar sumbernya: `[Standar Resmi]`, `[Berbasis Riset]`, atau `[Prinsip Praktis]`.
- **Anti-Mengarang Data Dinamis:** Agent dilarang menebak tarif iuran BPJS, PTKP/pajak terbaru, bunga produk bank/pinjol, atau dosis obat—dan wajib mengarahkan ke kanal resmi instansi terkait.

---

## Cara Pasang & Pakai

Skill ini mengikuti standar terbuka **Agent Skills** (`SKILL.md` + `references/`), sehingga bisa dipakai di hampir semua AI coding & personal agent.

### 1. Cara Tercepat (via CLI `skills`)
Cocok untuk **Claude Code**, **Gemini CLI**, **Codex**, **Cursor**, dan agent lain yang mendukung standar Agent Skills:

```bash
npx skills add dikryalj/dewasa-simulator
```

### 2. Pasang Manual (Clone Repo)

```bash
git clone https://github.com/dikryalj/dewasa-simulator.git
```

Lalu salin folder `skills/dewasa-simulator` ke direktori skill agent pilihanmu:

- **Claude Code:**
  ```bash
  cp -r dewasa-simulator/skills/dewasa-simulator ~/.claude/skills/dewasa-simulator
  ```
- **Gemini CLI / Antigravity:**
  ```bash
  cp -r dewasa-simulator/skills/dewasa-simulator ~/.gemini/skills/dewasa-simulator
  ```
- **OpenAI Codex:**
  ```bash
  cp -r dewasa-simulator/skills/dewasa-simulator ~/.codex/skills/dewasa-simulator
  ```
- **Per-Proyek (lintas agent):**
  Salin ke `.agents/skills/dewasa-simulator` di dalam folder proyek kamu.

### 3. Untuk Pengguna Chat AI Biasa (Tanpa Terminal)
Kalau kamu memakai chat web/HP biasa (Gemini, Claude, ChatGPT) tanpa fitur folder skill:
1. Buka file [`skills/dewasa-simulator/SKILL.md`](skills/dewasa-simulator/SKILL.md).
2. Salin isinya ke **Custom Instructions / Gems / Claude Project**.
3. Unggah berkas di dalam folder `skills/dewasa-simulator/references/` sebagai *knowledge files*.

---

## Contoh Cara Pakai (Prompt Siap Coba)

Setelah terpasang, cukup panggil atau ketik masalahmu dengan bahasa sehari-hari:

- *"Pakai skill dewasa-simulator, aku baru pertama kali kerja dan bingung atur gaji UMR biar bisa nabung dana darurat."*
- *"Bantu aku bikin skrip sopan tapi tegas buat nagih utang ke teman dekat."*
- *"Aku mau pindah kos minggu depan, kasih checklist cek kondisi kamar dan SOP pindahan dong."*
- *"Ayo audit 8 pilar hidupku sekarang, rasanya lagi burnout dan nggak tau harus mulai beresin dari mana."*
- *"Kasih checklist isi Tas Siaga Bencana sesuai standar BNPB dan nomor darurat Indonesia."*

---

## Struktur Folder

```text
dewasa-simulator/
├── LICENSE
├── README.md
├── .gitignore
└── skills/
    └── dewasa-simulator/
        ├── SKILL.md
        └── references/
            ├── 01-financial-literacy.md
            ├── 02-emotional-intelligence.md
            ├── 03-personal-administration.md
            ├── 04-communication-skills.md
            ├── 05-home-management.md
            ├── 06-emergency-preparedness.md
            ├── 07-health-management.md
            ├── 08-life-planning.md
            └── popup-flows.md
```

---

## Batas Profesional (Disclaimer)

**Dewasa Simulator** adalah alat bantu edukasi, refleksi, dan pengorganisasian mandiri. Skill ini **bukan pengganti**:
- Dokter atau tenaga medis berizin (tidak mendiagnosis penyakit atau meresepkan obat).
- Psikolog klinis atau psikiater (tidak mendiagnosis gangguan kesehatan jiwa).
- Perencana keuangan berizin (tidak merekomendasikan saham, kripto, atau instrumen investasi tertentu).
- Pengacara atau konsultan pajak berizin (tidak memberikan nasihat hukum yang mengikat).

---

## Rujukan & Kredit

- **Standar Resmi Indonesia:** Otoritas Jasa Keuangan (OJK), Kementerian Kesehatan RI (Isi Piringku & CERDIK), Badan Nasional Penanggulangan Bencana (BNPB), Indonesiabaik.id.
- **Kerangka Ilmiah:** OECD Adult Social-Emotional Skills (2025), CFPB Financial Capability Theory (2024), Scoping Review Life Skills Emerging Adulthood (PMC10690614), Four-Branch Emotional Intelligence (Salovey & Mayer), Nonviolent Communication (Marshall Rosenberg).
- **Inspirasi Pola:** Pola *Step 0 Crisis Triage* dan *Evidence-Based Anti-Hallucination* terinspirasi secara orisinal dari `The-Evidence-Based-Life`.

---

## Lisensi

Dirilis di bawah lisensi **MIT** — bebas dipakai, dimodifikasi, dan dibagikan kembali dengan menyertakan kredit pencipta. Lihat berkas [LICENSE](LICENSE) untuk detail lengkap.

Dibuat oleh **Dikry Al Janata** ([@dikryalj](https://github.com/dikryalj)).
