# LAPORAN JOBSHEET 12 – FUNCTIONS 1

## Identitas Mahasiswa

- **Nama:** Raul Ibrahim Hernov
- **NIM:** 264107020258
- **Program Studi:** D-IV Teknik Informatika
- **Kelas:** TI_1I
- **Nomor Absen:** 25

---

## 1. Tujuan Praktikum

Pada praktikum ini saya belajar tentang fungsi (*function*) di Java. Materi yang dipelajari yaitu:

1. Membuat fungsi tanpa parameter.
2. Membuat fungsi dengan parameter.
3. Menggunakan fungsi yang memiliki nilai balik (`return`).
4. Menggunakan parameter `varargs`.
5. Membandingkan program yang menggunakan fungsi dan yang tidak menggunakan fungsi.

## 2. Praktikum dan Pembahasan

### 2.1 Percobaan 1 – Fungsi Tanpa Parameter

Pada percobaan pertama, saya membuat fungsi `Menu()` untuk menampilkan daftar menu kafe. Fungsi ini tidak membutuhkan data dari luar dan tidak mengembalikan nilai, sehingga menggunakan `void`.

Contoh pemanggilan:

```java
public static void Menu() {
    System.out.println("===== CAFE RESTAURANT MENU =====");
    System.out.println("1. Black Coffee - Rp 15,000");
    System.out.println("2. Cappuccino - Rp 20,000");
    System.out.println("3. Latte - Rp 22,000");
    System.out.println("4. Teh Tarik - Rp 12,000");
    System.out.println("5. Toast - Rp 10,000");
    System.out.println("6. Fried Noodles - Rp 18,000");
}

public static void main(String[] args) {
    Menu();
}
```

**Hasil:** Program berhasil menampilkan daftar menu kafe.

**Jawaban pertanyaan:**

1. Fungsi tanpa parameter tidak harus menggunakan `void`. Fungsi juga bisa mengembalikan nilai. Contohnya:

   ```java
   public static int menuCount() {
       return 6;
   }
   ```

   Fungsi tersebut tidak menerima parameter, tetapi mengembalikan angka 6.

2. Jika menu ditampilkan tiga kali dengan fungsi, kita cukup menulis tiga kali `Menu();`. Jika tanpa fungsi, semua perintah untuk menampilkan menu harus ditulis ulang. Fungsi membuat kode lebih singkat, mudah dibaca, dan lebih mudah diperbaiki.

3. Jika `static` dihapus dari fungsi `Menu()`, pemanggilan langsung dari `main` akan menghasilkan error karena `main` adalah fungsi static. Fungsi non-static harus dipanggil melalui objek.

4. Jika posisi fungsi `Menu()` dipindah ke bawah `main`, hasilnya tetap sama. Program Java mulai dijalankan dari `main`, lalu menjalankan fungsi yang dipanggil dari dalamnya. Urutan penulisan fungsi di dalam class tidak menentukan urutan jalannya program.

### 2.2 Percobaan 2 – Fungsi dengan Parameter

Pada percobaan kedua, fungsi `Menu()` diberi dua parameter, yaitu nama pelanggan dan status member.

```java
public static void Menu(String customerName, boolean isMember) {
    System.out.println("Welcome, " + customerName + "!");

    if (isMember) {
        System.out.println("You are a member, enjoy 10% off every purchase!");
    }
}
```

Contoh pemanggilan:

```java
Menu("Andi", true);
Menu("Budi", false);
```

**Hasil:** Andi mendapat pesan bahwa dia adalah member. Budi tidak mendapat pesan tersebut karena status member bernilai `false`.

**Jawaban pertanyaan:**

1. Parameter digunakan untuk mengirim data ke dalam fungsi. `customerName` digunakan untuk menampilkan nama pelanggan, sedangkan `isMember` digunakan untuk menentukan apakah pelanggan mendapat pesan diskon member.

2. Parameter adalah variabel yang ditulis pada deklarasi fungsi, contohnya `String customerName` dan `boolean isMember`. Argument adalah nilai yang dikirim saat fungsi dipanggil, contohnya `"Andi"` dan `true`.

3. Saat memanggil fungsi, jumlah, urutan, dan tipe argument harus sesuai dengan parameter. Jika tidak sesuai, program akan mengalami error saat dikompilasi.

4. Saya menambahkan parameter `visitHour` untuk mengetahui jam kedatangan pelanggan. Jika pelanggan datang antara jam 14 sampai 16, program menampilkan pesan diskon *Happy Hour* sebesar 20%. Data nama, status member, dan jam kedatangan dapat dimasukkan menggunakan `Scanner`.

   Contoh pengujian: Budi adalah member dan datang pukul 15.00. Program menampilkan pesan member dan pesan *Happy Hour*.

