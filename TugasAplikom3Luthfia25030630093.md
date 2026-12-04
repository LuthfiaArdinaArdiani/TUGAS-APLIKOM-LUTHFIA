# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan
berbagai perhitungan terkait dengan materi atau topik dalam Aljabar.
Kegiatan yang harus Anda lakukan adalah sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara
* meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris
* perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal
* Aljabar dari file PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format
* LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik
* dengan format LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


$$6x^{-3}y^5\times -7x^2y^{-9}$$\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


$$(6x^{-3}+y^5)(-7x^2-y^{-9})$$\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+
 \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3
 \,y^9}-\frac{42}{x}$$## Baris Perintah

Baris perintah di Euler terdiri dari satu atau beberapa perintah Euler
yang diakhiri dengan titik koma ";" atau koma ",". Titik koma mencegah
pencetakan hasil. Koma setelah perintah terakhir dapat dihilangkan.


Baris perintah berikut hanya mencetak hasil ekspresi, bukan penugasan
variabel atau perintah format.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah
berikut mencetak dua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dieksekusi sesuai urutan pengguna menekan Enter. Jadi
Anda mendapat nilai baru setiap kali mengeksekusi baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "..." keduanya akan selalu
dieksekusi secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga merupakan cara yang baik untuk membentangkan perintah panjang
ke dua baris atau lebih. Anda dapat menekan Ctrl+Return untuk membagi
baris menjadi dua pada posisi kursor saat ini, atau Ctrl+Back untuk
menggabungkan baris.


Untuk melipat semua multi-baris tekan Ctrl+L. Baris-baris berikutnya
hanya akan terlihat jika salah satunya memiliki fokus. Untuk melipat
satu multi-baris, mulailah baris pertama dengan "%+ ".


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


Baris yang dimulai dengan %% akan sepenuhnya tidak terlihat.


    81

Euler mendukung perulangan dalam baris perintah, selama semuanya muat
dalam satu baris tunggal atau multi-baris. Dalam program, pembatasan
ini tentu saja tidak berlaku. Untuk informasi lebih lanjut, silakan
baca pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Penggunaan multi-baris diperbolehkan. Pastikan baris diakhiri dengan "
...".


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisional juga bekerja dengan cara yang sama.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat Anda mengeksekusi perintah, kursor dapat berada di posisi mana
saja dalam baris perintah. Anda dapat kembali ke perintah sebelumnya
atau melompat ke perintah berikutnya dengan tombol panah. Atau Anda
dapat mengklik bagian komentar di atas perintah untuk pergi ke
perintah tersebut.


Saat Anda menggerakkan kursor di sepanjang baris, pasangan kurung buka
dan tutup akan disorot. Juga, perhatikan baris status. Setelah kurung
buka fungsi sqrt(), baris status akan menampilkan teks bantuan untuk
fungsi tersebut. Eksekusi perintah dengan tombol Enter. dengan tombol
Enter.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan perintah terbaru, buka jendela bantuan dengan
F1. Di sana, Anda dapat memasukkan teks untuk dicari. Pada baris
kosong, bantuan untuk jendela bantuan akan ditampilkan. Anda dapat
menekan Escape untuk menghapus baris, atau untuk menutup jendela
bantuan.


Anda dapat mengklik dua kali pada perintah mana saja untuk membuka
bantuan perintah tersebut. Coba klik dua kali perintah exp di bawah
ini pada baris perintah.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel di Euler. Gunakan Ctrl-C dan
Ctrl-V untuk ini. Untuk menandai teks, seret mouse atau gunakan tombol
Shift bersama tombol kursor mana saja. Selain itu, Anda dapat menyalin
tanda kurung yang disorot.


## Sintaks Dasar

Euler mengenal fungsi-fungsi matematika umum. Seperti yang terlihat di
atas, fungsi trigonometri bekerja dalam radian atau derajat. Untuk
mengonversi ke derajat, tambahkan simbol derajat (dengan tombol F7) ke
nilai, atau gunakan fungsi rad(x). Fungsi akar kuadrat disebut sqrt di
Euler. Tentu saja, x^(1/2) juga bisa digunakan.


Untuk menetapkan variabel, gunakan "=" atau ":=". Demi kejelasan,
pengantar ini menggunakan bentuk yang terakhir. Spasi tidak
berpengaruh, tetapi spasi antar perintah diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";".
Titik koma menekan output perintah. Di akhir baris perintah, ","
diasumsikan jika ";" tidak ada.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan


$$e^2 \cdot \left( \frac{1}{3+4 \log(0.6)}+\frac{1}{7} \right)$$Anda harus menetapkan tanda kurung yang benar dan menggunakan / untuk
pecahan. Perhatikan tanda kurung yang disorot sebagai bantuan.
Perhatikan bahwa konstanta Euler e disebut E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti


$$\left(\frac{\frac17 + \frac18 + 2}{\frac13 + \frac12}\right)^2 \pi$$Anda perlu memasukkannya dalam bentuk satu baris.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Letakkan tanda kurung dengan cermat di sekitar sub-ekspresi yang perlu
dihitung terlebih dahulu. EMT membantu Anda dengan menyorot ekspresi
yang diselesaikan oleh tanda kurung penutup. Anda juga harus
memasukkan nama "pi" untuk huruf Yunani pi.


Hasil dari perhitungan ini adalah bilangan floating point. Secara
default dicetak dengan akurasi sekitar 12 digit. Pada baris perintah
berikut, kita juga belajar bagaimana merujuk pada hasil sebelumnya
dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah primitif. Sebuah
ekspresi terdiri dari operator dan fungsi. Jika diperlukan, harus
mengandung tanda kurung untuk memaksakan urutan eksekusi yang benar.
Jika ragu, menetapkan tanda kurung adalah ide yang baik. Perhatikan
bahwa EMT menampilkan tanda kurung buka dan tutup saat mengedit baris
perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik Euler meliputi


 + operator plus unary atau biner  
 - operator minus unary atau biner  
 *, /  
 . perkalian matriks  
 a^b pemangkatan untuk a positif atau b bilangan bulat (a**b juga  

bisa)


 n! operator faktorial


dan masih banyak lagi.


Berikut beberapa fungsi yang mungkin Anda butuhkan. Masih banyak lagi.


 sin,cos,tan,atan,asin,acos,rad,deg  
 log,exp,log10,sqrt,logbase  
 bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
 conj,re,im,arg,conj,real,complex  
 beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
 bitand,bitor,bitxor,bitnot  

Beberapa perintah memiliki alias, misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan menggunakan tanda kurung (kurung bulat), bila ada keraguan
tentang urutan eksekusi! Berikut ini tidak sama dengan (2^3)^4, yang
merupakan default untuk 2^3^4 di EMT (beberapa sistem numerik
melakukannya dengan cara yang berbeda).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Riil

Tipe data utama di Euler adalah bilangan riil. Bilangan riil
direpresentasikan dalam format IEEE dengan sekitar 16 digit desimal
ketelitian.


\>longest 1/3


         0.3333333333333333 

Representasi dual internal menggunakan 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String (Teks)

String di Euler didefinisikan dengan "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan | atau dengan +. Ini juga berlaku
untuk bilangan, yang dikonversi ke string dalam kasus tersebut.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengonversi bilangan ke string. Fungsi ini dapat
mengambil sejumlah digit dan sejumlah tempat (0 untuk output padat),
dan secara opsional satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus none, yang tidak dicetak. String ini dikembalikan
oleh beberapa fungsi, ketika hasilnya tidak penting. (Dikembalikan
secara otomatis, jika fungsi tidak memiliki pernyataan return.)


\>none


Untuk mengonversi string ke bilangan cukup evaluasi saja. Ini juga
berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dilambangkan dengan [none]. Vektor string dapat
digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat mengandung karakter Unicode. Secara internal,
string-string ini mengandung kode UTF-8. Untuk menghasilkan string
seperti itu, gunakan u"..." dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Dalam komentar, entitas yang sama seperti Î±, Î² dll. dapat
digunakan. Ini mungkin merupakan alternatif cepat untuk Latex. (Detail
lebih lanjut tentang komentar di bawah).


Ada beberapa fungsi untuk membuat atau menganalisis string unicode.
Fungsi strtochar() akan mengenali string Unicode, dan menerjemahkan
nya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya adalah vektor bilangan Unicode. Fungsi kebalikannya adalah
chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan string dengan entitas dalam variabel
menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Entitas numerik juga dapat digunakan.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean

Nilai boolean direpresentasikan dengan 1=benar atau 0=salah di Euler.
String dapat dibandingkan, sama seperti bilangan.


\>2<1, "apel"<"banana"


    0
    1

