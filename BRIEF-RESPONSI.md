# Brief Responsi: Anata Budi Ayuni (Container Engineer, K13 KirimCepat)

Catatan persiapan presentasi. Berisi penjelasan konsep, alur presentasi sekitar 7 menit, perintah demo, dan jawaban untuk pertanyaan yang mungkin muncul.

---

## Bagian 1: Penjelasan (pahami dulu)

### 1.1 Peran Container Engineer dalam satu kalimat
> "Saya membungkus aplikasi KirimCepat (Node.js + MySQL) menjadi image Docker yang aman, kecil, dan teruji, lalu menyusun `compose.yaml` supaya pipeline Jenkins milik DevOps tinggal menarik image dari Docker Hub dan menjalankannya."

Posisi di kelompok:
```
Backend/QA menulis kode + test
        ↓
Container Engineer (Anata): Dockerfile, compose.yaml, .env.example, image di Docker Hub
        ↓
DevOps (Nabil): Jenkinsfile, menjalankan Test → Build → Push → Deploy → Smoke Test
```
Tanpa pekerjaan container, pipeline tidak punya apa-apa untuk di-build, di-push, dan di-deploy.

### 1.2 File yang dikerjakan dan fungsinya

| File | Fungsi | Poin penting |
|---|---|---|
| `Dockerfile` | Resep membuat image | 3 stage: `base` (npm ci), `test` (npm test), `prod` (hanya kode runtime) |
| `.dockerignore` | Daftar file yang tidak masuk image | `node_modules`, `.git`, `.env` tidak ikut |
| `compose.yaml` | Menjalankan app + db bersama | healthcheck, `depends_on: service_healthy`, network `internal`, volume, restart policy |
| `.env.example` | Contoh konfigurasi tanpa rahasia | `.env` asli ada di `.gitignore` |

### 1.3 Dockerfile multi-stage
```
base  : node:20-alpine + npm ci                 → dependency lengkap
test  : base + seluruh kode + RUN npm test      → kalau test gagal, build gagal
prod  : node:20-alpine baru + tzdata + npm ci --omit=dev + src, migrations, public
        USER node, TZ=Asia/Jakarta, CMD node src/server.js
```
Alasan desainnya:
- **Stage test:** Jenkins cukup punya Docker, tidak perlu Node.js terpasang. Test berjalan di lingkungan yang sama persis dengan produksi.
- **Stage prod terpisah:** devDependencies dan file test tidak ikut, jadi ukuran image hanya **51.7 MB** (49 MB terkompresi di Docker Hub).
- **`USER node`:** aplikasi tidak berjalan sebagai root.
- **`tzdata` + `TZ=Asia/Jakarta`:** jam di container WIB, penting untuk waktu pengiriman paket.
- **`COPY package*.json` sebelum `COPY src`:** layer `npm ci` di-cache, jadi build ulang cepat kalau yang berubah hanya kode.

### 1.4 compose.yaml
```
             ┌──────────── network frontend ────────────┐
pengguna ──► │ app  (anatabudiayuni/kirimcepat:latest)   │ port 8000
             └───────────────┬───────────────────────────┘
                             │ network backend (internal: true, tanpa internet)
                       ┌─────┴─────┐
                       │ db mysql:8 │ ── volume dbdata (data permanen)
                       └───────────┘
```
| Ketentuan tugas | Implementasi |
|---|---|
| App + DB | Service `app` dan `db` |
| Network backend `internal` | `backend: internal: true`, db hanya ada di network ini |
| Volume DB | `dbdata:/var/lib/mysql` |
| Healthcheck DB | `mysqladmin ping` |
| `depends_on: service_healthy` | App menunggu db sehat sebelum start |
| `restart: unless-stopped` | Di kedua service |
| `image:` dari Docker Hub, bukan `build:` | `anatabudiayuni/kirimcepat:latest` |
| Rahasia lewat `.env` | `env_file: .env`, password tidak ditulis di compose |

Tambahan di luar ketentuan: **healthcheck app** (`wget /health`) dan **TZ Asia/Jakarta** di kedua service.

