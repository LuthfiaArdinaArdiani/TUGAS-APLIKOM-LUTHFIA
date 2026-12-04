# Pendahuluan dan Pengenalan Cara Kerja EMT
Selamat datang! Ini adalah pengantar pertama ke Euler Math Toolbox
(disingkat EMT atau Euler). EMT adalah sistem terintegrasi yang
merupakan perpaduan kernel numerik Euler dan program komputer aljabar
Maxima.


* 
Bagian numerik, GUI, dan komunikasi dengan Maxima telah dikembangkan
* oleh R. Grothmann, seorang profesor matematika di Universitas
* Eichstätt, Jerman. Banyak algoritma numerik dan pustaka software open
* source yang digunakan di dalamnya.


* 
Maxima adalah program open source yang matang dan sangat kaya untuk
* perhitungan simbolik dan aritmatika tak terbatas. Software ini
* dikelola oleh sekelompok pengembang di internet.


* 
Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat
* digunakan di Euler untuk memungkinkan perhitungan yang lebih cepat
* maupun tampilan atau grafik yang lebih baik.


Yang sedang Anda baca (jika dibaca di EMT) ini adalah berkas notebook
di EMT. Notebook aslinya bawaan EMT (dalam bahasa Inggris) dapat
dibuka melalui menu File, kemudian pilih "Open Tutorias and Example",
lalu pilih file "00 First Steps.en". Perhatikan, file notebook EMT
memiliki ekstensi ".en". Melalui notebook ini Anda akan belajar
menggunakan software Euler untuk menyelesaikan berbagai masalah
matematika.


Panduan ini ditulis dengan Euler dalam bentuk notebook Euler, yang
berisi teks (deskriptif), baris-baris perintah, tampilan hasil
perintah (numerik, ekspresi matematika, atau gambar/plot), dan gambar
yang disisipkan dari file gambar.


Untuk menambah jendela EMT, Anda dapat menekan [F11]. EMT akan
menampilkan jendela grafik di layar desktop Anda. Tekan [F11] lagi
untuk kembali ke tata letak favorit Anda. Tata letak disimpan untuk
sesi berikutnya.


Anda juga dapat menggunakan [Ctrl]+[G] untuk menyembunyikan jendela
grafik. Selanjutnya Anda dapat beralih antara grafik dan teks dengan
tombol [TAB].


Seperti yang Anda baca, notebook ini berisi tulisan (teks) berwarna
hijau, yang dapat Anda edit dengan mengklik kanan teks atau tekan menu
Edit -&gt; Edit Comment atau tekan [F5], dan juga baris perintah EMT yang
ditandai dengan "&gt;" dan berwarna merah. Anda dapat menyisipkan baris
perintah baru dengan cara menekan tiga tombol bersamaan:
[Shift]+[Ctrl]+[Enter].


## Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan
sintaks sebagai berikut.


   - * Judul  
   - ** Sub-Judul  
   - latex: F (x) = \int_a^x f (t) \, dt  
   - mathjax: \frac{x^2-1}{x-1} = x + 1  
   - maxima: 'integrate(x^3,x) = integrate(x^3,x) + C  
   - http://www.euler-math-toolbox.de  
   - See: http://www.google.de | Google  
   - image: hati.png  
   - ---  

Hasil sintaks-sintaks di atas (tanpa diawali tanda strip) adalah
sebagai berikut.


# Judul

## Sub-Judul

$$F(x) = \int_a^x f(t) \, dt$$$$\frac{x^2-1}{x-1} = x + 1$$
$$\int {x^3}{\;dx}=C+\frac{x^4}{4}$$  <a href="http://www.euler-math-toolbox.de">http://www.euler-math-toolbox.de</a>  

  <a href="http://www.google.de">Google</a>  

![images/TugasAplikom2Luthfia25030630093-004.png](images/TugasAplikom2Luthfia25030630093-004.png)

---

Gambar diambil dari folder images di tempat file notebook berada dan
tidak dapat dibaca dari Web. Untuk "See:", tautan (URL)web lokal dapat
digunakan.


Paragraf terdiri atas satu baris panjang di editor. Pergantian baris
akan memulai baris baru. Paragraf harus dipisahkan dengan baris
kosong.