"and" adalah operator "&amp;&amp;" dan "or" adalah operator "||", seperti
dalam bahasa C. (Kata "and" dan "or" hanya dapat digunakan dalam
kondisi untuk "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengekstrak elemen
tertentu dari sebuah vektor. Dalam contoh ini, kita menggunakan
kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Output

Format output default EMT mencetak 12 digit. Untuk memastikan kita
melihat format default, kita reset format-nya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan double
dengan sekitar 16 digit desimal. Untuk melihat jumlah digit penuh,
gunakan perintah "longestformat", atau gunakan operator "longest"
untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal dari bilangan
double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format output dapat diubah secara permanen dengan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Default-nya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi-fungsi seperti "shortestformat", "shortformat", "longformat"
bekerja untuk vektor dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format default untuk skalar adalah format(12). Tetapi ini dapat
diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut adalah daftar format output terpenting.


 shortestformat shortformat longformat, longestformat  
 format(length,digits) goodformat(length)  
 fracformat(length)  
 defformat  

Akurasi internal EMT adalah sekitar 16 tempat desimal, yang merupakan
standar IEEE. Bilangan disimpan dalam format internal ini.


Tetapi format output EMT dapat diatur dengan cara yang fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Default-nya adalah defformat().


\>defformat; // default


Ada operator singkat yang hanya mencetak satu nilai. Operator
"longest" akan mencetak semua digit yang valid dari sebuah bilangan.


\>longest pi^2/2


          4.934802200544679 

Ada juga operator singkat untuk mencetak hasil dalam format pecahan.
Kita telah menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan cara biner untuk menyimpan
bilangan, nilai 0.1 tidak akan direpresentasikan secara tepat.
Kesalahan sedikit bertambah, seperti yang terlihat dalam perhitungan
berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Tetapi dengan "longformat" default Anda tidak akan menyadarinya. Untuk
kenyamanan, output bilangan yang sangat kecil adalah 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi

String atau nama dapat digunakan untuk menyimpan ekspresi matematika
yang dapat dievaluasi oleh EMT. Untuk ini, gunakan tanda kurung
setelah ekspresi. Jika Anda bermaksud menggunakan string sebagai
ekspresi, gunakan konvensi penamaan "fx" atau "fxy" dll. Ekspresi
memiliki prioritas lebih tinggi daripada fungsi.


Variabel global dapat digunakan dalam evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditetapkan ke x, y, dan z secara berurutan. Parameter
tambahan dapat ditambahkan menggunakan parameter yang ditetapkan.


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi akan selalu menggunakan variabel global,
meskipun ada variabel dalam fungsi dengan nama yang sama. (Jika tidak,
evaluasi ekspresi dalam fungsi dapat memberikan hasil yang sangat
membingungkan bagi pengguna yang memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika Anda ingin menggunakan nilai lain untuk "at" selain nilai global,
tambahkan "at=value".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai referensi, kami mengamati bahwa koleksi pemanggilan (dibahas
di tempat lain) dapat berisi ekspresi. Jadi kita dapat membuat contoh
di atas sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan seperti fungsi.


Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama seperti
variabel global simbolik akan menghapus variabel tersebut untuk
menghindari kebingungan antara ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Berdasarkan konvensi, ekspresi simbolik atau numerik harus diberi nama
fx, fxy, dll. Skema penamaan ini tidak boleh digunakan untuk fungsi.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk khusus dari ekspresi memungkinkan variabel apa pun sebagai
parameter tak bernama untuk evaluasi ekspresi, bukan hanya "x", "y",
dll. Untuk ini, mulailah ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Ini memungkinkan memanipulasi ekspresi dalam variabel lain untuk
fungsi EMT yang memerlukan ekspresi dalam "x".


Cara paling sederhana untuk mendefinisikan fungsi sederhana adalah
menyimpan rumusnya dalam ekspresi simbolik atau numerik. Jika variabel
utama adalah x, ekspresi dapat dievaluasi seperti fungsi.


Seperti yang terlihat pada contoh berikut, variabel global terlihat
selama evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan dalam evaluasi
menggunakan parameter yang ditetapkan.


\>fx(0.5,a=1.1)


    -0.425

Ekspresi tidak harus bersifat simbolik. Ini diperlukan jika ekspresi
mengandung fungsi yang hanya diketahui di kernel numerik, bukan di
Maxima.


# Matematika Simbolik

EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk detail,
mulailah dengan tutorial berikut, atau telusuri referensi untuk
Maxima. Pengguna Maxima yang ahli harus memperhatikan bahwa ada
perbedaan sintaks antara sintaks asli Maxima dan sintaks default
ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara mulus ke dalam Euler dengan &amp;.
Setiap ekspresi yang dimulai dengan &amp; adalah ekspresi simbolik.
Ekspresi tersebut dievaluasi dan dicetak oleh Maxima.


Pertama-tama, Maxima memiliki aritmatika "tak terbatas" yang dapat
menangani bilangan yang sangat besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak.
Mari kita hitung


$$C(44,10) = \frac{44!}{34! \cdot 10!}$$\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini
(begitu juga bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik dua kali
fungsi tersebut. Misalnya, coba klik dua kali "&amp;binomial" pada baris
perintah sebelumnya. Ini membuka dokumentasi Maxima yang disediakan
oleh para pembuat program tersebut.


Anda akan mengetahui bahwa hal berikut juga berfungsi.


$$C(x,3)=\frac{x!}{(x-3)!3!}=\frac{(x-2)(x-1)x}{6}$$\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika ingin mengganti x dengan nilai tertentu, gunakan "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan begitu Anda dapat menggunakan solusi dari persamaan dalam
persamaan lain.


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasannya
adalah flag simbolik khusus dalam string.


Seperti yang telah Anda lihat pada contoh sebelumnya dan berikutnya,
jika Anda memiliki LaTeX yang terinstal, Anda dapat mencetak ekspresi
simbolik dengan Latex. Jika tidak, perintah berikut akan menampilkan
pesan kesalahan.


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan &amp;
(atau Anda dapat menghilangkan &amp;) sebelum perintah. Jangan jalankan
perintah Maxima dengan $, jika Anda tidak memiliki LaTeX yang
terinstal.


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik diurai oleh Euler. Jika Anda memerlukan sintaks yang
kompleks dalam satu ekspresi, Anda dapat membungkus ekspresi dalam
"...". Menggunakan lebih dari satu ekspresi sederhana dimungkinkan,
tetapi sangat tidak disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai kelengkapan, perlu dicatat bahwa ekspresi simbolik dapat
digunakan dalam program, tetapi harus diapit tanda kutip. Selain itu,
jauh lebih efektif untuk memanggil Maxima pada waktu kompilasi jika
memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$x^4+4\,x^3+6\,x^2+4\,x+1$$$$4\,\left(x+1\right)^3$$Sekali lagi, % merujuk pada hasil sebelumnya.


Untuk mempermudah, kita simpan solusi ke variabel simbolik. Variabel
simbolik didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$Ekspresi simbolik dapat digunakan dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Input langsung perintah Maxima juga tersedia. Mulailah baris perintah
dengan "::". Sintaks Maxima diadaptasi dengan sintaks EMT (disebut
"mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda ahli dalam Maxima, Anda mungkin ingin menggunakan sintaks
asli Maxima. Anda dapat melakukannya dengan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Variabel-variabel tersebut dapat digunakan dalam ekspresi simbolik
lainnya. Perhatikan bahwa dalam perintah berikut sisi kanan &amp;=
dievaluasi sebelum penugasan ke Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk evaluasi ekspresi dengan nilai tertentu dari
variabel-variabelnya, Anda dapat menggunakan operator "with".


Baris perintah berikut juga mendemonstrasikan bahwa Maxima dapat
mengevaluasi ekspresi secara numerik dengan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk mendapatkan kode Latex dari sebuah ekspresi, gunakan perintah
tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Dalam ekspresi simbolik, ini tidak bekerja, karena Maxima tidak
mendukungnya. Sebagai gantinya, gunakan sintaks "with" (bentuk lebih
baik dari perintah at(...) di Maxima).


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Penugasan juga bisa bersifat simbolik.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah solve menyelesaikan ekspresi simbolik untuk sebuah variabel
di Maxima. Hasilnya adalah vektor solusi.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah "solve" numerik di Euler, yang memerlukan
nilai awal, dan opsional nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi
hasil simboliknya. Euler akan membaca penugasan x= dll. Jika Anda
tidak memerlukan hasil numerik untuk perhitungan lebih lanjut, Anda
juga dapat membiarkan Maxima menemukan nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk mendapatkan solusi simbolik tertentu, dapat menggunakan "with"
dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} \right] $$$$\frac{\sqrt{5}-1}{2}$$Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan.
Hasilnya adalah vektor solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$\left[ \left[ x=2 , y=1 \right]  , \left[ x=1 , y=2 \right] 
  \right] $$$$2$$Ekspresi simbolik dapat memiliki flag, yang menunjukkan perlakuan
khusus di Maxima. Beberapa flag dapat digunakan sebagai perintah juga,
yang lainnya tidak. Flag ditambahkan dengan "|" (bentuk lebih baik
dari "ev(...,flags)")


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$# Fungsi

Di EMT, fungsi adalah program yang didefinisikan dengan perintah
"function". Dapat berupa fungsi satu baris atau fungsi multibaris.


Fungsi satu baris dapat berupa numerik atau simbolik. Fungsi satu
baris numerik didefinisikan dengan ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran, kita menunjukkan semua definisi yang mungkin untuk
fungsi satu baris. Fungsi dapat dievaluasi seperti fungsi Euler bawaan
mana pun. baris. Fungsi dapat dievaluasi seperti fungsi Euler bawaan
mana pun.


\>f(2)


    4.472135955

Fungsi ini juga bekerja untuk vektor, mengikuti bahasa matriks Euler,
karena ekspresi yang digunakan dalam fungsi adalah tervektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat diplot. Alih-alih ekspresi, kita hanya perlu menyediakan
nama fungsi.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
diberikan dalam string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika Anda perlu menimpa fungsi bawaan, Anda harus
menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berbahaya
dan dapat menimbulkan masalah bagi fungsi lain yang bergantung pada
fungsi tersebut.


Anda masih dapat memanggil fungsi bawaan sebagai "_...", jika fungsi
itu ada di inti Euler.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita hapus pendefinisian ulang sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Default

Fungsi numerik dapat memiliki parameter default.


\>function f(x,a=1) := a\*x^2


Menghilangkan parameter ini menggunakan nilai default.


\>f(4)


    16

Menetapkannya akan menimpa nilai default.


\>f(4,5)


    80

Parameter yang ditetapkan juga menimpanya. Ini digunakan oleh banyak
fungsi Euler seperti plot2d, plot3d.


\>f(4,a=1)


    16

Jika variabel bukan parameter, itu harus bersifat global. Fungsi satu
baris dapat melihat variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Tetapi parameter yang ditetapkan menggantikan nilai global.


Jika argumen tidak ada dalam daftar parameter yang telah didefinisikan
sebelumnya, maka harus dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di
Euler dan Maxima, dan bekerja di kedua dunia. Ekspresi yang
mendefinisikan dijalankan melalui Maxima sebelum definisi.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$x\,e^ {- x }-e^ {- x }+3\,x^2$$$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$Fungsi-fungsi tersebut juga dapat digunakan dalam ekspresi numerik.
Tentu saja, ini hanya akan bekerja jika EMT dapat menginterpretasikan
semua yang ada dalam fungsi.


\>g(5+g(1))


    178.635099908

Fungsi-fungsi tersebut dapat digunakan untuk mendefinisikan fungsi
atau ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Berikut ini juga bekerja, karena Euler menggunakan ekspresi simbolik
dalam fungsi g, jika tidak menemukan variabel simbolik g, dan jika ada
fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$\left(2\,x-1\right)^4$$$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$\left(2\,x-1\right)^4+\left(x+2\right)^3$$$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$\left(2\,x-1\right)^4-\left(x+2\right)^3$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$$$16\,x^7+64\,x^6+24\,x^5-120\,x^4-15\,x^3+102\,x^2-52\,x+8$$$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$$$\frac{16\,x^4}{x+2}-\frac{32\,x^3}{x+2}+\frac{24\,x^2}{x+2}-\frac{8
 \,x}{x+2}+\frac{1}{x+2}$$$$\frac{\left(2\,x-1\right)^4}{x+2}$$\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$Dengan &amp;= fungsi bersifat simbolik, dan dapat digunakan dalam ekspresi
simbolik lainnya.


\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Dengan := fungsi bersifat numerik. Contoh yang baik adalah integral
tentu seperti integral tentu seperti


$$f(x) = \int_1^x t^t \, dt,$$yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi dengan kata kunci "map", fungsi
dapat digunakan untuk vektor x. Secara internal, fungsi dipanggil
untuk semua nilai x satu per satu, dan hasilnya disimpan dalam vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai default untuk parameter.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, penggunaan parameter yang ditetapkan juga dimungkinkan.


\>mylog(E^2,base=E)


    2

Sering kali, kita ingin menggunakan fungsi untuk vektor di satu
tempat, dan untuk elemen individual di tempat lain. Ini dimungkinkan
dengan parameter vektor. elemen individual di tempat lain. Ini
dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$b^2-a\,b+b+a^2$$$$y^2-x\,y+y+x^2$$Fungsi simbolik seperti itu dapat digunakan untuk variabel simbolik.


Tetapi fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Ada juga fungsi yang sepenuhnya simbolik, yang tidak dapat digunakan
secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$y^4-6\,x^2\,y^2+x^4$$$$0$$Tetapi tentu saja, fungsi-fungsi tersebut dapat digunakan dalam
ekspresi simbolik atau dalam definisi fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Ringkasannya


* 
&amp;= defines symbolic functions,

* 
:= defines numerical functions,

* 
&amp;&amp;= defines purely symbolic functions.


# Menyelesaikan Ekspresi

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana satu variabel, kita dapat
menggunakan fungsi solve(). Fungsi ini membutuhkan nilai awal untuk
memulai pencarian. Secara internal, solve() menggunakan metode secant.


\>solve("x^2-2",1)


    1.41421356237

Ini juga bekerja untuk ekspresi simbolik. Ambil fungsi berikut.


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c
 \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita mencari titik di mana polinomial bernilai 2. Dalam
solve(), nilai target default y=0 dapat diubah dengan variabel yang
ditetapkan.


Kita gunakan y=2 dan periksa dengan mengevaluasi polinomial pada hasil
tersebut.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik mengembalikan
daftar solusi. Kita menggunakan pemecah simbolik solve() yang
disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$Cara termudah untuk mendapatkan nilai numerik adalah mengevaluasi
solusi secara numerik seperti ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi secara simbolik dalam ekspresi lain, cara
termudah adalah "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$\frac{\left(\sqrt{5}-1\right)^2}{4}$$$$0$$Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan
vektor persamaan dan pemecah simbolik solve(). Jawabannya adalah
daftar dari daftar persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  , 
 \left[ x=0 , y=2 \right]  \right] $$Fungsi f() dapat melihat variabel global. Tetapi sering kita ingin
menggunakan parameter lokal.


$$a^x-x^a = 0.1$$dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk meneruskan parameter tambahan ke f() adalah
menggunakan daftar dengan nama fungsi dan parameter-parameternya (cara
lainnya adalah parameter titik koma). nama fungsi dan
parameter-parameternya (cara lainnya adalah parameter titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Ini juga bekerja dengan ekspresi. Tetapi kemudian, elemen daftar
bernama harus digunakan. (Lebih lanjut tentang daftar dalam tutorial
tentang sintaks EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1
  \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0
  \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)
  \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9
  \right] $$# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan detail tentang bahasa matriks
Euler.


Vektor dan matriks dimasukkan dengan tanda kurung siku, elemen
dipisahkan dengan koma, baris dipisahkan dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dilambangkan dengan titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Poin utama dari bahasa matriks adalah bahwa semua fungsi dan operator
bekerja elemen per elemen.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan perkalian matriks, melainkan perkalian elemen per elemen.
Hal yang sama berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operan adalah vektor atau skalar, maka akan diperluas
dengan cara yang alami.


\>2\*A


                2             4 
                6             8 

Misalnya, jika operan adalah vektor kolom, elemennya diterapkan ke
semua baris A.


\>[1,2]\*A


                1             4 
                3             8 

Jika operan adalah vektor baris, diterapkan ke semua kolom A.


\>A\*[2,3]


                2             6 
                6            12 

Perkalian ini dapat dibayangkan seolah-olah vektor baris v telah
digandakan untuk membentuk matriks berukuran sama dengan A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor di mana satu adalah vektor baris
dan yang lain adalah vektor kolom. Kita menghitung i*j untuk i,j dari
1 sampai 5. Triknya adalah mengalikan 1:5 dengan transposenya. Bahasa
matriks Euler secara otomatis menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Misalnya, kita dapat menghitung jumlah elemen yang memenuhi kondisi
tertentu dengan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti "==", yang memeriksa
kesamaan.


Kita mendapatkan vektor dari 0 dan 1, di mana 1 berarti benar.


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor seperti itu, "nonzeros" memilih elemen-elemen bukan nol.


Dalam kasus ini, kita mendapatkan indeks semua elemen yang lebih besar
dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan
nilai-nilai yang sesuai dalam t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua kuadrat bilangan 1 sampai 1000,
yang merupakan 5 modulo 11 dan 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk komputasi bilangan bulat. Secara
internal menggunakan floating point presisi ganda. Namun, sering
sangat berguna.


Kita dapat memeriksa keutamaan. Mari kita cari tahu, berapa banyak
kuadrat ditambah 1 yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, ada
mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks dari elemen-elemen yang bukan nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk menetapkan elemen ke nilai
tertentu.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat menetapkan elemen pada indeks ke entri dari
matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Dan dimungkinkan untuk mendapatkan elemen-elemen dalam sebuah vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah extrema, yang mengembalikan nilai
minimal dan maksimal di setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakan ini untuk mengekstrak nilai maksimal di setiap
baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Ini, tentu saja, sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Tetapi dengan mget(), kita dapat mengekstrak indeks dan menggunakan
informasi ini untuk mengekstrak elemen pada posisi yang sama dari
matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Membangun Matriks)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas yang
lain. Jika keduanya tidak memiliki jumlah kolom yang sama, yang lebih
pendek akan diisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menempelkan matriks ke sisi lain
berdampingan, jika keduanya memiliki jumlah baris yang sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika keduanya tidak memiliki jumlah baris yang sama, matriks yang
lebih pendek diisi dengan 0.