5. Pada contoh `changeName()`, hasilnya adalah:

   ```text
   Inside the function: Guest
   In main: Andi
   ```

   Nilai `name` di dalam fungsi berubah menjadi `Guest`, tetapi nilai di `main` tetap `Andi`. Hal ini karena Java mengirim salinan nilai ke parameter fungsi. Jadi, parameter dan variabel di `main` merupakan variabel yang berbeda.

### 2.3 Percobaan 3 – Fungsi dengan Nilai Balik

Pada percobaan ini, saya membuat fungsi untuk menghitung total harga pesanan. Fungsi menggunakan tipe data `int` karena hasilnya berupa angka.

```java
public static int calculateTotalPrice25(int menuChoice, int itemCount) {
    int[] itemPrices = {15000, 20000, 22000, 12000, 10000, 18000};
    int totalPrice = itemPrices[menuChoice - 1] * itemCount;
    return totalPrice;
}
```

**Contoh hasil pengujian:** Saya memilih menu nomor 3 (Latte) sebanyak 2 porsi. Harga satu Latte adalah Rp22.000, sehingga totalnya:

`Rp22.000 x 2 = Rp44.000`

**Jawaban pertanyaan:**

1. Tipe nilai balik fungsi adalah `int`. Parameter `menuChoice` berisi nomor menu yang dipilih, sedangkan `itemCount` berisi jumlah pesanan. Fungsi `Menu()` menggunakan `void` karena hanya menampilkan tulisan dan tidak mengembalikan nilai.

2. Jika hasil fungsi tidak disimpan ke variabel, program tetap bisa berjalan, tetapi hasil perhitungannya tidak digunakan. Jika perintah `return` dihapus dari fungsi yang bertipe `int`, program akan error karena fungsi tersebut wajib mengembalikan nilai.

3. Nomor menu yang valid adalah 1 sampai 6. Jika pengguna memasukkan 7 atau 0, program dapat mengalami `ArrayIndexOutOfBoundsException` karena posisi array yang dipanggil tidak tersedia. Untuk mengatasinya, saya menambahkan pengecekan agar nomor menu di luar 1 sampai 6 menampilkan pesan `Menu not available`. Program juga dapat menggunakan perulangan agar pelanggan bisa memesan beberapa jenis menu.

4. Saya membuat fungsi `calculateDiscount()` untuk menghitung diskon. Kode promo `DISCOUNT50` memberi diskon 50%, sedangkan `DISCOUNT30` memberi diskon 30%. Jika pelanggan adalah member, pelanggan mendapat tambahan diskon 10%. Jika kode promo salah, program menampilkan pesan `Invalid promo code`.

### 2.4 Percobaan 4 – Fungsi Varargs

Pada percobaan ini, saya mempelajari `varargs`. Varargs digunakan agar satu fungsi bisa menerima jumlah argument yang berbeda-beda.

Contoh fungsi:

```java
static void listVisitors(String... visitorNames) {
    System.out.println("Visitor Name List:");
    for (String name : visitorNames) {
        System.out.println("- " + name);
    }
}
```

Contoh pemanggilan:

```java
listVisitors("Ali", "Budi", "Citra");
listVisitors("Andi");
listVisitors("Doni", "Eti", "Fahmi", "Galih");
```

**Hasil:** Fungsi dapat menampilkan daftar nama dengan jumlah yang berbeda.

**Jawaban pertanyaan:**

1. `String... visitorNames` berarti fungsi dapat menerima banyak nama, bahkan tidak menerima argument sama sekali. Jika dipanggil tanpa argument, program tetap bisa berjalan dan hanya menampilkan judul daftar pengunjung.

2. Di dalam fungsi, varargs dapat digunakan seperti array. Kita bisa memakai perulangan biasa atau *for-each*. Array juga bisa langsung dikirim sebagai argument ke parameter varargs.

3. Aturan varargs di Java adalah:
   - Varargs harus ditulis sebagai parameter terakhir.
   - Dalam satu deklarasi fungsi hanya boleh ada satu parameter varargs.

4. Fungsi `calculateTotalPurchase(int... prices)` digunakan untuk menjumlahkan semua harga yang dikirim. Fungsi ini dapat diuji dengan satu, tiga, atau lima argument.

### 2.5 Percobaan 5 – Program dengan Fungsi dan Tanpa Fungsi

Pada percobaan ini, saya membuat program untuk menghitung luas persegi panjang dan volume balok.

Rumus yang digunakan:

- Luas persegi panjang = panjang × lebar
- Volume balok = panjang × lebar × tinggi

Contoh fungsi:

```java
static int calculateArea(int length, int width) {
    return length * width;
}

static int calculateVolume(int height, int length, int width) {
    return calculateArea(length, width) * height;
}
```