\>// baris perintah diawali dengan \>, komentar (keterangan) diawali dengan //


# Baris Perintah

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang
sangat canggih.


EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau
lebih perintah dalam satu baris perintah. Setiap perintah harus
diakhiri dengan koma atau titik koma.


* 
Titik koma menyembunyikan output (hasil) dari perintah.

* 
Sebuah koma mencetak hasilnya.

* 
Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh
* tidak ditulis).


Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai
1,25. Output dari definisi ini adalah nilai variabel. Tetapi karena
tanda titik koma, nilai ini tidak ditampilkan. Pada kedua perintah di
belakangnya, hasil kedua perhitungan tersebut ditampilkan.


\>r=1.25; pi\*r^2, 2\*pi\*r


    4.90873852123
    7.85398163397

## Latihan untuk Anda

* 
Sisipkan beberapa baris perintah baru

* 
Tulis perintah-perintah baru untuk melakukan suatu perhitungan yang
* Anda inginkan, boleh menggunakan variabel, boleh tanpa variabel.
* ---


Contoh 1: Menghitung volume dan luas permukaan bola dengan jari-jari
r.


\>r = 7; // jari-jari bola dalam cm

\>V = (4/3)\*pi\*r^3  // volume bola


    1436.75504024

\>L = 4\*pi\*r^2      // luas permukaan bola


    615.752160104

Contoh 2: Menghitung luas dan keliling persegi panjang.


\>panjang = 12; lebar = 8;

\>luas = panjang \* lebar,  keliling = 2\*(panjang+lebar)


    96
    40

Contoh 3: Menghitung nilai ekspresi matematika tanpa variabel.


\>2^8 - 3^4 + 5^2


    200

\>(1 + 1/100)^100  // pendekatan nilai e


    2.70481382942

\>log(1000) / log(10)  // log basis 10 dari 1000


    3

Contoh 4: Menghitung konversi suhu Celsius ke Fahrenheit dan Kelvin.


\>C = 37; // suhu tubuh normal dalam Celsius

\>F = C \* 9/5 + 32,  K = C + 273.15


    98.6
    310.15

Contoh 5: Menghitung deret aritmatika dan geometri.


\>n = 10; a = 1; d = 3; // deret aritmatika: 1,4,7,...  
\>   Sn = n/2 \* (2\*a + (n-1)\*d)  // jumlah n suku pertama deret aritmatika


    145

\>a1 = 2; rasio = 3; // deret geometri: 2,6,18,...  
\>   Sg = a1 \* (rasio^n - 1) / (rasio - 1)  // jumlah n suku pertama deret geometri


    59048

Beberapa catatan yang harus Anda perhatikan tentang penulisan sintaks
perintah EMT.


* 
Pastikan untuk menggunakan titik desimal, bukan koma desimal untuk
* bilangan!

* 
Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).

* 
Seperti biasa, * dan / bersifat lebih kuat daripada + atau -.

* 
^ mengikat lebih kuat dari *, sehingga pi * r ^ 2 merupakan rumus
* luas lingkaran.

* 
Jika perlu, Anda harus menambahkan tanda kurung, seperti pada 2 ^ (2
* ^ 3).


Perintah r = 1.25 adalah menyimpan nilai ke variabel di EMT. Anda juga
dapat menulis r: = 1.25 jika mau. Anda dapat menggunakan spasi sesuka
Anda.


