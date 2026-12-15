---
name: threejs-adegan-pendek
description: Membangun adegan Three.js pendek untuk animasi dan web, termasuk struktur scene, kamera, cahaya, material, animasi dan easing, performa, reduced motion, serta ekspor frame dan video. Pakai saat pengguna meminta adegan 3D di browser, animasi Three.js, latar 3D interaktif, atau render pendek dari Three.js.
---

# Three.js Adegan Pendek

Skill ini membangun adegan Three.js yang kecil, indah, dan cepat: satu fokus
visual, gerakan yang disengaja, dan performa yang aman di ponsel. Cocok untuk
animasi pendek, latar halaman web, dan bahan video vertikal.

## Kapan dipakai

- Pengguna meminta adegan 3D di browser dengan Three.js.
- Animasi pendek, misalnya objek melayang, bumi berputar, atau logo 3D.
- Latar 3D interaktif untuk halaman web dan portofolio.
- Menyiapkan frame atau video pendek dari adegan Three.js.

## Kapan tidak dipakai

- Game 3D penuh dengan fisika, musuh, dan banyak level. Itu proyek tersendiri.
- Render fotorealistik kelas film. Three.js bisa mendekati, tetapi kebutuhan
  aset dan waktunya berbeda.
- Adegan dengan ribuan objek unik tanpa pengulangan. Perlu strategi instancing
  dan pengelolaan aset tingkat lanjut.
- Pengguna hanya butuh gambar 3D statis sekali pakai. Pertimbangkan apakah
  gambar hasil render dari alat lain lebih cepat.

## Prinsip dasar

1. Satu fokus. Adegan pendek yang kuat punya satu subjek utama dan latar yang
   mendukung, bukan sepuluh objek berebut perhatian.
2. Gerakan punya alasan. Berputar, melayang, dan mendekat harus melayani
   suasana, bukan sekadar karena bisa.
3. Performa adalah bagian dari desain. Adegan yang patah-patah di ponsel
   terasa rusak walau gambarnya bagus.
4. Hormati reduced motion. Pengguna yang meminta gerakan dikurangi harus
   mendapat adegan diam yang tetap indah.

## Struktur adegan

Urutan baku yang mudah dirawat:

1. Renderer: antialias menyala, rasio piksel dibatasi, ruang warna sRGB.
2. Scene: warna latar atau kabut yang menyatu dengan halaman.
3. Kamera: perspektif untuk rasa ruang, sudut pandang 35 sampai 50 derajat
   untuk subjek tunggal agar tidak terdistorsi.
4. Cahaya: satu cahaya utama, satu cahaya pengisi lembut, dan cahaya
   lingkungan secukupnya.
5. Subjek: grup utama yang dianimasikan.
6. Latar pendukung: partikel, bidang, atau bentuk sederhana berlapis.
7. Loop animasi: waktu dari jam, bukan menambah angka tetap tiap frame.
8. Penanganan ukuran layar dan pembersihan saat komponen dilepas.

## Kamera dan komposisi

- Letakkan subjek sedikit di luar tengah bila ada teks di halaman, beri ruang
  bernapas untuk judul.
- Kamera bergerak pelan lebih terasa hidup daripada subjek berputar cepat.
  Parallax halus mengikuti penunjuk, dibatasi sudut kecil, memberi rasa dalam.
- Untuk video vertikal 9:16, susun komposisi sejak awal dalam bingkai tegak.
  Subjek utama di sepertiga tengah, jangan menempel tepi.
- Hindari sudut pandang terlalu lebar, di atas 60 derajat, untuk subjek dekat.
  Wajah dan bola akan terlihat melar di tepi.

## Cahaya dan material

- Mulai dari tiga sumber: cahaya arah sebagai matahari, cahaya lingkungan
  lembut, dan satu cahaya titik berwarna untuk aksen.
- Bayangan hanya dari cahaya utama, peta bayangan secukupnya, 1024 atau 2048.
  Bayangan dari banyak cahaya membebani ponsel.
- Material fisik untuk kaca dan logam terlihat mewah tetapi mahal. Pakai pada
  subjek utama saja, latar cukup material standar atau dasar.
