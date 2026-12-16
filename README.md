# Dokumentasi Data Warehouse dan Dashboard Predictive Maintenance (PdM)

**Anggota Kelompok**

- Arifah Zhafirah Wikananda     - 244107020188
- Athaulla Hafizh               - 244107020030
- Mokhammad Ilham Putra Wijaya  - 244107020139
- Nabhan Rizqi Julian Saputro   - 2341720255
- Nevita Ttriya Yuliana         - 244107020208

**Teknologi yang Digunakan**

- Database OLTP & DW: PostgreSQL
- ETL Tool: Pentaho Data Integration (Spoon)
- Business Intelligence Tool: Power BI

---

## Ketentuan Tugas dan Pemenuhannya

### Ketentuan

**Data Warehouse**

- Minimal 2 jenis fact table (transactional, periodic snapshot, accumulating snapshot).
- Minimal 1 kolom untuk setiap SCD Type 0, 1, dan 2.
- 1 orang hanya membuat 1 paket ETL. Utamakan paket ETL untuk fact table.

**Dashboard**

- 1 orang hanya membuat 1 visualisasi (sebisa mungkin 1 KPI/metric untuk 1 visualisasi).
- Usahakan 3 jenis visualisasi yang berbeda, dan tetap sesuaikan visualisasi yang dipilih dengan KPI/metric-nya.

### Pemenuhan pada proyek PdM

| Ketentuan                                    | Pemenuhan                                                                                                                                                                                                                                                                       | Status    |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| Minimal 2 jenis fact table                   | 2 jenis dipakai: **periodic snapshot** (`fact_telemetry_daily`) dan **transactional** (`fact_failure`, `fact_maintenance`, `fact_error`). Accumulating snapshot tidak dipakai, dan itu tidak melanggar karena syaratnya minimal 2 jenis.                    | Terpenuhi |
| SCD Type 0                                   | `dim_machine.machine_id`: business key mesin yang tidak pernah berubah                                                                                                                                                                                                        | Terpenuhi |
| SCD Type 1                                   | `dim_machine.age`: ditimpa dengan nilai terbaru karena riwayat usia tidak dianalisis                                                                                                                                                                                          | Terpenuhi |
| SCD Type 2                                   | `dim_machine.model`: perubahan model menutup versi lama (`expiry_date`, `is_current = 0`) dan membuat versi baru, sehingga kegagalan lama tetap terhubung ke model saat itu                                                                                               | Terpenuhi |
| 1 orang 1 paket ETL                          | 5 anggota, 5 paket (ETL-1 sampai ETL-5), satu paket per anggota                                                                                                                                                                                                                 | Terpenuhi |
| Utamakan ETL fact table                      | ETL-1 sampai ETL-4 membangun fact table (`fact_telemetry_daily`, `fact_failure`, `fact_maintenance`, `fact_error`). Hanya ETL-5 yang mengerjakan dimensi, dan paket ini wajib dijalankan paling awal.                                                                   | Terpenuhi |
| 1 orang 1 visualisasi, 1 KPI per visualisasi | 5 anggota, 5 KPI, 5 visualisasi utama; tiap anggota mengerjakan paket ETL pada tabel sumber visualisasinya                                                                                                                                                                      | Terpenuhi |
| 3 jenis visualisasi berbeda                  | **Line chart** (KPI 1 dan 2), **bar/column chart** (KPI 3 stacked column, KPI 4 bar horizontal), **donut chart** (KPI 5). Jenis dipilih sesuai sifat KPI: tren waktu pakai line, perbandingan kategori pakai column/bar, proporsi terhadap total pakai donut. | Terpenuhi |

Pemetaan anggota, paket ETL, dan visualisasi:

| Anggota | Paket ETL (target)               | Visualisasi                                 | Jenis          |
| ------: | -------------------------------- | ------------------------------------------- | -------------- |
|   Ilham | ETL-1 (`fact_telemetry_daily`) | Rata-rata vibrasi per bulan per model mesin | Line chart     |
|  Nevita | ETL-2 (`fact_failure`)         | Jumlah kegagalan per bulan                  | Line chart     |
|  Arifah | ETL-3 (`fact_maintenance`)     | Preventive vs corrective per komponen       | Stacked column |
|  Hafizh | ETL-4 (`fact_error`)           | Jumlah error per jenis error                | Bar chart      |
|  Julian | ETL-5 (semua dimensi)            | Proporsi kegagalan per komponen             | Donut chart    |

---

## Bagian A. Dokumentasi Data Warehouse

### A.1 Dataset sumber

| Sumber CSV            | Isi                                                         | Jumlah baris |
| --------------------- | ----------------------------------------------------------- | -----------: |
| `PdM_machines.csv`  | Data mesin: model dan usia                                  |          100 |
| `PdM_telemetry.csv` | Pembacaan sensor per jam: volt, rotate, pressure, vibration |      876.100 |
| `PdM_failures.csv`  | Kejadian kegagalan komponen                                 |          761 |
| `PdM_maint.csv`     | Perawatan / penggantian komponen                            |        3.286 |
| `PdM_errors.csv`    | Log error mesin                                             |        3.919 |

### A.2 Skema OLTP (`pdm_oltp`)

Bentuk 3NF, data level detail (belum diagregasi).

| Tabel                   | Jenis     | Kunci utama        | Keterangan                                                                            |
| ----------------------- | --------- | ------------------ | ------------------------------------------------------------------------------------- |
| `machine_models`      | Referensi | `model_id`       | model1 - model4                                                                       |
| `components`          | Referensi | `component_id`   | comp1 - comp4                                                                         |
| `error_types`         | Referensi | `error_id`       | error1 - error5                                                                       |
| `machines`            | Master    | `machine_id`     | FK ke `machine_models`; kolom `age`, `updated_at`                               |
| `telemetry_readings`  | Transaksi | `reading_id`     | 1 baris = 1 pembacaan sensor per jam; unik per (`machine_id`, `reading_datetime`) |
| `failures`            | Transaksi | `failure_id`     | 1 baris = 1 kegagalan komponen                                                        |
| `maintenance_records` | Transaksi | `maintenance_id` | 1 baris = 1 perawatan komponen                                                        |
| `error_logs`          | Transaksi | `error_event_id` | 1 baris = 1 log error                                                                 |

Relasi (kunci asing sesuai tabel dan ERD pada dokumen; garis relasi tidak diberi label agar diagram tidak penuh, sedangkan kolom kunci asing ditandai `FK` pada tiap entitas):

