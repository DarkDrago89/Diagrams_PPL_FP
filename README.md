# Sequence Diagram UC01–UC17 (PlantUML)

## Aturan yang Berlaku di Semua Diagram

- `hide footbox` — participant hanya muncul di atas
- Stereotip: `actor`, `boundary` (UI), `control` (Controller), `entity` (tabel/service spesifik)
- Tidak ada participant parent `:User` — langsung `:PenggunaJasa` dan `:MitraCleaner` dipisah dengan `alt`
- Nama fungsi: kata kerja + objek, ringkas, unik per fungsi
- Penomoran message berurutan di setiap diagram
- `->` untuk panggilan, `-->` untuk balasan (reply)
- Guard condition dalam kurung siku `[...]`
- Seluruh diagram diberi `mainframe UC..: Nama Use Case` sehingga muncul border di sisi terluar dengan nama use case pada label pentagon/trapesium di pojok kiri atas (notasi standar sequence diagram, sesuai dukungan resmi PlantUML untuk frame pada sequence diagram)

---

## UC01: Melakukan Registrasi

```plantuml
@startuml UC01_Melakukan_Registrasi

mainframe UC01: Melakukan Registrasi

actor CalonPengguna

boundary ":RegistrasiUI" as RegistrasiUI
control ":UserController" as UserController
entity ":PenggunaJasa" as PenggunaJasa
entity ":MitraCleaner" as MitraCleaner
entity ":Notifikasi" as Notifikasi

hide footbox

CalonPengguna -> RegistrasiUI : 1 pilihMenuRegistrasi()
CalonPengguna -> RegistrasiUI : 2 isiFormRegistrasi(nama, email, password, role)
CalonPengguna -> RegistrasiUI : 3 tekanTombolDaftar()
RegistrasiUI -> UserController : 4 prosesRegistrasi(dataRegistrasi)
UserController -> UserController : 5 validasiData(dataRegistrasi)

alt [Validasi Gagal - email sudah dipakai atau data tidak lengkap]
    UserController --> RegistrasiUI : 6 statusValidasiGagal()
    RegistrasiUI --> CalonPengguna : 7 tampilkanPesanError()
    note over CalonPengguna, RegistrasiUI : Kembali ke langkah 2\n(isi ulang form registrasi)
else [Validasi Berhasil]
    alt [role = Pengguna Jasa]
        UserController -> PenggunaJasa : 6 simpanDataPenggunaJasa(dataRegistrasi)
        PenggunaJasa --> UserController : 7 akunPenggunaJasa
    else [role = Mitra Cleaner]
        UserController -> MitraCleaner : 8 simpanDataMitraCleaner(dataRegistrasi)
        MitraCleaner --> UserController : 9 akunMitraCleaner
    end
    UserController -> Notifikasi : 10 kirimNotifikasi()
    Notifikasi --> UserController : 11 notifikasiTerkirim
    UserController --> RegistrasiUI : 12 statusRegistrasiBerhasil()
    RegistrasiUI -> RegistrasiUI : 13 susunTampilanBerhasil()
    RegistrasiUI --> CalonPengguna : 14 tampilkanPesanRegistrasiBerhasil()
end

@enduml
```

---

## UC02: Mengelola Profil Diri

```plantuml
@startuml UC02_Mengelola_Profil_Diri

mainframe UC02: Mengelola Profil Diri

actor Pengguna

boundary ":ProfilUI" as ProfilUI
control ":ProfilController" as ProfilController
entity ":PenggunaJasa" as PenggunaJasa
entity ":MitraCleaner" as MitraCleaner

hide footbox

Pengguna -> ProfilUI : 1 pilihMenuProfil()
ProfilUI -> ProfilController : 2 ambilDataProfil()
ProfilController --> ProfilUI : 3 dataProfil
ProfilUI --> Pengguna : 4 tampilkanProfilPengguna()
Pengguna -> ProfilUI : 5 tekanEditProfil()
ProfilUI --> Pengguna : 6 tampilkanFormPerubahanData()
Pengguna -> ProfilUI : 7 isiFormPerubahanData(dataBaru)
ProfilUI -> ProfilController : 8 prosesPerubahanData(dataBaru)
ProfilController -> ProfilController : 9 validasiData(dataBaru)

alt [Validasi Gagal]
    ProfilController --> ProfilUI : 10 statusValidasiGagal()
    ProfilUI --> Pengguna : 11 tampilkanPesanDataTidakValid()
    note over Pengguna, ProfilUI : Kembali ke langkah 7\n(isi ulang form perubahan data)
else [Validasi Berhasil]
    alt [role = Pengguna Jasa]
        ProfilController -> PenggunaJasa : 10 perbaruiDataPenggunaJasa(dataBaru)
        PenggunaJasa --> ProfilController : 11 dataPenggunaJasaTersimpan
    else [role = Mitra Cleaner]
        ProfilController -> MitraCleaner : 12 perbaruiDataMitraCleaner(dataBaru)
        MitraCleaner --> ProfilController : 13 dataMitraCleanerTersimpan
    end
    ProfilController --> ProfilUI : 14 statusBerhasil()
    ProfilUI --> Pengguna : 15 tampilkanPesanProfilDiperbarui()
end

@enduml
```

---

## UC03: Melakukan Pemesanan (Parent)

