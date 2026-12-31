# Panduan Migrasi Endpoint APK Mobile Security ke DB UpCloud (`truckdarkoerp`)

Dokumen ini disiapkan untuk melanjutkan pemindahan **27 endpoint `/mastertruck/security/*`** dari server lama (**52.77.133.95 / `bengkeldarkopos`**) ke database baru (**UpCloud / `truckdarkoerp`**) setelah proses restore database selesai dilakukan.

---

## 1. Status Saat Ini (Per 2026-12-31)

| Komponen | Lokasi / Target | Status |
| :--- | :--- | :--- |
| **Web Fleet Frontend** | Server baru `213.163.207.200:3000` (`webfleet-mastertruck`) | Sudah jalan (HTTP `200`) |
| **Koneksi DB Baru (`MT-TRUCKDARKOERP-UPCLOUD`)** | `connection_id = 1798679000000` (`use_ssh = true` via `213.163.207.200:8822`, `ssl_mode = require`) | Sudah ditambahkan di `sch_sync.connections` |
| **68 Endpoint Web Fleet (`/mastertruck/*` non-`/security/*`)** | `connection_id = 1798679000000` (`truckdarkoerp`) | Sudah dipindah |
| **27 Endpoint APK Mobile Security (`/mastertruck/security/*`)** | `connection_id = 1789369839047` (`bengkeldarkopos` server 52) | **Menunggu restore DB selesai** |

> [!NOTE]
> Semua 95 endpoint tetap berada di satu group yang sama: **`Prod - Web Fleet & Security`**.

---

## 2. Kredensial & Referensi ID

- **SSH API Builder Server**:
  ```bash
  ssh -i "C:\Users\awand\Downloads\awanda.pem" -p 8822 -o StrictHostKeyChecking=no awanda@94.237.69.119
  ```
- **Database Setting Gateway (`data_setting_sync`)**:
  - `127.0.0.1:8832` | user: `postgres` | pass: `postgre!PowerData@202608` | tabel: `sch_sync.api_endpoints`, `sch_sync.connections`
- **ID Koneksi**:
  - Server lama (`bengkeldarkopos` @ `52.77.133.95`): **`1789369839047`**
  - Server baru (`truckdarkoerp` @ UpCloud via SSH `213.163.207.200:8822`): **`1798679000000`**

---

## 3. Checklist Wajib Sebelum Memindahkan Endpoint APK Mobile

1. Pastikan database **`truckdarkoerp`** di UpCloud sudah selesai di-restore dari server 52 (`bengkeldarkopos`).
2. Pastikan tabel & view berikut sudah ada dan datanya lengkap di `truckdarkoerp`:
   - `sch_pos.kunjungan_masuk`
   - `sch_pos.ms_foto`
   - `sch_pos.tbl_wo`, `sch_pos.tbl_pos`, `sch_pos.tbl_request_service`, `sch_pos.tbl_member_unit`, `sch_pos.tbl_employee`, `sch_pos.tbl_store`
   - `sch_fleet.booking_service`, `sch_fleet.memo_keluar`, `sch_fleet.pengguna`, `sch_fleet.foto`
   - View: `sch_fleet.v_spk_pos_service`, `sch_fleet.v_kendaraan_lookup`, `sch_fleet.v_security_booking_active`
3. Pastikan koneksi **`1798679000000` (`MT-TRUCKDARKOERP-UPCLOUD`)** berhasil *Test Connection* di UI DarkoSync (`94.237.69.119:5173`).

---

## 4. SQL Pemindahan 27 Endpoint `/mastertruck/security/*` ke UpCloud

Jalankan di database **`data_setting_sync`** (`127.0.0.1:8832` di server `94.237.69.119`):

```sql
-- Pindahkan 27 endpoint APK Mobile Security ke DB baru truckdarkoerp
UPDATE sch_sync.api_endpoints
SET
    connection_id = '1798679000000',
    updated_at = NOW()
WHERE group_name = 'Prod - Web Fleet & Security'
  AND endpoint_path LIKE '/mastertruck/security/%';

-- Verifikasi (seharusnya 95 endpoint semuanya sudah di 1798679000000)
SELECT group_name, connection_id, COUNT(*) AS cnt
FROM sch_sync.api_endpoints
WHERE endpoint_path LIKE '/mastertruck/%'
GROUP BY group_name, connection_id
ORDER BY connection_id;
```

---

## 5. Verifikasi Setelah Migrasi

```powershell
curl.exe -s -o NUL -w "active-inside: http=%{http_code} time=%{time_total}s\n" -H "X-Api-Key: KIM3-SECURE-TOKEN-2026-X998A7B6C" "http://94.237.69.119:8081/api/data/mastertruck/security/active-inside?q="
curl.exe -s -o NUL -w "memo-keluar: http=%{http_code} time=%{time_total}s\n" -H "X-Api-Key: KIM3-SECURE-TOKEN-2026-X998A7B6C" "http://94.237.69.119:8081/api/data/mastertruck/security/memo-keluar?q="
curl.exe -s -o NUL -w "gates: http=%{http_code} time=%{time_total}s\n" -H "X-Api-Key: KIM3-SECURE-TOKEN-2026-X998A7B6C" "http://94.237.69.119:8081/api/data/mastertruck/security/gates"
```

---

## 6. SQL Rollback (Jika Diperlukan)

```sql
-- Kembalikan 27 endpoint APK Mobile Security ke server 52 (bengkeldarkopos)
UPDATE sch_sync.api_endpoints
SET
    connection_id = '1789369839047',
    updated_at = NOW()
WHERE group_name = 'Prod - Web Fleet & Security'
  AND endpoint_path LIKE '/mastertruck/security/%';
```