Anda juga dapat mengakhiri baris perintah dengan komentar yang diawali
dengan dua garis miring (//).


\>r := 1.25 // Komentar: Menggunakan  := sebagai ganti =


    1.25

Argumen atau input untuk fungsi ditulis di dalam tanda kurung.


\>sin(45°), cos(pi), log(sqrt(E))


    0.707106781187
    -1
    0.5

Seperti yang Anda lihat, fungsi trigonometri bekerja dengan radian,
dan derajat dapat diubah dengan °. Jika keyboard Anda tidak memiliki
karakter derajat tekan [F7], atau gunakan fungsi deg() untuk
mengonversi.


EMT menyediakan banyak sekali fungsi dan operator matematika.Hampir
semua fungsi matematika sudah tersedia di EMT. Anda dapat melihat
daftar lengkap fungsi-fungsi matematika di EMT pada berkas Referensi
(klik menu Help -&gt; Reference)


Untuk membuat rangkaian komputasi lebih mudah, Anda dapat merujuk ke
hasil sebelumnya dengan "%". Cara ini sebaiknya hanya digunakan untuk
merujuk hasil perhitungan dalam baris perintah yang sama.


\>(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0


    1.61803398875
    2

## Latihan untuk Anda

* 
Buka berkas Reference dan baca fungsi-fungsi matematika yang
* tersedia di EMT.

* 
Sisipkan beberapa baris perintah baru.

* 
Lakukan contoh-contoh perhitungan menggunakan fungsi-fungsi
* matematika di EMT.
* ---


*** Fungsi Trigonometri


\>sin(pi/6), cos(pi/3), tan(pi/4)  // sin 30°, cos 60°, tan 45°


    0.5
    0.5
    1

\>sin(30°), cos(60°), tan(45°)     // menggunakan derajat langsung


    0.5
    0.5
    1

\>arcsin(0.5), arccos(0.5), arctan(1)  // fungsi trigonometri invers


    0.523598775598
    1.0471975512
    0.785398163397

*** Fungsi Eksponensial dan Logaritma


\>exp(1)       // nilai e


    2.71828182846

\>exp(2)       // e^2


    7.38905609893

\>log(E)       // ln(e) = 1


    1

\>log(exp(5))  // ln(e^5) = 5


    5

\>log(100)/log(10)   // log basis 10 dari 100


    2

\>log(8)/log(2)      // log basis 2 dari 8


    3

*** Fungsi Pembulatan dan Nilai Mutlak


\>abs(-7.5), sign(-3), sign(5)


    7.5
    -1
    1

\>floor(3.7), ceil(3.2), round(3.5)


    3
    4
    4

\>mod(17, 5)   // sisa pembagian 17 mod 5


    2

*** Fungsi Faktorial dan Kombinatorial


\>10!          // 10 faktorial


    3628800

\>10! / (3! \* 7!)   // C(10,3) = kombinasi 10 ambil 3


    120

\>8! / (2! \* 6!)    // C(8,2) = 28


    28

*** Fungsi pada Vektor dan Matriks


\>v = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3]


    [3,  1,  4,  1,  5,  9,  2,  6,  5,  3]

\>sum(v), mean(v), max(v), min(v)


    39
    3.9
    9
    1

\>cumsum(v)   // jumlah kumulatif


    [3,  4,  8,  9,  14,  23,  25,  31,  36,  39]

*** Fungsi Bilangan Prima dan Teori Bilangan


\>isprime(97)  // apakah 97 bilangan prima?


    1

\>gcd(48, 36)  // FPB dari 48 dan 36


    12

\>lcm(12, 18)  // KPK dari 12 dan 18


    36

# Satuan

EMT dapat mengubah unit satuan menjadi sistem standar internasional
(SI). Tambahkan satuan di belakang angka untuk konversi sederhana.


\>1miles  // 1 mil = 1609,344 m


    1609.344

Beberapa satuan yang sudah dikenal di dalam EMT adalah sebagai
berikut. Semua unit diakhiri dengan tanda dolar ($), namun boleh tidak
perlu ditulis dengan mengaktifkan easyunits.


kilometer$:=1000;


km$:=kilometer$;


cm$:=0.01;


mm$:=0.001;


minute$:=60;


min$:=minute$;


minutes$:=minute$;


hour$:=60*minute$;


h$:=hour$;


hours$:=hour$;


day$:=24*hour$;


days$:=day$;


d$:=day$;


year$:=365.2425*day$;


years$:=year$;


y$:=year$;


inch$:=0.0254;


in$:=inch$;


feet$:=12*inch$;


foot$:=feet$;


ft$:=feet$;


yard$:=3*feet$;


yards$:=yard$;


yd$:=yard$;


mile$:=1760*yard$;


miles$:=mile$;


kg$:=1;


sec$:=1;


ha$:=10000;


Ar$:=100;


Tagwerk$:=3408;


Acre$:=4046.8564224;


pt$:=0.376mm;


Untuk konversi ke dan antar unit, EMT menggunakan operator khusus,
yakni -&gt;.


\>4km -\> miles, 4inch -\> " mm"


    2.48548476895
    101.6 mm

# Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT adalah standar IEEE,
sekitar 16 digit desimal. Aslinya, EMT tidak mencetak semua digit
suatu bilangan. Ini untuk menghemat tempat dan agar terlihat lebih
baik. Untuk mengatrtamilan satu bilangan, operator berikut dapat
digunakan.


\>pi


    3.14159265359

\>longest pi


          3.141592653589793 

\>long pi


    3.14159265359

\>short pi


    3.1416

\>shortest pi


       3.1 

\>fraction pi


    312689/99532

\>short 1200\*1.03^10, long E, longest pi


    1612.7
    2.71828182846
          3.141592653589793 

Format aslinya untuk menampilkan nilai menggunakan sekitar 10 digit.
Format tampilan nilai dapat diatur secara global atau hanya untuk satu
nilai.


Anda dapat mengganti format tampilan bilangan untuk semua perintah
selanjutnya. Untuk mengembalikan ke format aslinya dapat digunakan
perintah "defformat" atau "reset".


\>longestformat; pi, defformat; pi


    3.141592653589793
    3.14159265359

Kernel numerik EMT bekerja dengan bilangan titik mengambang (floating
point) dalam presisi ganda IEEE (berbeda dengan bagian simbolik EMT).
Hasil numerik dapat ditampilkan dalam bentuk pecahan.


\>1/7+1/4, fraction %


    0.392857142857
    11/28

# Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung
dengan "..." di setiap akhir baris, kecuali baris terakhir. Untuk
menghasilkan tanda pindah baris tersebut, gunakan tombol
[Ctrl]+[Enter]. Ini akan menyambung perintah ke baris berikutnya dan
menambahkan "..." di akhir baris sebelumnya. Untuk menggabungkan suatu
baris ke baris sebelumnya, gunakan [Ctrl]+[Backspace].


Contoh perintah multi-baris berikut dapat dijalankan setiap kali
kursor berada di salah satu barisnya. Ini juga menunjukkan bahwa ...
harus berada di akhir suatu baris meskipun baris tersebut memuat
komentar.


\>a=4; b=15; c=2; // menyelesaikan a\*x^2+b\*x+c=0 secara manual ...  
\>   D=sqrt(b^2/(a^2\*4)-c/a); ...  
\>   -b/(2\*a) + D, ...  
\>   -b/(2\*a) - D


    -0.138444501319
    -3.61155549868

# Menampilkan Daftar Variabe

Untuk menampilkan semua variabel yang sudah pernah Anda definisikan
sebelumnya (dan dapat dilihat kembali nilainya), gunakan perintah
"listvar".


\>listvar


    keliling            40
    r                   1.25
    V                   1436.75504024173
    L                   615.752160103599
    panjang             12
    lebar               8
    luas                96
    C                   37
    F                   98.6
    K                   310.15
    n                   10
    a                   4
    d                   3
    Sn                  145
    a1                  2
    rasio               3
    Sg                  59048
    v                   Type: Real Matrix (1x10)
    b                   15
    c                   2
    D                   1.73655549868123

Perintah listvar hanya menampilkan variabel buatan pengguna.
Dimungkinkan untuk menampilkan variabel lain, dengan menambahkan
string  termuat di dalam nama variabel yang diinginkan.


Perlu Anda perhatikan, bahwa EMT membedakan huruf besar dan huruf
kecil. Jadi variabel "d" berbeda dengan variabel "D".


Contoh berikut ini menampilkan semua unit yang diakhiri dengan "m"
dengan mencari semua variabel yang berisi "m$".


\>listvar m$


    km$                 1000
    cm$                 0.01
    mm$                 0.001
    nm$                 1853.24496
    gram$               0.001
    m$                  1
    hquantum$           6.62606957e-34
    atm$                101325

Untuk menghapus variabel tanpa harus memulai ulang EMT gunakan
perintah "remvalue".


\>remvalue a,b,c,D

\>D


    Variable D not found!
    Error in:
    D ...
     ^

# Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di EMT, buka
jendela panduan dengan menekan [F1] dan cari fungsinya. Anda juga dapat
mengklik dua kali pada fungsi yang tertulis di baris perintah atau di teks
untuk membuka jendela panduan.


Coba klik dua kali pada perintah "intrandom" berikut ini!


\>intrandom(10,6)


    [4,  2,  6,  2,  4,  2,  3,  2,  2,  6]

Di jendela panduan, Anda dapat mengklik kata apa saja untuk menemukan
referensi atau fungsi.


Misalnya, coba klik kata "random" di jendela panduan. Kata tersebut
boleh ada dalam teks atau di bagian "See:" pada panduan. Anda akan
menemukan penjelasan fungsi "random", untuk menghasilkan bilangan acak
berdistribusi uniform antara 0,0 dan 1,0. Dari panduan untuk "random"
Anda dapat menampilkan panduan untuk fungsi "normal", dll.


\>random(10)


    [0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
    0.193585,  0.463387,  0.095153,  0.595017]

\>normal(10)


    [-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,
    -0.733427,  -0.526167,  1.10018,  0.108453]

# Matriks dan Vektor

EMT merupakan suatu aplikasi matematika yang mengerti "bahasa
matriks". Artinya, EMT menggunakan vektor dan matriks untuk
perhitungan-perhitungan tingkat lanjut. Suatu vektor atau matriks
dapat didefinisikan dengan tanda kurung siku. Elemen-elemennya
dituliskan di dalam tanda kurung siku, antar elemen dalam satu baris
dipisahkan oleh koma(,), antar baris dipisahkan oleh titik koma (;).


Vektor dan matriks dapat diberi nama seperti variabel biasa.


\>v=[4,5,6,3,2,1]


    [4,  5,  6,  3,  2,  1]

\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Karena EMT mengerti bahasa matriks, EMT memiliki kemampuan yang sangat
canggih untuk melakukan perhitungan matematis untuk masalah-masalah
aljabar linier, statistika, dan optimisasi.


Vektor juga dapat didefinisikan dengan menggunakan rentang nilai
dengan interval tertentu menggunakan tanda titik dua (:),seperti
contoh berikut ini.


\>c=1:5


    [1,  2,  3,  4,  5]

\>w=0:0.1:1


    [0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]

\>mean(w^2)


    0.35

# Bilangan Kompleks

EMT juga dapat menggunakan bilangan kompleks. Tersedia banyak fungsi
untuk bilangan kompleks di EMT. Bilangan imaginer


$$i = \sqrt{-1}$$dituliskan dengan huruf I (huruf besar I), namun akan ditampilkan
dengan huruf i (i kecil).


  re(x) : bagian riil pada bilangan kompleks x.  
  im(x) : bagian imaginer pada bilangan kompleks x.  
  complex(x) : mengubah bilangan riil x menjadi bilangan kompleks.  
  conj(x) : Konjugat untuk bilangan bilangan komplkes x.  
  arg(x) : argumen (sudut dalam radian) bilangan kompleks x.  
  real(x) : mengubah x menjadi bilangan riil.  

Apabila bagian imaginer x terlalu besar, hasilnya akan menampilkan
pesan kesalahan.


  &gt;sqrt(-1) // Error!  
  &gt;sqrt(complex(-1))  

\>z=2+3\*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))


    2+3i
    2
    3
    2-3i
    0.982793723247
    56.309932474
    56.309932474