```mermaid
erDiagram
    machine_models ||--o{ machines : ""
    machines ||--o{ telemetry_readings : ""
    machines ||--o{ failures : ""
    machines ||--o{ maintenance_records : ""
    machines ||--o{ error_logs : ""
    failures }o--|| components : ""
    maintenance_records }o--|| components : ""
    error_logs }o--|| error_types : ""

    machine_models {
        varchar model_id PK
    }
    machines {
        int machine_id PK
        varchar model_id FK
        int age
        datetime updated_at
    }
    components {
        varchar component_id PK
        varchar component_name
    }
    error_types {
        varchar error_id PK
        varchar error_name
    }
    telemetry_readings {
        bigint reading_id PK
        int machine_id FK
        datetime reading_datetime
        decimal volt
        decimal rotate
        decimal pressure
        decimal vibration
    }
    failures {
        int failure_id PK
        int machine_id FK
        varchar component_id FK
        datetime failure_datetime
    }
    maintenance_records {
        int maintenance_id PK
        int machine_id FK
        varchar component_id FK
        datetime maintenance_datetime
    }
    error_logs {
        int error_event_id PK
        int machine_id FK
        varchar error_id FK
        datetime error_datetime
    }
```

**Keputusan desain OLTP**

- OLTP hanya menyimpan keadaan terkini mesin. Riwayat perubahan ditangani logika SCD di ETL.
- `machines.updated_at` mencatat waktu pembaruan terakhir data mesin di OLTP; pada implementasi Pentaho (ETL-5), perubahan `age` dan `model` dideteksi dengan membandingkan nilai terkini OLTP terhadap baris aktif (`is_current = 1`) di `dim_machine`.
- `maintenance_type` tidak disimpan di OLTP karena tidak ada di data sumber; kolom ini diturunkan oleh ETL-3.
- `date_key` dan `time_key` tidak ada di OLTP; keduanya dibentuk ETL dari kolom `*_datetime`.

### A.3 Penentuan KPI

KPI dirumuskan dari pertanyaan bisnis seputar perawatan mesin. Setiap KPI dipetakan ke **satu visualisasi**, dan setiap visualisasi memiliki **satu view SQL** di `dw_pdm_schema.sql`.

| No | Pertanyaan bisnis                                  | KPI / metric                                | Rumus                                                             | Dimensi                       | Fact                     | Visualisasi               |
| -: | -------------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------- | ----------------------------- | ------------------------ | ------------------------- |
|  1 | Apakah kondisi mesin memburuk dari waktu ke waktu? | Rata-rata vibrasi per bulan per model mesin | Σ(`avg_vibration` × `reading_count`) ÷ Σ`reading_count` | `dim_date`, `dim_machine` | `fact_telemetry_daily` | Line chart (multi-series) |
|  2 | Apakah kegagalan makin sering terjadi?             | Jumlah kegagalan per bulan                  | Σ`failure_count`                                               | `dim_date`                  | `fact_failure`         | Line chart                |
|  3 | Seberapa banyak perawatan yang bersifat korektif?  | Preventive vs corrective per komponen       | Σ`maintenance_count` per `maintenance_type`                  | `dim_component`             | `fact_maintenance`     | Stacked column chart      |
|  4 | Error jenis apa yang paling sering muncul?         | Jumlah error per jenis error                | Σ`error_count`                                                 | `dim_error`                 | `fact_error`           | Bar chart                 |
|  5 | Komponen mana yang paling sering gagal?            | Proporsi kegagalan per komponen             | Σ`failure_count` komponen ÷ Σ seluruh `failure_count`      | `dim_component`             | `fact_failure`         | Donut chart               |

**Angka acuan untuk memeriksa dashboard**

| KPI                    | Nilai acuan                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------- |
| Total kegagalan        | 761 (Januari 2015 tertinggi: 94; bulan lain sekitar 50-69)                         |
| Total maintenance      | 3.286 = 2.543 preventive + 743 corrective                                          |
| Error per jenis        | error1 = 1.010, error2 = 988, error3 = 838, error4 = 727, error5 = 356             |
| Kegagalan per komponen | comp2 = 259 (±34%), comp1 = 192 (±25%), comp4 = 179 (±24%), comp3 = 131 (±17%) |

### A.4 Skema data warehouse (star schema, `pdm_dw`)

| Tabel                    | Tipe                    | Grain                                                             | Relasi ke                                                      |
| ------------------------ | ----------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------- |
| `dim_date`             | Dimensi                 | 1 baris = 1 hari kalender (2014-06-01 s.d. 2016-01-01, 580 baris) | -                                                              |
| `dim_time`             | Dimensi                 | 1 baris = 1 jam (0-23)                                            | -                                                              |
| `dim_machine`          | Dimensi (SCD 0/1/2)     | 1 baris = 1 versi mesin                                           | -                                                              |
| `dim_component`        | Dimensi                 | 1 baris = 1 komponen                                              | -                                                              |
| `dim_error`            | Dimensi                 | 1 baris = 1 jenis error                                           | -                                                              |
| `fact_telemetry_daily` | Fact, periodic snapshot | 1 mesin × 1 hari (36.600 baris)                                  | `dim_date`, `dim_machine`                                  |
| `fact_failure`         | Fact, transactional     | 1 kejadian kegagalan                                              | `dim_date`, `dim_time`, `dim_machine`, `dim_component` |
| `fact_maintenance`     | Fact, transactional     | 1 perawatan komponen                                              | `dim_date`, `dim_time`, `dim_machine`, `dim_component` |
| `fact_error`           | Fact, transactional     | 1 log error                                                       | `dim_date`, `dim_time`, `dim_machine`, `dim_error`     |

Kolom tiap tabel (dibaca dari ERD star schema pada dokumen; pada `fact_telemetry_daily` ERD hanya menampilkan kolom `avg_*`, sedangkan kolom `min_*` dan `max_*` tersedia di DDL):

