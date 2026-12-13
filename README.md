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
| Julian  | ETL-5 (semua dimensi)            | Proporsi kegagalan per komponen             | Donut chart    |

Catatan pada file `.pbix`: tiap halaman punya satu visual utama untuk KPI-nya, tetapi halaman 1 juga memuat matriks detail, dan halaman 5 memuat kartu serta tabel rincian di samping donat. Elemen tambahan ini pelengkap pembacaan KPI yang sama (bukan KPI baru), jadi aturan 1 KPI per visualisasi tetap terjaga. Jika dosen menghitung ketat "1 orang 1 visual", matriks (halaman 1) serta tabel dan kartu (halaman 5) adalah elemen yang bisa dihapus tanpa mengubah KPI.

---

## Bagian A. Dokumentasi Data Warehouse

### A.1 Gambaran umum

Dokumen merangkum perancangan data warehouse untuk dataset Predictive Maintenance: skema OLTP, penentuan KPI, skema data warehouse (star schema), paket ETL, dan pembagian dashboard untuk **5 anggota kelompok**.

File pendukung yang disebut di dokumen:

| File                        | Isi                                        |
| --------------------------- | ------------------------------------------ |
| `DW_PdM_Star_Schema.xlsx` | Hasil star schema (1 tabel = 1 sheet)      |
| `oltp_pdm_schema.sql`     | DDL database OLTP `pdm_oltp`             |
| `dw_pdm_schema.sql`       | DDL data warehouse `pdm_dw` + view KPI   |
| `etl_pdm_packages.sql`    | Prosedur ETL-1 sampai ETL-5 dan orkestrasi |

### A.2 Dataset sumber

| Sumber CSV            | Isi                                                         | Jumlah baris |
| --------------------- | ----------------------------------------------------------- | -----------: |
| `PdM_machines.csv`  | Data mesin: model dan usia                                  |          100 |
| `PdM_telemetry.csv` | Pembacaan sensor per jam: volt, rotate, pressure, vibration |      876.100 |
| `PdM_failures.csv`  | Kejadian kegagalan komponen                                 |          761 |
| `PdM_maint.csv`     | Perawatan / penggantian komponen                            |        3.286 |
| `PdM_errors.csv`    | Log error mesin                                             |        3.919 |

- Cakupan: 100 mesin (4 model), 4 komponen (`comp1`-`comp4`), 5 jenis error (`error1`-`error5`).
- Periode: maintenance mulai 2014-06-01; failure, error, dan telemetry mulai 2015-01-01 sampai 2016-01-01.

### A.3 Skema OLTP (`pdm_oltp`)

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

Relasi (kunci asing sesuai tabel dan ERD pada dokumen; label garis pada ERD asli berupa kata kerja seperti *has*, *records*, *suffers*, *fails*, *receives*, *serviced*, *logs*, *classifies*, di sini diganti nama kolom FK):

```mermaid
erDiagram
    machine_models ||--o{ machines : model_id
    machines ||--o{ telemetry_readings : machine_id
    machines ||--o{ failures : machine_id
    machines ||--o{ maintenance_records : machine_id
    machines ||--o{ error_logs : machine_id
    components ||--o{ failures : component_id
    components ||--o{ maintenance_records : component_id
    error_types ||--o{ error_logs : error_id

    machine_models {
        varchar model_id PK
    }
    machines { int machine_id PK
               varchar model_id FK
               int age
               datetime updated_at }
    components { varchar component_id PK
                 varchar component_name }
    error_types { varchar error_id PK
                  varchar error_name }
    telemetry_readings { bigint reading_id PK
                         int machine_id FK
                         datetime reading_datetime
                         decimal volt
                         decimal rotate
                         decimal pressure
                         decimal vibration }
    failures { int failure_id PK
               int machine_id FK
               varchar component_id FK
               datetime failure_datetime }
    maintenance_records { int maintenance_id PK
                          int machine_id FK
                          varchar component_id FK
                          datetime maintenance_datetime }
    error_logs { int error_event_id PK
                 int machine_id FK
                 varchar error_id FK
                 datetime error_datetime }
```

