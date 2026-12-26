# Modul 3 - Operasi File dengan Python

Repository ini berisi contoh dan latihan **Manipulasi File** untuk Modul 3 Praktikum Pemrograman Dasar Lanjutan. README ini ditulis dengan bahasa sederhana agar mudah dipahami oleh pemula.

## Apa yang dipelajari?

Pada modul ini Anda akan mempelajari cara Python berinteraksi dengan file:

- Membaca isi file.
- Menulis dan menambah isi file.
- Membaca file baris demi baris.
- Mengganti nama file.
- Menghapus file.
- Menggabungkan operasi baca dan tulis.

---

## Persiapan

Pastikan Python sudah terpasang:

```bash
python --version
```

Masuk ke folder modul ini lalu jalankan file yang diinginkan:

```bash
cd Modul3_Ferdi
python BacaFile.py
```

Catatan: contoh kode memakai `Path(__file__).parent`, sehingga file target dicari berdasarkan lokasi file Python, bukan lokasi terminal. Cara ini membuat program tetap berjalan meskipun dijalankan dari folder lain.

---

## Konsep dasar operasi file

Cara umum membuka file:

```python
from pathlib import Path

file_path = Path(__file__).parent / "data.txt"

with open(file_path, "r", encoding="utf-8") as file:
    isi = file.read()
```

`with open(...) as file:` digunakan agar file otomatis ditutup setelah selesai diproses.

Bagian penting dari `open()`:

```python
open(jalur_file, mode, encoding="utf-8")
```

Mode yang sering digunakan:

| Mode | Arti | Perilaku |
|---|---|---|
| `r` | read/baca | Membuka file untuk dibaca. File harus sudah ada. |
| `w` | write/tulis | Membuat file baru atau menghapus isi file lama lalu menulis ulang. |
| `a` | append/tambah | Menambahkan data di bagian akhir file. |
| `r+` | baca dan tulis | Membaca serta menulis pada file yang sudah ada. |

Hati-hati saat memakai mode `w`: isi file lama akan terhapus.

---

## Membaca file

### Membaca seluruh isi dengan `read()`

[BacaFile.py](BacaFile.py):

```python
from pathlib import Path

file_path = Path(__file__).parent / "Latihan1.txt"

with open(file_path, "r", encoding="utf-8") as data:
    print(data.read())
```

`read()` mengembalikan seluruh isi file sebagai satu string.

### Membaca baris demi baris dengan `for`

[LoopFile.py](LoopFile.py) dan [Latihan.py](Latihan.py) menunjukkan cara membaca setiap baris:

```python
with open(file_path, "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```

`strip()` menghapus spasi atau karakter newline (`\n`) di ujung baris supaya tampilan terminal lebih rapi.

### Membaca beberapa baris tertentu

[BacaFile2.py](BacaFile2.py) dan [BacaFile3.py](BacaFile3.py) memperlihatkan teknik membaca file dengan `readline()` dan `readlines()`.

- `readline()` membaca satu baris pada setiap pemanggilan.
- `readlines()` mengembalikan seluruh baris dalam bentuk list.

---

## Menulis file

Gunakan mode `w` untuk menulis:

```python
from pathlib import Path

file_path = Path(__file__).parent / "contoh.txt"

with open(file_path, "w", encoding="utf-8") as file:
    file.write("Baris pertama\n")
    file.write("Baris kedua\n")
```

Contoh pada [TulisFile.py](TulisFile.py) membuat atau menimpa `data_baru.txt`.

Perlu diingat:

- `w` membuat file jika belum ada.
- `w` menghapus isi lama jika file sudah ada.
- `\n` digunakan untuk pindah ke baris baru.

---

## Menambah isi file

Gunakan mode `a` untuk menambahkan teks di akhir file:

```python
with open(file_path, "a", encoding="utf-8") as file:
    file.write("Data baru\n")
```

[AppendFile.py](AppendFile.py) mempraktikkan penambahan data. Berbeda dari `w`, mode `a` tidak menghapus isi lama.

---

## Membaca dan menulis dalam satu program

