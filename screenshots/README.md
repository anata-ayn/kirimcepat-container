# Screenshot Dokumentasi: KirimCepat (Container Engineer)

Screenshot berikut diambil oleh **Anata Budi Ayuni** di laptop Windows (PowerShell, Docker Desktop 4.95, Docker Engine 29.8.2) setelah seluruh stack dipindahkan dari VPS ke laptop. Urutannya mengikuti alur kerja Container Engineer: **persiapan → build image → menjalankan stack → uji keamanan dan keandalan → distribusi ke Docker Hub → kolaborasi lewat GitHub**.

## Ringkasan

| No | Screenshot | Yang dibuktikan |
|---|---|---|
| 01 | Versi Docker | Docker Engine dan Compose v2 terpasang |
| 02 | Docker Desktop | Engine berjalan, stack `kirimcepat` aktif |
| 03 | Riwayat Git | PR container sudah masuk ke `main` |
| 04 | `.env` aman | File rahasia tidak ikut ter-commit |
| 05 | Build stage test | Unit test berjalan di dalam container |
| 06 | Build stage prod | Image produksi dengan 2 tag |
| 07 | Daftar image | Tag `3` dan `latest` menunjuk image yang sama |
| 08 | Compose up + ps | 2 service healthy, image dari Docker Hub |
| 09 | `/health` 200 | Aplikasi dan database terhubung |
| 10 | Browser | Aplikasi bisa diakses pengguna |
| 11 | Isolasi network | Network backend `internal`, tanpa akses internet |
| 12 | User dan zona waktu | Container berjalan non-root, waktu WIB |
| 13 | `/health` 503 | Kegagalan database terdeteksi |
| 14 | `/health` pulih | Aplikasi pulih otomatis |
| 15 | Persistensi | Data selamat walau container dihapus |
| 16 | Docker push | Image dikirim ke Docker Hub |
| 17 | Docker Hub | Tag `3` dan `latest` tersedia publik |
| 18 | Pull Request | Kontribusi container di repo kelompok |

---

## A. Persiapan

### 01. Versi Docker dan Docker Compose
![01 docker version](01-docker-version.png)

```powershell
docker version
docker compose version
```
Bagian **Client** (`windows/amd64`) dan **Server: Docker Desktop 4.95.0** (`linux/amd64`) sama-sama tampil. Artinya CLI di Windows sudah terhubung ke Docker Engine yang berjalan di WSL 2. Docker Compose **v5.6.0** adalah plugin Compose v2 (perintah `docker compose`, bukan `docker-compose`), yang dibutuhkan untuk `compose.yaml` dengan `depends_on: condition: service_healthy`.

### 02. Docker Desktop berjalan
![02 Docker Desktop running](02-docker-desktop-running.png)

Status **Engine running** di pojok kiri bawah menandakan Docker siap dipakai. Project `kirimcepat` bertanda hijau, jadi stack aplikasi + database sedang berjalan. Container lain di daftar adalah project tugas sebelumnya dan sedang berhenti.

### 03. Riwayat Git repo kelompok
![03 git log](03-git-log-branch.png)

```powershell
git log --oneline -5
```
Commit `e8d392a Merge pull request #1 from ZendayGT/container/hardening` menunjukkan pekerjaan container (Dockerfile, compose.yaml, .env.example) sudah masuk ke `main` lewat Pull Request. Di atasnya ada commit DevOps (pipeline Jenkins multibranch dan webhook), yang memakai image dan compose hasil pekerjaan ini.

### 04. File `.env` aman dari Git
![04 env aman](04-env-aman.png)

```powershell
git check-ignore -v .env
git status
```
Output `.gitignore:1:.env` membuktikan `.env` (berisi password database) diabaikan Git oleh baris pertama `.gitignore`. `git status` juga tidak menampilkan `.env`, jadi file itu tidak mungkin ikut ter-commit. Ketentuan tugas menyebut kebocoran `.env` bisa mengurangi nilai Containerization sampai 50%. Satu-satunya file untracked adalah `compose.override.yaml`, yaitu file uji lokal yang tidak dipakai di pipeline.

---

## B. Build image

### 05. Build stage test (unit test di dalam container)
![05 build test](05-build-test.png)

