# Modul 9 — Operator Overloading dengan Python

Kumpulan program praktikum untuk mempelajari **operator overloading** dalam Python. Operator overloading memungkinkan sebuah class menentukan perilaku operator seperti `+`, `-`, `*`, dan `/` ketika digunakan pada objek dari class tersebut.

Contohnya, ekspresi `v1 + v2` akan menjalankan metode `v1.__add__(v2)`. Metode khusus seperti `__add__` disebut *magic method* atau *dunder method* karena namanya diawali dan diakhiri dua garis bawah.

## Tujuan pembelajaran

Setelah mempelajari contoh-contoh ini, diharapkan dapat memahami:

- cara membuat class dan objek dengan `__init__`;
- peran `self` sebagai objek yang sedang menjalankan metode;
- cara mendefinisikan operasi objek dengan magic method;
- cara mengembalikan objek hasil operasi;
- cara menampilkan objek dengan `__str__`;
- cara menangani kasus khusus, seperti pembagian dengan nol.

## Isi folder

| File | Materi |
| --- | --- |
| `MagicMethodsOverloadOperator.py` | Penjumlahan dan pengurangan vektor 2 dimensi dengan `__add__` dan `__sub__`. |
| `ObjekMenggunakanOperator.py` | Perkalian dan pembagian objek dengan `__mul__` dan `__truediv__`, termasuk pemeriksaan pembagian dengan nol. Class `Matrix` di contoh ini menyimpan satu angka untuk demonstrasi. |
| `StudiKasus.py` | Penjumlahan, pengurangan, dan perkalian bilangan kompleks. |
| `Latihan_OperatorOverloadingVektor3D.py` | Operasi penjumlahan dan pengurangan vektor 3 dimensi serta perkalian vektor dengan skalar. |
| `Tugas_KelasBilanganRasional.py` | Operasi pecahan, pencarian FPB dengan algoritma Euclid, dan penyederhanaan pecahan. |

## Menjalankan program

Program menggunakan Python dan tidak memerlukan pustaka tambahan. Jalankan salah satu file dari terminal:

```bash
python MagicMethodsOverloadOperator.py
```

Ganti nama file sesuai contoh yang ingin dijalankan. Di Windows, perintah `py` juga dapat digunakan jika tersedia:

```powershell
py MagicMethodsOverloadOperator.py
```

## Ringkasan contoh

### Vektor 2 dimensi

`Vector` menyimpan komponen `x` dan `y`. `__add__` menjumlahkan komponen yang bersesuaian, sedangkan `__sub__` mengurangkannya. Dengan contoh pada file, hasilnya:

```text
Vector(3, 8)
Vector(1, -2)
```

### Perkalian dan pembagian objek

Class `Matrix` mendefinisikan perkalian dan pembagian berdasarkan nilai `value`. Contoh `10 * 5` menghasilkan `Matrix(50)`, sedangkan `10 / 5` menghasilkan `Matrix(2.0)`. Pembagian dengan nilai nol ditolak dengan `ValueError`.

### Bilangan kompleks

Class `ComplexNumber` menyimpan bagian real dan imajiner. Perkalian menggunakan rumus:

```text
(a + bi)(c + di) = (ac - bd) + (ad + bc)i
```

Untuk bilangan `3 + 2i` dan `1 + 7i`, hasil perkaliannya adalah `-11 + 23i`.

### Vektor 3 dimensi

`Vector3D` menyimpan `x`, `y`, dan `z`. Penjumlahan serta pengurangan dilakukan per komponen. Perkalian yang dicontohkan adalah vektor dikalikan skalar, misalnya `(1, 2, 3) * 3` menjadi `(3, 6, 9)`.

### Bilangan rasional

`Rational` menyimpan pembilang dan penyebut. Fungsi `gcd` mencari Faktor Persekutuan Terbesar (FPB), lalu `simplify` menyederhanakan pecahan. Contohnya, `1/2 + 3/4` menghasilkan `5/4`. Penyebut nol ditolak, dan pembagian dengan pecahan bernilai nol juga menghasilkan `ValueError`.

## Cara belajar

1. Buka satu file dan perhatikan class serta metode-metodenya.
2. Cocokkan operator yang dipakai, seperti `v1 + v2`, dengan magic method yang dipanggil.
3. Ubah nilai objek, jalankan ulang, lalu hitung hasilnya secara manual.
4. Coba kasus khusus, seperti membagi dengan nol, untuk memahami penanganan kesalahannya.

Contoh-contoh ini berfokus pada pembelajaran. Beberapa class mengharapkan objek dengan tipe yang sesuai dan belum mencakup seluruh variasi operasi yang mungkin dilakukan pada tipe data tersebut.
