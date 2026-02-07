<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.1+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP Version">
  <img src="https://img.shields.io/badge/CodeIgniter-4-EF4223?style=for-the-badge&logo=codeigniter&logoColor=white" alt="CodeIgniter 4">
  <img src="https://img.shields.io/badge/TailwindCSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="TailwindCSS">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
</p>

<h1 align="center">🗳️ PILKETOS</h1>
<h3 align="center">Sistem E-Voting Pemilihan Ketua OSIS</h3>

<p align="center">
  Aplikasi e-voting modern dengan fitur <strong>real-time live count</strong> untuk pemilihan Ketua & Wakil Ketua OSIS di sekolah.
</p>

---

## ✨ Fitur Utama

### 👤 Untuk Pemilih
- 🔐 **Login Token Unik** - Setiap pemilih mendapat token sekali pakai
- 🖼️ **Bilik Suara Digital** - Tampilan kandidat dengan foto & profil lengkap
- 📋 **Lihat Visi Misi** - Modal popup untuk setiap paslon
- ✅ **Coblos dengan Konfirmasi** - 2-step confirmation mencegah salah pilih
- 🔒 **Keamanan Terjamin** - Satu token = satu suara, tidak bisa diulang

### 🛡️ Untuk Admin
- 📊 **Dashboard Real-time** - Statistik partisipasi voting live
- ⚡ **Quick Count Live** - Perolehan suara update otomatis via WebSocket
- 👥 **Manajemen Kandidat** - CRUD lengkap dengan upload foto
- 📝 **Manajemen Pemilih** - Kelola daftar voter & generate token
- 🏆 **Hasil Final** - Rekap suara dengan penentuan pemenang

---

## 🖥️ Screenshots

<details>
<summary>📸 Lihat Screenshots</summary>

| Halaman | Deskripsi |
|---------|-----------|
| Login Voter | Halaman login dengan input token |
| Bilik Suara | Tampilan kartu kandidat untuk dipilih |
| Dashboard Admin | Statistik & quick count real-time |
| Hasil Voting | Rekap final perolehan suara |

</details>

---

## 🚀 Quick Start

### Prerequisites
- PHP >= 8.1
- MySQL/MariaDB
- Composer
- Node.js (untuk TailwindCSS build)

### Instalasi

```bash
# Clone repository
git clone https://github.com/username/pilketos.git
cd pilketos

# Install dependencies
composer install

# Copy environment file
cp env .env

# Konfigurasi database di .env
# database.default.hostname = localhost
# database.default.database = pilketos
# database.default.username = root
# database.default.password = 

# Jalankan migration
php spark migrate

# (Opsional) Jalankan seeder untuk data dummy
php spark db:seed AdminSeeder
php spark db:seed CandidateSeeder
php spark db:seed VoterSeeder

# Jalankan server
php spark serve
```

Buka browser di `http://localhost:8080`

---

## 🗂️ Struktur Database

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   admins    │     │ candidates  │     │   voters    │
├─────────────┤     ├─────────────┤     ├─────────────┤
│ id          │     │ id          │     │ id          │
│ username    │     │ order_number│     │ token       │
│ password    │     │ chairman_*  │     │ name        │
│ name        │     │ vice_*      │     │ class_group │
│ created_at  │     │ image       │     │ status      │
└─────────────┘     │ vision      │     │ created_at  │
                    │ mission     │     └──────┬──────┘
                    │ created_at  │            │
                    └──────┬──────┘            │
                           │                   │
                           └───────┬───────────┘
                                   │
                           ┌───────▼───────┐
                           │    votes      │
                           ├───────────────┤
                           │ id            │
                           │ voter_id (FK) │
                           │ candidate_id  │
                           │ ip_address    │
                           │ voted_at      │
                           └───────────────┘
```

---

## 🔧 Konfigurasi

### Environment Variables

```env
# App
app.baseURL = 'http://localhost:8080'

# Database
database.default.hostname = localhost
database.default.database = pilketos
database.default.username = root
database.default.password = 

# Pusher (untuk real-time)
PUSHER_APP_ID = your_app_id
PUSHER_KEY = your_key
PUSHER_SECRET = your_secret
PUSHER_CLUSTER = ap1
```

### Pusher Setup (Real-time)
1. Buat akun di [Pusher](https://pusher.com/)
2. Buat channel baru
3. Copy credentials ke `.env`

---

## 📁 Struktur Folder

```
pilketos/
├── app/
│   ├── Controllers/
│   │   ├── AdminController.php    # Admin dashboard & auth
│   │   ├── CandidateController.php # CRUD kandidat
│   │   ├── VoteController.php     # Proses voting
│   │   └── VoterController.php    # CRUD pemilih
│   ├── Models/
│   │   ├── AdminModel.php
│   │   ├── CandidateModel.php
│   │   ├── VoteModel.php
│   │   └── VoterModel.php
│   ├── Views/
│   │   ├── admin/                 # Views admin panel
│   │   ├── home/                  # Views voter (login, bilik suara)
│   │   ├── components/            # Reusable UI components
│   │   └── layout/                # Layout templates
│   └── Libraries/
│       └── PusherService.php      # Real-time broadcasting
├── public/
│   └── uploads/                   # Foto kandidat
└── ...
```

---

## 🛡️ Keamanan

| Fitur | Deskripsi |
|-------|-----------|
| 🔑 **Token Unique** | Setiap pemilih punya token unik sekali pakai |
| 🔒 **CSRF Protection** | Semua form dilindungi CSRF token |
| 📍 **IP Tracking** | IP address dicatat saat voting |
| 🔄 **DB Transaction** | Atomic operation mencegah race condition |
| ⚠️ **Fraud Detection** | Cek double voting sebelum submit |

---

## 🤝 Kontribusi

Kontribusi selalu welcome! Silakan:

1. Fork repository ini
2. Buat branch fitur (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 💬 Kontak

Jika ada pertanyaan atau saran, silakan buat issue di repository ini.

---

<p align="center">
  Made with ❤️ for Indonesian Schools
</p>
