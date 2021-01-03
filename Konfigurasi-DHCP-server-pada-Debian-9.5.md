**ASSALAMU'ALAIKUM WR.WB.**

Pada kesempatan kali ini saya akan memberikan tutorial mengkonfigurasikan dhcp server pada debian. Sebelum masuk ke topik pembahasan, alangkah lebih baik kita mengetahui apa itu dhcp server?
 **DHCP** (Dynamic Host Configuration Protocol) adalah protokol yang dipakai untuk memudahkan penyebaran alamat *IP* (internet protocol) secara otomatis ke perangkat lainnya. 

Langsung saja kita masuk ke topik pembahasan.


***

**Langkah - langkah**

1. Masuk kedalam debian anda.

2. Lalu buatlah repository lokal pada debian dengan memasukkan perintah ***nano /etc/apt/sources.list***. Kalian bisa mencari repositori lokal untuk debian di google, disini saya menggunakan repository *kebo.vlsm*.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_2.png)


3. Jika sudah membuat repository, lalu update repository-nya dengan memasukkan perintah ***apt-get update***.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_3.png)


4. Kemudian install paket untuk dhcp dengan memasukkan perintah ***apt-get install isc-dhcp-server-ldap***.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_4.png)


5. Setelah di install, masuk kedalam file *dhcpd.conf* untuk mengatur subnet dhcp sesuai dengan ip kalian. Masukkan perintah ***nano /etc/dhcp/dhcpd.conf***, lalu *uncomment* pada bagian tersebut dengan cara menghilangkan tanda pagar dan atur sesuai dengan ip yang kalian gunakan.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_5.png)


6. Masukkan perintah ***nano /etc/default/isc-dhcp-server***, Karena internal adapter saya berada pada adapter kedua jadi saya menambahkan **enp0s8** pada bagian interfacesv4.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_6.png)


7. Kemudian masukkan perintah  ***nano /etc/network/interfaces***, lalu tambahkan enp0s8 pada bagian bawah dan masukkan ip baru untuk enp0s8.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_7.png)


8. Jika sudah restart network dengan cara memasukkan perintah ***/etc/init.d/networking restart***.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_8.png)


9. Kemudian reboot debian dengan cara masukkan perintah ***systemctl reboot***.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_9.png)


10. Setelah selesai mereboot, cek IP dengan memasukkan perintah ***ip a***. 

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_10.png)


11. Masukkan perintah ***nano /etc/resolve.conf*** kemudian tambahkan nama domain yang kalian gunakan.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_11.png)


12. Jika sudah restart dhcp dengan memasukkan perintah ***systemctl restart isc-dhcp-server***.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_12.png)


13. Setelah itu cek pada dhcp client.

![](https://github.com/farisal04/dhcp/blob/main/Screenshot_13.png)


Demikian pembahasan kali ini, apabila ada kesalahan mohon dimaafkan.

**GOOD LUCK**