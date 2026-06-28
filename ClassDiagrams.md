# Class Diagram Level Perancangan

```mermaid
classDiagram
    direction TB

    %% ════════════════════════════════════════════════════════════════════════
    %% FRAMEWORK / LIBRARY / EXTERNAL API
    %% ════════════════════════════════════════════════════════════════════════

    class ExpressApp {
        <<framework>>
        +listen(port)
        +use(middleware)
        +get(route, handler)
        +post(route, handler)
        +put(route, handler)
        +delete(route, handler)
    }

    class PrismaClient {
        <<ORM>>
        +connect()
        +disconnect()
        +findMany(model, query)
        +findUnique(model, query)
        +create(model, data)
        +update(model, query, data)
        +delete(model, query)
    }

    class JWTService {
        <<utility>>
        +sign(payload, secret) String
        +verify(token, secret) Object
        +decode(token) Object
    }

    class BcryptService {
        <<utility>>
        +hash(password, salt) String
        +compare(password, hash) Boolean
    }

    class MulterService {
        <<utility>>
        +upload(file, options) String
        +validateFileType(file) Boolean
        +validateFileSize(file) Boolean
    }

    class PDFKit {
        <<utility>>
        +addPage()
        +text(content, options)
        +pipe(stream)
        +end()
    }

    class MidtransGateway {
        <<external>>
        +createTransaction(data) Object
        +verifyTransaction(orderId) Object
        +getStatus(orderId) String
    }

    class FirebaseMessaging {
        <<external>>
        +sendNotification(token, payload) Boolean
        +sendToMultiple(tokens, payload) Boolean
    }

    class SocketIO {
        <<framework>>
        +on(event, callback)
        +emit(event, data)
        +to(room)
        +join(room)
    }

    %% ════════════════════════════════════════════════════════════════════════
    %% BOUNDARY — Route Handlers (UC01–UC17)
    %% ════════════════════════════════════════════════════════════════════════

    class RegistrasiUI {
        <<boundary>>
        +POST /api/auth/register(req, res)
        +validasiInputClient(data) Boolean
        +tampilkanPesanError(pesan)
        +tampilkanPesanRegistrasiBerhasil()
    }

    class ProfilUI {
        <<boundary>>
        +GET /api/profil(req, res)
        +PUT /api/profil(req, res)
        +tampilkanProfilPengguna(data)
        +tampilkanFormPerubahanData()
        +tampilkanPesanProfilDiperbarui()
    }

    class PemesananUI {
        <<boundary>>
        +GET /api/layanan(req, res)
        +GET /api/ruangan(req, res)
        +POST /api/pesanan(req, res)
        +tampilkanPilihanLayanan(data)
        +tampilkanMenuRuangan(data)
        +tampilkanFormFinal()
        +tampilkanLembarTagihan(data)
        +tampilkanPesanJadwalTidakTersedia()
    }

    class PembayaranUI {
        <<boundary>>
        +GET /api/tagihan/:id(req, res)
        +POST /api/pembayaran(req, res)
        +POST /api/pembayaran/konfirmasi(req, res)
        +tampilkanMetodePembayaran()
        +tampilkanRekeningTujuan(data)
        +tampilkanQRCode(data)
        +tampilkanPesanPembayaranBerhasil()
        +tampilkanPesanPembayaranGagal()
    }

    class StatusOrderUI {
        <<boundary>>
        +GET /api/order/aktif(req, res)
        +GET /api/order/:id/status(req, res)
        +tampilkanDaftarOrderAktif(data)
        +tampilkanDetailStatusOrder(data)
        +tampilkanPesanTidakAdaOrderAktif()
    }

    class ChatUI {
        <<boundary>>
        +GET /api/chat/:idOrder(req, res)
        +POST /api/chat(req, res)
        +tampilkanRiwayatChat(data)
        +tampilkanStatusTerkirim()
        +tampilkanStatusGagalTerkirim()
    }

    class RiwayatOrderUI {
        <<boundary>>
        +GET /api/order/riwayat(req, res)
        +GET /api/order/:id/detail(req, res)
        +tampilkanDaftarRiwayatOrder(data)
        +tampilkanDetailRiwayatOrder(data)
        +tampilkanPesanBelumAdaRiwayat()
    }

    class UlasanUI {
        <<boundary>>
        +GET /api/order/selesai(req, res)
        +POST /api/ulasan(req, res)
        +tampilkanFormUlasan()
        +tampilkanPesanUlasanBerhasilDikirim()
        +tampilkanPesanPilihRating()
    }

    class VerifikasiBerkasUI {
        <<boundary>>
        +POST /api/mitra/dokumen(req, res)
        +tampilkanFormUnggahDokumen()
        +tampilkanStatusMenungguVerifikasi()
        +tampilkanPesanErrorFile()
    }

    class PesananBaruUI {
        <<boundary>>
        +GET /api/mitra/pesanan/baru(req, res)
        +GET /api/mitra/pesanan/:id(req, res)
        +POST /api/mitra/pesanan/:id/terima(req, res)
        +POST /api/mitra/pesanan/:id/tolak(req, res)
        +tampilkanNotifikasiPesananBaru()
        +tampilkanFormDetailPesanan(data)
        +tampilkanPesananDiterima()
    }

    class StatusPengerjaanUI {
        <<boundary>>
        +GET /api/mitra/order/aktif(req, res)
        +PUT /api/mitra/order/:id/status(req, res)
        +tampilkanDaftarOrderAktif(data)
        +tampilkanDetailDanPilihanStatus(data)
        +tampilkanKonfirmasiStatusDiperbarui()
        +tampilkanPeringatanKonfirmasiUlang()
    }

    class RiwayatPengerjaanUI {
        <<boundary>>
        +GET /api/mitra/order/riwayat(req, res)
        +GET /api/mitra/order/:id/detail(req, res)
        +tampilkanDaftarRiwayatPengerjaan(data)
        +tampilkanDetailPengerjaan(data)
        +tampilkanPesanBelumAdaRiwayat()
        +tampilkanPesanErrorDanCobaLagi()
    }

    class PenghasilanUI {
        <<boundary>>
        +GET /api/mitra/penghasilan(req, res)
        +POST /api/mitra/laporan(req, res)
        +GET /api/mitra/laporan/:id/unduh(req, res)
        +tampilkanRingkasanPenghasilan(data)
        +tampilkanPesanBelumAdaPenghasilan()
        +tampilkanOpsiPeriodeLaporan()
        +tampilkanPratinjauLaporan(data)
        +unduhLaporanPDF()
        +tampilkanPesanTidakAdaData()
        +tampilkanPesanErrorCobaKembali()
    }

    class ManajemenPenggunaUI {
        <<boundary>>
        +GET /api/admin/pengguna(req, res)
        +GET /api/admin/pengguna/:id(req, res)
        +PUT /api/admin/pengguna/:id(req, res)
        +DELETE /api/admin/pengguna/:id(req, res)
        +tampilkanDaftarPengguna(data)
        +tampilkanDetailPengguna(data)
        +tampilkanKonfirmasi()
        +tampilkanNotifikasiKeberhasilan()
        +tampilkanPeringatanOrderAktif()
        +tampilkanPesanError()
    }

    class VerifikasiAdminUI {
        <<boundary>>
        +GET /api/admin/verifikasi(req, res)
        +GET /api/admin/verifikasi/:id(req, res)
        +PUT /api/admin/verifikasi/:id/setujui(req, res)
        +PUT /api/admin/verifikasi/:id/tolak(req, res)
        +PUT /api/admin/verifikasi/:id/perbaikan(req, res)
        +tampilkanDaftarPengajuan(data)
        +tampilkanDetailBerkasMitra(data)
        +tampilkanKonfirmasiPersetujuan()
        +tampilkanKonfirmasiPenolakan()
        +tampilkanStatusMintaPerbaikan()
        +tampilkanPesanErrorUnggahUlang()
    }

    class PaketLayananUI {
        <<boundary>>
        +GET /api/admin/paket(req, res)
        +POST /api/admin/paket(req, res)
        +PUT /api/admin/paket/:id(req, res)
        +DELETE /api/admin/paket/:id(req, res)
        +tampilkanDaftarPaket(data)
        +tampilkanPesanValidasi()
        +tampilkanPeringatanPaketDigunakan()
        +tampilkanNotifikasiKeberhasilan()
    }

    class TransaksiUI {
        <<boundary>>
        +GET /api/admin/transaksi(req, res)
        +GET /api/admin/transaksi/:id(req, res)
        +POST /api/admin/transaksi/filter(req, res)
        +tampilkanSeluruhTransaksi(data)
        +tampilkanHasilPencarian(data)
        +tampilkanDetailTransaksi(data)
    }

    %% ════════════════════════════════════════════════════════════════════════
    %% CONTROLLER — Business Logic
    %% ════════════════════════════════════════════════════════════════════════

    class UserController {
        <<control>>
        -jwtService : JWTService
        -bcryptService : BcryptService
        +prosesRegistrasi(dataRegistrasi) Boolean
        +validasiData(data) Boolean
        +ambilDataProfil(idUser) Object
        +prosesPerubahanData(idUser, dataBaru) Boolean
    }

    class PemesananController {
        <<control>>
        +ambilDaftarLayanan() Array
        +ambilJenisRuangan() Array
        +submitFormFinal(alamat, waktu) Object
        +prosesPemesanan(dataPesanan) Object
        +cekKetersediaanJadwal(waktu) Boolean
    }

    class PembayaranController {
        <<control>>
        -midtransGateway : MidtransGateway
        +prosesPembayaran(idPesanan, metode) Object
        +buatTransaksiMBanking(idPesanan) Object
        +buatTransaksiEWallet(idPesanan) Object
        +terimaKonfirmasiBank(data) Boolean
        +terimaKonfirmasiEWallet(data) Boolean
        +verifikasiPembayaran(idPembayaran) Boolean
    }

    class OrderController {
        <<control>>
        +ambilOrderAktif(idPengguna) Array
        +ambilDetailStatus(idOrder) Object
        +ambilRiwayatOrder(idPengguna) Array
        +ambilDetailRiwayat(idOrder) Object
    }

    class ChatController {
        <<control>>
        -socketIO : SocketIO
        +ambilRiwayatChat(idOrder) Array
        +kirimPesan(idOrder, isiPesan, idPengirim) Object
        +cekKoneksi() Boolean
    }

    class UlasanController {
        <<control>>
        +ambilOrderSelesai(idPengguna) Array
        +prosesUlasan(idOrder, rating, komentar) Boolean
        +validasiInput(rating) Boolean
    }

    class BerkasController {
        <<control>>
        -multerService : MulterService
        +prosesUnggahDokumen(idMitra, file) Boolean
        +validasiDokumen(file) Boolean
    }

    class VerifikasiPesananController {
        <<control>>
        +ambilDetailPesanan(idPesanan) Object
        +prosesTerimaPesanan(idPesanan) Boolean
        +prosesTolakPesanan(idPesanan) Boolean
        +cekKetersediaanMitraLain(idPesanan) Object
        +alihkanPesanan(idPesanan, idMitraLain) Boolean
    }

    class PengerjaanController {
        <<control>>
        +ambilOrderAktif(idMitra) Array
        +prosesPerubahanStatus(idOrder, statusBaru) Boolean
        +validasiPerubahanStatus(statusLama, statusBaru) Boolean
        +ambilRiwayatPengerjaan(idMitra) Array
        +ambilDetailPengerjaan(idOrder) Object
    }

    class PenghasilanController {
        <<control>>
        +ambilDataPenghasilan(idMitra) Object
        +hitungTotalPenghasilan(daftarOrder) Float
    }

    class LaporanController {
        <<control>>
        -pdfKit : PDFKit
        +prosesBuatLaporan(idMitra, periode) Object
        +prosesUnduhLaporan(idLaporan) File
    }

    class PenggunaController {
        <<control>>
        +ambilDaftarPengguna() Array
        +ambilDetailPengguna(idPengguna) Object
        +prosesAksi(aksi, idPengguna) Boolean
        +cariAtauFilter(kriteria) Array
    }

    class VerifikasiController {
        <<control>>
        +ambilDaftarPengajuan() Array
        +ambilDetailBerkas(idMitra) Object
        +prosesMintaPerbaikan(idMitra) Boolean
        +prosesPenolakan(idMitra, alasan) Boolean
        +prosesPersetujuan(idMitra) Boolean
    }

    class PaketController {
        <<control>>
        +ambilDaftarPaket() Array
        +prosesTambahPaket(dataPaket) Boolean
        +prosesEditPaket(idPaket, dataPaket) Boolean
        +prosesHapusPaket(idPaket) Boolean
        +validasiData(dataPaket) Boolean
    }

    class TransaksiController {
        <<control>>
        +ambilSeluruhTransaksi() Array
        +cariTransaksi(kriteria) Array
        +ambilDetailTransaksi(idTransaksi) Object
    }

    class NotifikasiController {
        <<control>>
        -firebaseMessaging : FirebaseMessaging
        +kirimNotifikasi(idPenerima, tipe, pesan) Boolean
        +kirimKonfirmasiKePengguna(idPesanan) Boolean
        +kirimNotifikasiKeMitraLain(idMitra, idPesanan) Boolean
        +kirimNotifikasiPerbaikan(idMitra) Boolean
        +kirimNotifikasiPenolakan(idMitra) Boolean
        +kirimNotifikasiPersetujuan(idMitra) Boolean
    }

    %% ════════════════════════════════════════════════════════════════════════
    %% ENTITY — Data Models (via Prisma)
    %% ════════════════════════════════════════════════════════════════════════

    class PenggunaJasaEntity {
        <<entity>>
        +idPengguna : int
        +nama : varchar
        +email : varchar
        +passwordHash : varchar
        +nomorTelepon : varchar
        +alamat : text
        +statusAkun : varchar
        +fcmToken : varchar
        +createdAt : datetime
        +updatedAt : datetime
        +simpanDataPenggunaJasa(data) PenggunaJasaEntity
        +perbaruiDataPenggunaJasa(idPengguna, data) PenggunaJasaEntity
        +getDaftarPenggunaJasa() Array
        +getById(id) PenggunaJasaEntity
        +getByEmail(email) PenggunaJasaEntity
    }

    class MitraCleanerEntity {
        <<entity>>
        +idMitra : int
        +nama : varchar
        +email : varchar
        +passwordHash : varchar
        +nomorTelepon : varchar
        +rating : float
        +jumlahUlasan : int
        +statusVerifikasi : varchar
        +statusAkun : varchar
        +fcmToken : varchar
        +createdAt : datetime
        +updatedAt : datetime
        +simpanDataMitraCleaner(data) MitraCleanerEntity
        +perbaruiDataMitraCleaner(idMitra, data) MitraCleanerEntity
        +perbaruiRatingMitra(idMitra) Boolean
        +aktifkanAkunMitra(idMitra) Boolean
        +perbaruiStatusVerifikasi(idMitra, status) Boolean
        +getMitraMenungguVerifikasi() Array
        +getInfoMitra(idMitra) MitraCleanerEntity
        +getById(id) MitraCleanerEntity
        +getMitraAktifSelainId(idMitra) Array
    }

    class PesananEntity {
        <<entity>>
        +idPesanan : int
        +idPengguna : int
        +idMitra : int
        +idLayanan : int
        +idRuangan : int
        +alamat : text
        +waktuPembersihan : datetime
        +statusPesanan : varchar
        +totalHarga : float
        +tanggalPesan : datetime
        +simpanPesanan(data) PesananEntity
        +perbaruiStatusDibayar(idPesanan) Boolean
        +perbaruiStatusDiterima(idPesanan) Boolean
        +simpanStatusBaru(idPesanan, status) Boolean
        +alihkanPesanan(idPesanan, idMitraLain) Boolean
        +batalkanPesanan(idPesanan) Boolean
        +getOrderAktifPengguna(idPengguna) Array
        +getOrderAktifMitra(idMitra) Array
        +getOrderSelesaiAtauDibatalkan(idPengguna) Array
        +getRiwayatPengerjaan(idMitra) Array
        +getDetailPesanan(idPesanan) PesananEntity
        +getDetailStatus(idOrder) Object
        +getOrderSelesai(idPengguna) Array
        +getDetailPengerjaan(idOrder) Object
        +getDataPenghasilan(idMitra, periode) Array
    }

    class LayananEntity {
        <<entity>>
        +idLayanan : int
        +namaLayanan : varchar
        +deskripsi : text
        +hargaDasar : float
        +getLayananTersedia() Array
        +getById(idLayanan) LayananEntity
    }

    class RuanganEntity {
        <<entity>>
        +idRuangan : int
        +idPaket : int
        +jenisRuangan : varchar
        +hargaTambahan : float
        +getJenisRuangan() Array
        +getByPaket(idPaket) Array
        +getById(idRuangan) RuanganEntity
    }

    class PaketLayananEntity {
        <<entity>>
        +idPaket : int
        +idLayanan : int
        +namaPaket : varchar
        +deskripsi : text
        +harga : float
        +statusAktif : boolean
        +createdAt : datetime
        +getDaftarPaket() Array
        +getPaketByLayanan(idLayanan) Array
        +simpanPaketBaru(data) PaketLayananEntity
        +perbaruiPaket(idPaket, data) PaketLayananEntity
        +hapusPaket(idPaket) Boolean
        +cekDigunakanOrderAktif(idPaket) Boolean
    }

    class TagihanEntity {
        <<entity>>
        +idTagihan : int
        +idPesanan : int
        +rincianBiaya : text
        +totalTagihan : float
        +tanggalTagihan : datetime
        +buatTagihan(idPesanan) TagihanEntity
        +getByPesanan(idPesanan) TagihanEntity
    }

    class PembayaranEntity {
        <<entity>>
        +idPembayaran : int
        +idPesanan : int
        +metode : varchar
        +jumlah : float
        +statusPembayaran : varchar
        +nomorRekening : varchar
        +qrCode : text
        +tanggalBayar : datetime
        +buatTransaksiMBanking(idPesanan) PembayaranEntity
        +buatTransaksiEWallet(idPesanan) PembayaranEntity
        +perbaruiStatus(idPembayaran, status) Boolean
        +getByPesanan(idPesanan) PembayaranEntity
    }

    class TransaksiEntity {
        <<entity>>
        +idTransaksi : int
        +idPesanan : int
        +idPengguna : int
        +jumlah : float
        +tipe : varchar
        +tanggal : datetime
        +buatTransaksi(data) TransaksiEntity
        +getSeluruhTransaksi() Array
        +getTransaksiByKriteria(kriteria) Array
        +getDetailTransaksi(id) TransaksiEntity
        +getByPengguna(idPengguna) Array
    }

    class UlasanEntity {
        <<entity>>
        +idUlasan : int
        +idPesanan : int
        +idPengguna : int
        +idMitra : int
        +rating : int
        +komentar : text
        +tanggalUlasan : datetime
        +simpanUlasan(data) UlasanEntity
        +getByMitra(idMitra) Array
        +getByPengguna(idPengguna) Array
    }

    class PesanEntity {
        <<entity>>
        +idPesan : int
        +idOrder : int
        +idPengirim : int
        +rolePengirim : varchar
        +isiPesan : text
        +waktuKirim : datetime
        +statusTerkirim : boolean
        +simpanPesan(data) PesanEntity
        +getRiwayatPesan(idOrder) Array
    }

    class NotifikasiEntity {
        <<entity>>
        +idNotifikasi : int
        +idPenerima : int
        +rolePenerima : varchar
        +tipe : varchar
        +isiNotifikasi : text
        +waktuKirim : datetime
        +statusDibaca : boolean
        +simpanNotifikasi(data) NotifikasiEntity
        +getByPenerima(idPenerima) Array
    }

    class DokumenEntity {
        <<entity>>
        +idDokumen : int
        +idMitra : int
        +namaFile : varchar
        +tipeFile : varchar
        +ukuranFile : int
        +urlFile : varchar
        +statusVerifikasi : varchar
        +catatanAdmin : text
        +simpanDokumen(data) DokumenEntity
        +getBerkasMitra(idMitra) Array
        +perbaruiStatusVerifikasi(idDokumen, status) Boolean
    }

    class LaporanEntity {
        <<entity>>
        +idLaporan : int
        +idMitra : int
        +periode : varchar
        +totalPenghasilan : float
        +urlFilePDF : varchar
        +tanggalCetak : datetime
        +buatDokumenLaporan(data) LaporanEntity
        +getLaporanById(id) LaporanEntity
        +getByMitra(idMitra) Array
    }

    %% ════════════════════════════════════════════════════════════════════════
    %% RELASI: ExpressApp → Boundary
    %% ════════════════════════════════════════════════════════════════════════

    ExpressApp --> RegistrasiUI
    ExpressApp --> ProfilUI
    ExpressApp --> PemesananUI
    ExpressApp --> PembayaranUI
    ExpressApp --> StatusOrderUI
    ExpressApp --> ChatUI
    ExpressApp --> RiwayatOrderUI
    ExpressApp --> UlasanUI
    ExpressApp --> VerifikasiBerkasUI
    ExpressApp --> PesananBaruUI
    ExpressApp --> StatusPengerjaanUI
    ExpressApp --> RiwayatPengerjaanUI
    ExpressApp --> PenghasilanUI
    ExpressApp --> ManajemenPenggunaUI
    ExpressApp --> VerifikasiAdminUI
    ExpressApp --> PaketLayananUI
    ExpressApp --> TransaksiUI

    %% ════════════════════════════════════════════════════════════════════════
    %% RELASI: Boundary → Controller
    %% ════════════════════════════════════════════════════════════════════════

    RegistrasiUI      --> UserController
    ProfilUI          --> UserController
    PemesananUI       --> PemesananController
    PembayaranUI      --> PembayaranController
    StatusOrderUI     --> OrderController
    ChatUI            --> ChatController
    RiwayatOrderUI    --> OrderController
    UlasanUI          --> UlasanController
    VerifikasiBerkasUI --> BerkasController
    PesananBaruUI     --> VerifikasiPesananController
    StatusPengerjaanUI --> PengerjaanController
    RiwayatPengerjaanUI --> PengerjaanController
    PenghasilanUI     --> PenghasilanController
    PenghasilanUI     --> LaporanController
    ManajemenPenggunaUI --> PenggunaController
    VerifikasiAdminUI --> VerifikasiController
    PaketLayananUI    --> PaketController
    TransaksiUI       --> TransaksiController

    %% ════════════════════════════════════════════════════════════════════════
    %% RELASI: Controller → Entity
    %% ════════════════════════════════════════════════════════════════════════

    UserController --> PenggunaJasaEntity
    UserController --> MitraCleanerEntity
    UserController --> NotifikasiController

    PemesananController --> LayananEntity
    PemesananController --> RuanganEntity
    PemesananController --> PesananEntity
    PemesananController --> TagihanEntity

    PembayaranController --> PembayaranEntity
    PembayaranController --> PesananEntity
    PembayaranController --> TransaksiEntity
    PembayaranController --> NotifikasiController

    OrderController --> PesananEntity
    OrderController --> MitraCleanerEntity

    ChatController --> PesanEntity
    ChatController --> NotifikasiController

    UlasanController --> PesananEntity
    UlasanController --> UlasanEntity
    UlasanController --> MitraCleanerEntity

    BerkasController --> DokumenEntity
    BerkasController --> MitraCleanerEntity

    VerifikasiPesananController --> PesananEntity
    VerifikasiPesananController --> MitraCleanerEntity
    VerifikasiPesananController --> NotifikasiController

    PengerjaanController --> PesananEntity
    PengerjaanController --> NotifikasiController

    PenghasilanController --> PesananEntity

    LaporanController --> PesananEntity
    LaporanController --> LaporanEntity

    PenggunaController --> PenggunaJasaEntity
    PenggunaController --> MitraCleanerEntity
    PenggunaController --> PesananEntity
    PenggunaController --> NotifikasiController

    VerifikasiController --> DokumenEntity
    VerifikasiController --> MitraCleanerEntity
    VerifikasiController --> NotifikasiController

    PaketController --> PaketLayananEntity
    PaketController --> PesananEntity

    TransaksiController --> TransaksiEntity

    NotifikasiController --> NotifikasiEntity

    %% ════════════════════════════════════════════════════════════════════════
    %% RELASI: Controller → Library / External
    %% ════════════════════════════════════════════════════════════════════════

    UserController      ..> JWTService
    UserController      ..> BcryptService
    PembayaranController ..> MidtransGateway
    BerkasController    ..> MulterService
    ChatController      ..> SocketIO
    LaporanController   ..> PDFKit
    NotifikasiController ..> FirebaseMessaging

    %% ════════════════════════════════════════════════════════════════════════
    %% RELASI: Entity → ORM
    %% ════════════════════════════════════════════════════════════════════════

    PenggunaJasaEntity  ..> PrismaClient
    MitraCleanerEntity  ..> PrismaClient
    PesananEntity       ..> PrismaClient
    LayananEntity       ..> PrismaClient
    RuanganEntity       ..> PrismaClient
    PaketLayananEntity  ..> PrismaClient
    TagihanEntity       ..> PrismaClient
    PembayaranEntity    ..> PrismaClient
    TransaksiEntity     ..> PrismaClient
    UlasanEntity        ..> PrismaClient
    PesanEntity         ..> PrismaClient
    NotifikasiEntity    ..> PrismaClient
    DokumenEntity       ..> PrismaClient
    LaporanEntity       ..> PrismaClient

    %% ════════════════════════════════════════════════════════════════════════
    %% RELASI ANTAR ENTITY (Foreign Key / Domain)
    %% ════════════════════════════════════════════════════════════════════════

    PenggunaJasaEntity  "1" --> "0..*" PesananEntity       : membuat
    PenggunaJasaEntity  "1" --> "0..*" UlasanEntity        : memberikan
    PenggunaJasaEntity  "1" --> "0..*" PesanEntity         : mengirim
    PenggunaJasaEntity  "1" --> "0..*" NotifikasiEntity    : menerima
    PenggunaJasaEntity  "1" --> "0..*" TransaksiEntity     : memiliki riwayat

    MitraCleanerEntity  "1" --> "0..*" PesananEntity       : mengerjakan
    MitraCleanerEntity  "1" --> "0..*" DokumenEntity       : mengunggah
    MitraCleanerEntity  "1" --> "0..*" LaporanEntity       : mencetak
    MitraCleanerEntity  "1" --> "0..*" UlasanEntity        : menerima
    MitraCleanerEntity  "1" --> "0..*" PesanEntity         : mengirim
    MitraCleanerEntity  "1" --> "0..*" NotifikasiEntity    : menerima

    LayananEntity       "1" --> "1..*" PaketLayananEntity  : memiliki paket
    PaketLayananEntity  "1" --> "1..*" RuanganEntity       : mencakup ruangan

    PesananEntity       "1" --> "1"    TagihanEntity       : menghasilkan
    PesananEntity       "1" --> "0..1" PembayaranEntity    : dilunasi dengan
    PesananEntity       "1" --> "0..1" UlasanEntity        : menerima
    PesananEntity       "1" --> "0..*" PesanEntity         : memiliki riwayat chat
    PesananEntity       "1" --> "1"    TransaksiEntity     : dicatat dalam
    PesananEntity       "1" --> "1"    LayananEntity       : menggunakan
    PesananEntity       "1" --> "1"    RuanganEntity       : mencakup

    PembayaranEntity    "1" --> "1"    TransaksiEntity     : menghasilkan
    LaporanEntity       "0..*" --> "1..*" PesananEntity    : merangkum data
    DokumenEntity       "0..*" --> "1"   MitraCleanerEntity : milik
```
