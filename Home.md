Pada kali ini akan menjelaskan cara mengerjakan tugas baru dengan menggunakan template pada Angular dengan nama buku-alamat.
Berikut langkah-langkahnya :

1. Klik lah _Windows + R_ di keyboard, lalu ketiklah _cmd_ dan ketiklah _ng new buku-alamat_. Lalu ketiklah _Y_, dan 
   pilihlah _CSS_. Dan kemudian tunggulah sampai _Installing Packages_-nya selesai.


2. Jika proses installnya sudah selesai maka akan muncul kalimat _Directory is already under version control_. 
  _Skipping initialization of git._Seperti pada gambar dibawah ini.


3. Lalu ketiklah perintah _ng serve_ dan tunggu hingga _Compiled Successfully_.


4. Lalu bukalah browser dan ketiklah _Localhost:4200_ dan akan muncul tampilan seperti pada di gambar ini.


5. Lalu masuklah ke folder buku-alamat dengan mengetik perintah _cd buku-alamat_. Setelah itu ketiklah perintah _ng add _
   _@angular/material_ untuk menginstall template yang akan ditampilkan di Localhost tadi.


6. Tunggulah proses installing hingga muncul pilihan tema seperti dibawah ini.


7. Kemudian klik Enter pada pilihan _Indigo/Pink_ dan ketik lah _Y_ hingga seperti pada gambar dibawah ini dan tunggulah 
   prosesnya sampai selesai.


8. Jika prosesnya telah selesai maka akan muncul kalimat _Package Installed Successfully_ seperti pada gambar dibawah ini.


9. Kemudian menerapkan template tersebut ke dalam project yang sedang buat, dengan mengimport komponen material ke dalam 
   modul _app.module.ts._


10. Lalu jalankan web browser dan hasilnya adalah seperti gambar dibawah.


11. Setelah itu akan membuat komponen yang digunakan dengan material desain. Dan akan membuat 
    toolbar, tambahkan _css .spacer_ pada _app.component.css_.


12. Tambahkan button _“Tambah Alamat”_ pada _app.component.html_ didalam toolbar yang dibuat. 


13. Kemudian Membuat desain card pada _app.component.html_. Gambar pada _matListAvatar_ mengarah pada folder _src/assets_, 
    jika gambar tidak muncul tambahkan gambar terlebih dahulu pada folder _assets_ atau menambahkan “/” dibagian depan “… 
   _assets/avatar.png" alt="...">_. 


14. Kemudian ketiklah perintah _ng generate component detail-alamat_ seperti pada gambar dibawah ini.


15. Selanjutnya akan membuat _list menu_, list menu merupakan komponen _Material Desain _untuk menampilkan daftar menu 
    dalam tampilan popup yang muncul setelah sebuah tombol ditekan. List menu yang akan dibuat adalah _DETAIL, EDIT,_ dan 
    _DELETE_. Pertama import komponen yang diperlukan pada _app.module.ts_. 


16. Lalu ketiklah perintah _ng generate component tambah-alamat_ seperti pada gambar dibawah ini.


17. Selanjutnya menambahkan komponen baru pada atribut _EntryComponents_. 


18. Setelah itu kita masuk ke dalam _tambah-alamat/tambah-alamat.component.html_ dan masukkan kode HTML yang ada, nantinya 
    kode HTML tersebut akan keluar ketika ingin menambahkan alamat baru. 


19. Kemudian menambahkan perintah untuk menampilkan dialog tersebut dengan menambahkan beberapa kode ke dalam 
    _app.component.ts_.


20. Lalu ketiklah perintah _ng g c dialog-konfirmasi_ seperti dibawah ini.


21. Lalu lanjutkan dengan menambahkan komponen _DetaiAlamatComponent_ pada _EntryComponents_ dalam file _app.module.ts_ 
    dan jangan lupa tambahkan komponen _DetailAlamatComponent_ pada _app.component.ts_.


22. Kemudian masuk ke dalam file _app.compnent.html_ dan tambahkan _“detailAlamat()”_ pada menu _Detail_.


23. Kemudian tambahkan kode HTML pada file _dialog-konfirmasi/dialog-konfirmasi.html_.


24. Selanjutnya tambahkan _fungsi konfirmasi()_ pada _dialog-konfirmasi/dialog-konfirmasi.ts_ untuk memberikan nilai_ true_ saat pengguna menekan tombol _Yes, Delete!_. 


25. Seperti inilah hasilnya setelah melakukan sampai langkah ke sepuluh.