```plantuml
@startuml UC03_Melakukan_Pemesanan

mainframe UC03: Melakukan Pemesanan

actor PenggunaJasa as Aktor

boundary ":PemesananUI" as PemesananUI
control ":PemesananController" as PemesananController
entity ":Pesanan" as Pesanan
entity ":Tagihan" as Tagihan

hide footbox

Aktor -> PemesananUI : 1 tekanPesanSekarang()

ref over PemesananUI, PemesananController : UC03.1 Memilih Layanan yang Diinginkan

ref over PemesananUI, PemesananController : UC03.2 Memilih Jenis Ruangan

ref over PemesananUI, PemesananController : UC03.3 Memilih Waktu Pembersihan

PemesananUI -> PemesananController : 2 prosesPemesanan(dataPesanan)
PemesananController -> PemesananController : 3 cekKetersediaanJadwal(waktu)

alt [Jadwal Tidak Tersedia]
    PemesananController --> PemesananUI : 4 statusJadwalPenuh()
    PemesananUI --> Aktor : 5 tampilkanPesanJadwalTidakTersedia()
    note over Aktor, PemesananUI : Kembali ke UC03.3\n(isi ulang alamat dan waktu)
else [Jadwal Tersedia]
    PemesananController -> Pesanan : 4 simpanPesanan(dataPesanan)
    Pesanan --> PemesananController : 5 idPesanan
    PemesananController -> Tagihan : 6 buatTagihan(idPesanan)
    Tagihan --> PemesananController : 7 lembarTagihan
    PemesananController --> PemesananUI : 8 statusBerhasil(lembarTagihan)
    PemesananUI --> Aktor : 9 tampilkanLembarTagihan()
end

@enduml
```

---

## UC03.1: Memilih Layanan yang Diinginkan

```plantuml
@startuml UC03.1_Memilih_Layanan

mainframe UC03.1: Memilih Layanan yang Diinginkan

actor PenggunaJasa as Aktor

boundary ":PemesananUI" as PemesananUI
control ":PemesananController" as PemesananController
entity ":Layanan" as Layanan

hide footbox

PemesananUI -> PemesananController : 1 ambilDaftarLayanan()
PemesananController -> Layanan : 2 getLayananTersedia()
Layanan --> PemesananController : 3 daftarLayanan
PemesananController --> PemesananUI : 4 daftarLayanan
PemesananUI --> Aktor : 5 tampilkanPilihanLayanan()
Aktor -> PemesananUI : 6 pilihLayanan(layanan)

@enduml
```

---

## UC03.2: Memilih Jenis Ruangan

```plantuml
@startuml UC03.2_Memilih_Jenis_Ruangan

mainframe UC03.2: Memilih Jenis Ruangan

actor PenggunaJasa as Aktor

boundary ":PemesananUI" as PemesananUI
control ":PemesananController" as PemesananController
entity ":Ruangan" as Ruangan

hide footbox

PemesananUI -> PemesananController : 1 ambilJenisRuangan()
PemesananController -> Ruangan : 2 getJenisRuangan()
Ruangan --> PemesananController : 3 daftarRuangan
PemesananController --> PemesananUI : 4 daftarRuangan
PemesananUI --> Aktor : 5 tampilkanMenuRuangan()
Aktor -> PemesananUI : 6 pilihRuangan(ruangan)

@enduml
```

---

## UC03.3: Memilih Waktu Pembersihan

```plantuml
@startuml UC03.3_Memilih_Waktu_Pembersihan

mainframe UC03.3: Memilih Waktu Pembersihan

actor PenggunaJasa as Aktor

boundary ":PemesananUI" as PemesananUI
control ":PemesananController" as PemesananController

hide footbox

PemesananUI --> Aktor : 1 tampilkanFormFinal()
Aktor -> PemesananUI : 2 isiAlamatDanWaktu(alamat, waktu)
PemesananUI -> PemesananController : 3 submitFormFinal(alamat, waktu)
PemesananController --> PemesananUI : 4 dataWaktuDiterima

@enduml
```

---

## UC04: Melakukan Pembayaran

```plantuml
@startuml UC04_Melakukan_Pembayaran

mainframe UC04: Melakukan Pembayaran

actor PenggunaJasa as Aktor

boundary ":PembayaranUI" as PembayaranUI
control ":PembayaranController" as PembayaranController
entity ":Pesanan" as Pesanan
entity ":Pembayaran" as Pembayaran
entity ":Notifikasi" as Notifikasi

hide footbox

Aktor -> PembayaranUI : 1 bukaLembarTagihan()
PembayaranUI --> Aktor : 2 tampilkanMetodePembayaran()
Aktor -> PembayaranUI : 3 pilihMetodePembayaran(metode)
PembayaranUI -> PembayaranController : 4 prosesPembayaran(metode)

alt [metode = M-Banking]
    PembayaranController -> Pembayaran : 5 buatTransaksiMBanking()
    Pembayaran --> PembayaranController : 6 nomorRekeningDanNominal
    PembayaranController --> PembayaranUI : 7 tampilkanRekeningTujuan()
    PembayaranUI --> Aktor : 8 tampilkanNomorRekeningDanNominal()
    Aktor -> PembayaranUI : 9 konfirmasiTransferMBanking()
    PembayaranUI -> PembayaranController : 10 terimaKonfirmasiBank()
else [metode = E-Wallet]
    PembayaranController -> Pembayaran : 11 buatTransaksiEWallet()
    Pembayaran --> PembayaranController : 12 qrCodeDanNominal
    PembayaranController --> PembayaranUI : 13 tampilkanQRCode()
    PembayaranUI --> Aktor : 14 tampilkanQRCodeDanNominal()
    Aktor -> PembayaranUI : 15 scanDanKonfirmasiEWallet()
    PembayaranUI -> PembayaranController : 16 terimaKonfirmasiEWallet()
end

PembayaranController -> PembayaranController : 17 verifikasiPembayaran()

alt [Verifikasi Gagal]
    PembayaranController --> PembayaranUI : 18 statusPembayaranGagal()
    PembayaranUI --> Aktor : 19 tampilkanPesanPembayaranGagal()
    note over Aktor, PembayaranUI : Kembali ke langkah 3\n(coba kembali atau ganti metode)
else [Verifikasi Berhasil]
    PembayaranController -> Pesanan : 18 perbaruiStatusDibayar(idPesanan)
    Pesanan --> PembayaranController : 19 statusTersimpan
    PembayaranController -> Notifikasi : 20 kirimNotifikasi()
    Notifikasi --> PembayaranController : 21 notifikasiTerkirim
    PembayaranController --> PembayaranUI : 22 statusBerhasil()
    PembayaranUI --> Aktor : 23 tampilkanPesanPembayaranBerhasil()
end

@enduml
```