**Keputusan desain OLTP**

- OLTP hanya menyimpan keadaan terkini mesin. Riwayat perubahan ditangani logika SCD di ETL.
- `machines.updated_at` dipakai ETL untuk mendeteksi perubahan `age` dan `model`.
- `maintenance_type` tidak disimpan di OLTP karena tidak ada di data sumber; kolom ini diturunkan oleh ETL-3.
- `date_key` dan `time_key` tidak ada di OLTP; keduanya dibentuk ETL dari kolom `*_datetime`.

### A.4 Penentuan KPI

KPI dirumuskan dari pertanyaan bisnis seputar perawatan mesin. Setiap KPI dipetakan ke **satu visualisasi**, dan setiap visualisasi memiliki **satu view SQL** di `dw_pdm_schema.sql`.

| No | Pertanyaan bisnis                                  | KPI / metric                                | Rumus                                                             | Dimensi                       | Fact                     | Visualisasi               |
| -: | -------------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------- | ----------------------------- | ------------------------ | ------------------------- |
|  1 | Apakah kondisi mesin memburuk dari waktu ke waktu? | Rata-rata vibrasi per bulan per model mesin | Σ(`avg_vibration` × `reading_count`) ÷ Σ`reading_count` | `dim_date`, `dim_machine` | `fact_telemetry_daily` | Line chart (multi-series) |
|  2 | Apakah kegagalan makin sering terjadi?             | Jumlah kegagalan per bulan                  | Σ`failure_count`                                               | `dim_date`                  | `fact_failure`         | Line chart                |
|  3 | Seberapa banyak perawatan yang bersifat korektif?  | Preventive vs corrective per komponen       | Σ`maintenance_count` per `maintenance_type`                  | `dim_component`             | `fact_maintenance`     | Stacked column chart      |
|  4 | Error jenis apa yang paling sering muncul?         | Jumlah error per jenis error                | Σ`error_count`                                                 | `dim_error`                 | `fact_error`           | Bar chart                 |
|  5 | Komponen mana yang paling sering gagal?            | Proporsi kegagalan per komponen             | Σ`failure_count` komponen ÷ Σ seluruh `failure_count`      | `dim_component`             | `fact_failure`         | Donut chart               |

**Catatan perhitungan**

- Rata-rata vibrasi **dibobot dengan `reading_count`** karena 200 baris snapshot (hari pertama dan terakhir data) memiliki pembacaan kurang dari 24 per mesin.
- Tiga jenis visualisasi: Line (KPI 1 dan 2), Bar/Column (KPI 3 dan 4), Donut (KPI 5).

**Angka acuan untuk memeriksa dashboard**

| KPI                    | Nilai acuan                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------- |
| Total kegagalan        | 761 (Januari 2015 tertinggi: 94; bulan lain sekitar 50-69)                         |
| Total maintenance      | 3.286 = 2.543 preventive + 743 corrective                                          |
| Error per jenis        | error1 = 1.010, error2 = 988, error3 = 838, error4 = 727, error5 = 356             |
| Kegagalan per komponen | comp2 = 259 (±34%), comp1 = 192 (±25%), comp4 = 179 (±24%), comp3 = 131 (±17%) |

### A.5 Skema data warehouse (star schema, `pdm_dw`)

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

