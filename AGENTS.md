# AI AGENT CONTEXT & MULTI-PROJECT GUIDE (OPENCODE)
## Proyek: Web Fleet Customer Bengkel KIM 3 (Master Truck)

Selamat datang, AI Agent (OpenCode / Cursor / Claude). Dokumen ini memberikan pemahaman lengkap mengenai proyek ini serta proyek partner terkait (**Pos Security Gerbang**).

---

## 1. Identitas Proyek Ini: Web Fleet Customer (`Bengkel-Kim3`)
- **Direktori Kerja**: `D:\my-project\Project Backendless\Bengkel-Kim3` (atau folder aktif saat ini).
- **Port Lokal**: `http://localhost:3000`
- **Panduan Detail**: Buka dan baca [`./AI_AGENT_CONTEXT.md`](./AI_AGENT_CONTEXT.md).
- **Fungsi Utama**:
  - Monitoring armada truk customer & live milestone tracking SPK pengerjaan servis.
  - Persetujuan estimasi biaya & pekerjaan tambahan.
  - Cetak faktur/invoice resmi POS bengkel.
  - Reservasi jadwal booking servis oleh customer (`sch_fleet.booking_service`).
  - Portal Super Admin untuk manajemen akun & pengaturan situs.

---

## 2. Proyek Partner: Pos Security Gerbang (`Bengkel-Kim3-Security`)
> [!IMPORTANT]
> Proyek partner berada di folder tetangga: `../Bengkel-Kim3-Security` (Path absolut: `D:\my-project\Project Backendless\Bengkel-Kim3-Security`).
> **Anda memiliki izin penuh untuk membaca dan mengedit file di folder `../Bengkel-Kim3-Security` bila user meminta perubahan yang berkaitan dengan Pos Security.**

- **Port Lokal Security**: `http://localhost:3500`
- **Konteks Detail Security**: Buka file `../Bengkel-Kim3-Security/AI_AGENT_CONTEXT.md`.
- **Fungsi Utama Security**:
  - Pemeriksaan Check-In kendaraan (Kedatangan) berdasarkan Booking atau Walk-In.
  - Multi-camera dokumentasi 4 sudut fisik kendaraan yang tersimpan di `sch_pos.ms_foto`.
  - Monitoring kendaraan aktif di dalam bengkel (`waktu_check_out IS NULL`).
  - Pemeriksaan Check-Out kendaraan (hanya aktif jika invoice POS berstatus LUNAS).
  - Gate Pass Digital / Memo Keluar (`sch_fleet.memo_keluar`).
  - Autentikasi Staf Security via DarkoPOS API (`POST /api/v1/users/login`).
- **Remote Git Security**: `https://github.com/awand795/security-mastertruck.git`

---

## 3. Integrasi & Alur Data Antar Kedua Proyek

Kedua proyek berbagi database operasional yang sama (`dba_dev_pos` di `122.248.253.73:8832`) dan gateway API yang sama (`http://94.237.69.119:8081` dengan `X-Api-Key: KIM3-SECURE-TOKEN-2026-X998A7B6C`).

```
[CUSTOMER FLEET (Port 3000)]                    [POS SECURITY (Port 3500)]
         │                                                  │
1. Reservasi Booking (sch_fleet.booking_service)            │
         └─────────────────────────────────────────────────►│ 2. Deteksi nopol saat kedatangan
                                                            │    (Cek Booking Confirmed / Walk-In)
                                                            │    Ambil Foto 4 Sudut (sch_pos.ms_foto)
3. Live Monitoring Masuk ◄──────────────────────────────────┘ 4. Eksekusi Check-In (sch_pos.kunjungan_masuk)
   (via sch_fleet.v_kunjungan_gerbang & /kim3/kunjungan-service)
         │
5. Pengerjaan WO Mekanik & Kasir POS Melunasi Invoice
   (sch_pos.tbl_pos status 'Lunas')
         │
         └─────────────────────────────────────────────────►│ 6. Truk Masuk Daftar "Siap Checkout"
                                                            │    Security Eksekusi Check-Out
7. Status Selesai & Ditutup ◄───────────────────────────────┘ 8. Terbit Gate Pass (sch_fleet.memo_keluar)
   (waktu_check_out terisi)
```

