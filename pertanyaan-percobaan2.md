# Jawaban Pertanyaan 2.2.3 (Percobaan 2 - Antrian Layanan Akademik)

## Soal

Lakukan modifikasi program dengan menambahkan method baru bernama **LihatAkhir** pada class **AntrianLayanan** yang digunakan untuk mengecek antrian yang berada di posisi belakang. Tambahkan pula daftar menu **6. Cek Antrian paling belakang** pada class **LayananAkademikSIAKAD** sehingga method **LihatAkhir** dapat dipanggil!

---

## Jawaban

### 1. Penambahan method `LihatAkhir` pada class `AntrianLayanan`

Method `LihatAkhir` digunakan untuk menampilkan data mahasiswa yang berada pada posisi paling belakang dalam antrian (`rear`). Cara kerjanya mirip dengan method `lihatTerdepan`, namun yang ditampilkan adalah `data[rear]`, bukan `data[front]`.

```java
public void LihatAkhir() {
    if (isEmpty()) {
        System.out.println("Antrian kosong.");
    } else {
        System.out.print("Mahasiswa paling belakang: ");
        System.out.println("NIM - NAMA - PRODI - KELAS");
        data[rear].tampilkanData();
    }
}
```

**Penjelasan:**
- Pertama, dilakukan pengecekan apakah antrian kosong dengan `isEmpty()`. Jika kosong, ditampilkan pesan "Antrian kosong."
- Jika tidak kosong, tampilkan data mahasiswa pada indeks `rear` yang merupakan elemen paling belakang queue, dengan memanggil method `tampilkanData()` dari objek `Mahasiswa` tersebut.

---

### 2. Penambahan menu pada class `LayananAkademikSIAKAD`

Pada method `main`, tambahkan baris menu baru `"6. Cek Antrian paling belakang"` dan tambahkan `case 6` pada `switch-case` untuk memanggil method `LihatAkhir()`.

```java
do {
    System.out.println("\n=== Menu Antrian Layanan Akademik ===");
    System.out.println("1. Tambah Mahasiswa ke Antrian");
    System.out.println("2. Layani Mahasiswa");
    System.out.println("3. Lihat Mahasiswa Terdepan");
    System.out.println("4. Lihat Semua Antrian");
    System.out.println("5. Jumlah Mahasiswa dalam Antrian");
    System.out.println("6. Cek Antrian paling belakang");
    System.out.println("0. Keluar");
    System.out.print("Pilih menu: ");
    pilihan = sc.nextInt();
    sc.nextLine();

    switch (pilihan) {
        case 1:
            // ... (kode tambah mahasiswa)
            break;
        case 2:
            // ... (kode layani mahasiswa)
            break;
        case 3:
            antrian.lihatTerdepan();
            break;
        case 4:
            antrian.tampilkanSemua();
            break;
        case 5:
            System.out.println("Jumlah dalam antrian: " + antrian.getJumlahAntrian());
            break;
        case 6:
            antrian.LihatAkhir();
            break;
        case 0:
            System.out.println("Terima kasih.");
            break;
        default:
            System.out.println("Pilihan tidak valid.");
    }
} while (pilihan != 0);
```

---

### 3. Hasil Eksekusi (Contoh)

```
=== Menu Antrian Layanan Akademik ===
1. Tambah Mahasiswa ke Antrian
2. Layani Mahasiswa
3. Lihat Mahasiswa Terdepan
4. Lihat Semua Antrian
5. Jumlah Mahasiswa dalam Antrian
6. Cek Antrian paling belakang
0. Keluar
Pilih menu: 6
Mahasiswa paling belakang: NIM - NAMA - PRODI - KELAS
124 - Bobi - TI - 1G
```

---

### Kesimpulan

Dengan adanya method `LihatAkhir`, pengguna dapat melihat data mahasiswa terakhir yang masuk ke antrian, melengkapi method `lihatTerdepan` yang menampilkan mahasiswa pertama. Hal ini berguna pada situasi nyata, misalnya untuk mengetahui siapa pengantri terakhir atau berapa lama waktu yang dibutuhkan untuk menyelesaikan seluruh antrian.
