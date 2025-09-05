# Mistik 5‑Digit — Deploy ke Vercel

Aplikasi web statis yang **otomatis** menghasilkan angka 5 digit berdasarkan **pola**:
- Shio (siklus 12, 2025 = Ular → 5/6/9 kuat)
- Zodiak barat (Leo → 1/4/9, Virgo → 2/5/8, dst.)
- Numerologi tanggal (digit root YYYYMMDD)
- Mode jam:
  - **Sore (15:15)** → favorit angka besar/ganjil, kuatkan shio & zodiak
  - **Malam (21:15)** → favorit angka kecil/genap, peluang angka kembar
- Tanggal & jam lokal perangkatmu

Tidak ada input. **Refresh / buka halaman** → sistem menambah satu hasil baru ke tabel. Data **tersimpan di LocalStorage** (privat di perangkat).

## Struktur
```
index.html
style.css
script.js
```

## Deploy Super Cepat (Drag & Drop)
1. Buka **vercel.com/new** dan login.
2. Pilih **Deploy** via **Drag & Drop**.
3. Seret **ZIP** ini atau folder proyek ke sana.
4. Selesai! Dapatkan URL produksi.

> Tidak perlu `vercel.json` atau build. Ini pure static.

## Deploy via GitHub
1. Buat repo baru di GitHub, upload tiga file di atas.
2. Di **Vercel → Add New Project → Import Git Repository**.
3. Framework: **Other** / **Static** (Auto).
4. Root directory: **/** (default).
5. Deploy.

## Lokasi Penyimpanan Data
- Hasil disimpan di **LocalStorage** dengan key: `mistik5_results_v1`.
- Tombol **Hapus Semua** akan mengosongkannya.

## Catatan Pola (Ringkas)
- **Sore** → angka tinggi (5–9), ganjil, harus mengandung set shio/zodiak, dan *digit root* tanggal.
- **Malam** → angka kecil/genap (0–4/6/8), 30% peluang **kembar**, tetap mengandung shio/zodiak dan *digit root*.

> Mapping angka shio & zodiak bersifat heuristik/tafsir, dirancang agar konsisten dengan pola contoh yang kamu berikan.

Selamat mencoba!