\>deg(arg(I)) // 90°


    90

\>sqrt(-1)


    Floating point error!
    Error in sqrt
    Error in:
    sqrt(-1) ...
            ^

\>sqrt(complex(-1))


    0+1i

EMT selalu menganggap semua hasil perhitungan berupa bilangan riil dan
tidak akan secara otomatis mengubah ke bilangan kompleks.


Jadi akar kuadrat -1 akan menghasilkan kesalahan, tetapi akar kuadrat
kompleks didefinisikan untuk bidang koordinat dengan cara seperti
biasa. Untuk mengubah bilangan riil menjadi kompleks, Anda dapat
menambahkan 0i atau menggunakan fungsi "complex".


\>complex(-1), sqrt(%)


    -1+0i 
    0+1i

# Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolis (eksak) dengan
bantuan software Maxima. Software Maxima otomatis sudah terpasang di
komputer Anda ketika Anda memasang EMT. Meskipun demikian, Anda dapat
juga memasang software Maxima tersendiri (yang terpisah dengan
instalasi Maxima di EMT).


Pengguna Maxima yang sudah mahir harus memperhatikan bahwa terdapat
sedikit perbedaan dalam sintaks antara sintaks asli Maxima dan sintaks
ekspresi simbolik di EMT.


Untuk melakukan perhitungan matematika simbolis di EMT, awali perintah
Maxima dengan tanda "&amp;". Setiap ekspresi yang dimulai dengan "&amp;"
adalah ekspresi simbolis dan dikerjakan oleh Maxima.