---

## 4. Kredensial Server & Akses Cepat

- **SSH API Builder Server**:
  ```bash
  ssh -i "C:\Users\awand\Downloads\awanda.pem" -p 8822 -o StrictHostKeyChecking=no awanda@94.237.69.119
  ```
- **Database Setting Gateway (`data_setting_sync`)**:
  - `127.0.0.1:8832` | user: `postgres` | pass: `postgre!PowerData@202608` | Tabel: `sch_sync.api_endpoints`
- **Database Operasional (`dba_dev_pos`)**:
  - `122.248.253.73:8832` | user: `postgres` | pass: `techRiderDevelop` | Schemas: `sch_fleet`, `sch_pos`

---

## 5. Perintah Menjalankan Server Lintas Folder

```powershell
# Jalankan Web Fleet Customer (Port 3000):
npm run dev -- --port 3000

# Jalankan Security Gate Portal (Port 3500):
cd "../Bengkel-Kim3-Security"; npm run dev -- --port 3500
```

---

## 6. Pemisahan Environment (`main` Prod vs `develop` Dev) & Aturan Build/Deploy Docker

> [!CAUTION]
> **WAJIB DIIKUTI SETIAP KALI USER MEMINTA BUILD DOCKER, PUSH, DAN DEPLOY:**
> - **Selalu pastikan berada di branch `main` (Production)** sebelum menjalankan `docker build`, `docker push`, dan deploy ke `52.77.133.95:3000`.
> - **JANGAN PERNAH** build/deploy image production dari branch `develop`!

| Environment | Branch Git | Prefix Endpoint Frontend (`src/api/client.ts`) | `connection_id` API Builder (`sch_sync.api_endpoints`) | Database Target |
| :--- | :--- | :--- | :--- | :--- |
| **Production** | `main` | `/mastertruck/*` | `1789369839047` | `bengkeldarkopos` (Prod) |
| **Development** | `develop` | `/kim3/*` | `1790050800000` | `dba_dev_pos` (Dev) |

### Checklist Wajib Sebelum Build/Deploy & Sinkronisasi Backend
1. Pastikan branch aktif adalah `main` (`git branch --show-current` -> `main`) dan `src/api/client.ts` hanya memanggil `/mastertruck/*` (bukan `/kim3/*`).
2. Jika ada perubahan SQL/endpoint baru di API Builder (`sch_sync.api_endpoints`), pastikan query, `parameters`, `enable_pagination`, dan `security_mode` identik antara `/mastertruck/*` dan `/kim3/*`, tetapi `connection_id` tetap terpisah (`1789369839047` untuk `/mastertruck/*`, `1790050800000` untuk `/kim3/*`).
3. Perintah Build, Push & Deploy Production (`52.77.133.95:3000`):
   ```powershell
   npx tsc --noEmit
   docker build -t awandadarkotech/webfleet-mastertruck:latest .
   docker push awandadarkotech/webfleet-mastertruck:latest
   ssh -i "C:\Users\awand\Downloads\awanda.pem" -p 8822 -o StrictHostKeyChecking=no awanda@52.77.133.95 "docker pull awandadarkotech/webfleet-mastertruck:latest && docker stop webfleet-mastertruck || true && docker rm webfleet-mastertruck || true && docker run -d --name webfleet-mastertruck --restart unless-stopped -p 3000:80 awandadarkotech/webfleet-mastertruck:latest && sleep 2 && curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:3000"
   ```

---

## 7. Rencana Migrasi Foto Security (`ms_foto`) ke AWS S3 via DarkoSync (Tanpa Rebuild APK)

> [!IMPORTANT]
> - **DarkoSync** (`94.237.69.119:8081` / UI `:5173`) sudah dilengkapi fitur upload S3 & query token `/api/s3/v1/photo` (dijadwalkan deploy pukul `23:00`). **DILARANG mengedit source code DarkoSync (`dashboard db compare custom`)** kecuali user meminta.
> - **JANGAN ubah atau rebuild APK Production** karena sudah dipakai client. Seluruh migrasi dilakukan dari backend API Builder (`sch_sync.api_endpoints`).
> - **WAJIB test di Environment DEV (`/kim3/security/*`) terlebih dahulu** menggunakan APK **DarkoGate Dev** (branch `develop` di `bengkel_kim3_security_app`), baru setelah sukses & disetujui user diterapkan ke **Production (`/mastertruck/security/*`)**.

