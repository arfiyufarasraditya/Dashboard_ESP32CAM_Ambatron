
# CAMVISION — ESP32-CAM Dashboard

CAMVISION merupakan dashboard berbasis web yang digunakan untuk memantau dan mengontrol ESP32-CAM secara wireless melalui jaringan WiFi lokal.

Dashboard ini dirancang dengan tampilan modern, responsif, dan mendukung Progressive Web App (PWA), sehingga dapat diakses melalui browser maupun dipasang sebagai aplikasi pada perangkat.

## Fitur Utama

### 1. Live Camera
- Menampilkan video secara langsung dari ESP32-CAM.
- Mendukung streaming MJPEG.
- Menghubungkan kamera menggunakan alamat IP ESP32-CAM.
- Memuat ulang video ketika koneksi terputus.

### 2. Camera Settings
Dashboard menyediakan panel pengaturan kamera yang meliputi:

- Resolusi kamera.
- Kualitas gambar JPEG.
- Kecerahan (Brightness).
- Kontras (Contrast).
- Saturasi warna (Saturation).
- Rotasi tampilan video.
- Flip vertikal.
- Mirror horizontal.
- Pengaturan ukuran tampilan video.

### 3. Flash Control
- Mengaktifkan LED Flash.
- Menonaktifkan LED Flash.

### 4. Connection Management
- Menghubungkan dashboard dengan ESP32-CAM.
- Menggunakan alamat IP kamera.
- Menampilkan status koneksi kamera.
- Memuat ulang koneksi streaming.

### 5. Progressive Web App (PWA)
- Mendukung instalasi dashboard pada perangkat.
- Menggunakan Web App Manifest.
- Menggunakan Service Worker.
- Menyimpan aset antarmuka agar dapat dibuka kembali secara offline.

Catatan: Fitur offline hanya berlaku untuk aset dashboard. Streaming kamera dan kontrol tetap memerlukan koneksi ke ESP32-CAM.

## Technologies

- HTML5
- CSS3
- JavaScript
- MJPEG Streaming
- Progressive Web App (PWA)
- Service Worker
- GitHub Pages

## Repository Structure

```text
esp32CAM_Arfiyufras/
│
├── index.html
├── style.css
├── script.js
├── manifest.json
├── service-worker.js
├── icon-192.png
└── icon-512.png
```

## How to Use

1. Buka website CAMVISION melalui browser.
2. Pastikan perangkat dan ESP32-CAM terhubung ke jaringan WiFi yang sama.
3. Masukkan alamat IP ESP32-CAM pada kolom koneksi.
4. Tekan tombol Connect.
5. Tunggu hingga kamera berhasil terhubung.
6. Video kamera akan ditampilkan pada dashboard.
7. Gunakan kontrol Flash untuk mengatur LED.
8. Buka Camera Settings untuk mengatur kualitas dan tampilan kamera.

## Communication System

CAMVISION menggunakan komunikasi wireless langsung antara dashboard dan ESP32-CAM melalui jaringan WiFi lokal.

Alur komunikasi:

```text
+----------------------+
|   CAMVISION Dashboard|
|      Web Browser     |
+----------------------+
           |
           | WiFi / HTTP
           |
           v
+----------------------+
|       ESP32-CAM      |
|                      |
|   Camera Streaming   |
|   Flash Control      |
|   Camera Settings    |
+----------------------+
```

Dashboard tidak menggunakan server perantara untuk mengirim perintah kontrol kamera.

## Camera Endpoints

Dashboard menggunakan endpoint berikut untuk berkomunikasi dengan ESP32-CAM:

| Endpoint | Function |
|---|---|
| `/` | Memeriksa koneksi kamera |
| `:81/stream` | Menampilkan live video |
| `/flash?state=on` | Mengaktifkan flash |
| `/flash?state=off` | Menonaktifkan flash |

Pengaturan kamera memerlukan endpoint pengaturan yang sesuai pada perangkat ESP32-CAM.

## Deployment

Dashboard di-hosting menggunakan GitHub Pages.

Langkah deployment:

1. Upload seluruh file dashboard ke repository GitHub.
2. Buka menu Settings.
3. Pilih Pages.
4. Pilih branch yang digunakan.
5. Tentukan folder publikasi.
6. Klik Save.
7. Buka URL GitHub Pages setelah proses deployment selesai.

## Network Requirements

- ESP32-CAM harus terhubung ke jaringan WiFi.
- Perangkat pengguna harus dapat menjangkau IP ESP32-CAM.
- Alamat IP kamera harus benar.
- Browser harus mengizinkan komunikasi dengan perangkat pada jaringan lokal.

Catatan: GitHub Pages menggunakan HTTPS, sedangkan ESP32-CAM dapat menggunakan HTTP. Kebijakan keamanan browser seperti Mixed Content dapat membatasi streaming atau kontrol langsung dari halaman HTTPS.

## Developer

**CAMVISION — ESP32-CAM Dashboard**

Developed by: Arfiyu Faras Raditya

GitHub Repository:

https://github.com/ArfiyuFarasRaditya/esp32CAM_Arfiyufras

---

CAMVISION — Wireless Camera Monitoring and Control Dashboard.
