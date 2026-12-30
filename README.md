# Modul 13 - Variabel Instance dan Variabel Statis

Project ini berisi contoh dan latihan Python tentang **variabel instance** dan **variabel statis** (disebut juga *class variable*). Materi ini membantu kita memahami cara menyimpan data yang hanya dimiliki satu objek dan data yang digunakan bersama oleh banyak objek.

## Tujuan pembelajaran

Setelah mempelajari file-file di folder ini, kamu diharapkan dapat:

- membedakan variabel instance dan variabel statis;
- membuat objek dari sebuah class;
- menggunakan variabel statis untuk menghitung jumlah objek atau menyimpan data bersama;
- memahami penggunaan `@staticmethod` dan `@classmethod` secara sederhana.

## Perbedaan singkat

Anggap class sebagai cetakan, sedangkan objek adalah benda yang dibuat dari cetakan tersebut.

- **Variabel instance** menyimpan data khusus untuk setiap objek. Biasanya ditulis dengan `self`, misalnya `self.nama`.
- **Variabel statis** berada di dalam class, tetapi di luar metode. Nilainya digunakan bersama oleh objek-objek dari class tersebut, misalnya `jumlah_mahasiswa`.

Contohnya, setiap mahasiswa punya nama masing-masing (variabel instance), tetapi jumlah seluruh mahasiswa dapat dihitung bersama (variabel statis).

## Isi folder

| File | Materi |
|---|---|
| `VariabelInstance.py` | Contoh variabel instance dan variabel statis pada class `Mobil`. |
| `VariabelStatis.py` | Contoh membaca variabel statis dari objek. |
| `AksesStaticVariable_InstanceVariable.py` | Contoh menghitung jumlah mahasiswa dan menampilkan nama setiap mahasiswa. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Contoh nilai `pi` dan `@staticmethod` untuk menghitung luas serta keliling lingkaran. |
| `StudiKasus.py` | Contoh data pegawai dan perusahaan, serta perbedaan mengubah atribut class dan atribut objek. |
| `Latihan.py` | Program menu sederhana untuk menambahkan buku dan melihat statistik harga buku. |
| `Tugas.py` | Program menu manajemen karyawan, termasuk ID karyawan dan kenaikan gaji. |

## Persiapan

Kamu memerlukan **Python 3**. Project ini hanya menggunakan fitur bawaan Python, jadi tidak perlu memasang library tambahan.

Periksa apakah Python sudah terpasang dengan menjalankan:

```bash
python --version
```

Pada beberapa komputer, perintahnya mungkin:

```bash
py --version
```

## Cara menjalankan

Buka terminal di folder project, lalu jalankan salah satu file. Contoh:

```bash
python AksesStaticVariable_InstanceVariable.py
```

Di Windows, kamu juga dapat menggunakan:

```powershell
py AksesStaticVariable_InstanceVariable.py
```

Ganti nama file pada perintah untuk mencoba contoh lainnya. File `Latihan.py` dan `Tugas.py` menampilkan menu dan meminta input, sedangkan file contoh lainnya langsung menampilkan hasil.

## Urutan belajar yang disarankan

1. Baca `VariabelInstance.py` dan `VariabelStatis.py`.
2. Jalankan `AksesStaticVariable_InstanceVariable.py`, lalu amati cara jumlah mahasiswa bertambah.
3. Pelajari `ImplementasiStaticVariabledanPenggunaannya.py` untuk melihat contoh static method.
4. Lanjutkan ke `StudiKasus.py` untuk memahami data bersama dan data khusus objek.
5. Coba `Latihan.py` dan `Tugas.py`. Tambahkan beberapa data, lalu perhatikan perubahan statistiknya.

## Catatan untuk pemula

- `self` merujuk pada objek yang sedang digunakan.
- `ClassName.nama_variabel` mengakses variabel statis melalui class.
- `@staticmethod` menandai metode yang tidak membutuhkan objek (`self`) atau class (`cls`) sebagai argumen otomatis.
- `@classmethod` menandai metode yang menerima class sebagai argumen pertama, biasanya bernama `cls`.
- Pada program menu, masukkan pilihan yang diminta dan ikuti petunjuk di terminal. Pilih menu keluar untuk mengakhiri program.

Selamat belajar dan bereksperimen dengan kodenya!
