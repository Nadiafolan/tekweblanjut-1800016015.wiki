Pada kali ini akan menjelaskan cara mengerjakan tugas baru dengan menggunakan template pada Angular dengan nama buku-alamat.
Berikut langkah-langkahnya :

1. Klik lah _Windows + R_ di keyboard, lalu ketiklah _cmd_ dan ketiklah _ng new buku-alamat_. Lalu ketiklah _Y_, dan 
   pilihlah _CSS_. Dan kemudian tunggulah sampai _Installing Packages_-nya selesai.


2. Jika proses installnya sudah selesai maka akan muncul kalimat __Directory is already under version control_. Skipping _
   _initialization of git. _Seperti pada gambar dibawah ini.


3. Lalu ketiklah perintah _ng serve_ dan tunggu hingga _Compiled Successfully_.


4. Lalu bukalah browser dan ketiklah _Localhost:4200_ dan akan muncul tampilan seperti pada di gambar ini.


5. Lalu masuklah ke folder buku-alamat dengan mengetik perintah _cd buku-alamat_. Setelah itu ketiklah perintah _ng add _
   _@angular/material_ untuk menginstall template yang akan ditampilkan di Localhost tadi.


6. Tunggulah proses installing hingga muncul pilihan tema seperti dibawah ini.


7. Kemudian klik Enter pada pilihan _Indigo/Pink_ dan ketik lah_ Y _hingga seperti pada gambar dibawah ini dan tunggulah 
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
