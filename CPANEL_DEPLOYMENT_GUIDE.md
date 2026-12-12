# Panduan Deployment cPanel Shared Hosting (RAM 2 GB)
## MobiCare Service Center — Next.js 16 Production

Dokumentasi ini disusun khusus untuk deployment project **MobiCare** ke server **Shared Hosting cPanel** dengan batasan memori **2 GB RAM (CloudLinux LVE)** menggunakan strategi **Zero-Build on Server** (tanpa menjalankan `npm run build` di server hosting).

---

## 1. Arsitektur & Alasan Strategi "Zero-Build"

| Karakteristik | Kondisi Server Shared Hosting | Solusi Deployment MobiCare |
| :--- | :--- | :--- |
| **Batas Memori (RAM)** | Alokasi fisik 1 GB – 2 GB per akun cPanel | **Build di Laptop Mac**, server hanya menjalankan runtime |
| **Kompilasi Next.js 16** | `npm run build` memicu lonjakan RAM > 2.5 GB $\rightarrow$ **Killed / Out of Memory (OOM)** | **DILARANG** menjalankan `npm run build` di hosting |
| **Ukuran Build Bersih** | Folder `.next` lokal dengan cache dev mencapai > 1 GB | Kompresi `.next` produksi tanpa cache hanya **~10 MB** |
| **Konsumsi Runtime** | Node.js Passenger runtime hanya memakai **~80 MB – 150 MB RAM** | Sangat aman, stabil, dan jauh di bawah batas 2 GB |

### Diagram Alur Deployment

```mermaid
flowchart LR
    A["Laptop Mac Lokal\n(npm run build)"] -->|"1. git push origin main"| B["GitHub Repository\n(Source Code)"]
    A -->|"2. Kompres .next\n(next-build.tar.gz ~10MB)"| C["cPanel File Manager / SCP"]
    
    subgraph cPanel Server ["Server Shared Hosting cPanel (~/mobicareservice.com)"]
        B -->|"git fetch & reset"| D["Source Code di Server"]
        C -->|"tar -xzf"| E["Folder .next Siap Pakai"]
        D & E --> F["npm install --omit=dev\n(Hanya Runtime, ~30 Detik)"]
        F --> G["server.js (Phusion Passenger)\nRunning on Port 3000"]
    end
```

---

## 2. Prasyarat Sebelum Memulai

1. **Akses cPanel**:
   - Akun login cPanel dengan fitur **Setup Node.js App** (CloudLinux NodeJS Selector).
   - Akses **Terminal cPanel** (atau SSH).
   - Akses **File Manager** cPanel.
2. **Versi Node.js**:
   - Pilih **Node.js 20.x LTS** atau **22.x LTS** (Next.js 16 mewajibkan Node.js $\ge$ 20.9.0).
3. **URL Repository GitHub**:
   - `https://github.com/Avengeld7fold/mobicare.git`

---

## 3. Langkah-Langkah Deployment Awal (Step-by-Step)

### TAHAP 1: Buat Node.js Application di cPanel

1. Login ke dashboard **cPanel**.
2. Masuk ke menu **Setup Node.js App** (di bawah kategori *Software*).
3. Klik tombol **Create Application** di pojok kanan atas:
   - **Node.js version**: Pilih versi **20.x** (atau **22.x**).
   - **Application mode**: Pilih **`Production`**.
   - **Application root**: Masukkan path folder aplikasi:
     ```text
     mobicareservice.com
     ```
     *(Folder ini otomatis dibuat di direktori home user Anda: `/home/erwin/mobicareservice.com`)*.
   - **Application URL**: Pilih nama domain utama Anda:
     ```text
     mobicareservice.com
     ```
   - **Application startup file**: Wajib diisi dengan:
     ```text
     server.js
     ```
4. Klik tombol **Create** di kanan atas.
5. Biarkan halaman ini tetap terbuka karena ada perintah *virtual environment* yang akan disalin pada tahap berikutnya.

---

### TAHAP 2: Tarik Source Code dari GitHub ke Server

Buka **Terminal cPanel** (atau SSH), lalu jalankan perintah berikut untuk menginisialisasi Git langsung di dalam folder yang sudah dibuat cPanel:

```bash
# 1. Pindah ke direktori aplikasi
cd ~/mobicareservice.com

# 2. Inisialisasi Git dan hubungkan ke repository
git init
git remote add origin https://github.com/Avengeld7fold/mobicare.git

# 3. Ambil seluruh data dari branch main
git fetch origin

# 4. Terapkan kode dan timpa file default bawaan cPanel
git reset --hard origin/main
git branch -M main

# 5. Verifikasi bahwa file-file inti sudah muncul
ls -la
```

