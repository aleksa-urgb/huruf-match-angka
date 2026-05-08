# 🌟 Belajar Huruf & Angka — Media Pembelajaran Anak Usia Dini

Website interaktif untuk belajar mengenal **huruf A–Z** dan **angka 0–9** menggunakan AI (TensorFlow.js), dirancang khusus untuk anak usia 5–7 tahun.

---

## 📁 Struktur Folder

```
belajar-anak/
├── index.html          ← Halaman utama (menu pilih huruf / angka)
├── huruf.html          ← Halaman belajar huruf A-Z
├── angka.html          ← Halaman belajar angka 0-9
│
├── css/
│   └── shared.css      ← Style bersama
│
├── js/
│   └── model/          ← Model TF.js untuk pengenalan huruf
│       ├── model.json
│       └── group1-shard1of1.bin
│
├── huruf/              ← Gambar huruf A.png - Z.png
├── angka/              ← Gambar angka 0.png - 9.png
│
├── suara/
│   └── English/        ← Suara huruf bahasa Inggris (A.mp3 - Z.mp3)
│
├── sounds/
│   └── Indonesia/      ← Suara angka bahasa Indonesia (0.mp3 - 9.mp3)
│
├── font/               ← Font Blueberry
└── img/                ← Asset gambar lainnya
```

---

## 🚀 Cara Menjalankan

### Option 1: Live Server (Recommended)
Gunakan ekstensi **Live Server** di VS Code, atau:
```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```
Buka: `http://localhost:8080`

> ⚠️ **PENTING**: Harus dijalankan via server (bukan buka file langsung di browser) karena TensorFlow.js dan audio memerlukan HTTP context.

### Option 2: XAMPP / WAMP
Taruh folder `belajar-anak` di folder `htdocs`, lalu buka di browser.

---

## 🎓 Fitur

### Halaman Huruf (huruf.html)
- ✏️ **Canvas menulis** — tulis huruf dengan mouse atau layar sentuh
- 📁 **Upload gambar** — upload foto tulisan tangan
- 🤖 **AI Recognition** — deteksi huruf dengan model TensorFlow.js (MNIST-style)
- 🔊 **Suara Inggris & Indonesia** — dengarkan pengucapan huruf
- 🔤 **Alphabet grid** — klik huruf untuk dengar suaranya

### Halaman Angka (angka.html)
- 🎯 **Tantangan angka** — muncul angka acak yang harus ditulis
- ✏️ **Canvas menulis** — tulis angka dengan mouse atau sentuhan
- ✅ **Cek jawaban** — validasi tulisan dengan feedback visual & suara
- 🔢 **Skor** — tracking jawaban benar & salah
- 🔊 **Suara Indonesia** — dengarkan nama angka

---

## 🧠 Tentang Model AI

### Model Huruf (TensorFlow.js)
- File: `js/model/model.json` + `js/model/group1-shard1of1.bin`
- Input: 28×28 pixel grayscale
- Output: 27 kelas (0 + A-Z)
- Dijalankan langsung di browser (client-side)

### Model Angka
- Model asli: `Model_cnn.h5` (dari project smt5-main) — memerlukan Flask Python backend
- Pada versi ini menggunakan mode demo (tantangan + validasi manual)
- Untuk integrasi penuh: jalankan Flask dari folder `smt5-main` dan sambungkan endpoint `/predict/image`

---

## 🛠️ Teknologi

- **HTML5 + CSS3 + Vanilla JavaScript** — tanpa framework besar
- **TensorFlow.js** — machine learning di browser
- **Howler.js** — playback audio
- **Google Fonts** (Fredoka One + Nunito) — typography anak-anak
- **Bootstrap Icons** — icon set

---

## 📝 Catatan Developer

Project ini menggabungkan dua project:
1. **pengenalan_huruf-main** — deteksi huruf via TF.js, berjalan 100% di browser
2. **smt5-main** — deteksi angka via Flask+Keras, memerlukan backend Python

Untuk deployment penuh dengan deteksi angka otomatis, integrasikan backend Flask ke dalam project ini.

---

Made with ❤️ untuk anak-anak Indonesia 🇮🇩
