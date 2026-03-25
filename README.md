# Sisop

Nama : Jude Athala Yazid Sari 

NRP : 098

Departemen : Teknologi Informasi

# Soal 1

## Penjelasan soal

pada soal 1 modul 1 praktikum kali ini diminta untuk mensorting data penumpang menggunakan linux dengan command dasar yang ada, soal ini mirip dengan soal latihan yang diberikan asisten sebelumnya yang dimana diberikan data dan kita diminta untuk mengklasifikasikan. kali ini kita menggunakan beberapa perintah seperti `awk`, `mkdir`, `ls`, `cd`, dan `nano`. 

## Berikut langkah langkah pengerjaan soal:


### Langkah pertama

`mkdir` ini digunakan untuk membuat direktori soal_1 

![image link](Assets/gambar_1.png)


### Langkah ketiga

`cd soal_1` perintah untuk masuk ke direktori soal_!


![image link](Assets/gambar_2.png)


### Langkah ketiga

`wget -O link data` ini digunakan untuk mendownload data yang ingin dimasukan ke dalam soal

![image link](Assets/gambar_3.png)


### Langkah keempat

`nano KANJ.sh` ini digunakan untuk mengisi direktori KANJ.sh

![image link](Assets/gambar_4.png)



```awk
BEGIN { # memulai sebuah file
    FS = "," # memisahkan kolom

    # mapping kolom (ubah kalau struktur CSV beda)
    Nama    = 1 # ada di kolom ke 1
    Usia    = 2 # ada di kolom ke 2
    Kelas   = 3 # ada di kolom ke 3
    Gerbong = 4 # ada di kolom ke 4

    # ambil parameter terakhir sebagai pilihan
    pilih = ARGV[ARGC-1]
    delete ARGV[ARGC-1]

    # cek validitas input
    if (pilih !~ /^[a-e]$/) {
        print "Pilihan tidak valid (gunakan a-e)"
        exit
    }

    # variabel awal
    totalData   = 0
    totalUsia   = 0
    maxUmur     = -1
    namaMax     = ""
    jumlahBiz   = 0
}

NR > 1 {
    gsub(/\r$/, "")

    n = $Nama
    u = $Usia + 0
    k = $Kelas
    g = $Gerbong

    # mode A → hitung semua
    if (pilih == "a") {
        totalData++
    }

    # mode B → gerbong unik
    else if (pilih == "b") {
        if (g != "" && !(g in dataGerbong)) {
            dataGerbong[g] = 1
        }
    }

    # mode C → usia tertua
    else if (pilih == "c") {
        if (u > maxUmur) {
            maxUmur = u
            namaMax = n
        }
    }

    # mode D → rata-rata
    else if (pilih == "d") {
        totalUsia += u
        totalData++
    }

    # mode E → business class
    else if (pilih == "e") {
        if (k ~ /Business/) {
            jumlahBiz++
        }
    }
}

END {
    if (pilih == "a") {
        print "Jumlah seluruh penumpang KANJ adalah " totalData " orang"
    }

    else if (pilih == "b") {
        banyak = 0
        for (x in dataGerbong) banyak++
        print "Jumlah gerbong penumpang KANJ adalah " banyak
    }

    else if (pilih == "c") {
        print namaMax " adalah penumpang kereta tertua dengan usia " maxUmur " tahun"
    }

    else if (pilih == "d") {
        if (totalData > 0) {
            avg = totalUsia / totalData
            printf "Rata-rata usia penumpang adalah %.0f tahun\n", avg
        } else {
            print "Rata-rata usia penumpang adalah 0 tahun"
        }
    }

    else if (pilih == "e") {
        print "Jumlah penumpang business class ada " jumlahBiz " orang"
    }
}
```
### Langkah kelima

`ls` dalam direktori soal_1 ini digunakan untuk mengetahui ada apa saja di dalam direktori tersebut

![image link](Assets/gambar_5.png)


### Langkah keenam

`awk -f KANJ.sh passenger.csv a` ini digunakan untuk mengetahui berapa banyak jumlah penumpangnya

