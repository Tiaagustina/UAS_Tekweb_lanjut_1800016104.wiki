
langkah-langkahnya sebagai berikut:

1. Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project

2. Membuat bagian Front End Angular, dengan mengetikkan di CMD.

3. Membuat database

![20200729_050729](https://user-images.githubusercontent.com/62325222/88727468-e99e9480-d159-11ea-9b59-46e6c44841e7.jpg)

2. Menambahkan material di CMD dengan mengetikkan code ng add @angular/material.module.t
Mengetikkan code di Sublime / Notepad++ 

3. Jangan lupa untuk menambahkan form module ke dalam app.module.ts supaya bisa memproses inputan pada form.
app.module.ts

![88657818-ac57e980-d0fc-11ea-9cb2-
3bfe9f2fb0a0](https://user-images.githubusercontent.com/62325222/88724929-7c890000-d155-11ea-9d19-9fb7b318f1b5.jpeg)

4. Mengatur Routing

Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.
Buka app-routing.module.ts kemudian import
LoginComponent,lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.

![88702630-cb26a200-d135-11ea-9487-
609ce183bf84](https://user-images.githubusercontent.com/62325222/88728560-3a16f180-d15c-11ea-987a-0f4740fa72d6.jpg)

5. Membuat desain UI halaman utama

    Pertama buka app.component.html hapus semua
Ke dua ke file login.component.html kita akan membuat tampilan form login sederhana,berikut kodingannya
Login.component.html

6. Jangan lupa tambahkan css pada login.component.css dengan kode css berikut.
Login.component.css

8. buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi 
Login.component.ts

9. Kemudian kita lanjut mengatur tampilan halaman Daftat mob, buka mobil.component.html
home.component.html

10. Jangan lupa tambahkan css pada mobil.component.css
home.component.css

Tampilan login

![88704322-1f328600-d138-11ea-84b7-b619436a5665](https://user-images.githubusercontent.com/62325222/88764233-c64a0880-d19e-11ea-9b10-12f65f179ef1.jpg)

11. hapus.component.html
![20200729_045833](https://user-images.githubusercontent.com/62325222/88727654-384c2e80-d15a-11ea-820d-3a542f89d9d6.jpg)

12. Setelah terbentuk filenya, buka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya

![88704322-1f328600-d138-11ea-84b7-b619436a5665](https://user-images.githubusercontent.com/62325222/88764233-c64a0880-d19e-11ea-9b10-12f65f179ef1.jpg)


13. Setelah selesai mengetikkan code, akan muncul tampilan Login nya seperti dibawah ini.
14. Untuk tampilan halaman utama galeri mobil sebagai berikut.
15.