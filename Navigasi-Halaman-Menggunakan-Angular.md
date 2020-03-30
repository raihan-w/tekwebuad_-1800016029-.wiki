### Persiapan
1. Persiapkan desain halaman utama, halaman utama yang digunakan merupakan halaman utama yang telah dibuat minggu lalu https://user-images.githubusercontent.com/62321779/77906490-407e8500-72b2-11ea-9dd8-930bec1d28c2.png
2. Setting ulang halaman utama sebagai navigasi dengan menggunakan text editor, tambahkan URL untuk mengarahkan ke halaman yang dituju. https://user-images.githubusercontent.com/62321779/77907275-90aa1700-72b3-11ea-8faf-545cd5aaec27.png <br>
Maka tampilan halaman utama akan seperti berikut <br> https://user-images.githubusercontent.com/62321779/77907481-e8488280-72b3-11ea-9316-ee7ad03f68cd.png

### Membuat Halaman
3. Untuk membuat halaman kita menggunakan Git Bash dari folder project.https://user-images.githubusercontent.com/62321779/77907994-e0d5a900-72b4-11ea-928d-dffc2f7f764d.png
4. Kemudian jalankan perintah **ng generate component pages/home** & **ng generate component pages/student** https://user-images.githubusercontent.com/62321779/77909023-c56b9d80-72b6-11ea-83c1-a405b2e0ba5a.png <br>
Maka akan terbentuk folder baru bernama pages https://user-images.githubusercontent.com/62321779/77908678-2777d300-72b6-11ea-99d7-9a085f737fe3.png yang didalamnya berisi folder home dan student https://user-images.githubusercontent.com/62321779/77909099-ec29d400-72b6-11ea-8aa1-b5f02c00914c.png
5.  Routing navigasi halaman home dengan menambahkan objek baru pada **app-routing.module.ts** tambahkan objek didalam baris **const routers: Routes =[]** seperti gambar berikut https://user-images.githubusercontent.com/62321779/77910264-111f4680-72b9-11ea-8a4c-86f72f4c4da4.png
6. Setelah objek ditambahkan langkah selanjutnya adalah menambahkan alamat URL pada halaman utama https://user-images.githubusercontent.com/62321779/77913312-3c586480-72be-11ea-98af-353b2226ac6a.png
7. kemudian kita dapat membuka halaman utama kemudian mengarah pada halaman Home maka akan keluar tampilan "home works!" yang artinya routing halaman home berhasil https://user-images.githubusercontent.com/62321779/77913508-935e3980-72be-11ea-9081-947ffe03a088.png
8. Untuk menambahkan navigasi ke halaman student kita dapat meniru langkah 5-6. <br>
https://user-images.githubusercontent.com/62321779/77915169-31eb9a00-72c1-11ea-952e-7c643ce43555.png <br>
Selanjutnya tambahkan URL pada halam utama https://user-images.githubusercontent.com/62321779/77915169-31eb9a00-72c1-11ea-952e-7c643ce43555.png
9. Kita dapat memeriksa apkah navigasi halaman tersebut berhasil dibuat dengan mengetikkan "localhost:4200/student" atau dengan mengklik link student, jika muncul halaman "student works!" maka navigasi halaman student telah berhasil kita buat. https://user-images.githubusercontent.com/62321779/77915513-d2da5500-72c1-11ea-8949-7fedf6b952aa.png