Ada pengecualian untuk aturan ini. Bilangan riil yang dilampirkan ke
matriks akan digunakan sebagai kolom yang diisi dengan bilangan riil
tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Dimungkinkan untuk membuat matriks dari vektor baris dan kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utama ini adalah untuk menginterpretasikan vektor ekspresi
untuk vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mendapatkan ukuran A, kita dapat menggunakan fungsi-fungsi
berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, ada length().


\>length(2:10)


    9

Ada banyak fungsi lain yang menghasilkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan
vektor dengan bilangan selain 1, gunakan berikut ini.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks bilangan acak juga dapat dibuat dengan random (distribusi
seragam) atau normal (distribusi Gauss).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut adalah fungsi lain yang berguna, yang merestrukturisasi
elemen-elemen suatu matriks menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan ini dan fungsi dup untuk
menulis fungsi rep(), yang mengulang vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan elemen-elemen vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom matriks.
Artinya, fungsi flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler memiliki rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus adalah drop(v,i), yang menghapus elemen dengan indeks
dalam i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i dalam drop(v,i) mengacu pada indeks elemen
dalam v, bukan nilai elemen. Jika Anda ingin menghapus elemen, Anda
perlu menemukan elemen terlebih dahulu. Fungsi indexof(v,x) dapat
digunakan untuk menemukan elemen x dalam vektor v yang terurut.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang terlihat, tidak masalah untuk menyertakan indeks di luar
jangkauan (seperti 0), indeks ganda, atau indeks yang tidak terurut.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Ada beberapa fungsi khusus untuk mengatur diagonal atau menghasilkan
matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita tetapkan diagonal bawah (-1) ke 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A. Kita mendapatkan
matriks baru sebagai hasil dari setdiag().


Berikut adalah fungsi yang mengembalikan matriks tri-diagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal matriks juga dapat diekstrak dari matriks. Untuk
mendemonstrasikan ini, kita restrukturisasi vektor 1:9 menjadi matriks
3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengekstrak diagonal.


\>d=getdiag(A,0)


    [1,  5,  9]

Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa
matriks memastikan bahwa vektor kolom d diterapkan ke matriks baris
per baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi di Euler juga bekerja untuk input matriks dan
vektor, bila memungkinkan secara matematis.