---

## UC05: Melihat Status Order

```plantuml
@startuml UC05_Melihat_Status_Order

mainframe UC05: Melihat Status Order

actor PenggunaJasa as Aktor

boundary ":StatusOrderUI" as StatusOrderUI
control ":OrderController" as OrderController
entity ":Pesanan" as Pesanan
entity ":MitraCleaner" as MitraCleaner

hide footbox

Aktor -> StatusOrderUI : 1 pilihMenuStatusOrder()
StatusOrderUI -> OrderController : 2 ambilOrderAktif()
OrderController -> Pesanan : 3 getOrderAktif(idPengguna)
Pesanan --> OrderController : 4 daftarOrderAktif

alt [Tidak Ada Order Aktif]
    OrderController --> StatusOrderUI : 5 statusKosong()
    StatusOrderUI --> Aktor : 6 tampilkanPesanTidakAdaOrderAktif()
else [Ada Order Aktif]
    OrderController --> StatusOrderUI : 5 daftarOrderAktif
    StatusOrderUI --> Aktor : 6 tampilkanDaftarOrderAktif()
    Aktor -> StatusOrderUI : 7 pilihOrder(idOrder)
    StatusOrderUI -> OrderController : 8 ambilDetailStatus(idOrder)
    OrderController -> Pesanan : 9 getDetailStatus(idOrder)
    Pesanan --> OrderController : 10 detailStatus
    OrderController -> MitraCleaner : 11 getInfoMitra(idMitra)
    MitraCleaner --> OrderController : 12 infoMitra
    OrderController --> StatusOrderUI : 13 detailStatusDanMitra
    StatusOrderUI --> Aktor : 14 tampilkanDetailStatusOrder()
end

@enduml
```

---

## UC06: Melakukan Komunikasi

```plantuml
@startuml UC06_Melakukan_Komunikasi

mainframe UC06: Melakukan Komunikasi

actor PenggunaJasa as PenggunaJasa
actor MitraCleaner as MitraCleaner

boundary ":ChatUI" as ChatUI
control ":ChatController" as ChatController
entity ":Pesan" as Pesan
entity ":Notifikasi" as Notifikasi

hide footbox

alt [Aktor = Pengguna Jasa]
    PenggunaJasa -> ChatUI : 1 bukaFiturChat()
else [Aktor = Mitra Cleaner]
    MitraCleaner -> ChatUI : 1 bukaFiturChat()
end

ChatUI -> ChatController : 2 ambilRiwayatChat(idOrder)
ChatController -> Pesan : 3 getRiwayatPesan(idOrder)
Pesan --> ChatController : 4 riwayatPesan
ChatController --> ChatUI : 5 riwayatPesan
ChatUI --> PenggunaJasa : 6 tampilkanRiwayatChat()

PenggunaJasa -> ChatUI : 7 ketikPesan(isiPesan)
PenggunaJasa -> ChatUI : 8 tekanTombolKirim()
ChatUI -> ChatController : 9 kirimPesan(isiPesan)
ChatController -> ChatController : 10 cekKoneksi()

alt [Koneksi Terputus]
    ChatController --> ChatUI : 11 statusGagalTerkirim()
    ChatUI --> PenggunaJasa : 12 tampilkanStatusGagalTerkirim()
    note over PenggunaJasa, ChatUI : Coba kirim ulang setelah\nkoneksi kembali
else [Koneksi Tersedia]
    ChatController -> Pesan : 11 simpanPesan(isiPesan)
    Pesan --> ChatController : 12 pesanTersimpan
    ChatController -> Notifikasi : 13 kirimNotifikasi()
    Notifikasi --> MitraCleaner : 14 notifikasiPesanBaru()
    ChatController --> ChatUI : 15 statusTerkirim()
    ChatUI --> PenggunaJasa : 16 tampilkanPesanTerkirim()
end

@enduml
```

---

## UC07: Melihat Riwayat Order

```plantuml
@startuml UC07_Melihat_Riwayat_Order

mainframe UC07: Melihat Riwayat Order

actor PenggunaJasa as Aktor

boundary ":RiwayatOrderUI" as RiwayatOrderUI
control ":OrderController" as OrderController
entity ":Pesanan" as Pesanan

hide footbox

Aktor -> RiwayatOrderUI : 1 pilihMenuRiwayatOrder()
RiwayatOrderUI -> OrderController : 2 ambilRiwayatOrder(idPengguna)
OrderController -> Pesanan : 3 getOrderSelesaiAtauDibatalkan(idPengguna)
Pesanan --> OrderController : 4 daftarRiwayatOrder

alt [Belum Ada Riwayat]
    OrderController --> RiwayatOrderUI : 5 statusKosong()
    RiwayatOrderUI --> Aktor : 6 tampilkanPesanBelumAdaRiwayat()
else [Ada Riwayat]
    OrderController --> RiwayatOrderUI : 5 daftarRiwayatOrder
    RiwayatOrderUI --> Aktor : 6 tampilkanDaftarRiwayatOrder()
    Aktor -> RiwayatOrderUI : 7 pilihOrder(idOrder)
    RiwayatOrderUI -> OrderController : 8 ambilDetailRiwayat(idOrder)
    OrderController -> Pesanan : 9 getDetailOrder(idOrder)
    Pesanan --> OrderController : 10 detailOrder
    OrderController --> RiwayatOrderUI : 11 detailOrder
    RiwayatOrderUI --> Aktor : 12 tampilkanDetailRiwayatOrder()
end

@enduml
```

