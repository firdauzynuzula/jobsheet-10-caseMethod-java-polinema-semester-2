Jawaban Pertanyaan 2.1.3 (Percobaan 1 - Operasi Dasar Queue)

 1. Pada konstruktor, mengapa nilai awal atribut `front` dan `rear` bernilai -1, sementara atribut `size` bernilai 0?

Soalnya `front` dan `rear` itu fungsinya sebagai indeks (penunjuk posisi) di array, sedangkan `size` menyimpan jumlah elemen yang ada di queue.

Karena indeks array di Java mulai dari 0, kalau `front` dan `rear` diisi `0` dari awal, seolah-olah sudah ada elemen di indeks ke-0 padahal queue masih kosong. Makanya dipakai nilai `-1` — indeks yang nggak valid — supaya jelas bahwa queue belum berisi apa-apa.

Sedangkan `size = 0` ya karena memang belum ada elemen yang masuk. Nilai `size` ini yang ngitung banyaknya data, jadi 0 berarti kosong.


2. Pada method `Enqueue`, jelaskan maksud dan kegunaan dari potongan kode berikut!


if (rear == max - 1) {
    rear = 0;
}


Ini yang bikin queue bisa berjalan secara **circular**. Jadi kalau `rear` sudah sampai di indeks terakhir (`max - 1`), daripada berhenti, dia balik lagi ke posisi `0`.

Tujuannya biar slot-slot di awal array yang sudah kosong (setelah dequeue) bisa dipakai lagi untuk data baru. Tanpa kode ini, queue bakal nggak bisa nambah data meski masih ada ruang kosong di depan array.



 3. Pada method `Dequeue`, jelaskan maksud dan kegunaan dari potongan kode berikut!


if (front == max - 1) {
    front = 0;
}


Mirip dengan no. 2, tapi ini untuk sisi penghapusan (dequeue). Kalau `front` sudah di indeks terakhir (`max - 1`) dan ada proses dequeue, maka `front` balik lagi ke `0`.

Tujuannya biar pointer `front` tetap bisa nunjuk ke elemen terdepan yang valid di **circular queue**.

---

4. Pada method `print`, mengapa pada proses perulangan variabel `i` tidak dimulai dari 0 (`int i = 0`), melainkan `int i = front`?

Di circular queue, elemen terdepan nggak selalu ada di indeks 0. Posisinya tergantung nilai `front` yang bisa berubah-ubah setelah beberapa kali enqueue dan dequeue.

Kalau loop mulai dari `i = 0`, yang ditampilin bisa salah karena indeks 0 belum tentu elemen terdepan. Dengan mulai dari `i = front`, data tampil sesuai urutan FIFO yang benar — dari depan (`front`) sampai belakang (`rear`).

5. Perhatikan kembali method `print`, jelaskan maksud dari potongan kode berikut!


i = (i + 1) % max;


Fungsinya untuk nggeser `i` ke posisi berikutnya secara melingkar. `(i + 1)` itu nambah indeks biasa, tapi dengan `% max`, kalau `i` sudah di akhir array dia otomatis balik ke `0`.

Contoh: `max = 4`, `i = 3` → `(3 + 1) % 4 = 0`. Tanpa modulo, indeksnya bakal terus naik dan kena `ArrayIndexOutOfBoundsException`.


6. Tunjukkan potongan kode program yang merupakan queue overflow!

Queue overflow terjadi saat kita coba nambah elemen ke queue yang sudah penuh. Penanganannya ada di method `Enqueue`:


public void Enqueue(int dt) {
    if (IsFull()) {
        System.out.println("Queue sudah penuh");
    } else {
        // ...
    }
}


Bagian `if (IsFull())` itu yang ngecek kondisi overflow — kalau queue penuh, program langsung kasih tahu ke pengguna bahwa nggak bisa nambah data lagi.


7. Modifikasi program agar saat terjadi queue overflow dan queue underflow, program dihentikan!

Modifikasi dilakukan pada method `Enqueue` (overflow) dan `Dequeue` (underflow) dengan menambahkan `System.exit(0)`:

Method `Enqueue` (modifikasi overflow):


public void Enqueue(int dt) {
    if (IsFull()) {
        System.out.println("Queue sudah penuh! Program dihentikan.");
        System.exit(0);
    } else {
        if (IsEmpty()) {
            front = rear = 0;
        } else {
            if (rear == max - 1) {
                rear = 0;
            } else {
                rear++;
            }
        }
        data[rear] = dt;
        size++;
    }
}


Method `Dequeue` (modifikasi underflow):


public int Dequeue() {
    int dt = 0;
    if (IsEmpty()) {
        System.out.println("Queue masih kosong! Program dihentikan.");
        System.exit(0);
    } else {
        dt = data[front];
        size--;
        if (IsEmpty()) {
            front = rear = -1;
        } else {
            if (front == max - 1) {
                front = 0;
            } else {
                front++;
            }
        }
    }
    return dt;
}


`System.exit(0)` fungsinya menghentikan JVM seketika — program langsung berhenti. Parameter `0` artinya program keluar secara normal (bukan karena error).

Kalau mau alternatif, bisa juga pakai `throw new RuntimeException("...")` biar program berhenti dengan menampilkan stack trace.
