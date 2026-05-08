# 🌟 Belajar Huruf & Angka — Media Pembelajaran Anak Usia Dini

Aplikasi web interaktif berbasis AI untuk belajar mengenal **huruf A–Z** dan **angka 0–9**, dilengkapi **3 mini game edukatif**, dirancang khusus untuk anak usia dini (TK/PAUD, 4–7 tahun). Berjalan 100% di browser, tanpa backend tambahan.

---

## 📁 Struktur Folder

```text
belajar-anak/
│
├── index.html              ← Halaman utama (menu navigasi)
├── huruf.html              ← Belajar menulis & mengenal huruf A–Z
├── angka.html              ← Belajar menulis & mengenal angka 0–9
│
├── game-balon.html         ← Mini Game 1: Pop Balon Ajaib!
├── game-kartu.html         ← Mini Game 2: Kartu Cocokkan!
├── game-tebak.html         ← Mini Game 3: Tebak Cerdas!
│
├── css/
│   └── shared.css          ← Style bersama (button, topbar, toast, dll.)
│
├── js/
│   └── model/              ← Model CNN TF.js untuk pengenalan huruf
│       ├── model.json       ← Arsitektur model (27 kelas: A–Z)
│       ├── group1-shard1of1.bin
│       └── class_names.txt
│
├── huruf/                  ← Gambar referensi huruf (A.png – Z.png)
├── angka/                  ← Gambar referensi angka (0.png – 9.png)
│
├── suara/
│   ├── English/            ← Audio huruf bahasa Inggris (A.mp3 – Z.mp3)
│   └── Indonesia/          ← Audio huruf bahasa Indonesia (A.mp3 – Z.mp3)
│
├── sounds/
│   └── Indonesia/          ← Audio angka bahasa Indonesia (0.mp3 – 9.mp3)
│
└── font/                   ← Font kustom (Blueberry.ttf)
```

---

## 🚀 Cara Menjalankan

> ⚠️ **Wajib dijalankan via HTTP server** — jangan buka file langsung di browser karena TensorFlow.js dan Web Audio API memerlukan HTTP context.

### Option 1: Live Server (VS Code)

Install ekstensi **Live Server**, klik kanan `index.html` → *Open with Live Server*.

### Option 2: Command Line

```bash
# Python 3
python -m http.server 3000

# Node.js
npx serve .
```

Buka browser: `http://localhost:3000`

### Option 3: XAMPP / WAMP

Taruh folder `belajar-anak/` di `htdocs/`, lalu buka `http://localhost/belajar-anak/`.

---

## 🎓 Fitur Lengkap

### 📝 Belajar Huruf (`huruf.html`)

- 🎯 **Sistem Tantangan** — muncul huruf acak yang harus ditulis
- ✏️ **Canvas menulis** — tulis huruf dengan mouse atau layar sentuh
- 📁 **Upload gambar** — upload foto tulisan tangan (auto-invert jika gelap/terang)
- 🤖 **Deteksi CNN** — model TensorFlow.js 27-kelas mengenali huruf yang ditulis
- ✅ **Validasi jawaban** — bandingkan huruf terdeteksi vs tantangan (benar/salah)
- 🔊 **Suara Inggris & Indonesia** — dengarkan pengucapan huruf
- 📊 **Skor tracking** — hitung jawaban benar, salah, dan total
- 🔤 **Alphabet grid** — klik huruf A–Z untuk dengar suaranya
- 🎉 **Animasi konfeti** — muncul saat jawaban benar

### 🔢 Belajar Angka (`angka.html`)

- 🎯 **Sistem Tantangan** — muncul angka acak yang harus ditulis
- ✏️ **Canvas menulis** — canvas kotak dengan stroke tebal, nyaman untuk anak
- 🤖 **Deteksi Cerdas** — gabungan *template matching* + *flood-fill loop detection*
- ✅ **Validasi jawaban** — feedback benar/salah + skor
- 🔊 **Suara Indonesia & Inggris** — MP3 untuk Indonesia, Web Speech API untuk Inggris
- 📊 **Skor & Level** — tracking nilai dan tingkat kesulitan
- 🔢 **Numbers grid** — klik angka 0–9 untuk dengar suara Indonesia + Inggris

---

## 🎮 Mini Games

### 🎈 Game 1 — Pop Balon Ajaib! (`game-balon.html`)

Balon warna-warni naik dari bawah layar. Anak mengetuk balon yang sesuai dengan huruf atau angka yang ditampilkan.

**Fitur:**

- 3 mode: Huruf saja, Angka saja, atau Semua
- Sistem nyawa (3 hati) — berkurang jika salah tap atau balon lolos
- Level otomatis naik setiap 100 poin (balon semakin cepat)
- Animasi partikel burst saat pop benar
- Background musik *Bintang Kecil* via Web Audio API (bisa di-mute)
- Game over screen dengan bintang & skor akhir

### 🃏 Game 2 — Kartu Cocokkan! (`game-kartu.html`)

Permainan memori — balik kartu, cocokkan huruf dengan gambar (A↔🍎 Apel, B↔⚽ Bola, dst.) atau angka dengan jumlah benda.

