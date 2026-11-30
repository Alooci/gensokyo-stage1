# Gensokyo Side Story — Stage 1

Game platformer run-and-gun (gaya Cuphead) × danmaku horizontal (gaya Touhou),
dibuat dari **aset pixel-art yang kamu kirim** (57 sprite + 2 background, semua sudah
di-chroma-key oleh alat potong kita — tidak ada kotak/linkaran warna pengganti).

## Cara main

1. Buka salah satu file ini dengan **double-click** (Chrome/Edge/Firefox):
   - `gensokyo-stage1.html` — **satu file mandiri**, semua gambar sudah di dalamnya (4.4 MB).
     Bisa dikirim ke orang lain / dipindah ke folder mana saja.
   - `index.html` + folder `assets/` — versi kerja untuk diedit.
2. Klik sekali di layar game (browser baru mengizinkan suara setelah ada klik).
3. Tunggu loading selesai → tekan **Enter** di menu **START GAME**.

## Kontrol

| Aksi | Tombol |
|---|---|
| Gerak kiri/kanan | `A` `D` atau `←` `→` |
| Aim 8 arah | `W` `A` `S` `D` / panah |
| **Tembak (manual, tahan)** | `J` atau `Z` atau klik-kiri |
| Lock-aim (berdiri, bidik bebas) | `C` atau klik-kanan |
| Lompat (tinggi variabel) | `Space` atau `K` |
| Dash (i-frame, afterimage) | `Shift` atau `L` |
| Spell card (butuh 100%) | `X` atau `U` |
| Pause | `Esc` atau `P` |
| Turun dari platform | `S` + lompat |

Menu bisa pakai keyboard (`W/S`, `Enter`) **dan** mouse (klik tombol).

## Yang sudah jalan (diuji di browser, bukan cuma ditulis)

- **Fisika**: gravitasi 1500, coyote time 0.1 s, jump buffer 0.12 s, lompat tinggi
  variabel, dash 0.17 s dengan invuln + afterimage, 3–4 platform satu arah (bisa dilalui
  dari bawah, turun dengan `S`+lompat).
- **Tembak manual**: lepas tombol = berhenti menembak. Tiga tingkat power (P1→P3, spread).
- **Aim 8 arah** + lock-aim dengan reticle.
- **Parry**: lompat di dekat orb pink → orb pecah, mantul ke atas, +500 skor, +25% spell.
- **Spell**: Marisa = Master Spark (laser horizontal 1.1 s, menghapus peluru),
  Reimu = Fantasy Seal (12 orb homing). Butuh gauge 100%.
- **Graze**: lewat dekat peluru → +50 skor, +2.5% spell, percikan putih.
- **Musuh**: 3 fairy, 2 spirit, grimoire — pola aimed/spread/ring/spiral.
- **Mid-boss**: Enchanted Puppet (2 fase: spread aimed + ring orb pink parryable).
- **Boss**: Nine-Tailed Kitsune (3 fase: fan, spiral ring, aimed+parry), HP bar bawah.
- **Item**: red P (power), blue P (skor), gold star (max power), heart (nyawa),
  spell bomb (+50%), rainbow (+25%), sakura (skor), yin-yang (shield), chest (3 hit).
- **Stage**: banner STAGE START → wave → WARNING + mid-boss → wave → background
  cross-fade ke bulan → WARNING + boss → STAGE CLEAR / GAME OVER.
- **UI**: menu, character select, options (slider BGM/SFX, difficulty 4 tingkat,
  fullscreen), HUD (hati, gauge spell, skor, hi-score `localStorage`, graze, progress),
  pause, game over.
- **Audio**: chiptune WebAudio (tembak, lompat, dash, parry, item, spell, ledakan) +
  BGM loop 3 track (menu/stage/boss), volume mengikuti slider.

## Kalau mau diubah

Semua konstanta ada di bagian atas `index.html`:

- `GRAV`, `MOVE`, `JUMP_V`, `DASH_SPEED` — rasa gerak.
- `GROUND = 468`, `WORLD_W = 3600` — tinggi tanah & panjang stage.
- `spawnEnemy(...)` / `enemyShoot(...)` — pola tembakan musuh.
- `bossShoot(...)` — pola 2 fase puppet dan 3 fase kitsune.
- `SPEED_BY_DIFF = [0.78, 1.0, 1.25, 1.5]` — pengali kecepatan peluru per difficulty.
- `dropRandom(...)` — isi drop item.

## Batas yang jujur

- Suara butuh satu klik dulu (aturan browser, bukan bug).
- Teks di 4 banner (STAGE START/WARNING/STAGE CLEAR/GAME OVER) sudah menempel di gambar,
  jadi belum bisa diterjemahkan tanpa membuat banner baru.
- Build Unity belum dibuat; versi ini HTML5 canvas (satu file, jalan di mana saja).

## Update polish (revisi terakhir)

**Tanah & kaki**: sprite Marisa/Reimu diekspor ulang dari master resolusi penuh dengan
skala seragam (bukan disamakan tingginya per frame), jadi proporsi antar frame terjaga
dan kaki selalu menapak tepat di `GROUND`/permukaan platform. Chest & lampion memakai
jangkar bawah (dasar menempel di garis rumput). Lampion dibersihkan dari sisa cyan
secara global (2.733 piksel dibuang, bentuk tidak bolong). Tile tanah divariasikan
flip-nya selang-seling.

**Arah hadap**: fairy/spirit/grimoire otomatis menghadap posisi pemain; bos menghadap
pemain (seni aslinya menghadap kiri, jadi dibalik saat pemain di sisi kanan).

