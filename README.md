# BelajarPas — Kuis Gaya Belajar

Tugas praktik **AI Product & Web Developer**. BelajarPas adalah produk fiktif: pengguna menjawab 8 pertanyaan, mengisi nama dan email, lalu melihat gaya belajarnya (visual, auditori, atau kinestetik) beserta tips singkat. Target: siswa SMA dan mahasiswa.

## Isi repo

| File | Keterangan |
|---|---|
| `index.html` | Landing page (3B). Semua tombol CTA mengarah ke kuis dan meneruskan parameter UTM. |
| `kuis/index.html` | Aplikasi kuis (3A): 8 soal, formulir nama/email, halaman hasil + tips. |
| `screenshots/` | Tangkapan layar tampilan HP dan desktop. |

Semuanya HTML, CSS, dan JavaScript murni tanpa framework dan tanpa proses build, jadi bisa langsung dibuka di browser atau dipasang di hosting statis mana pun.

## Fitur

- Kuis 8 pertanyaan dengan progress bar, tombol kembali, dan pindah otomatis setelah memilih.
- Formulir nama dan email dengan validasi. Data dummy: tidak dikirim atau disimpan ke server.
- Penilaian per gaya belajar, hasil berupa gaya utama, persentase ketiga gaya, dan tips. Skor seri ditampilkan sebagai hasil kombinasi.
- Tracking Meta Pixel: `PageView`, `ClickCTA` (landing page), `ViewContent`, `QuizCompleted`, `Lead`, `CompleteRegistration`. Nama dan email tidak dikirim ke Pixel.
- UTM dari URL landing page diteruskan ke kuis dan ikut dikirim sebagai parameter event.
- Tombol "Bagikan ke WhatsApp" dengan UTM `utm_source=whatsapp`.
- Mobile-first, termasuk tombol CTA lengket di bawah layar HP.

## Menjalankan secara lokal

Buka `index.html` langsung di browser, atau jalankan server kecil:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

Tambahkan `?debug=1` di URL kuis untuk melihat log event Pixel di layar, misalnya:
`http://localhost:8000/kuis/index.html?utm_source=instagram&utm_medium=paid_social&utm_campaign=kuis_gayabelajar_lead_des26&debug=1`

## Mengaktifkan Meta Pixel asli

Di demo ini `fbq` adalah stub yang hanya mencatat ke console. Untuk go-live, buka komentar snippet Pixel di `<head>` pada `kuis/index.html` (dan tambahkan di `index.html`), lalu ganti `PIXEL_ID_DI_SINI` dengan Pixel ID dari tim iklan.

## Tools

Claude (Anthropic) sebagai AI coding assistant, HTML/CSS/JavaScript, Playwright untuk uji alur dan tangkapan layar.
