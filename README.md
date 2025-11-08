# README

Proyek ini merupakan kode hasil kursus [Rest API dengan Golang](https://www.udemy.com/course/rest-api-dengan-golang)  (Udemy — Hacktiv8 Indonesia). Implementasi ini dibuat untuk tujuan pembelajaran dan bukan untuk lingkungan produksi.

## Prasyarat
- Go 1.25.4
- Git (opsional)
- Postman (opsional, untuk menjalankan koleksi request)

## Menjalankan aplikasi (singkat)
1. Clone repository:
    - `git clone https://github.com/fadhilprawira/kodeREST.git`
2. Atur dependensi:
    - `go mod tidy`
3. Menjalankan langsung (debug):
    - `go run main.go`
4. Akses API pada:
    - http://localhost:5000


## File Postman
File Postman ditempatkan di folder `/postman` dengan nama
- `Rest API dengan Golang - Udemy - Hacktiv8 Indonesia.postman_collection`

Cara menggunakan koleksi Postman:
1. Buka Postman → Import → pilih file JSON dari folder `/postman`.
3. Sesuaikan value environment `{{base_url}}` menjadi `127.0.0.1:5000`.
4. Jalankan request.