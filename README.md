# 🤖 automasi

> Kumpulan skrip untuk mengotomasi emulator Android MuMu Player 12 di Windows lewat ADB dan uiautomator2 (Python): baca layar, tap, ketik, screenshot, dan alur login akun Google.

## ✨ Fitur

- Membaca elemen layar (teks dan titik tap), dengan filter.
- Tap berdasarkan koordinat atau teks, ketik teks, kirim keyevent (HOME/BACK/ENTER).
- Screenshot ke `screen.png`.
- Menunggu atau mengecek elemen, swipe, menjalankan perintah shell di device.
- Menjalankan dan menghentikan aplikasi, melihat aplikasi yang sedang aktif.
- Membuka inspector visual (uiautodev).
- Login akun Google dari berkas `akun.txt` (satu akun atau semua, berurutan).

## 📁 File

| File | Fungsi |
|---|---|
| `u2_driver.py` | Driver utama (CLI berbasis uiautomator2) |
| `main.py` | Driver lama berbasis `adb` murni; dipakai bila uiautomator2 bermasalah |
| `read-screen.ps1` | Pembaca layar PowerShell sebagai cadangan |
| `CLAUDE.md` | Instruksi untuk agen AI yang mengoperasikan emulator |

## 📋 Prasyarat

- Windows dengan MuMu Player 12 dan ADB (`adb` ada di PATH)
- Python 3
- Pustaka Python: `uiautomator2` dan `uiautodev` (untuk perintah `inspect`)

```bash
pip install uiautomator2 uiautodev
```

## 🚀 Cara pakai

Perangkat default adalah `127.0.0.1:7555` (port ADB MuMu Player 12); ubah konstanta `DEVICE` di `u2_driver.py` dan `main.py` bila berbeda.

```bash
python u2_driver.py read               # daftar elemen layar
python u2_driver.py read "cari"        # filter elemen
python u2_driver.py tap 150 908        # tap koordinat
python u2_driver.py tap "Settings"     # tap berdasarkan teks
python u2_driver.py text "halo"        # ketik (field dikosongkan dulu)
python u2_driver.py text --append "x"  # ketik tanpa mengosongkan
python u2_driver.py key HOME           # keyevent
python u2_driver.py shot               # screenshot -> screen.png
python u2_driver.py info               # info device dan aplikasi aktif
python u2_driver.py wait "Next" 10     # tunggu elemen (detik)
python u2_driver.py exists "Next"      # cek elemen ada atau tidak
python u2_driver.py swipe up           # up/down/left/right
python u2_driver.py app-start com.pkg  # jalankan aplikasi
python u2_driver.py app-stop com.pkg   # hentikan aplikasi
python u2_driver.py app-current        # aplikasi di depan
python u2_driver.py shell "ls /sdcard" # perintah shell di device
python u2_driver.py accounts           # daftar akun dari akun.txt
python u2_driver.py login 0            # login akun ke-0
python u2_driver.py login all          # login semua akun
python u2_driver.py inspect            # buka inspector di browser
```

Pembaca layar PowerShell (tanpa Python):

```powershell
.\read-screen.ps1                  # elemen yang punya teks/deskripsi
.\read-screen.ps1 -All             # semua node
.\read-screen.ps1 -Find "cari"     # filter
```

`main.py` punya antarmuka serupa (`read`, `tap`, `text`, `key`, `shot`, `accounts`, `fill-email`).

## ⚙️ Konfigurasi

Tidak ada variabel lingkungan. Pengaturan ada di kode (`DEVICE`) dan berkas `akun.txt`:

```
email;password
```

Satu akun per baris, di folder yang sama dengan skrip. Berkas ini masuk `.gitignore`; jangan di-commit atau ditampilkan.

## 📝 Catatan

- Untuk emulator milik sendiri dan akun milik sendiri. Beri jeda beberapa detik antar akun agar tidak terkena rate-limit Google.
- `screen.png`, `screen_u2.png`, dan `akun.txt` tidak ikut repo.
- Coordinat dan alur login mengikuti layar emulator dan versi Android yang dipakai pemilik repo (layar 540x960); sesuaikan bila berbeda.
