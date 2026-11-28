# SIKEBUT — Aplikasi Identifikasi Kebutuhan Pengadaan

SIKEBUT adalah aplikasi web untuk **identifikasi kebutuhan pengadaan** di lingkungan pemerintah daerah (Biro Pengadaan Barang dan Jasa). PPK mengisi kebutuhan paket pengadaan lewat formulir dinamis, verifikator memeriksa dan memberi catatan per field, lalu paket yang lolos ditandai final — dengan data program, kegiatan, dan pagu yang terpadu dengan SIPD-RI.

Repo ini adalah **frontend**-nya (Next.js). Backend API (Laravel, autentikasi Sanctum) berjalan terpisah dan diakses lewat variabel `API_URL`.

## Modul WhatsApp Gateway

SIKEBUT punya modul **WhatsApp Gateway** bawaan (`/dashboard/wa-gateway`) untuk mengirim notifikasi WhatsApp terkait paket pengadaan:

- **Multi-device** — tambah beberapa nomor/device WhatsApp, masing-masing dengan nama, nomor, status aktif, dan prioritas.
- **Koneksi via QR** — scan QR untuk menghubungkan device; status terpantau real-time: Terhubung, Menghubungkan, Terputus, Diblokir, Logout, Menunggu Scan.
- **Kirim pesan & tes kirim** — kirim pesan percobaan ke satu nomor langsung dari dashboard.
- **Log pesan** — riwayat pengiriman dengan status Pending / Sent / Failed, lengkap dengan nomor tujuan, isi pesan, dan paket pengadaan terkait.
- **Heartbeat device** — status koneksi tiap device dipantau berkala (refresh otomatis tiap 10 detik di dashboard).

> Catatan jujur soal cakupan: modul ini adalah gateway notifikasi di dalam SIKEBUT — bukan aplikasi blast/SaaS terpisah. Tidak ada campaign blasting massal, sewa/jual nomor, top-up/kredit, atau withdrawal di repo ini.

## Fitur utama SIKEBUT

- **Formulir dinamis 5 jenis** — Barang, Konstruksi, Jasa Lainnya, Konsultansi, dan Swakelola; tiap jenis punya isian yang sesuai (metode pengadaan, e-katalog, TKDN, DED, kontrak tahun jamak, dan lain-lain).
- **Terpadu dengan SIPD-RI** — program, kegiatan, sub kegiatan, dan pagu APBD diambil langsung dari data SIPD-RI.
- **Identifikasi RKBMD** — cek ketersediaan aset (pengadaan & pemeliharaan) sebelum mengusulkan, untuk mencegah pembelian ganda.
- **Pagu & standar harga** — pilih standar harga dan isi pagu paket dengan jaminan tidak melebihi sisa anggaran pada sub kegiatan terkait.
- **Review & notifikasi** — alur verifikasi berjenjang PPK → Verifikator dengan catatan per field dan notifikasi real-time di setiap perubahan status.
- **Laporan & ekspor Excel** — rekap kebutuhan, laporan penyedia & swakelola, hingga berita acara.

## Alur kerja

1. **Admin** membuat akun Kepala OPD dan Verifikator; Kepala OPD membuat akun Kepala Sub Unit; Kepala Sub Unit membuat akun PPK dan memetakan ke sub kegiatan.
2. **PPK** mengisi identifikasi kebutuhan (paket) sesuai sub kegiatan, termasuk anggaran dari standar harga — pagu tidak boleh melebihi sisa anggaran.
3. Paket disimpan sebagai draft, lalu **diverifikasi**. Verifikator bisa memberi komentar global maupun per field; paket yang perlu perbaikan dikembalikan, yang sudah benar ditandai final/selesai.

## Teknologi

| Lapisan | Teknologi |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript |
| UI | Tailwind CSS 4, shadcn/ui (Radix), lucide-react, Framer Motion |
| Auth | NextAuth v5 (beta), Laravel Sanctum (Bearer token) |
| Data | API `/api/v1` (Laravel), validasi Zod + React Hook Form |
| Deploy | Dockerfile & `docker-compose.yml` tersedia |

## Menjalankan

```bash
npm install
npm run dev        # http://localhost:3000
```

Buat file `.env.local` dan isi URL backend-nya (default di kode: `http://127.0.0.1:8000`):

```env
API_URL=http://127.0.0.1:8000
```

Perintah lain:

```bash
npm run build      # build produksi
npm run start      # jalankan hasil build
npm run lint
```

## Struktur repo

```
app/
  dashboard/
    identifikasi/     # entri & verifikasi paket kebutuhan
    wa-gateway/       # dashboard WhatsApp Gateway
    laporan/ rkbmd/ sipd/ users/ ...
  api/
    wa-gateway/       # proxy ke backend: status, devices, messages
    identifikasi/ laporan/ sipd/ ...
components/           # UI, sidebar, formulir identifikasi, notifikasi
lib/                  # client API, Sanctum, permissions, mock data referensi
types/                # tipe data (termasuk wa-gateway)
docs/                 # PRD, alur, dan dokumentasi API backend
```

Dokumentasi lebih rinci ada di `docs/` — mulai dari `docs/identifikasi.md` (PRD formulir), `docs/alur.md` (alur verifikasi), dan `docs/SUMMARY-API.md` (endpoint backend).

## Status

Dalam pengembangan aktif. Dibangun untuk Biro Pengadaan Barang dan Jasa — penggunaan di luar konteks tersebut perlu penyesuaian data referensi (SIPD, RKBMD, SKPD).
