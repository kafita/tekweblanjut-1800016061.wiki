Langkah-Langkah Membuat Aplikasi Buku Alamat Menggunakan Angular dan Codeigniter, sbb:

1.	Project1 membuat aplikasi buku alamat dengan fungsional CRUD (Create, Read, Update, Delete).
 ![image](https://user-images.githubusercontent.com/62319394/79462088-4352d700-8021-11ea-9321-301076c6467b.png)

2.	Lalu ke folder buku-alamat dan ketikkan perintah ng serve.
 ![image](https://user-images.githubusercontent.com/62319394/79462277-74330c00-8021-11ea-9f89-ba1ecd0d037f.png)
3.	Kemudian integrasikan material desain kedalam projek angular kita dengan perintah ng add @angular/material.
 ![image](https://user-images.githubusercontent.com/62319394/79462309-7f863780-8021-11ea-8632-091422110a95.png)
4.	Isi app.module.ts seperti ini. 
 ![image](https://user-images.githubusercontent.com/62319394/79462339-8c0a9000-8021-11ea-84bd-02888508093c.png)
5.	Isi app.component.css seperti ini.
 ![image](https://user-images.githubusercontent.com/62319394/79462373-975dbb80-8021-11ea-8df7-14c4cc8cbc0e.png)
6.	Isi app.component.html seperti ini.
 ![image](https://user-images.githubusercontent.com/62319394/79462568-df7cde00-8021-11ea-95ae-5bb2667c2993.png)
7.	Membuat component baru untuk mendesain dialog tambah alamat gunakan perintah ng generate component tambah-alamat.
 ![image](https://user-images.githubusercontent.com/62319394/79462586-e73c8280-8021-11ea-9e2b-862258a3fef8.png)
8.	Isi app.component.ts seperti ini.
 ![image](https://user-images.githubusercontent.com/62319394/79462605-ed326380-8021-11ea-911b-1b7c73eb59db.png)
9.	Buat komponen detail-alamat. Caranya sama seperti membuat komponen tambah-alamat dengan perintah ng generate component detail-alamat.
 ![image](https://user-images.githubusercontent.com/62319394/79462629-f6bbcb80-8021-11ea-961b-4a2639bec0bf.png)
10.	Kemudian pada detail-alamat.component.html tambahkan kode berikut.
 ![image](https://user-images.githubusercontent.com/62319394/79462647-fcb1ac80-8021-11ea-8b1a-98ce9a9c87f5.png)

11.	Pada app.module.ts tambahkan kode seperti ini.
 ![image](https://user-images.githubusercontent.com/62319394/79462955-69c54200-8022-11ea-9528-35f7837c6b48.png)
12.	Import komponen detail-alamat pada app.component.ts dan tambahkan fungsi detailAlamat() seperti gambar dibawah.
 ![image](https://user-images.githubusercontent.com/62319394/79462970-6fbb2300-8022-11ea-8a5a-9fe8185621ed.png)
13.	Pada app.component.html tambahkan kode untuk memanggil fungsi detailAlamat() di list-menu.
 ![image](https://user-images.githubusercontent.com/62319394/79462994-76499a80-8022-11ea-9b1b-b8c710ca24f1.png)
14.	Buat komponen dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi (ini adalah shortcut).
 ![image](https://user-images.githubusercontent.com/62319394/79463011-7c3f7b80-8022-11ea-8a65-fcf741c1477f.png)
15.	Masukkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts
 ![image](https://user-images.githubusercontent.com/62319394/79463043-86617a00-8022-11ea-9ef2-183b6f4f0af2.png)
16.	Menambahkan fungsi konfirmasiHapus() pada app.component.ts dan jangan lupa import komponen DialogKonfirmasiComponent.
 ![image](https://user-images.githubusercontent.com/62319394/79463353-f112b580-8022-11ea-9651-90c7e26c8aa9.png)
17.	Tambahkan kode pada file dialog-konfirmasi.component.html menjadi seperti ini.
 ![image](https://user-images.githubusercontent.com/62319394/79463370-f53ed300-8022-11ea-957a-e2f357e379b8.png)

18.	Terdapat kendala pada bagian DialogKonfirmasi.component.ts 
 ![image](https://user-images.githubusercontent.com/62319394/79463387-fc65e100-8022-11ea-98dd-dace9f656dfa.png) 

diperbaiki dengan cara sebagai berikut
![image](https://user-images.githubusercontent.com/62319394/79463400-0091fe80-8023-11ea-97da-afd5a95fe332.png)

Membuat Dialog Edit Data
1.Untuk membuat adanya dialog edit data Membutuhkan  server untuk penyimpanan data. Untuk menghubungkan antara aplikasi angular dengan server kita akan menggunakan PHP. Sebagai media perantaranya kita menggunakan API. Jangan lupa untuk mengaktifkan xampp. Langkah pertama adalah install Codeigniter(framework php) setelah terdownload taruh folder pada htdocs xampp. 

2.Setelah itu agar aplikasi angular dapat terhubung dengan API Codeigniter pasang modul HTTP pada app.module.ts

 ![image](https://user-images.githubusercontent.com/62319394/79463950-afced580-8023-11ea-89a6-c484d5a5ba11.png)
3.Lalu pada cmd ketikkan perintah ng g service api untuk membuat api.service.ts
 ![image](https://user-images.githubusercontent.com/62319394/79464091-da209300-8023-11ea-84c5-7a9e726f2562.png)
4.Pada file api.service.ts ketikkan kode seperti berikut.
 ![image](https://user-images.githubusercontent.com/62319394/79464121-e147a100-8023-11ea-9de9-d12f6ea6dd1f.png)
5.Untuk memanggil data pada server tambahkan kode pada file app.component.ts
![image](https://user-images.githubusercontent.com/62319394/79464495-531fea80-8024-11ea-8e95-c2cd8508a5ce.png)

6.Nyalakan apache dan mysql pada xampp. Buka localhost pada browser. Buka console pada network status. Jika statusnya “OK” seperti gambar dibawah maka permintaan data dari aplikasi angular sudah berjalandan memperoleh respon dari server. 
 ![image](https://user-images.githubusercontent.com/62319394/79464217-fa505200-8023-11ea-89b6-434a9ae7265d.png)

7.Kemudian buat database dengan nama buku_alamat pada phpmyadmin dengan caraa ketiikkan localhost/phpmyadmin pada browser.
![image](https://user-images.githubusercontent.com/62319394/79464729-a42fde80-8024-11ea-8bc9-82c599094425.png)
8.Buat tabel alamat secara manual dengan atribut sebagai berikut.
 
 ![image](https://user-images.githubusercontent.com/62319394/79464697-9aa67680-8024-11ea-995d-893309b74a7b.png)
9.Lalu masukkan perintah insert into ke SQL seperti berikut ini.

![image](https://user-images.githubusercontent.com/62319394/79464761-ae51dd00-8024-11ea-8d02-865c4588ec9e.png) 
10.Langkah selanjutnya adala pada folder rest-api/application/config/database.php isikan buku_alamat (nama database yang telah kita buat) pada atribut database 
 
![image](https://user-images.githubusercontent.com/62319394/79464773-b447be00-8024-11ea-969d-bd757932c046.png)

11.Pada api.service.ts tambahkan kode menjadi seperti berikut
 
![image](https://user-images.githubusercontent.com/62319394/79465038-0b4d9300-8025-11ea-88c2-46d6973d68bd.png)

12.Ubah fungsi getData() pada file app.component.ts menjadi seperti berikut.
 
![image](https://user-images.githubusercontent.com/62319394/79465052-11dc0a80-8025-11ea-8ae7-8d5a44ef82c0.png)

13.Periksa apakah data alamat yang disediakan oleh API Codeigniter telah tersedia dengan membuat console network pada browser lihat pada data

![image](https://user-images.githubusercontent.com/62319394/79465070-16a0be80-8025-11ea-884c-a32a55770e32.png)
 
14.Ubah app.component.html menjadi seperti berikut.
 
![image](https://user-images.githubusercontent.com/62319394/79465087-1bfe0900-8025-11ea-93ce-0f88d462ed1e.png)

15.Tambahkan fungsi simpan(data) pada api.service.ts
 
![image](https://user-images.githubusercontent.com/62319394/79465105-215b5380-8025-11ea-9a3a-30bddae06f68.png)

16.Import dan tambahkan kode pada file tambah-alamat.component.ts
 
![image](https://user-images.githubusercontent.com/62319394/79465432-8a42cb80-8025-11ea-8433-399fb3d9a5e1.png)

17.Modifikasi tambah-alamat.component.html menjadi seperti berikut.

![image](https://user-images.githubusercontent.com/62319394/79465449-8f077f80-8025-11ea-8c60-266ba589df1c.png)
 
18.Import dan modifikasi file menjadi seperti berikut.

![image](https://user-images.githubusercontent.com/62319394/79465472-94fd6080-8025-11ea-976e-c3a368c0ff5b.png) 

19.Pada app.component.ts ubah fungsi buatAlamat(). This.dialogRef.close(true); ubah menjadi this.getData();
 
![image](https://user-images.githubusercontent.com/62319394/79465498-9cbd0500-8025-11ea-8a60-129b4e83d551.png)

20.Modifikasi file app.component.html untuk manampilkan detail data yang tersimpan.

![image](https://user-images.githubusercontent.com/62319394/79465518-a34b7c80-8025-11ea-8544-f7ca50286b20.png)
 
21.Tambahkan kode data:item pada fungsi detailAlamat(item) di file app.component.ts
 
![image](https://user-images.githubusercontent.com/62319394/79466344-a72bce80-8026-11ea-8c44-6dfbec34fa66.png)

22.Pada detail-alamat.component.ts  tambahkan kode menjadi seperti berikut.
 
![image](https://user-images.githubusercontent.com/62319394/79466359-ae52dc80-8026-11ea-94eb-ac06bd4afd69.png)

23.Tambahkan kode pada detail-alamat.component.html menjadi seperti berikut.

![image](https://user-images.githubusercontent.com/62319394/79466377-b579ea80-8026-11ea-86f8-2510aadbc656.png)
 
24.Tambahkan fungsi editAlamat(data) pada app.component.ts menjadi seperti berikut.

![image](https://user-images.githubusercontent.com/62319394/79466398-bd398f00-8026-11ea-8c09-85bfe138c001.png) 

25.Modifikasi tambah-alamat.component.ts menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62319394/79466412-c296d980-8026-11ea-9dd8-2c45707540ed.png)
 
26.Tambahkan kode pada fungsi buatAlamat() pada app.component.ts menjadi seperti berikut.
 
![image](https://user-images.githubusercontent.com/62319394/79466426-c9255100-8026-11ea-8a9a-7e74649fc4d7.png)

27.Tambahkan kode pada app.component.ts seperti berikut.
 ![image](https://user-images.githubusercontent.com/62319394/79466825-4b157a00-8027-11ea-8e3f-1cc9cbeb93a8.png)

28.Pastikan pada button delete telah ditambah parameter id
![image](https://user-images.githubusercontent.com/62319394/79466851-523c8800-8027-11ea-9eea-bf787d206048.png) 

29.Pada api.service.ts tambahkan fungsi seperti gambar berikut.
 ![image](https://user-images.githubusercontent.com/62319394/79466869-58326900-8027-11ea-90d1-91bf058e43a9.png)

30.Langkah terakhir adalah mendistribusikan aplikasi ke website. Jalankan perintah ng build –base-href ./ pada cmd . kemudian pindahkan folder dist/buku-alamat ke dalam folder htdocs di xampp. Pastikan nama folder adalah buku-alamat. 
 
![image](https://user-images.githubusercontent.com/62319394/79466892-5ff20d80-8027-11ea-9cb9-71129c8b1aff.png)

31.Kemudian buka pada browser anda localhost/buku-alamat.
 ![image](https://user-images.githubusercontent.com/62319394/79466920-66808500-8027-11ea-9433-ff3a35d0d366.png)