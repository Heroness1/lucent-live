# Lucent Live

Lucent, pertapa manhua 2.5D yang interaktif untuk TikTok LIVE. Semuanya ada di `index.html`, tanpa proses build.

## Cara pakai

1. Buka halamannya di Chrome, lalu buka **Sambungkan ke LIVE**.
2. Isi username TikTok, kode Euler Stream (gift, komentar, follow), dan kode Gemini (tanya jawab, boleh dikosongkan).
3. Mulai LIVE di TikTok dengan mode **Mobile gaming**. Pilih topik game yang tegak, misalnya Wordscapes, supaya siarannya ikut tegak. Topik game mendatar membuat gambarnya kecil di tengah.
4. Kembali ke halaman ini, tekan **Sambungkan**, lalu **Layar bersih**.

## Suara dan musik

- **Suara Lucent**: suara AI Google memakai kode Gemini yang sama. Kalau jatah hariannya habis, halaman kembali memakai suara HP.
- **Musik sendiri**: pilih file audio dari HP. File hanya tersimpan di HP itu.
- **Catatan live**: daftar kejadian terakhir, dipakai saat mencari penyebab masalah. Kode tidak ikut tertulis.

## Kegiatan naga dan Lucent

Naga dan Lucent berganti kegiatan sendiri: makan persik, menyembur api, minum teh, mengejar mutiara, menulis aksara, membaca kitab, main suling, tidur, balapan pedang, mengintip kamera, melayang, dan menulis aksara Tiongkok.

- Penonton bisa memicunya lewat komentar: `makan`, `sembur`, `suling`, `ngeteh`, `tidur`, `kitab`, `mutiara`, `melayang`, `intip`, `tulis`.
- Aksara Tiongkok: naga menulis dengan api, terbang membentuk aksara, atau memuntahkan delapan aksara yang mengitari Lucent. Ada 14 aksara, urutan goresannya benar. Pemicunya `tulis` diikuti kata, misalnya `tulis sabar`, `tulis naga`, `tulis hoki`. Datanya di `const AKS`.
- `nasihat` membuat Lucent membacakan pepatah Tiongkok kuno lengkap dengan aksara aslinya. Daftarnya di `const PEPATAH`.
- **Coba aksi** memutar kegiatan satu per satu untuk dicek sebelum live.
- **Ngobrol sendiri** menyalakan atau mematikan gumaman Lucent saat sepi. Kalimatnya ada di `const GUMAM` di dalam `index.html`.

## Penting

Jangan pernah menulis kode Euler Stream atau Gemini di dalam file atau di repo ini. Kode cukup diketik di halamannya dan hanya tersimpan di HP yang dipakai.