Misalnya, fungsi sqrt() menghitung akar kuadrat dari semua elemen
vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Jadi Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah
satu cara untuk memplot fungsi (alternatifnya menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan ini dan operator titik dua a:delta:b, vektor nilai-nilai fungsi
dapat dibuat dengan mudah.


Pada contoh berikut, kita menghasilkan vektor nilai t[i] dengan spasi
0.1 dari -1 ke 1. Kemudian kita menghasilkan vektor nilai dari fungsi


$$s = t^3-t$$\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara
yang jelas.


Misalnya, vektor kolom dikali vektor baris menghasilkan matriks, jika
operator diterapkan. Dalam contoh berikut, v' adalah vektor yang
ditranspose (vektor kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan, bahwa ini sangat berbeda dari perkalian matriks. Perkalian
matriks dilambangkan dengan titik "." di EMT.


\>(1:5).(1:5)'


    55

Secara default, vektor baris dicetak dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . melambangkan perkalian matriks, dan
A' melambangkan transpos. Matriks 1x1 dapat digunakan seperti bilangan
riil. A' melambangkan transpos. Matriks 1x1 dapat digunakan seperti
bilangan riil.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspose matriks, kita menggunakan tanda apostrof.


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi kita dapat menghitung matriks A dikali vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v masih merupakan vektor baris. Jadi v'.v berbeda
dari v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norm v untuk vektor baris v. Hasilnya adalah
matriks 1x1, yang bekerja seperti bilangan riil.


\>v.v'


    30

Ada juga fungsi norm (bersama banyak fungsi Aljabar Linear lainnya).
Ada juga fungsi norm (bersama banyak fungsi Aljabar Linear lainnya).


\>norm(v)^2


    30

Operator dan fungsi mengikuti bahasa matriks Euler.


Berikut adalah ringkasan aturannya.


* 
Fungsi yang diterapkan pada vektor atau matriks diterapkan pada
* setiap elemen.


* 
Operator yang beroperasi pada dua matriks berukuran sama diterapkan
* berpasangan pada elemen-elemen matriks.


* 
Jika dua matriks memiliki dimensi yang berbeda, keduanya diperluas
* dengan cara yang masuk akal, sehingga memiliki ukuran yang sama.


Misalnya, nilai skalar dikali vektor mengalikan nilai dengan setiap
elemen vektor. Atau matriks dikali vektor (dengan *, bukan .)
memperluas vektor ke ukuran matriks dengan menggandakannya.


Berikut adalah kasus sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah kasus yang lebih rumit. Vektor baris dikali vektor
kolom memperluas keduanya dengan penggandaan.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa perkalian titik menggunakan perkalian matriks, bukan
*!


\>v.v'


    14

Ada banyak fungsi untuk matriks. Kami memberikan daftar singkat. Anda
sebaiknya merujuk ke dokumentasi untuk informasi lebih lanjut tentang
perintah-perintah ini.


  sum,prod menghitung jumlah dan perkalian baris-baris  
  cumsum,cumprod melakukan hal yang sama secara kumulatif  
  menghitung nilai-nilai ekstrem dari setiap baris  
  extrema mengembalikan vektor dengan informasi ekstrem  
  diag(A,i) mengembalikan diagonal ke-i  
  setdiag(A,i,v) menetapkan diagonal ke-i  
  id(n) matriks identitas  
  det(A) determinan  
  charpoly(A) polinomial karakteristik  
  eigenvalues(A) nilai-nilai eigen  

\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : menghasilkan vektor baris dengan spasi yang sama, opsional
dengan ukuran langkah.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, ada operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen-elemen matriks direferensikan dengan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] adalah elemen ke-i dari vektor.
Untuk matriks, ini mengembalikan baris ke-i yang lengkap dari matriks.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga bisa berupa vektor baris indeks. : menandakan semua
indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat dari : adalah dengan menghilangkan indeks sepenuhnya.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses
seolah-olah sebagai vektor.


\>A{4}


    4

Matriks juga dapat diratakan menggunakan fungsi redim(). Ini
diimplementasikan dalam fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita reset ke format
default, dan hitung tabel nilai sinus dan kosinus. Perhatikan bahwa
sudut dalam radian secara default.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita tambahkan kolom-kolom ke matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Menggunakan bahasa matriks, kita dapat menghasilkan beberapa tabel
dari beberapa fungsi sekaligus.


Pada contoh berikut, kita menghitung t[j]^i untuk i dari 1 sampai n.
Kita mendapatkan sebuah matriks, di mana setiap baris adalah tabel t^i
untuk satu i. Yaitu, matriks memiliki elemen latex: a_{i,j} = t_j^i,
\quad 1 \le j \le 101, \quad 1 \le i \le n


Fungsi yang tidak bekerja untuk input vektor harus "divektorisasi".
Ini dapat dicapai dengan kata kunci "map" dalam definisi fungsi.
Kemudian fungsi akan dievaluasi untuk setiap elemen dari parameter
vektor.


Integrasi numerik integrate() hanya bekerja untuk batas interval
skalar. Jadi kita perlu memvektorisasinya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorisasi fungsi. Fungsi sekarang akan bekerja


untuk vektor bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Sub-Matriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses baris lengkap dari matriks.


\>A[2]


    [4,  5,  6]

Dalam kasus vektor baris atau kolom, ini mengembalikan elemen dari
vektor.


\>v=1:3; v[2]


    2

Untuk memastikan Anda mendapatkan baris pertama untuk matriks 1xn dan
mxn, tentukan semua kolom menggunakan indeks kedua yang kosong.


\>A[2,]


    [4,  5,  6]

Jika indeks adalah vektor indeks, Euler akan mengembalikan baris-baris
yang sesuai dari matriks.


Di sini kita ingin baris pertama dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks. Lebih
tepatnya, kita tidak mengubah A di sini, tetapi menghitung versi yang
diurutkan ulang dari A.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik indeks juga bekerja untuk kolom.


Contoh ini memilih semua baris A dan kolom kedua serta ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Untuk singkatan, ":" menandakan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Atau, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mendapatkan baris terakhir dari A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen-elemen A dengan menetapkan submatriks A
ke nilai tertentu. Ini sebenarnya mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat menetapkan nilai ke baris A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat menetapkan ke sub-matriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa pintasan diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: Indeks di luar batas mengembalikan matriks kosong, atau
pesan kesalahan, tergantung pada pengaturan sistem. Default-nya adalah
pesan kesalahan. Perlu diingat bahwa indeks negatif dapat digunakan
untuk mengakses elemen matriks dari akhir.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali perlu mengetahui indeks vektor yang diurutkan dalam vektor
aslinya. Ini dapat digunakan untuk mengurutkan ulang vektor lain
dengan cara yang sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks-indeks tersebut mengandung urutan yang tepat dari v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Ini juga bekerja untuk vektor string.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang terlihat, posisi entri ganda agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut elemen-elemen unik dari
sebuah vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Ini juga bekerja untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem
jarang (sparse), atau masalah regresi.


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss,
matriks invers, atau pencocokan linear. Operator A\b menggunakan versi
algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita menghasilkan matriks 200x200 dan jumlah
barisnya. Kemudian kita selesaikan Ax=b menggunakan matriks invers.
Kita ukur kesalahan sebagai deviasi maksimal semua elemen dari 1, yang
tentu saja adalah solusi yang benar. deviasi maksimal semua elemen
dari 1, yang tentu saja adalah solusi yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki solusi, kecocokan linear meminimalkan norm
dari kesalahan Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan
untuk masalah aljabar linear sederhana seperti ini. Kita dapat
mendefinisikan matriks untuk Euler dan Maxima dengan &amp;:=, kemudian
menggunakannya dalam ekspresi simbolik. Bentuk [...] biasa untuk
mendefinisikan matriks dapat digunakan di Euler untuk mendefinisikan
matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$a\,\left(a^2-1\right)-2\,a+2$$$$\left(a-1\right)^2\,\left(a+2\right)$$\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1
 }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -
 \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti semua variabel simbolik, matriks-matriks ini dapat digunakan
dalam ekspresi simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left(1-x\right)\,\left(2-x\right)-a\,b$$$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3
 }{2} \right] $$Nilai-nilai eigen juga dapat dihitung secara otomatis. Hasilnya adalah
vektor dengan dua vektor nilai eigen dan multiplikasinya.


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengekstrak vektor eigen tertentu, diperlukan pengindeksan yang
cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right] 
  \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[ 
 \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi di Euler secara numerik seperti
ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan with.


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Akses ke baris matriks simbolik bekerja sama dengan matriks numerik.


\>$&A[1]


$$\left[ 1 , a \right] $$Ekspresi simbolik dapat berisi penugasan. Dan itu mengubah matriks A.


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Ada fungsi-fungsi simbolik di Maxima untuk membuat vektor dan matriks.
Untuk ini, lihat dokumentasi Maxima atau tutorial tentang Maxima di
EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}1 & 2 \\ 3 & 4 \\ \end{pmatrix}$$$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\ 
 \end{pmatrix}$$Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi
lebih lanjut tentang Maxima, lihat pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi yang kuat xinv(), yang memberikan upaya
lebih dan mendapatkan hasil yang lebih akurat.


Perhatikan, bahwa dengan &amp;:= matriks B telah didefinisikan sebagai
simbolik dalam ekspresi simbolik dan sebagai numerik dalam ekspresi
numerik. Jadi kita dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Misalnya nilai-nilai eigen dari A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial tentang Maxima untuk detail lebih
lanjut.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}
  , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah string yang berisi ekspresi. Jika kita
ingin mendefinisikan nilai untuk ekspresi simbolik maupun numerik,
kita harus menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih ada perbedaan antara bentuk numerik dan simbolik. Saat
mentransfer matriks ke bentuk simbolik, aproksimasi pecahan untuk
bilangan riil akan digunakan.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindari ini, ada fungsi "mxmset(variable)".


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat melakukan perhitungan dengan bilangan floating
point, bahkan dengan bilangan floating point besar dengan 32 digit.
Namun evaluasinya jauh lebih lambat. bilangan floating point besar
dengan 32 digit. Namun evaluasinya jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.4142135623730950488016887242097_B \times 10^{0}$$$$1.414213562373095$$Presisi bilangan floating point besar dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun
menggunakan "@var".


Perhatikan bahwa ini hanya diperlukan jika variabel telah
didefinisikan dengan ":=" atau "=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$# Demo - Suku Bunga

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk
perhitungan suku bunga. Kita melakukannya secara numerik dan simbolik
untuk menunjukkan bagaimana Euler dapat digunakan untuk menyelesaikan
masalah kehidupan nyata.


Asumsikan Anda memiliki modal awal 5000 (misalnya dalam dolar).


\>K=5000


    5000

Sekarang kita asumsikan tingkat bunga 3% per tahun. Mari kita
tambahkan satu tingkat sederhana dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga akan memahami sintaks berikut.


\>K+K\*3%


    5150

Tetapi lebih mudah menggunakan faktor


\>q=1+3%, K\*q


    1.03
    5150

Untuk 10 tahun, kita dapat mengalikan faktor-faktornya dan mendapatkan
nilai akhir dengan bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, kita dapat mengatur format ke 2 digit setelah
titik desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak dibulatkan ke 2 digit dalam kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun 1 sampai
tahun 9? Untuk ini, bahasa matriks Euler sangat membantu. Anda tidak
perlu menulis perulangan, cukup masukkan


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama ekspresi 0:10 mengembalikan
vektor bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian semua operator dan fungsi di Euler dapat diterapkan pada
vektor elemen demi elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

adalah vektor faktor q^0 sampai q^10. Ini dikalikan dengan K, dan kita
mendapatkan vektor nilai.


\>VK=K\*q^(0:10);


Tentu saja, cara realistis untuk menghitung suku bunga ini adalah
dengan membulatkan ke sen terdekat setiap tahun. Mari kita tambahkan
fungsi untuk ini.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan dua hasil, dengan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus
melakukan perulangan selama bertahun-tahun. Euler menyediakan banyak
solusi untuk ini.


Cara termudah adalah fungsi iterate, yang mengiterasi fungsi yang
diberikan sebanyak beberapa kali.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat mencetaknya dengan cara yang ramah, menggunakan format kita
dengan tempat desimal tetap. Kita dapat mencetaknya dengan cara yang
ramah, menggunakan format kita dengan tempat desimal tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mendapatkan elemen tertentu dari vektor, kita menggunakan indeks
dalam tanda kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Mengejutkan, kita juga dapat menggunakan vektor indeks. Ingat bahwa
1:3 menghasilkan vektor [1,2,3].


Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan
nilai penuh.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Perbedaannya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita menggunakan fungsi yang lebih canggih, yang menambahkan
sejumlah uang tertentu setiap tahun.


\>function onepay (K) := K\*q+R


Kita tidak harus menentukan q atau R untuk definisi fungsi. Hanya jika
kita menjalankan perintah, kita harus mendefinisikan nilai-nilai ini.
Kita pilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita menarik jumlah yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita melihat bahwa uang berkurang. Jelas, jika kita hanya mendapat 150
bunga pada tahun pertama, tetapi menarik 200, kita kehilangan uang
setiap tahun.


Bagaimana kita bisa menentukan berapa tahun uang akan bertahan? Kita
harus menulis perulangan untuk ini. Cara termudah adalah mengiterasi
cukup lama.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Menggunakan bahasa matriks, kita dapat menentukan nilai negatif
pertama dengan cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah nonzeros(VKR&lt;0) mengembalikan vektor indeks i, di
mana VKR[i]&lt;0, dan min menghitung indeks minimal.