### 1.5 Hubungan dengan pipeline Jenkins
| Stage Jenkins | Bagian dari pekerjaan container |
|---|---|
| Test | `docker build --target test` |
| Build Image | `docker build --target prod` dengan tag nomor build + `latest` |
| Push | `docker push` ke Docker Hub |
| Deploy | `docker compose pull && docker compose up -d` memakai `compose.yaml` |
| Smoke Test | `curl -f /health`: 200 kalau sehat, **503 kalau DB mati**, sehingga pipeline gagal |

Tantangan K13 (Multibranch Pipeline + `when { branch 'main' }`) dikerjakan DevOps. Deploy hanya terjadi di `main`, dan image yang di-deploy adalah image dari Dockerfile ini.

### 1.6 Angka yang perlu diingat
- Image prod: **51.7 MB** (Docker Hub: 49.26 MB terkompresi)
- Tag: **`3`** dan **`latest`**, satu digest yang sama
- Waktu start: db healthy ±5 detik, app healthy ±10 detik
- Data `tarif_zona`: 3 baris, tetap ada setelah `down`/`up`
- PR: **#1 "Container: healthcheck, image Docker Hub, hardening Dockerfile"**, merged

---

## Bagian 2: Alur presentasi (±7 menit)

Siapkan sebelum mulai: Docker Desktop **Engine running**, PowerShell di `C:\Users\anata\Documents\KirimCepat`, stack sudah jalan (`docker compose up -d --wait`), browser dengan tab GitHub, Docker Hub, `localhost:8000`, dan repo dokumentasi. Font terminal dibesarkan (Ctrl + scroll). Jangan buka `.env`.

### Menit 0–1: Pembuka
> "Saya Anata, Container Engineer di kelompok K13 KirimCepat. Tugas saya membuat aplikasi bisa berjalan di container secara aman dan konsisten, lalu menyediakan image di Docker Hub yang dipakai pipeline Jenkins untuk deploy."

Tunjukkan repo dokumentasi `github.com/anata-ayn/kirimcepat-container`: ada README, file container, bukti, dan screenshot.

### Menit 1–2.5: Dockerfile
Buka `Dockerfile`, tunjuk tiga stage.
> "Dockerfile ini multi-stage. Stage test menjalankan npm test di dalam container, jadi Jenkins tidak perlu Node. Stage prod hanya berisi kode runtime, berjalan sebagai user node, dengan zona waktu WIB. Hasilnya image hanya sekitar 50 MB."

### Menit 2.5–4: compose.yaml
Buka `compose.yaml`.
> "Ada dua service. Database hanya ada di network backend yang internal, jadi tidak bisa diakses dari luar. App menunggu database healthy dulu lewat depends_on service_healthy. Data disimpan di volume, dan image diambil dari Docker Hub, bukan di-build di server."

### Menit 4–6: Demo langsung
```powershell
docker compose ps
curl.exe -i http://localhost:8000/health
docker network inspect kirimcepat_backend --format "{{.Internal}}"
docker compose exec app whoami
docker compose stop db
curl.exe -i http://localhost:8000/health
docker compose start db
```
Narasi singkat:
- `ps`: "Dua service healthy, image dari akun Docker Hub saya, hanya app yang membuka port."
- `/health`: "200, aplikasi terhubung ke database."
- `Internal`: "true, network database terisolasi."
- `whoami`: "node, bukan root."
- `stop db` + `/health`: "503. Ini yang membuat Smoke Test di Jenkins gagal kalau deploy rusak."
- `start db`: "Pulih sendiri."

Kalau waktunya cukup, buka `localhost:8000` di browser.

### Menit 6–7: Distribusi, kolaborasi, penutup
Tunjukkan halaman Docker Hub (tag `3` dan `latest`), lalu PR #1 yang sudah merged.
> "Image saya push dengan dua tag, nomor versi untuk rollback dan latest untuk deploy. Semua perubahan masuk ke main lewat Pull Request. Kendala yang saya temui: konflik merge dengan PR backend, saya selesaikan dengan merge main ke branch saya; lalu migrasi dari VPS ke Windows, termasuk perbedaan perintah PowerShell. Semua bukti ada di repo dokumentasi."

**Rencana cadangan:** kalau demo gagal (Docker Desktop error, internet mati), buka `screenshots/README.md` di repo dokumentasi dan jelaskan dari screenshot. Semua langkah demo sudah ada di sana.