26. Langkah selanjutnya adalah kita akan membuat API menggunakan Codeigniter. Pertama, pastikan Apache aktif, selanjutnya menginstal Codeigniter dan gunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Sebelum itu kita download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3, lalu pindahkan ke dalam folder htdocs pada XAMPP dan ubah Namanya menjadi rest-api. Jika semua bahan sudah siap kita lanjutkan pengerjaanya, Pertama mengatur koneksi HTTP Angular, kita perlu untuk memasang modul HTTP pada app.module.ts.


27. Lalu ketiklah lah perintah ng g service api seperti pada gambar dibawah ini.


28. Setelah itu buatlah fungsi “export class ApiService” pada api.service.ts. 


29. Selanjutnya menambahkan kode pada app.component.ts yang nantinya akan digunakan untuk memanggil data pada server melalui komponen app.component.ts. Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts yaitu this.getData(), this.api, status(). 


30. Ketiklah localhost/rest-api/index.php/api/status. Jika muncul OK maka cara yang dilakukan diatas sudah benar.


31. Lalu pada bagian tambah-alamat.component.html ditambahlah code seperti pada gambar dibawah ini.


32. Dan kemudian akan muncul tampilan seperti pada gambar dibawah ini jika mengklik Add Address.


33. Kemudian pada Localhost ketiklah localhost/phpMyAdmin, lalu buatlah database-nya seperti pada gambar dibawah ini dengan nama table alamat isilah sesuai dengan ketentuan yang ada.


34. Jika sudah mengisi tabelnya maka akan terlihat seperti pada gambar dibawah ini hasilnya.


35. Kemudian untuk menambah data baru pada database tadi maka ketiklah perintah INSERT INTO alamat (‘id’, ‘Name’, ‘HP’, ‘Email’, ‘Address’, ‘City’, ‘Province’, ‘Code Pos’) VALUES (01, ‘Joe Surya’, ‘082392983266’, ‘jooooeeee@gmail.com’, ‘Jl. Kenangan NO. 66 Umbulharjo’, ‘Yogyakarta’, ‘DIY’, ‘23456’);.


36. Setelah itu klik Kirim dan akan muncul tampilan seperti pada gambar dibawah ini yang menandakan data tersebut sudah ditambahkan pada database tadi.


37. Tahap selanjutnya adalah kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Pertama, update file api.service.ts. 


38. Yang kedua adalah Update file app.component.ts .


39. Lalu periksalah data yang telah ditambahkan tadi dengan cara localhost/rest-api/index.php/api/data. Jika sudah muncul data sesuai yang kita masukkan tadi maka sudah benar.


40. Lalu akan muncul tampilan seperti pada gambar dibawah ini, terdapat tambahan list alamat.


41. Lalu akan tampak seperti pada gambar dibawah ini.


42. Selanjutnya kita akan membuat list daftar alamat otomatis diperbarui, Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan masukkan kodenya. 


43. Tahap selanjutnya kita akan menampilkan detail data yang tersimpan, dengan memodifikasi alamat mat-menu pada app.component.html. Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html. Perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll). 


44. Kedua, buka file app.component.ts dan sesuaikan kodenya. Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data. 


45. Ketiga, buka file detail-alamat.component.ts dan sesuaikan kodenya. Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.


46. Keempat, buka file detail-alamat.component.html dan sesuaikan kodenya, nantinya detail alamat akan menampilkan data user, yang mana user tersebut datanya sudah tersimpan didalam database. 


47. Selanjutnya kita akan membuat sebuah system dimana data Ketika diedit maka akan berubah, caranya adalah kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)). 


48. Kedua, sesuaikan kode pada app.component.ts untuk fungsi menampilkan dialog formulir, Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail alamat.


49. Ketiga, sesuaikan file tambah-alamat.component.ts. Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Selanjutnya esuaikan kode pada app.component.ts. Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsi tambah baru atau pembaruan data. 


50. Memasuki Langkah berikutnya adalah menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts dan sesuaikan kodenya 


51. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data. 


52. Setelah itu ketiklah ng build –base-href ./ dan tunggulah sampai muncul seperti pada tampilan dibawah ini.


53. Setelah itu periksalah folder buku-alamat apakah ada tambahan folder yang bernama dist, jika ada maka perintah yang diketik tadi sudah benar.


54. Lalu file dist tersebut pindahkanlah ke folder xampp dan masukkan ke folder htdocs seperti pada gambar dibawah ini.


55. Lalu ubahlah nama folder dist tadi menjadi buku-alamat.


56. Dan yang terakhir ketiklah localhost/buku-alamat pada browser dan akan muncul tampilan seperti pada gambar dibawah ini.

