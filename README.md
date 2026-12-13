# SIPINTER

**Sistem Informasi Peminjaman Interaktif dan Terpadu** — aplikasi perpustakaan berbasis web untuk mencatat peminjaman dan pengembalian buku.

Aplikasi ini dibuat dengan Python dan Streamlit. Data disimpan di file SQLite bernama `perpustakaan.db`. File database dibuat otomatis saat aplikasi pertama kali dijalankan.

## Anggota Kelompok

1. Febe Galih A. (4.52.24.3.10)
2. Saffa Adeline (4.52.24.3.24)
3. Talitha Dafa A. (4.52.24.3.27)
4. Windi Aprilia S. (4.52.24.3.28)

## Fitur

- **Dashboard** — ringkasan jumlah buku, peminjaman aktif, keterlambatan, dan denda.
- **Peminjaman** — catat peminjaman buku, stok berkurang otomatis.
- **Pengembalian** — catat pengembalian dan hitung denda keterlambatan.
- **Transaksi** — daftar semua transaksi, termasuk pembatalan oleh kepala.
- **Denda** — daftar denda yang belum lunas.
- **Laporan** — rekap transaksi per periode.
- **Master data** — Buku, Anggota, Penulis, Penerbit, Kategori.
- **Pengguna** — kelola akun, reset password, aktif/nonaktifkan akun (khusus admin).
- **Notifikasi WhatsApp** — pesan otomatis lewat WhatsApp Cloud API (opsional).
- **Jejak audit** — catatan semua aksi penting di sistem.

## Peran pengguna

| Peran | Akses |
| --- | --- |
| `petugas` | Dashboard, peminjaman, pengembalian, transaksi, denda, laporan, master data (lihat) |
| `kepala` | Sama seperti petugas, ditambah hak mengubah master data dan membatalkan transaksi |
| `admin` | Laporan dan pengelolaan pengguna |

## Teknologi

- Python 3.10 atau lebih baru
- Streamlit
- Pandas
- SQLite (bawaan Python)

## Instalasi

1. Pastikan Python sudah terpasang.

   ```bash
   python --version
   ```

2. (Disarankan) Buat virtual environment.

   ```bash
   python -m venv .venv
   ```

   Aktifkan di Windows (Git Bash):

   ```bash
   source .venv/Scripts/activate
   ```

   Aktifkan di Linux atau macOS:

   ```bash
   source .venv/bin/activate
   ```

3. Install semua kebutuhan aplikasi dari `requirements.txt`.

   ```bash
   pip install -r requirements.txt
   ```

## Menjalankan aplikasi

```bash
streamlit run app.py
```

Streamlit akan membuka browser di alamat `http://localhost:8501`. Jika browser tidak terbuka, buka alamat tersebut secara manual.

### Login pertama

Saat pertama kali dijalankan, belum ada akun. Aplikasi menampilkan form **Buat Admin dan Masuk**.

- Username: 3-32 karakter, boleh huruf, angka, titik, garis bawah, atau tanda hubung.
- Password: minimal 12 karakter.

Setelah admin dibuat, login ke menu **Pengguna** untuk membuat akun petugas dan kepala.

## Notifikasi WhatsApp (opsional)

Kirim pesan WhatsApp memakai WhatsApp Cloud API. Isi variabel lingkungan berikut sebelum menjalankan aplikasi:

| Variabel | Wajib | Keterangan |
| --- | --- | --- |
| `WHATSAPP_ACCESS_TOKEN` | Ya | Token akses dari Meta |
| `WHATSAPP_PHONE_NUMBER_ID` | Ya | ID nomor pengirim |
| `WHATSAPP_API_VERSION` | Tidak | Default `v22.0` |

Contoh di Git Bash:

```bash
export WHATSAPP_ACCESS_TOKEN="token-anda"
export WHATSAPP_PHONE_NUMBER_ID="1234567890"
streamlit run app.py
```

Jika variabel ini tidak diisi, aplikasi tetap berjalan. Pesan WhatsApp hanya gagal terkirim dan dicatat di log aplikasi.

## Struktur proyek

```text
.
├── app.py             # Antarmuka Streamlit (halaman dan menu)
├── database.py        # Skema SQLite, aturan bisnis, login, sesi
├── master_data.py     # Data awal buku dan anggota
├── assets/            # CSS dan logo
├── tests/test_auth.py # Uji otomatis login dan aturan bisnis
├── requirements.txt   # Daftar dependensi
└── README.md
```

## Menjalankan uji

Uji butuh file `perpustakaan.db` di folder proyek, karena setiap uji menyalin file itu ke database sementara. File ini tidak ada di Git (ada di `.gitignore`). Jadi setelah clone, buat dulu database-nya.

Pilih salah satu cara berikut.

Cara 1 — jalankan aplikasi sekali, lalu hentikan dengan `Ctrl+C`:

```bash
streamlit run app.py
```

Cara 2 — buat database tanpa membuka aplikasi:

```bash
python -c "import database; database.inisialisasi()"
```

Setelah `perpustakaan.db` ada di folder proyek (sebelah `database.py`), jalankan uji:

```bash
python -m unittest discover -s tests -v
```

Uji memakai `streamlit.testing` dari paket Streamlit di `requirements.txt`.

## Catatan

- `perpustakaan.db` tidak disimpan di Git karena ada di `.gitignore`. Database dibuat ulang saat aplikasi atau `database.inisialisasi()` dijalankan.
- Jangan gunakan password bawaan atau lemah di lingkungan nyata.