- Kaca di atas latar terang cenderung terlihat putih susu dan kehilangan
  warna. Kaca lebih terbaca di atas latar gelap atau berwarna. Uji di kedua
  tema bila halaman punya mode terang dan gelap.
- Warna material dan cahaya menentukan suasana lebih kuat daripada jumlah
  objek. Batasi palet, dua sampai tiga warna utama.

## Animasi dan easing

- Gerakan berputar tetap: kecepatan sudut konstan, pelan, misalnya 0,15
  radian per detik untuk subjek utama.
- Melayang: posisi naik turun mengikuti gelombang sinus, amplitudo kecil.
- Masuk dan keluar: pakai easing, misalnya easeOutCubic untuk masuk dan
  easeInOutCubic untuk perpindahan. Gerakan linear terasa mekanis.
- Animasi mengikuti waktu absolut dari jam animasi, supaya kecepatan sama di
  layar 60 Hz dan 120 Hz.
- Bila banyak objek bergerak, beri fase berbeda agar tidak bergerak serempak
  seperti barisan.
- Hentikan atau perlambat animasi saat tab tidak terlihat dan saat adegan di
  luar layar, hemat baterai dan prosesor.

Rumus easing yang sering dipakai:

```js
const easeOutCubic = (t) => 1 - Math.pow(1 - t, 3);
const easeInOutCubic = (t) =>
  t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;
```

## Performa

- Batasi rasio piksel maksimal 2, dan 1,5 untuk adegan berat. Layar ponsel
  beresolusi tinggi mudah membuat GPU kewalahan.
- Pakai ulang geometri dan material yang sama. Objek berulang dalam jumlah
  besar memakai InstancedMesh.
- Partikel ribuan titik masih ringan, tetapi ukuran dan transparansi berlapis
  bisa mahal. Uji di ponsel kelas menengah, bukan hanya komputer pengembang.
- Tekstur secukupnya, 1024 untuk subjek utama, lebih kecil untuk latar.
- Hindari membuat objek baru di dalam loop animasi. Alokasi berulang memicu
  pembersihan memori dan patah-patah.
- Ukur dengan penghitung FPS sederhana saat pengembangan, target stabil
  60 FPS di ponsel menengah, minimal tidak turun di bawah 30.

## Reduced motion dan aksesibilitas

- Periksa `window.matchMedia('(prefers-reduced-motion: reduce)')`.
- Bila aktif, tampilkan satu frame diam yang komposisinya sudah bagus, tanpa
  putaran dan parallax.
- Sediakan juga tombol jeda bila animasi menjadi fokus halaman.
- Kanvas 3D bersifat dekoratif bila isi penting sudah ada di teks halaman.
  Beri `aria-hidden="true"` pada pembungkusnya agar pembaca layar tidak
  terganggu.
- Jangan menyampaikan informasi penting hanya lewat gerakan 3D.

## Ekspor frame dan video

- Frame gambar: render satu kali pada ukuran target, lalu ambil data URL dari
  kanvas. Aktifkan `preserveDrawingBuffer` hanya bila memang perlu, karena
  ada biaya performa. Alternatifnya render tepat sebelum mengambil gambar.
- Video pendek: rekam aliran kanvas dengan MediaRecorder, format WebM, untuk
  pratinjau dan bahan edit. Untuk hasil akhir yang rapi, render frame demi
  frame dengan langkah waktu tetap, misalnya 30 FPS, lalu gabung menjadi
  video dengan alat pengolah video.
- Untuk video vertikal, atur ukuran renderer 1080 x 1920 saat ekspor, terpisah
  dari ukuran tampil di halaman.
- Pastikan animasi berbasis waktu absolut agar ekspor frame demi frame
  menghasilkan gerakan yang sama dengan pratinjau.

## Aturan keras

- Dilarang membiarkan rasio piksel tanpa batas di layar ponsel.
- Dilarang membuat geometri dan material baru di dalam loop animasi.
- Dilarang mengabaikan reduced motion dan animasi yang jalan saat tab
  disembunyikan.
- Dilarang menyampaikan informasi penting hanya lewat gerakan 3D.
- Dilarang mengorbankan performa demi efek yang tidak terlihat penonton.