```powershell
docker build --target test -t kirimcepat:test .
```
Dockerfile memakai **multi-stage build**. Stage `test` menyalin seluruh kode lalu menjalankan `RUN npm test` (langkah `[test 2/2]`, 4.5 detik). Build berakhir `FINISHED`, jadi semua test lulus. Kalau ada satu test saja yang gagal, build langsung berhenti dengan error. Dengan cara ini, stage **Test** di Jenkins tidak perlu Node.js terpasang di server Jenkins, cukup Docker. Langkah `CACHED [base ...]` menunjukkan layer dependency dipakai ulang, sehingga build kedua dan seterusnya jauh lebih cepat.

### 06. Build stage prod dengan dua tag
![06 build prod](06-build-prod.png)

```powershell
docker build --target prod -t anatabudiayuni/kirimcepat:3 -t anatabudiayuni/kirimcepat:latest .
```
Stage `prod` hanya berisi yang dibutuhkan saat aplikasi berjalan: `tzdata`, dependency produksi (`npm ci --omit=dev`), lalu folder `src`, `migrations`, dan `public`. Kode test dan devDependencies tidak ikut. Image diberi **dua tag sekaligus**: nomor versi (`3`) untuk riwayat dan rollback, serta `latest` untuk deploy. Ini sama dengan ketentuan pipeline (tag nomor build + `latest`).

### 07. Daftar image
![07 docker images](07-docker-images.png)

```powershell
docker images anatabudiayuni/kirimcepat
```
Tag `3` dan `latest` punya **ID yang sama** (`c1779bbb647b`). Artinya keduanya adalah satu image yang sama, hanya dengan dua nama. Ukuran kontennya hanya **51.7 MB** karena memakai base `node:20-alpine` dan multi-stage build. Tag `2` adalah versi sebelumnya, disimpan untuk rollback.

---

## C. Menjalankan stack

### 08. Menjalankan stack dengan Docker Compose
![08 compose up dan ps](08-compose-up-ps.png)

```powershell
docker compose up -d --wait
docker compose ps
```
Opsi `--wait` membuat perintah menunggu sampai healthcheck lulus. Database dinyatakan **Healthy** lebih dulu (4.9 detik), baru aplikasi (9.9 detik). Urutan ini diatur oleh `depends_on: condition: service_healthy`, sehingga aplikasi tidak pernah start sebelum MySQL siap menerima koneksi.

Di `docker compose ps`, kolom IMAGE aplikasi adalah **`anatabudiayuni/kirimcepat:latest`**, yaitu image dari Docker Hub (compose memakai `image:`, bukan `build:`). Hanya aplikasi yang membuka port ke host (`0.0.0.0:8000->8000`). Database hanya menampilkan `3306/tcp` tanpa panah `->`, artinya **tidak bisa diakses dari luar** dan hanya bisa dijangkau aplikasi lewat network internal.

### 09. Endpoint `/health` (200 OK)
![09 health 200](09-health-200.png)

```powershell
curl.exe -i http://localhost:8000/health
```
Respons `HTTP/1.1 200 OK` dengan body `{"status":"ok","db":"up"}`. Endpoint ini tidak hanya mengecek bahwa aplikasi hidup, tapi juga menjalankan query ke MySQL. Endpoint yang sama dipakai oleh **healthcheck container** dan oleh stage **Smoke Test** di Jenkins.

### 10. Aplikasi di browser
![10 browser](10-browser.png)

Halaman **KirimCepat** ("Di mana paket Anda?") terbuka di `http://localhost:8000`, dengan menu Lacak resi, Kirim paket, dan Kurir. Ini membuktikan image produksi berisi frontend (folder `public`) dan aplikasi bisa dipakai pengguna langsung dari container.

---

## D. Keamanan dan keandalan

### 11. Isolasi network backend
![11 isolasi network](11-isolasi-network.png)

```powershell
docker network inspect kirimcepat_backend --format "{{.Internal}}"
docker run --rm --network kirimcepat_backend alpine ping -c1 -W2 8.8.8.8
```
Network `backend` (tempat database berada) bernilai `Internal = true`, sesuai `internal: true` di `compose.yaml`. Untuk membuktikannya, sebuah container uji di network itu mencoba ping ke internet (8.8.8.8) dan hasilnya **`Network unreachable`**. Jadi database tidak bisa dijangkau dari luar, dan tidak bisa menghubungi luar. Aplikasi terhubung ke dua network: `frontend` untuk melayani pengguna dan `backend` untuk berbicara dengan database.

