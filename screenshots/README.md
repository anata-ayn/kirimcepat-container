# Screenshot Dokumentasi: KirimCepat (Container Engineer)

Screenshot diambil oleh **Anata Budi Ayuni** di laptop Windows (PowerShell, Docker Desktop, browser), dengan urutan sesuai panduan migrasi Windows. Simpan setiap gambar di folder ini **dengan nama file persis seperti di tabel**, supaya langsung tampil di halaman ini.

**Cara mengambil screenshot:** tekan `Win + Shift + S`, lalu pilih area. Snipping Tool otomatis menyimpan ke `C:\Users\<nama>\Pictures\Screenshots`. Ganti nama filenya sesuai tabel.

**Aturan:**
- Jangan sampai **isi `.env`, password, atau token** ikut terlihat. Tutup atau sensor dulu sebelum menyimpan.
- Usahakan perintah **dan** hasilnya terlihat dalam satu gambar.
- Format PNG, cukup jendela terminal atau browser saja (tidak perlu satu layar penuh).

---

## Daftar screenshot

| No | File | Langkah | Yang harus terlihat |
|---|---|---|---|
| 01 | `01-docker-version.png` | `docker version` dan `docker compose version` | Client + Server (Docker Desktop), compose v2 |
| 02 | `02-docker-desktop-running.png` | Buka Docker Desktop | Status **Engine running** |
| 03 | `03-git-log-branch.png` | `git log --oneline -5` di repo KirimCepat | Commit container milik Anata |
| 04 | `04-env-aman.png` | `git check-ignore -v .env` dan `git status` | `.gitignore:...:.env`, `.env` tidak muncul di status |
| 05 | `05-build-test.png` | `docker build --target test -t kirimcepat:test .` | Baris `npm test` dan **tests passed**, build `FINISHED` |
| 06 | `06-build-prod.png` | `docker build --target prod -t anatabudiayuni/kirimcepat:3 -t anatabudiayuni/kirimcepat:latest .` | Build selesai tanpa error |
| 07 | `07-docker-images.png` | `docker images anatabudiayuni/kirimcepat` | Tag `3` dan `latest` dengan IMAGE ID yang sama |
| 08 | `08-compose-up.png` | `docker compose up -d --wait` | `kirimcepat-db-1 Healthy`, `kirimcepat-app-1 Healthy` |
| 09 | `09-compose-ps.png` | `docker compose ps` | Kedua service **(healthy)**, hanya app yang punya port `8000` |
| 10 | `10-health-200.png` | `curl.exe -i http://localhost:8000/health` | `HTTP/1.1 200 OK` dan `"db":"up"` |
| 11 | `11-browser.png` | Buka `http://localhost:8000` di browser | Halaman KirimCepat tampil |
| 12 | `12-isolasi-network.png` | `docker network inspect kirimcepat_backend --format "{{.Internal}}"` lalu `docker run --rm --network kirimcepat_backend alpine ping -c1 -W2 8.8.8.8` | `true` dan `Network unreachable` |
| 13 | `13-user-tz.png` | `docker compose exec app whoami` lalu `docker compose exec app date` | `node` dan zona waktu `WIB` |
| 14 | `14-health-503.png` | `docker compose stop db` lalu `curl.exe -i http://localhost:8000/health` | `503` dan `"db":"down"` |
| 15 | `15-health-pulih.png` | `docker compose start db`, tunggu sebentar, lalu ulangi curl | Kembali `200` |
| 16 | `16-persistensi.png` | `docker compose down` lalu `docker compose up -d --wait` lalu `docker compose exec db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SELECT COUNT(*) FROM $MYSQL_DATABASE.tarif_zona"'` | Data masih ada setelah `down` / `up` |
| 17 | `17-docker-push.png` | `docker push anatabudiayuni/kirimcepat:3` dan `docker push anatabudiayuni/kirimcepat:latest` | `Pushed` / `digest: sha256:...` |
| 18 | `18-docker-hub.png` | Buka `https://hub.docker.com/r/anatabudiayuni/kirimcepat/tags` | Tag `3` dan `latest` muncul |
| 19 | `19-github-pr.png` | Halaman PR di `github.com/NabilSabila/KirimCepat/pulls?q=is:pr` | PR #1 oleh `anata-ayn` (Container: healthcheck, image Docker Hub, hardening Dockerfile) berstatus **Merged** |
| 20 | `20-repo-dokumentasi.png` | Buka `https://github.com/anata-ayn/kirimcepat-container` | README, folder `container/`, `bukti/`, `screenshots/` |

---

## Galeri

### Persiapan
![01 docker version](01-docker-version.png)
![02 Docker Desktop running](02-docker-desktop-running.png)
![03 git log](03-git-log-branch.png)
![04 env aman](04-env-aman.png)

### Build image
![05 build test](05-build-test.png)
![06 build prod](06-build-prod.png)
![07 docker images](07-docker-images.png)

### Menjalankan stack
![08 compose up](08-compose-up.png)
![09 compose ps](09-compose-ps.png)
![10 health 200](10-health-200.png)
![11 browser](11-browser.png)

### Keamanan dan keandalan
![12 isolasi network](12-isolasi-network.png)
![13 user dan zona waktu](13-user-tz.png)
![14 health 503](14-health-503.png)
![15 health pulih](15-health-pulih.png)
![16 persistensi](16-persistensi.png)

### Distribusi dan kolaborasi
![17 docker push](17-docker-push.png)
![18 Docker Hub](18-docker-hub.png)
![19 PR GitHub](19-github-pr.png)
![20 repo dokumentasi](20-repo-dokumentasi.png)