---

## UC08: Memberikan Ulasan

```plantuml
@startuml UC08_Memberikan_Ulasan

mainframe UC08: Memberikan Ulasan

actor PenggunaJasa as Aktor

boundary ":UlasanUI" as UlasanUI
control ":UlasanController" as UlasanController
entity ":Pesanan" as Pesanan
entity ":Ulasan" as Ulasan
entity ":MitraCleaner" as MitraCleaner

hide footbox

Aktor -> UlasanUI : 1 bukaMenuRiwayatOrder()
UlasanUI -> UlasanController : 2 ambilOrderSelesai(idPengguna)
UlasanController -> Pesanan : 3 getOrderSelesai(idPengguna)
Pesanan --> UlasanController : 4 daftarOrderSelesai
UlasanController --> UlasanUI : 5 daftarOrderSelesai
UlasanUI --> Aktor : 6 tampilkanDaftarOrderSelesai()
Aktor -> UlasanUI : 7 pilihOrder(idOrder)
Aktor -> UlasanUI : 8 tekanBeriUlasan()
UlasanUI --> Aktor : 9 tampilkanFormUlasan()
Aktor -> UlasanUI : 10 isiRatingDanKomentar(rating, komentar)
Aktor -> UlasanUI : 11 tekanKirimUlasan()
UlasanUI -> UlasanController : 12 prosesUlasan(rating, komentar)
UlasanController -> UlasanController : 13 validasiInput(rating)

alt [Rating Belum Dipilih]
    UlasanController --> UlasanUI : 14 statusValidasiGagal()
    UlasanUI --> Aktor : 15 tampilkanPesanPilihRating()
    note over Aktor, UlasanUI : Kembali ke langkah 10\n(lengkapi form ulasan)
else [Validasi Berhasil]
    UlasanController -> Ulasan : 14 simpanUlasan(rating, komentar)
    Ulasan --> UlasanController : 15 ulasanTersimpan
    UlasanController -> MitraCleaner : 16 perbaruiRatingMitra(idMitra)
    MitraCleaner --> UlasanController : 17 ratingDiperbarui
    UlasanController --> UlasanUI : 18 statusBerhasil()
    UlasanUI --> Aktor : 19 tampilkanPesanUlasanBerhasilDikirim()
end

@enduml
```

---

## UC09: Melakukan Verifikasi Berkas

```plantuml
@startuml UC09_Verifikasi_Berkas

mainframe UC09: Melakukan Verifikasi Berkas

actor MitraCleaner as Aktor

boundary ":VerifikasiBerkasUI" as VerifikasiBerkasUI
control ":BerkasController" as BerkasController
entity ":Dokumen" as Dokumen
entity ":MitraCleaner" as MitraCleaner

hide footbox

Aktor -> VerifikasiBerkasUI : 1 pilihMenuVerifikasiBerkas()
VerifikasiBerkasUI --> Aktor : 2 tampilkanFormUnggahDokumen()
Aktor -> VerifikasiBerkasUI : 3 unggahDokumen(file)
Aktor -> VerifikasiBerkasUI : 4 tekanTombolSubmit()
VerifikasiBerkasUI -> BerkasController : 5 prosesUnggahDokumen(file)
BerkasController -> BerkasController : 6 validasiDokumen(file)

alt [Validasi Gagal - ukuran atau format file]
    BerkasController --> VerifikasiBerkasUI : 7 statusValidasiGagal()
    VerifikasiBerkasUI --> Aktor : 8 tampilkanPesanErrorFile()
    note over Aktor, VerifikasiBerkasUI : Kembali ke langkah 3\n(unggah file ulang)
else [Validasi Berhasil]
    BerkasController -> Dokumen : 7 simpanDokumen(file)
    Dokumen --> BerkasController : 8 dokumenTersimpan
    BerkasController -> MitraCleaner : 9 perbaruiStatusPengajuan()
    MitraCleaner --> BerkasController : 10 statusMenungguVerifikasi
    BerkasController --> VerifikasiBerkasUI : 11 statusBerhasil()
    VerifikasiBerkasUI --> Aktor : 12 tampilkanStatusMenungguVerifikasi()
end

@enduml
```

---

## UC10: Melakukan Verifikasi Pesanan Baru

