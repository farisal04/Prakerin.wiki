**BISMILLAHIRRAHMANIRRAHIM**

ASSALAMU'ALAIKUM WR.WB.

Pada kesempatan kali ini saya akan memberikan sebuah tutorial untuk mengkonfigurasikan FTP server pada debian. Sebelum kita masuk ke topik pembahasan, alangkah lebih baik jika kita mengetahui apa itu FTP server. *FTP (File Transfer Protocol)* adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload).

Langsung saja kita menuju ke topik pembahasan.


*****

1. Ubah terlebih dahulu adapter network 1 dan 2 menjadi **Bridge Adapter**.

2. Masuk kedalam debian kalian.

3. Cek ip yang digunakan dengan memasukkan perintah ***ip a***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_1.png)

4. Setelah itu unduh paket dari repository dengan memasukkan perintah ***apt-get update***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_2.png)

5. Selanjutnya install FTP dengan memasukkan perintah ***apt-get install proftpd***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_3.png)

6. Cek versi FTP dengan memasukkan perintah ***proftpd -v***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_4.png)

7. Masuk ke direktori proftpd dengan memasukkan perintah ***cd /etc/proftpd***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_5.png)

8. Setelah itu kita tambahkan user dengan memasukkan perintah ***adduser (namauser)***. Lalu ketik Y dan enter.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_6.png)

9. Lalu buatlah direktori dengan memasukkan perintah ***mkdir ftpserver(namauser)***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_7.png)

10. Jika sudah selanjutnya kita masukkan perintah ***chmod 655 ftpserver(namauser)***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_8.png)

11. Setelah itu buat group dengan memasukkan perintah ***addgroup (namagrup)***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_9.png)

12. Restart FTP dengan memasukan perintah ***systemctl restart proftpd***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_10.png)

13. Kemudian kita cek status FTP-nya dengan memasukkan perintah ***systemctl status proftpd***.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_11.png)

14. Buka aplikasi Winscp. Jika kalian belum mempunyai aplikasinya kalian bisa mengunduhnya terlebih dahulu. [WINSCP Download](https://winscp.net/eng/download.php)

15. Masukkan ip, user, dan password kalian, lalu login.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_12.png)

16. Setelah itu kita transfer file yang ingin diupload.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_13.png)

![](https://github.com/farisal04/FTP/blob/main/Screenshot_14.png)

17. Kemudian kita masuk ke browser dan kemudian search ***ftp://(ip kalian)***. Lalu masukkan username dan password kalian.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_15.png)

18. Lalu jika berhasil file yang tadi diuplad akan muncul.

![](https://github.com/farisal04/FTP/blob/main/Screenshot_16.png)