**HUD**: panel gelap `rgba(15,10,30,.78)` + border emas di kiri-atas & kanan-atas, font
14–19px monospace dengan shadow hitam. Teks `SPELL %` dipindah ke bawah bar (jarak 20px).
Boss HP bar pindah ke **atas-tengah** dengan panel sendiri (nama + PHASE 1/2/3 terbaca).

**Menu/UI**: HI-SCORE pindah ke pojok kanan-atas. Character select memakai padding dalam
55px, highlight emas tipis + glow (bukan kotak cokelat). Options: slider memakai track
kosong + isian emas + **satu** kursor bintang; teks petunjuk dinaikkan. Pause & Game Over
memakai panel 520×340 di tengah; layar Game Over menampilkan banner GAME OVER di dalam panel.

## Update: pose & mekanik baru (blok, jongkok, lari-nembak, parry)

Sprite baru dipotong dari sheet "new poses" (Marisa & Reimu, 4 pose: jongkok,
lari-sambil-nembak, blocking, parry) lalu dipasang ke game:

- **Blok (tahan `B`)** — tameng sihir di depan; peluru musuh yang masuk radius 34 px
  hancur dan tidak melukai. Guard 100 poin, terkuras 40/detik saat blok dan tiap
  peluru yang diserap memakan 9 poin. Guard habis → **guard break**: stun 0,9 s
  (tidak bisa blok, rentan) lalu pulih 26 poin/detik. Bar guard ada di panel HUD kiri.
- **Jongkok (`S`)** — sprite crouch khusus, hitbox turun, gerak melambat.
- **Lari sambil menembak** — otomatis memakai pose `runshoot` saat bergerak + tahan tembak.
- **Parry** — saat parry berhasil (lompat dekat orb pink), pose `parry` tampil 0,32 s.

## Update v7 — satu file, sheet Reimu baru, blok, dialog VN

**File yang dipakai sekarang: `gensokyo-stage1.html` (±11,1 MB, standalone).**
Mulai versi ini tidak ada lagi file versi terpisah — semua perubahan berikutnya masuk
ke file yang sama ini, bukan `gensokyo-stage1-vN.html`.

- **Sheet Reimu 32 pose** dipotong ulang per sprite (bukan grid seragam), dinormalisasi
  ke kanvas 96×128 dengan kaki rata. Sprite dash yang di sheet aslinya terbelah dua sel
  sudah di-stitch jadi satu badan utuh.
- **Blok (tahan `B`)** — pose guard + aura perisai; peluru di busur depan (radius 54 px)
  dihapus tiap 0,16 s, tidak bisa menembak saat blok, dapat +1,5% spell per serapan.
- **Jongkok (`S`)**, **jatuh**, **kena hit**, **cast**, **parry** memakai frame sheet
  untuk Marisa maupun Reimu.
- **Swap karakter (`Q` / `Tab`)** — cooldown 2,5 s, efek lingkaran + kilatan swap,
  tembakan dan spell card ikut berganti.
- **Spell cut-in** — `Love Sign «Master Spark»` / `Spirit Sign «Fantasy Seal»`, plus
  beam bertekstur (charge → beam scroll → impact) dan ring + orb Fantasy Seal.
- **Dialog VN** — intro stage, pra-midboss, pra-boss. Nama di tab bawaan textbox,
  teks 18 px dengan outline, typewriter, `Space`/`Enter`/klik untuk lanjut,
  `Esc`/SKIP untuk lewati, tombol NEXT dan AUTO.
- **Kontrol baru**: `Q` swap karakter, `B` tahan blok, `Esc` saat dialog = skip.

## Update v8.1 — sheet Reimu baru (1024×512) & tinggi karakter disamakan

- `sheet_reimu.png` diganti sheet baru **1024×512, grid 8×4, sel 128×128**, background
  ungu + garis grid kuning dibersihkan total (alpha bersih), hanya satu definisi aset.
- `RPOSE` mengikuti urutan sel baru: idle 0–3, run 4–9, jump 10, fall 12, dash 14–15,
  shootF 16/18, shootU 19/20, shootD 21/22, block 23, cast 24–27, hurt 28, parry 29,
  crouch 31, crouchShoot 30.
- **RSCALE = 0.99** (hasil ukur, bukan tebakan): badan Marisa mengisi 98,75/106 px
  (93,2%) dan Reimu 120/128 px (93,8%). Dengan MSCALE 1,00 + RSCALE 0,99, tinggi
  gambar Marisa dan Reimu di kanvas **sama-sama 98 px** (diuji lewat render offscreen).
- Tinggi di layar lain disamakan: loading 126/126, menu utama 224/224,
  character select 122/[122×RSCALE].
- Afterimage dash Reimu ikut memakai RSCALE (bukan angka hardcode lagi).

### Koreksi v8.2 — angka kuning di sheet & RSCALE 1.23

Sheet Reimu punya **angka kuning 0–31 di pojok kiri-atas tiap sel**. Angka itu ikut
terbaca sebagai isi sprite, sehingga tinggi badan terukur 120/128 px (bukan 96/128).
Akibatnya RSCALE sempat dihitung 0,99.

Setelah angka + garis grid dibersihkan total (1.098 piksel dibuang, 26 baris atas tiap
sel dikosongkan), isi sprite jadi **96/128 px = 75%**, tepat seperti asumsi prompt —
jadi **RSCALE = 1,23** yang benar. Hasil uji render: Marisa **98 px**, Reimu **98 px**.
Tinggi UI mengikuti: loading 126/155, menu 224/276, character select 122/150.
