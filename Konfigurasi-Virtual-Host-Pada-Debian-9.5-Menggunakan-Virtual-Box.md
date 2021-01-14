**Bismillahirrahmanirrahim**


*Assalamu'alaikum WR.WB.*

Pada kesempatan kali ini saya akan memberikan sebuah cara untuk mengkonfigurasikan virtual host pada Debian. Sebalum masuk kepembahasan, sebaiknya kita mengetahui terlebih dahulu apa itu virtual host.

**Virtual host** merupakan cara untuk mengatur banyak website atau URL di dalam satu server VPS. Fungsi virtual host adalah menyediakan ruang penyimpanan untuk konten digital agar dapat diakses oleh user melalui web browser. Dengan adanya virtual host, Anda bisa menggunakan beberapa domain dalam satu server VPS.


***

Berikut adalah langkah-langkah untuk mengkonfigurasikan virtual host pada debian.


1. Buka virtual box dan login ke debian menggunakan username dan password kalian.

2. Lalu kalian update repository kalian terlebih dahulu. Jika sudah, install apache2 dengan memasukkan perintah ***apt-get install apache2*** dan ketik "Y" lalu enter.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_1.png)


3. Kemudian kita cek ip yang digunakan menggunakan perintah ***ip a***

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_2.png)


4. Setelah itu buka browser kalian, kemudian masukkan ip yang digunakan pada debian kalian.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_3.png)

`Jika berhasil maka tampilannya akan seperti gambar diatas.` 


5. Masuk kedirektori apache2 dengan memasukkan perintah ***cd /etc/apache2***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_4.png)


6. Masukkan perintah ***ls -lah***, kemudian masuk kedalam file sites-available dengan menggunakan perintah ***cd sites-available***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_5.png)


7. Setelah itu install Lynx dengan memasukkan perintah ***apt-get install lynx***, kemudian ketik "Y" dan tekan enter.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_6.png)


8. Masukkan perintah ***cat file 000-default.conf***. Lihat port berapa yang digunakan.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_7.png)


9. Pindah ke direktori apache2 dengan perintah ***cd /etc/apache2***. Kemudian masuk kedalam file ports.conf dengan memasukkan perintah ***nano ports.conf***. Tambahkan *Listen 8080* dibawah Listen 80.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_8.png)


10. Masuk ke sites-available dengan  memasukkan perintah ***cd sites-available***, kemudian masukkan perintah ***ls -lah***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_9.png)


11. Setelah itu buat file baru menggunakan perintah ***cp 000-default.conf namafile.conf***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_10.png)


12. Pindah ke direktori apache2 dengan perintah ***cd /etc/apache2***. Kemudian masuk ke file yang tadi dibuat dengan perintah ***nano (namafile).conf***. Edit file dengan mengubah **Listen 80** menjadi **Listen 8080**.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_11.png)


13. Masuk ke direktori /var/www dengan perintah ***cd /var/www***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_12.png)


14. Buat direktori baru dengan perintah ***mkdir -p (namadirektori)***. Lalu cek dengan perintah ***ls -lah***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_14.png)


15. Masuk ke direktori yang telah dibuat dengan perintah ***cd (namafile)***. Kemudian tambahkan config ***touch index.html***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_15.png)


16. Masuk ke direktori yang telah dibuat dengan menggunakan perintah ***cd (namafile)***. Kemudian masuk kedalam file **index.html**, dengan memasukkan perintah ***nano index.html***. Setelah itu edit file dengan bebas.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_16.png)


17. Kembali ke direktori sebelumnya dengan perintah ***cd ..***. dan tambahkan config ***chmod -R 755 (namadirektori)***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_17.png)


18. Kemudian masuk kedirektori sites-available. Lalu cek dengan memasukkan perintah ***ls -lah***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_19.png)


19. Masuk ke ***nano (namafile).conf***, dan edit pada bagian DocumentRoot dari html menjadi direktori yang kalian buat.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_20.png)


20. Aktifkan sitenya dengan perintah ***a2ensite (namafile)***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_21.png)


21. Kemudian kalian restart apachenya dengan memasukkan perintah ***systemctl reload apache2***.

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_22.png)


22. Jika sudah cek browser kalian dan search ***(IPyangdigunakan):8080***

![](https://github.com/farisal04/Virtual-Host/blob/main/Screenshot_23.png)




Mohon maaf jika ada kekurangan. Terima Kasih


GOOD LUCk




