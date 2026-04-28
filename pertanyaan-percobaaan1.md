# Jawaban Pertanyaan 2.1.3 (Percobaan 1 - Operasi Dasar Queue)

## 1. Pada konstruktor, mengapa nilai awal atribut `front` dan `rear` bernilai -1, sementara atribut `size` bernilai 0?

Karena `front` dan `rear` adalah **indeks (penunjuk posisi)** elemen pada array, sedangkan `size` adalah **jumlah elemen** yang ada di queue.

- Nilai indeks array yang valid pada Java dimulai dari **0**, sehingga apabila `front` dan `rear` diberi nilai awal `0`, hal itu akan mengindikasikan bahwa queue sudah berisi 1 elemen pada indeks ke-0. Untuk menandakan queue dalam keadaan **kosong** (belum ada elemen sama sekali), digunakan nilai `-1` yang merupakan indeks tidak valid.
- Sementara `size` bernilai `0` karena memang **belum ada elemen** yang masuk ke queue. Nilai `size` menunjukkan banyaknya data, sehingga 0 berarti tidak ada data.

Singkatnya: `front = rear = -1` digunakan sebagai penanda queue kosong, sedangkan `size = 0` menunjukkan jumlah elemen sebenarnya.

---

## 2. Pada method `Enqueue`, jelaskan maksud dan kegunaan dari potongan kode berikut!

```java
if (rear == max - 1) {
    rear = 0;
}
```

Potongan kode tersebut digunakan untuk menerapkan konsep **circular queue** (antrian melingkar). Ketika nilai `rear` sudah mencapai indeks terakhir array (`max - 1`), maka `rear` akan dikembalikan ke posisi awal (`0`).

**Tujuannya**: Agar slot-slot kosong di depan (yang sebelumnya sudah ter-dequeue) dapat dipakai kembali untuk menyimpan data baru, sehingga ruang array dapat dimanfaatkan secara maksimal tanpa harus melakukan penggeseran data.

Tanpa kode ini, queue tidak akan bisa menambahkan data baru meskipun masih ada slot kosong di awal array.

---

## 3. Pada method `Dequeue`, jelaskan maksud dan kegunaan dari potongan kode berikut!

```java
if (front == max - 1) {
    front = 0;
}
```

Potongan kode ini memiliki tujuan yang sama dengan pertanyaan no. 2 yaitu untuk implementasi **circular queue**, namun pada sisi penghapusan data.

Ketika `front` sudah berada pada indeks terakhir (`max - 1`) dan terjadi proses dequeue, maka `front` akan kembali ke posisi `0` (awal array). Hal ini agar pointer `front` tetap dapat menunjuk ke elemen terdepan yang valid pada queue yang berputar (melingkar).

---

## 4. Pada method `print`, mengapa pada proses perulangan variabel `i` tidak dimulai dari 0 (`int i = 0`), melainkan `int i = front`?

Karena pada **circular queue**, elemen pertama (terdepan) tidak selalu berada di indeks 0 array. Posisi elemen terdepan ditentukan oleh nilai `front`.

Setelah beberapa kali operasi enqueue dan dequeue, posisi `front` bisa berpindah-pindah, misalnya bernilai 2 atau 3. Jika perulangan dimulai dari `i = 0`, maka data yang ditampilkan akan dimulai dari indeks 0 yang **belum tentu merupakan elemen terdepan** queue, sehingga urutan data yang ditampilkan menjadi salah.

Dengan memulai dari `i = front`, perulangan akan menampilkan data sesuai urutan FIFO (First In First Out) mulai dari elemen terdepan sampai elemen paling belakang (`rear`).

---

## 5. Perhatikan kembali method `print`, jelaskan maksud dari potongan kode berikut!

```java
i = (i + 1) % max;
```

Potongan kode ini berfungsi untuk **menggeser indeks `i` ke posisi berikutnya secara melingkar (circular)**.

- `(i + 1)` artinya menambah indeks ke posisi berikutnya.
- Operator modulo `% max` digunakan agar ketika `i` sudah mencapai indeks terakhir (`max - 1`), nilai `i` akan kembali ke `0` secara otomatis.

Contoh: Jika `max = 4` dan `i = 3`, maka `(3 + 1) % 4 = 0`. Maka `i` akan kembali ke awal array. Tanpa modulo, indeks akan terus bertambah dan menyebabkan `ArrayIndexOutOfBoundsException`.

---

## 6. Tunjukkan potongan kode program yang merupakan queue overflow!

Queue overflow terjadi ketika kita berusaha menambahkan elemen ke queue yang sudah penuh. Potongan kode tersebut berada pada method `Enqueue`:

```java
public void Enqueue(int dt) {
    if (IsFull()) {
        System.out.println("Queue sudah penuh");
    } else {
        // ...
    }
}
```

Bagian `if (IsFull()) { System.out.println("Queue sudah penuh"); }` adalah penanganan kondisi **queue overflow**, di mana program memberi tahu pengguna bahwa queue tidak dapat lagi menampung data baru.

---

## 7. Modifikasi program agar saat terjadi queue overflow dan queue underflow, program dihentikan!

Modifikasi dilakukan pada method `Enqueue` (overflow) dan `Dequeue` (underflow) dengan menggunakan `System.exit(0)` untuk menghentikan program:

### Method `Enqueue` (modifikasi overflow):

```java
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
```

### Method `Dequeue` (modifikasi underflow):

```java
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
```

**Penjelasan:** `System.exit(0)` adalah method dari class `System` yang akan menghentikan eksekusi JVM (Java Virtual Machine) sehingga program akan berhenti seketika. Parameter `0` menandakan program berakhir secara normal.

Alternatif lain, kita bisa menggunakan `throw new RuntimeException("...")` agar program juga berhenti dengan menampilkan stack trace error.
