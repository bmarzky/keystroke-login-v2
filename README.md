# Keystroke Login v2

Percobaan kedua sistem login berbasis pola ketikan, kali ini dengan Flask dan Supabase. Pola setiap login dibandingkan dengan sesi sebelumnya memakai jarak Mahalanobis, dengan matriks kovarians yang dihitung dari dataset ketikan Carnegie Mellon University (CMU).

Versi yang lebih lengkap ada di [keystroke-login](https://github.com/bmarzky/keystroke-login).

## Cara kerja

1. Browser merekam lama tekan setiap tombol dan jeda antartombol. Password yang ditempel ditolak.
2. Rekaman diubah menjadi sembilan fitur.
3. Rata-rata sesi sebelumnya menjadi profil pengguna.
4. Jarak Mahalanobis antara login baru dan profil dihitung.
5. Login diterima bila jaraknya di bawah ambang batas. Ambang itu longgar saat data masih sedikit dan mengetat seiring bertambahnya login.

Login pertama hanya mengumpulkan data karena profil belum ada.

## Fitur ketikan

| Fitur | Arti |
|---|---|
| Mean dwell | Rata-rata lama tombol ditekan |
| Mean flight | Rata-rata jeda antartombol |
| Std dwell | Konsistensi lama tekan |
| Std flight | Konsistensi jeda |
| Typing speed | Karakter per detik |
| Total time | Durasi mengetik |
| Rhythm | Keteraturan ritme |
| Flow score | Perubahan jeda antarpasangan tombol |
| Acceleration | Perubahan kecepatan dalam satu sesi |

## Instalasi

```bash
git clone https://github.com/bmarzky/keystroke-login-v2.git
cd keystroke-login-v2
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Linux dan macOS
pip install -r requirements.txt
```

Buat file `.env` di folder utama:

```env
SUPABASE_URL=https://proyek-anda.supabase.co
SUPABASE_KEY=kunci-supabase-anda
SECRET_KEY=isi-dengan-teks-acak
```

### Database

Jalankan SQL ini di SQL Editor Supabase:

```sql
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username      TEXT UNIQUE NOT NULL,
    password      TEXT NOT NULL,
    login_count   INTEGER DEFAULT 0,
    status        TEXT DEFAULT 'enrolling',
    created_at    TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE keystroke_sessions (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id          UUID REFERENCES users(id) ON DELETE CASCADE,
    dwell            FLOAT[] NOT NULL,
    flight           FLOAT[] NOT NULL,
    backspace_count  INTEGER DEFAULT 0,
    paste_detected   BOOLEAN DEFAULT FALSE,
    is_synthetic     BOOLEAN DEFAULT FALSE,
    created_at       TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE users DISABLE ROW LEVEL SECURITY;
ALTER TABLE keystroke_sessions DISABLE ROW LEVEL SECURITY;
```

### Matriks kovarians

Unduh `DSL-StrongPasswordData.csv` dari [situs CMU](https://www.cs.cmu.edu/~keystroke/), simpan di `data/cmu/`, lalu jalankan:

```bash
python data/compute_sigma.py
```

Tanpa langkah ini login tetap berjalan, tetapi pola ketikan tidak diperiksa.

### Menjalankan

```bash
python backend/app.py
```

Buka `http://127.0.0.1:5000/register`.

## Struktur proyek

```text
keystroke-login-v2/
├── backend/
│   ├── app.py                  Titik masuk Flask
│   ├── routes/auth.py          Registrasi dan login
│   └── services/               Supabase, penyimpanan sesi, penilaian
├── frontend/                   Halaman dan perekam ketikan
├── data/compute_sigma.py       Perhitungan kovarians dari dataset CMU
└── config.py                   Pembacaan .env
```

## Status

- [x] Registrasi, login, dan perekaman ketikan
- [x] Kovarians dari dataset CMU
- [x] Penilaian dengan jarak Mahalanobis
- [x] Penilaian terhubung ke login
- [ ] Validasi dan evaluasi akurasi

## Batasan

Kode ini prototipe penelitian. Jangan dipakai dengan akun atau password sungguhan:

- Password masih disimpan sebagai teks biasa, belum di-hash.
- Row Level Security dimatikan pada SQL di atas, sehingga siapa pun yang memegang kunci publik proyek dapat membaca tabel.

## Referensi

Killourhy, K. S. dan Maxion, R. A. (2009). *Comparing Anomaly-Detection Algorithms for Keystroke Dynamics*. Carnegie Mellon University.

## Lisensi

MIT. Lihat [LICENSE](LICENSE).
