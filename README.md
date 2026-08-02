# 🎯 HoaxRadar — Sistem Deteksi Berita Hoaks

Website deteksi berita hoaks berbasis AI dengan tampilan profesional dan fitur lengkap.

---

## 📁 Struktur Folder

```
hoax-detector/
├── app.py                  ← Flask server utama
├── requirements.txt        ← Dependensi Python
├── README.md
├── model/
│   └── hoaxmodel           
├── templates/
│   ├── index.html          ← Halaman utama
│   └── about.html          ← Halaman tentang
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── main.js
```

---

## ⚙️ Cara Menjalankan

### 1. Masukkan Model
Salin file `hoaxmodel` ke dalam folder `model/`:
```
model/hoaxmodel
```

### 2. Install Dependensi
```bash
python3 -m pip install -r requirements.txt
```

### 3. Jalankan Server
```bash
python3 app.py
```

### 4. Buka Browser
Akses di: **http://localhost:5000**

---

## 🤖 Format Model yang Didukung

`app.py` mendukung dua format model:

**Format 1 — Dictionary (dengan vectorizer terpisah):**
```python
{
    'model': clf,           # classifier sklearn
    'vectorizer': tfidf     # TfidfVectorizer atau sejenisnya
}
# Disimpan: pickle.dump({'model': clf, 'vectorizer': vec}, f)
```

**Format 2 — Pipeline sklearn:**
```python
pipeline = Pipeline([
    ('tfidf', TfidfVectorizer()),
    ('clf', MultinomialNB())
])
# Disimpan: pickle.dump(pipeline, f)
```

Label prediksi yang dikenali sebagai **HOAKS**: `hoax`, `1`, `true`, `fake`, `palsu`

---

## 🌐 Fitur Website

- ✅ Deteksi hoaks dengan skor risiko 0-100
- ✅ Visualisasi gauge probabilitas animasi
- ✅ Indikator analisis linguistik
- ✅ Statistik teks (kata, karakter, kata sensasional)
- ✅ Contoh teks hoaks dan valid
- ✅ Shortcut keyboard: Ctrl+Enter untuk analisis
- ✅ Salin hasil ke clipboard
- ✅ Halaman About
- ✅ Responsif untuk mobile
- ✅ Status model (online/offline) di navbar

---

## 🚀 Hosting

Untuk hosting online, gunakan:
- **Railway** / **Render** — gratis, mudah
- **VPS** dengan `gunicorn app:app`
- **Heroku** dengan `Procfile`

Contoh `Procfile` untuk Heroku:
```
web: gunicorn app:app
```
