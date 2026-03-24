```awk
BEGIN {
    FS = ","

    # mapping kolom (ubah kalau struktur CSV beda)
    idxNama    = 1
    idxUsia    = 2
    idxKelas   = 3
    idxGerbong = 4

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

    n = $idxNama
    u = $idxUsia + 0
    k = $idxKelas
    g = $idxGerbong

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
