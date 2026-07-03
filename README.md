# Dev Setup — Mashadinoor

Repo ini berisi konfigurasi dan referensi biar setup development environment (VS Code, tech stack, extension) konsisten setiap install ulang Windows atau pindah PC baru.

## Isi Repo

| File | Fungsi |
|---|---|
| [`tech-stack.md`](./tech-stack.md) | Acuan teknologi yang dipakai per jenis project. Juga dipakai sebagai konteks buat AI assistant (Claude/ChatGPT) supaya rekomendasinya konsisten sama stack yang aku pakai. |
| `extensions.txt` | Daftar extension ID VS Code, satu per baris. |

## Cara Pakai — Setup PC Baru

### 1. Install VS Code
Download dari [code.visualstudio.com](https://code.visualstudio.com/)

### 2. Install semua extension sekaligus

**PowerShell:**
```powershell
Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }
```

**Bash/Linux/Mac (kalau butuh):**
```bash
while read -r ext; do code --install-extension "$ext"; done < extensions.txt
```

### 3. Install tools pendukung

- **uv** (Python package/env manager):
  ```powershell
  irm https://astral.sh/uv/install.ps1 | iex
  ```
  Lalu install Python:
  ```powershell
  uv python install 3.12
  ```

- **Composer** (PHP dependency manager) — download dari [getcomposer.org](https://getcomposer.org/)
- **Node.js** (untuk Vue/Vite) — pakai [nvm-windows](https://github.com/coreybutler/nvm-windows) biar gampang ganti versi

### 4. Baca `tech-stack.md`
Sebelum mulai project baru, cek dulu stack apa yang harus dipakai biar konsisten.

## Cara Update Daftar Extension

Kalau install extension baru dan mau di-backup ke repo ini:
```powershell
code --list-extensions > extensions.txt
```
Lalu commit & push perubahan.

## Untuk AI Assistant

Kalau kamu (AI) sedang baca repo ini buat bantu Mashadinoor: **selalu rujuk `tech-stack.md`** sebagai sumber kebenaran soal teknologi apa yang boleh direkomendasikan. Jangan sarankan stack di luar itu kecuali Mashadinoor minta eksplisit.

---
*Terakhir diupdate: 3 Juli 2026*