---

## Bagian 3: Pertanyaan yang mungkin muncul

**Kenapa multi-stage?**
Agar test dan produksi memakai satu Dockerfile, tapi image produksi tetap kecil dan tidak membawa devDependencies atau file test. Image kecil berarti lebih cepat di-push, di-pull, dan celah keamanannya lebih sedikit.

**Kenapa `node:20-alpine`?**
Alpine adalah base image yang sangat kecil (sekitar 5 MB). Node 20 adalah versi LTS.

**Apa bedanya `build:` dan `image:` di compose?**
`build:` membuat image di server saat deploy, sehingga lambat dan bisa berbeda tiap server. `image:` menarik image yang sudah jadi dan sudah lolos test dari Docker Hub, jadi yang di-deploy sama persis dengan yang diuji pipeline.

**Apa fungsi `internal: true`?**
Network tanpa akses keluar dan tidak bisa diakses dari host. Database hanya bisa dijangkau oleh app. Buktinya: ping ke 8.8.8.8 dari network itu menghasilkan `Network unreachable`.

**Bedanya `depends_on` biasa dan `service_healthy`?**
`depends_on` biasa hanya menunggu container db *start*, padahal MySQL butuh beberapa detik sampai siap. `service_healthy` menunggu sampai healthcheck `mysqladmin ping` berhasil, jadi app tidak error koneksi saat start.

**Kenapa `/health` membalas 503, bukan 200 dengan pesan error?**
Smoke Test memakai `curl -f`, yang hanya gagal kalau kode HTTP ≥ 400. Kalau tetap 200, deploy yang rusak akan dianggap berhasil.

**Kalau container dihapus, datanya hilang?**
Tidak. Data MySQL ada di volume `dbdata`. Sudah dibuktikan dengan `docker compose down` lalu `up`, dan data `tarif_zona` tetap ada. Data hanya hilang dengan `down -v`.

**Bagaimana password database diamankan?**
Password disimpan di `.env` yang ada di `.gitignore` (dibuktikan dengan `git check-ignore`). Di repo hanya ada `.env.example` tanpa password asli. Di Jenkins, kredensial Docker Hub disimpan di Credentials berdasarkan ID, bukan ditulis di Jenkinsfile.

**Kenapa ada tag nomor dan `latest`?**
`latest` dipakai compose untuk deploy versi terbaru. Tag nomor (`3`, atau nomor build Jenkins) menyimpan riwayat, jadi kalau versi baru bermasalah bisa rollback ke tag sebelumnya.

**Kenapa container tidak berjalan sebagai root?**
Kalau aplikasi diretas, penyerang hanya mendapat hak user `node`, bukan root, sehingga dampaknya lebih terbatas.

**Apa arti `restart: unless-stopped`?**
Container otomatis dinyalakan ulang kalau crash atau setelah Docker/server restart, kecuali sengaja dihentikan dengan `docker compose stop`.

**Apa itu healthcheck?**
Perintah yang dijalankan Docker secara berkala di dalam container untuk mengecek apakah layanan benar-benar berfungsi, bukan sekadar prosesnya hidup. Hasilnya terlihat sebagai status `(healthy)`.

**Apa kontribusi kamu ke tantangan K13?**
Tantangan K13 (Multibranch + deploy hanya di `main`) dikerjakan di Jenkinsfile oleh DevOps. Kontribusi saya: image dan compose yang dipakai stage Build, Push, dan Deploy, serta endpoint `/health` dengan kode 503 yang dipakai Smoke Test.

---

## Bagian 4: Checklist sebelum responsi
- [ ] Docker Desktop terbuka, **Engine running**
- [ ] `docker compose up -d --wait` sudah dijalankan, `docker compose ps` menunjukkan keduanya **healthy** dengan image `anatabudiayuni/kirimcepat:latest`
- [ ] `compose.override.yaml` sudah di-rename (jangan sampai image yang tampil `kirimcepat:demo`)
- [ ] Tab browser: repo kelompok (PR #1), Docker Hub tags, `localhost:8000`, repo dokumentasi
- [ ] `.env` **tidak** dibuka di layar
- [ ] Font terminal cukup besar untuk dibaca dari layar proyektor