> **Verifikasi**: Anda harus melihat file seperti `package.json`, `server.js`, `next.config.ts`, folder `app/`, `components/`, `data/`, dan `public/`.

---

### TAHAP 3: Buat File Environment (`.env.local`)

File konfigurasi sensitif tidak disimpan di repository GitHub demi keamanan. Buat file `.env.local` langsung di server:

```bash
cd ~/mobicareservice.com
nano .env.local
```

Salin dan tempel konfigurasi berikut:

```ini
NODE_ENV=production
PORT=3000

# -----------------------------------------------------------------
# Kredensial Keamanan Admin (/admin/login)
# -----------------------------------------------------------------
# Ganti dengan password kuat pilihan Anda untuk masuk ke dashboard admin
ADMIN_PASSWORD=GantiDenganPasswordAdminKuatAnda123!

# String acak rahasia minimal 32 karakter untuk enkripsi session cookie
ADMIN_SESSION_SECRET=k0mb1n4s1_Str1ng_Ac4k_P4nj4ng_M1n1m4l_32_K4r4kt3r_Kuat!

# -----------------------------------------------------------------
# Domain Resmi Website
# -----------------------------------------------------------------
NEXT_PUBLIC_SITE_URL=https://mobicareservice.com

# -----------------------------------------------------------------
# Pengaturan Tampilan & Fitur
# -----------------------------------------------------------------
# Loader Animasi Layar Awal (0 = Nonaktif/Cepat, 1 = Aktif)
NEXT_PUBLIC_ENABLE_LOADER=0

# (Opsional) Google Maps API Key jika ingin mengaktifkan ulasan dinamis
# NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=AIzaSy...
# GOOGLE_PLACE_ID=ChIJj_DAV25E0i0Rz5J1sgt3mkA
```

*Tekan `Ctrl + O`, lalu `Enter` untuk menyimpan, kemudian `Ctrl + X` untuk keluar.*

---

### TAHAP 4: Unggah & Ekstrak Bundle Produksi (`.next`)

Karena hosting tidak menjalankan `npm run build`, kita mengunggah hasil build dari laptop Mac lokal.

#### 1. Di Laptop Mac Anda (Terminal Mac):
Pastikan build produksi di laptop sudah selesai, lalu bungkus folder `.next` (tanpa cache) menjadi satu arsip kecil (~10 MB):

```bash
cd /Users/erwin.arifin/Documents/Projects/Mobicare

# Buat arsip build produksi bersih (hanya ~10 MB)
tar -czf next-build.tar.gz --exclude='.next/cache' --exclude='.next/dev' .next/
```

#### 2. Unggah ke Server cPanel:
Pilih salah satu cara:
- **Melalui cPanel File Manager (Paling Mudah)**:
  1. Masuk ke **File Manager** cPanel.
  2. Buka folder **`mobicareservice.com`**.
  3. Klik tombol **Upload** di menu atas.
  4. Drag & drop file `next-build.tar.gz` dari Mac Anda. Tunggu hingga bar upload hijau (100%).
- **Atau Melalui Terminal Mac (via SCP)**:
  ```bash
  scp next-build.tar.gz erwin@jkt04.server.com:~/mobicareservice.com/
  ```

#### 3. Di Terminal cPanel:
Ekstrak arsip tersebut di dalam folder aplikasi server:

```bash
cd ~/mobicareservice.com

# Ekstrak folder .next
tar -xzf next-build.tar.gz

# Hapus arsip setelah diekstrak untuk menghemat disk space
rm next-build.tar.gz

# Verifikasi folder .next sudah ada
ls -la .next/
```

---

### TAHAP 5: Aktivasi Environment & Instalasi Dependencies Ringan

1. **Aktifkan Virtual Environment cPanel**:
   Salin perintah aktivasi dari kotak oranye/kuning pada halaman **Setup Node.js App** di cPanel Anda, atau jalankan:
   ```bash
   source /home/erwin/nodevenv/mobicareservice.com/20/bin/activate
   ```
   *(Pastikan prompt Terminal menampilkan tanda kurung seperti `(mobicareservice.com:20) [erwin@jkt04 ...]$`)*.

2. **Install Dependensi Runtime Saja (Hemat RAM & Cepat)**:
   Jalankan perintah ini:
   ```bash
   npm install --omit=dev
   ```
   > **Mengapa `--omit=dev`?**
   > Perintah ini hanya menginstal library yang diperlukan saat aplikasi berjalan (seperti `gsap`, `leaflet`, `lucide-react`, `next`, `react`). DevDependencies berat seperti TypeScript compiler, Tailwind CSS engine, dan ESLint diabaikan, sehingga RAM server hanya terpakai sedikit dan proses selesai dalam waktu $\approx$ 30 detik tanpa risiko OOM.

