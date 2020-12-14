Bimillahirrahmanirrahim

Assalamu'alaikum Wr.Wb

Pada kesempatan kali ini saya akan menghitung sebuah soal subnetting dari guru saya. For Your Info : Subnetting adalah proses untuk memecahkan atau membagi sebuat network menjadi beberapa network yang lebih kecil, atau Subnetting merupakan sebuah teknik yang mengizinkan para administrator jaringan untuk memanfaatkan 32 bit IP address yang tersedia dengan lebih efisien.

Teknik subnetting membuat skala jaringan lebih luas dan tidak dibatas oleh kelas-kelas IP (IP Classes) A, B dan C yang sudah di atur. Dengan subnetting, maka kita bisa membuat network dengan batasan host yang lebih realistis kebutuhan Subnetting menyediakan cara yang lebih fleksibel untuk menentukan bagian mana dari sebuah 32 bit IP address yang mewakili network ID dan bagian mana yang mewakili host ID. Dengan kelas-kelas IP address standart, hanya 3 kemungkinan network ID yang tersedia : 8 bit untuk kelas A, 16 bit untuk kelas B dan 24 bit untuk kelas C.

Oke kalau begitu langsung saja kita ke soalnya.


1. 192.168.3.5/25

host seluruh = ( 32 - 25 = 7 ) 2^7 = 128 

network = 192.168.3.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 128 - 1 = 127

host min = 1

host max = 128 - 2 = 126

host aktif = 126

subnetmask  = 255.255.255.128 ( 11111111 11111111 11111111 10000000 )
                                  255      255      255      128


2. 192.168.5.2/26

host seluruh = ( 32 - 26 = 6 ) 2^6 = 64

network = 192.168.5.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 64 - 1 = 63

host min = 1

host max = 64 - 2 = 62

host aktif = 62

subnetmask  = 255.255.255.192 ( 11111111 11111111 11111111 11000000 )
                                  255      255      255      192


3. 192.168.50.2/27

host seluruh = ( 32 - 27 = 5 ) 2^5 = 32

network = 192.168.50.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 32 - 1 = 31

host min = 1

host max = 32 - 2 = 30

host aktif = 30

subnetmask  = 255.255.255.224 ( 11111111 11111111 11111111 11100000 )
                                  255      255      255      224


4. 192.168.4.1/25

host seluruh = ( 32 - 25 = 7 ) 2^7 = 128
 
network = 192.168.4.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 128 - 1 = 127

host min = 1

host max = 128 - 2 = 126

host aktif = 126

subnetmask  = 255.255.255.128 ( 11111111 11111111 11111111 10000000 )
                                  255      255      255      128
            
                   
5. 192.168.6.2/30

host seluruh = ( 32 - 30 = 2 ) 2^2 = 4

network = 192.168.6.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 4 - 1 = 3

host min = 1

host max = 4 - 2 = 2

host aktif = 2

subnetmask  = 255.255.255.252 ( 11111111 11111111 11111111 11111100 )
                                  255      255      255      252


6. 192.168.10.1/26

host seluruh = ( 32 - 26 = 6 ) 2^6 = 64

network = 192.168.10.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 64 - 1 = 63

host min = 1

host max = 64 - 2 = 62

host aktif = 62

subnetmask  = 255.255.255.192 ( 11111111 11111111 11111111 11000000 )
                                  255      255      255      192


7. 192.168.20.1/28

host seluruh = ( 32 - 28 = 4 ) 2^4 = 16

network = 192.168.20.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 16 - 1 = 15

host min = 1

host max = 16 - 2 = 14

host aktif = 14

subnetmask  = 255.255.255.240 ( 11111111 11111111 11111111 11110000 )
                                  255      255      255      240


8. 192.168.10.1/29

host seluruh = ( 32 - 29 = 3 ) 2^3 = 8

network = 192.168.10.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 8 - 1 = 7

host min = 1

host max = 8 - 2 = 6

host aktif = 6

subnetmask  = 255.255.255.248 ( 11111111 11111111 11111111 11111000 )
                                  255      255      255      248


9. 192.168.4.1/25

host seluruh = ( 32 - 25 = 7 ) 2^7 = 128
 
network = 192.168.4.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 128 - 1 = 127

host min = 1

host max = 128 - 2 = 126

host aktif = 126

subnetmask  = 255.255.255.128 ( 11111111 11111111 11111111 10000000 )
                                  255      255      255      128


10. 192.168.15.1/29

host seluruh = ( 32 - 29 = 3 ) 2^3 = 8

network = 192.168.15.0 ( jangan sama dengan ip range karena akan terjadi bentrok jika sama dengan ip range )

broadcast = 8 - 1 = 7

host min = 1

host max = 8 - 2 = 6

host aktif = 6

subnetmask  = 255.255.255.248 ( 11111111 11111111 11111111 11111000 )
                                  255      255      255      248
