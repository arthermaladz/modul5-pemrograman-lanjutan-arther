# Modul 5 - Tipe Data dan Casting Python

Project ini berisi contoh dan latihan Python dari Modul Praktikum 5. Materi utamanya adalah tipe data dan casting, yaitu proses mengubah nilai dari satu tipe data ke tipe data lain.

README ini ditujukan untuk pemula. Cobalah menjalankan setiap contoh sendiri, lalu ubah nilainya untuk melihat perbedaannya.

## Persiapan

Pastikan Python sudah terpasang. Untuk memeriksa instalasi, buka terminal lalu jalankan:

```bash
python --version
```

Jika perintah `python` tidak dikenali di Windows, coba:

```bash
py --version
```

## Cara menjalankan contoh

1. Buka folder project ini di editor seperti VS Code.
2. Buka terminal di folder yang sama.
3. Jalankan satu file Python. Contohnya:

   ```bash
   python TipeData.py
   ```

   Di Windows, perintah ini juga bisa digunakan:

   ```bash
   py TipeData.py
   ```

4. Untuk file yang meminta data, ketik jawaban saat diminta lalu tekan Enter.

Setiap file adalah contoh yang berdiri sendiri. Tidak perlu menjalankan semuanya sekaligus.

## Materi yang dipelajari

### 1. Tipe data dasar

`TipeData.py` mengenalkan beberapa tipe data:

- `int`: bilangan bulat, misalnya `10`.
- `float`: bilangan desimal, misalnya `3.14`.
- `str`: teks, misalnya `"Halo"`.
- `bool`: nilai benar atau salah, yaitu `True` atau `False`.

### 2. Casting atau konversi tipe data

Casting berguna ketika suatu nilai perlu diubah sebelum digunakan. Misalnya, teks `"123"` perlu diubah menjadi angka agar bisa dijumlahkan.

- `CastingEksplisit.py`: contoh mengubah tipe data secara langsung dengan fungsi seperti `int()`.
- `CastingImplisit.py`: contoh Python menyesuaikan tipe data secara otomatis saat operasi, misalnya mencampur `int` dan `float`.
- `CastingInt().py`: mengubah nilai menjadi bilangan bulat dengan `int()`.
- `CastingPloat().py`: contoh mengubah nilai menjadi desimal dengan `float()`. Nama file ini memakai ejaan `Ploat`, tetapi materi di dalamnya membahas `float`.
- `CastingStr().py`: mengubah nilai menjadi teks dengan `str()`.
- `CastingBool().py`: mengubah nilai menjadi `True` atau `False` dengan `bool()`.
- `CastingInput.py`: menggunakan `input()` dan mengubah hasil masukan ke tipe data yang sesuai.

**Hal penting:** `input()` selalu memberikan hasil berupa teks (`str`), termasuk ketika pengguna mengetik angka. Ubah hasilnya dengan `int()` atau `float()` sebelum melakukan perhitungan.

### 3. Konversi kumpulan data

- `KonversiList().py`: mengubah nilai yang bisa diurai menjadi `list`.
- `KonversiTuple().py`: mengubah `list` menjadi `tuple`. Tuple mirip list, tetapi isinya tidak dapat diubah setelah dibuat.
- `KonversiSet().py`: mengubah data menjadi `set`. Set menyimpan nilai unik, jadi nilai duplikat dihapus.
- `KonversiDict().py`: membuat `dict` dari pasangan kunci dan nilai.

### 4. Menangani kesalahan

`ErrorHandeling.py` menunjukkan cara menggunakan `try` dan `except` untuk menangani kegagalan konversi. Contohnya, teks `"abc"` tidak bisa diubah menjadi angka dengan `int()`.

### 5. Latihan

- `LatihanCasting.py`: meminta panjang dan lebar, lalu menghitung luas persegi panjang.
- `LatihanCasting2.py`: meminta nama, usia, dan berat badan, lalu menyimpan data tersebut dalam `dict`.

## Catatan untuk pemula

- Gunakan `int()` untuk angka bulat dan `float()` untuk angka desimal.
- `int("3.14")` akan menghasilkan kesalahan karena teks tersebut berisi desimal. Gunakan `float("3.14")`.
- `int(3.9)` menghasilkan `3` karena bagian desimal dipotong, bukan dibulatkan.
- Nilai yang tidak sesuai, seperti `int("abc")`, dapat menyebabkan `ValueError`.
- Teks dan angka adalah tipe data yang berbeda. Gunakan `str()` jika angka perlu digabungkan ke dalam teks.

## Urutan belajar yang disarankan

1. Mulai dari `TipeData.py`.
2. Pelajari `CastingEksplisit.py` dan `CastingImplisit.py`.
3. Coba contoh `CastingInt().py`, `CastingPloat().py`, `CastingStr().py`, dan `CastingBool().py`.
4. Lanjutkan ke file konversi `List`, `Tuple`, `Set`, dan `Dict`.
5. Pelajari `CastingInput.py` dan `ErrorHandeling.py`.
6. Kerjakan `LatihanCasting.py` dan `LatihanCasting2.py`.

Selamat belajar dan bereksperimen dengan Python!