| Tabel                    | Kolom                                                                                                                                               |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dim_date`             | `date_key` (PK), `full_date`, `day_of_week`, `day_name`, `week_of_year`, `month`, `month_name`, `quarter`, `year`, `is_weekend` |
| `dim_time`             | `time_key` (PK), `hour`, `time_label`, `period_of_day`                                                                                      |
| `dim_machine`          | `machine_key` (PK), `machine_id`, `model`, `age`, `effective_date`, `expiry_date`, `is_current`                                       |
| `dim_component`        | `component_key` (PK), `component_id`, `component_name`                                                                                        |
| `dim_error`            | `error_type_key` (PK), `error_id`, `error_name`                                                                                               |
| `fact_telemetry_daily` | `date_key` (FK), `machine_key` (FK), `reading_count`, `avg_volt`, `avg_rotate`, `avg_pressure`, `avg_vibration`                       |
| `fact_failure`         | `failure_id` (PK), `date_key`, `time_key`, `machine_key`, `component_key`, `failure_count`                                              |
| `fact_maintenance`     | `maintenance_id` (PK), `date_key`, `time_key`, `machine_key`, `component_key`, `maintenance_count`, `maintenance_type`                |
| `fact_error`           | `error_event_id` (PK), `date_key`, `time_key`, `machine_key`, `error_type_key`, `error_count`                                           |

Diagram star schema digambar **satu bintang per fact table** (fact di tengah, dimensi di atas dan bawahnya). Dengan 4 fact table yang berbagi dimensi yang sama, satu diagram gabungan pasti memunculkan banyak garis bersilang, sedangkan per bintang tiap garis lurus dan tidak saling memotong. Dimensi yang dipakai bersama (*conformed dimension*) dirangkum pada matriks berikut:

| Dimensi           | `fact_telemetry_daily` | `fact_failure` | `fact_maintenance` | `fact_error` |
| ----------------- | :----------------------: | :--------------: | :------------------: | :------------: |
| `dim_date`      |            ✓            |        ✓        |          ✓          |       ✓       |
| `dim_time`      |                          |        ✓        |          ✓          |       ✓       |
| `dim_machine`   |            ✓            |        ✓        |          ✓          |       ✓       |
| `dim_component` |                          |        ✓        |          ✓          |                |
| `dim_error`     |                          |                  |                      |       ✓       |

**a. `fact_telemetry_daily` (periodic snapshot)**

```mermaid
erDiagram
    dim_date ||--o{ fact_telemetry_daily : ""
    fact_telemetry_daily }o--|| dim_machine : ""

    dim_date {
        int date_key PK
        date full_date
        int day_of_week
        string day_name
        int week_of_year
        int month
        string month_name
        int quarter
        int year
        bit is_weekend
    }
    dim_machine {
        int machine_key PK
        int machine_id
        string model
        int age
        date effective_date
        date expiry_date
        bit is_current
    }
    fact_telemetry_daily {
        int date_key PK, FK
        int machine_key PK, FK
        int reading_count
        decimal avg_volt
        decimal avg_rotate
        decimal avg_pressure
        decimal avg_vibration
    }
```

**b. `fact_failure` (transactional)**

```mermaid
erDiagram
    dim_date ||--o{ fact_failure : ""
    dim_time ||--o{ fact_failure : ""
    fact_failure }o--|| dim_machine : ""
    fact_failure }o--|| dim_component : ""

    dim_date {
        int date_key PK
        date full_date
        int day_of_week
        string day_name
        int week_of_year
        int month
        string month_name
        int quarter
        int year
        bit is_weekend
    }
    dim_time {
        int time_key PK
        int hour
        string time_label
        string period_of_day
    }
    dim_machine {
        int machine_key PK
        int machine_id
        string model
        int age
        date effective_date
        date expiry_date
        bit is_current
    }
    dim_component {
        int component_key PK
        string component_id
        string component_name
    }
    fact_failure {
        int failure_id PK
        int date_key FK
        int time_key FK
        int machine_key FK
        int component_key FK
        int failure_count
    }
```

**c. `fact_maintenance` (transactional)**

```mermaid
erDiagram
    dim_date ||--o{ fact_maintenance : ""
    dim_time ||--o{ fact_maintenance : ""
    fact_maintenance }o--|| dim_machine : ""
    fact_maintenance }o--|| dim_component : ""

    dim_date {
        int date_key PK
        date full_date
        int day_of_week
        string day_name
        int week_of_year
        int month
        string month_name
        int quarter
        int year
        bit is_weekend
    }
    dim_time {
        int time_key PK
        int hour
        string time_label
        string period_of_day
    }
    dim_machine {
        int machine_key PK
        int machine_id
        string model
        int age
        date effective_date
        date expiry_date
        bit is_current
    }
    dim_component {
        int component_key PK
        string component_id
        string component_name
    }
    fact_maintenance {
        int maintenance_id PK
        int date_key FK
        int time_key FK
        int machine_key FK
        int component_key FK
        int maintenance_count
        string maintenance_type
    }
```

**d. `fact_error` (transactional)**

```mermaid
erDiagram
    dim_date ||--o{ fact_error : ""
    dim_time ||--o{ fact_error : ""
    fact_error }o--|| dim_machine : ""
    fact_error }o--|| dim_error : ""

    dim_date {
        int date_key PK
        date full_date
        int day_of_week
        string day_name
        int week_of_year
        int month
        string month_name
        int quarter
        int year
        bit is_weekend
    }
    dim_time {
        int time_key PK
        int hour
        string time_label
        string period_of_day
    }
    dim_machine {
        int machine_key PK
        int machine_id
        string model
        int age
        date effective_date
        date expiry_date
        bit is_current
    }
    dim_error {
        int error_type_key PK
        string error_id
        string error_name
    }
    fact_error {
        int error_event_id PK
        int date_key FK
        int time_key FK
        int machine_key FK
        int error_type_key FK
        int error_count
    }
```

**Pemenuhan ketentuan tugas**

Jenis fact table (minimal 2 jenis):

| Jenis             | Tabel                                                  |
| ----------------- | ------------------------------------------------------ |
| Periodic snapshot | `fact_telemetry_daily`                               |
| Transactional     | `fact_failure`, `fact_maintenance`, `fact_error` |

Slowly Changing Dimension pada `dim_machine`:

| Kolom          | SCD    | Alasan                                                                                |
| -------------- | ------ | ------------------------------------------------------------------------------------- |
| `machine_id` | Type 0 | Business key mesin, tidak pernah berubah                                              |
| `age`        | Type 1 | Usia ditimpa nilai terbaru karena riwayat usia tidak dianalisis                       |
| `model`      | Type 2 | Jika model berubah (retrofit/ganti), kegagalan lama tetap terhubung ke model saat itu |

**Contoh SCD Type 0, 1, dan 2 pada `dim_machine`**

*SCD Type 0 (`machine_id`): tidak pernah berubah.* `machine_id` adalah business key yang hanya dipakai untuk mencocokkan baris OLTP dengan baris DW. Pada kedua pengujian di bawah, nilainya tidak berubah: mesin 1 tetap `machine_id = 1` pada versi lama (`machine_key = 1`) maupun versi baru (`machine_key = 101`), dan mesin 2 tetap `machine_id = 2`.

*SCD Type 1 (`age`): ditimpa nilai terbaru.* Usia mesin 2 diubah dari 7 menjadi 8 di OLTP. Setelah ETL-5 berjalan, baris yang sama di `dim_machine` ikut diperbarui, tidak ada baris baru (`machine_key` tetap 2), dan nilai lama (7) tidak disimpan.

```sql
-- di pdm_oltp (sumber): mengubah usia mesin 2
UPDATE machines SET age = 8 WHERE machine_id = 2;