**Fitur:**

- 3 tingkat kesulitan: Mudah (6 pasang), Sedang (8 pasang), Sulit (10 pasang)
- 2 mode: Huruf (letter↔gambar) dan Angka (angka↔bintang)
- Animasi flip kartu 3D (CSS perspective)
- Timer dan penghitung langkah → bintang berdasarkan efisiensi
- 18 pasangan huruf-gambar (konteks Indonesia: Apel, Bola, Gajah, Ikan, dll.)
- Musik latar loop dengan Web Audio API

### 🧠 Game 3 — Tebak Cerdas! (`game-tebak.html`)

Quiz 10 soal dengan maskot hewan lucu sebagai pemandu. Jawab dari 4 pilihan ganda.

**Fitur:**

- 3 mode: Huruf, Angka, atau Campur
- 7 tipe soal yang beragam:
  - "Huruf apa ini?" (kenali bentuk huruf)
  - "Huruf apa untuk gambar ini?" (asosiasi huruf–gambar)
  - "Gambar mana yang mulai dari huruf X?" (pilih gambar)
  - "Ada berapa benda?" (berhitung 1–6)
  - "Angka N namanya apa?" (nama angka)
  - "Angka setelah/sebelum N?" (urutan angka)
  - "Mana angka yang lebih besar?" (perbandingan)
- Maskot hewan berubah-ubah (🦊🐼🦁🐯) dengan speech bubble
- Progress bar + sistem bintang berdasarkan % jawaban benar
- Musik latar *Ode to Joy* via Web Audio API

---

## 🧠 Teknologi Deteksi

### Huruf — Model CNN (TensorFlow.js)

| Komponen | Detail |
| --- | --- |
| File model | `js/model/model.json` + `group1-shard1of1.bin` |
| Arsitektur | Conv2D × 6 → MaxPool × 2 → Dense(128) → Dense(27) |
| Input | 28 × 28 piksel grayscale |
| Output | 27 kelas (index 0 dibuang, index 1–26 = A–Z) |
| Preprocessing | Crop bbox → resize aspect-preserving ke 22px → center di 28×28 |
| Post-processing | Koreksi khusus Q/Y/Z via cek densitas region spesifik |
| Platform | Client-side (berjalan di browser, tanpa server) |

### Angka — Template Matching + Flood-Fill

| Komponen | Detail |
| --- | --- |
| Metode | Hybrid: CNN-style nearest-neighbor + structural loop detection |
| Template | 10 template (0–9) dibuat saat halaman load via Canvas API |
| Preprocessing | Crop bbox → resize aspect-preserving ke TARGET=20px → center di 28×28 |
| Loop detection | Flood-fill dari tepi grid 28×28 → hitung komponen loop tertutup |
| Similarity | Cosine similarity antara gambar user vs setiap template |
| Skor final | `similarity[d] + loop_prior[d]` → digit dengan skor tertinggi |

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Versi | Fungsi |
| --- | --- | --- |
| HTML5 / CSS3 / JavaScript | — | Frontend utama |
| TensorFlow.js | Latest CDN | Inferensi model CNN huruf di browser |
| Howler.js | 2.2.3 | Playback audio MP3 |
| Web Audio API | Native | Background musik + sound effect di game |
| Web Speech API | Native | Suara Inggris untuk angka |
| Google Fonts | CDN | Fredoka One + Nunito |
| Bootstrap Icons | 1.16.0 | Ikon UI |

---

## 📊 Peta Halaman

```text
index.html
├── huruf.html          [CNN model, challenge, score]
├── angka.html          [Template matching, challenge, score]
├── game-balon.html     [Balloon pop, Web Audio, lives system]
├── game-kartu.html     [Memory match, 3D flip, timer]
└── game-tebak.html     [Quiz, 7 question types, mascot]
```

---

## 🎯 Pendekatan Pedagogis TK/PAUD

| Metode | Implementasi |
| --- | --- |
| **Pengenalan visual** | Huruf & angka besar dengan warna cerah |
| **Asosiasi gambar** | Huruf A → Apel 🍎, B → Bola ⚽ (konteks Indonesia) |
| **Belajar via bermain** | 3 game interaktif yang tidak membosankan |
| **Reinforcement positif** | Konfeti, suara sukses, bintang saat jawaban benar |
| **Repetisi menyenangkan** | Setiap sesi mengacak soal/balon/kartu |
| **Multi-sensori** | Visual (animasi) + auditori (suara) + kinestetik (menulis/tap) |
| **Tantangan progresif** | Level naik otomatis, tingkat kesulitan bisa dipilih |

---

## 📝 Catatan Teknis

- **Browser yang didukung:** Chrome 80+, Firefox 75+, Edge 80+, Safari 14+
- **Mode offline:** Berfungsi sepenuhnya setelah load pertama (kecuali CDN font)
- **Touch/Mobile:** Semua canvas dan game mendukung touch events
- **Audio autoplay:** Memerlukan interaksi pengguna terlebih dahulu sebelum audio aktif

---

Made with ❤️ untuk anak-anak Indonesia 🇮🇩
