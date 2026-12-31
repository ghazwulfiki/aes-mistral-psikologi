# Evaluasi Automated Essay Scoring (AES) — Mistral Small 3.1 24B

Repositori kode dan artefak evaluasi untuk skripsi:
*"Studi Performa Model Mistral Automated Essay Scoring Bahasa Indonesia pada Bidang Psikologi"*  
Program Studi Teknik Informatika, Universitas Muhammadiyah Kalimantan Timur (UMKT).

## Isi Repositori
- `AES.ipynb` — Notebook alur pemuatan data, konfigurasi OpenRouter API, *few-shot prompting* (`mistralai/mistral-small-3.1-24b-instruct`), evaluasi RMSE/MAE/MSE, dan analisis bias.
- `.env.example` — Contoh variabel lingkungan (`OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL`).
- `.gitignore` — Pengecualian kredensial (`.env`) dan berkas CSV dataset/hasil evaluasi.
- Grafik hasil evaluasi (PNG).

## Catatan Data & Privasi
Berkas `.csv` (`dataset.csv`, `essay_dataset.csv`, `ground_truth.csv`, `hasil_penilaian_mistral.csv`) tidak disertakan di repositori untuk menjaga anonimitas dan kerahasiaan data mahasiswa.

## Menjalankan
1. Salin `.env.example` menjadi `.env` lalu isi `OPENROUTER_API_KEY`.
2. Pasang pustaka: `openai`, `httpx`, `python-dotenv`, `pandas`, `numpy`, `scikit-learn`.
3. Jalankan sel-sel pada `AES.ipynb`.