\>&(a+b)^2


    
                                          2
                                   (b + a)
    

\>&expand((a+b)^2), &factor(x^2+5\*x+6)


    
                                2            2
                               b  + 2 a b + a
    
    
                               (x + 2) (x + 3)
    

\>&solve(a\*x^2+b\*x+c,x) // rumus abc


    
                         2                         2
                 - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
            [x = ----------------------, x = --------------------]
                          2 a                        2 a
    

\>&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan


    
                                    2    2
                                   a  - b
                                   -------
                                    b + a
    
    
                                    a - b
    

\>10! // nilai faktorial (modus EMT)


    3628800

\>&10! //nilai faktorial (simbolik dengan Maxima)


    
                                   3628800
    

Untuk menggunakan perintah Maxima secara langsung (seperti perintah
pada layar Maxima) awali perintahnya dengan tanda "::" pada baris
perintah EMT. Sintaks Maxima disesuaikan dengan sintaks EMT (disebut
"modus kompatibilitas").


\>factor(1000) // mencari semua faktor 1000 (EMT)


    [2,  2,  2,  5,  5,  5]

\>:: factor(1000) // faktorisasi prima 1000 (dengan Maxima) 


    
                                     3  3
                                    2  5
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda sudah mahir menggunakan Maxima, Anda dapat menggunakan
sintaks asli perintah Maxima dengan menggunakan tanda ":::" untuk
mengawali setiap perintah Maxima di EMT. Perhatikan, harus ada spasi
antara ":::" dan perintahnya.


