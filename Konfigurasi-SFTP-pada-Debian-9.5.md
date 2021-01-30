**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum WR.WB.

Pada kesempatan kali ini saya akan memberikan cara untuk mengkonfigurasikan SFTP pada debian. Sebelum kita masuk ke topik pembahasan alangkah lebih baik jika kita mengetahui apa itu SFTP. *SFTP* merupakan singkatan dari *(SSH File Transfer Protocol)* atau *(Secure File Transfer Protocol Tool)* ini adalah sistem protokol yang terpisah dari *FTP*, tapi bekerja menggunakan cara yang sama. Bedanya, transfer file menggunakan SFTP lebih aman karena dilakukan melalui command line SSH.

Langsung saja kita menuju ke topik pembahasan.


***

1. Sebelum kita memulai konfigurasi, pertama-tama kita buat group dengan memasukkan perintah ***groupadd namagroup***.

![Screenshot_1](https://user-images.githubusercontent.com/75657872/106347886-8225f500-62f4-11eb-9a58-f46c02852535.png)

2. Setelah itu kita buat user baru dengan memasukkan perintah ***adduser namauser***.

![Screenshot_2](https://user-images.githubusercontent.com/75657872/106347888-83572200-62f4-11eb-898b-4c71410fdf88.png)

3. Masuk kedalam user yang kalian buat dengan memasukkan perinah ***cd /home/namauser***. Kemudian buat direktori baru dengan memasukkan perintah ***mkdir namadirektori***, lalu cek dengan menggunakan perintah ***ls -lah***.

![Screenshot_3](https://user-images.githubusercontent.com/75657872/106347889-83572200-62f4-11eb-874c-214e27b88948.png)

4. Jika sudah daftarkan user yang baru kalian buat kedalam group dengan memasukkan perintah ***usermod -a -G namagroup namauser***.

![Screenshot_4](https://user-images.githubusercontent.com/75657872/106347890-84884f00-62f4-11eb-82f1-263adba43e1c.png)

5. Kemudian masukkan perintah ***chown namauser.namagroup /home/namauser/namadirektori***.

![Screenshot_5](https://user-images.githubusercontent.com/75657872/106347891-84884f00-62f4-11eb-9383-8f81a19193d5.png)

6. backup file sshd config dengan memasukkan perintah ***cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup***.

![Screenshot_6](https://user-images.githubusercontent.com/75657872/106347892-8520e580-62f4-11eb-950c-7989ca7db9c3.png)

7. Masuk kedalam folder sshd_config dengan memasukkan perintah ***nano /etc/ssh/sshd_config***. Lalu edit file seperti gambar dibawah.

![Screenshot_7](https://user-images.githubusercontent.com/75657872/106348412-b7344680-62f8-11eb-8e91-026d188d20bd.png)

8. Kemudian restart ssh dengan memasukkan perintah ***systemctl restart sshd***.

![Screenshot_8](https://user-images.githubusercontent.com/75657872/106348414-b7ccdd00-62f8-11eb-9762-71e2f62c8572.png)

9. Cek status sshd dengan memasukkan perintah ***netstat -tulpen***.

![Screenshot_9](https://user-images.githubusercontent.com/75657872/106348407-b3082900-62f8-11eb-91b3-6da37d8ff664.png)

10. Kemudian lakukan pengujian mentransfer file menggunakan winscp dengan user yang berada didalam group yang tadi dibuat. 

![Screenshot_10](https://user-images.githubusercontent.com/75657872/106348408-b4395600-62f8-11eb-9e47-a7300ec42d6a.png)

11. Lakukan hal serupa pada user yang belum berada didalam group.

![Screenshot_11](https://user-images.githubusercontent.com/75657872/106348409-b56a8300-62f8-11eb-9ea6-4e6c2c870390.png)
![Screenshot_12](https://user-images.githubusercontent.com/75657872/106348411-b7344680-62f8-11eb-94ec-caa7f75ccd5f.png)

Dapat dilihat bahwa terjadi error saat mentransfer file, hal ini disebabkan karena user belum terdaftar pada group.

12. Jika kita ingin user lain dapat mentransfer file kita harus memasukkan user ke dalam group terlebih dahulu. Masuk kedalam user yang ingin ditambahkan kedalam group dengan memasukkan perintah ***cd namauser***.

![Screenshot_13](https://user-images.githubusercontent.com/75657872/106348614-13e43100-62fa-11eb-8cf5-5c62a49cdd8c.png)

13. Lalu tambahkan user yang ingin dimasukkan kedalam group dengan memasukkan perintah ***usermod -a -G namauser namagroup***. 

![Screenshot_14](https://user-images.githubusercontent.com/75657872/106348615-13e43100-62fa-11eb-8566-cd9c5a00f28c.png)

14. cek user dengan memasukkan perintah ***cat /etc/group***.

![Screenshot_15](https://user-images.githubusercontent.com/75657872/106348610-10e94080-62fa-11eb-9f2a-f06c67c4b890.png)
![Screenshot_16](https://user-images.githubusercontent.com/75657872/106348611-121a6d80-62fa-11eb-94b0-94991af40720.png)

15. Kemudian masukkan perintah ***chmod -R 775 /home/namauser/namadirektori***.

![Screenshot_17](https://user-images.githubusercontent.com/75657872/106348612-12b30400-62fa-11eb-8308-5cea5dbabf39.png)

16. Lakukan kembali transfer file dengan menggunakan user yang baru ditambahkan.

![Screenshot_18](https://user-images.githubusercontent.com/75657872/106348613-12b30400-62fa-11eb-97f2-ec6144a6049a.png) 
