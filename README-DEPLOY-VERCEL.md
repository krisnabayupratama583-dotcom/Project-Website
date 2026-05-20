# Deployment ke Vercel untuk project Vite + React

Project-project website di workspace ini memakai Vite (`npm run build`) sehingga bisa di-deploy ke Vercel dengan auto-detection.  
Untuk project Vite, Vercel akan mendeteksi framework secara otomatis, dan output build umumnya adalah `dist`.

## Opsi 1 — Deploy lewat GitHub + Dashboard Vercel
1. Ekstrak project zip yang ingin dipakai.
2. Jalankan:
   ```bash
   npm install
   npm run build
   ```
3. Push project ke repository GitHub.
4. Login ke Vercel.
5. Klik **Add New Project**.
6. Import repository GitHub.
7. Pastikan setting berikut:
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
8. Klik **Deploy**.

## Opsi 2 — Deploy lewat Vercel CLI
1. Ekstrak project zip yang ingin dipakai.
2. Dari root project, jalankan:
   ```bash
   npm install
   npm run build
   npm i -g vercel
   vercel --prod
   ```
3. Ikuti prompt link project.

## File `vercel.json`
File ini opsional. Vercel biasanya bisa auto-detect Vite.  
Kalau ingin mengunci konfigurasi, gunakan file `vercel.json` yang ada di paket ini.

## Catatan
- Semua project zip yang saya cek sudah punya script build: `vite build`
- Bila nanti ada domain custom, tinggal tambahkan di dashboard Vercel setelah deploy berhasil
- Bila project memakai environment variable, tambahkan di **Project Settings → Environment Variables**