-- di pdm_dw (ETL-5): usia ditimpa pada dim_machine
UPDATE dim_machine SET age = ? WHERE machine_id = ?;
```

|         | machine_key | machine_id | model  |         age | effective_date | expiry_date | is_current |
| ------- | ----------: | ---------: | ------ | ----------: | -------------- | ----------- | ---------: |
| Sebelum |           2 |          2 | model4 |           7 | 2014-06-01     | 9999-12-31  |          1 |
| Sesudah |           2 |          2 | model4 | **8** | 2014-06-01     | 9999-12-31  |          1 |

![Type 1 sebelum: age mesin 2 bernilai 7](images/scd/scd_type1_sebelum.jpeg)

*Gambar: `dim_machine` untuk `machine_id = 2` sebelum perubahan (`age = 7`).*

![Type 1 sesudah: age mesin 2 menjadi 8](images/scd/scd_type1_sesudah.jpeg)

*Gambar: `dim_machine` untuk `machine_id = 2` setelah ETL-5 dijalankan (`age = 8`, `machine_key` tetap 2).*

*SCD Type 2 (`model`): riwayat disimpan sebagai versi baru.* Model mesin 1 berubah dari `model3` menjadi `model4`. Versi lama ditutup, lalu dibuat versi baru dengan `machine_key` baru (101).

```sql
-- langkah 1: tutup versi lama yang modelnya berubah
UPDATE dim_machine
   SET expiry_date = CURRENT_DATE - 1, is_current = 0
 WHERE machine_id = ? AND is_current = 1;

