# Dompet Deadline

Dompet Deadline adalah aplikasi desktop berbasis Java Swing untuk membantu mahasiswa mengelola keuangan pribadi dan tenggat tugas kuliah dalam satu aplikasi.

Aplikasi ini dibuat untuk mengatasi masalah pencatatan pengeluaran dan tugas kuliah yang biasanya dilakukan secara terpisah. Pengeluaran dapat dihubungkan dengan tugas tertentu sehingga mahasiswa dapat mengetahui biaya setiap tugas, memantau saldo bulanan, dan mengatur tenggat kuliah dengan lebih mudah.

## Teknologi yang Digunakan

- Java (JDK 11 atau lebih baru)
- Java Swing — antarmuka aplikasi
- SQLite dan JDBC — penyimpanan dan akses database
- FlatLaf — tema terang dan gelap
- Maven — pengelolaan dependensi dan build
- JUnit 5 — pengujian aplikasi
- jpackage — packaging aplikasi desktop

## Fitur Wajib

| Fitur | Deskripsi |
|---|---|
| Manajemen transaksi | Tambah, ubah, dan hapus pemasukan atau pengeluaran, tambah kategori, hubungkan transaksi dengan tugas secara opsional, dan urutkan tabel. |
| Manajemen tugas | Tambah, ubah, hapus, tandai selesai, atur tenggat dan prioritas, serta lihat total biaya setiap tugas. |
| Dashboard | Menampilkan saldo bulan berjalan, tiga tenggat terdekat yang belum selesai, dan total biaya tugas aktif. |
| Grafik pengeluaran | Grafik batang berdasarkan kategori dan bulan menggunakan `paintComponent` tanpa library grafik tambahan. |
| Pengingat tenggat | Pemeriksaan setiap 60 detik untuk tugas belum selesai dengan tenggat dalam 24 jam, menggunakan SystemTray atau dialog cadangan tanpa notifikasi berulang. |
| Ekspor CSV | Ekspor seluruh transaksi ke file CSV melalui dialog pemilihan lokasi penyimpanan. |
| Penyimpanan database | Data transaksi dan tugas tersimpan secara persisten menggunakan SQLite melalui JDBC. |

## Fitur Bonus

- Impor transaksi dari file CSV dengan validasi dan transaksi database atomik.
- Tema terang dan gelap menggunakan FlatLaf dengan penyimpanan preferensi pengguna.
- Pencarian dan filter pada transaksi serta tugas kuliah.
- Anggaran bulanan per kategori pengeluaran dengan peringatan pada batas 80% dan 100%.
- Penggunaan Maven untuk pengelolaan dependensi dan proses build.
- Packaging menggunakan jpackage untuk menghasilkan aplikasi desktop portable.

## Tampilan Aplikasi

### Dashboard (Light Mode)

![Dashboard Light Mode](docs/dashboard.png)

### Dashboard (Dark Mode)

![Dashboard Dark Mode](docs/dashboard-dark.png)

### Transaksi

![Halaman Transaksi](docs/transaksi.png)

### Tugas Kuliah

![Halaman Tugas Kuliah](docs/tugas.png)

### Analisis Pengeluaran

![Halaman Analisis](docs/analisis.png)

### Anggaran Bulanan

![Halaman Anggaran](docs/anggaran.png)

## Cara Menjalankan Aplikasi

### 1. Melalui Source Code

Persyaratan:

- JDK 11 atau lebih baru (disarankan JDK 21).
- Apache Maven.
- Koneksi internet pada build pertama untuk mengunduh dependensi.

Clone repository:

```bash
git clone https://github.com/rezaaryandi/dompet-deadline.git
cd dompet-deadline
```

Buka folder proyek yang berisi `pom.xml` di VS Code atau IDE Java lainnya, kemudian jalankan:

```bash
mvn clean verify
java -jar target/DompetDeadline.jar
```

Perintah `mvn clean verify` menjalankan proses kompilasi, pengujian, dan menghasilkan JAR yang sudah memuat dependensi runtime.

Aplikasi juga dapat dijalankan melalui kelas `id.dompetdeadline.Main` dari IDE yang mendukung Maven.

### 2. Melalui File JAR

