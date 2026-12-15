# Skill Animasi

Paket skill orisinal berbahasa Indonesia untuk AI agent yang membantu
kreator animasi dan video pendek. Setiap skill adalah satu folder berisi
`SKILL.md` dengan frontmatter `name` dan `description`, mengikuti konvensi
skill Claude Code dan Codex, dan bisa dibaca agent lain yang mendukung
format yang sama.

Isi paket ini ditulis dari praktik produksi animasi pendek, Reels, TikTok,
dan Shorts: storyboard, hook, caption, sound effect, dan adegan Three.js.

## Daftar skill

| Skill | Kegunaan |
| --- | --- |
| [storyboard-animasi-pendek](skills/storyboard-animasi-pendek/SKILL.md) | Storyboard animasi 3D dan video vertikal 9:16, 8 sampai 60 detik, hook 3 detik, satu kejadian per shot, daftar aset, contoh 5 shot lengkap. |
| [hook-video-pendek](skills/hook-video-pendek/SKILL.md) | Hook 3 detik pertama Reels, TikTok, dan Shorts, pola cerita dan fakta, larangan clickbait menipu, cara menguji hook. |
| [caption-animasi](skills/caption-animasi/SKILL.md) | Caption dan teks layar video vertikal, zona aman antarmuka platform, ukuran, kontras, timing, aksesibilitas. |
| [sfx-reaksi](skills/sfx-reaksi/SKILL.md) | Penempatan sound effect reaksi dan musik latar, aturan hemat, volume, lisensi audio, dan Content ID. |
| [threejs-adegan-pendek](skills/threejs-adegan-pendek/SKILL.md) | Adegan Three.js pendek untuk animasi dan web, kamera, cahaya, material, easing, performa, reduced motion, ekspor. |

## Cara pasang

### Claude Code

Salin folder skill yang diinginkan ke folder skill Claude Code:

```bash
git clone https://github.com/Firzadf/skill-animasi.git
mkdir -p ~/.claude/skills
cp -r skill-animasi/skills/storyboard-animasi-pendek ~/.claude/skills/
cp -r skill-animasi/skills/hook-video-pendek ~/.claude/skills/
cp -r skill-animasi/skills/caption-animasi ~/.claude/skills/
cp -r skill-animasi/skills/sfx-reaksi ~/.claude/skills/
cp -r skill-animasi/skills/threejs-adegan-pendek ~/.claude/skills/
```

Untuk satu proyek saja, salin ke `.claude/skills/` di dalam folder proyek.

### Codex

Salin folder skill ke folder skill Codex:

```bash
mkdir -p ~/.codex/skills
cp -r skill-animasi/skills/* ~/.codex/skills/
```

### Agent lain

Agent apa pun yang membaca `SKILL.md` dengan frontmatter `name` dan
`description` bisa memakai paket ini. Salin folder skill ke lokasi skill
agent tersebut, atau arahkan agent membaca file `SKILL.md` yang relevan
sebelum mengerjakan tugas animasi dan video pendek.

## Cara memakai

Setelah terpasang, minta agent seperti biasa. Deskripsi tiap skill memberi
tahu agent kapan skill itu relevan. Contoh permintaan:

- `Buatkan storyboard animasi 3D 30 detik tentang kucing yang diadopsi.`
- `Perbaiki hook video fakta tentang bau hujan ini.`
- `Caption saya tertutup tombol komentar, atur ulang penempatannya.`
- `Buatkan peta SFX untuk video cerita menyentuh 30 detik.`
- `Buatkan adegan Three.js bola melayang dengan cincin untuk latar web.`

Skill bisa digabung dalam satu pekerjaan. Alur yang umum: hook, storyboard,
caption, lalu sfx-reaksi, sebelum produksi dimulai.

## Struktur repo

```text
skill-animasi/
  README.md
  README.en.md
  LICENSE
  CONTRIBUTING.md
  skills/
    storyboard-animasi-pendek/SKILL.md
    hook-video-pendek/SKILL.md
    caption-animasi/SKILL.md
    sfx-reaksi/SKILL.md
    threejs-adegan-pendek/SKILL.md
```

## Kontribusi

Usulan skill baru dan perbaikan diterima. Baca [CONTRIBUTING.md](CONTRIBUTING.md)
dulu. Isi harus orisinal, berbahasa Indonesia bersih, dan berisi contoh
konkret, bukan teori kosong.

## Lisensi

MIT, lihat [LICENSE](LICENSE). Bebas dipakai, diubah, dan disebar, termasuk
untuk keperluan komersial, dengan menyertakan pemberitahuan lisensi.