```mermaid
erDiagram
    dim_date ||--o{ fact_telemetry_daily : date_key
    dim_date ||--o{ fact_failure : date_key
    dim_date ||--o{ fact_maintenance : date_key
    dim_date ||--o{ fact_error : date_key
    dim_time ||--o{ fact_failure : time_key
    dim_time ||--o{ fact_maintenance : time_key
    dim_time ||--o{ fact_error : time_key
    dim_machine ||--o{ fact_telemetry_daily : machine_key
    dim_machine ||--o{ fact_failure : machine_key
    dim_machine ||--o{ fact_maintenance : machine_key
    dim_machine ||--o{ fact_error : machine_key
    dim_component ||--o{ fact_failure : component_key
    dim_component ||--o{ fact_maintenance : component_key
    dim_error ||--o{ fact_error : error_type_key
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

Asumsi: sumber CSV hanya berupa snapshot, sehingga pada load awal setiap mesin memiliki 1 versi (`is_current = 1`). Riwayat Type 2 baru muncul ketika ETL dijalankan lagi setelah data mesin berubah.

**Catatan desain**

- Id sumber (`failure_id`, `maintenance_id`, `error_event_id`) dipakai sebagai *degenerate dimension* agar ETL dapat dijalankan ulang tanpa menggandakan baris.
- `time_key` sama dengan jam (0-23). Seluruh kegagalan terjadi pada jam 03 dan 06, sehingga analisis per jam tidak informatif.
- Lookup `machine_key` memakai versi mesin yang berlaku pada tanggal kejadian (`effective_date` s.d. `expiry_date`).

### A.6 Paket ETL

Setiap anggota membuat 1 paket ETL dengan prioritas pada fact table. **ETL-5 (dimensi) harus dijalankan paling awal.**

| Paket | Target                   | Prosedur                          | Transformasi utama                                                                                                  | Dependensi             |
| ----- | ------------------------ | --------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| ETL-1 | `fact_telemetry_daily` | `usp_etl1_fact_telemetry_daily` | Agregasi 876.100 baris per jam menjadi per mesin per hari (avg/min/max); lookup `machine_key` dan `date_key`    | Dimensi                |
| ETL-2 | `fact_failure`         | `usp_etl2_fact_failure`         | Pecah datetime menjadi `date_key` dan `time_key`; lookup `machine_key` dan `component_key`                  | Dimensi                |
| ETL-3 | `fact_maintenance`     | `usp_etl3_fact_maintenance`     | Sama seperti ETL-2, ditambah penentuan `maintenance_type`                                                         | Dimensi                |
| ETL-4 | `fact_error`           | `usp_etl4_fact_error`           | Pecah datetime; lookup `machine_key` dan `error_type_key`                                                       | Dimensi                |
| ETL-5 | Semua dimensi            | `usp_etl5_load_dimensions`      | Load `dim_machine` (logika SCD 0/1/2), `dim_component`, `dim_error`; bangkitkan `dim_date` dan `dim_time` | Dijalankan paling awal |

**Validasi hasil ETL**

| Tabel                                | Nilai yang diharapkan                       |
| ------------------------------------ | ------------------------------------------- |
| `dim_machine` (`is_current = 1`) | 100                                         |
| `fact_failure`                     | 761                                         |
| `fact_maintenance`                 | 3.286 (743 Corrective + 2.543 Preventive)   |
| `fact_error`                       | 3.919                                       |
| `fact_telemetry_daily`             | 36.600 baris; Σ`reading_count` = 876.100 |

### A.7 Dashboard dan pembagian tugas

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

Catatan tampilan: sumbu X pada tangkapan layar tidak berurutan kronologis (2016-01, 2015-05, 2015-09, 2015-07, ...). Ini terjadi karena urutan default grafik mengikuti nilai measure dari besar ke kecil, bukan `Year Month`. Agar tren terbaca dari waktu ke waktu, urutkan sumbu X berdasarkan `Year Month` secara ascending.

Petunjuk "Cara Membaca" pada halaman: pilih satu atau beberapa model mesin; garis menunjukkan tren rata-rata vibrasi (tertimbang) tiap bulan; lonjakan vibrasi dapat menjadi indikasi awal kerusakan komponen; matriks di bawah menampilkan nilai detail per bulan dan model.

### B.3 Halaman 2: Jumlah kegagalan per bulan

KPI 2. Subjudul: "Monitoring kegagalan mesin • Tren jumlah kegagalan setiap bulan".

![Dashboard halaman 2: jumlah kegagalan per bulan](images/diagram/2_Jumlah_kegagalan_per_bulan.png)

*Gambar: Dashboard halaman 2: jumlah kegagalan per bulan.*

| Elemen       | Jenis      | Field                                                                                                                                  |
| ------------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Grafik utama | Line chart | Sumbu X = level **Month** dari hierarki tanggal otomatis pada `dim_date[full_date]`; nilai Sum `fact_failure[failure_count]` |
| Kartu        | Card       | Sum `fact_failure[failure_count]` (total kegagalan)                                                                                  |
| Slicer       | 4 buah     | `dim_date[year]`, `dim_date[quarter]`, `dim_machine[model]`, `dim_component[component_name]`                                   |

Petunjuk: grafik menampilkan total kegagalan tiap bulan; titik tertinggi menandakan bulan dengan kegagalan terbanyak; gunakan informasi ini untuk menjadwalkan maintenance sebelum periode rawan.

### B.4 Halaman 3: Preventive vs corrective per komponen

KPI 3. Subjudul: "Analisis maintenance • Perbandingan preventive dan corrective per komponen".

![Dashboard halaman 3: preventive vs corrective per komponen](images/diagram/3_Preventive_vs_corrective_per_komponen.png)

*Gambar: Dashboard halaman 3: preventive vs corrective per komponen.*

| Elemen       | Jenis                | Field                                                                                                                                                   |
| ------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Grafik utama | Stacked column chart | Sumbu X `dim_component[component_name]`; seri `fact_maintenance[maintenance_type]`; nilai measure `Total Maintenance`; urut menurun menurut nilai |
| Kartu        | Card                 | `Total Maintenance`                                                                                                                                   |
| Slicer       | 4 buah               | `dim_date[year]`, `dim_date[month_name]`, `dim_machine[model]`, `fact_maintenance[maintenance_type]`                                            |

Petunjuk: tiap kelompok batang adalah satu komponen; warna membedakan preventive dan corrective; corrective yang tinggi menandakan komponen sering rusak sebelum dirawat; klik batang untuk memfilter visual lain.

### B.5 Halaman 4: Jumlah error per jenis error

KPI 4. Subjudul: "Analisis error mesin • Distribusi jumlah error berdasarkan jenisnya".

![Dashboard halaman 4: jumlah error per jenis error](images/diagram/4_Jumlah_error_per_jenis_error.png)

*Gambar: Dashboard halaman 4: jumlah error per jenis error.*

| Elemen       | Jenis                            | Field                                                                                   |
| ------------ | -------------------------------- | --------------------------------------------------------------------------------------- |
| Grafik utama | Clustered bar chart (horizontal) | Kategori `dim_error[error_name]`; nilai measure `Jumlah Error`; urut menurun        |
| Kartu        | Card                             | `Jumlah Error`                                                                        |
| Slicer       | 4 buah                           | `dim_date[year]`, `dim_date[quarter]`, `dim_machine[model]`, `dim_machine[age]` |

Petunjuk: batang diurutkan dari jenis error paling sering; fokuskan investigasi pada jenis error di urutan teratas; arahkan kursor ke batang untuk detail nilai.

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

Petunjuk: gunakan filter bulan dan tahun untuk menyaring periode; donat menunjukkan persentase kontribusi kegagalan tiap komponen; kartu dan tabel menampilkan jumlah dan porsi; klik potongan donat atau baris tabel untuk memfokuskan komponen prioritas.

### B.7 Ringkasan visual per halaman

| Halaman | Judul                                       | Visual utama          | Measure / agregasi                                  | Slicer                                    |
| ------: | ------------------------------------------- | --------------------- | --------------------------------------------------- | ----------------------------------------- |
|       1 | Rata-rata vibrasi per bulan per model mesin | Line chart + matriks  | `Avg Vibration Weighted`                          | year, quarter, model, age                 |
|       2 | Jumlah kegagalan per bulan                  | Line chart            | Sum `failure_count`                               | year, quarter, model, component_name      |
|       3 | Preventive vs corrective per komponen       | Stacked column        | `Total Maintenance`                               | year, month_name, model, maintenance_type |
|       4 | Jumlah error per jenis error                | Clustered bar         | `Jumlah Error`                                    | year, quarter, model, age                 |
|       5 | Proporsi kegagalan per komponen             | Donut + tabel + kartu | Sum `failure_count`, `Failure Contribution (%)` | month_name, year                          |

---
