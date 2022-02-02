# Persiapan  Awal

Persiapan awal perlu dilakukan oleh tim PSC 119 sebelum menggunakan fitur-fitur web apps SmartPSC 119 seperti penugasan pada penanganan kejadian gawat darurat guna membantu kinerja tim PSC 119.
Persiapan awal dapat dilakukan oleh peran Admin Command Center. Admin dapat login ke web apps SmartPSC 119 dengan akun yang sebelumnya telah dibuat oleh tim developer SmartPSC 119.

Persiapan awal terdiri dari 3 langkah. Lakukan langkah-langkah persiapan awal ini secara berurutan.

## Daftar Konten:
1. [Menyiapkan Data Faskes](##1.-Menyiapkan-Data-Faskes)
2. [Menyiapkan Data Resources](##2.-Menyiapkan-Data-Resources)
3. [Menyiapkan Data Personil](##3.-Menyiapkan-Data-Personil)

## 1. Menyiapkan Data Faskes

Menyiapkan data faskes adalah persiapan awal untuk operasional. Karena persiapan data lainnya seperti resources dan personil akan bergantung pada data faskes. 

Langkah untuk menyiapkan data faskes adalah sebagai berikut:
1. Pastikan anda telah login ke dasbor CC menggunakan akun dengan role Admin.
2. Pada dasbor CC, arahkan kursor ke sidebar menu Master.
3. Pilih Faskes.
4. Klik tombol Insert Data untuk mulai menambahkan data seluruh faskes yang ada dalam cakupan wilayah operasional PSC 119 anda.
5. Pada Form yang tersedia, isilah data faskes pada kolom input.
   | Information Type | Description |
    --- | --- 
   | Nama | Isilah dengan nama resmi faskes. Cth: RSUD Cililin. | 
   | Kategori | Tentukan kategori faskes. Cth: Rumah Sakit. |
   |          | Lis kategori yang tersedia antara lain: |
   |          | ▪ Command Center |
   |          | ▪ Rumah Sakit |
   |          | ▪ Puskesmas |
   |          | ▪ Klinik |
   | Foto | Klik Browse untuk mengambil foto faskes dari storage komputer. |
   | No. Telepon | Telepon faskes. |
   | Contact Person | Telepon PIC pada faskes terkait. |
   | Email | Email faskes. |
   | Status Ponek/Poned	| Tentukan status Ponek atau Poned faskes. |
   | Alamat | Input alamat faskes, lalu klik Search. Drag ikon geotag pada map untuk akurasi lokasi. |
6. Klik tombol Simpan.

## 2. Menyiapkan Data Resources

Data resources adalah seluruh armada ambulans baik mobil atau motor yang dimiliki oleh setiap faskes di wilayah cakupan PSC 119 anda. Persiapan data resources sangat diperlukan khususnya bagi personil driver yang nantinya akan menjalankan penugasan oleh Command Center.

Langkah untuk menyiapkan data resources adalah sebagai berikut: 
1. Pastikan anda telah login ke dasbor CC menggunakan akun dengan role Admin.
2. Pada dasbor CC, arahkan kursor ke sidebar menu Master.
3. Pilih Resources.
4. Klik tombol Insert Data untuk mulai menambahkan data seluruh reources yang ada dalam cakupan wilayah operasional PSC 119 anda.
5. Pada Form yang tersedia, isilah data reources pada kolom input.
                • Jenis Resources	: Mobil / Motor
                • No. Polisi		: Isi dengan nomor polisi ambulans. Cth: D 1234 HI 
                • Kode Ambulans	: Isi dengan kode ambulans
                • Kelas		: Isi dengan kelas ambulans
                • Lokasi		: Faskes yang memiliki ambulans.
                • Tahun Pembuatan: Isi dengan tahun
                • Tahun Pakai	: Isi dengan tahun
                • Merek		: Isi dengan merek kendaraan. Cth: Suzuki
                • Foto		: Klik Browse untuk mengambil foto ambulans dari storage komputer
                • Klasifikasi		: Cth: ambulans pasien, ambulans jenazah
6. Klik tombol Simpan.

## 3. Menyiapkan Data Personil

Langkah terakhir yang perlu dilakukakan pada tahap persiapan awal ini adalah menyiapkan seluruh data personil PSC 119 serta pihak-pihak yang akan terlibat dalam  operasional PSC 119. Beberap tools yang akan digunakan dalam menyiapkan data personil antara lain:
 
- Personil : fitur untuk menambahkan informasi data personil.
- User Management : fitur untuk membuat akun untuk data personil yang telah ditambahkan.
- Device management : fitur untuk mengaktifkan personil bertipe mobile (aplikasi android).

### 3.1. Input Data Personil.

Input data personil adalah langkah awal dalam menyiapkan data personil. Ikuti langkah berikut untuk menginput data personil:

1. Pastikan anda telah login ke dasbor CC menggunakan akun dengan role Admin.
2. Pada dasbor CC, arahkan kursor ke sidebar menu User & Device Management.
3. Pilih Personil.
4. Klik tombol Insert Data untuk mulai menambahkan data seluruh reources yang ada dalam cakupan wilayah operasional PSC 119 anda.
5. Pada Form yang tersedia, isilah data personil pada kolom input.
            • Username	: Gunakan angka dan huruf atau kombinasi keduanya. Hindari penggunaan tanda baca. Username digunakan sebagai kredensial user.
            ▪ Nama	: Nama personil yang tercantum pada KTP.
            • Jenis Kelamin	: Pria / Wanita.
            • Keahlian Khusus	: Cth: spesialis bedah, spesialis tht.
            ▪ Lokasi	: Asal faskes personil.
            ▪ Profesi	: Pilih profesi personil, profesi juga menentukan jenis dari akun personil (user web atau user mobile) serta hak akses fitur pada dasbor Command Center PSC 119.
6. Klik tombol Simpan.

### 3.2. User Management

Setelah seluruh personil diinput, langkah selanjutnya kita perlu menyiapkan kredensial bagi setiap data personil yang ada. Diantaranya adalah menetapkan level personil dan initial password yang kemudian akan diberikan kepada masing-masing personil.

Ingkuti langkah berikut untuk membuat kredensial untuk personil:

1. Pastikan anda telah login ke dasbor CC menggunakan akun dengan role Admin.
2. Pada dasbor CC, arahkan kursor ke sidebar menu User & Device Management.
3. Pilih User Management.
4. Klik tombol Insert Data untuk mulai menambahkan kredensial pada personil/
5. Pada Form yang tersedia, isilah pada kolom input:
    • Personil : Pilih nama personil yang tersedia. (Personil yang telah memiliki kredensial login tidak akan ditampilkan pada lis dropdown.
        ◦ Level	: Level personil;
          - Petugas Lapangan
          - Staf
          - Supervisor
          - Kepala PSC
          - Kepala Faskes 
    • Email	: Email personil.
    ◦ Telepon	: Telepon personil.
    ◦ Tipe User	: User web / user mobile. Pilih sesuai profesinya
    ◦ Password	: Kata sandi untuk kredensial login personil.
    ◦ Confirm Password	: Ulangi kata sandi untuk memastikan anda telah memasukkan kata sandi yang diinginkan dengan tepat.
6. Klik tombol Simpan.

### 3.3. Device Management

Device Management digunakan untuk mengaktifkan user mobile yang melakukan registrasi personil melalu aplikasi mobile petugas. Sehingga user mobile bisa menggunakan aplikasi mobile petugas.

Cara mengaktifkan akun personil petugas mobile : 

1. Pastikan anda telah login ke dasbor CC menggunakan akun dengan role Admin.
2. Pada dasbor CC, arahkan kursor ke sidebar menu User & Device Management.
3. Pilih Device Management.
4. Cari akun personil mobile yang ingin diaktifkan dengan mengetikkan username-nya pada kotak Search. Atau klik tombol sortir pada kolom aktif untuk menyortir dan menampilkan checbox aktif yang masih kosong agar tampil diurutan teratas.
5. Klik checkbox pada kolom aktif dari akun personil yang akan diaktifkan.
6. Prompt konfirmasi pengakktifan akun akan muncul. Klik Ok untuk mengkonfirmasi pengaktifan akun.
7. Notifikasi sukses akan tampil jika akun personil berhasil diaktivasi serta ditandai checbox yang tercentang.