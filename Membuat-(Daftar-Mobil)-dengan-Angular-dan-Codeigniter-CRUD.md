
langkah-langkahnya sebagai berikut:

1. Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project

2. Membuat bagian Front End Angular, dengan mengetikkan di CMD.

3. Membuat database

![20200729_050729](https://user-images.githubusercontent.com/62325222/88727468-e99e9480-d159-11ea-9b59-46e6c44841e7.jpg)

2. Menambahkan material di CMD dengan mengetikkan code ng add @angular/material.module.t
Mengetikkan code di Sublime / Notepad++ 

3. Jangan lupa untuk menambahkan form module ke dalam app.module.ts supaya bisa memproses inputan pada form.
app.module.ts

![20200729_133024](https://user-images.githubusercontent.com/62325222/88765067-22615c80-d1a0-11ea-8068-699db3ff9e13.jpg)

4.Mengatur Routing

Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.
Buka app-routing.module.ts kemudian import
LoginComponent,lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.
![Screenshot_20200729-140030_WhatsApp](https://user-images.githubusercontent.com/62325222/88767693-3444fe80-d1a4-11ea-815a-f99452d83831.jpg)

5.Membuat desain UI halaman utama

Pertama buka app.component.html.

Kedua ke file login.component.html kita akan membuat tampilan form login sederhana,berikut kodingannya
Login.component.html

![20200729_132911](https://user-images.githubusercontent.com/62325222/88765077-268d7a00-d1a0-11ea-8e32-0e9c10ead747.jpg)

6. Jangan lupa tambahkan css pada login.component.css dengan kode css berikut.
Login.component.css
![20200729_133832](https://user-images.githubusercontent.com/62325222/88766379-20000200-d1a2-11ea-8f51-20118f4d388e.jpg)

8. buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi 

![Screenshot_20200729-135930_WhatsApp](https://user-images.githubusercontent.com/62325222/88767699-360ec200-d1a4-11ea-9fa5-23177fb348d4.jpg)

9. Kemudian kita lanjut mengatur tampilan halaman Daftar mobil, buka 
home.component.html

![20200729_133817](https://user-images.githubusercontent.com/62325222/88766392-24c4b600-d1a2-11ea-98bb-8ba507e92845.jpg)
10. Jangan lupa tambahkan css pada home.component.css

![20200729_133817](https://user-images.githubusercontent.com/62325222/88766392-24c4b600-d1a2-11ea-98bb-8ba507e92845.jpg)
11. hapus.component.html

![88702630-cb26a200-d135-11ea-9487-
609ce183bf84](https://user-images.githubusercontent.com/62325222/88728560-3a16f180-d15c-11ea-987a-0f4740fa72d6.jpg)

12. Setelah terbentuk filenya, buka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya

![Screenshot_20200729-140715_WhatsApp](https://user-images.githubusercontent.com/62325222/88768347-2774da80-d1a5-11ea-95b6-3b3b5931dded.jpg)

MEMBUAT BACK END CODEIGNITER

1 Download CodeIgniter pindahke ke htdocs ubah menjadi rest-api 
2. Buat Database localhost/phpmyadmin Tampilan Database database 
3. Buka File Database.php sesuaikan dengan nama database data1 
4. coding fungsi api agar koneksi ke database 

BAGIAN INTEGRASI ANGULAR DAN CI

1.Koneksikan Ke Rest Api 
2.Membuat service api ng g service api 3.coding service api.ts agar connect


BAGIAN MELAKUKAN CRUD

13. Setelah selesai mengetikkan code, akan muncul tampilan Login nya seperti dibawah ini.

![20200729_141932](https://user-images.githubusercontent.com/62325222/88769757-07461b00-d1a7-11ea-8d0b-07099a9795f3.jpg)

14. Untuk tampilan halaman utama galeri mobil sebagai berikut.

![20200729_142043](https://user-images.githubusercontent.com/62325222/88769769-09a87500-d1a7-11ea-804a-aaa64ebcaadc.jpg)

15. Tampilan Tambah Data

![Screenshot_20200729-144342_WhatsApp](https://user-images.githubusercontent.com/62325222/88772000-46c23680-d1aa-11ea-9615-ed14b4031457.jpg)
