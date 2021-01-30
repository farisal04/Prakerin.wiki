**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum WR.WB.

Pada kesempatan kali ini saya akan membahas tentang Permission Linux pada debian. Linux menerapkan hak akses file yang sangat ketat, setiap file akan dibeli label *(file attribute)* yang menjabarkan hak akses untuk user dan group terhadap file tersebut. Hanya user dan group tertentu yang bisa membaca,memodifikasi dan mengeksekusi file tersebut. Atribut ini sering disebut dengan **File Permission**.

Pada Permission terdapat 3 kelompok user,yaitu : 

1. *Owner* : Menjelaskan Permission/hak akses untuk owner/pemilik file tersebut.

2. *Group* : Menentukan permission/hak akses untuk sekelompok user yang masuk dalam group tersebut.

3. *Other/World* : Menentukan permission/hak akses untuk semua user yang ada di sistem.

![image](https://user-images.githubusercontent.com/75657872/106349176-7ccda800-62fe-11eb-9a61-88b3d6abfa68.png)

File tersebut terdiri dari beberapa type, yaitu :

(d) : Jenis file Direktori.

(-) : Jenis file bukan Direktori.

(l) : Menunjukkan file jenis link seperti yang dibuat pakai command ln -s.

(b) : Block device, seperti flash disk, partisi hard drive, dsb.

(c) : File character class seperti serial console.

(s) : File socket jenis Unix.

Flag File permission Huruf (RWX)

1. Read (R) : Hak akses untuk membaca isi file/folder.

2. Write (W) : Hak akses untuk memodifikasi suatu file/memodifikasi isi folder.

3. Execute(X) : Hak akses untuk mengeksekusi sutu file/menjalankan aplikasi.

*Untuk Merubah Permission terdapat dua cara yaitu:*

1. Mode Text.

(u)  untuk user/owner.

(g)  untuk group.

(o)  untuk other.

(a)  untuk semua kelas (owner, group dan other).

2. Mode Numberic.

 Angka (0) menunjukan owner/group/other tidak memiliki permission.

 Angka (1) menunjukan owner/group/other memiliki permission read.

 Angka (2) menunjukan owner/group/other memiliki permission write.

 Angka (4) menunjukan owner/group/other memiliki permission execute.


***


Jenis-Jenis Permission Dalam Linux

**A. Chmod**

Chmod (Change mode) berfungsi untuk mengubah permission suatu file atau direktori.

Langkah - langkah konfigurasi:

1. Buatlah user baru.

`/usr/sbin/adduser namauser`

![chmod 1](https://user-images.githubusercontent.com/75657872/106349705-c61ff680-6302-11eb-8983-e99dedc2ad8a.png)

2. buat direktori baru, Kemudian cek direktorinya.

`mkdir namadirektori`

`ls -lah`

![chmod 2](https://user-images.githubusercontent.com/75657872/106349706-c6b88d00-6302-11eb-84af-0ad37914d6ff.png)

3. Kemudian masuk kedalam direktori yang dibuat.

`cd namadirektori`

![chmod 3](https://user-images.githubusercontent.com/75657872/106349707-c7512380-6302-11eb-8b80-ca1fc8371fac.png)

4. Buat sebuah file, lalu cek file tersebut.

`touch namafile.txt`

`ls -lah`

![chmod 4](https://user-images.githubusercontent.com/75657872/106349708-c7e9ba00-6302-11eb-83bc-c51383066bea.png)

5. Masuk kedalam user yang dibuat tadi, lalu buatlah sebuah file.

`su namauser`

`touch namafile.txt`

![chmod 5](https://user-images.githubusercontent.com/75657872/106349709-c8825080-6302-11eb-991d-2553c56f3479.png)

(user tersebut tidak bisa membuat file karena permission denied)

6. Keluar dari direktori.

`cd ..`

![chmod 6](https://user-images.githubusercontent.com/75657872/106349702-c4eec980-6302-11eb-9263-603ac3ee73be.png)

7. Ubahlah permission dan cek kembali statusnya.

`chmod -R 757 namadirektori`

`ls -lah`

![chmod 7](https://user-images.githubusercontent.com/75657872/106349703-c5876000-6302-11eb-82cb-3a1df3306ab6.png)

8. Gunakan kembali user yang tadi belum mendapatkan permission. Kemudian buatlah lagi sebuah file, lalu cek.

`touch namafile.txt`

`ls -lah`

![chmod 8](https://user-images.githubusercontent.com/75657872/106349704-c61ff680-6302-11eb-8f05-f502e6d3ce3d.png)


**B. Chgrp**

Chrgp (Change Group) berfungsi untuk merubah kepemilikan grup terhadap file atau direktori.

Langkah - langkah konfigurasi:

1. Buatlah sebuah direktori. Kemudian cek direktorinya.

`mkdir namadirektori`

`ls -lah`

![chgrp 1](https://user-images.githubusercontent.com/75657872/106350408-ca9ade00-6307-11eb-82ae-4cfb1bb8dff6.png)

(Dapat dilihat direktori tersebut root)

2. Kemudian buatlah sebuah group. 

`/usr/sbin/addgroup namagroup`

![chgrp 2](https://user-images.githubusercontent.com/75657872/106350409-cbcc0b00-6307-11eb-9e63-fef10219ecb5.png)

3. Masukkan user yang tadi dibuat kedalam grup.

`usermod -a -G namagrup namauser`

![chgrp 3](https://user-images.githubusercontent.com/75657872/106350410-cbcc0b00-6307-11eb-9b07-8604a0984b07.png)

4. Ubah Kepemilikan group lalu cek statusnya.

`chgrp /home/namagroup/namadirektori`

`ls -lah`

![chgrp 4](https://user-images.githubusercontent.com/75657872/106350411-cc64a180-6307-11eb-92ec-82a922dcc6b3.png)


**C. Chown**

Chown (Change Owner) berfungsi untuk mengganti owner dari suatu file atau direktori.

Langkah - langkah konfigurasi:

1. buatlah sebuah direktori lalu cek ownernya.

`mkdir namadirektori`

`ls -lah`

![chown 1](https://user-images.githubusercontent.com/75657872/106350412-ccfd3800-6307-11eb-84c2-5f313ea87b0f.png)

2. Masuk kedalam direktori root.

`su`

![chown 2](https://user-images.githubusercontent.com/75657872/106350413-ccfd3800-6307-11eb-8231-5952b3860610.png)

3. Kemudian ubah owner direktori tersebut.

`chown namauser namadirektori`

![chown 3](https://user-images.githubusercontent.com/75657872/106350414-ce2e6500-6307-11eb-96ab-ae4a5fc16fb7.png)