Karena vektor selalu dimulai dengan indeks 1, jawabannya adalah 47
tahun.


Fungsi iterate() memiliki satu trik lagi. Fungsi dapat mengambil
kondisi akhir sebagai argumen. Kemudian akan mengembalikan nilai dan
jumlah iterasi.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih ambigu. Asumsikan kita
tahu bahwa nilainya adalah 0 setelah 50 tahun. Berapa tingkat bunga
yang diperlukan?


Ini adalah pertanyaan yang hanya bisa dijawab secara numerik. Di bawah
ini, kita akan menurunkan rumus yang diperlukan. Kemudian Anda akan
melihat bahwa tidak ada rumus yang mudah untuk tingkat bunga. Tetapi
untuk saat ini, kita bertujuan mendapatkan solusi numerik.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi
sebanyak n kali. Kita tambahkan semua parameter ke fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama seperti di atas


$$x_{n+1} = x_n \cdot \left(1+ \frac{P}{100}\right) + R$$Tetapi kita tidak lagi menggunakan nilai global R dalam ekspresi kita.
Fungsi-fungsi seperti iterate() memiliki trik khusus di Euler. Anda
dapat meneruskan nilai-nilai variabel dalam ekspresi sebagai parameter
titik koma. Dalam kasus ini P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita ambil
indeks [-1].


Mari kita coba sebuah tes.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan masalah kita.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin solve menyelesaikan ekspresi=0 untuk variabel x. Jawabannya
adalah 3.15% per tahun. Kita ambil nilai awal 3% untuk algoritma.
Fungsi solve() selalu membutuhkan nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menjawab pertanyaan
berikut: Berapa banyak yang bisa kita tarik per tahun sehingga modal
awal habis setelah 20 tahun dengan asumsi tingkat bunga 3% per tahun.


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa Anda tidak dapat menyelesaikan untuk jumlah tahun,
karena fungsi kita mengasumsikan n sebagai nilai bilangan bulat.


## Penyelesaian Simbolik Masalah Suku Bunga

Kita dapat menggunakan bagian simbolik Euler untuk mempelajari masalah
ini. Pertama kita definisikan fungsi onepay() kita secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$Kita sekarang dapat mengiterasi ini.


\>$&op(op(op(op(K)))), $&expand(%)


$$q\,\left(q\,\left(q\,\left(R+q\,K\right)+R\right)+R\right)+R$$$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$Kita melihat sebuah pola. Setelah n periode kita memiliki


$$K_n = q^n K + R (1+q+\ldots+q^{n-1}) = q^n K + \frac{q^n-1}{q-1} R$$Rumusnya adalah rumus untuk jumlah geometri, yang diketahui oleh
Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$Ini sedikit rumit. Jumlah dievaluasi dengan flag "simpsum" untuk
mereduksinya menjadi hasil bagi.


Mari kita buat fungsi untuk ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}$$Fungsi ini melakukan hal yang sama dengan fungsi f kita sebelumnya.
Tetapi lebih efektif.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Kita sekarang dapat menggunakannya untuk menanyakan waktu n. Kapan
modal kita habis? Tebakan awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini mengatakan bahwa nilainya akan negatif setelah 21 tahun.


Kita juga dapat menggunakan sisi simbolik Euler untuk menghitung rumus
pembayaran.


Asumsikan kita mendapatkan pinjaman K, dan membayar n pembayaran R
(dimulai setelah tahun pertama) meninggalkan sisa utang Kn (pada saat
pembayaran terakhir). Rumus untuk ini jelas


\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$Biasanya rumus ini diberikan dalam hal


$$i = \frac{P}{100}$$\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{
 n}\,K={\it Kn}$$Kita dapat menyelesaikan untuk tingkat R secara simbolik.


\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1
 \right)^{n}-1} \right] $$Seperti yang dapat Anda lihat dari rumus, fungsi ini mengembalikan
kesalahan floating point untuk i=0. Euler tetap memplotnya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$Jelas, tanpa bunga kita harus membayar kembali 10 cicilan
masing-masing 500.


Persamaan juga dapat diselesaikan untuk n. Terlihat lebih rapi jika
kita menerapkan beberapa penyederhanaan pada persamaan tersebut.


\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{
 \log \left(i+1\right)} \right] $$# Catatan Tambahan dan Latihan Soal

## 1. Eksponen Bulat dan Notasi Ilmiah

Materi: Untuk a tidak nol, berlaku sifat-sifat eksponen berikut.


$$a^{-n}=\frac{1}{a^n},\quad a^m a^n=a^{m+n},\quad \frac{a^m}{a^n}=a^{m-n}$$$$(a^m)^n=a^{mn},\quad (ab)^n=a^n b^n$$

Notasi ilmiah menulis bilangan sebagai


$$N\times10^k,\quad 1\le N<10.$$

EMT/Maxima menyederhanakan pangkat secara otomatis.


Soal 1.1: Sederhanakan


$$5^8 \cdot 5^{-6}$$\>$&5^8\*5^(-6)


$$25$$Penjelasan: Sifat perkalian pangkat dengan basis sama:


$$5^{8+(-6)}=5^2=25.$$Soal 1.2: Sederhanakan


$$(x+3)^4\,(x+3)^{-2}$$\>$&(x+3)^4\*(x+3)^(-2)


$$\left(x+3\right)^2$$Penjelasan: Basis sama (x+3), pangkat dijumlahkan:


$$(x+3)^{4-2}=(x+3)^2.$$Soal 1.3: Sederhanakan


$$(-2n^3)(5n^2)$$\>$&(-2\*n^3)\*(5\*n^2)


$$-10\,n^5$$Penjelasan: Koefisien dikalikan, pangkat n dijumlahkan:


$$(-2)(5)\,n^{3+2}=-10n^5.$$Soal 1.4: Sederhanakan


$$\frac{32x^{-4}y^3}{4x^{-5}y^8}$$\>$&32\*x^(-4)\*y^3/(4\*x^(-5)\*y^8)


$$\frac{8\,x}{y^5}$$Penjelasan: Koefisien 32/4=8, pangkat x: -4-(-5)=1, pangkat y: 3-8=-5.
Jadi


$$\frac{8x}{y^5}.$$Soal 1.5: Notasi ilmiah: tulis 16.500.000 dan hitung


$$\frac{6.4\times10^{-7}}{8.0\times10^{6}}$$\>16500000/10^7


           1.65 

\>6.4e-7/8.0e6


           0.00 

Penjelasan: 16.500.000 = 1,65 x 10^7. Untuk hasil bagi: 6,4/8,0=0,8
dan pangkat 10: -7-6=-13, sehingga


$$0.8\times10^{-13}=8.0\times10^{-14}.$$## 2. Operasi pada Polinomial

Materi: Perkalian polinomial memakai sifat distributif. Hasil kali
istimewa:


$$(a+b)^2=a^2+2ab+b^2,\quad (a-b)(a+b)=a^2-b^2$$

Di EMT digunakan expand() pada Maxima.


Soal 2.1: Jabarkan


$$(n+1)(n^2-6n-4)$$\>$&expand((n+1)\*(n^2-6\*n-4))


$$n^3-5\,n^2-10\,n-4$$Penjelasan: Tiap suku n dan 1 dikalikan dengan trinomial lalu
disederhanakan:


$$n^3-6n^2-4n+n^2-6n-4=n^3-5n^2-10n-4.$$Soal 2.2: Jabarkan


$$(x+3)^2$$\>$&expand((x+3)^2)


$$x^2+6\,x+9$$Penjelasan: Kuadrat binomial:


$$x^2+2\cdot3x+9=x^2+6x+9.$$Soal 2.3: Jabarkan


$$(2x^2-3y^2)^2$$\>$&expand((2\*x^2-3\*y^2)^2)


$$9\,y^4-12\,x^2\,y^2+4\,x^4$$Penjelasan: Kuadrat selisih:


$$(2x^2)^2-2(2x^2)(3y^2)+(3y^2)^2=4x^4-12x^2y^2+9y^4.$$Soal 2.4: Jabarkan


$$(2x+3y+4)(2x+3y-4)$$\>$&expand((2\*x+3\*y+4)\*(2\*x+3\*y-4))


$$9\,y^2+12\,x\,y+4\,x^2-16$$Penjelasan: Bentuk (u+4)(u-4)=u^2-16 dengan u=2x+3y:


$$(2x+3y)^2-16=4x^2+12xy+9y^2-16.$$Soal 2.5: Jabarkan


$$(y-2)(y+2)(y^2+4)$$\>$&expand((y-2)\*(y+2)\*(y^2+4))


$$y^4-16$$Penjelasan: Dua kali selisih kuadrat:


$$(y^2-4)(y^2+4)=y^4-16.$$## 3. Pemfaktoran

Materi: Memfaktorkan adalah kebalikan dari menjabarkan. Strategi:
faktor persekutuan terbesar, pengelompokan, trinomial, selisih
kuadrat, serta jumlah dan selisih kubus:


$$a^3+b^3=(a+b)(a^2-ab+b^2),\quad a^3-b^3=(a-b)(a^2+ab+b^2)$$

Di EMT digunakan factor().


Soal 3.1: Faktorkan dengan pengelompokan


$$3x^3-x^2+18x-6$$\>$&factor(3\*x^3-x^2+18\*x-6)


$$\left(3\,x-1\right)\,\left(x^2+6\right)$$Penjelasan: Kelompokkan:


$$x^2(3x-1)+6(3x-1)=(3x-1)(x^2+6).$$Soal 3.2: Faktorkan jumlah kubus


$$x^3+64$$\>$&factor(x^3+64)


$$\left(x+4\right)\,\left(x^2-4\,x+16\right)$$Penjelasan: Dengan a^3+b^3=(a+b)(a^2-ab+b^2), a=x, b=4:


$$(x+4)(x^2-4x+16).$$Soal 3.3: Faktorkan sepenuhnya


$$250z^4-2z$$\>$&factor(250\*z^4-2\*z)


$$2\,z\,\left(5\,z-1\right)\,\left(25\,z^2+5\,z+1\right)$$Penjelasan: Faktor persekutuan 2z, lalu selisih kubus:


$$2z(125z^3-1)=2z(5z-1)(25z^2+5z+1).$$Soal 3.4: Faktorkan sepenuhnya


$$x^4-37x^2+36$$\>$&factor(x^4-37\*x^2+36)


$$\left(x-6\right)\,\left(x-1\right)\,\left(x+1\right)\,\left(x+6
 \right)$$Penjelasan: Misalkan u=x^2: u^2-37u+36=(u-1)(u-36), sehingga


$$(x^2-1)(x^2-36)=(x-1)(x+1)(x-6)(x+6).$$Soal 3.5: Faktorkan sepenuhnya latex: 2x^2-288


\>$&factor(2\*x^2-288)