```plantuml
@startuml UC10_Verifikasi_Pesanan_Baru

mainframe UC10: Melakukan Verifikasi Pesanan Baru

actor MitraCleaner as Aktor

boundary ":PesananBaruUI" as PesananBaruUI
control ":VerifikasiPesananController" as VerifikasiPesananController
entity ":Pesanan" as Pesanan
entity ":MitraCleaner" as MitraCleaner
entity ":Notifikasi" as Notifikasi

hide footbox

VerifikasiPesananController -> Notifikasi : 1 kirimNotifikasiPesananBaru()
Notifikasi --> PesananBaruUI : 2 notifikasiPesananBaru
PesananBaruUI --> Aktor : 3 tampilkanNotifikasiPesananBaru()
Aktor -> PesananBaruUI : 4 bukaDetailPesanan()
PesananBaruUI -> VerifikasiPesananController : 5 ambilDetailPesanan(idPesanan)
VerifikasiPesananController -> Pesanan : 6 getDetailPesanan(idPesanan)
Pesanan --> VerifikasiPesananController : 7 detailPesanan
VerifikasiPesananController --> PesananBaruUI : 8 detailPesanan
PesananBaruUI --> Aktor : 9 tampilkanFormDetailPesanan()

alt [Terima Pesanan]
    Aktor -> PesananBaruUI : 10 tekanTerimaPesanan()
    PesananBaruUI -> VerifikasiPesananController : 11 prosesTerimaPesanan(idPesanan)
    VerifikasiPesananController -> Pesanan : 12 perbaruiStatusDiterima(idPesanan)
    Pesanan --> VerifikasiPesananController : 13 statusDiterima
    VerifikasiPesananController -> Notifikasi : 14 kirimKonfirmasiKePengguna()
    Notifikasi --> VerifikasiPesananController : 15 notifikasiTerkirim
    VerifikasiPesananController --> PesananBaruUI : 16 statusBerhasil()
    PesananBaruUI --> Aktor : 17 tampilkanPesananDiterima()
else [Tolak Pesanan]
    Aktor -> PesananBaruUI : 18 tekanTolakPesanan()
    PesananBaruUI -> VerifikasiPesananController : 19 prosesTolakPesanan(idPesanan)
    VerifikasiPesananController -> MitraCleaner : 20 cekKetersediaanMitraLain()
    MitraCleaner --> VerifikasiPesananController : 21 hasilPengecekanMitra
    alt [Ada Mitra Lain]
        VerifikasiPesananController -> Pesanan : 22 alihkanPesanan(idMitraLain)
        Pesanan --> VerifikasiPesananController : 23 pesananDialihkan
        VerifikasiPesananController -> Notifikasi : 24 kirimNotifikasiKeMitraLain()
        Notifikasi --> VerifikasiPesananController : 25 notifikasiTerkirim
        note over VerifikasiPesananController, Notifikasi : Kembali ke langkah 1\n(notifikasi ke mitra lain)
    else [Tidak Ada Mitra Lain]
        VerifikasiPesananController -> Pesanan : 26 batalkanPesanan(idPesanan)
        Pesanan --> VerifikasiPesananController : 27 pesananDibatalkan
    end
end

@enduml
```

---

## UC11: Memperbarui Status Pengerjaan Jasa

```plantuml
@startuml UC11_Perbarui_Status_Pengerjaan

mainframe UC11: Memperbarui Status Pengerjaan Jasa

actor MitraCleaner as Aktor

boundary ":StatusPengerjaanUI" as StatusPengerjaanUI
control ":PengerjaanController" as PengerjaanController
entity ":Pesanan" as Pesanan
entity ":Notifikasi" as Notifikasi

hide footbox

Aktor -> StatusPengerjaanUI : 1 bukaDaftarOrderAktif()
StatusPengerjaanUI -> PengerjaanController : 2 ambilOrderAktif(idMitra)
PengerjaanController -> Pesanan : 3 getOrderAktif(idMitra)
Pesanan --> PengerjaanController : 4 daftarOrderAktif

alt [Tidak Ada Order Aktif]
    PengerjaanController --> StatusPengerjaanUI : 5 statusKosong()
    StatusPengerjaanUI --> Aktor : 6 tampilkanPesanTidakAdaOrderAktif()
else [Ada Order Aktif]
    PengerjaanController --> StatusPengerjaanUI : 5 daftarOrderAktif
    StatusPengerjaanUI --> Aktor : 6 tampilkanDaftarOrderAktif()
    Aktor -> StatusPengerjaanUI : 7 pilihOrder(idOrder)
    StatusPengerjaanUI --> Aktor : 8 tampilkanDetailDanPilihanStatus()
    Aktor -> StatusPengerjaanUI : 9 pilihStatus(statusBaru)
    StatusPengerjaanUI -> PengerjaanController : 10 prosesPerubahanStatus(statusBaru)
    PengerjaanController -> PengerjaanController : 11 validasiPerubahanStatus(statusBaru)
    alt [Status Mundur ke Tahap Sebelumnya]
        PengerjaanController --> StatusPengerjaanUI : 12 statusPeringatan()
        StatusPengerjaanUI --> Aktor : 13 tampilkanPeringatanKonfirmasiUlang()
    else [Status Valid]
        PengerjaanController -> Pesanan : 12 simpanStatusBaru(statusBaru)
        Pesanan --> PengerjaanController : 13 statusTersimpan
        PengerjaanController -> Notifikasi : 14 kirimNotifikasiKePengguna()
        Notifikasi --> PengerjaanController : 15 notifikasiTerkirim
        PengerjaanController --> StatusPengerjaanUI : 16 statusBerhasil()
        StatusPengerjaanUI --> Aktor : 17 tampilkanKonfirmasiStatusDiperbarui()
    end
end

@enduml
```

---

## UC12: Melihat Riwayat Pengerjaan Jasa

