# 🎮 Python Platformer

> 📚 **Tugas Besar — Pengantar Rekayasa dan Desain**  
> Proof of concept game platformer 2D berbasis Python dan Pygame.

---

## 🕹️ Tentang Project

Game platformer 2D sederhana yang dibuat sebagai tugas besar mata kuliah Pengantar Rekayasa dan Desain. Project ini berfokus pada implementasi konsep dasar game development seperti physics, animasi sprite, dan collision detection.

---

## ✨ Fitur

- 🧍 **Karakter animasi** — idle, run, jump, double jump, wall jump, fall, hit
- 🌍 **Gravitasi & physics** — sistem gravitasi dan velocity
- 🧱 **Terrain** — platform dengan berbagai jenis blok
- 🎨 **Sprite sheet** — animasi karakter dari sprite sheet PNG
- 📋 **Menu** — tombol Play, Settings, Levels, Leaderboard, Achievements
- 🗺️ **Level system** — support hingga 50 level

---

## 📁 Struktur Project

```
Python-Platformer/
├── sepertiGame.py          # File utama game
├── assets/
│   ├── MainCharacters/
│   │   ├── MCkita/         # Sprite karakter utama
│   │   │   ├── idle.png
│   │   │   ├── run.png
│   │   │   ├── jump.png
│   │   │   ├── fall.png
│   │   │   ├── double_jump.png
│   │   │   ├── wall_jump.png
│   │   │   └── hit.png
│   │   ├── Appearing (96x96).png
│   │   └── Desappearing (96x96).png
│   ├── Menu/
│   │   ├── Buttons/        # Tombol-tombol menu
│   │   └── Levels/         # Thumbnail level (01–50)
│   └── Terrain/            # Sprite terrain & platform
```

---

## ▶️ Cara Menjalankan

**1. Install dependensi:**
```bash
pip install pygame
```

**2. Jalankan game:**
```bash
python sepertiGame.py
```

---

## 🎮 Kontrol

| Tombol | Aksi |
|--------|------|
| `←` / `→` | Gerak kiri / kanan |
| `Spasi` | Lompat |
| `Spasi` (2x) | Double jump |

---

## 🛠️ Teknologi

- **Python 3**
- **Pygame** — game engine dan rendering
- Sprite sheet animation system
- Collision detection dengan pixel mask

---

## 📝 Catatan

Project ini merupakan **proof of concept** yang dikembangkan untuk keperluan akademis. Masih banyak fitur yang belum diimplementasikan sepenuhnya (sistem level, leaderboard, achievements, dll).

---

## 👨‍💻 Author

> Dibuat untuk memenuhi Tugas Besar Pengantar Rekayasa dan Desain 🎓