### Kredensial & Kontrak S3 DarkoSync
- **S3 API Token**: `ds3_086d24a0f6ef5062c753c8574f3f7906e8e5cd12df49456a`
- **Endpoint S3**:
  - Upload: `POST /api/s3/v1/upload`
  - View Image (untuk `NetworkImage` APK): `GET /api/s3/v1/photo?folder=...&fileName=...&token=ds3_086d24a0f6ef5062c753c8574f3f7906e8e5cd12df49456a`

### Langkah Kerja untuk AI Agent Berikutnya

#### Tahap 1: Konfigurasi & Test di DEV (`/kim3/security/*`)
1. Cek kolom baru fitur S3 pada tabel `sch_sync.api_endpoints` di database `data_setting_sync` (`127.0.0.1:8832` via SSH `94.237.69.119`).
2. Update endpoint **`/kim3/security/add-foto`** (`connection_id = 1790050800000`):
   - Aktifkan `enable_file_upload = true`, `file_param_name = 'foto_data'`, dan arahkan target upload ke **S3** menggunakan token `ds3_086d24a0f6ef5062c753c8574f3f7906e8e5cd12df49456a` dengan folder dinamis per kunjungan/environment (misal `dev/security/{{kunjungan_id}}` atau sesuai konvensi setting DarkoSync).
   - Pada SQL `INSERT INTO sch_pos.ms_foto (..., foto_data, ...)`, simpan **nama file / S3 key-nya saja** di kolom `foto_data` (bukan base64/hex lagi).
3. Update endpoint **`/kim3/security/foto-kunjungan`** (`connection_id = 1790050800000`):
   - SQL **WAJIB backward-compatible** agar foto lama di `ms_foto` (hex `\x...` / base64) dan foto baru (nama file / key S3) sama-sama tampil di APK tanpa ubah APK:
     - Jika `LEFT(foto_data, 2) = '\x'` → konversi ke `'data:image/jpeg;base64,' || REPLACE(encode(decode(SUBSTRING(foto_data FROM 3), 'hex'), 'base64'), E'\n', '')`.
     - Jika `foto_data LIKE 'data:%'` atau `foto_data LIKE 'http%'` → kembalikan apa adanya.
     - Selain itu (nama file / key S3) → rakit URL `http://94.237.69.119:8081/api/s3/v1/photo?folder=...&fileName=...&token=ds3_086d24a0f6ef5062c753c8574f3f7906e8e5cd12df49456a` (pastikan URL-nya merespons HTTP `200` image JPEG saat diuji `curl`).
4. Uji coba end-to-end dengan user menggunakan **DarkoGate Dev** (`/kim3/*` → `dba_dev_pos`):
   - Check-In + upload foto → pastikan di `dba_dev_pos` (`sch_pos.ms_foto.foto_data`) hanya tersimpan nama file / key, foto benar-benar masuk ke AWS S3, dan di **Riwayat Keluar → Detail Memo Keluar** foto tampil normal.

#### Tahap 2: Terapkan ke PRODUCTION (`/mastertruck/security/*`) Setelah DEV Sukses & Di-Approve
1. Salin konfigurasi upload S3 & query `CASE WHEN` yang sama ke **`/mastertruck/security/add-foto`** dan **`/mastertruck/security/foto-kunjungan`** (pastikan `connection_id` tetap `1789369839047` untuk `bengkeldarkopos` dan folder S3 terpisah dari Dev, misal `prod/security/{{kunjungan_id}}`).
2. Verifikasi `curl` pada `/mastertruck/security/foto-kunjungan` untuk kunjungan lama (masih `\x` hex → tetap muncul base64) dan kunjungan baru (S3 → URL `http://94.237.69.119:8081/api/s3/v1/photo?...` merespons `200`).

