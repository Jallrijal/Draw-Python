# ✍️ Finger Drawing with MediaPipe & OpenCV

Dibuat Oleh Rijal Imamul Haq Syamsu Alam.

Proyek ini adalah aplikasi interaktif berbasis Python yang memungkinkan pengguna menggambar di layar hanya dengan menggunakan gerakan jari di depan webcam. Aplikasi ini memanfaatkan **MediaPipe** untuk pendeteksian tangan dan **OpenCV** untuk tampilan grafis dan pengolahan gambar secara real-time.

## 🎯 Fitur

- Deteksi tangan real-time menggunakan MediaPipe.
- Mode menggambar yang diaktifkan dengan menyentuhkan jari telunjuk dan ibu jari.
- Gambar mengikuti gerakan jari telunjuk saat mode aktif.
- Tombol virtual "Clear" untuk menghapus gambar.
- Tampilan interaktif dengan penanda jari telunjuk dan ibu jari.
- Tombol keyboard:
  - `q`: Keluar dari aplikasi.
  - `c`: Hapus canvas.

## 🖼️ Demo UI

Aplikasi menampilkan dua jendela:
- **Webcam** dengan tangan pengguna dan tombol "Clear"
- **Canvas** tempat gambar ditampilkan dengan mengikuti gerakan jari

## ⚙️ Instalasi

1. **Clone repository ini** (atau salin file `main.py` dan `requirements.txt`)
2. **Aktifkan virtual environment** (opsional tetapi disarankan)
3. **Install dependencies**:

```bash
pip install -r requirements.txt
````

## ▶️ Menjalankan Aplikasi

```bash
python main.py
```

Pastikan webcam Anda aktif dan terhubung dengan baik.

## 🧠 Teknologi yang Digunakan

* [OpenCV](https://opencv.org/) - Untuk pengolahan video dan tampilan canvas
* [MediaPipe](https://mediapipe.dev/) - Untuk deteksi dan pelacakan tangan
* [NumPy](https://numpy.org/) - Untuk manipulasi array gambar

## 📄 Struktur File

```
.
├── main.py              # Program utama finger drawing
└── requirements.txt     # Daftar dependensi Python
```

## 📌 Catatan Tambahan

* Threshold deteksi sentuhan jari dapat disesuaikan di bagian `distance < threshold` (default: 50 pixel).
* Resolusi canvas default adalah **640x480**.

## 📃 Lisensi

Proyek ini tersedia di bawah lisensi MIT. Silakan gunakan dan modifikasi sesuai kebutuhan Anda.

---

Happy Drawing! 🎨🖐️

```