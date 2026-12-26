# TA_11_707012500121

Laporan Praktikum & Tugas Akhir Modul 11: REST API SiPustaka dengan Laravel Sanctum
- **Nama**: Ahmad Haris Dawaa'ul Qulub
- **NIM**: 707012500121
- **Kelas**: D4SIKC 49-01
- **Program Studi**: D4 Sistem Informasi Kota Cerdas, Universitas Telkom

## Endpoint Utama
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `POST /api/auth/logout`
- `GET /api/books`, `GET /api/books/{id}`, `GET /api/books/{id}/cover` (publik)
- `POST /api/books`, `PATCH /api/books/{id}` (`POST + _method=PATCH`), `DELETE /api/books/{id}` (auth:sanctum)
- `apiResource /api/loans` (auth:sanctum + ownership check)

Collection Postman tersedia pada `postman/SiPustaka_API.postman_collection.json`.
