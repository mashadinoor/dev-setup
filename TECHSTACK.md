# Tech Stack Reference — Mashadinoor

Dokumen ini jadi acuan biar konsisten pilih teknologi di tiap project baru — juga dipakai sebagai konteks buat AI assistant (Claude/ChatGPT) supaya rekomendasinya nyambung sama stack yang aku pakai.

> **Status:** Fokus development sekarang **hanya web development**. Project desktop app (Tauri/React/Rust) sudah di-drop.

---

## 1. Web Development (Fokus Utama)

| Layer | Teknologi |
|---|---|
| Backend | **Laravel** (PHP) |
| Frontend | **Vue.js** |
| Styling | **Tailwind CSS** |
| Database | MySQL/MariaDB (default Laravel) |

**Environment/tools terkait:**
- Composer (dependency manager PHP)
- Laravel Sail / Herd (local dev environment) — pilih salah satu
- Vite (build tool, default bundled di Laravel + Vue)
- SQLTools (VS Code) buat cek database langsung

**Aturan:** Semua web app baru (internal tool, dashboard, company site) **default ke stack ini**, kecuali ada alasan kuat pakai yang lain (misal maintain project existing berbasis Flask).

---

## 2. Python / Data & Automation (Sekunder)

Dipakai untuk maintain project existing seperti dashboard LOPI (Flask + Supabase), atau automation/script sederhana.

| Layer | Teknologi |
|---|---|
| Framework | Flask |
| Database | Supabase (PostgreSQL) |
| Hosting | Render |
| Package/env manager | **uv** (gantiin pip + venv + pyenv) |
| Linter/formatter | Ruff |

**Alur kerja project Python baru:**
```powershell
cd nama-project
uv venv --python 3.12
.venv\Scripts\activate
uv pip install flask
```

---

## 3. VS Code Extension (Terinstall)

```
bmewburn.vscode-intelephense-client       # PHP Intelephense — Laravel/PHP
charliermarsh.ruff                        # Python linter/formatter
christian-kohler.path-intellisense        # Autocomplete path file
dbaeumer.vscode-eslint                    # ESLint — JS/Vue
eamodio.gitlens                           # Git history & blame
esbenp.prettier-vscode                    # Formatter JS/Vue/CSS
github.github-vscode-theme                # Theme
laravel.vscode-laravel                    # Laravel official support
ms-python.debugpy                         # Python debugger
ms-python.python                          # Python (Microsoft)
ms-python.vscode-pylance                  # Python language server
ms-python.vscode-python-envs              # Python environment manager
mtxr.sqltools                             # Database client (MySQL/Postgres)
oderwat.indent-rainbow                    # Visualisasi indentasi
pkief.material-icon-theme                 # Icon theme
rangav.vscode-thunder-client              # API testing (ganti Postman)
rodrigovallades.es7-react-js-snippets     # Snippet React (dipakai occasional)
usernamehw.errorlens                      # Error/warning inline
vue.volar                                 # Vue - Official (Vue 3 support)
```

> Note: `bmewburn.vscode-intelephense-client` versi gratis cukup buat kebanyakan kasus. `laravel.vscode-laravel` sudah cover autocomplete route/view/config, jadi extension "Laravel Extra Intellisense" versi lama tidak perlu lagi.

Install semua sekaligus lewat `extensions.txt` di repo ini — lihat `README.md`.

---

## 4. Aturan Konsistensi

1. **Web app baru** → default ke **Laravel + Vue + Tailwind**.
2. **Maintain/automation project Python existing** → tetap pakai Flask + uv, tidak perlu migrasi kecuali diminta.
3. **Tidak ada project desktop app baru** untuk saat ini — kalau muncul kebutuhan lagi, evaluasi ulang stack-nya (jangan asumsikan balik ke Tauri/React otomatis).
4. Hindari nyampur stack tanpa alasan jelas — kalau ragu, balik ke aturan di atas.

---

*Terakhir diupdate: 3 Juli 2026*