Setelah file rilis tersedia, unduh `DompetDeadline.jar` dari halaman [GitHub Releases](https://github.com/rezaaryandi/dompet-deadline/releases).

Buka terminal pada folder tempat file tersebut disimpan, lalu jalankan:

```bash
java -jar DompetDeadline.jar
```

Pastikan Java sudah terpasang. Gunakan `DompetDeadline.jar`, bukan `original-DompetDeadline.jar`.

### 3. Melalui Aplikasi Windows Portable

Setelah paket Windows tersedia di halaman Releases, unduh `DompetDeadline-Windows.zip`, ekstrak seluruh isinya, lalu jalankan `DompetDeadline.exe` di dalam folder hasil ekstraksi.

Paket ini sudah menyertakan runtime Java sehingga tidak memerlukan instalasi Java terpisah.

## Packaging dengan jpackage

Untuk membuat paket aplikasi dari source code, gunakan JDK 17 atau lebih baru yang menyediakan `jpackage` (disarankan JDK 21).

Packaging dilakukan pada sistem operasi tujuan.

### Windows PowerShell

```powershell
mvn clean verify
powershell -ExecutionPolicy Bypass -File scripts/package-windows.ps1
```

Hasil packaging Windows:

```text
dist/DompetDeadline-Windows.zip
```

### Linux/macOS

```bash
mvn clean verify
bash scripts/package.sh
```

Hasil packaging berada di `dist/packages/`.

Paket berbentuk app-image portable, bukan installer MSI atau DMG. Packaging telah berhasil dilakukan pada Windows, sedangkan hasil untuk Linux/macOS belum diverifikasi.

## Cara Penggunaan

1. Buka menu **Tugas Kuliah** untuk mencatat tugas, mata kuliah, prioritas, dan tenggat dengan format `YYYY-MM-DD HH:mm`.
2. Buka menu **Transaksi** untuk mencatat pemasukan dan pengeluaran. Masukkan nominal dalam rupiah bulat, misalnya `25000`, dan pilih tugas terkait bila diperlukan.
3. Buka **Dashboard** untuk melihat saldo bulan berjalan, tenggat terdekat, dan biaya tugas aktif.
4. Buka menu **Analisis** untuk melihat grafik pengeluaran berdasarkan bulan (`YYYY-MM`) dan kategori.
5. Buka menu **Anggaran** untuk mengatur batas pengeluaran per kategori setiap bulan.
6. Gunakan menu **Berkas** untuk mengimpor atau mengekspor CSV.
7. Biarkan aplikasi terbuka agar pengingat tenggat dapat berjalan.

Biaya tugas dihitung dari seluruh pengeluaran yang terkait dengan tugas tersebut. Menghapus tugas tidak menghapus transaksi historisnya.

Impor CSV menambahkan transaksi baru, bukan mengganti data lama. Hindari mengimpor file yang sama berulang kali.

Aplikasi tidak mengirim notifikasi ketika sudah ditutup.

### Format CSV

```csv
tanggal,kategori,jenis,jumlah,tugas terkait,catatan
2026-11-26,Kuliah,Pengeluaran,25000,Laporan PBO,Cetak laporan
2026-11-26,Uang saku,Pemasukan,1000000,,Uang bulanan
```

Gunakan format tanggal `YYYY-MM-DD`, jumlah berupa bilangan bulat, dan encoding UTF-8.

Kategori serta tugas yang dirujuk harus sudah tersedia di aplikasi. Judul tugas harus unik apabila dipakai sebagai referensi impor. Jika terdapat baris yang tidak valid, seluruh proses impor ditolak.

### Pintasan Keyboard

| Pintasan | Fungsi |
|---|---|
| Ctrl+N | Transaksi baru |
| Ctrl+T | Tugas baru |
| Ctrl+I / Ctrl+E | Impor / ekspor CSV |
| Ctrl+1 sampai Ctrl+5 | Navigasi halaman |
| Ctrl+L | Ganti tema |
| Ctrl+Q | Keluar |
| Tab / Enter / Esc | Pindah isian / simpan dialog / batalkan dialog |

## Struktur Proyek

```text
dompet-deadline/
├── docs/
│   ├── analisis.png
│   ├── anggaran.png
│   ├── dashboard-dark.png
│   ├── dashboard.png
│   ├── transaksi.png
│   └── tugas.png
│
├── scripts/
│   ├── build-windows.ps1
│   ├── package-windows.ps1
│   └── package.sh
│
├── src/
│   ├── main/java/id/dompetdeadline/
│   │   ├── model/
│   │   │   ├── Anggaran.java
│   │   │   ├── Data.java
│   │   │   ├── Kategori.java
│   │   │   ├── Transaksi.java
│   │   │   └── Tugas.java
│   │   │
│   │   ├── repository/
│   │   │   ├── Database.java
│   │   │   ├── Repository.java
│   │   │   └── SqliteRepository.java
│   │   │
│   │   ├── service/
│   │   │   ├── ApplicationService.java
│   │   │   ├── Csv.java
│   │   │   └── Finance.java
│   │   │
│   │   ├── view/
│   │   │   ├── AnalisisPanel.java
│   │   │   ├── AnggaranPanel.java
│   │   │   ├── BarChart.java
│   │   │   ├── CsvActions.java
│   │   │   ├── DashboardPanel.java
│   │   │   ├── FormDialogs.java
│   │   │   ├── MainFrame.java
│   │   │   ├── PagePanel.java
│   │   │   ├── Reminder.java
│   │   │   ├── Sidebar.java
│   │   │   ├── Theme.java
│   │   │   ├── TransaksiPanel.java
│   │   │   ├── TugasPanel.java
│   │   │   └── Ui.java
│   │   │
│   │   └── Main.java
│   │
│   └── test/java/id/dompetdeadline/
│       ├── repository/
│       │   └── SqliteRepositoryTest.java
│       ├── service/
│       │   ├── ApplicationServiceTest.java
│       │   ├── CsvTest.java
│       │   └── FinanceTest.java
│       └── support/
│           └── MemoryRepository.java
│
├── .gitignore
├── LICENSE
├── README.md
└── pom.xml
```

## Arsitektur Aplikasi

Aplikasi menggunakan arsitektur berlapis untuk memisahkan tampilan, logika bisnis, dan akses database.

| Package | Fungsi |
|---|---|
| model | Menyimpan objek data transaksi, tugas, kategori, dan anggaran. |
| repository | Mengelola koneksi database SQLite dan operasi data menggunakan JDBC. |
| service | Menangani logika bisnis, validasi, perhitungan keuangan, dan pengolahan CSV. |
| view | Menangani tampilan Java Swing dan interaksi pengguna. |
| Main.java | Titik masuk dan inisialisasi aplikasi. |

Alur data aplikasi:

```text
View → Service → Repository → SQLite
```

Package `model` berisi objek data yang digunakan antarlapisan. `Main.java` melakukan inisialisasi dan menyusun dependensi aplikasi.

Query SQL ditempatkan di package `repository`, dengan `PreparedStatement` untuk query yang menerima input pengguna.

Operasi database menggunakan `SwingWorker`. Nominal uang disimpan sebagai `long` dalam satuan rupiah, dan antarmuka menggunakan layout manager Swing tanpa `setLayout(null)`.

## Database

Database SQLite dibuat secara otomatis saat aplikasi dijalankan dan disimpan pada folder pengguna:

```text
~/.dompet-deadline/dompet.db
```

Pada Windows:

```text
%USERPROFILE%\.dompet-deadline\dompet.db
```

Tabel database:

| Tabel | Fungsi |
|---|---|
| kategori | Menyimpan kategori pemasukan dan pengeluaran. |
| tugas | Menyimpan data tugas kuliah. |
| transaksi | Menyimpan data pemasukan dan pengeluaran. |
| anggaran | Menyimpan batas anggaran bulanan. |
| pengingat | Menyimpan riwayat pengingat tenggat tugas. |

Setiap transaksi memiliki kategori dan dapat dihubungkan secara opsional dengan tugas kuliah.

File database pribadi tidak disertakan dalam repository.

## Pengujian

Pengujian dilakukan menggunakan JUnit 5.

Jalankan pengujian menggunakan:

```bash
mvn test
```

| Kelas Pengujian | Jumlah Pengujian |
|---|---:|
| FinanceTest | 7 |
| CsvTest | 3 |
| ApplicationServiceTest | 4 |
| SqliteRepositoryTest | 2 |
| **Total** | **16** |

Hasil pengujian:

```text
Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Build Maven berhasil dilakukan pada 1 Desember 2026 dan menghasilkan `target/DompetDeadline.jar`.

Packaging menggunakan jpackage untuk Windows juga berhasil menghasilkan `DompetDeadline-Windows.zip`, dan aplikasi EXE dari paket tersebut berhasil dibuka.

Pengujian ini tidak menggantikan pemeriksaan manual terhadap setiap fitur aplikasi.

## Lisensi

Proyek ini menggunakan lisensi MIT. Dependensi pihak ketiga mengikuti lisensinya masing-masing.