**Hasil pengujian:** Dengan panjang 4, lebar 3, dan tinggi 5:

- Luas = 4 × 3 = 12
- Volume = 4 × 3 × 5 = 60

Hasil program dengan fungsi dan tanpa fungsi tetap sama.

**Pembahasan:** Menurut saya, penggunaan fungsi lebih praktis karena rumus cukup ditulis satu kali dan bisa dipanggil kembali. Kode juga lebih rapi dan lebih mudah diperbaiki jika ada kesalahan.

---

## 3. Tugas Praktikum

### 3.1 Tugas 1 – Program Bangun Ruang

Saya membuat program `CylinderCone25.java` untuk menghitung beberapa bangun, yaitu:

- Luas lingkaran.
- Volume tabung.
- Luas permukaan tabung.
- Volume kerucut.

Program menggunakan beberapa fungsi agar perhitungan tidak perlu ditulis berulang kali. Program juga memiliki menu pilihan dan dapat meminta input jari-jari serta tinggi dari pengguna.

**Contoh hasil pengujian:**

| Perhitungan | Input | Hasil |
|---|---|---:|
| Luas lingkaran | r = 7 | 153,94 |
| Volume tabung | r = 7, t = 10 | 1.539,38 |
| Luas permukaan tabung | r = 7, t = 10 | 747,70 |
| Volume kerucut | r = 3, t = 4 | 37,70 |

Jika pengguna memasukkan jari-jari atau tinggi kurang dari atau sama dengan 0, program meminta input ulang. Jika pilihan menu tidak tersedia, program menampilkan pesan bahwa pilihan tidak valid.

### 3.2 Tugas 2 – Program Bank Sampah

Saya membuat program `WasteBank25.java` untuk mencatat berat sampah dari beberapa pelanggan.

Fungsi yang digunakan:

- `inputDeposits()` untuk memasukkan berat sampah.
- `displayDeposits()` untuk menampilkan data.
- `totalDeposits()` untuk menghitung total berat.
- `calculateBalance()` untuk menghitung uang yang diterima.
- `topDepositor()` untuk mencari pelanggan dengan setoran paling banyak.

Harga sampah yang digunakan adalah Rp3.000 per kg.

**Contoh hasil pengujian:**

| Pelanggan | Berat Sampah |
|---|---:|
| 1 | 12,5 kg |
| 2 | 8 kg |
| 3 | 20,25 kg |
| 4 | 15 kg |
| **Total** | **55,75 kg** |

Pelanggan nomor 3 memiliki setoran paling banyak, yaitu 20,25 kg. Uang yang diterima pelanggan tersebut adalah 20,25 × Rp3.000 = Rp60.750.

Jika jumlah pelanggan kurang dari 1, program menampilkan pesan bahwa jumlah pelanggan harus minimal 1.

### 3.3 Tugas 3 – Program Rekap Laundry

Saya membuat program `LaundrySummary25.java` untuk menghitung data laundry selama enam hari dengan empat jenis layanan.

Jenis layanan yang digunakan adalah:

- Wash & Dry.
- Wash & Iron.
- Iron Only.
- Express.

Program menggunakan array dua dimensi untuk menyimpan berat laundry setiap layanan pada setiap hari. Fungsi digunakan untuk memasukkan data, menampilkan tabel, menghitung total, mencari layanan paling banyak, mencari hari paling ramai, dan menghitung pendapatan.

**Hasil pengujian:**

| Layanan | Total Berat |
|---|---:|
| Wash & Dry | 100 kg |
| Wash & Iron | 140 kg |
| Iron Only | 48 kg |
| Express | 34 kg |

Layanan dengan berat paling banyak adalah Wash & Iron, yaitu 140 kg. Hari paling ramai adalah Sabtu dengan total 82 kg.

Total pendapatan dari semua layanan adalah **Rp2.368.000**.

Pada bagian (b), program dikembangkan agar jumlah layanan dan jumlah hari bisa dimasukkan oleh pengguna. Jadi, ukuran array tidak harus selalu sama.

---

## 4. Kesimpulan

Dari praktikum Jobsheet 12 ini, saya memahami bahwa fungsi berguna untuk membagi program menjadi beberapa bagian yang lebih sederhana.

Saya juga belajar bahwa fungsi dapat menerima parameter, mengembalikan nilai dengan `return`, dan menerima banyak argument menggunakan varargs. Selain itu, fungsi dapat digunakan kembali sehingga kode menjadi lebih singkat dan mudah dipahami.

Menurut saya, penggunaan fungsi sangat membantu saat membuat program yang memiliki banyak proses perhitungan, seperti program menu kafe, bank sampah, laundry, dan bangun ruang.