## Contoh kerangka minimal yang benar

```js
import * as THREE from 'three';

const container = document.getElementById('adegan');
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.outputColorSpace = THREE.SRGBColorSpace;
container.appendChild(renderer.domElement);

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(42, 1, 0.1, 100);
camera.position.set(0, 0.6, 7);

const cahayaUtama = new THREE.DirectionalLight(0xffffff, 2.4);
cahayaUtama.position.set(4, 6, 6);
scene.add(cahayaUtama);
scene.add(new THREE.AmbientLight(0xbfd4ff, 0.7));

const grup = new THREE.Group();
scene.add(grup);

const bola = new THREE.Mesh(
  new THREE.IcosahedronGeometry(1.4, 5),
  new THREE.MeshStandardMaterial({
    color: 0x3a7bd5,
    roughness: 0.35,
    metalness: 0.1,
  }),
);
grup.add(bola);

const cincin = new THREE.Mesh(
  new THREE.TorusGeometry(2.3, 0.035, 16, 180),
  new THREE.MeshBasicMaterial({ color: 0xf2c14e }),
);
cincin.rotation.x = Math.PI / 2.4;
grup.add(cincin);

const kurangiGerakan = window.matchMedia(
  '(prefers-reduced-motion: reduce)',
).matches;

function ubahUkuran() {
  const lebar = container.clientWidth;
  const tinggi = container.clientHeight;
  renderer.setSize(lebar, tinggi);
  camera.aspect = lebar / tinggi;
  camera.updateProjectionMatrix();
}
ubahUkuran();
window.addEventListener('resize', ubahUkuran);

const jam = new THREE.Clock();
function gambar() {
  const t = jam.getElapsedTime();
  if (!kurangiGerakan) {
    grup.rotation.y = t * 0.18;
    grup.position.y = Math.sin(t * 1.1) * 0.12;
    cincin.rotation.z = t * 0.05;
  }
  camera.lookAt(0, 0, 0);
  renderer.render(scene, camera);
  if (!kurangiGerakan) requestAnimationFrame(gambar);
}
gambar();
```

Catatan contoh: satu subjek, satu aksen, cahaya sederhana, rasio piksel
dibatasi, animasi berbasis waktu, dan reduced motion menampilkan frame diam.

## Langkah kerja

1. Tulis satu kalimat suasana dan subjek utama.
2. Tentukan bingkai, vertikal untuk video atau mengikuti halaman untuk web.
3. Susun scene, kamera, dan cahaya sebelum detail material.
4. Tambahkan subjek, lalu latar pendukung secukupnya.
5. Beri gerakan pelan dengan easing, uji rasa gerakannya.
6. Periksa performa di ukuran ponsel dan batasi rasio piksel.
7. Tangani reduced motion dan jeda saat tidak terlihat.
8. Ekspor frame atau video bila diminta, dengan ukuran target terpisah.

## Kesalahan umum

- Terlalu banyak objek dan warna, tidak ada fokus.
- Berputar terlalu cepat, terasa seperti mainan murah.
- Rasio piksel tidak dibatasi, ponsel panas dan animasi patah.
- Membuat geometri dan material baru di dalam loop.
- Kaca di atas latar terang terlihat putih susu, disangka rusak.
- Lupa menangani perubahan ukuran layar, gambar melar.
- Animasi tetap jalan saat tab disembunyikan.
- Mengabaikan reduced motion.

## Daftar periksa akhir

- [ ] Satu subjek utama, palet warna terbatas.
- [ ] Kamera dan komposisi sesuai bingkai target, termasuk 9:16 bila video.
- [ ] Cahaya utama, pengisi, dan bayangan secukupnya.
- [ ] Gerakan pelan, easing tepat, berbasis waktu absolut.
- [ ] Rasio piksel dibatasi, tidak ada alokasi baru di loop.
- [ ] Stabil di ponsel kelas menengah.
- [ ] Reduced motion menampilkan frame diam yang bagus.
- [ ] Animasi jeda saat tidak terlihat.
- [ ] Ukuran layar berubah ditangani tanpa gambar melar.
- [ ] Ekspor frame atau video memakai ukuran target yang benar.
