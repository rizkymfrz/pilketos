<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.1+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP Version">
  <img src="https://img.shields.io/badge/CodeIgniter-4-EF4223?style=for-the-badge&logo=codeigniter&logoColor=white" alt="CodeIgniter 4">
  <img src="https://img.shields.io/badge/TailwindCSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="TailwindCSS">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
</p>

<h1 align="center">🗳️ PILKETOS</h1>
<h3 align="center">Student Council Election E-Voting System</h3>

<p align="center">
  A modern e-voting application with <strong>real-time live count</strong> feature for Student Council President & Vice President elections in schools.
</p>

---

## ✨ Key Features

### 👤 For Voters
- 🔐 **Unique Token Login** - Each voter receives a one-time use token
- 🖼️ **Digital Voting Booth** - Candidate cards with photos & complete profiles
- 📋 **View Vision & Mission** - Modal popup for each candidate pair
- ✅ **Vote with Confirmation** - 2-step confirmation prevents accidental votes
- 🔒 **Guaranteed Security** - One token = one vote, cannot be repeated

### 🛡️ For Administrators
- 📊 **Real-time Dashboard** - Live voting participation statistics
- ⚡ **Live Quick Count** - Vote tallies auto-update via WebSocket
- 👥 **Candidate Management** - Full CRUD with photo upload
- 📝 **Voter Management** - Manage voter lists & generate tokens
- 🏆 **Final Results** - Vote summary with winner determination

---

## 🖥️ Screenshots

<details>
<summary>📸 View Screenshots</summary>

| Page | Description |
|------|-------------|
| Voter Login | Login page with token input |
| Voting Booth | Candidate cards for selection |
| Admin Dashboard | Real-time statistics & quick count |
| Voting Results | Final vote tally |

</details>

---

## 🚀 Quick Start

### Prerequisites
- PHP >= 8.1
- MySQL/MariaDB
- Composer
- Node.js (for TailwindCSS build)

### Installation

```bash
# Clone repository
git clone https://github.com/rizkymfrz/pilketos.git
cd pilketos

# Install dependencies
composer install

# Copy environment file
cp env .env

# Configure database in .env
# database.default.hostname = localhost
# database.default.database = pilketos
# database.default.username = root
# database.default.password = 

# Run migrations
php spark migrate

# (Optional) Run seeders for dummy data
php spark db:seed AdminSeeder
php spark db:seed CandidateSeeder
php spark db:seed VoterSeeder

# Start the server
php spark serve
```

Open browser at `http://localhost:8080`

---

## 🗂️ Database Schema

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

## 🔧 Configuration

### Environment Variables

```env
# App
app.baseURL = 'http://localhost:8080'

# Database
database.default.hostname = localhost
database.default.database = pilketos
database.default.username = root
database.default.password = 

# Pusher (for real-time)
PUSHER_APP_ID = your_app_id
PUSHER_KEY = your_key
PUSHER_SECRET = your_secret
PUSHER_CLUSTER = ap1
```

### Pusher Setup (Real-time)
1. Create an account at [Pusher](https://pusher.com/)
2. Create a new channel
3. Copy credentials to `.env`

---

## 📁 Folder Structure

```
pilketos/
├── app/
│   ├── Controllers/
│   │   ├── AdminController.php     # Admin dashboard & auth
│   │   ├── CandidateController.php # Candidate CRUD
│   │   ├── VoteController.php      # Voting process
│   │   └── VoterController.php     # Voter CRUD
│   ├── Models/
│   │   ├── AdminModel.php
│   │   ├── CandidateModel.php
│   │   ├── VoteModel.php
│   │   └── VoterModel.php
│   ├── Views/
│   │   ├── admin/                  # Admin panel views
│   │   ├── home/                   # Voter views (login, voting booth)
│   │   ├── components/             # Reusable UI components
│   │   └── layout/                 # Layout templates
│   └── Libraries/
│       └── PusherService.php       # Real-time broadcasting
├── public/
│   └── uploads/                    # Candidate photos
└── ...
```

---

## 🛡️ Security

| Feature | Description |
|---------|-------------|
| 🔑 **Unique Token** | Each voter has a unique one-time use token |
| 🔒 **CSRF Protection** | All forms are protected with CSRF tokens |
| 📍 **IP Tracking** | IP address is recorded during voting |
| 🔄 **DB Transaction** | Atomic operations prevent race conditions |
| ⚠️ **Fraud Detection** | Double voting check before submission |

---

## 🤝 Contributing

Contributions are always welcome! Please:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 👤 Author

**Rizky Maulana**
- GitHub: [@rizkymfrz](https://github.com/rizkymfrz)
- LinkedIn: [rizkymfrz](https://linkedin.com/in/rizkymfrz)
- Email: rizkymfrz@gmail.com

---

## 💬 Contact

If you have any questions or suggestions, feel free to create an issue in this repository.

---

<p align="center">
  Made with ❤️ for Indonesian Schools
</p>