\>::: binomial(5,2); // nilai C(5,2)


    
                                      10
    

\>::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)


    
                          (m - 3) (m - 2) (m - 1) m
                          -------------------------
                                     24
    

\>::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x) cos(y)-sin(x)sin(y) 


    
                        cos(x) cos(y) - sin(x) sin(y)
    

\>::: trigexpand(sin(x+y));


    
                        cos(x) sin(y) + sin(x) cos(y)
    

\>::: trigsimp(((1-sin(x)^2)\*cos(x))/cos(x)^2+tan(x)\*sec(x)^2) //menyederhanakan fungsi trigonometri


    
                                           4
                               sin(x) + cos (x)
                               ----------------
                                      3
                                   cos (x)
    

Untuk menyimpan ekspresi simbolik ke dalam suatu variabel digunakan
tanda "&amp;=".


\>p1 &= (x^3+1)/(x+1)


    
                                     3
                                    x  + 1
                                    ------
                                    x + 1
    

\>&ratsimp(p1)


    
                                   2
                                  x  - x + 1
    

Untuk mensubstitusikan suatu nilai ke dalam variabel dapat digunakan
perintah "with".


\>&p1 with x=3 // (3^3+1)/(3+1)


    
                                      7
    

\>&p1 with x=a+b, &ratsimp(%) //substitusi dengan variabel baru


    
                                        3
                                 (b + a)  + 1
                                 ------------
                                  b + a + 1
    
    
                         2                  2
                        b  + (2 a - 1) b + a  - a + 1
    

\>&diff(p1,x) //turunan p1 terhadap x


    
                                  2      3
                               3 x      x  + 1
                               ----- - --------
                               x + 1          2
                                       (x + 1)
    

\>&integrate(p1,x) // integral p1 terhadap x


    
                                 3      2
                              2 x  - 3 x  + 6 x
                              -----------------
                                      6
    

# Tampilan Matematika Simbolik dengan LaTeX

Anda dapat menampilkan hasil perhitunagn simbolik secara lebih bagus
menggunakan LaTeX. Untuk melakukan hal ini, tambahkan tanda dolar ($)
di depan tanda &amp; pada setiap perintah Maxima.