$$2\,\left(x-12\right)\,\left(x+12\right)$$Penjelasan: Faktor persekutuan 2 lalu selisih kuadrat:


$$2(x^2-144)=2(x-12)(x+12).$$Grafik fungsi x^4-37x^2+36 dari soal di atas memotong sumbu x tepat di
akar-akar faktornya.


\>plot2d("x^4-37\*x^2+36",-7,7,c=-350,d=100,color=blue,thickness=2);

\>plot2d("0\*x",-7,7,add=true,color=gray):


![images/TugasAplikom3Luthfia25030630093-168.png](images/TugasAplikom3Luthfia25030630093-168.png)

Penjelasan grafik: kurva memotong sumbu x di x=-6, -1, 1, 6 sesuai
faktor (x-1)(x+1)(x-6)(x+6). Di antara -1 dan 1 kurva berada di atas
sumbu x (nilai 36 di x=0), dan di antara 1 dan 6 berada di bawah sumbu
x.


## 4. Persamaan Linear dan Persamaan Kuadrat

Materi: Persamaan linear diselesaikan dengan prinsip penjumlahan dan
perkalian.


$$ax+b=0\Rightarrow x=-\frac{b}{a}$$

Persamaan kuadrat diselesaikan dengan pemfaktoran atau rumus abc:


$$ax^2+bx+c=0\Rightarrow x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$$

Rumus dapat diselesaikan untuk peubah tertentu dengan solve().


Soal 4.1: Selesaikan


$$8x+48=3x-12$$\>$&solve(8\*x+48=3\*x-12,x)


$$\left[ x=-12 \right] $$Penjelasan: Pindahkan suku:


$$5x=-60 \Rightarrow x=-12.$$Soal 4.2: Selesaikan


$$5-4a=a-13$$\>$&solve(5-4\*a=a-13,a)


$$\left[ a=\frac{18}{5} \right] $$Penjelasan: Pindahkan suku:


$$18=5a \Rightarrow a=\frac{18}{5}.$$Soal 4.3: Selesaikan


$$3y^2+8y+4=0$$\>$&solve(3\*y^2+8\*y+4=0,y)


$$\left[ y=-\frac{2}{3} , y=-2 \right] $$Penjelasan: Faktorkan:


$$(3y+2)(y+2)=0 \Rightarrow y=-\frac{2}{3}\text{ atau }y=-2.$$Soal 4.4: Selesaikan


$$6x^2-7x=10$$\>$&solve(6\*x^2-7\*x=10,x)


$$\left[ x=-\frac{5}{6} , x=2 \right] $$Penjelasan: Bentuk baku 6x^2-7x-10=0 dengan diskriminan
49+240=289=17^2:


$$x=\frac{7\pm17}{12}\Rightarrow x=2\text{ atau }x=-\frac{5}{6}.$$Grafik parabola 6x^2-7x-10 pada soal 6x^2-7x=10: akar-akarnya adalah
titik potong dengan sumbu x.


\>plot2d("6\*x^2-7\*x-10",-2,3,color=blue,thickness=2);

\>plot2d("0\*x",-2,3,add=true,color=gray):


![images/TugasAplikom3Luthfia25030630093-183.png](images/TugasAplikom3Luthfia25030630093-183.png)

Penjelasan grafik: parabola terbuka ke atas dan memotong sumbu x di
x=-5/6 (sekitar -0,83) dan x=2, sama dengan hasil solve. Nilai
minimumnya di x=7/12.


## 5. Ekspresi Rasional

Materi: Ekspresi rasional adalah hasil bagi dua polinomial:


$$\frac{P(x)}{Q(x)},\quad Q(x)\ne0$$

Menyederhanakan berarti membatalkan faktor persekutuan; menjumlahkan
memerlukan penyebut sekutu. Di EMT digunakan ratsimp() dan factor().


Soal 5.1: Sederhanakan


$$\frac{x^2-4}{x^2-4x+4}$$\>$&factor(ratsimp((x^2-4)/(x^2-4\*x+4)))


$$\frac{x+2}{x-2}$$Penjelasan: Pembilang (x-2)(x+2), penyebut (x-2)^2:


$$\frac{x+2}{x-2},\quad x\ne2.$$Soal 5.2: Sederhanakan


$$\frac{x^2+2x-3}{x^2-9}$$\>$&factor(ratsimp((x^2+2\*x-3)/(x^2-9)))


$$\frac{x-1}{x-3}$$Penjelasan: Pembilang (x+3)(x-1), penyebut (x-3)(x+3):


$$\frac{x-1}{x-3},\quad x\ne\pm3.$$Soal 5.3: Jumlahkan dan sederhanakan


$$\frac{3}{x+2}+\frac{2}{x^2-4}$$\>$&factor(ratsimp(3/(x+2)+2/(x^2-4)))


$$\frac{3\,x-4}{\left(x-2\right)\,\left(x+2\right)}$$Penjelasan: Penyebut sekutu (x+2)(x-2):


$$\frac{3(x-2)+2}{(x+2)(x-2)}=\frac{3x-4}{x^2-4}.$$Soal 5.4: Kurangkan dan sederhanakan


$$\frac{y}{y^2-y-20}-\frac{2}{y+4}$$\>$&factor(ratsimp(y/(y^2-y-20)-2/(y+4)))


$$\frac{10-y}{\left(y-5\right)\,\left(y+4\right)}$$Penjelasan: Karena y^2-y-20=(y-5)(y+4):


$$\frac{y-2(y-5)}{(y-5)(y+4)}=\frac{10-y}{(y-5)(y+4)}.$$Soal 5.5: Kurangkan dan sederhanakan


$$\frac{6}{y^2+6y+9}-\frac{5}{y+3}$$\>$&factor(ratsimp(6/(y^2+6\*y+9)-5/(y+3)))


$$\frac{-5\,y-9}{\left(y+3\right)^2}$$Penjelasan: Karena y^2+6y+9=(y+3)^2:


$$\frac{6-5(y+3)}{(y+3)^2}=\frac{-5y-9}{(y+3)^2}.$$Grafik hasil penyederhanaan soal pertama: (x^2-4)/(x^2-4x+4) sama
dengan (x+2)/(x-2) kecuali di x=2.


\>plot2d("(x+2)/(x-2)",-6,10,a=-6,b=10,c=-10,d=10,color=blue,thickness=2):


![images/TugasAplikom3Luthfia25030630093-200.png](images/TugasAplikom3Luthfia25030630093-200.png)

Penjelasan grafik: terdapat asimtot tegak di x=2 dan asimtot datar
y=1. Fungsi menurun pada setiap cabangnya.


## 6. Radikal dan Eksponen Rasional

Materi: Sifat akar untuk a, b tidak negatif:


$$\sqrt{ab}=\sqrt{a}\,\sqrt{b},\quad a^{1/n}=\sqrt[n]{a}$$

Bentuk akar disederhanakan dengan mengeluarkan faktor kuadrat (atau
kubik) sempurna. Maxima menyederhanakan akar secara otomatis.


Soal 6.1: Sederhanakan


$$\sqrt{180}$$\>$&sqrt(180)


$$6\,\sqrt{5}$$Penjelasan: 180=36 \cdot 5, sehingga


$$\sqrt{180}=6\sqrt5\approx13.4164.$$Soal 6.2: Sederhanakan


$$\sqrt[3]{54}$$\>$&54^(1/3)


$$3\,2^{\frac{1}{3}}$$Penjelasan: 54=27 \cdot 2, sehingga


$$\sqrt[3]{54}=3\sqrt[3]{2}.$$Soal 6.3: Kalikan dan sederhanakan


$$\sqrt{15}\sqrt{35}$$\>$&sqrt(15\*35)


$$5\,\sqrt{21}$$Penjelasan: Gabungkan:


$$\sqrt{525}=\sqrt{25 \cdot 21}$$

sehingga


$$5\sqrt{21}.$$Soal 6.4: Sederhanakan


$$5\sqrt2+3\sqrt{32}$$\>$&5\*sqrt(2)+3\*sqrt(32)


$$17\,\sqrt{2}$$Penjelasan: sqrt(32)=4 sqrt(2), sehingga


$$5\sqrt2+12\sqrt2=17\sqrt2.$$Soal 6.5: Jabarkan


$$(1+\sqrt3)^2$$\>$&expand((1+sqrt(3))^2)


$$2\,\sqrt{3}+4$$Penjelasan: Kuadrat jumlah:


$$1+2\sqrt3+3=4+2\sqrt3.$$## 7. Bilangan Kompleks

Materi: Satuan imajiner i memenuhi


$$i^2=-1,\quad \sqrt{-a}=i\sqrt{a}\ (a>0)$$

Bilangan kompleks ditulis


$$z=a+bi$$

Di Maxima i ditulis %i, sedangkan pada perhitungan numerik EMT ditulis
I.


Soal 7.1: Tulis dalam bentuk a+bi


$$\sqrt{-3}$$\>$&sqrt(-3)


$$\sqrt{3}\,i$$Penjelasan: Dengan sqrt(-a)=i sqrt(a):


$$\sqrt{-3}=i\sqrt3.$$Soal 7.2: Jumlahkan


$$(7-2i)+(4-5i)$$\>$&rectform((7-2\*%i)+(4-5\*%i))


$$11-7\,i$$Penjelasan: Bagian riil dan imajiner dijumlahkan terpisah:


$$(7+4)+(-2-5)i=11-7i.$$Soal 7.3: Kalikan


$$3i(6+4i)$$\>$&expand(3\*%i\*(6+4\*%i))


$$18\,i-12$$Penjelasan: Dengan i^2=-1:


$$18i+12i^2=-12+18i.$$Soal 7.4: Kalikan


$$-2i(-8+3i)$$\>$&expand(-2\*%i\*(-8+3\*%i))


$$16\,i+6$$Penjelasan: Dengan i^2=-1:


$$16i-6i^2=6+16i.$$Soal 7.5: Hitung


$$\sqrt{-4}\cdot\sqrt{-36}$$\>$&sqrt(-4)\*sqrt(-36)


$$-12$$Penjelasan: Ubah dahulu ke bentuk imajiner sebelum dikalikan:


$$(2i)(6i)=12i^2=-12.$$

Catatan: aturan sqrt(a)sqrt(b)=sqrt(ab) tidak berlaku untuk akar dari
bilangan negatif (hasilnya bukan +12).


\>(7-2\*I)+(4-5\*I)


                11.00-7.00i 

Perintah numerik di atas (memakai I) memberi hasil yang sama dengan
hasil simbolik.


## 8. Persamaan Rasional dan Persamaan Radikal

Materi: Persamaan rasional diselesaikan dengan mengalikan kedua ruas
dengan penyebut sekutu, lalu hasilnya harus diperiksa agar penyebut
tidak nol. Persamaan radikal diselesaikan dengan mengkuadratkan kedua
ruas:


$$\sqrt{f(x)}=c\Rightarrow f(x)=c^2$$

