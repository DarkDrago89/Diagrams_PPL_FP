# CleanNest — Communication/Collaboration Diagrams (PlantUML)

Tiap blok di bawah adalah satu diagram. Salin satu blok (tanpa pagar ```), tempel di https://www.plantuml.com/plantuml lalu generate.

Catatan: kalau garis siku-siku (`ortho`) terlihat berdesakan, hapus baris `skinparam linetype ortho` untuk pakai garis lurus/lengkung default.

## UC01

```plantuml
@startuml UC01
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC01: Melakukan Registrasi

actor "CalonPengguna" as a
boundary ":RegistrasiUI" as UI
control ":UserController" as C
entity ":PenggunaJasa" as PJ
entity ":MitraCleaner" as MC
entity ":Notifikasi" as NT

a --> UI : "1: pilihMenuRegistrasi()"
a --> UI : "2: isiFormRegistrasi(nama,email,password,role)"
a --> UI : "3: tekanTombolDaftar()"
UI --> C : "4: prosesRegistrasi(dataRegistrasi)"
C --> C : "5: validasiData(dataRegistrasi)"
C --> UI : "6: statusValidasiGagal()  [Validasi Gagal]"
UI --> a : "7: tampilkanPesanError()  [Validasi Gagal]"
C --> PJ : "8: simpanDataPenggunaJasa(dataRegistrasi)  [Berhasil/role=PenggunaJasa]"
PJ --> C : "9: akunPenggunaJasa"
C --> MC : "10: simpanDataMitraCleaner(dataRegistrasi)  [Berhasil/role=MitraCleaner]"
MC --> C : "11: akunMitraCleaner"
C --> NT : "12: kirimNotifikasi()  [Berhasil]"
NT --> C : "13: notifikasiTerkirim"
C --> UI : "14: statusRegistrasiBerhasil()"
UI --> UI : "15: susunTampilanBerhasil()"
UI --> a : "16: tampilkanPesanRegistrasiBerhasil()"
@enduml
```

## UC02

```plantuml
@startuml UC02
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC02: Mengelola Profil Diri

actor "Pengguna" as a
boundary ":ProfilUI" as UI
control ":ProfilController" as C
entity ":PenggunaJasa" as PJ
entity ":MitraCleaner" as MC

a --> UI : "1: pilihMenuProfil()"
UI --> C : "2: ambilDataProfil()"
C --> UI : "3: dataProfil"
UI --> a : "4: tampilkanProfilPengguna()"
a --> UI : "5: tekanEditProfil()"
UI --> a : "6: tampilkanFormPerubahanData()"
a --> UI : "7: isiFormPerubahanData(dataBaru)"
UI --> C : "8: prosesPerubahanData(dataBaru)"
C --> C : "9: validasiData(dataBaru)"
C --> UI : "10: statusValidasiGagal()  [Validasi Gagal]"
UI --> a : "11: tampilkanPesanDataTidakValid()  [Validasi Gagal]"
C --> PJ : "12: perbaruiDataPenggunaJasa(dataBaru)  [Berhasil/role=PenggunaJasa]"
PJ --> C : "13: dataPenggunaJasaTersimpan"
C --> MC : "14: perbaruiDataMitraCleaner(dataBaru)  [Berhasil/role=MitraCleaner]"
MC --> C : "15: dataMitraCleanerTersimpan"
C --> UI : "16: statusBerhasil()"
UI --> a : "17: tampilkanPesanProfilDiperbarui()"
@enduml
```

## UC03

```plantuml
@startuml UC03
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC03: Melakukan Pemesanan

actor "PenggunaJasa" as a
boundary ":PemesananUI" as UI
control ":PemesananController" as C
entity ":Pesanan" as P
entity ":Tagihan" as T

a --> UI : "1: tekanPesanSekarang()"
a --> UI : "2: pilihLayanan(layanan)  [include UC03.1]"
a --> UI : "3: pilihJenisRuangan(ruangan)  [include UC03.2]"
a --> UI : "4: isiAlamatDanWaktu(alamat,waktu)  [include UC03.3]"
UI --> C : "5: prosesPemesanan(dataPesanan)"
C --> C : "6: cekKetersediaanJadwal(waktu)"
C --> UI : "7: statusJadwalPenuh()  [Jadwal Tidak Tersedia]"
UI --> a : "8: tampilkanPesanJadwalTidakTersedia()  [Jadwal Tidak Tersedia]"
C --> P : "9: simpanPesanan(dataPesanan)  [Jadwal Tersedia]"
P --> C : "10: idPesanan"
C --> T : "11: buatTagihan(idPesanan)"
T --> C : "12: lembarTagihan"
C --> UI : "13: statusBerhasil(lembarTagihan)"
UI --> a : "14: tampilkanLembarTagihan()"
@enduml
```

## UC03_1

```plantuml
@startuml UC03_1
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC03.1: Memilih Layanan yang Diinginkan

actor "PenggunaJasa" as a
boundary ":PemesananUI" as UI
control ":PemesananController" as C
entity ":Layanan" as E

UI --> C : "1: ambilDaftarLayanan()"
C --> E : "2: getLayananTersedia()"
E --> C : "3: daftarLayanan"
C --> UI : "4: daftarLayanan"
UI --> a : "5: tampilkanPilihanLayanan()"
a --> UI : "6: pilihLayanan(layanan)"
@enduml
```

## UC03_2

```plantuml
@startuml UC03_2
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC03.2: Memilih Jenis Ruangan

actor "PenggunaJasa" as a
boundary ":PemesananUI" as UI
control ":PemesananController" as C
entity ":Ruangan" as E

UI --> C : "1: ambilJenisRuangan()"
C --> E : "2: getJenisRuangan()"
E --> C : "3: daftarRuangan"
C --> UI : "4: daftarRuangan"
UI --> a : "5: tampilkanMenuRuangan()"
a --> UI : "6: pilihRuangan(ruangan)"
@enduml
```

## UC03_3

```plantuml
@startuml UC03_3
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC03.3: Memilih Waktu Pembersihan

actor "PenggunaJasa" as a
boundary ":PemesananUI" as UI
control ":PemesananController" as C

UI --> a : "1: tampilkanFormFinal()"
a --> UI : "2: isiAlamatDanWaktu(alamat,waktu)"
UI --> C : "3: submitFormFinal(alamat,waktu)"
C --> UI : "4: dataWaktuDiterima"
@enduml
```

## UC04

```plantuml
@startuml UC04
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC04: Melakukan Pembayaran

actor "PenggunaJasa" as a
boundary ":PembayaranUI" as UI
control ":PembayaranController" as C
entity ":Pembayaran" as PB
entity ":Pesanan" as PS
entity ":Notifikasi" as NT

a --> UI : "1: bukaLembarTagihan()"
UI --> a : "2: tampilkanMetodePembayaran()"
a --> UI : "3: pilihMetodePembayaran(metode)"
UI --> C : "4: prosesPembayaran(metode)"
C --> PB : "5: buatTransaksiMBanking()  [metode=M-Banking]"
PB --> C : "6: nomorRekeningDanNominal"
C --> UI : "7: tampilkanRekeningTujuan()"
UI --> a : "8: tampilkanNomorRekeningDanNominal()"
a --> UI : "9: konfirmasiTransferMBanking()"
UI --> C : "10: terimaKonfirmasiBank()"
C --> PB : "11: buatTransaksiEWallet()  [metode=E-Wallet]"
PB --> C : "12: qrCodeDanNominal"
C --> UI : "13: tampilkanQRCode()"
UI --> a : "14: tampilkanQRCodeDanNominal()"
a --> UI : "15: scanDanKonfirmasiEWallet()"
UI --> C : "16: terimaKonfirmasiEWallet()"
C --> C : "17: verifikasiPembayaran()"
C --> UI : "18: statusPembayaranGagal()  [Verifikasi Gagal]"
UI --> a : "19: tampilkanPesanPembayaranGagal()  [Verifikasi Gagal]"
C --> PS : "20: perbaruiStatusDibayar(idPesanan)  [Verifikasi Berhasil]"
PS --> C : "21: statusTersimpan"
C --> NT : "22: kirimNotifikasi()"
NT --> C : "23: notifikasiTerkirim"
C --> UI : "24: statusBerhasil()"
UI --> a : "25: tampilkanPesanPembayaranBerhasil()"
@enduml
```

## UC05

```plantuml
@startuml UC05
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC05: Melihat Status Order

actor "PenggunaJasa" as a
boundary ":StatusOrderUI" as UI
control ":OrderController" as C
entity ":Pesanan" as P
entity ":MitraCleaner" as M

a --> UI : "1: pilihMenuStatusOrder()"
UI --> C : "2: ambilOrderAktif()"
C --> P : "3: getOrderAktif(idPengguna)"
P --> C : "4: daftarOrderAktif"
C --> UI : "5: statusKosong()  [Tidak Ada Order Aktif]"
UI --> a : "6: tampilkanPesanTidakAdaOrderAktif()  [Tidak Ada Order Aktif]"
C --> UI : "7: daftarOrderAktif  [Ada Order Aktif]"
UI --> a : "8: tampilkanDaftarOrderAktif()"
a --> UI : "9: pilihOrder(idOrder)"
UI --> C : "10: ambilDetailStatus(idOrder)"
C --> P : "11: getDetailStatus(idOrder)"
P --> C : "12: detailStatus"
C --> M : "13: getInfoMitra(idMitra)"
M --> C : "14: infoMitra"
C --> UI : "15: detailStatusDanMitra"
UI --> a : "16: tampilkanDetailStatusOrder()"
@enduml
```

## UC06

```plantuml
@startuml UC06
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC06: Melakukan Komunikasi

actor "PenggunaJasa" as a
boundary ":ChatUI" as UI
actor "MitraCleaner" as M
control ":ChatController" as C
entity ":Pesan" as P
entity ":Notifikasi" as NT

a --> UI : "1: bukaFiturChat()  [Aktor=PenggunaJasa]"
M --> UI : "2: bukaFiturChat()  [Aktor=MitraCleaner]"
UI --> C : "3: ambilRiwayatChat(idOrder)"
C --> P : "4: getRiwayatPesan(idOrder)"
P --> C : "5: riwayatPesan"
C --> UI : "6: riwayatPesan"
UI --> a : "7: tampilkanRiwayatChat()"
a --> UI : "8: ketikPesan(isiPesan)"
a --> UI : "9: tekanTombolKirim()"
UI --> C : "10: kirimPesan(isiPesan)"
C --> C : "11: cekKoneksi()"
C --> UI : "12: statusGagalTerkirim()  [Koneksi Terputus]"
UI --> a : "13: tampilkanStatusGagalTerkirim()  [Koneksi Terputus]"
C --> P : "14: simpanPesan(isiPesan)  [Koneksi Tersedia]"
P --> C : "15: pesanTersimpan"
C --> NT : "16: kirimNotifikasi()"
NT --> M : "17: notifikasiPesanBaru()"
C --> UI : "18: statusTerkirim()"
UI --> a : "19: tampilkanPesanTerkirim()"
@enduml
```

## UC07

```plantuml
@startuml UC07
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC07: Melihat Riwayat Order

actor "PenggunaJasa" as a
boundary ":RiwayatOrderUI" as UI
control ":OrderController" as C
entity ":Pesanan" as P

a --> UI : "1: pilihMenuRiwayatOrder()"
UI --> C : "2: ambilRiwayatOrder(idPengguna)"
C --> P : "3: getOrderSelesaiAtauDibatalkan(idPengguna)"
P --> C : "4: daftarRiwayatOrder"
C --> UI : "5: statusKosong()  [Belum Ada Riwayat]"
UI --> a : "6: tampilkanPesanBelumAdaRiwayat()  [Belum Ada Riwayat]"
C --> UI : "7: daftarRiwayatOrder  [Ada Riwayat]"
UI --> a : "8: tampilkanDaftarRiwayatOrder()"
a --> UI : "9: pilihOrder(idOrder)"
UI --> C : "10: ambilDetailRiwayat(idOrder)"
C --> P : "11: getDetailOrder(idOrder)"
P --> C : "12: detailOrder"
C --> UI : "13: detailOrder"
UI --> a : "14: tampilkanDetailRiwayatOrder()"
@enduml
```

## UC08

```plantuml
@startuml UC08
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC08: Memberikan Ulasan

actor "PenggunaJasa" as a
boundary ":UlasanUI" as UI
control ":UlasanController" as C
entity ":Pesanan" as P
entity ":Ulasan" as U
entity ":MitraCleaner" as M

a --> UI : "1: bukaMenuRiwayatOrder()"
UI --> C : "2: ambilOrderSelesai(idPengguna)"
C --> P : "3: getOrderSelesai(idPengguna)"
P --> C : "4: daftarOrderSelesai"
C --> UI : "5: daftarOrderSelesai"
UI --> a : "6: tampilkanDaftarOrderSelesai()"
a --> UI : "7: pilihOrder(idOrder)"
a --> UI : "8: tekanBeriUlasan()"
UI --> a : "9: tampilkanFormUlasan()"
a --> UI : "10: isiRatingDanKomentar(rating,komentar)"
a --> UI : "11: tekanKirimUlasan()"
UI --> C : "12: prosesUlasan(rating,komentar)"
C --> C : "13: validasiInput(rating)"
C --> UI : "14: statusValidasiGagal()  [Rating Belum Dipilih]"
UI --> a : "15: tampilkanPesanPilihRating()  [Rating Belum Dipilih]"
C --> U : "16: simpanUlasan(rating,komentar)  [Validasi Berhasil]"
U --> C : "17: ulasanTersimpan"
C --> M : "18: perbaruiRatingMitra(idMitra)"
M --> C : "19: ratingDiperbarui"
C --> UI : "20: statusBerhasil()"
UI --> a : "21: tampilkanPesanUlasanBerhasilDikirim()"
@enduml
```

## UC09

```plantuml
@startuml UC09
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC09: Melakukan Verifikasi Berkas

actor "MitraCleaner" as a
boundary ":VerifikasiBerkasUI" as UI
control ":BerkasController" as C
entity ":Dokumen" as DK
entity ":MitraCleaner" as M

a --> UI : "1: pilihMenuVerifikasiBerkas()"
UI --> a : "2: tampilkanFormUnggahDokumen()"
a --> UI : "3: unggahDokumen(file)"
a --> UI : "4: tekanTombolSubmit()"
UI --> C : "5: prosesUnggahDokumen(file)"
C --> C : "6: validasiDokumen(file)"
C --> UI : "7: statusValidasiGagal()  [Validasi Gagal]"
UI --> a : "8: tampilkanPesanErrorFile()  [Validasi Gagal]"
C --> DK : "9: simpanDokumen(file)  [Validasi Berhasil]"
DK --> C : "10: dokumenTersimpan"
C --> M : "11: perbaruiStatusPengajuan()"
M --> C : "12: statusMenungguVerifikasi"
C --> UI : "13: statusBerhasil()"
UI --> a : "14: tampilkanStatusMenungguVerifikasi()"
@enduml
```

## UC10

```plantuml
@startuml UC10
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC10: Melakukan Verifikasi Pesanan Baru

actor "MitraCleaner" as a
boundary ":PesananBaruUI" as UI
control ":VerifikasiPesananController" as C
entity ":Pesanan" as P
entity ":Notifikasi" as NT
entity ":MitraCleaner" as M

C --> NT : "1: kirimNotifikasiPesananBaru()"
NT --> UI : "2: notifikasiPesananBaru"
UI --> a : "3: tampilkanNotifikasiPesananBaru()"
a --> UI : "4: bukaDetailPesanan()"
UI --> C : "5: ambilDetailPesanan(idPesanan)"
C --> P : "6: getDetailPesanan(idPesanan)"
P --> C : "7: detailPesanan"
C --> UI : "8: detailPesanan"
UI --> a : "9: tampilkanFormDetailPesanan()"
a --> UI : "10: tekanTerimaPesanan()  [Terima]"
UI --> C : "11: prosesTerimaPesanan(idPesanan)  [Terima]"
C --> P : "12: perbaruiStatusDiterima(idPesanan)"
P --> C : "13: statusDiterima"
C --> NT : "14: kirimKonfirmasiKePengguna()"
NT --> C : "15: notifikasiTerkirim"
C --> UI : "16: statusBerhasil()"
UI --> a : "17: tampilkanPesananDiterima()"
a --> UI : "18: tekanTolakPesanan()  [Tolak]"
UI --> C : "19: prosesTolakPesanan(idPesanan)  [Tolak]"
C --> M : "20: cekKetersediaanMitraLain()"
M --> C : "21: hasilPengecekanMitra"
C --> P : "22: alihkanPesanan(idMitraLain)  [Ada Mitra Lain]"
P --> C : "23: pesananDialihkan"
C --> NT : "24: kirimNotifikasiKeMitraLain()"
NT --> C : "25: notifikasiTerkirim2"
C --> P : "26: batalkanPesanan(idPesanan)  [Tidak Ada Mitra Lain]"
P --> C : "27: pesananDibatalkan"
@enduml
```

## UC11

```plantuml
@startuml UC11
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC11: Memperbarui Status Pengerjaan Jasa

actor "MitraCleaner" as a
boundary ":StatusPengerjaanUI" as UI
control ":PengerjaanController" as C
entity ":Pesanan" as P
entity ":Notifikasi" as NT

a --> UI : "1: bukaDaftarOrderAktif()"
UI --> C : "2: ambilOrderAktif(idMitra)"
C --> P : "3: getOrderAktif(idMitra)"
P --> C : "4: daftarOrderAktif"
C --> UI : "5: statusKosong()  [Tidak Ada Order Aktif]"
UI --> a : "6: tampilkanPesanTidakAdaOrderAktif()  [Tidak Ada Order Aktif]"
C --> UI : "7: daftarOrderAktif  [Ada Order Aktif]"
UI --> a : "8: tampilkanDaftarOrderAktif()"
a --> UI : "9: pilihOrder(idOrder)"
UI --> a : "10: tampilkanDetailDanPilihanStatus()"
a --> UI : "11: pilihStatus(statusBaru)"
UI --> C : "12: prosesPerubahanStatus(statusBaru)"
C --> C : "13: validasiPerubahanStatus(statusBaru)"
C --> UI : "14: statusPeringatan()  [Status Mundur]"
UI --> a : "15: tampilkanPeringatanKonfirmasiUlang()  [Status Mundur]"
C --> P : "16: simpanStatusBaru(statusBaru)  [Status Valid]"
P --> C : "17: statusTersimpan"
C --> NT : "18: kirimNotifikasiKePengguna()"
NT --> C : "19: notifikasiTerkirim"
C --> UI : "20: statusBerhasil()"
UI --> a : "21: tampilkanKonfirmasiStatusDiperbarui()"
@enduml
```

## UC12

```plantuml
@startuml UC12
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC12: Melihat Riwayat Pengerjaan Jasa

actor "MitraCleaner" as a
boundary ":RiwayatPengerjaanUI" as UI
control ":PengerjaanController" as C
entity ":Pesanan" as P

a --> UI : "1: bukaMenuRiwayatPengerjaan()"
UI --> C : "2: ambilRiwayatPengerjaan(idMitra)"
C --> P : "3: getRiwayatPengerjaan(idMitra)"
P --> C : "4: daftarRiwayatPengerjaan"
C --> UI : "5: statusError()  [Gagal Memuat]"
UI --> a : "6: tampilkanPesanErrorDanCobaLagi()  [Gagal Memuat]"
C --> UI : "7: statusKosong()  [Belum Ada Riwayat]"
UI --> a : "8: tampilkanPesanBelumAdaRiwayat()  [Belum Ada Riwayat]"
C --> UI : "9: daftarRiwayatPengerjaan  [Ada Riwayat]"
UI --> a : "10: tampilkanDaftarRiwayatPengerjaan()"
a --> UI : "11: pilihRiwayat(idOrder)"
UI --> C : "12: ambilDetailPengerjaan(idOrder)"
C --> P : "13: getDetailPengerjaan(idOrder)"
P --> C : "14: detailPengerjaan"
C --> UI : "15: detailPengerjaan"
UI --> a : "16: tampilkanDetailPengerjaan()"
@enduml
```

## UC13

```plantuml
@startuml UC13
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC13: Melihat Total Penghasilan

actor "MitraCleaner" as a
boundary ":PenghasilanUI" as UI
control ":PenghasilanController" as C
entity ":Pesanan" as P

a --> UI : "1: bukaMenuPenghasilan()"
UI --> C : "2: ambilDataPenghasilan(idMitra)"
C --> P : "3: getOrderSelesai(idMitra)"
P --> C : "4: daftarOrderSelesai"
C --> C : "5: hitungTotalPenghasilan(daftarOrderSelesai)"
C --> UI : "6: statusKosong()  [Belum Ada Penghasilan]"
UI --> a : "7: tampilkanPesanBelumAdaPenghasilan()  [Belum Ada Penghasilan]"
C --> UI : "8: totalPenghasilanDanRincian  [Ada Penghasilan]"
UI --> a : "9: tampilkanRingkasanPenghasilan()"
a --> UI : "10: tekanCetakLaporan()  [opsional -> UC13.1]"
@enduml
```

## UC13_1

```plantuml
@startuml UC13_1
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC13.1: Mencetak Laporan Penghasilan

actor "MitraCleaner" as a
boundary ":PenghasilanUI" as UI
control ":LaporanController" as C
entity ":Pesanan" as P
entity ":Laporan" as LP

a --> UI : "1: tekanCetakLaporan()"
UI --> a : "2: tampilkanOpsiPeriodeLaporan()"
a --> UI : "3: pilihPeriode(periode)"
a --> UI : "4: konfirmasiPeriode()"
UI --> C : "5: prosesBuatLaporan(periode)"
C --> P : "6: getDataPenghasilan(periode)"
P --> C : "7: dataPenghasilan"
C --> UI : "8: statusDataKosong()  [Tidak Ada Data]"
UI --> a : "9: tampilkanPesanTidakAdaData()  [Tidak Ada Data]"
C --> LP : "10: buatDokumenLaporan(dataPenghasilan)  [Data Tersedia]"
LP --> C : "11: statusGagal()  [Pembuatan Gagal]"
C --> UI : "12: statusErrorPembuatan()  [Pembuatan Gagal]"
UI --> a : "13: tampilkanPesanErrorCobaKembali()  [Pembuatan Gagal]"
LP --> C : "14: dokumenLaporan  [Pembuatan Berhasil]"
C --> UI : "15: pratinjauLaporan"
UI --> a : "16: tampilkanPratinjauLaporan()"
a --> UI : "17: konfirmasiUnduh()"
UI --> C : "18: prosesUnduhLaporan()"
C --> UI : "19: fileLaporanPDF"
UI --> a : "20: unduhLaporanPDF()"
@enduml
```

## UC14

```plantuml
@startuml UC14
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC14: Mengelola Data Pengguna

actor "Admin" as a
boundary ":ManajemenPenggunaUI" as UI
control ":PenggunaController" as C
entity ":PenggunaJasa" as PJ
entity ":MitraCleaner" as MC
entity ":Notifikasi" as NT

a --> UI : "1: bukaMenuManajemenPengguna()"
UI --> C : "2: ambilDaftarPengguna()"
C --> PJ : "3: getDaftarPenggunaJasa()"
PJ --> C : "4: daftarPenggunaJasa"
C --> MC : "5: getDaftarMitraCleaner()"
MC --> C : "6: daftarMitraCleaner"
C --> UI : "7: daftarSeluruhPengguna"
UI --> a : "8: tampilkanDaftarPengguna()"
a --> UI : "9: cariAtauFilter(kriteria)"
UI --> a : "10: tampilkanPesanPenggunaTidakDitemukan()  [Tidak Ditemukan]"
UI --> a : "11: tampilkanHasilFilter()  [Ditemukan]"
a --> UI : "12: pilihPengguna(idPengguna)"
UI --> C : "13: ambilDetailPengguna(idPengguna)"
C --> UI : "14: detailPengguna"
UI --> a : "15: tampilkanDetailPengguna()"
a --> UI : "16: pilihAksi(aksi)"
UI --> a : "17: tampilkanKonfirmasi()"
a --> UI : "18: konfirmasiAksi()"
UI --> C : "19: prosesAksi(aksi,idPengguna)"
C --> UI : "20: statusDiblokir()  [Hapus Akun Order Aktif]"
UI --> a : "21: tampilkanPeringatanOrderAktif()"
C --> UI : "22: statusError()  [Gagal Simpan]"
UI --> a : "23: tampilkanPesanError()"
C --> PJ : "24: perbaruiDataPenggunaJasa(aksi)  [Berhasil/PenggunaJasa]"
PJ --> C : "25: perubahanTersimpan"
C --> MC : "26: perbaruiDataMitraCleaner(aksi)  [Berhasil/MitraCleaner]"
MC --> C : "27: perubahanTersimpan2"
C --> NT : "28: kirimNotifikasi()"
NT --> C : "29: notifikasiTerkirim"
C --> UI : "30: statusBerhasil()"
UI --> a : "31: tampilkanNotifikasiKeberhasilan()"
@enduml
```

## UC15

```plantuml
@startuml UC15
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC15: Melakukan Verifikasi Berkas Mitra Cleaner

actor "Admin" as a
boundary ":VerifikasiAdminUI" as UI
control ":VerifikasiController" as C
entity ":Dokumen" as DK
entity ":MitraCleaner" as M
entity ":Notifikasi" as NT

a --> UI : "1: bukaMenuVerifikasi()"
UI --> C : "2: ambilDaftarPengajuan()"
C --> M : "3: getMitraMenungguVerifikasi()"
M --> C : "4: daftarPengajuan"
C --> UI : "5: daftarPengajuan"
UI --> a : "6: tampilkanDaftarPengajuan()"
a --> UI : "7: pilihPengajuan(idMitra)"
UI --> C : "8: ambilDetailBerkas(idMitra)"
C --> DK : "9: getBerkasMitra(idMitra)"
DK --> C : "10: statusGagalAkses()  [Berkas Tidak Dapat Dibuka]"
C --> UI : "11: statusError()  [Berkas Tidak Dapat Dibuka]"
UI --> a : "12: tampilkanPesanErrorUnggahUlang()"
DK --> C : "13: detailBerkas  [Berkas Tersedia]"
C --> UI : "14: detailProfilDanBerkas"
UI --> a : "15: tampilkanDetailBerkasMitra()"
a --> UI : "16: periksaBerkas()"
a --> UI : "17: pilihMintaPerbaikan()  [Berkas Kurang Lengkap]"
UI --> C : "18: prosesMintaPerbaikan(idMitra)"
C --> NT : "19: kirimNotifikasiPerbaikan()"
NT --> C : "20: notifikasiTerkirim1"
C --> UI : "21: statusPerbaikanDikirim()"
UI --> a : "22: tampilkanStatusMintaPerbaikan()"
a --> UI : "23: pilihTolak(alasan)  [Tolak]"
UI --> C : "24: prosesPenolakan(idMitra,alasan)"
C --> M : "25: perbaruiStatusDitolak(idMitra)"
M --> C : "26: statusDitolakTersimpan"
C --> NT : "27: kirimNotifikasiPenolakan()"
NT --> C : "28: notifikasiTerkirim2"
C --> UI : "29: statusBerhasil1()"
UI --> a : "30: tampilkanKonfirmasiPenolakan()"
a --> UI : "31: pilihSetujui()  [Setujui]"
UI --> C : "32: prosesPersetujuan(idMitra)"
C --> M : "33: aktifkanAkunMitra(idMitra)"
M --> C : "34: akunDiaktifkan"
C --> NT : "35: kirimNotifikasiPersetujuan()"
NT --> C : "36: notifikasiTerkirim3"
C --> UI : "37: statusBerhasil2()"
UI --> a : "38: tampilkanKonfirmasiPersetujuan()"
@enduml
```

## UC16

```plantuml
@startuml UC16
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC16: Mengelola Paket Layanan

actor "Admin" as a
boundary ":PaketLayananUI" as UI
control ":PaketController" as C
entity ":PaketLayanan" as PL

a --> UI : "1: bukaMenuPaketLayanan()"
UI --> C : "2: ambilDaftarPaket()"
C --> PL : "3: getDaftarPaket()"
PL --> C : "4: daftarPaket"
C --> UI : "5: daftarPaket"
UI --> a : "6: tampilkanDaftarPaket()"
a --> UI : "7: pilihAksi(aksi)"
a --> UI : "8: isiFormPaketBaru(dataPaket)  [Tambah]"
UI --> C : "9: prosesTambahPaket(dataPaket)  [Tambah]"
a --> UI : "10: ubahInformasiPaket(dataPaket)  [Edit]"
UI --> C : "11: prosesEditPaket(dataPaket)  [Edit]"
a --> UI : "12: konfirmasiHapusPaket(idPaket)  [Hapus]"
UI --> C : "13: prosesHapusPaket(idPaket)  [Hapus]"
C --> C : "14: validasiData(dataPaket)"
C --> UI : "15: statusDiblokir()  [Paket Dipakai Order]"
UI --> a : "16: tampilkanPeringatanPaketDigunakan()"
C --> UI : "17: statusValidasiGagal()  [Data Tidak Valid]"
UI --> a : "18: tampilkanPesanValidasi()"
C --> UI : "19: statusError()  [Gagal Simpan]"
UI --> a : "20: tampilkanPesanError()"
C --> PL : "21: simpanPerubahan(dataPaket)  [Berhasil]"
PL --> C : "22: perubahanTersimpan"
C --> UI : "23: statusBerhasil()"
UI --> a : "24: tampilkanNotifikasiKeberhasilan()"
@enduml
```

## UC17

```plantuml
@startuml UC17
allow_mixing
skinparam linetype ortho
skinparam shadowing false
skinparam ranksep 70
skinparam nodesep 60
title UC17: Melihat Transaksi Seluruh Pengguna

actor "Admin" as a
boundary ":TransaksiUI" as UI
control ":TransaksiController" as C
entity ":Transaksi" as TR

a --> UI : "1: pilihMenuRiwayatTransaksi()"
UI --> C : "2: ambilSeluruhTransaksi()"
C --> TR : "3: getSeluruhTransaksi()"
TR --> C : "4: daftarTransaksi"
C --> UI : "5: daftarTransaksi"
UI --> a : "6: tampilkanSeluruhTransaksi()"
a --> UI : "7: terapkanFilterAtauCari(kriteria)"
UI --> C : "8: cariTransaksi(kriteria)"
C --> TR : "9: getTransaksiByKriteria(kriteria)"
TR --> C : "10: hasilPencarian"
C --> UI : "11: hasilPencarian"
UI --> a : "12: tampilkanHasilPencarian()"
a --> UI : "13: pilihIdTransaksi(idTransaksi)"
UI --> C : "14: ambilDetailTransaksi(idTransaksi)"
C --> TR : "15: getDetailTransaksi(idTransaksi)"
TR --> C : "16: detailTransaksi"
C --> UI : "17: detailTransaksi"
UI --> a : "18: tampilkanDetailTransaksi()"
@enduml
```