```plantuml
@startuml UC12_Riwayat_Pengerjaan

mainframe UC12: Melihat Riwayat Pengerjaan Jasa

actor MitraCleaner as Aktor

boundary ":RiwayatPengerjaanUI" as RiwayatPengerjaanUI
control ":PengerjaanController" as PengerjaanController
entity ":Pesanan" as Pesanan

hide footbox

Aktor -> RiwayatPengerjaanUI : 1 bukaMenuRiwayatPengerjaan()
RiwayatPengerjaanUI -> PengerjaanController : 2 ambilRiwayatPengerjaan(idMitra)
PengerjaanController -> Pesanan : 3 getRiwayatPengerjaan(idMitra)
Pesanan --> PengerjaanController : 4 daftarRiwayatPengerjaan

alt [Gagal Memuat Data]
    PengerjaanController --> RiwayatPengerjaanUI : 5 statusError()
    RiwayatPengerjaanUI --> Aktor : 6 tampilkanPesanErrorDanCobaLagi()
else [Belum Ada Riwayat]
    PengerjaanController --> RiwayatPengerjaanUI : 5 statusKosong()
    RiwayatPengerjaanUI --> Aktor : 6 tampilkanPesanBelumAdaRiwayat()
else [Ada Riwayat]
    PengerjaanController --> RiwayatPengerjaanUI : 5 daftarRiwayatPengerjaan
    RiwayatPengerjaanUI --> Aktor : 6 tampilkanDaftarRiwayatPengerjaan()
    Aktor -> RiwayatPengerjaanUI : 7 pilihRiwayat(idOrder)
    RiwayatPengerjaanUI -> PengerjaanController : 8 ambilDetailPengerjaan(idOrder)
    PengerjaanController -> Pesanan : 9 getDetailPengerjaan(idOrder)
    Pesanan --> PengerjaanController : 10 detailPengerjaan
    PengerjaanController --> RiwayatPengerjaanUI : 11 detailPengerjaan
    RiwayatPengerjaanUI --> Aktor : 12 tampilkanDetailPengerjaan()
end

@enduml
```

---

## UC13: Melihat Total Penghasilan (Parent)

```plantuml
@startuml UC13_Melihat_Total_Penghasilan

mainframe UC13: Melihat Total Penghasilan

actor MitraCleaner as Aktor

boundary ":PenghasilanUI" as PenghasilanUI
control ":PenghasilanController" as PenghasilanController
entity ":Pesanan" as Pesanan

hide footbox

Aktor -> PenghasilanUI : 1 bukaMenuPenghasilan()
PenghasilanUI -> PenghasilanController : 2 ambilDataPenghasilan(idMitra)
PenghasilanController -> Pesanan : 3 getOrderSelesai(idMitra)
Pesanan --> PenghasilanController : 4 daftarOrderSelesai
PenghasilanController -> PenghasilanController : 5 hitungTotalPenghasilan(daftarOrderSelesai)

alt [Belum Ada Penghasilan]
    PenghasilanController --> PenghasilanUI : 6 statusKosong()
    PenghasilanUI --> Aktor : 7 tampilkanPesanBelumAdaPenghasilan()
else [Ada Penghasilan]
    PenghasilanController --> PenghasilanUI : 6 totalPenghasilanDanRincian
    PenghasilanUI --> Aktor : 7 tampilkanRingkasanPenghasilan()
    opt [Mitra memilih cetak laporan]
        Aktor -> PenghasilanUI : 8 tekanCetakLaporan()
        note over Aktor, PenghasilanUI : Lanjut ke UC13.1\nMencetak Laporan Penghasilan
    end
end

@enduml
```

---

## UC13.1: Mencetak Laporan Penghasilan

```plantuml
@startuml UC13.1_Cetak_Laporan_Penghasilan

mainframe UC13.1: Mencetak Laporan Penghasilan

actor MitraCleaner as Aktor

boundary ":PenghasilanUI" as PenghasilanUI
control ":LaporanController" as LaporanController
entity ":Pesanan" as Pesanan
entity ":Laporan" as Laporan

hide footbox

Aktor -> PenghasilanUI : 1 tekanCetakLaporan()
PenghasilanUI --> Aktor : 2 tampilkanOpsiPeriodeLaporan()
Aktor -> PenghasilanUI : 3 pilihPeriode(periode)
Aktor -> PenghasilanUI : 4 konfirmasiPeriode()
PenghasilanUI -> LaporanController : 5 prosesBuatLaporan(periode)
LaporanController -> Pesanan : 6 getDataPenghasilan(periode)
Pesanan --> LaporanController : 7 dataPenghasilan

alt [Tidak Ada Data pada Periode]
    LaporanController --> PenghasilanUI : 8 statusDataKosong()
    PenghasilanUI --> Aktor : 9 tampilkanPesanTidakAdaData()
else [Data Tersedia]
    LaporanController -> Laporan : 8 buatDokumenLaporan(dataPenghasilan)
    alt [Pembuatan Dokumen Gagal]
        Laporan --> LaporanController : 9 statusGagal()
        LaporanController --> PenghasilanUI : 10 statusErrorPembuatan()
        PenghasilanUI --> Aktor : 11 tampilkanPesanErrorCobaKembali()
    else [Pembuatan Berhasil]
        Laporan --> LaporanController : 9 dokumenLaporan
        LaporanController --> PenghasilanUI : 10 pratinjauLaporan
        PenghasilanUI --> Aktor : 11 tampilkanPratinjauLaporan()
        Aktor -> PenghasilanUI : 12 konfirmasiUnduh()
        PenghasilanUI -> LaporanController : 13 prosesUnduhLaporan()
        LaporanController --> PenghasilanUI : 14 fileLaporanPDF
        PenghasilanUI --> Aktor : 15 unduhLaporanPDF()
    end
end

@enduml
```

---

## UC14: Mengelola Data Pengguna

