# Praktikum Sistem Operasi Modul 1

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

nano `kost_slebew.sh`

![image link](Assets/gambar_26.png)

### Langkah kelima

mengisi `kost_slebew.sh`dengan :

```awk
#!/bin/bash

# Persiapan Folder
mkdir -p data rekap log sampah

# =========================
# MODE CRON
# =========================
if [[ "$1" == "--check-tagihan" ]]; then
    awk -F',' '
    $5=="Menunggak" {
        printf "[%s] TAGIHAN: %s (Kamar %s) - Menunggak Rp%s\n",
        strftime("%F %T"), $1, $2, $3
    }
    ' data/penghuni.csv >> log/tagihan.log
    exit 0
fi

# =========================
# HEADER HELPER
# =========================
draw_line() { echo "======================================================="; }

show_header() {
    clear
#!/bin/bash

# Script buat nampilin kebanggaan Kost Slebew
clear

echo "====================================================================="
echo
echo " _  _______   ____ _____   ____  _     _____ ____  _______        __"
echo "| |/ /  _  \ / ___|_   _| / ___|| |   | ____| __ )| ____\ \      / /"
echo "| ' /| | | | \___ \ | |   \___ \| |   |  _| |  _ \|  _|  \ \ /\ / / "
echo "| . \| |_| |  ___) || |    ___) | |___| |___| |_) | |___  \ V  V /  "
echo "|_|\_\_____/ |____/ |_|   |____/|_____|_____|____/|_____|  \_/\_/   "
echo
echo "====================================================================="
echo "             SISTEM MANAJEMEN KOST SLEBEW                  "
    draw_line
echo
}

# =========================
# 1. TAMBAH PENGHUNI
# =========================
tambah_penghuni() {
    clear
    draw_line
    echo "                   TAMBAH PENGHUNI                     "
    draw_line
    read -p "Masukkan Nama: " nama
    read -p "Masukkan Kamar: " kamar

    if grep -q ",$kamar," data/penghuni.csv 2>/dev/null; then
        echo "[!] Kamar $kamar sudah terisi!"
    else
        read -p "Masukkan Harga Sewa: " harga
        read -p "Masukkan Tanggal Masuk (YYYY-MM-DD): " tanggal
        read -p "Masukkan Status Awal (Aktif/Menunggak): " status
 echo "$nama,$kamar,$harga,$tanggal,$status" >> data/penghuni.csv
        echo -e "\n[✓] Penghuni \"$nama\" berhasil ditambahkan ke Kamar $kamar dengan status $status."
    fi
    echo -e "\nTekan [ENTER] untuk kembali ke menu..."
    read
}

# =========================
# 2. HAPUS PENGHUNI
# =========================
hapus_penghuni() {
    clear
    draw_line
    echo "                   HAPUS PENGHUNI                      "
    draw_line
    read -p "Masukkan nama penghuni yang akan dihapus: " nama

    if grep -q "^$nama," data/penghuni.csv 2>/dev/null; then
        # Arsipkan ke sampah
        grep "^$nama," data/penghuni.csv >> sampah/history_hapus.csv
        # Hapus dari data utama
        grep -v "^$nama," data/penghuni.csv > data/temp.csv && mv data/temp.csv data/penghuni.csv
        echo -e "\n[✓] Data penghuni \"$nama\" berhasil diarsipkan ke sampah/history_hapus.csv dan dihapus dari sistem."
    else
        echo -e "\n[!] Nama penghuni tidak ditemukan."
    fi
    echo -e "\nTekan [ENTER] untuk kembali ke menu..."
    read
}

s# =========================
# 3. TAMPILKAN DAFTAR
# =========================
tampilkan() {
    clear
    draw_line
    echo "              DAFTAR PENGHUNI KOST SLEBEW              "
    draw_line
    printf "%-3s | %-12s | %-6s | %-12s | %-10s\n" "No" "Nama" "Kamar" "Harga Sewa" "Status"
    echo "-------------------------------------------------------"

    if [ ! -s data/penghuni.csv ]; then
        echo "                (Data Kosong)                          "
    else
        awk -F',' '
        {
            printf "%-3d | %-12s | %-6s | Rp%-10s | %-10s\n", NR, $1, $2, $3, $5
            total++; if($5=="Aktif") a++; else if($5=="Menunggak") m++
        }
        END {
            print "-------------------------------------------------------"
            printf "Total: %d  penghuni | Aktif: %d | Menunggak: %d\n", total, a+0, m+0
        }' data/penghuni.csv
    fi
    draw_line
    echo -e "\nTekan [ENTER] untuk kembali ke menu..."
    read
}

# =========================
# 4. UPDATE STATUS
# =========================
update_status() {
    clear
    echo "                   UPDATE STATUS                       "
    draw_line
    read -p "Masukkan Nama Penghuni: " nama
    read -p "Masukkan Status Baru (Aktif/Menunggak): " status

    if grep -q "^$nama," data/penghuni.csv; then
        awk -F',' -v n="$nama" -v s="$status" 'BEGIN{OFS=","} {if($1==n) $5=s; print $0}' data/penghuni.csv > data/temp.csv>
        echo -e "\n[✓] Status $nama berhasil diubah menjadi: $status"
    else
        echo -e "\n[!] Nama tidak ditemukan."
    fi
    echo -e "\nTekan [ENTER] untuk kembali ke menu..."
    read
}

# =========================
# 5. LAPORAN KEUANGAN
# =========================
laporan() {
    clear
    draw_line
    echo "              LAPORAN KEUANGAN KOST SLEBEW             "
    draw_line
    awk -F',' '
    {
        kamar++
        if($5=="Aktif") aktif+=$3
        else { nunggak+=$3; list=list "    - " $1 " (Kamar " $2 ")\n" }
 read -p "Pilih [1-4]: " c
        case $c in
            1)
                echo -e "\n--- Daftar Cron Job Pengingat Tagihan ---"
                crontab -l 2>/dev/null | grep "kost_slebew.sh" || echo "(Tidak ada cron aktif)"
                echo -e "\nTekan [ENTER] untuk kembali ke menu..." ; read ;;
            2)
                read -p "Masukkan Jam (0-23): " hh
                read -p "Masukkan Menit (0-59): " mm
                (crontab -l 2>/dev/null | grep -v "kost_slebew.sh"; \
                 echo "$mm $hh * * * $(pwd)/kost_slebew.sh --check-tagihan") | crontab -
                echo -e "\n[✓] Cron job berhasil didaftarkan pada jam $hh:$mm."
                sleep 1 ;;
            3)
                crontab -l 2>/dev/null | grep -v "kost_slebew.sh" | crontab -
                echo -e "\n[✓] Cron job pengingat tagihan berhasil dihapus."
                echo -e "\nTekan [ENTER] untuk kembali ke menu..." ; read ;;
            4) break ;;
        esac
    done
}

# =========================
# MENU UTAMA
# =========================
while true; do
    show_header
    echo " ID | OPTION"
    echo "-------------------------------------------------------"
    echo "  1 | Tambah Penghuni Baru"
    echo "  2 | Hapus Penghuni"
    echo "  3 | Tampilkan Daftar Penghuni"
    echo "  4 | Update Status Penghuni"
    echo "  5 | Cetak Laporan Keuangan"
    echo "  6 | Kelola Cron (Pengingat Tagihan)"
    echo "  7 | Exit Program"
    draw_line
    read -p "Enter option [1-7]: " pilih

    case $pilih in
        1) tambah_penghuni ;;
        2) hapus_penghuni ;;
        3) tampilkan ;;
        4) update_status ;;
        5) laporan ;;
        6) kelola_cron ;;
        7) exit 0 ;;
        *) echo "Pilihan salah!"; sleep 1 ;;
    esac
done
```


![image link](Assets/gambar_18.png)

![image link](Assets/gambar_19.png)

![image link](Assets/gambar_20.png)

![image link](Assets/gambar_21.png)

![image link](Assets/gambar_22.png)

![image link](Assets/gambar_23.png)

## problem
pada soal ini menurut saya problemnya ada di pemahaman praktikan yang masih minim dalam pengerjaan soal, tidak seperti soal 1 yang mirip latihan 1 praktikum, soal ini agak beda, jadi membutuhkan bantuan ai

## Perintah
perintah perintah yang terdapat di soal ini : 

beberapa perintah Linux seperti `read` untuk input pengguna, `echo` untuk output, `awk` untuk pengolahan data CSV, `grep` untuk pencarian data, dan `sed` untuk manipulasi file. selain itu digunakan juga `crontab` untuk automasi, serta struktur `while` dan `case` untuk membangun menu interaktif.

## Hasil output

![image link](Assets/gambar_27.png)

[GPT](https://chatgpt.com/share/69c3d229-1f94-8323-a3b7-cc6a0dc89710)