Perhatikan, hal ini hanya dapat menghasilkan tampilan yang diinginkan
apabila komputer Anda sudah terpasang software LaTeX.


\>$&(a+b)^2


$$\left(b+a\right)^2$$\>$&expand((a+b)^2), $&factor(x^2+5\*x+6)


$$b^2+2\,a\,b+a^2$$$$\left(x+2\right)\,\left(x+3\right)$$\>$&solve(a\*x^2+b\*x+c,x) // rumus abc


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&(a^2-b^2)/(a+b), $&ratsimp(%)


$$\frac{a^2-b^2}{b+a}$$$$a-b$$# Selamat Belajar dan Berlatih!

Baik, itulah sekilas pengantar penggunaan software EMT. Masih banyak
kemampuan EMT yang akan Anda pelajari dan praktikkan.


Sebagai latihan untuk memperlancar penggunaan perintah-perintah EMT
yang sudah dijelaskan di atas, silakan Anda lakukan hal-hal sebagai
berikut.


* 
Carilah soal-soal matematika dari buku-buku Matematika.

* 
Tambahkan beberapa baris perintah EMT pada notebook ini.

* 
Selesaikan soal-soal matematika tersebut dengan menggunakan EMT.
* Pilih soal-soal yang sesuai dengan perintah-perintah yang sudah
* dijelaskan dan dicontohkan di atas.


## Soal 1: Aritmatika dan Aljabar Dasar

Hitung nilai dari ekspresi-ekspresi berikut:


(a)


$$\frac{3^4-2^5}{7+3}$$(b)


$$\sqrt{144}+\sqrt[3]{27}-2^5$$(c)


$$\left|(-5)^3+10^2\right|$$\>// (a) (3^4 - 2^5) / (7 + 3)

\>(3^4 - 2^5) / (7 + 3)


    4.9

\>// (b) sqrt(144) + 27^(1/3) - 2^5

\>sqrt(144) + 27^(1/3) - 2^5


    -17

\>// (c) |(-5)^3 + 10^2|

\>abs((-5)^3 + 10^2)


    25

## Soal 2: Persamaan Kuadrat

Selesaikan persamaan kuadrat berikut menggunakan rumus ABC.


$$2x^2-5x-3=0$$Diketahui:


$$a=2,\quad b=-5,\quad c=-3$$\>a=2; b=-5; c=-3;

\>D = b^2 - 4\*a\*c  // diskriminan


    49

\>x1 = (-b + sqrt(D)) / (2\*a),  x2 = (-b - sqrt(D)) / (2\*a)


    3
    -0.5

\>// Verifikasi: substitusi x1 dan x2 ke persamaan

\>a\*x1^2 + b\*x1 + c,  a\*x2^2 + b\*x2 + c


    0
    0

## Soal 3: Fungsi Trigonometri

Diketahui segitiga siku-siku dengan sisi tegak 3 cm dan 4 cm. Hitung
panjang hipotenusa, semua sudut, dan luas segitiga.


\>sa = 3; sb = 4;

\>hipotenusa = sqrt(sa^2 + sb^2)


    5

\>sudutA = deg(arctan(sa / sb))  // sudut A dalam derajat


    36.8698976458

\>sudutB = deg(arctan(sb / sa))  // sudut B dalam derajat


    53.1301023542

\>sudutC = 90  // sudut siku-siku


    90

\>luassegitiga = 0.5 \* sa \* sb


    6

## Soal 4: Barisan dan Deret

(a) Deret aritmatika: suku ke-1 = 5, beda = 3. Hitung suku ke-20 dan
jumlah     20 suku pertama. (b) Deret geometri: suku ke-1 = 2, rasio =
3. Hitung suku ke-8 dan jumlah     8 suku pertama.


\>// (a) Deret Aritmatika

\>aa = 5; bed = 3; nn = 20;

\>Un = aa + (nn-1)\*bed  // suku ke-20


    62

\>Sn = nn/2 \* (2\*aa + (nn-1)\*bed)  // jumlah 20 suku pertama


    670

\>// (b) Deret Geometri

\>bb = 2; rasio = 3; mm = 8;

\>Um = bb \* rasio^(mm-1)  // suku ke-8


    4374

