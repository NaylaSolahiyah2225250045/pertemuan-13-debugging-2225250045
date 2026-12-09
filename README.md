# Pertemuan 13 - Debugging dan Testing
**Nama:** Nayla Solahiyah  
**NIM:** 2225250045  
**Kelas:** 3A

## Kasus
Pada tugas ini, ada tiga program yang diuji. Kasus pertama tentang menentukan kelulusan berdasarkan nilai minimal 60 (`kasus/kasus_01_batas_kelulusan.py`). Kasus kedua tentang menghitung rata-rata dari beberapa data nilai (`kasus/kasus_02_rata_rata.py`). Kasus ketiga tentang menyimpan dan membaca data nilai menggunakan file (`kasus/kasus_03_file_nilai.py`).
Pada praktik utama (`praktik/praktik_4_debugging.py`), dilakukan pengujian terhadap fungsi rata-rata, status kelulusan, dan nilai tertinggi untuk menemukan kesalahan pada program dan memperbaikinya.

## Cara Menjalankan
Buka terminal di folder utama proyek, lalu ketik perintah berikut:
```bash
python3 praktik/praktik_4_debugging.py
```
Untuk menjalankan latihan:
```bash
python3 latihan/01_trace_loop.py
python3 latihan/02_trace_fungsi.py
python3 latihan/03_test_case.py
python3 latihan/04_debug_breakpoint.py
```

## Test Case
Test case mencakup **kasus normal**, **kasus batas** (nilai 59, 60, 61), dan **data dengan jumlah berbeda**.

| ID | Jenis | Input | Expected | Actual Awal (sebelum perbaikan) | Status Awal | Actual Setelah Perbaikan | Status Akhir |
|---|---|---|---|---|---|---|---|
| T1 | Batas | Nilai 59 | Tidak lulus | Tidak lulus | PASS | Tidak lulus | PASS |
| T2 | Batas | Nilai 60 | Lulus | Tidak lulus | FAIL | Lulus | PASS |
| T3 | Batas | Nilai 61 | Lulus | Lulus | PASS | Lulus | PASS |
| T4 | Normal | [80, 90, 70] | Rata-rata 80.0 | 48.0 | FAIL | 80.0 | PASS |
| T5 | Normal | [80, 100] | Rata-rata 90.0 | 36.0 | FAIL | 90.0 | PASS |
| T6 | Normal | [80, 60, 90, 70] | Rata-rata 75.0 | 60.0 | FAIL | 75.0 | PASS |
| T7 | Batas | Nilai 60 (praktik) | Lulus | Tidak lulus | FAIL | Lulus | PASS |
| T8 | Normal | [80, 60, 90, 70] | Nilai tertinggi 90 | 0 | FAIL | 90 | PASS |
| T9 | Tidak valid | [] (list kosong) | Rata-rata 0 / tertinggi `None`, tanpa error | – | – | 0 / None | PASS |

## Tracing

### a. Tracing perulangan (`latihan/01_trace_loop.py`)
```python
total = 1
for i in range(1, 5):
    total = total * i
```
| Langkah | i | total sebelum | Perhitungan | total sesudah |
|---|---|---|---|---|
| awal | – | – | – | 1 |
| 1 | 1 | 1 | 1 × 1 | 1 |
| 2 | 2 | 1 | 1 × 2 | 2 |
| 3 | 3 | 2 | 2 × 3 | 6 |
| 4 | 4 | 6 | 6 × 4 | 24 |

Keluaran program: `24` (sesuai tracing).

### b. Tracing fungsi `nilai_tertinggi([80, 60, 90, 70])` (praktik)
| Langkah | x | `x > tertinggi`? | tertinggi |
|---|---|---|---|
| awal | – | – | 80 (= nilai[0]) |
| 1 | 60 | False | 80 |
| 2 | 90 | True | 90 |
| 3 | 70 | False | 90 |

Hasil: `90` (sesuai keluaran program `Tertinggi: 90`).