-- langkah 2: sisipkan versi baru (effective_date = CURRENT_DATE,
--            expiry_date = 9999-12-31, is_current = 1)
```

|   machine_key | machine_id | model            | age | effective_date       | expiry_date          |  is_current |
| ------------: | ---------: | ---------------- | --: | -------------------- | -------------------- | ----------: |
|             1 |          1 | model3           |  18 | 2014-06-01           | **2026-12-07** | **0** |
| **101** |          1 | **model4** |  18 | **2026-12-08** | 9999-12-31           | **1** |

![Hasil SCD Type 2 pada machine_id = 1](images/scd/scd_type2_mesin1.jpeg)

*Gambar: `dim_machine` setelah ETL-5 dijalankan; `machine_id = 1` kini punya dua versi (`machine_key` 1 dan 101).*

Dampaknya ke fact table: lookup `machine_key` memakai rentang `effective_date` sampai `expiry_date` pada tanggal kejadian, sehingga kejadian lama tetap terhubung ke model saat itu.

| Kejadian                                 | Tanggal            | machine_key | Model yang terbaca di dashboard |
| ---------------------------------------- | ------------------ | ----------: | ------------------------------- |
| Kegagalan mesin 1 yang sudah ada (id 25) | 2015-01-05         |           1 | model3                          |
| Kegagalan baru mesin 1 (contoh)          | setelah 2026-12-08 |         101 | model4                          |

Karena seluruh data sumber berakhir pada 2016-01-01, versi `machine_key = 101` belum memiliki baris fact, dan semua kejadian lama tetap terhubung ke `machine_key = 1`. Hasil KPI 1 (rata-rata vibrasi per model) tidak menggeser riwayat mesin 1 ke `model4`.

Jika `model` dan `age` berubah bersamaan, `age` (Type 1) ditimpa pada semua versi mesin, termasuk versi lama yang baru ditutup, sedangkan `model` (Type 2) membuat versi baru, sesuai logika `Filter rows 2` pada A.5.5.

### A.5 Paket ETL (Pentaho Data Integration)

Setiap anggota membuat 1 paket ETL menggunakan **Pentaho Data Integration (Spoon)** yang disimpan pada direktori `etl_pentaho/` (`etl_1` s.d. `etl_5`) dengan prioritas pada fact table. **ETL-5 (dimensi) wajib dijalankan paling awal** sebelum paket ETL fact table dijalankan.

| Paket | Anggota | File Pentaho (`etl_pentaho/`)                                                                                                                          | Sumber → Target                                                               | Transformasi utama                                                                                                                                                                                                                                           | Dependensi                                    |
| ----- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| ETL-1 | Ilham   | `etl_1/etl1_fact_telemetry_daily.ktr`                                                                                                                  | `pdm_oltp.telemetry_readings` → `pdm_dw.fact_telemetry_daily`             | Agregasi 876.100 baris sensor per jam menjadi 36.600 baris per mesin per hari (`reading_count`, `avg/min/max`); lookup `date_key` dan `machine_key` (rentang SCD); filter validasi; `Insert / update`                                              | Dimensi (ETL-5)                               |
| ETL-2 | Nevita  | `etl_2/JOB_ETL_PdM_Failure.kjb`, `TR_fact_failure.ktr` (+ 4 `.ktr` dimensi pendukung)                                                              | `PdM_failures.csv` → `fact_failure` (+ output CSV)                        | Pecah `datetime` menjadi `date_key` dan `time_key`; *stream lookup* `component_key` dan `machine_key`; filter validasi; urutkan waktu dan bangkitkan `failure_id`                                                                              | Dimensi (ETL-5 / `.ktr` pendukung pada job) |
| ETL-3 | Arifah  | `etl_3/tr_fact_maintenance.ktr`                                                                                                                        | `pdm_oltp.maintenance_records` & `failures` → `pdm_dw.fact_maintenance` | Ekstrak `date_key` dan `time_key`; *stream lookup* ke data `failures` dan `Value mapper` untuk menentukan `maintenance_type` (`Corrective` vs `Preventive`); lookup `component_key` dan `machine_key` (rentang SCD); `Insert / update` | Dimensi (ETL-5)                               |
| ETL-4 | Hafizh  | `etl_4/etl4_job.kjb`, `etl4_fact_error.ktr`                                                                                                          | `PdM_errors.csv` → `fact_error`                                           | Pecah `datetime` menjadi `date_key` dan `time_key` serta set `error_count = 1`; *stream lookup* `machine_key` dan `error_type_key` dari tabel dimensi; `Table output`                                                                        | Dimensi (ETL-5)                               |
| ETL-5 | Julian  | `etl_5/jb_etl5_load_dimensions.kjb` (`tr_dim_date.ktr`, `tr_dim_time.ktr`, `tr_dim_component.ktr`, `tr_dim_error.ktr`, `tr_dim_machine.ktr`) | `pdm_oltp` & generator → `pdm_dw` (5 tabel dimensi)                       | Bangkitkan `dim_date` (580 hari) dan `dim_time` (24 jam); muat `dim_component` dan `dim_error`; kelola logika SCD Type 0/1/2 pada `dim_machine`                                                                                                    | Dijalankan paling awal                        |

#### A.5.1 ETL-1: `fact_telemetry_daily` (`etl_pentaho/etl_1/`)

- **Penanggung jawab**: Mokhammad Ilham Putra Wijaya
- **File transformasi**: `etl_pentaho/etl_1/etl1_fact_telemetry_daily.ktr`
- **Koneksi database**: `pdm_oltp` (PostgreSQL sumber) → `pdm_dw` (PostgreSQL target)

| Urutan | Nama Step                                          | Tipe Step       | Fungsi                                                                                                                                                                                                                                                                             |
| -----: | -------------------------------------------------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|      1 | `Source - Agregasi telemetry per mesin per hari` | Table input     | Mengagregasi 876.100 baris `telemetry_readings` per `machine_id` dan tanggal (`CAST(reading_datetime AS DATE)`) menjadi 36.600 baris harian beserta `reading_count` dan `avg/min/max` untuk `volt`, `rotate`, `pressure`, dan `vibration` (dibulatkan 4 desimal) |
|      2 | `Lookup dim_date`                                | Database lookup | Mencocokkan `reading_date = full_date` pada `dim_date` untuk memperoleh `date_key`                                                                                                                                                                                           |
|      3 | `Lookup dim_machine`                             | Database lookup | Mencocokkan `machine_id` dengan masa berlaku versi mesin (`effective_date <= reading_date` dan `expiry_date >= reading_date`) pada `dim_machine` untuk memperoleh `machine_key`                                                                                          |
|      4 | `Lookup berhasil?`                               | Filter rows     | Memvalidasi `date_key IS NOT NULL AND machine_key IS NOT NULL`; baris valid diteruskan ke target, sedangkan baris gagal dikirim ke `Reject - tulis ke log` (*Write to log*)                                                                                                  |
|      5 | `Load fact_telemetry_daily`                      | Insert / update | Memuat 36.600 baris ke `fact_telemetry_daily` berdasarkan kunci komposit (`date_key`, `machine_key`)                                                                                                                                                                         |

![Alur transformasi ETL-1 fact_telemetry_daily](images/etl/1/image.png)

*Gambar: Alur transformasi `etl1_fact_telemetry_daily.ktr` di Pentaho Spoon.*

![Preview data hasil agregasi dan lookup ETL-1](<images/etl/1/image%20copy.png>)

*Gambar: Preview data hasil agregasi harian sensor beserta `date_key` dan `machine_key` pada ETL-1.*

![Log eksekusi transformasi ETL-1](<images/etl/1/image%20copy%202.png>)

*Gambar: Log eksekusi `etl1_fact_telemetry_daily.ktr` (36.600 baris berhasil diproses dan dimuat tanpa error).*

#### A.5.2 ETL-2: `fact_failure` (`etl_pentaho/etl_2/`)

- **Penanggung jawab**: Nevita Ttriya Yuliana
- **File utama**: `etl_pentaho/etl_2/TR_fact_failure.ktr` dan job orkestrasi `etl_pentaho/etl_2/JOB_ETL_PdM_Failure.kjb`
- **File pendukung pada job**: `TR_dim_date.ktr`, `TR_dim_time.ktr`, `TR_dim_machine.ktr`, `TR_dim_component.ktr`, serta arsip CSV pada `etl_pentaho/etl_2/output/` (`dim_component.csv`, `dim_machine.csv`, `fact_failure.csv`)
- **Sumber & koneksi**: File CSV sumber (`${INPUT_DIR}/PdM_failures.csv` dan `PdM_machines.csv`) → PostgreSQL (`conn_dw_pdm`) dan file CSV output

**Alur `TR_fact_failure.ktr`:**

| Urutan | Nama Step                                                                              | Tipe Step                              | Fungsi                                                                                                                                             |
| -----: | -------------------------------------------------------------------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
|      1 | `Baca PdM_failures.csv`                                                              | CSV file input                         | Membaca 761 baris kejadian kegagalan (`datetime`, `machineID`, `failure`)                                                                    |
|      2 | `Pecah datetime`                                                                     | Modified JavaScript value              | Mengurai `datetime` menjadi `date_key` (`YYYYMMDD`), `time_key` (jam `0-23`), `failure_datetime`, dan menetapkan `failure_count = 1` |
|      3 | `Lookup component_key`                                                               | Stream lookup                          | Mencocokkan kode komponen (`failure = component_id`) terhadap stream `Baca dim_component.csv`                                                  |
|      4 | `Lookup machine_key`                                                                 | Stream lookup                          | Mencocokkan `machineID = machine_id` terhadap stream `Baca dim_machine.csv`                                                                    |
|      5 | `Filter lookup valid`                                                                | Filter rows                            | Menyaring baris yang memiliki hasil lookup valid (baris gagal dialihkan ke dummy `Baris ditolak`)                                                |
|      6 | `Urutkan berdasarkan waktu` → `Buat failure_id` → `Urutkan kolom fact_failure` | Sort rows, Add sequence, Select values | Mengurutkan kejadian secara kronologis, membangkitkan `failure_id`, dan menata urutan kolom target                                               |
|      7 | `Table output` & `Tulis fact_failure.csv`                                          | Table output, Text file output         | Memuat 761 baris ke tabel `fact_failure` di PostgreSQL sekaligus menyimpan `output/fact_failure.csv`                                           |

![Job orkestrasi JOB_ETL_PdM_Failure pada ETL-2](images/etl/2/job.png)

*Gambar: Job `JOB_ETL_PdM_Failure.kjb` yang mengorkestrasi transformasi pendukung dimensi dan `TR_fact_failure`.*

![Transformasi utama TR_fact_failure pada ETL-2](images/etl/2/tr_fact_failure.png)

*Gambar: Transformasi utama `TR_fact_failure.ktr` untuk memuat 761 baris ke `fact_failure`.*

**Transformasi pendukung pada `JOB_ETL_PdM_Failure.kjb`:**

- `TR_dim_date.ktr`: membangkitkan 580 baris tanggal (`2014-06-01` s.d. `2016-01-01`) menggunakan *Row generator*, *Add sequence*, dan *Modified JavaScript value* ke tabel `dim_date`.
- `TR_dim_time.ktr`: membangkitkan 24 baris jam (`0-23`) beserta `time_label` dan `period_of_day` (`Dini hari`, `Pagi`, `Siang`, `Malam`) ke tabel `dim_time`.
- `TR_dim_machine.ktr`: membaca `PdM_machines.csv` (100 mesin), menambahkan `machine_key` serta atribut SCD awal (`effective_date = 2014-06-01`, `expiry_date = 9999-12-31`, `is_current = 1`), lalu menulis ke `dim_machine` dan `output/dim_machine.csv`.
- `TR_dim_component.ktr`: membentuk 4 baris komponen (`comp1`-`comp4`) melalui *Data grid* lalu menulis ke `dim_component` dan `output/dim_component.csv`.

![Transformasi pendukung TR_dim_date pada ETL-2](images/etl/2/tr_dim_date.png)

*Gambar: Transformasi pendukung `TR_dim_date.ktr` (580 hari) pada paket ETL-2.*

![Transformasi pendukung TR_dim_time pada ETL-2](images/etl/2/tr_dim_time.png)

*Gambar: Transformasi pendukung `TR_dim_time.ktr` (24 jam) pada paket ETL-2.*

![Transformasi pendukung TR_dim_machine pada ETL-2](images/etl/2/tr_dim_machine.png)

*Gambar: Transformasi pendukung `TR_dim_machine.ktr` (100 mesin) pada paket ETL-2.*

![Transformasi pendukung TR_dim_component pada ETL-2](images/etl/2/tr_dim_component.png)

*Gambar: Transformasi pendukung `TR_dim_component.ktr` (4 komponen) pada paket ETL-2.*

#### A.5.3 ETL-3: `fact_maintenance` (`etl_pentaho/etl_3/`)

- **Penanggung jawab**: Arifah Zhafirah Wikananda
- **File transformasi**: `etl_pentaho/etl_3/tr_fact_maintenance.ktr`
- **Koneksi database**: `conn_pdm_oltp` (`pdm_oltp` PostgreSQL) → `conn_pdm_dw` (`pdm_dw` PostgreSQL)

| Urutan | Nama Step                                                                                            | Tipe Step                      | Fungsi                                                                                                                                                         |
| -----: | ---------------------------------------------------------------------------------------------------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|      1 | `Table input (maintenance_records)`                                                                | Table input                    | Mengambil 3.286 baris perawatan (`maintenance_id`, `machine_id`, `component_id`, `maintenance_datetime`, dan `maint_date`) dari `pdm_oltp`         |
|      2 | `Calculator (date & time)` → `Select values (date_key str)` → `Select values (date_key int)` | Calculator, Select values      | Mengekstrak jam sebagai `time_key` (`HOUR_OF_DAY`) dan mengonversi `maint_date` menjadi integer `date_key` (`YYYYMMDD`)                              |
|      3 | `Add constants (maintenance_count)`                                                                | Add constants                  | Menambahkan kolom konstanta `maintenance_count = 1`                                                                                                          |
|      4 | `Table input (failures)` → `Stream lookup (cek failure)`                                        | Table input, Stream lookup     | Mencocokkan (`machine_id`, `component_id`, `maint_date = failure_date`) terhadap daftar kejadian kegagalan (`is_failure = 1`) di `pdm_oltp.failures` |
|      5 | `Value mapper (maintenance_type)`                                                                  | Value mapper                   | Menurunkan `maintenance_type`: jika `is_failure = 1` dipetakan menjadi `Corrective` (743 baris), selain itu default `Preventive` (2.543 baris)         |
|      6 | `Database lookup (dim_component)`                                                                  | Database lookup                | Mengambil `component_key` dari `dim_component` berdasarkan `component_id`                                                                                |
|      7 | `Database lookup (dim_machine SCD)`                                                                | Database lookup                | Mengambil `machine_key` dari `dim_machine` sesuai versi mesin pada tanggal perawatan (`effective_date <= maint_date` dan `expiry_date >= maint_date`)  |
|      8 | `Select values (kolom target)` → `Insert / update (fact_maintenance)`                           | Select values, Insert / update | Menata kolom target dan memuat 3.286 baris ke `fact_maintenance` berdasarkan kunci `maintenance_id`                                                        |

![Alur transformasi dan step metrics ETL-3 fact_maintenance](images/etl/3/tr_fact_maintenance.png)

*Gambar: Alur transformasi `tr_fact_maintenance.ktr` beserta Step Metrics (3.286 baris selesai dimuat ke `fact_maintenance`).*

#### A.5.4 ETL-4: `fact_error` (`etl_pentaho/etl_4/`)

- **Penanggung jawab**: Athaulla Hafizh
- **File transformasi & job**: `etl_pentaho/etl_4/etl4_fact_error.ktr` dan `etl_pentaho/etl_4/etl4_job.kjb` (`START` → `Load fact_error` → `Sukses`)
- **Sumber & koneksi**: File CSV `${SRC_DIR}/PdM_errors.csv` → database `pdm_dw` (pada file `.ktr` ini koneksi target dinamai `pdm_dw_mysql`)

| Urutan | Nama Step                                       | Tipe Step                  | Fungsi                                                                                                              |
| -----: | ----------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------- |
|      1 | `Baca PdM_errors.csv`                         | CSV file input             | Membaca 3.919 baris log error (`datetime`, `machineID`, `errorID`)                                            |
|      2 | `Derive date_key dan time_key`                | Modified JavaScript value  | Menghitung `date_key` (`YYYYMMDD`), `time_key` (jam `0-23`), dan menetapkan `error_count = 1`             |
|      3 | `Baca dim_machine` → `Lookup machine_key`  | Table input, Stream lookup | Membaca pasangan (`machine_id`, `machine_key`) dari `dim_machine` lalu mencocokkan `machineID = machine_id` |
|      4 | `Baca dim_error` → `Lookup error_type_key` | Table input, Stream lookup | Membaca pasangan (`error_id`, `error_type_key`) dari `dim_error` lalu mencocokkan `errorID = error_id`      |
|      5 | `Tulis fact_error`                            | Table output               | Memuat 3.919 baris hasil transformasi ke tabel `fact_error`                                                       |

![Alur transformasi dan log eksekusi ETL-4 fact_error](images/etl/4/transform_fact_error.png)

*Gambar: Alur transformasi `etl4_fact_error.ktr` beserta log eksekusi (3.919 baris dimuat ke `fact_error`).*

#### A.5.5 ETL-5: Semua Dimensi (`etl_pentaho/etl_5/`)

- **Penanggung jawab**: Nabhan Rizqi Julian Saputro
- **File job orkestrasi**: `etl_pentaho/etl_5/jb_etl5_load_dimensions.kjb`
- **File transformasi**: `tr_dim_date.ktr`, `tr_dim_time.ktr`, `tr_dim_component.ktr`, `tr_dim_error.ktr`, `tr_dim_machine.ktr`
- **Koneksi database**: `conn_pdm_oltp` (`pdm_oltp` PostgreSQL) → `conn_pdm_dw` (`pdm_dw` PostgreSQL)

Job `jb_etl5_load_dimensions.kjb` mengeksekusi lima transformasi dimensi secara berurutan dari `Start` hingga `Success`:

| Urutan Job | Entry pada Job       | File Transformasi        | Target            | Ringkasan Proses                                                                                                                                                                                                                                               |
| ---------: | -------------------- | ------------------------ | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|          1 | `Transformation`   | `tr_dim_date.ktr`      | `dim_date`      | Membangkitkan 580 hari (`2014-06-01` s.d. `2016-01-01`) via *Generate rows*, *Add sequence*, *Calculator*, dan 4 *Value mapper* (`day_of_week`, `day_name`, `is_weekend`, `month_name`), lalu `Insert / update` berdasarkan `date_key` |
|          2 | `Transformation 2` | `tr_dim_time.ktr`      | `dim_time`      | Menjalankan query `generate_series(0, 23)` pada *Table input* untuk membentuk 24 jam (`time_key`, `hour`, `time_label`, `period_of_day`), lalu `Insert / update` berdasarkan `time_key`                                                        |
|          3 | `Transformation 3` | `tr_dim_component.ktr` | `dim_component` | Mengambil `component_id` dan `component_name` dari `pdm_oltp.components` (4 baris), lalu `Insert / update` ke `dim_component`                                                                                                                        |
|          4 | `Transformation 4` | `tr_dim_error.ktr`     | `dim_error`     | Mengambil `error_id` dan `error_name` dari `pdm_oltp.error_types` (5 baris), lalu `Insert / update` ke `dim_error`                                                                                                                                   |
|          5 | `Transformation 5` | `tr_dim_machine.ktr`   | `dim_machine`   | Memuat dan memperbarui dimensi mesin dengan logika gabungan **SCD Type 0, Type 1, dan Type 2**                                                                                                                                                           |

![Alur job jb_etl5_load_dimensions pada ETL-5](images/etl/5/load_dimension.png)

*Gambar: Alur eksekusi berurutan kelima transformasi dimensi pada `jb_etl5_load_dimensions.kjb`.*

**1. Transformasi `tr_dim_date.ktr` (`dim_date`)**

![Alur transformasi tr_dim_date pada ETL-5](images/etl/5/transform_dim_date_input.png)

*Gambar: Rangkaian step pembangkitan kalender pada `tr_dim_date.ktr`.*

![Preview output dim_date pada ETL-5](images/etl/5/transform_dim_date_output.png)

*Gambar: Preview hasil pembangkitan atribut tanggal pada `tr_dim_date.ktr`.*

**2. Transformasi `tr_dim_time.ktr` (`dim_time`)**

![Alur transformasi dan query SQL tr_dim_time pada ETL-5](images/etl/5/transform_dim_time_input.png)

*Gambar: Alur transformasi dan query `generate_series(0, 23)` pada `tr_dim_time.ktr`.*

![Preview output dim_time pada ETL-5](images/etl/5/transform_dim_time_output.png)

*Gambar: Preview 24 jam beserta klasifikasi `period_of_day` pada `tr_dim_time.ktr`.*

**3. Transformasi `tr_dim_component.ktr` (`dim_component`)**

![Alur transformasi dan query SQL tr_dim_component pada ETL-5](images/etl/5/transform_dim_component_input.png)

*Gambar: Alur pembacaan tabel `components` dari OLTP dan `Insert / update` pada `tr_dim_component.ktr`.*

![Preview output dim_component pada ETL-5](images/etl/5/transform_dim_component_output.png)

*Gambar: Preview data `comp1` sampai `comp4` pada `tr_dim_component.ktr`.*

**4. Transformasi `tr_dim_error.ktr` (`dim_error`)**

![Alur transformasi dan query SQL tr_dim_error pada ETL-5](images/etl/5/transform_dim_error_input.png)

*Gambar: Alur pembacaan tabel `error_types` dari OLTP dan `Insert / update` pada `tr_dim_error.ktr`.*

![Preview output dim_error pada ETL-5](images/etl/5/transform_dim_error_output.png)

*Gambar: Preview data `error1` sampai `error5` pada `tr_dim_error.ktr`.*

**5. Transformasi `tr_dim_machine.ktr` (`dim_machine` — SCD Type 0, 1, dan 2)**

Alur pencabangan SCD pada `tr_dim_machine.ktr`:

- `Table input` membaca `machine_id` (SCD Type 0), `model_id`, dan `age` dari `pdm_oltp.machines`, diikuti `Add constants` (`const_current = 1`, `const_init_date = 2014-06-01`, `const_expiry = 9999-12-31`).
- `Database lookup` mencari versi mesin yang sedang aktif (`is_current = 1`) di `pdm_dw.dim_machine` untuk mendapatkan `dw_machine_key`, `dw_model`, dan `dw_age`.
- `Filter rows` (`dw_machine_key IS NULL`): jika mesin belum terdaftar di DW, baris baru langsung dimasukkan melalui `Table output`.
- `Filter rows 2` (`model_id <> dw_model` — **SCD Type 2 + Type 1**): jika model berubah, step SQL memperbarui `age` pada `machine_id` tersebut, menutup versi aktif sebelumnya (`expiry_date = CURRENT_DATE - 1`, `is_current = 0`), dan menyisipkan baris versi baru (`effective_date = CURRENT_DATE`, `expiry_date = 9999-12-31`, `is_current = 1`).
- `Filter rows 3` (`age <> dw_age` — **SCD Type 1**): jika model tidak berubah tetapi `age` berubah, `Execute SQL script 2` menimpa kolom `age` (`UPDATE dim_machine SET age = ? WHERE machine_id = ?`).

![Alur transformasi SCD tr_dim_machine pada ETL-5](images/etl/5/transform_dim_machine_input.png)

*Gambar: Alur deteksi dan pembaruan SCD Type 0/1/2 beserta query sumber pada `tr_dim_machine.ktr`.*

![Preview hasil lookup SCD tr_dim_machine pada ETL-5](images/etl/5/transform_dim_machine_output.png)

*Gambar: Preview hasil lookup dan atribut SCD pada `tr_dim_machine.ktr` (terlihat contoh histori versi baru `dw_machine_key = 101` pada `machine_id = 1`).*

#### A.5.6 Validasi hasil ETL

| Tabel                                | Nilai yang diharapkan                       |
| ------------------------------------ | ------------------------------------------- |
| `dim_machine` (`is_current = 1`) | 100                                         |
| `fact_failure`                     | 761                                         |
| `fact_maintenance`                 | 3.286 (743 Corrective + 2.543 Preventive)   |
| `fact_error`                       | 3.919                                       |
| `fact_telemetry_daily`             | 36.600 baris; Σ`reading_count` = 876.100 |

### A.6 Dashboard dan pembagian tugas

Setiap anggota membuat 1 visualisasi (1 KPI per visualisasi) dan mengerjakan paket ETL pada tabel yang menjadi sumber visualisasinya.

| Anggota | Paket ETL | KPI / metric                                | Visualisasi                           | Sumber tabel                                              |
| ------: | --------- | ------------------------------------------- | ------------------------------------- | --------------------------------------------------------- |
|   Ilham | ETL-1     | Rata-rata vibrasi per bulan per model mesin | Line chart (multi-series)             | `fact_telemetry_daily` + `dim_machine` + `dim_date` |
|  Nevita | ETL-2     | Jumlah kegagalan per bulan                  | Line chart                            | `fact_failure` + `dim_date`                           |
|  Arifah | ETL-3     | Preventive vs corrective per komponen       | Stacked column chart                  | `fact_maintenance` + `dim_component`                  |
|  Hafizh | ETL-4     | Jumlah error per jenis error                | Bar chart (horizontal, urut terbesar) | `fact_error` + `dim_error`                            |
|  Julian | ETL-5     | Proporsi kegagalan per komponen             | Donut chart                           | `fact_failure` + `dim_component`                      |

---

## Bagian B. Dashboard Power BI (`full_CM.pbix`)

### B.1 Model data

Diagram model memuat **10 tabel**:

| Jenis     | Tabel                                                                            |
| --------- | -------------------------------------------------------------------------------- |
| Dimensi   | `dim_component`, `dim_date`, `dim_error`, `dim_machine`, `dim_time`    |
| Fact      | `fact_telemetry_daily`, `fact_failure`, `fact_maintenance`, `fact_error` |
| Pendukung | `etl_log`                                                                      |

Measure yang dipakai oleh visual:

| Measure                      | Tabel                    | Dipakai di halaman |
| ---------------------------- | ------------------------ | ------------------ |
| `Avg Vibration Weighted`   | `fact_telemetry_daily` | 1                  |
| `Total Maintenance`        | `fact_maintenance`     | 3                  |
| `Jumlah Error`             | `fact_error`           | 4                  |
| `Failure Contribution (%)` | `fact_failure`         | 5                  |

### B.2 Halaman 1: Rata-rata vibrasi per bulan per model mesin

KPI 1. Subjudul: "Monitoring kondisi mesin • Analisis tren vibrasi berdasarkan model mesin".

![Dashboard halaman 1: rata-rata vibrasi per bulan per model mesin](images/diagram/1_Rata-rata_vibrasi_per_bulan.png)

*Gambar: Dashboard halaman 1: rata-rata vibrasi per bulan per model mesin.*

| Elemen         | Jenis            | Field                                                                                                   |
| -------------- | ---------------- | ------------------------------------------------------------------------------------------------------- |
| Grafik utama   | Line chart       | Sumbu X `dim_date[Year Month]`; seri `dim_machine[model]`; nilai measure `Avg Vibration Weighted` |
| Matriks detail | Pivot table      | Baris `dim_date[Year Month]`; kolom `dim_machine[model]`; nilai `Avg Vibration Weighted`          |
| Kartu          | Card (per model) | `Avg Vibration Weighted` dipecah per `dim_machine[model]`                                           |
| Slicer         | 4 buah           | `dim_date[year]`, `dim_date[quarter]`, `dim_machine[model]`, `dim_machine[age]`                 |

### B.3 Halaman 2: Jumlah kegagalan per bulan

KPI 2. Subjudul: "Monitoring kegagalan mesin • Tren jumlah kegagalan setiap bulan".

![Dashboard halaman 2: jumlah kegagalan per bulan](images/diagram/2_Jumlah_kegagalan_per_bulan.png)

*Gambar: Dashboard halaman 2: jumlah kegagalan per bulan.*

| Elemen       | Jenis      | Field                                                                                                                                  |
| ------------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Grafik utama | Line chart | Sumbu X = level **Month** dari hierarki tanggal otomatis pada `dim_date[full_date]`; nilai Sum `fact_failure[failure_count]` |
| Kartu        | Card       | Sum `fact_failure[failure_count]` (total kegagalan)                                                                                  |
| Slicer       | 4 buah     | `dim_date[year]`, `dim_date[quarter]`, `dim_machine[model]`, `dim_component[component_name]`                                   |

### B.4 Halaman 3: Preventive vs corrective per komponen

KPI 3. Subjudul: "Analisis maintenance • Perbandingan preventive dan corrective per komponen".

![Dashboard halaman 3: preventive vs corrective per komponen](images/diagram/3_Preventive_vs_corrective_per_komponen.png)

*Gambar: Dashboard halaman 3: preventive vs corrective per komponen.*

| Elemen       | Jenis                | Field                                                                                                                                                   |
| ------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Grafik utama | Stacked column chart | Sumbu X `dim_component[component_name]`; seri `fact_maintenance[maintenance_type]`; nilai measure `Total Maintenance`; urut menurun menurut nilai |
| Kartu        | Card                 | `Total Maintenance`                                                                                                                                   |
| Slicer       | 4 buah               | `dim_date[year]`, `dim_date[month_name]`, `dim_machine[model]`, `fact_maintenance[maintenance_type]`                                            |

### B.5 Halaman 4: Jumlah error per jenis error

KPI 4. Subjudul: "Analisis error mesin • Distribusi jumlah error berdasarkan jenisnya".

![Dashboard halaman 4: jumlah error per jenis error](images/diagram/4_Jumlah_error_per_jenis_error.png)

*Gambar: Dashboard halaman 4: jumlah error per jenis error.*

| Elemen       | Jenis                            | Field                                                                                   |
| ------------ | -------------------------------- | --------------------------------------------------------------------------------------- |
| Grafik utama | Clustered bar chart (horizontal) | Kategori `dim_error[error_name]`; nilai measure `Jumlah Error`; urut menurun        |
| Kartu        | Card                             | `Jumlah Error`                                                                        |
| Slicer       | 4 buah                           | `dim_date[year]`, `dim_date[quarter]`, `dim_machine[model]`, `dim_machine[age]` |

### B.6 Halaman 5: Proporsi kegagalan per komponen

KPI 5. Subjudul: "Analisis komponen • Kontribusi setiap komponen terhadap total kegagalan".

![Dashboard halaman 5: proporsi kegagalan per komponen](images/diagram/5_Proporsi_kegagalan_per_komponen.png)

*Gambar: Dashboard halaman 5: proporsi kegagalan per komponen.*

| Elemen                      | Jenis       | Field                                                                                             |
| --------------------------- | ----------- | ------------------------------------------------------------------------------------------------- |
| Grafik utama                | Donut chart | Kategori `dim_component[component_id]`; nilai Sum `fact_failure[failure_count]`; urut menurun |
| Kartu total                 | Card        | Sum `fact_failure[failure_count]`                                                               |
| Kartu per komponen (kiri)   | Card        | Sum `fact_failure[failure_count]` per `dim_component[component_id]`                           |
| Kartu per komponen (tengah) | Card        | Measure `Failure Contribution (%)` per `dim_component[component_id]`                          |
| Tabel rincian               | Table       | `dim_component[component_name]`, `Failure Contribution (%)`, Sum `failure_count`            |
| Slicer                      | 2 buah      | `dim_date[month_name]`, `dim_date[year]`                                                      |

### B.7 Ringkasan visual per halaman

| Halaman | Judul                                       | Visual utama          | Measure / agregasi                                  | Slicer                                    |
| ------: | ------------------------------------------- | --------------------- | --------------------------------------------------- | ----------------------------------------- |
|       1 | Rata-rata vibrasi per bulan per model mesin | Line chart + matriks  | `Avg Vibration Weighted`                          | year, quarter, model, age                 |
|       2 | Jumlah kegagalan per bulan                  | Line chart            | Sum `failure_count`                               | year, quarter, model, component_name      |
|       3 | Preventive vs corrective per komponen       | Stacked column        | `Total Maintenance`                               | year, month_name, model, maintenance_type |
|       4 | Jumlah error per jenis error                | Clustered bar         | `Jumlah Error`                                    | year, quarter, model, age                 |
|       5 | Proporsi kegagalan per komponen             | Donut + tabel + kartu | Sum `failure_count`, `Failure Contribution (%)` | month_name, year                          |

---
