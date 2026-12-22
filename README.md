# WarungPrivasi

Demo edukasi pembayaran privat untuk UMKM Indonesia, dibuat untuk
BNB Chain Privacy Hackathon — track AnomaPay ("Onchain Privacy Made Easy").

**Semua angka di demo ini simulasi.** Tidak ada dana sungguhan, tidak ada
dompet terhubung, bukan ajakan investasi.

## Apa ini?

Pemilik warung yang menerima pembayaran crypto di alamat publik membuat
semua orang bisa melihat omzet, pemasok, dan saldonya selamanya. Di dunia
nyata, buku kas warung tidak ditempel di pintu.

WarungPrivasi adalah satu halaman web berbahasa Indonesia (dengan ringkasan
Inggris untuk juri) yang menunjukkan bedanya:

1. **Bandingkan** — pembayaran publik vs pembayaran terlindung AnomaPay,
   berdampingan, dengan simulasi interaktif "Kirim Rp50.000 ke pemasok".
2. **Simulasi kas warung** — kelola kas satu hari, lalu tekan
   "Lihat sebagai orang luar" untuk melihat apa yang bocor ke publik.
3. **Panduan jujur** — apa yang privat, apa yang tetap publik
   (deposit & penarikan), dan batasan privasi apa adanya.

## English summary

WarungPrivasi is a one-page educational demo in Indonesian (with English
summaries) that makes onchain privacy easy for small warung/UMKM owners to
understand: a side-by-side public vs shielded payment comparison, an
interactive simulated cashbook with an "outsider view", and an honest guide
to what AnomaPay keeps private and what stays public. All figures are
simulated; no real funds are involved.

## Cara menjalankan

Situs statis satu berkas. Buka `index.html` di browser, atau sajikan
dengan server statis apa pun:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Tanpa dependensi, tanpa API key, tanpa data pribadi.

## Kejujuran privasi

- Transfer di dalam shielded pool AnomaPay: privat antar-pihak terlibat.
- Total saldo pool: publik.
- Deposit masuk dan penarikan keluar: publik di chain asal.
- Privasi bukan anonimitas mutlak; metadata waktu/jumlah bisa memberi petunjuk.
- Bukan alat untuk menghindari hukum atau pajak.

Dokumentasi resmi AnomaPay: https://docs.anoma.net

Dibuat dengan bantuan AI (LLM-assisted, sesuai aturan track AnomaPay).

## Lisensi

MIT — lihat berkas [LICENSE](LICENSE).
