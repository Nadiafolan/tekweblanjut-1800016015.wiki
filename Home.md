Pada kali ini akan menjelaskan cara mengerjakan tugas baru dengan menggunakan template pada Angular dengan nama buku-alamat.
Berikut langkah-langkahnya :

1. Klik lah _Windows + R_ di keyboard, lalu ketiklah _cmd_ dan ketiklah _ng new buku-alamat_. Lalu ketiklah _Y_, dan 
   pilihlah _CSS_. Dan kemudian tunggulah sampai _Installing Packages_-nya selesai.
   ![image](https://user-images.githubusercontent.com/62320002/79690332-21a55a00-8284-11ea-8584-3edb3539a85b.png)

2. Jika proses installnya sudah selesai maka akan muncul kalimat _Directory is already under version control_. 
  _Skipping initialization of git._Seperti pada gambar dibawah ini.
   ![image](https://user-images.githubusercontent.com/62320002/79690345-2e29b280-8284-11ea-8308-4c7201f363cc.png)

3. Lalu ketiklah perintah _ng serve_ dan tunggu hingga _Compiled Successfully_.
   ![image](https://user-images.githubusercontent.com/62320002/79690350-34b82a00-8284-11ea-874c-dbd14157e548.png)

4. Lalu bukalah browser dan ketiklah _Localhost:4200_ dan akan muncul tampilan seperti pada di gambar ini.

   ![image](https://user-images.githubusercontent.com/62320002/79690357-3b46a180-8284-11ea-984f-6cb468bfe3de.png)

5. Lalu masuklah ke folder buku-alamat dengan mengetik perintah _cd buku-alamat_. Setelah itu ketiklah perintah _ng add _
  _@angular/material_ untuk menginstall template yang akan ditampilkan di Localhost tadi.

   ![image](https://user-images.githubusercontent.com/62320002/79690367-47326380-8284-11ea-8a24-c579c3e4ce83.png)

6. Tunggulah proses installing hingga muncul pilihan tema seperti dibawah ini.
   ![image](https://user-images.githubusercontent.com/62320002/79690375-51546200-8284-11ea-992d-d524f3988e65.png)

7. Kemudian klik Enter pada pilihan _Indigo/Pink_ dan ketik lah _Y_ hingga seperti pada gambar dibawah ini dan tunggulah 
   prosesnya sampai selesai.

   ![image](https://user-images.githubusercontent.com/62320002/79690386-59140680-8284-11ea-9403-7a6e654de72a.png)

8. Jika prosesnya telah selesai maka akan muncul kalimat _Package Installed Successfully_ seperti pada gambar dibawah ini.

   ![image](https://user-images.githubusercontent.com/62320002/79690393-629d6e80-8284-11ea-8f83-048285331f07.png)

9. Kemudian menerapkan template tersebut ke dalam project yang sedang buat, dengan mengimport komponen material ke dalam 
   modul _app.module.ts._
   ![image](https://user-images.githubusercontent.com/62320002/79690403-6b8e4000-8284-11ea-94ce-27202d2da8c9.png)

10. Lalu jalankan web browser dan hasilnya adalah seperti gambar dibawah.
    ![image](https://user-images.githubusercontent.com/62320002/79690435-92e50d00-8284-11ea-9e57-0e0f1f759239.png)

11. Setelah itu akan membuat komponen yang digunakan dengan material desain. Dan akan membuat 
    toolbar, tambahkan _css .spacer_ pada _app.component.css_.
    ![image](https://user-images.githubusercontent.com/62320002/79690441-9aa4b180-8284-11ea-9ac5-8a3a4ea7016c.png)

12. Tambahkan button _“Tambah Alamat”_ pada _app.component.html_ didalam toolbar yang dibuat. 
    ![image](https://user-images.githubusercontent.com/62320002/79690446-a1cbbf80-8284-11ea-8dc6-207e344b92c4.png)

13. Kemudian Membuat desain card pada _app.component.html_. Gambar pada _matListAvatar_ mengarah pada folder _src/assets_, 
    jika gambar tidak muncul tambahkan gambar terlebih dahulu pada folder _assets_ atau menambahkan “/” dibagian depan “… 
   _assets/avatar.png" alt="...">_.
    ![image](https://user-images.githubusercontent.com/62320002/79690453-a8f2cd80-8284-11ea-9ca0-9bb8d81d8490.png)

14. Kemudian ketiklah perintah _ng generate component detail-alamat_ seperti pada gambar dibawah ini.

    ![image](https://user-images.githubusercontent.com/62320002/79690460-b019db80-8284-11ea-898c-d62e532b78d1.png)

15. Selanjutnya akan membuat _list menu_, list menu merupakan komponen _Material Desain _untuk menampilkan daftar menu 
    dalam tampilan popup yang muncul setelah sebuah tombol ditekan. List menu yang akan dibuat adalah _DETAIL, EDIT,_ dan 
    _DELETE_. Pertama import komponen yang diperlukan pada _app.module.ts_. 

    ![image](https://user-images.githubusercontent.com/62320002/79690486-d8a1d580-8284-11ea-982b-1d086510fc0e.png)

16. Lalu ketiklah perintah _ng generate component tambah-alamat_ seperti pada gambar dibawah ini.
    ![image](https://user-images.githubusercontent.com/62320002/79690492-e0617a00-8284-11ea-9632-d32fe4251117.png)

17. Selanjutnya menambahkan komponen baru pada atribut _EntryComponents_. 
    ![image](https://user-images.githubusercontent.com/62320002/79691191-48fe2600-8288-11ea-83b2-40eec5534bd4.png)

18. Setelah itu kita masuk ke dalam _tambah-alamat/tambah-alamat.component.html_ dan masukkan kode HTML yang ada, nantinya 
    kode HTML tersebut akan keluar ketika ingin menambahkan alamat baru. 

    ![image](https://user-images.githubusercontent.com/62320002/79691195-4f8c9d80-8288-11ea-885f-9bcbbcfef172.png)

19. Kemudian menambahkan perintah untuk menampilkan dialog tersebut dengan menambahkan beberapa kode ke dalam 
    _app.component.ts_.

    ![image](https://user-images.githubusercontent.com/62320002/79691203-56b3ab80-8288-11ea-934b-abc7fedf0d8d.png)

20. Lalu ketiklah perintah _ng g c dialog-konfirmasi_ seperti dibawah ini.
    ![image](https://user-images.githubusercontent.com/62320002/79691211-5ca98c80-8288-11ea-9d04-0f116a44c006.png)

21. Lalu lanjutkan dengan menambahkan komponen _DetaiAlamatComponent_ pada _EntryComponents_ dalam file _app.module.ts_ 
    dan jangan lupa tambahkan komponen _DetailAlamatComponent_ pada _app.component.ts_.

    ![image](https://user-images.githubusercontent.com/62320002/79691217-63d09a80-8288-11ea-880f-15b63efb6265.png)

22. Kemudian masuk ke dalam file _app.compnent.html_ dan tambahkan _“detailAlamat()”_ pada menu _Detail_.

    ![image](https://user-images.githubusercontent.com/62320002/79691221-6a5f1200-8288-11ea-8d2b-a7d65e2f957b.png)

23. Kemudian tambahkan kode HTML pada file _dialog-konfirmasi/dialog-konfirmasi.html_.
    ![image](https://user-images.githubusercontent.com/62320002/79691226-721eb680-8288-11ea-81ef-45c842349bbd.png)

24. Selanjutnya tambahkan _fungsi konfirmasi()_ pada _dialog-konfirmasi/dialog-konfirmasi.ts_ untuk memberikan nilai_ 
    true_ saat pengguna menekan tombol _Yes, Delete!_. 
    ![image](https://user-images.githubusercontent.com/62320002/79691231-7945c480-8288-11ea-83a9-656542c78735.png)

25. Seperti inilah hasilnya setelah melakukan sampai langkah ke sepuluh.
    ![image](https://user-images.githubusercontent.com/62320002/79691237-806cd280-8288-11ea-956b-9fd81530d784.png)
    ![image](https://user-images.githubusercontent.com/62320002/79691351-2e787c80-8289-11ea-9007-4be2db2787ec.png)

26. Selanjutnya adalah membuat _API_ menggunakan _Codeigniter_. Pastikan telah connect _Apache_, lalu menginstal 
   _Codeigniter_. Download file dari repositori github _https://github.com/faridsurya/restapi_codeigniter3_, lalu 
    pindahkan ke dalam folder _htdocs_ pada _XAMPP_ dan ubahlah namanya menjadi _rest-api_. Jika semua sudah dilakukan 
    maka akan melanjutkan project tersebut, lalu atur koneksi _HTTP Angular_, perlu untuk memasang modul _HTTP_ pada 
   _app.module.ts_.
    ![image](https://user-images.githubusercontent.com/62320002/79691403-77303580-8289-11ea-9564-a27ea6cb7cdb.png)
    ![image](https://user-images.githubusercontent.com/62320002/79691411-7eefda00-8289-11ea-8985-c08d1ea9bc96.png)

27. Lalu ketiklah lah perintah _ng g service api_ seperti pada gambar dibawah ini.
    ![image](https://user-images.githubusercontent.com/62320002/79691416-86af7e80-8289-11ea-9ac0-1b1289805256.png)

28. Setelah itu buatlah fungsi _“export class ApiService”_ pada _api.service.ts_. 
    ![image](https://user-images.githubusercontent.com/62320002/79691420-8f07b980-8289-11ea-9a4c-bf20d330f4eb.png)

29. Selanjutnya menambahkan kode pada _app.component.ts_ yang nantinya akan digunakan untuk memanggil data pada server 
    melalui komponen _app.component.ts_. Terdapat tiga bagian kode yang harus ditambahkan pada file _app.component.ts_ 
    yaitu _this.getData()_, _this.api_, _status()_. 
    ![image](https://user-images.githubusercontent.com/62320002/79691422-95963100-8289-11ea-94b7-22c59145a286.png)

30. Ketiklah _localhost/rest-api/index.php/api/status_. Jika muncul _OK_ maka cara yang dilakukan diatas sudah benar.

    ![image](https://user-images.githubusercontent.com/62320002/79691427-9dee6c00-8289-11ea-8744-ce2484299dce.png)

31. Lalu pada bagian _tambah-alamat.component.html_ ditambahlah code seperti pada gambar dibawah ini.

    ![image](https://user-images.githubusercontent.com/62320002/79691432-a5ae1080-8289-11ea-9d40-b14280a25dbd.png)

32. Dan kemudian akan muncul tampilan seperti pada gambar dibawah ini jika mengklik _Add Address_.
    ![image](https://user-images.githubusercontent.com/62320002/79691454-cc6c4700-8289-11ea-8e23-25eecc440152.png)

33. Kemudian pada Localhost ketiklah _localhost/phpMyAdmin_, lalu buatlah database-nya seperti pada gambar dibawah ini 
    dengan nama table _alamat_ isilah sesuai dengan ketentuan yang ada.
    ![image](https://user-images.githubusercontent.com/62320002/79691457-d55d1880-8289-11ea-8f4d-16e60c85bae3.png)

34. Jika sudah mengisi tabelnya maka akan terlihat seperti pada gambar dibawah ini hasilnya.
    ![image](https://user-images.githubusercontent.com/62320002/79691460-e1e17100-8289-11ea-996e-cfa06213d19a.png)

35. Kemudian untuk menambah data baru pada database tadi maka ketiklah perintah _INSERT INTO alamat (‘id’, ‘Name’, ‘HP’, 
    ‘Email’, ‘Address’, ‘City’, ‘Province’, ‘Code Pos’) VALUES (01, ‘Joe Surya’, ‘082392983266’, ‘jooooeeee@gmail.com’, 
    ‘Jl. Kenangan NO. 66 Umbulharjo’, ‘Yogyakarta’, ‘DIY’, ‘23456’);_.

    ![image](https://user-images.githubusercontent.com/62320002/79691466-ed349c80-8289-11ea-9c79-f04eeff0ab83.png)

36. Setelah itu klik _Kirim_ dan akan muncul tampilan seperti pada gambar dibawah ini yang menandakan data tersebut sudah 
    ditambahkan pada database tadi.
    ![image](https://user-images.githubusercontent.com/62320002/79691596-cb87e500-828a-11ea-852c-d69d8a7e9adb.png)

37. Selanjutnya adalah menampilkan data yang tersedia pada _API_ pada daftar alamat yang sudah dibuat sebelumnya pada 
    aplikasi _Angular_. Dan update-lah file _api.service.ts_. 
    ![image](https://user-images.githubusercontent.com/62320002/79691601-d17dc600-828a-11ea-9bad-92189ce963c4.png)

38. Kemudian update file _app.component.ts_.

    ![image](https://user-images.githubusercontent.com/62320002/79691610-e0fd0f00-828a-11ea-8902-5552e37e3dae.png)

39. Lalu periksalah data yang telah ditambahkan tadi dengan cara _localhost/rest-api/index.php/api/data_. Jika sudah 
    muncul data sesuai yang kita masukkan tadi maka sudah benar.
    ![image](https://user-images.githubusercontent.com/62320002/79691617-e6f2f000-828a-11ea-9758-2f6b0a5d2086.png)

40. Lalu akan muncul tampilan seperti pada gambar dibawah ini, terdapat tambahan list alamat.
    ![image](https://user-images.githubusercontent.com/62320002/79691621-ef4b2b00-828a-11ea-90b1-4e3526d19d54.png)

41. Lalu akan tampak seperti pada gambar dibawah ini.

    ![image](https://user-images.githubusercontent.com/62320002/79691623-f70acf80-828a-11ea-9b17-99360cf2ed04.png)

42. Selanjutnya untuk membuat list daftar alamat otomatis diperbaharui, dialog penambahan data ditampilkan dan pengguna 
    sudah mengisi data dan menyimpannya, dialog akan ditutup otomatis oleh perintah _this.dialogRef.close(true);_.  Untuk 
    membuat data secara otomatis diperbaharui maka buka file _app.component.ts_ dan kemudian masukkan code-nya. 
    ![image](https://user-images.githubusercontent.com/62320002/79691632-00943780-828b-11ea-8771-7e24318a12c8.png)

43. Selanjutnya akan menampilkan detail data yang tersimpan, dengan memodifikasi alamat _mat-menu_ pada 
   _app.component.html_. Sesuaiakan trigger pada tombol yang membuka dialog detail data pada file _app.component.html_. 
    Perintah _(click)="detailAlamat(item)"_.
    ![image](https://user-images.githubusercontent.com/62320002/79691637-08ec7280-828b-11ea-867d-32ebdf53d86f.png)

44. Buka file _app.component.ts_ dan sesuaikan code-nya. 

    ![image](https://user-images.githubusercontent.com/62320002/79691644-1144ad80-828b-11ea-9931-ba50545f13f0.png)

45. Buka file _detail-alamat.component.ts_ dan sesuaikan code-nya _(object data : any merupakan variabel yang dapat dibaca 
    pada komponen HTML)_.

    ![image](https://user-images.githubusercontent.com/62320002/79691653-1a357f00-828b-11ea-99ba-4ea486c53b87.png)

46. Bukalah file _detail-alamat.component.html_ dan sesuaikan code-nya.
    ![image](https://user-images.githubusercontent.com/62320002/79691660-215c8d00-828b-11ea-96ab-110403c98cef.png)

47. Selanjutnya membuat sebuah system dimana data Ketika diedit maka akan berubah, lakukan modifikasi pada file tambah- 
   _alamat.component.ts_. Buka file _app.component.html_ dan pastikan tombol _Edit Data_ sudah memuat perintah untuk 
    membuka dialog, dilengkapi dengan parameter item _(editAlamat(item))_. 

    ![image](https://user-images.githubusercontent.com/62320002/79691664-28839b00-828b-11ea-82bf-994503821c5d.png)

48. Sesuaikan code pada _app.component.ts_ untuk fungsi menampilkan dialog formulir.
    ![image](https://user-images.githubusercontent.com/62320002/79691675-30433f80-828b-11ea-8575-db01bee727f4.png)

49. Sesuaikan file _tambah-alamat.component.ts_. Variabel data akan diisi oleh data detail alamat jika nilai variabel 
   _itemData_. Perlu melakukan modifikasi juga terhadap file _app.component.ts_ pada fungsi _buatAlamat()_ agar fungsi 
   _simpan(data)_ memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada.

    ![image](https://user-images.githubusercontent.com/62320002/79691679-3802e400-828b-11ea-899e-8db357b03334.png)

50. Memasuki Langkah berikutnya adalah menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada 
   _app.component.ts_.

    ![image](https://user-images.githubusercontent.com/62320002/79691684-3df8c500-828b-11ea-89e9-627c7fbd0ed4.png)

51. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter _id data_. 
    ![image](https://user-images.githubusercontent.com/62320002/79691696-451fd300-828b-11ea-8b6f-dc4d788d30a4.png)

52. Setelah itu ketiklah _ng build –base-href ./_ dan tunggulah sampai muncul seperti pada tampilan dibawah ini.

    ![image](https://user-images.githubusercontent.com/62320002/79691700-4bae4a80-828b-11ea-85ee-4ceccd248f78.png)

53. Setelah itu periksalah folder _buku-alamat _apakah ada tambahan folder yang bernama _dist_, jika ada maka perintah 
    yang diketik tadi sudah benar.
    ![image](https://user-images.githubusercontent.com/62320002/79691711-5b2d9380-828b-11ea-9d75-5419bc73a417.png)

54. Lalu file _dist_ tersebut pindahkanlah ke folder _xampp_ dan masukkan ke folder _htdocs_ seperti pada gambar dibawah 
    ini.
    ![image](https://user-images.githubusercontent.com/62320002/79691722-6254a180-828b-11ea-8f87-08d58cd4b24c.png)

55. Lalu ubahlah nama folder _dist_ tadi menjadi _buku-alamat_.
    ![image](https://user-images.githubusercontent.com/62320002/79691727-67b1ec00-828b-11ea-8987-c4777e18dace.png)

56. Dan yang terakhir ketiklah _localhost/buku-alamat_ pada browser dan akan muncul tampilan seperti pada gambar dibawah 
    ini.
    ![image](https://user-images.githubusercontent.com/62320002/79691738-713b5400-828b-11ea-86e0-6890d8fa8222.png)
