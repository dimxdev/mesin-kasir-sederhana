[English](README.md) | **Bahasa Indonesia**

# Mesin Kasir Sederhana

Program kasir berbasis baris perintah untuk toko kosmetik fiktif "Toko Kosmetik SID", ditulis dalam bahasa C. Kasir memasukkan nama pembeli, memilih produk berdasarkan kode, dan mengisi jumlah beli. Program kemudian mencetak struk, memberi diskon untuk pembelian dalam jumlah besar, menghitung kembalian, dan menampilkan stok yang tersisa.

Program ini dibuat untuk melatih konsep dasar bahasa C (larik, perulangan, percabangan, masukan dan keluaran) pada kasus yang menyerupai pekerjaan nyata, yaitu melayani pembeli sambil menjaga stok tetap konsisten. Seluruh program berada dalam satu berkas sumber, `kasir_sederhana.c`.

## Tampilan

<p align="center">
  <img src="docs/screenshots/mesin-kasir-1.webp" width="100%" alt="Mesin Kasir Sederhana" />
</p>
<p align="center">
  <img src="docs/screenshots/mesin-kasir-2.webp" width="49%" alt="Mesin Kasir Sederhana" />
  <img src="docs/screenshots/mesin-kasir-3.webp" width="49%" alt="Mesin Kasir Sederhana" />
</p>

## Fitur

- Menampilkan tanggal dan jam saat ini di bagian atas setiap transaksi.
- Input nama pembeli.
- Katalog 30 produk kosmetik (lipstik, foundation, sunscreen, serum, parfum, dan lainnya), masing-masing dengan harga tetap dalam rupiah dan stok awal.
- Pemilihan produk berdasarkan kode dua digit, dilanjutkan input jumlah. Pembelian yang melebihi stok ditolak.
- Stok berkurang otomatis setelah setiap pembelian.
- Penghapusan barang yang baru saja ditambahkan. Jumlahnya dikembalikan ke stok dan dikurangkan dari total.
- Diskon 10% jika jumlah satu barang lebih dari 5.
- Struk untuk setiap barang (harga, jumlah, total, potongan, total belanja) dan total keseluruhan yang terus bertambah.
- Input uang bayar, perhitungan kembalian, dan daftar stok yang tersisa.
- Setelah satu pembeli selesai, transaksi baru dapat dimulai. Saat program berakhir, program mencetak total seluruh pembelian pada hari itu.

## Teknologi

- Bahasa C (hanya pustaka standar: `stdio.h`, `time.h`)

## Cara kerja

1. Harga dan stok awal disimpan dalam dua larik berisi 30 bilangan bulat, dengan indeks berupa kode produk dikurangi satu.
2. Sebuah perulangan menampilkan daftar produk beserta stok saat ini, membaca kode produk dan jumlah beli, lalu mencetak baris struk untuk barang tersebut.
3. Perulangan dalam berjalan selama kasir menjawab `Y` pada pertanyaan "tambah pembelian lagi". Perulangan luar berjalan selama kasir menjawab `Y` pada pertanyaan "proses pembelian baru".
4. Stok disimpan dalam larik global, sehingga terbawa dari satu pembeli ke pembeli berikutnya selama program berjalan. Tidak ada data yang disimpan ke disk.

## Struktur proyek

```
kasir_sederhana.c        berkas sumber utama (seluruh program)
docs/screenshots/        tangkapan layar untuk README ini
```

## Memulai

### Prasyarat

Kompiler C seperti GCC (MinGW di Windows, atau GCC di Linux dan macOS).

### Kompilasi dan jalankan

```bash
gcc -o kasir kasir_sederhana.c
./kasir
```

Di Windows, berkas keluaran dapat dinamai `kasir.exe` dan dijalankan dengan `kasir.exe`.

Kode sumber memanggil `atoi` tanpa menyertakan `<stdlib.h>`. Kompiler lama menerimanya dengan peringatan. Jika kompiler Anda menampilkannya sebagai galat, tambahkan `#include <stdlib.h>` di bagian atas berkas.

## Konteks

Tugas besar mata kuliah Algoritma dan Pemrograman, semester 1, tahun 2023.
