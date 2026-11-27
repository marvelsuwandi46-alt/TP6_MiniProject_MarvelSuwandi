# Agenda Tugas Siswa

## Latar Belakang dan Masalah
Siswa sering lupa tenggat (deadline) dan status pengerjaan tugas karena catatan tersebar atau tidak terstruktur. Aplikasi CLI berbasis Kotlin ini dibuat untuk mencatat, menelusuri, memperbarui status, menghapus, serta menyimpan agenda tugas secara lokal.

## Pengguna dan Tujuan
- **Pengguna utama:** Siswa.
- **Tujuan:** Membantu siswa mencatat tugas, melihat daftar tugas, mencari berdasarkan ID, mengubah status selesai/belum, menghapus tugas, serta menyimpan data ke berkas teks lokal.

## Fitur Utama
- Tambah tugas baru dengan validasi input tidak boleh kosong dan pencegahan ID duplikat.
- Tampilkan seluruh daftar tugas beserta nomor urut, ID, judul, dan status (`Belum` / `Selesai`).
- Cari tugas berdasarkan ID (tidak peka huruf besar/kecil).
- Ubah status tugas (`Belum` ↔ `Selesai`).
- Hapus tugas berdasarkan ID.
- Simpan dan muat ulang data tugas otomatis/manual ke berkas `agenda_tugas_tp6.txt` (dengan penanganan baris rusak).

## Teknologi dan Struktur Berkas
- **Bahasa & Alat:** Kotlin, JDK/kotlinc, IntelliJ IDEA, Git, dan GitHub.
- **Struktur Berkas:**
    - `src/Model.kt` — `data class Tugas`
    - `src/TugasService.kt` — logika tambah, tampilkan, cari, ubah status, dan hapus tugas
    - `src/Penyimpanan.kt` — baca dan tulis data ke berkas teks lokal (`agenda_tugas_tp6.txt`)
    - `src/Main.kt` — menu interaktif utama aplikasi
    - `README.md` — dokumentasi proyek
    - `.gitignore` — pengabaian berkas build/output sementara

## Cara Menjalankan
Menggunakan `kotlinc` dan `java` di terminal (dari folder proyek):
```powershell
kotlinc src/*.kt -include-runtime -d AgendaTugas.jar
java -jar AgendaTugas.jar