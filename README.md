# Portal Layanan Kepegawaian

Web statis (HTML, CSS, JavaScript) untuk informasi layanan kepegawaian: syarat, alur, dan tautan formulir Google Form. Cocok di-host gratis di **GitHub Pages**.

## Isi proyek

| File | Fungsi |
|---|---|
| `index.html` | Halaman publik |
| `admin.html` | Halaman admin untuk tambah, ubah, hapus layanan |
| `data.json` | Seluruh konten (satu-satunya file yang berubah saat admin menyimpan) |
| `assets/style.css` | Tampilan |

## Deploy ke GitHub Pages

1. Buat repositori baru di GitHub, lalu unggah semua file ini ke root repositori.
2. Buka **Settings → Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
3. Situs aktif di `https://USERNAME.github.io/NAMA-REPO/` (tunggu 1–2 menit).

## Menyiapkan Google Form

1. Buat form di Google Forms (aktifkan unggah berkas jika perlu).
2. Klik **Kirim → ikon tautan**, salin link (`https://forms.gle/...`).
3. Tempel di kolom **Tautan Google Form** pada halaman admin, per layanan.

## Cara kerja admin

GitHub Pages tidak punya server, jadi admin menyimpan perubahan dengan **mengubah `data.json` lewat GitHub API**.

1. Buat token: **GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token**.
   - Repository access: *Only select repositories* → pilih repo ini.
   - Permissions: **Contents → Read and write**.
2. Buka `https://USERNAME.github.io/NAMA-REPO/admin.html`.
3. Owner dan repo terisi otomatis. Tempel token, klik **Muat dari GitHub**.
4. Ubah konten, lalu klik **Simpan ke GitHub**. Situs terbarui dalam 1–2 menit.

Tanpa token, gunakan **mode lokal**: muat `data.json`, edit, klik **Unduh data.json**, lalu unggah manual ke repo.

## Keamanan

- Halaman `admin.html` bisa dibuka siapa saja, tetapi **tidak bisa menyimpan tanpa token** yang punya izin tulis ke repo. Jangan bagikan token.
- Token hanya disimpan di `sessionStorage` (hilang saat tab ditutup) dan tidak pernah masuk ke repo.
- Beri token masa berlaku pendek, dan batasi hanya pada repo ini.
- Jika repo publik, semua isi `data.json` terlihat publik. Jangan menaruh data pribadi pegawai di sini.

## Menjalankan di komputer

Buka lewat server lokal (karena `fetch` tidak jalan dari `file://`):

```
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Format data.json

```json
{
  "site": { "title": "", "subtitle": "", "contact": "" },
  "services": [
    {
      "id": "kenaikan-pangkat",
      "title": "Kenaikan Pangkat",
      "summary": "",
      "requirements": ["Syarat 1", "Syarat 2"],
      "steps": [{ "title": "Langkah", "desc": "Penjelasan" }],
      "formUrl": "https://forms.gle/...",
      "notes": ""
    }
  ]
}
```

> Isi contoh pada `data.json` bersifat umum. Sesuaikan syarat dan alur dengan peraturan instansi Anda.