3. **PERINGATAN KERAS**:
   > ⛔ **JANGAN PERNAH** menjalankan `npm run build` di Terminal server shared hosting!

---

### TAHAP 6: Konfirmasi Startup File & Restart Aplikasi

1. Buka dashboard **cPanel** $\rightarrow$ **Setup Node.js App**.
2. Klik tombol **Edit** (ikon pensil) pada baris aplikasi `mobicareservice.com`.
3. Periksa kembali:
   - **Application startup file**: Wajib terisi **`server.js`**. Jika masih tertulis `app.js`, ganti ke `server.js` lalu klik tombol **Save**.
4. Klik tombol **Restart Application** (ikon lingkaran panah) di bagian atas.
5. Tunggu sekitar 5 detik hingga proses restart selesai.

---

## 4. Checklist Verifikasi Pasca-Deploy

Buka browser Anda dan lakukan verifikasi berikut:

- [ ] **Halaman Utama (`https://mobicareservice.com`)**:
  - Tampilan hero section terbuka sempurna.
  - Interactive Before/After slider perangkat berfungsi mulus dan bersih tanpa badge tulisan.
- [ ] **Halaman Konsultasi (`https://mobicareservice.com/contact`)**:
  - Isi nama dan pilih kendala, lalu klik tombol submit formulir.
  - Tautan WhatsApp harus mengarah ke nomor resmi MobiCare: **`08991099999`** (`https://wa.me/628991099999`).
- [ ] **Halaman Admin Login (`https://mobicareservice.com/admin/login`)**:
  - Layar macOS Big Sur Lock Screen muncul dengan avatar logo resmi MobiCare dan wallpaper Big Sur.
  - Masukkan password dari `ADMIN_PASSWORD` di `.env.local` untuk memastikan sesi login berhasil masuk ke panel admin.

---

## 5. Alur Pembaruan Kode di Masa Depan (Quick Update Workflow)

Jika di kemudian hari ada pembaruan kode, teks, atau fitur baru, ikuti **5 langkah cepat (kurang dari 2 menit)** berikut:

1. **Di Laptop Mac**:
   ```bash
   cd /Users/erwin.arifin/Documents/Projects/Mobicare
   npm run build
   tar -czf next-build.tar.gz --exclude='.next/cache' --exclude='.next/dev' .next/
   git push origin main
   ```
2. **Upload `next-build.tar.gz`**:
   Unggah file `next-build.tar.gz` baru ke folder `mobicareservice.com` melalui cPanel File Manager.
3. **Di Terminal cPanel**:
   ```bash
   cd ~/mobicareservice.com
   git pull origin main
   tar -xzf next-build.tar.gz
   rm next-build.tar.gz
   ```
4. **Di Halaman Setup Node.js App cPanel**:
   Klik **Restart Application**.
5. Selesai! Perubahan langsung aktif di web live.

---

## 6. Pemecahan Masalah (Troubleshooting)

### A. Muncul Error "503 Service Unavailable"
- **Penyebab**: Aplikasi Node.js gagal memulai proses atau file startup salah.
- **Solusi**:
  1. Periksa file `server.js`: pastikan `Application startup file` di cPanel tertulis `server.js`, bukan `app.js`.
  2. Buka folder `~/mobicareservice.com` di File Manager, periksa file log error bernama `stderr.log` untuk melihat pesan error spesifik.
  3. Pastikan virtual environment Node.js cocok dengan versi saat build (Node.js 20.x).

### B. Perubahan Teks / Harga Tidak Muncul
- **Penyebab**: Next.js caching atau browser cache.
- **Solusi**:
  1. Lakukan restart aplikasi di cPanel Node.js App.
  2. Buka halaman di mode *Incognito* / *Private Window* atau tekan `Ctrl + Shift + R` (`Cmd + Shift + R` di Mac).

### C. Izin Tulis File Database Runtime (`data/`)
- Panel admin MobiCare menyimpan perubahan pricelist langsung ke file `data/pricelist.json`.
- Pastikan folder `data/` memiliki permission **755** dan file di dalamnya **644** agar proses Node.js dapat memperbarui data secara dinamis.

---
*Dokumentasi ini dibuat untuk pemeliharaan jangka panjang dan kelancaran operasional MobiCare Service Center.*
