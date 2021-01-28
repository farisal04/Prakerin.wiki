**BISMILLAHIRRAHMANIRRAHIM**

ASSALAMU'ALAIKUM WR.WB.

Pada kesempatan kali ini saya akan memberikan sebuah tutorial untuk mengkonfigurasikan DNS server pada Debian. Sebelum kita masuk ke topik pembahasan alangkah lebih baiknya jika kita mengetahui apa itu DNS server. *Domain Name Server* atau (DNS) adalah sebuah sistem yang menghubungkan *Uniform Resource Locator* (URL) dengan *Internet Protocol Address* (IP Address).

Normalnya, untuk mengakses internet, Anda perlu mengetikkan IP Address sebuah website. Cara ini cukup merepotkan. Sebab, ini artinya, Anda perlu punya daftar lengkap IP Address website yang dikunjungi dan memasukkannya secara manual. Kini, Anda tinggal mengingat nama domain dan memasukkannya dalam address bar. DNS kemudian akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami.

Langsung saja kita masuk ke topik pembahasan


***

1. Sebelum kita memulai konfigurasi DNS server, langkah pertama yang harus anda lakukan adalah mengganti adapter 1 menjadi Bridge dan pada adapter 2 diganti menjadi Internal Network.

2. Setelah itu masuk kedalam debian dan login menggunakan akun anda.

3. Update ropository anda dengan memasukkan perintah ***apt-get update***.

![Screenshot_1](https://user-images.githubusercontent.com/75657872/106151298-cc9d5980-61ae-11eb-8676-ecd74950dd5d.png)

4. Selanjutnya install paket DNS dengan memasukkan perintah ***apt-get install bind9***.

![Screenshot_2](https://user-images.githubusercontent.com/75657872/106151303-cd35f000-61ae-11eb-8358-f7917f2fdb8a.png)

5. Buat ip untuk adapter internal network *(enp0s8)* dengan memasukkan perintah ***ifconfig enp0s8 IP address/24***, lalu cek ip dengan memasukkan perintah ***ifconfig -a***.

![ifconfig](https://user-images.githubusercontent.com/75657872/106151319-cf984a00-61ae-11eb-99c5-d502410b504d.png)

6. Tambahkan ip yang kalian buat untuk adapter internal dengan memasukkan perintah ***nano /etc/network/interfaces***.

![network](https://user-images.githubusercontent.com/75657872/106151325-d030e080-61ae-11eb-8325-0fadeb020d50.png)

7. masuk ke folder bind dengan memasukkan perintah ***cd /etc/bind***. Kemudian cek isi folder dengan menggunakan perintah ***ls -lah***.

![Screenshot_3](https://user-images.githubusercontent.com/75657872/106151312-ce671d00-61ae-11eb-80b8-af354159361c.png)

8. Buat domain name dengan memasukkan perintah ***nano /etc/hostname***.

![Screenshot_4](https://user-images.githubusercontent.com/75657872/106151316-ceffb380-61ae-11eb-9085-2c3db36fa7b7.png)

9. Masuk ke host dengan memasukkan perintah ***nano /etc/hostname***. lalu tambahkan ip dan domain name kalian serta tambahkan www pada domain namenya

![Screenshot_5](https://user-images.githubusercontent.com/75657872/106156930-b5616a80-61b4-11eb-8d0b-ea74b7cd24c1.png)

10. Masukkan perintah ***nano named.conf.default-zones***. Lalu tambahkan ip dan domain name kalian seperti gambar dibawah.

![Screenshot_6](https://user-images.githubusercontent.com/75657872/106156934-b6929780-61b4-11eb-8720-280e148d70a2.png)

11. Copy file dengan memasukkan perintah ***cp db.127 db.192*** dan ***cp db.local db.domainname***.

![Screenshot_7](https://user-images.githubusercontent.com/75657872/106156939-b7c3c480-61b4-11eb-976e-73100f955d7d.png)

12. Masuk ke dalam file db.192 dan db.domainname dengan menggunakan perintah ***nano db.192*** dan ***nano db.domainname***.

![Screenshot_8](https://user-images.githubusercontent.com/75657872/106156911-b1cde380-61b4-11eb-8be0-9fe8b49136f1.png)

![Screenshot_9](https://user-images.githubusercontent.com/75657872/106156919-b397a700-61b4-11eb-830b-89a1bc88e9b8.png)

13. Masukkan perintah ***nano /etc/resolv.conf***. Lalu masukkan ip dan domain name kalian.

![Screenshot_10](https://user-images.githubusercontent.com/75657872/106156924-b4c8d400-61b4-11eb-805e-60fcab30f0e6.png)

14. Masukkan perintah ***nano named.conf.options***. Lalu uncomment pada bagian forwarders dan tambahkan ip gateway domain dns kalian. 

![Screenshot_11](https://user-images.githubusercontent.com/75657872/106161941-21929d00-61ba-11eb-8ae3-b4a7ca83dc03.png)

15. Restart dns dengan memasukkan parintah ***/etc/init.d/bind9 restart***.

![Screenshot_12](https://user-images.githubusercontent.com/75657872/106161926-1e97ac80-61ba-11eb-960f-eb976123e41e.png)

16. Cek status port dengan memasukkan perintah ***netstat -tulpen***.

![Screenshot_13](https://user-images.githubusercontent.com/75657872/106161933-1fc8d980-61ba-11eb-80e9-22d96e2b8456.png)

17. Lakukan pengujian pada ip dan domain name dns dengan memasukkan perintah ***nslookup domainname*** ***nslookup ip dns***.

![Screenshot_14](https://user-images.githubusercontent.com/75657872/106161935-20617000-61ba-11eb-9012-3af2dd9955d2.png)

![Screenshot_15](https://user-images.githubusercontent.com/75657872/106161938-20617000-61ba-11eb-8759-4241d027ce71.png)