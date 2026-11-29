# Petualangan Hijaiyah — Level 1: Hutan Bambu

Game 3D edukasi Hijaiyah untuk anak, dibuat dengan Three.js r187.
Karakter Zaid menjelajahi hutan bambu bersama Ustadz Hamzah dan Zahra.

## Cara main

- Kumpulkan 5 apel
- Pecahkan 3 peti kayu — hati-hati peti bom berlampu merah berkedip dan batu gelinding
- Injak huruf ج "ja" yang benar
- Panah tali untuk menjatuhkan jembatan bambu menyeberangi sungai
- Lewati gapura huruf ح "ha" untuk menang, bintang 1–3

Kontrol: joystick virtual di kiri, tombol Panah / Meluncur / Serang / Lompat di kanan, 3 hati.
Keyboard: WASD untuk bergerak, Spasi untuk lompat, J untuk serang, K untuk panah, Shift untuk meluncur.

## Jalankan lokal

Buka `index.html` di browser, atau jalankan server statis:

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000

## Deploy ke Cloudflare Pages

Repo ini statis, tanpa build step.

- Di Cloudflare Pages, buat project baru dari repo GitHub ini
- Framework preset: None / Static
- Build command: (kosong)
- Build output directory: `.` (root)
- Atau dengan Wrangler: `npx wrangler pages deploy . --project-name petualangan-hijaiyah`

File `wrangler.toml` di repo ini sudah disiapkan untuk Pages dengan output root.