### c. Tracing fungsi `hitung_rata_rata([80, 60, 90, 70])` (praktik)
| Langkah | Perintah | Nilai |
|---|---|---|
| 1 | `len(nilai) == 0`? | 4 == 0 → False |
| 2 | `sum(nilai)` | 300 |
| 3 | `len(nilai)` | 4 |
| 4 | `sum(nilai) / len(nilai)` | 300 / 4 = 75.0 |

## Bug Report
### 1. Kesalahan Menentukan Kelulusan
- **Gejala:** Nilai 60 masih dinyatakan tidak lulus (T2, T7).
- **Lokasi:** Fungsi `status_lulus()` dan `status()`.
- **Penyebab:** Kondisi menggunakan operator `>` sehingga nilai 60 tidak ikut dinyatakan lulus.
- **Perbaikan:** Mengganti operator `>` menjadi `>=` agar nilai 60 juga dinyatakan lulus.

**Sebelum diperbaiki** (`kasus/kasus_01_batas_kelulusan.py`):
```python
def status_lulus(nilai):
    if nilai > 60:
        return "Lulus"
    else:
        return "Tidak lulus"
```
**Sesudah diperbaiki** (`latihan/03_test_case.py`):
```python
def status_lulus(nilai):
    if nilai >= 60:
        return "Lulus"
    return "Tidak lulus"
```

### 2. Kesalahan Menghitung Rata-rata
- **Gejala:** Hasil rata-rata tidak sesuai dengan data yang dimasukkan (T4–T6), misalnya [80, 90, 70] menghasilkan 48.0.
- **Lokasi:** Fungsi `rata_rata()`.
- **Penyebab:** Jumlah nilai selalu dibagi 5, meskipun jumlah datanya berbeda. Contoh: (80 + 90 + 70) / 5 = 240 / 5 = 48.0.
- **Perbaikan:** Mengganti angka 5 dengan `len(data)` agar pembagi mengikuti jumlah data. Daftar kosong juga diperiksa agar tidak terjadi `ZeroDivisionError`.

**Sebelum diperbaiki** (`kasus/kasus_02_rata_rata.py`):
```python
def rata_rata(data):
    total = sum(data)
    return total / 5
```
**Sesudah diperbaiki** (`praktik/praktik_4_debugging.py`):
```python
def hitung_rata_rata(nilai):
    if len(nilai) == 0:
        return 0
    return sum(nilai) / len(nilai)
```

### 3. Kesalahan Mencari Nilai Tertinggi
- **Gejala:** Hasil nilai tertinggi tidak sesuai dengan data (T8 menghasilkan 0).
- **Lokasi:** Fungsi `nilai_tertinggi()`.
- **Penyebab:** Cara menentukan nilai tertinggi belum menggunakan perbandingan data dengan benar.
- **Perbaikan:** Mengambil nilai pertama sebagai nilai tertinggi awal, kemudian membandingkannya dengan nilai berikutnya. Jika daftar kosong, fungsi mengembalikan `None`.

**Sesudah diperbaiki** (`praktik/praktik_4_debugging.py`):
```python
def nilai_tertinggi(nilai):
    if len(nilai) == 0:
        return None
    tertinggi = nilai[0]
    for x in nilai[1:]:
        if x > tertinggi:
            tertinggi = x
    return tertinggi
```

## Retest
Setelah kode diperbaiki, dilakukan pengujian ulang pada praktik utama.

| Pengujian | Expected | Actual Setelah Perbaikan | Status |
|---|---|---|---|
| Rata-rata [80, 60, 90, 70] | 75.0 | 75.0 | PASS |
| Status nilai 60 | Lulus | Lulus | PASS |
| Nilai tertinggi [80, 60, 90, 70] | 90 | 90 | PASS |

Keluaran program praktik setelah perbaikan:
```
Rata-rata: 75.0
Status 60: Lulus
Tertinggi: 90
```

## Refleksi
Menurut saya, breakpoint dan menjalankan program langkah demi langkah sangat membantu untuk menemukan kesalahan, saya bisa melihat perubahan nilai variabel saat program berjalan. Test case juga membantu memeriksa apakah hasil program sudah benar, terutama saat nilai berada di batas kelulusan atau jumlah datanya berbeda.