### 12. User non-root dan zona waktu
![12 user dan zona waktu](12-user-tz.png)

```powershell
docker compose exec app whoami
docker compose exec app date
```
Aplikasi berjalan sebagai user **`node`**, bukan `root` (instruksi `USER node` di Dockerfile). Kalau aplikasi diretas, penyerang tidak langsung mendapat hak root di dalam container. Jam di container menunjukkan **WIB** (`TZ=Asia/Jakarta` + paket `tzdata`), sehingga waktu pengiriman paket dan log tercatat dalam waktu Indonesia.

### 13. Database dimatikan: `/health` 503
![13 health 503](13-health-503.png)

```powershell
docker compose stop db
curl.exe -i http://localhost:8000/health
```
Saat database dihentikan, `/health` membalas **`503 Service Unavailable`** dengan body `{"status":"error","db":"down"}`, bukan tetap 200. Ini penting untuk stage **Smoke Test**: `curl -f` di Jenkins hanya gagal jika kode HTTP ≥ 400, jadi deploy dengan database yang bermasalah akan terdeteksi dan pipeline ditandai gagal.

### 14. Database dinyalakan lagi: pulih otomatis
![14 health pulih](14-health-pulih.png)

```powershell
docker compose start db
curl.exe -i http://localhost:8000/health
```
Setelah database dinyalakan kembali, `/health` langsung kembali **`200 OK`** dan `"db":"up"` tanpa perlu me-restart aplikasi. Koneksi database dibuka ulang otomatis. Ditambah `restart: unless-stopped` di kedua service, stack bisa pulih sendiri dari gangguan sementara.

### 15. Persistensi data (volume)
![15 persistensi](15-persistensi.png)

```powershell
docker compose down
docker compose up -d --wait
"SELECT COUNT(*) AS jumlah_tarif FROM tarif_zona;" | docker compose exec -T db sh -c 'mysql -uroot -p$MYSQL_ROOT_PASSWORD kirimcepat'
```
`docker compose down` menghapus kedua container dan kedua network (`Removed`). `up` membuat semuanya baru lagi (`Created`, `Healthy`). Setelah itu tabel `tarif_zona` masih berisi **3 baris**. Data selamat karena disimpan di **volume `dbdata`**, bukan di dalam container. Password database diambil dari variabel di dalam container, jadi tidak pernah tampil di layar.

Percobaan pertama di screenshot ini sempat gagal dengan `ERROR 1064`, karena PowerShell membuang tanda kutip ganda di dalam perintah. Masalah ini diatasi dengan mengirim query lewat pipe (`|`) ke `docker compose exec -T`.

---

## E. Distribusi dan kolaborasi

### 16. Push image ke Docker Hub
![16 docker push](16-docker-push.png)

```powershell
docker push anatabudiayuni/kirimcepat:3
docker push anatabudiayuni/kirimcepat:latest
```
Kedua tag berhasil dikirim dan menghasilkan **digest yang sama** (`sha256:c1779bbb…`), jadi isinya identik. Sebagian besar layer berstatus `Layer already exists`, artinya Docker hanya mengunggah layer yang berubah, sehingga push berikutnya cepat dan hemat bandwidth. Login memakai **Personal Access Token** Docker Hub, bukan password akun.

### 17. Image di Docker Hub
![17 Docker Hub](17-docker-hub.png)

Halaman `hub.docker.com/r/anatabudiayuni/kirimcepat/tags` menampilkan tag **`latest`** dan **`3`** dengan digest yang sama (`568651355562`), platform `linux/amd64`, dan ukuran terkompresi **49.26 MB**. Image ini yang ditarik oleh `compose.yaml` (`image: anatabudiayuni/kirimcepat:latest`) dan oleh stage **Deploy** di Jenkins, sehingga server mana pun bisa menjalankan aplikasi tanpa harus build ulang.

### 18. Pull Request di repo kelompok
![18 PR GitHub](18-github-pr.png)

Daftar Pull Request di `github.com/NabilSabila/KirimCepat` menunjukkan **PR #1 "Container: healthcheck, image Docker Hub, hardening Dockerfile" oleh `anata-ayn`**, yang sudah digabungkan (merged) ke `main`. PR berikutnya dari anggota lain (frontend, endpoint backend, pipeline Jenkins, QA) dibangun di atas pondasi container ini. Semua perubahan ke `main` masuk lewat PR, sesuai ketentuan kolaborasi Git.