```plantuml
@startuml UC14_Mengelola_Data_Pengguna

mainframe UC14: Mengelola Data Pengguna

actor Admin

boundary ":ManajemenPenggunaUI" as ManajemenPenggunaUI
control ":PenggunaController" as PenggunaController
entity ":PenggunaJasa" as PenggunaJasa
entity ":MitraCleaner" as MitraCleaner
entity ":Notifikasi" as Notifikasi

hide footbox

Admin -> ManajemenPenggunaUI : 1 bukaMenuManajemenPengguna()
ManajemenPenggunaUI -> PenggunaController : 2 ambilDaftarPengguna()
PenggunaController -> PenggunaJasa : 3 getDaftarPenggunaJasa()
PenggunaJasa --> PenggunaController : 4 daftarPenggunaJasa
PenggunaController -> MitraCleaner : 5 getDaftarMitraCleaner()
MitraCleaner --> PenggunaController : 6 daftarMitraCleaner
PenggunaController --> ManajemenPenggunaUI : 7 daftarSeluruhPengguna
ManajemenPenggunaUI --> Admin : 8 tampilkanDaftarPengguna()
Admin -> ManajemenPenggunaUI : 9 cariAtauFilter(kriteria)

alt [Pengguna Tidak Ditemukan]
    ManajemenPenggunaUI --> Admin : 10 tampilkanPesanPenggunaTidakDitemukan()
else [Pengguna Ditemukan]
    ManajemenPenggunaUI --> Admin : 10 tampilkanHasilFilter()
    Admin -> ManajemenPenggunaUI : 11 pilihPengguna(idPengguna)
    ManajemenPenggunaUI -> PenggunaController : 12 ambilDetailPengguna(idPengguna)
    PenggunaController --> ManajemenPenggunaUI : 13 detailPengguna
    ManajemenPenggunaUI --> Admin : 14 tampilkanDetailPengguna()
    Admin -> ManajemenPenggunaUI : 15 pilihAksi(aksi)
    ManajemenPenggunaUI --> Admin : 16 tampilkanKonfirmasi()
    Admin -> ManajemenPenggunaUI : 17 konfirmasiAksi()
    ManajemenPenggunaUI -> PenggunaController : 18 prosesAksi(aksi, idPengguna)

    alt [Hapus akun dengan order aktif]
        PenggunaController --> ManajemenPenggunaUI : 19 statusDiblokir()
        ManajemenPenggunaUI --> Admin : 20 tampilkanPeringatanOrderAktif()
    else [Gagal Simpan]
        PenggunaController --> ManajemenPenggunaUI : 21 statusError()
        ManajemenPenggunaUI --> Admin : 22 tampilkanPesanError()
    else [Aksi Berhasil]
        alt [Pengguna = Pengguna Jasa]
            PenggunaController -> PenggunaJasa : 23 perbaruiDataPenggunaJasa(aksi)
            PenggunaJasa --> PenggunaController : 24 perubahanTersimpan
        else [Pengguna = Mitra Cleaner]
            PenggunaController -> MitraCleaner : 25 perbaruiDataMitraCleaner(aksi)
            MitraCleaner --> PenggunaController : 26 perubahanTersimpan
        end
        PenggunaController -> Notifikasi : 27 kirimNotifikasi()
        Notifikasi --> PenggunaController : 28 notifikasiTerkirim
        PenggunaController --> ManajemenPenggunaUI : 29 statusBerhasil()
        ManajemenPenggunaUI --> Admin : 30 tampilkanNotifikasiKeberhasilan()
    end
end

@enduml
```

---

## UC15: Melakukan Verifikasi Berkas Mitra Cleaner (oleh Admin)

```plantuml
@startuml UC15_Verifikasi_Berkas_Mitra

mainframe UC15: Melakukan Verifikasi Berkas Mitra Cleaner

actor Admin

boundary ":VerifikasiAdminUI" as VerifikasiAdminUI
control ":VerifikasiController" as VerifikasiController
entity ":Dokumen" as Dokumen
entity ":MitraCleaner" as MitraCleaner
entity ":Notifikasi" as Notifikasi

hide footbox

Admin -> VerifikasiAdminUI : 1 bukaMenuVerifikasi()
VerifikasiAdminUI -> VerifikasiController : 2 ambilDaftarPengajuan()
VerifikasiController -> MitraCleaner : 3 getMitraMenungguVerifikasi()
MitraCleaner --> VerifikasiController : 4 daftarPengajuan
VerifikasiController --> VerifikasiAdminUI : 5 daftarPengajuan
VerifikasiAdminUI --> Admin : 6 tampilkanDaftarPengajuan()
Admin -> VerifikasiAdminUI : 7 pilihPengajuan(idMitra)
VerifikasiAdminUI -> VerifikasiController : 8 ambilDetailBerkas(idMitra)
VerifikasiController -> Dokumen : 9 getBerkasMitra(idMitra)

alt [Berkas Tidak Dapat Dibuka]
    Dokumen --> VerifikasiController : 10 statusGagalAkses()
    VerifikasiController --> VerifikasiAdminUI : 11 statusError()
    VerifikasiAdminUI --> Admin : 12 tampilkanPesanErrorUnggahUlang()
else [Berkas Tersedia]
    Dokumen --> VerifikasiController : 10 detailBerkas
    VerifikasiController --> VerifikasiAdminUI : 11 detailProfilDanBerkas
    VerifikasiAdminUI --> Admin : 12 tampilkanDetailBerkasMitra()
    Admin -> VerifikasiAdminUI : 13 periksaBerkas()
    alt [Berkas Kurang Lengkap]
        Admin -> VerifikasiAdminUI : 14 pilihMintaPerbaikan()
        VerifikasiAdminUI -> VerifikasiController : 15 prosesMintaPerbaikan(idMitra)
        VerifikasiController -> Notifikasi : 16 kirimNotifikasiPerbaikan()
        Notifikasi --> VerifikasiController : 17 notifikasiTerkirim
        VerifikasiController --> VerifikasiAdminUI : 18 statusPerbaikanDikirim()
        VerifikasiAdminUI --> Admin : 19 tampilkanStatusMintaPerbaikan()
    else [Tolak Pengajuan]
        Admin -> VerifikasiAdminUI : 20 pilihTolak(alasanPenolakan)
        VerifikasiAdminUI -> VerifikasiController : 21 prosesPenolakan(idMitra, alasanPenolakan)
        VerifikasiController -> MitraCleaner : 22 perbaruiStatusDitolak(idMitra)
        MitraCleaner --> VerifikasiController : 23 statusDitolakTersimpan
        VerifikasiController -> Notifikasi : 24 kirimNotifikasiPenolakan()
        Notifikasi --> VerifikasiController : 25 notifikasiTerkirim
        VerifikasiController --> VerifikasiAdminUI : 26 statusBerhasil()
        VerifikasiAdminUI --> Admin : 27 tampilkanKonfirmasiPenolakan()
    else [Setujui Pengajuan]
        Admin -> VerifikasiAdminUI : 28 pilihSetujui()
        VerifikasiAdminUI -> VerifikasiController : 29 prosesPersetujuan(idMitra)
        VerifikasiController -> MitraCleaner : 30 aktifkanAkunMitra(idMitra)
        MitraCleaner --> VerifikasiController : 31 akunDiaktifkan
        VerifikasiController -> Notifikasi : 32 kirimNotifikasiPersetujuan()
        Notifikasi --> VerifikasiController : 33 notifikasiTerkirim
        VerifikasiController --> VerifikasiAdminUI : 34 statusBerhasil()
        VerifikasiAdminUI --> Admin : 35 tampilkanKonfirmasiPersetujuan()
    end
end

@enduml
```