[BacaTulisFile.py](BacaTulisFile.py) menunjukkan alur umum:

1. Membuka file untuk dibaca.
2. Mengambil atau memproses isi file.
3. Membuka file lain untuk ditulis.

Sebelum menulis ke file baru, pastikan isi dan tujuan file sudah dipahami agar tidak menimpa data yang tidak dimaksudkan.

---

## Mengganti nama file

Python dapat mengganti nama file menggunakan modul `os`:

```python
import os

os.rename("nama_lama.txt", "nama_baru.txt")
```

[RenameFile.py](RenameFile.py) mempraktikkan operasi ini.

Pastikan file lama ada dan nama tujuan belum digunakan atau menangani kemungkinan error agar program tidak berhenti tiba-tiba.

---

## Menghapus file

Hapus file menggunakan `os.remove()`:

```python
import os

os.remove("file_yang_dihapus.txt")
```

[HapusFile.py](HapusFile.py) juga mengecek keberadaan file dengan `exists()` sebelum menghapus:

```python
if file_path.exists():
    os.remove(file_path)
```

Pengecekan ini mengurangi risiko error karena mencoba menghapus file yang tidak ada.

---

## Struktur file

| File | Materi |
|---|---|
| [BacaFile.py](BacaFile.py) | Membaca seluruh isi file |
| [BacaFile2.py](BacaFile2.py) | Membaca file dengan metode tertentu |
| [BacaFile3.py](BacaFile3.py) | Membaca isi file lebih lanjut |
| [TulisFile.py](TulisFile.py) | Menulis/menimpa file |
| [AppendFile.py](AppendFile.py) | Menambah isi file |
| [BacaTulisFile.py](BacaTulisFile.py) | Membaca dan menulis file |
| [LoopFile.py](LoopFile.py) | Membaca file baris demi baris |
| [RenameFile.py](RenameFile.py) | Mengganti nama file |
| [HapusFile.py](HapusFile.py) | Menghapus file |
| [Latihan.py](Latihan.py) | Latihan membaca file dengan `read()` dan loop |
| [Tugas.py](Tugas.py) | Alur tulis, baca, rename, lalu hapus file |
| [Latihan1.txt](Latihan1.txt), [LatihanSaya.txt](LatihanSaya.txt), [data.txt](data.txt), [data_baru.txt](data_baru.txt) | Data contoh untuk latihan |

---

## Urutan belajar yang disarankan

1. Jalankan [BacaFile.py](BacaFile.py) untuk memahami `read()`.
2. Jalankan [Latihan.py](Latihan.py) untuk membandingkan `read()` dengan pembacaan baris per baris.
3. Pelajari [TulisFile.py](TulisFile.py) untuk memahami mode `w`.
4. Jalankan [AppendFile.py](AppendFile.py) untuk membandingkan `w` dan `a`.
5. Pelajari [RenameFile.py](RenameFile.py) dan [HapusFile.py](HapusFile.py).
6. Jalankan [Tugas.py](Tugas.py) untuk melihat alur lengkap operasi file.

---

## Kesalahan umum pemula

### FileNotFoundError

File yang dibaca atau dihapus tidak ada pada lokasi yang ditentukan.

Solusi:

- Pastikan nama file dan ekstensi benar.
- Gunakan `Path(__file__).parent` jika file berada satu folder dengan script.
- Periksa file benar-benar ada.

### Isi file hilang setelah menjalankan program

Kemungkinan file dibuka dengan mode `w`, yang menghapus isi lama.

Gunakan mode `a` jika ingin menambah isi tanpa menghapus data lama.

### Indentasi salah

Kode di dalam `with open(...)` harus menjorok (biasanya 4 spasi).

```python
with open(file_path, "r", encoding="utf-8") as file:
    isi = file.read()  # masuk ke dalam with
```

### Menulis tanpa `\n`

Beberapa panggilan `write()` dapat menghasilkan teks yang menyambung:

```python
file.write("Baris satu")
file.write("Baris dua")
# hasil: Baris satuBaris dua
```

Tambahkan `\n` jika ingin pindah baris.
