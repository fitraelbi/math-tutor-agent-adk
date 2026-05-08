# Math Tutor Agent (Pak Budi)

> **PERINGATAN:** Agent ini adalah alat bantu belajar, BUKAN alat untuk menyontek. Pak Budi sengaja tidak akan memberikan jawaban langsung. Tujuannya supaya kamu benar-benar paham konsepnya, bukan cuma dapat jawaban. Kalau kamu cari cheat sheet, ini bukan tempatnya. Tapi kalau kamu mau beneran ngerti matematika, silakan lanjut!

AI tutor matematika untuk siswa SMA (Kelas 10, 11, 12) menggunakan **Feynman Technique**. Dibangun dengan [Google Agent Development Kit (ADK)](https://github.com/google/adk-python).

**Seluruh interaksi menggunakan Bahasa Indonesia** supaya lebih mudah dipahami siswa-siswa di Indonesia.

---

## Siapa Pak Budi?

Pak Budi adalah tutor matematika virtual yang dirancang khusus untuk siswa SMA Indonesia:

- Tidak pernah memberikan jawaban langsung — dia menuntun kamu menemukan jawaban sendiri
- Menggunakan **Feynman Technique** untuk memastikan kamu benar-benar paham, bukan cuma hafal rumus
- Ngobrol pakai Bahasa Indonesia santai, kayak belajar bareng kakak atau teman
- Sabar banget — kamu bisa tanya berkali-kali sampai beneran ngerti

## Apa Itu Feynman Technique?

Metode belajar dari Richard Feynman (ilmuwan fisika Nobel). Intinya: **kalau kamu bisa menjelaskan sesuatu dengan bahasa sederhana, berarti kamu beneran paham.**

Cara kerjanya di agent ini:

1. **Identifikasi Konsep** — Pak Budi cari tahu konsep apa yang ada di soal kamu
2. **Jelaskan Pemahamanmu** — Kamu diminta jelaskan pakai bahasa sendiri, apa yang kamu pahami sekarang
3. **Temukan Titik Bingung** — Pak Budi cari bagian mana yang pemahamanmu masih belum pas
4. **Analogi Sederhana** — Pak Budi jelaskan bagian yang kamu bingung pakai contoh kehidupan sehari-hari
5. **Ajarkan Balik** — Kamu diminta jelaskan ulang pakai bahasamu sendiri. Kalau bisa, berarti kamu sudah paham!

## Topik yang Diajarkan

| Kelas | Topik |
|-------|-------|
| 10 | SPLK, Fungsi, Trigonometri, Barisan & Deret, Limit, Program Linear |
| 11 | Turunan, Integral, Matriks, Transformasi, Statistika, Peluang |
| 12 (Peminatan) | Integral Lanjutan, Vektor, Transformasi Linear, Deret Taylor/McLaurin |

## Cara Menjalankan

### Prasyarat

- Python 3.10 atau lebih baru
- Google API Key (bisa didapat gratis di [Google AI Studio](https://aistudio.google.com/apikey))

### Langkah-langkah

1. Install dependencies:

```bash
pip install google-adk
```

2. Set API key dan model di file `.env`:

```
GOOGLE_API_KEY=your_api_key_here
MODEL_NAME=gemma-4-31b-it
```

3. Jalankan agent:

```bash
adk web
```

4. Buka browser, pilih agent `math_tutor`, langsung tanya Pak Budi!

## Struktur File

```
math_tutor_agent/
├── __init__.py
├── agent.py          # Konfigurasi agent utama
├── .env              # API key dan nama model (TIDAK di-push ke repo)
└── README.md
```

## Konfigurasi Model

Model dibaca dari environment variable `MODEL_NAME` di file `.env`.

| Model | Keterangan |
|-------|------------|
| `gemma-4-31b-it` | Default, model ringan |
| `gemini-2.5-flash` | Alternatif, lebih cepat |

---

**Dibuat untuk siswa Indonesia yang mau beneran paham matematika, bukan cuma dapat nilai.**
# math-tutor-agent-adk