`awk -f KANJ.sh passenger.csv b` ini digunakan untuk mengetahui ada berapa total gerbong dari kereta KANJ.sh tersebut

`awk -f KANJ.sh passenger.csv c` ini digunakan untuk mengetahui siapa penumpang tertua di dalam perjalan tersebut

`awk -f KANJ.sh passenger.csv d` ini digunakan untuk mengetahui rata rata penumpang tertua di dalam perjalan tersebut

`awk -f KANJ.sh passenger.csv e` ini digunakan untuk mengetahui berapa banyak penumpang kelas bisnis yang ada di perjalanan tersebut

`awk -f KANJ.sh passenger.csv l` ini digunakan untuk mengetest apakah sesuai jika ada yang diluar dari opsi (a/b/c/d/e)

`awk -f KANJ.sh passenger.csv z` ini digunakan untuk mengetest sekali lagi apakah sesuai jika ada yang diluar dari opsi (a/b/c/d/e)



![image link](Assets/gambar_6.png)


### langkah ketujuh

`tree` berfungsi untuk menampilkan secara keseluruhan struktur folder yang ada

![image link](Assets/gambar_7.png)

# Problem

pada saat pengerjaan soal 1 ada kejadian yang dimana masih ada output yang error seperti hasil rata rata asih 0 ataupun penumpang kelas bisnis masih 0

# Perintah yang ada di dalam soal_1

`awk` ini perintah untuk membaca dan mengolah teks perbaris


`nano` untuk membuat sekaligus masuk ke direktori itu untuk dapat mengubah / editing


`cd` atau change direktori untuk berpindah ke direktori yang kita inginkan


`ls` untuk menampilkan daftar dari semua yang telah tercantum


`tree` untuk visualisasi struktur folder dan file

# Hasil output

Terdapat data yang ada seperti : 

total penumpang sebanyal 208

total gerbong ada 4

penumpang tertua : "jaja mihardja 85 tahun"

rata rata usia penumpang : 38 tahun

banyak penumpang kelas bisnis : 74




![image link](Assets/gambar_6.png)


[GPT](https://chatgpt.com/share/69c34b0f-02f0-8324-a2c4-181078253407)


# Soal 3

## Penjelasan soal 3

pada soal ini kita diminta untuk membantu mas amba dalam menyelesaikan tugas yang diberikan oleh pamannya dalam menjaga kost yang berisi puluhan kamar yang dinamai "kos slebew", dalam linux kita mengerjakan soal berbasis bash script ini kita menggunakan awk untuk membantu mengolah data.csv dan cron job untuk menjalankan perintah otomatis.

## Berikut langkah langkah sebelum pengerjaan soal

####
1. Melihat petunjuk dalam soal yang dimana sudah diberi clue terkait isi isi apa saja yang akan ada dalam program tersebut.

###
2. Dalam pengerjaan soal ini mirip dengan soal nomor 1 tetapi secara UI agak lebih rumit karena ada tampilan yang baru

## tahap pengerjaan soal

### Langkah pertama

`mkdir -p soal_3` untuk mulai  membuat direktori soal_3 yang akan diisi kelak

![image link](Assets/gambar_8.png)

### Langkah kedua

`cd soal_3` untuk masuk ke dalam direktori "soal_3"

![image link](Assets/gambar_9.png)

### Langkah ketiga

membuat inisialisasi struktur dari program kost an mas Amba

`touch kost_slebew.sh` 
`touch data/penghuni.csv` 
`touch log/tagihan.log` 
`touch rekap/laporan_bulanan.txt` 
`touch sampah/history_hapus.csv`
`tree`untuk memunculkan direktori apa saja yang sudah tersedia dengan visualisasi terstruktur berbentuk pohon

![image link](Assets/gambar_10.png)

![image link](Assets/gambar_11.png)

![image link](Assets/gambar_12.png)

![image link](Assets/gambar_13.png)

![image link](Assets/gambar_14.png)

![image link](Assets/gambar_15.png)

![image link](Assets/gambar_16.png)

### Langkah keempat

nano