lalu hasilnya diperiksa karena dapat muncul akar palsu.


Soal 8.1: Selesaikan


$$\sqrt{3x+2}=6$$\>$&solve(sqrt(3\*x+2)=6,x)


$$\left[ x=\frac{34}{3} \right] $$\>x=34/3; sqrt(3\*x+2)


           6.00 

Penjelasan: Kuadratkan kedua ruas: 3*x+2 = 36, sehingga x = 34/3.
Pemeriksaan di atas memberi nilai 6 sehingga penyelesaian valid.


Soal 8.2: Selesaikan


$$\sqrt{2x-5}=2$$\>$&solve(sqrt(2\*x-5)=2,x)


$$\left[ x=\frac{9}{2} \right] $$\>x=9/2; sqrt(2\*x-5)


           2.00 

Penjelasan: Kuadratkan kedua ruas: 2*x-5 = 4, sehingga x = 9/2.
Pemeriksaan di atas memberi nilai 2 sehingga penyelesaian valid.


Soal 8.3: Selesaikan


$$\frac{x}{x-1}-\frac{1}{x+1}=\frac{2}{x^2-1}$$\>$&solve(x/(x-1)-1/(x+1)=2/(x^2-1),x)


$$\left[  \right] $$Penjelasan: Kalikan dengan (x-1)(x+1): x(x+1)-(x-1)=2 sehingga x^2+1=2
dan x^2=1. Namun x=1 dan x=-1 membuat penyebut nol, sehingga


$$\text{tidak ada penyelesaian (himpunan kosong).}$$Soal 8.4: Selesaikan


$$\frac{1}{5x+20}-\frac{1}{x^2-16}=\frac{3}{x-4}$$\>$&solve(1/(5\*x+20)-1/(x^2-16)=3/(x-4),x)


$$\left[ x=-\frac{69}{14} \right] $$Penjelasan: Kalikan dengan 5(x+4)(x-4): (x-4)-5=15(x+4), yaitu
x-9=15x+60 sehingga -14x=69:


$$x=-\frac{69}{14}\approx-4.93,$$

yang tidak membuat penyebut nol, jadi valid.


Soal 8.5: Selesaikan


$$\frac{x}{x-4}-\frac{4}{x+4}=\frac{32}{x^2-16}$$\>$&solve(x/(x-4)-4/(x+4)=32/(x^2-16),x)


$$\left[  \right] $$Penjelasan: Kalikan dengan (x-4)(x+4): x(x+4)-4(x-4)=32 sehingga
x^2+16=32 dan x^2=16. Nilai x=4 dan x=-4 membuat penyebut nol,
sehingga


$$\text{tidak ada penyelesaian.}$$## 9. Persamaan dan Pertidaksamaan Nilai Mutlak

Materi: Untuk c&gt;0, berlaku


$$|A|=c\iff A=c\ \text{atau}\ A=-c$$$$|A|<c\iff -c<A<c$$$$|A|>c\iff A<-c\ \text{atau}\ A>c$$

Pertidaksamaan diselesaikan dengan fourier_elim() dari Maxima.


Soal 9.1: Selesaikan


$$|x-1|=4$$\>$&solve((x-1)^2=4^2,x)


$$\left[ x=-3 , x=5 \right] $$Penjelasan: |A|=c ekuivalen dengan A^2=c^2 (c&gt;=0), sehingga solve
dipakai pada (x-1)^2=4^2. Hasilnya sama dengan x-1=4 atau x-1=-4:


$$x=5\text{ atau }x=-3.$$Soal 9.2: Selesaikan


$$|3x+2|=1$$\>$&solve((3\*x+2)^2=1^2,x)


$$\left[ x=-\frac{1}{3} , x=-1 \right] $$Penjelasan: |A|=c ekuivalen dengan A^2=c^2 (c&gt;=0), sehingga solve
dipakai pada (3x+2)^2=1^2. Hasilnya sama dengan 3x+2=1 atau 3x+2=-1:


$$x=-\frac13\text{ atau }x=-1.$$Soal 9.3: Selesaikan dan tulis dalam notasi interval


$$|x+8|<9$$\>&fourier\_elim([x+8<9, x+8\>-9], [x])


    
                              [- 17 &lt; x, x &lt; 1]
    

Penjelasan: -9&lt;x+8&lt;9 memberikan -17&lt;x&lt;1. Notasi interval: latex:
(-17,\,1).


Soal 9.4: Selesaikan dan tulis dalam notasi interval latex: |2x+3|\le9


\>&fourier\_elim([2\*x+3<=9, 2\*x+3\>=-9], [x])


    
                   [x = - 6] or [x = 3] or [- 6 &lt; x, x &lt; 3]
    

Penjelasan: -9&lt;=2x+3&lt;=9 memberikan -12&lt;=2x&lt;=6, yaitu -6&lt;=x&lt;=3. Notasi
interval:


$$[-6,\,3].$$Soal 9.5: Selesaikan dan tulis dalam notasi interval


$$|6-4x|\ge8$$\>&fourier\_elim([6-4\*x\>=8], [x])


    
                                   1            1
                            [x = - -] or [x &lt; - -]
                                   2            2
    

\>&fourier\_elim([6-4\*x<=-8], [x])


    
                                   7      7
                              [x = -] or [- &lt; x]
                                   2      2
    

Penjelasan: 6-4x&gt;=8 memberikan x&lt;=-1/2; 6-4x&lt;=-8 memberikan x&gt;=7/2.
Notasi interval:


$$(-\infty,\,-\tfrac12]\cup[\tfrac72,\,\infty).$$Grafik y=|x+8| terhadap garis y=9 untuk soal |x+8|&lt;9:


\>plot2d("abs(x+8)",-20,5,color=blue,thickness=2);

\>plot2d("0\*x+9",-20,5,add=true,color=red):


![images/TugasAplikom3Luthfia25030630093-262.png](images/TugasAplikom3Luthfia25030630093-262.png)

Penjelasan grafik: kurva berbentuk V dengan titik terendah di x=-8.
Bagian V yang berada di bawah garis y=9 terletak pada -17&lt;x&lt;1, sesuai
penyelesaian |x+8|&lt;9.


## 10. Persamaan Kuadrat, Diskriminan, dan Akar Kompleks

Materi: Rumus abc dengan diskriminan D:


$$x=\frac{-b\pm\sqrt{D}}{2a},\quad D=b^2-4ac$$

Jika D&gt;0 ada dua akar real berbeda, D=0 satu akar real (kembar), D&lt;0
dua akar kompleks sekawan.


Soal 10.1: Selesaikan


$$x^2+8x+25=0$$\>$&solve(x^2+8\*x+25=0,x)


$$\left[ x=-3\,i-4 , x=3\,i-4 \right] $$Penjelasan: Diskriminan D=64-100=-36&lt;0, sehingga akarnya kompleks:


$$x=\frac{-8\pm6i}{2}=-4\pm3i.$$Soal 10.2: Selesaikan dengan rumus abc


$$3x^2+6=10x$$\>$&solve(3\*x^2+6=10\*x,x)


$$\left[ x=\frac{5-\sqrt{7}}{3} , x=\frac{\sqrt{7}+5}{3} \right] $$\>(5-sqrt(7))/3, (5+sqrt(7))/3


           0.78 
           2.55 

Penjelasan: Bentuk baku 3x^2-10x+6=0, D=100-72=28:


$$x=\frac{10\pm2\sqrt7}{6}=\frac{5\pm\sqrt7}{3}\approx0.785\text{ atau }2.549.$$Soal 10.3: Selesaikan


$$5x^2+2x=-2$$\>$&solve(5\*x^2+2\*x=-2,x)


$$\left[ x=\frac{-3\,i-1}{5} , x=\frac{3\,i-1}{5} \right] $$Penjelasan: Bentuk baku 5x^2+2x+2=0, D=4-40=-36&lt;0:


$$x=\frac{-2\pm6i}{10}=-\frac15\pm\frac35 i.$$Soal 10.4: Tentukan diskriminan dan jenis akar


$$4x^2=8x+5$$\>a=4; b=-8; c=-5; D=b^2-4\*a\*c


         144.00 

\>$&solve(4\*x^2=8\*x+5,x)


$$\left[ x=\frac{5}{2} , x=-\frac{1}{2} \right] $$Penjelasan: Bentuk baku 4x^2-8x-5=0 dengan


$$D=(-8)^2-4(4)(-5)=64+80=144>0,$$

sehingga ada dua akar real berbeda: x=(8+-12)/8, yaitu 5/2 dan -1/2.


Soal 10.5: Tentukan diskriminan dan jenis akar


$$9x^2+6x+1=0$$\>a=9; b=6; c=1; D=b^2-4\*a\*c


           0.00 

\>$&solve(9\*x^2+6\*x+1=0,x)


$$\left[ x=-\frac{1}{3} \right] $$Penjelasan: D=36-36=0, sehingga hanya ada satu akar real (akar
kembar):


$$9x^2+6x+1=(3x+1)^2=0\Rightarrow x=-\frac13.$$Grafik parabola 3x^2-10x+6 dari soal kedua dan titik potongnya dengan
sumbu x:


\>plot2d("3\*x^2-10\*x+6",-1,4,color=blue,thickness=2);

\>plot2d("0\*x",-1,4,add=true,color=gray):


![images/TugasAplikom3Luthfia25030630093-279.png](images/TugasAplikom3Luthfia25030630093-279.png)

Penjelasan grafik: parabola terbuka ke atas dan memotong sumbu x di
x=0,785 dan x=2,549, sesuai akar-akar yang diperoleh dengan rumus abc.
Titik puncaknya di x=5/3.


## 11. Pembagian Polinomial

Materi: Pembagian polinomial P(x) oleh d(x) menghasilkan hasil bagi
Q(x) dan sisa R(x) sehingga


$$P(x)=d(x)\,Q(x)+R(x)$$

Untuk pembagi (x-c) dapat digunakan pembagian sintetis. Di Maxima
digunakan divide(P,d,x) yang mengembalikan [Q,R].


Soal 11.1: Gunakan pembagian sintetis untuk mencari hasil bagi dan
sisa


$$(2x^4+7x^3+x-12)\div(x+3)$$\>$&divide(2\*x^4+7\*x^3+x-12,x+3,x)


$$\left[ 2\,x^3+x^2-3\,x+10 , -42 \right] $$Penjelasan: Hasil bagi dan sisa:


$$Q(x)=2 x^{3} + x^{2} - 3 x + 10,\quad R(x)=-42.$$

Bentuk P(x)=d(x)Q(x)+R(x) dapat diperiksa dengan expand(): sisanya
tidak nol, jadi (x+3) bukan faktor.


Soal 11.2: Gunakan pembagian sintetis untuk mencari hasil bagi dan
sisa


$$(x^3-7x^2+13x+3)\div(x-2)$$\>$&divide(x^3-7\*x^2+13\*x+3,x-2,x)