---

## UC16: Mengelola Paket Layanan

```plantuml
@startuml UC16_Mengelola_Paket_Layanan

mainframe UC16: Mengelola Paket Layanan

actor Admin

boundary ":PaketLayananUI" as PaketLayananUI
control ":PaketController" as PaketController
entity ":PaketLayanan" as PaketLayanan

hide footbox

Admin -> PaketLayananUI : 1 bukaMenuPaketLayanan()
PaketLayananUI -> PaketController : 2 ambilDaftarPaket()
PaketController -> PaketLayanan : 3 getDaftarPaket()
PaketLayanan --> PaketController : 4 daftarPaket
PaketController --> PaketLayananUI : 5 daftarPaket
PaketLayananUI --> Admin : 6 tampilkanDaftarPaket()
Admin -> PaketLayananUI : 7 pilihAksi(aksi)

alt [Tambah Paket]
    Admin -> PaketLayananUI : 8 isiFormPaketBaru(dataPaket)
    PaketLayananUI -> PaketController : 9 prosesTambahPaket(dataPaket)
else [Edit Paket]
    Admin -> PaketLayananUI : 10 ubahInformasiPaket(dataPaket)
    PaketLayananUI -> PaketController : 11 prosesEditPaket(dataPaket)
else [Hapus Paket]
    Admin -> PaketLayananUI : 12 konfirmasiHapusPaket(idPaket)
    PaketLayananUI -> PaketController : 13 prosesHapusPaket(idPaket)
end

PaketController -> PaketController : 14 validasiData(dataPaket)

alt [Hapus paket yang digunakan order aktif]
    PaketController --> PaketLayananUI : 15 statusDiblokir()
    PaketLayananUI --> Admin : 16 tampilkanPeringatanPaketDigunakan()
else [Data Tidak Valid]
    PaketController --> PaketLayananUI : 17 statusValidasiGagal()
    PaketLayananUI --> Admin : 18 tampilkanPesanValidasi()
else [Gagal Simpan]
    PaketController --> PaketLayananUI : 19 statusError()
    PaketLayananUI --> Admin : 20 tampilkanPesanError()
else [Berhasil]
    PaketController -> PaketLayanan : 21 simpanPerubahan(dataPaket)
    PaketLayanan --> PaketController : 22 perubahanTersimpan
    PaketController --> PaketLayananUI : 23 statusBerhasil()
    PaketLayananUI --> Admin : 24 tampilkanNotifikasiKeberhasilan()
end

@enduml
```

---

## UC17: Melihat Transaksi Seluruh Pengguna

```plantuml
@startuml UC17_Melihat_Transaksi

mainframe UC17: Melihat Transaksi Seluruh Pengguna

actor Admin

boundary ":TransaksiUI" as TransaksiUI
control ":TransaksiController" as TransaksiController
entity ":Transaksi" as Transaksi

hide footbox

Admin -> TransaksiUI : 1 pilihMenuRiwayatTransaksi()
TransaksiUI -> TransaksiController : 2 ambilSeluruhTransaksi()
TransaksiController -> Transaksi : 3 getSeluruhTransaksi()
Transaksi --> TransaksiController : 4 daftarTransaksi
TransaksiController --> TransaksiUI : 5 daftarTransaksi
TransaksiUI --> Admin : 6 tampilkanSeluruhTransaksi()
Admin -> TransaksiUI : 7 terapkanFilterAtauCari(kriteria)
TransaksiUI -> TransaksiController : 8 cariTransaksi(kriteria)
TransaksiController -> Transaksi : 9 getTransaksiByKriteria(kriteria)
Transaksi --> TransaksiController : 10 hasilPencarian
TransaksiController --> TransaksiUI : 11 hasilPencarian
TransaksiUI --> Admin : 12 tampilkanHasilPencarian()
Admin -> TransaksiUI : 13 pilihIdTransaksi(idTransaksi)
TransaksiUI -> TransaksiController : 14 ambilDetailTransaksi(idTransaksi)
TransaksiController -> Transaksi : 15 getDetailTransaksi(idTransaksi)
Transaksi --> TransaksiController : 16 detailTransaksi
TransaksiController --> TransaksiUI : 17 detailTransaksi
TransaksiUI --> Admin : 18 tampilkanDetailTransaksi()

@enduml
```