\>Sm = bb \* (rasio^mm - 1) / (rasio - 1)  // jumlah 8 suku pertama


    6560

## Soal 5: Matriks - Operasi dan Sistem Persamaan Linear

Diketahui matriks:


$$A=\begin{pmatrix}2&1\\5&3\end{pmatrix}$$$$B=\begin{pmatrix}1&2\\3&4\end{pmatrix}$$Hitung:


$$A+B$$$$AB$$$$\det(A)$$$$A^{-1}$$Selesaikan juga sistem persamaan linear berikut:


$$\begin{cases}2x+y=7\\5x+3y=18\end{cases}$$\>A = [2,1; 5,3]; B = [1,2; 3,4];

\>"A + B ="


    A + B =

\>A + B


                3             3 
                8             7 

\>"A x B ="


    A x B =

\>A . B


                5             8 
               14            22 

\>"det(A) ="


    det(A) =

\>A[1,1]\*A[2,2] - A[1,2]\*A[2,1]


    1

\>"Invers A ="


    Invers A =

\>inv(A)


                3            -1 
               -5             2 

\>"Solusi SPL 2x+y=7, 5x+3y=18:"


    Solusi SPL 2x+y=7, 5x+3y=18:

\>koef = [2,1; 5,3]; ruas = [7; 18];

\>sol = koef \\ ruas


                3 
                1 

\>printf("x = %.4f", sol[1])


    x = 3.0000

\>printf("y = %.4f", sol[2])


    y = 1.0000

## Soal 6: Bilangan Kompleks

Diketahui:


$$z_1=3+4i$$
$$z_2=1-2i$$
Hitung:


$$z_1+z_2$$
$$z_1\cdot z_2$$
$$|z_1|$$
$$\arg(z_1) \text{ dalam derajat}$$
$$\overline{z_1}$$
\>z1 = 3+4\*I; z2 = 1-2\*I;

\>"z1 + z2 ="


    z1 + z2 =

\>z1 + z2


    4+2i

\>"z1 x z2 ="


    z1 x z2 =

\>z1 \* z2


    11-2i

\>"|z1| (modulus) ="


    |z1| (modulus) =

\>sqrt(re(z1)^2 + im(z1)^2)


    5

\>"arg(z1) dalam derajat ="


    arg(z1) dalam derajat =

\>deg(arg(z1))


    53.1301023542

\>"Konjugat z1 ="


    Konjugat z1 =

\>conj(z1)


    3-4i

## Soal 7: Matematika Simbolik dengan Maxima

Selesaikan soal-soal berikut secara simbolik menggunakan Maxima.


(a) Sederhanakan:


$$\frac{x^3-8}{x-2}$$(b) Turunkan:


$$f(x)=x^3\sin(x)$$(c) Integralkan:


$$\int x^2\cos(x)\,dx$$(d) Selesaikan persamaan diferensial:


$$\frac{dy}{dx}=2y$$(e) Kembangkan menggunakan identitas penjumlahan sudut:


$$\sin(a+b)$$(f) Sederhanakan menggunakan identitas trigonometri:


$$\sin^2(x)+\cos^2(x)$$\>// (a) Sederhanakan (x^3-8)/(x-2)

\>$&ratsimp((x^3-8)/(x-2))


$$x^2+2\,x+4$$\>// (b) Turunan x^3\*sin(x)

\>$&diff(x^3\*sin(x), x)


$$3\,x^2\,\sin x+x^3\,\cos x$$\>// (c) Integral x^2\*cos(x)

\>$&integrate(x^2\*cos(x), x)


$$\left(x^2-2\right)\,\sin x+2\,x\,\cos x$$\>// (d)Selesaikan PD dy/dx = 2y

\>$&ode2('diff(y,x)=2\*y, y, x)


$$y={\it \%c}\,e^{2\,x}$$\>// (e) Kembangkan menggunakan identitas trigonometri sin(a+b)

\>::: trigexpand(sin(a+b));


    
                        cos(a) sin(b) + sin(a) cos(b)
    

\>// (f) Sederhanakan menggunakan identitas trigonometri sin^2(x) + cos^2(x)

\>&trigsimp(sin(x)^2+cos(x)^2)


    
                                      1
    

