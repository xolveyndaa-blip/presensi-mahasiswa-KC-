# ===============================================
# SISTEM PRESENSI MAHASISWA - DECISION TREE
# Versi Python Tanpa Error
# ===============================================

# Data Mahasiswa
mahasiswa = [
    {"nama": "Andi", "kehadiran": "Tinggi", "tugas": "Lengkap"},
    {"nama": "Budi", "kehadiran": "Rendah", "tugas": "Tidak Lengkap"},
    {"nama": "Citra", "kehadiran": "Tinggi", "tugas": "Tidak Lengkap"},
    {"nama": "Deni", "kehadiran": "Rendah", "tugas": "Lengkap"},
    {"nama": "Ninda", "kehadiran": "Tinggi", "tugas": "Lengkap"}
]

# Fungsi menentukan status
def proses(data):
    if data["kehadiran"] == "Tinggi":
        status = "Aktif"
        nilai = 90
    else:
        status = "Tidak Aktif"
        nilai = 60

    if data["kehadiran"] == "Tinggi" and data["tugas"] == "Lengkap":
        ket = "Mahasiswa Disiplin"
    elif data["kehadiran"] == "Rendah" and data["tugas"] == "Tidak Lengkap":
        ket = "Perlu Pembinaan"
    else:
        ket = "Cukup Baik"

    return status, ket, nilai

# Fungsi tampil data
def tampilkan():
    print("\n" + "="*95)
    print("        SISTEM PRESENSI MAHASASISWA - DECISION TREE")
    print("="*95)

    print("{:<4} {:<12} {:<12} {:<18} {:<15} {:<22} {:<8}".format(
        "No","Nama","Kehadiran","Tugas","Status","Keterangan","Nilai"))

    print("-"*95)

    aktif = 0
    tidak = 0
    disiplin = 0
    total = 0

    for i, data in enumerate(mahasiswa, 1):
        status, ket, nilai = proses(data)

        if status == "Aktif":
            aktif += 1
        else:
            tidak += 1

        if ket == "Mahasiswa Disiplin":
            disiplin += 1

        total += nilai

        print("{:<4} {:<12} {:<12} {:<18} {:<15} {:<22} {:<8}".format(
            i, data["nama"], data["kehadiran"], data["tugas"], status, ket, nilai))

    rata = total / len(mahasiswa)

    print("="*95)
    print("Total Mahasiswa :", len(mahasiswa))
    print("Mahasiswa Aktif :", aktif)
    print("Tidak Aktif     :", tidak)
    print("Disiplin        :", disiplin)
    print("Rata-rata Nilai :", round(rata,2))
    print("="*95)

# Tambah data
def tambah():
    nama = input("Nama: ")
    kehadiran = input("Kehadiran (Tinggi/Rendah): ")
    tugas = input("Tugas (Lengkap/Tidak Lengkap): ")

    mahasiswa.append({
        "nama": nama,
        "kehadiran": kehadiran,
        "tugas": tugas
    })

    print("Data berhasil ditambah.")

# Cari data
def cari():
    keyword = input("Cari Nama: ").lower()

    ditemukan = False

    for data in mahasiswa:
        if keyword in data["nama"].lower():
            status, ket, nilai = proses(data)

            print("\nNama       :", data["nama"])
            print("Kehadiran  :", data["kehadiran"])
            print("Tugas      :", data["tugas"])
            print("Status     :", status)
            print("Keterangan :", ket)
            print("Nilai      :", nilai)

            ditemukan = True

    if not ditemukan:
        print("Data tidak ditemukan.")

# Hapus data
def hapus():
    tampilkan()

    try:
        no = int(input("Nomor data yang dihapus: "))
        mahasiswa.pop(no-1)
        print("Data berhasil dihapus.")
    except:
        print("Input salah.")

# Program utama
while True:
    tampilkan()

    print("MENU")
    print("1. Tambah Data")
    print("2. Cari Data")
    print("3. Hapus Data")
    print("4. Keluar")

    pilih = input("Pilih Menu: ")

    if pilih == "1":
        tambah()
    elif pilih == "2":
        cari()
    elif pilih == "3":
        hapus()
    elif pilih == "4":
        print("Program selesai.")
        break
    else:
        print("Menu tidak tersedia.")
