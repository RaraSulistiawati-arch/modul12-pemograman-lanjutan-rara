# Modul 12: Inheritance pada Python

Project ini berisi contoh dan latihan sederhana untuk memahami **inheritance** (pewarisan) pada Python. Dengan inheritance, sebuah class dapat menggunakan atau mengembangkan fitur dari class lain.

## Isi Project

| File | Materi |
|---|---|
| `KonsepMultipleInheritance.py` | Satu class mewarisi fitur dari lebih dari satu class |
| `MultiLevelInheritancePadaPython.py` | Pewarisan bertingkat dari satu class ke class lain |
| `MethodResolutionOrder.py` | Urutan Python mencari method pada inheritance |
| `Latihan.py` | Contoh inheritance dengan class hewan |
| `StudiKasus.py` | Contoh gabungan class `Logger` dan `Authenticator` |
| `Tugas.py` | Contoh inheritance pada class perangkat dan smartphone |

## Yang Dibutuhkan

- Python 3
- Terminal atau editor kode, misalnya Visual Studio Code

Semua contoh menggunakan fitur bawaan Python, jadi tidak perlu memasang package tambahan.

## Cara Menjalankan

1. Buka terminal.
2. Pindah ke folder project ini.
3. Jalankan salah satu file, misalnya:

   ```bash
   python KonsepMultipleInheritance.py
   ```

   Pada beberapa komputer, perintahnya mungkin `python3`:

   ```bash
   python3 KonsepMultipleInheritance.py
   ```

Ganti nama file pada perintah tersebut untuk mencoba contoh yang lain.

## Istilah Penting

- **Class** adalah cetak biru untuk membuat objek.
- **Inheritance** adalah pewarisan fitur dari class induk (*parent class*) ke class anak (*child class*).
- **Multiple inheritance** berarti satu class anak mewarisi lebih dari satu class induk.
- **MRO** (*Method Resolution Order*) adalah urutan yang digunakan Python untuk mencari method yang dipanggil.

## Catatan Belajar

Mulailah dengan menjalankan contoh, lalu ubah pesan yang dicetak atau tambahkan method kecil. Perhatikan class mana yang menyediakan method tersebut dan urutan pencariannya, terutama pada contoh multiple inheritance.