$$\left[ x^2-5\,x+3 , 9 \right] $$Penjelasan: Hasil bagi dan sisa:


$$Q(x)=x^{2} - 5 x + 3,\quad R(x)=9.$$

Bentuk P(x)=d(x)Q(x)+R(x) dapat diperiksa dengan expand(): sisanya
tidak nol, jadi (x-2) bukan faktor.


Soal 11.3: Gunakan pembagian sintetis untuk mencari hasil bagi dan
sisa


$$(x^3-2x^2-8)\div(x+2)$$\>$&divide(x^3-2\*x^2-8,x+2,x)


$$\left[ x^2-4\,x+8 , -24 \right] $$Penjelasan: Hasil bagi dan sisa:


$$Q(x)=x^{2} - 4 x + 8,\quad R(x)=-24.$$

Bentuk P(x)=d(x)Q(x)+R(x) dapat diperiksa dengan expand(): sisanya
tidak nol, jadi (x+2) bukan faktor.


Soal 11.4: Gunakan pembagian sintetis untuk mencari hasil bagi dan
sisa


$$(x^3-3x+10)\div(x-2)$$\>$&divide(x^3-3\*x+10,x-2,x)


$$\left[ x^2+2\,x+1 , 12 \right] $$Penjelasan: Hasil bagi dan sisa:


$$Q(x)=x^{2} + 2 x + 1,\quad R(x)=12.$$

Bentuk P(x)=d(x)Q(x)+R(x) dapat diperiksa dengan expand(): sisanya
tidak nol, jadi (x-2) bukan faktor.


Soal 11.5: Gunakan pembagian sintetis untuk mencari hasil bagi dan
sisa


$$(3x^3-x^2+4x-10)\div(x+1)$$\>$&divide(3\*x^3-x^2+4\*x-10,x+1,x)


$$\left[ 3\,x^2-4\,x+8 , -18 \right] $$Penjelasan: Hasil bagi dan sisa:


$$Q(x)=3 x^{2} - 4 x + 8,\quad R(x)=-18.$$

Bentuk P(x)=d(x)Q(x)+R(x) dapat diperiksa dengan expand(): sisanya
tidak nol, jadi (x+1) bukan faktor.


## 12. Teorema Sisa dan Teorema Faktor

Materi: Teorema Sisa: sisa pembagian P(x) oleh (x-c) adalah


$$P(c)$$

Teorema Faktor: (x-c) adalah faktor P(x) jika dan hanya jika


$$P(c)=0,$$

yaitu c adalah nol (akar) P(x). Fungsi dapat didefinisikan secara
simbolik dengan function f(x) &amp;= ... lalu dievaluasi.


Soal 12.1: Periksa apakah (x+1), (x-2), (x+5) merupakan faktor dari


$$f(x)=x^{4} - 6 x^{3} + x^{2} + 24 x - 20$$\>function f(x) &= x^4-6\*x^3+x^2+24\*x-20


    
                           4      3    2
                          x  - 6 x  + x  + 24 x - 20
    

\>$&f(-1), f(2), f(-5)


$$-36$$           0.00 
        1260.00 

\>$&factor(x^4-6\*x^3+x^2+24\*x-20)


$$\left(x-5\right)\,\left(x-2\right)\,\left(x-1\right)\,\left(x+2
 \right)$$Penjelasan: Nilai fungsi di setiap kandidat diberikan di atas. Yang
bernilai nol: 2, sehingga (x-2) adalah faktor (Teorema Faktor).
Faktorisasi lengkap:


$$\left(x - 5\right) \left(x - 2\right) \left(x - 1\right) \left(x + 2\right).$$Soal 12.2: Periksa apakah (x+5), (x+1), (x+3) merupakan faktor dari


$$h(x)=x^{3} - x^{2} - 17 x - 15$$\>function h(x) &= x^3-x^2-17\*x-15


    
                              3    2
                             x  - x  - 17 x - 15
    

\>$&h(-5), h(-1), h(-3)


$$-80$$           0.00 
           0.00 

\>$&factor(x^3-x^2-17\*x-15)


$$\left(x-5\right)\,\left(x+1\right)\,\left(x+3\right)$$Penjelasan: Nilai fungsi di setiap kandidat diberikan di atas. Yang
bernilai nol: -1, -3, sehingga (x+1), (x+3) adalah faktor (Teorema
Faktor). Faktorisasi lengkap:


$$\left(x - 5\right) \left(x + 1\right) \left(x + 3\right).$$Soal 12.3: Periksa apakah (x+6), (x+1), (x-4) merupakan faktor dari


$$f(x)=x^{4} + 8 x^{3} + 5 x^{2} - 38 x + 24$$\>function f(x) &= x^4+8\*x^3+5\*x^2-38\*x+24


    
                          4      3      2
                         x  + 8 x  + 5 x  - 38 x + 24
    

\>$&f(-6), f(-1), f(4)


$$0$$          60.00 
         720.00 

\>$&factor(x^4+8\*x^3+5\*x^2-38\*x+24)


$$\left(x-1\right)^2\,\left(x+4\right)\,\left(x+6\right)$$Penjelasan: Nilai fungsi di setiap kandidat diberikan di atas. Yang
bernilai nol: -6, sehingga (x+6) adalah faktor (Teorema Faktor).
Faktorisasi lengkap:


$$\left(x - 1\right)^{2} \left(x + 4\right) \left(x + 6\right).$$Soal 12.4: Periksa apakah 2, 3, -1 adalah nol dari


$$p(x)=2 x^{3} - 3 x^{2} + x + 6$$\>function p(x) &= 2\*x^3-3\*x^2+x+6


    
                                3      2
                             2 x  - 3 x  + x + 6
    

\>$&p(2), p(3), p(-1)


$$12$$          36.00 
           0.00 

\>$&factor(2\*x^3-3\*x^2+x+6)


$$\left(x+1\right)\,\left(2\,x^2-5\,x+6\right)$$Penjelasan: Nilai fungsi di setiap kandidat diberikan di atas. Yang
bernilai nol: -1, sehingga (x+1) adalah faktor (Teorema Faktor).
Faktorisasi lengkap:


$$\left(x + 1\right) \left(2 x^{2} - 5 x + 6\right).$$Soal 12.5: Periksa apakah 2, 3, -1 adalah nol dari


$$g(x)=x^{4} - 6 x^{3} + 8 x^{2} + 6 x - 9$$\>function g(x) &= x^4-6\*x^3+8\*x^2+6\*x-9


    
                           4      3      2
                          x  - 6 x  + 8 x  + 6 x - 9
    

\>$&g(2), g(3), g(-1)


$$3$$           0.00 
           0.00 

\>$&factor(x^4-6\*x^3+8\*x^2+6\*x-9)


$$\left(x-3\right)^2\,\left(x-1\right)\,\left(x+1\right)$$Penjelasan: Nilai fungsi di setiap kandidat diberikan di atas. Yang
bernilai nol: 3, -1, sehingga (x-3), (x+1) adalah faktor (Teorema
Faktor). Faktorisasi lengkap:


$$\left(x - 3\right)^{2} \left(x - 1\right) \left(x + 1\right).$$Grafik h(x)=x^3-x^2-17x-15 dari soal kedua; nol-nolnya adalah titik
potong dengan sumbu x:


\>plot2d("x^3-x^2-17\*x-15",-5,7,c=-80,d=40,color=blue,thickness=2);

\>plot2d("0\*x",-5,7,add=true,color=gray):


![images/TugasAplikom3Luthfia25030630093-318.png](images/TugasAplikom3Luthfia25030630093-318.png)

Penjelasan grafik: kurva memotong sumbu x di x=-3, x=-1, dan x=5,
sesuai dengan faktor (x+3)(x+1)(x-5). Kurva naik ke kanan atas karena
suku pangkat tertinggi x^3 berkoefisien positif.


## 13. Aplikasi: Bunga Majemuk, Tabungan, dan Notasi Ilmiah

Materi: Bunga majemuk:


$$A=P\left(1+\frac{r}{n}\right)^{nt}$$

Rencana tabungan bulanan:


$$S=P\,\frac{\left(1+\frac{r}{12}\right)^{12t}-1}{r/12}$$

Notasi ilmiah memudahkan perhitungan bilangan yang sangat besar atau
sangat kecil.


Soal 13.1: Uang $3225 diinvestasikan pada bunga 3,1% dimajemukkan
setiap semester. Berapa jumlahnya setelah 4 tahun?


\>P=3225; r=0.031; k=2; tt=4;

\>A=P\*(1+r/k)^(k\*tt)


        3647.28 

\>printf("A = $%.2f",A)


    A = $3647.28

Penjelasan: Banyak periode =2 x 4=8 dengan suku bunga per periode
0,0155:


$$A=3225(1.0155)^8\approx3647.28.$$Soal 13.2: James menabung $250 setiap bulan dengan bunga 5% (majemuk
bulanan) selama 27 tahun. Berapa total tabungannya?


\>P=250; r=0.05; tt=27;

\>S=P\*((1+r/12)^(12\*tt)-1)/(r/12)


      170797.30 

\>printf("S = $%.2f",S)


    S = $170797.30

Penjelasan: Rumus rencana tabungan dengan P=250, r=0,05, t=27:


$$S=250\cdot\frac{(1+0.05/12)^{324}-1}{0.05/12}\approx170797.30.$$Soal 13.3: Berapa setoran bulanan agar terkumpul $120.000 dalam 18
tahun pada bunga 3% (majemuk bulanan)?


\>S=120000; r=0.03; tt=18;

\>P=S\*(r/12)/((1+r/12)^(12\*tt)-1)


         419.67 

\>printf("P = $%.2f",P)


    P = $419.67

Penjelasan: Rumus diselesaikan untuk P:


$$P=\frac{S\,(r/12)}{(1+r/12)^{12t}-1}\approx419.67.$$Soal 13.4: Lamont ingin memiliki $200.000 dalam 40 tahun (umur 30
sampai 70) pada bunga 4,5% (majemuk bulanan). Berapa setoran
bulanannya?


\>S=200000; r=0.045; tt=40;

\>P=S\*(r/12)/((1+r/12)^(12\*tt)-1)


         149.13 

\>printf("P = $%.2f",P)


    P = $149.13

Penjelasan: Dengan rumus yang sama untuk P:


$$P\approx149.13.$$Soal 13.5: Terdapat 51,2 miliar potong sampah pada 76 juta mil jalan.
Berapa rata-rata sampah per mil (notasi ilmiah)?


$$\frac{5.12\times10^{10}}{7.6\times10^{7}}$$\>5.12e10/7.6e7


         673.68 

Penjelasan: Pangkat 10: 10-7=3 dan 5,12/7,6=0,6737, sehingga


$$6.737\times10^{2}\approx674\text{ potong per mil.}$$