# Diary App — Modul 10 (Authentication & Authorization)

Repositori ini berisi implementasi Tugas Praktikum Modul 10 Mata Kuliah **Mobile Programming** mengenai penerapan Authentication, Authorization, hashing password, JWT, dan isolasi data antar pengguna pada aplikasi Private Diary App.

## Identitas Mahasiswa
- **Nama:** Mupti
- **NIM:** 2430511087
- **Program Studi:** Teknik Informatika
- **Institusi:** Universitas Muhammadiyah Sukabumi (UMMI)

## Fitur Utama
- **Authentication:** Registrasi dan Login berbasis email & password dengan hashing `bcryptjs` (cost 12) serta penerbitan JSON Web Token (JWT).
- **Authorization & Isolasi Data:** Middleware `requireAuth` untuk verifikasi Bearer token dan klausa `WHERE user_id` pada setiap query SQL agar catatan hanya bisa diakses oleh pemiliknya.
- **Protected CRUD:** Tambah, lihat, edit, dan hapus catatan diary yang terhubung langsung ke MySQL.
- **Protected Routes & Manajemen Sesi:** Pemisahan grup route `(auth)` dan `(private)` menggunakan `Stack.Protected` di Expo Router, manajemen state dengan Redux Toolkit, serta penyimpanan token native menggunakan `expo-secure-store`.

## Teknologi yang Digunakan
- **Backend (`diary-api10`):** Node.js, Express.js 5, MySQL (`mysql2`), `bcryptjs`, `jsonwebtoken`, `cors`, `dotenv`
- **Frontend (`diary-app10`):** React Native, Expo Router, Redux Toolkit, React-Redux, `expo-secure-store`, `@expo/vector-icons`
- **Database & Testing:** MySQL & Postman

## Struktur Folder
```text
modul10/
├── diary-api10/     # Backend REST API (Express.js + MySQL)
├── diary-app10/     # Frontend Mobile (React Native + Expo Router)
└── README.md
