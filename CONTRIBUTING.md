# Kontribusi

Terima kasih sudah mau membantu. Paket ini kecil dan dijaga tetap berguna,
jadi aturan kontribusinya sederhana.

## Aturan isi

- Isi harus orisinal, ditulis sendiri dari praktik dan pengetahuan umum.
  Dilarang menyalin atau memparafrase skill, artikel, dan dokumentasi milik
  orang lain.
- Bahasa utama Indonesia bersih dan baku. Istilah teknis bahasa Inggris yang
  sudah umum boleh dipakai, misalnya hook, caption, dan storyboard.
- Setiap skill wajib berisi contoh konkret. Teori tanpa contoh tidak diterima.
- Jangan mengarang angka, hasil penelitian, dan klaim platform. Bila ragu,
  turunkan klaimnya atau tandai perlu cek.
- Jangan memasukkan token, kata sandi, data pribadi, dan aset berhak cipta.

## Format skill

Satu skill adalah satu folder di `skills/` berisi `SKILL.md` dengan struktur:

1. Frontmatter `name` dan `description`. Deskripsi menyebut dengan jelas
   kapan skill dipakai, karena agent memilih skill dari deskripsi itu.
2. Bagian kapan dipakai dan kapan tidak dipakai.
3. Langkah kerja berurutan.
4. Aturan keras, hal yang dilarang dan alasannya.
5. Contoh konkret yang bisa langsung ditiru.
6. Kesalahan umum.
7. Daftar periksa akhir.

Nama folder dan `name` memakai huruf kecil dan tanda hubung, misalnya
`caption-animasi`. Panjang yang baik sekitar 120 sampai 250 baris, padat dan
bisa langsung dipakai agent.

## Cara mengirim perubahan

1. Fork repo ini dan buat cabang baru.
2. Tulis atau perbaiki skill mengikuti format di atas.
3. Bila menambah skill baru, tambahkan barisnya di tabel README.md dan
   README.en.md.
4. Periksa tautan relatif menunjuk file yang ada.
5. Kirim pull request dengan penjelasan singkat, masalah apa yang diselesaikan
   perubahan ini dan contoh pemakaiannya.

Perbaikan kecil seperti salah ketik dan tautan rusak sangat diterima dan
tidak perlu diskusi panjang.
