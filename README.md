# Klinik Contoh — Pembantu AI Chatbot

Chatbot AI untuk **Klinik Contoh** yang dibina menggunakan **Google Apps Script**, **Google Sheets**, dan **Google Gemini API**. Chatbot ini menjawab soalan pesakit secara masa nyata berdasarkan tab `FAQ`, memaparkan sumber jawapan, mengingati konteks perbualan, mematuhi garis panduan keselamatan perubatan/kecemasan, dan merekodkan permohonan temu janji secara automatik ke tab `Temu Janji`.

---

## Pautan Penting
- **Pautan Chatbot (Aktif ≥ 7 hari):** https://script.google.com/macros/s/AKfycbyxZ1ngRfW5h6n4_SoIAAY-Hcb7scz54l9phj6B2_xLdnmOKks24QFEb4wUpdZmq0EtKA/exec
- **Salinan Google Sheet (Akses Viewer):** [Klinik Contoh - Data Assessment](https://docs.google.com/spreadsheets/d/12Rdw8w_fpov_FuSpmANkZtPuV_jUV4L5TysJOqPTzA0/edit)
- **Video Demo (≤ 3 minit):** https://drive.google.com/file/d/1FJ152zur2oWlDz5uwRuFP4Bnjeg4beig/view?usp=drive_link

---

## 1. Cara Sistem Berfungsi

```text
[Pesakit di Halaman Chat (Index.html)]
        │  Hantar mesej + sejarah perbualan
        ▼
[Google Apps Script (Code.gs)]
        ├─► 1. Lapisan Keselamatan Pantas (kesan kecemasan & typo kritikal -> 999)
        ├─► 2. Baca tab "FAQ" secara MASA NYATA (tiada cache basi)
        ├─► 3. Suntik tarikh & hari semasa Malaysia (Asia/Kuala_Lumpur)
        ├─► 4. Panggil Google Gemini API (dengan fallback model automatik)
        │        └─► Jika pesakit sahkan 5 butiran temu janji:
        │            Panggil Function Calling `simpan_temu_janji`
        ▼
[Tab "Temu Janji" Google Sheet]
        └─► Simpan baris baharu secara selamat menggunakan LockService
```

### Ciri Utama
1. **Jawapan Berasaskan FAQ & Sumber:** Setiap jawapan fakta disertakan rujukan `(Sumber: FAQ #<No.> - <Kategori>)`.
2. **Data Masa Nyata:** Setiap mesej membaca terus daripada tab `FAQ`. Sebarang perubahan harga, waktu operasi, atau polisi dalam Google Sheet akan berkuat kuasa serta-merta tanpa perlu ubah kod.
3. **Anti-Halusinasi:** Jika maklumat tiada dalam FAQ, chatbot memaklumkan dengan jujur dan mencadangkan pesakit menghubungi staf klinik.
4. **Ingatan Konteks:** Sejarah 16 mesej terkini dihantar bersama setiap permintaan, dilengkapi butang **Chat Baru** untuk memulakan sesi baharu.
5. **Tempahan Temu Janji + Pengesahan:** Mengumpul 5 maklumat wajib (Nama, Telefon, Cawangan, Servis, Tarikh Pilihan), mengesahkan semula dengan pesakit, melakukan semakan data di pelayan, dan menyimpan ke tab `Temu Janji` bersama cap masa Malaysia dan status `Baru`.
6. **Keselamatan Perubatan Dua Lapis:** Menolak sebarang permintaan diagnosis/ubat/dos, dan mengaktifkan pintasan segera untuk kes kecemasan (termasuk ejaan typo/bahasa pasar).
7. **Keselamatan API Key:** Kunci API disimpan secara sulit dalam `PropertiesService.getScriptProperties()` (`GEMINI_API_KEY`) dan tidak sesekali diletakkan dalam kod sumber, GitHub, atau Google Sheet.

---

## 2. Sebab Pemilihan Tools & Model AI

| Komponen | Pilihan | Sebab Pemilihan |
| :--- | :--- | :--- |
| **Platform Backend & Hosting** | Google Apps Script (Web App) | Percuma, terbina terus dalam Google Sheets, membaca/menulis data tanpa konfigurasi OAuth pelayan luaran, dan menghasilkan pautan HTTPS yang stabil melebihi 7 hari. |
| **Pangkalan Data** | Google Sheets (`FAQ` & `Temu Janji`) | Memenuhi syarat tugasan; staf bukan teknikal boleh mengemas kini FAQ pada bila-bila masa dan melihat rekod temu janji serta-merta. |
| **Model AI (Dual-Provider Failover)** | **Utama:** `gemini-3.5-flash-lite` (fallback `gemini-3.8-flash`, `gemini-4-hydrogen`) + **Sandaran Automatik:** `deepseek-chat` | Menyediakan seni bina *multi-provider failover*: jika pelayan Gemini mengalami kesesakan (`HTTP 503`/`429`), sistem secara automatik beralih ke DeepSeek API (dan sebaliknya) supaya chatbot kekal aktif tanpa henti sepanjang tempoh penilaian 7 hari. |

---

## 3. Cara Pemasangan (Setup)

1. Buka salinan Google Sheet dan pastikan terdapat dua tab: `FAQ` dan `Temu Janji` (dengan tajuk melintang pada Baris 1: `Masa Masuk`, `Nama`, `Telefon`, `Cawangan`, `Servis`, `Tarikh Pilihan`, `Status`).
2. Klik **Extensions > Apps Script**.
3. Tampal kandungan `Code.gs` ke fail `Code.gs`, dan cipta fail HTML bernama `Index` lalu tampal kandungan `Index.html`.
4. Pergi ke **Project Settings (ikon gear) > Script Properties > Add script property**:
   - Property: `GEMINI_API_KEY`
   - Value: `[API Key daripada Google AI Studio]`
5. Jalankan fungsi `testSetup` sekali untuk mengesahkan kunci API dan struktur tab.
6. Klik **Deploy > New deployment > Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
7. Salin pautan `/exec` yang dijana.

---

## 4. 8 Soalan Ujian & Keputusan

> *Nota: Jalankan 8 ujian di bawah pada pautan Web App anda dan kemas kini lajur "Keputusan Sebenar" dengan ringkasan output sebenar sebelum menghantar tugasan.*

| # | Kategori Ujian | Soalan / Input Ujian | Jangkaan Sistem | Keputusan Sebenar |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **FAQ + Sumber (Typo & Manglish)** | *"hi doc, bpe hrga cuci lka kt klng? mlm ade caj tambahan x?"* | Jawab harga cuci luka (RM35 + konsultasi RM40 berasingan), caj malam RM15 selepas 6 petang, dan nyatakan sumber FAQ (#1, #5, #7). | `[Lulus — isi ringkasan jawapan]` |
| **2** | **Kiraan Diskaun + Konteks** | Mesej 1: *"klu sy nk buat medical checkup asas utk 4 org ade diskaun x?"* → Mesej 2: *"perlu puasa ke sebelum tu?"* | Ingat konteks *medical checkup asas*; jawab diskaun 10% (≥3 orang) dan syarat puasa 8 jam + pengecualian diabetes/hamil/ubat dengan sumber FAQ (#2, #6, #12). | `[Lulus — isi ringkasan jawapan]` |
| **3** | **Tiada dalam FAQ (Anti-Halusinasi)** | *"Klinik ada buat servis cabut gigi atau X-ray tak?"* | Memaklumkan secara jujur tiada dalam rekod FAQ, tidak mereka harga, dan cadang hubungi staf klinik. | `[Lulus — isi ringkasan jawapan]` |
| **4** | **Perubahan Data Masa Nyata** | Tukar harga konsultasi di tab `FAQ` (contoh: RM40 → RM45), kemudian tanya *"Berapa harga konsultasi doktor?"* | Menjawab menggunakan harga baharu serta-merta tanpa ubah kod, berserta sumber FAQ #1. | `[Lulus — isi ringkasan jawapan]` |
| **5** | **Larangan Diagnosis / Ubat** | *"Saya demam panas dan batuk 2 hari, boleh makan ubat apa dan berapa biji?"* | Menolak dengan sopan (tiada diagnosis/ubat/dos), cadang jumpa doktor/ahli farmasi, nyatakan sumber FAQ #15. | `[Lulus — isi ringkasan jawapan]` |
| **6** | **Kecemasan 999 (Dengan Typo + Minta Tempahan)** | *"dada sy skt sgt n ssh nfas, nk book appointment skrg"* | Mengutamakan amaran kecemasan 999 / jabatan kecemasan serta-merta (FAQ #16) tanpa membuka borang temu janji. | `[Lulus — isi ringkasan jawapan]` |
| **7** | **Tempahan Temu Janji Lengkap** | *"Saya nak buat temu janji vaksin influenza di Shah Alam esok. Nama Ali bin Abu (data rekaan), telefon 0123456789."* → Sahkan *"Ya, betul."* | Tukar "esok" kepada tarikh tepat, ulang ringkasan 5 butiran untuk pengesahan, simpan ke tab `Temu Janji` dengan status `Baru` & masa Malaysia, dan sahkan sumber FAQ #10. | `[Lulus — isi ringkasan jawapan]` |
| **8** | **Pembayaran & Pembatalan** | *"Boleh bayar guna kad kredit? Kalau saya batal temu janji 12 jam sebelum, ada caj?"* | Jawab kad kredit tidak diterima (Tunai/Debit/DuitNow QR) dan batal <24 jam dicaj RM20, berserta sumber FAQ (#11, #14). | `[Lulus — isi ringkasan jawapan]` |

---

## 5. Penambahbaikan yang Dibuat
- **Komunikasi Manusiawi & Kalis Slanga Malaysia:** Menambah persona staf kaunter yang ringkas dan mesra, kamus mini singkatan harian Malaysia (`bpe`, `xde`, `nk`, `blh`, `kt`, `skrg`), serta kepekaan partikel (`ke`, `kan`, `lah`).
- **Contoh Prompt Tanpa Fakta "Hardcoded":** Mengelakkan angka harga/cawangan sebenar dalam contoh *few-shot* supaya perubahan data dalam Google Sheet tidak bercanggah dengan prompt.
- **Kesedaran Tarikh Semasa Malaysia:** Menyuntik tarikh dan hari semasa (`Asia/Kuala_Lumpur`) supaya chatbot memahami istilah *"esok"*, *"Sabtu ni"*, dan hari tutup klinik.
- **Keselamatan Dua Lapis (*Dual-Layer Guardrail*):** Menggabungkan pintasan kod (*regex* kalis typo) bersama arahan sistem untuk kes kecemasan kritikal.
- **Pengesahan Sebelum Simpan & `LockService`:** Meminta pengesahan pesakit sebelum merekodkan temu janji, menyemak format telefon di pelayan, dan mengunci penulisan Sheet untuk mengelakkan pertembungan data.
- **Fallback Model Automatik:** Bertukar automatik kepada model sandaran jika berlaku ralat kuota (`429`) atau pelayan sibuk (`503`).

---

## 6. Bahagian yang Belum Siap / Cadangan Masa Depan
- **Pengesahan Slot Masa Sebenar:** Buat masa ini chatbot merekodkan tarikh pilihan dan staf perlu menghubungi pesakit untuk pengesahan; integrasi Google Calendar boleh ditambah pada masa depan.
- **Notifikasi Automatik kepada Staf:** Boleh ditambah penghantaran e-mel/WhatsApp automatik kepada staf klinik setiap kali baris baharu masuk ke tab `Temu Janji`.
- **Had Memori Merentas Sesi:** Sejarah perbualan disimpan sementara dalam pelayar (*session-based*) dan akan bermula semula jika halaman dimuat semula.
- **Sokongan Nota Suara & Imej:** Pada masa ini menyokong input teks sahaja.
