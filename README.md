# Pembuat QR code

Bikin QR code untuk link, Wi-Fi atau WhatsApp langsung di browser. Tidak ada data yang dikirim ke server.

**Demo:** https://qr-code-two-gold.vercel.app (Vercel)

## Fitur
- **Link atau teks**: website, Google Form, nomor rekening, teks bebas
- **Wi-Fi**: tamu tinggal scan untuk tersambung (WPA/WEP/terbuka, jaringan tersembunyi)
- **WhatsApp**: nomor 08xx otomatis jadi format +62, bisa dengan pesan awal
- Atur warna, tingkat tahan rusak dan teks di bawah QR
- Peringatan kalau warna terlalu mirip dan QR bisa susah dipindai
- Unduh PNG (sampai 2048 px untuk dicetak) atau salin gambar
- Isian terakhir diingat browser

## Teknologi
HTML, CSS, JavaScript, Canvas, pustaka [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator).
