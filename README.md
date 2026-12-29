# Lucent Live

Lucent, pertapa manhua 2.5D yang interaktif untuk TikTok LIVE. Semuanya ada di `index.html`, tanpa proses build.

## Cara pakai

1. Buka halamannya di Chrome, lalu buka **Sambungkan ke LIVE**.
2. Isi username TikTok, kode Euler Stream (gift, komentar, follow), dan kode Gemini (tanya jawab, boleh dikosongkan).
3. Mulai LIVE di TikTok dengan mode **Mobile gaming**. Pilih topik game yang tegak, misalnya Wordscapes, supaya siarannya ikut tegak. Topik game mendatar membuat gambarnya kecil di tengah.
4. Kembali ke halaman ini, tekan **Sambungkan**, lalu **Layar bersih**.

## Suara dan musik

- **Suara Lucent**: 185 kalimat sudah direkam dengan suara AI (Google, suara Algieba) dan disimpan di folder `suara/`, jadi tidak kena jatah harian. Nama berkasnya sidik jari dari teksnya, jadi kalimat yang diubah perlu direkam ulang. Jawaban AI yang dikarang langsung memakai suara yang sama lewat kode Gemini. Kalau jatah hariannya habis, jawabannya tampil sebagai teks dengan kalimat pembuka dari rekaman.
- **Musik sendiri**: pilih file audio dari HP. File hanya tersimpan di HP itu.
- **Catatan live**: daftar kejadian terakhir, dipakai saat mencari penyebab masalah. Kode tidak ikut tertulis.

## Kegiatan naga dan Lucent

Naga dan Lucent berganti kegiatan sendiri: makan persik, menyembur api, minum teh, mengejar mutiara, menulis aksara, membaca kitab, main suling, tidur, balapan pedang, mengintip kamera, melayang, dan menulis aksara Tiongkok.

- Penonton bisa memicunya lewat komentar: `makan`, `sembur`, `suling`, `ngeteh`, `tidur`, `kitab`, `mutiara`, `melayang`, `intip`, `tulis`.
- Aksara Tiongkok muncul sendiri: digores cahaya satu per satu, terkumpul dari butir cahaya, atau delapan aksara mengitari Lucent. Ada 14 aksara. Pemicunya `tulis` diikuti kata, misalnya `tulis sabar`, `tulis naga`, `tulis hoki`. Datanya di `const AKS`.
- `nasihat` membuat Lucent membacakan pepatah Tiongkok kuno lengkap dengan aksara aslinya. Daftarnya di `const PEPATAH`, ada 30. Satu pepatah baru terulang setelah semuanya terucap.
- **Coba aksi** memutar kegiatan satu per satu untuk dicek sebelum live.
- **Ngobrol sendiri** menyalakan atau mematikan gumaman Lucent saat sepi. Kalimatnya ada di `const GUMAM` di dalam `index.html`.

## Tes sebelum live

Tombol **Tes sebelum live** membuka panel kecil untuk mencoba gift, tap-tap, follow, naik tingkat, dan komentar. Jalurnya sama dengan LIVE. Semua hasil tes dihapus saat **Selesai** ditekan atau saat LIVE disambungkan, dan panelnya tidak bisa dibuka selama LIVE.

## Penting

Jangan pernah menulis kode Euler Stream atau Gemini di dalam file atau di repo ini. Kode cukup diketik di halamannya dan hanya tersimpan di HP yang dipakai.
