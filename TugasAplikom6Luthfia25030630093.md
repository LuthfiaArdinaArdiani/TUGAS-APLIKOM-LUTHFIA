# TugasAplikom6Luthfia25030630093
## Kalkulus dengan EMT

Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma,
* komposisi fungsi)

* 
Limit Fungsi,

* 
Turunan Fungsi,

* 
Integral Tak Tentu,

* 
Integral Tentu dan Aplikasinya,

* 
Barisan dan Deret (kekonvergenan barisan dan deret).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan
di dalam kalkulus, baik secara numerik maupun analitik (eksak).


## Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi
* numerik),

* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi
* simbolik, namun dapat dihitung secara numerik),

* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi
* simbolik murni, tidak dapat dihitung langsung),

* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai
ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


$$f(x)=2x^2+e^{\sin(x)}.$$\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

Perintah f(a) tidak dapat dihitung, karena f adalah fungsi numerik dan
a belum mempunyai nilai. Berikut adalah grafik fungsi f.


\>aspect(1.5); plot2d("f(x)",-3,3):


![images/TugasAplikom6Luthfia25030630093-002.png](images/TugasAplikom6Luthfia25030630093-002.png)

Kurva f selalu bernilai positif, karena 2x^2 &gt;= 0 dan e^{sin x} &gt; 0.


Berikutnya kita definisikan fungsi:


$$g(x)=\frac{\sqrt{x^2-3x}}{x+1}.$$\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

Nilai g(1) tidak real (1-3 &lt; 0 di bawah tanda akar), sehingga tidak
dapat dihitung oleh fungsi numerik. Daerah asal g adalah x &lt;= 0 atau x
&gt;= 3, dengan x tidak sama dengan -1. Agar grafik dapat digambar tanpa
error, didefinisikan fungsi gaman(x) yang bernilai NAN (bukan
bilangan) di luar daerah asal. Titik NAN tidak digambar oleh plot2d.


\>function map gaman(x) ...


      if x^2-3*x<0 || x==-1 then return NAN; endif;
      return sqrt(x^2-3*x)/(x+1);
    endfunction
</pre>
\>gaman(-2), gaman(1), gaman(5)


    -3.16227766017
    NAN
    0.527046276695

\>plot2d("gaman(x)",a=-10,b=10,c=-4,d=4):


![images/TugasAplikom6Luthfia25030630093-004.png](images/TugasAplikom6Luthfia25030630093-004.png)

Grafik g mempunyai asimtot tegak x=-1 dan asimtot datar y=1 (untuk x
menuju tak hingga) serta y=-1 (untuk x menuju minus tak hingga).


\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi

\>h(5) // sama dengan f(g(5))


    2.20920171961

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:


$$h(x)=f(g(x))$$dan


$$u(x)=g(f(x))$$bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


\>function hm(x) := f(gaman(x)) // h(x)=f(g(x)) versi aman

\>function um(x) := gaman(f(x)) // u(x)=g(f(x)) versi aman

\>hm(5), um(5) // sama dengan f(g(5)) dan g(f(5))


    2.20920171961
    0.950898070639

\>plot2d(["f(x)","gaman(x)","hm(x)","um(x)"],a=-5,b=8,c=-3,d=12, ...  
\>     color=[blue,red,green,orange]):


![images/TugasAplikom6Luthfia25030630093-007.png](images/TugasAplikom6Luthfia25030630093-007.png)

Keterangan warna: biru = f(x), merah = g(x), hijau = h(x)=f(g(x)),
oranye = u(x)=g(f(x)). Fungsi h hanya terdefinisi pada daerah asal g,
sedangkan u hanya terdefinisi untuk x dengan f(x) &gt;= 3.


\>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Misalkan kita akan mendefinisikan fungsi


$$f(x) = \begin{cases} x^3 & x>0 \\ x^2 & x\le 0. \end{cases}$$Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik
secara "inline" menggunakan format :=, melainkan didefinisikan sebagai
program. Perhatikan, kata "map" digunakan agar fungsi dapat menerima
vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata
"map" fungsinya hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1)


    1

\>f(-2)


    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/TugasAplikom6Luthfia25030630093-009.png](images/TugasAplikom6Luthfia25030630093-009.png)

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik


$$2\,e^{a}$$\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)


$$2\,e^{e}$$$$30.30852448295852$$\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


![images/TugasAplikom6Luthfia25030630093-013.png](images/TugasAplikom6Luthfia25030630093-013.png)

# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan fungsi-fungsi tersebut dan komposisinya di EMT pada
baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor.
Gambar grafik fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.


Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti
di atas.


## Fungsi Polinomial

\>function f1(x) := x^3-3\*x+1

\>f1(-2), f1(0), f1(1.5)


    -1
    1
    -0.125

\>f1(-2:0.5:2)


    [-1,  2.125,  3,  2.375,  1,  -0.375,  -1,  -0.125,  3]

\>plot2d("f1(x)",-2,2):


![images/TugasAplikom6Luthfia25030630093-014.png](images/TugasAplikom6Luthfia25030630093-014.png)

## Fungsi Rasional

\>function f2(x) := (x^2+1)/(x^2+2)

\>f2(-3), f2(0), f2(2)


    0.909090909091
    0.5
    0.833333333333

\>plot2d("f2(x)",-4,4):


![images/TugasAplikom6Luthfia25030630093-015.png](images/TugasAplikom6Luthfia25030630093-015.png)

## 3. Fungsi Trigonometri

\>function f3(x) := sin(x)\*cos(2\*x)

\>f3(0), f3(pi/4), f3(pi)


    0
    0
    0

\>plot2d("f3(x)",-2\*pi,2\*pi):


![images/TugasAplikom6Luthfia25030630093-016.png](images/TugasAplikom6Luthfia25030630093-016.png)

## Fungsi Eksponensial

\>function f4(x) := exp(-x^2)

\>f4(-1), f4(0), f4(1)


    0.367879441171
    1
    0.367879441171

\>plot2d("f4(x)",-3,3):


![images/TugasAplikom6Luthfia25030630093-017.png](images/TugasAplikom6Luthfia25030630093-017.png)

## Fungsi Akar

\>function f5(x) := sqrt(x^2+1)

\>f5(-2), f5(0), f5(3)


    2.2360679775
    1
    3.16227766017

\>plot2d("f5(x)",-3,3):


![images/TugasAplikom6Luthfia25030630093-018.png](images/TugasAplikom6Luthfia25030630093-018.png)

## Fungsi Logaritma

\>function f6(x) := log(x^2+1)

\>f6(0), f6(1), f6(E)


    0
    0.69314718056
    2.12692801104

\>f6(-2:2)


    [1.60944,  0.693147,  0,  0.693147,  1.60944]

\>plot2d("f6(x)",-4,4):


![images/TugasAplikom6Luthfia25030630093-019.png](images/TugasAplikom6Luthfia25030630093-019.png)

## Komposisi Dua Fungsi

\>function komp1(x) := f1(f4(x))

\>function komp2(x) := f3(f2(x))

\>komp1(-1), komp1(0), komp1(1)


    -0.0538512551465
    -1
    -0.0538512551465

\>komp2(2), komp2(0.5)


    -0.070852354546
    0.23399628599

\>plot2d(["komp1(x)","komp2(x)"],-2,2,color=[blue,red]):


![images/TugasAplikom6Luthfia25030630093-020.png](images/TugasAplikom6Luthfia25030630093-020.png)

## Fungsi Dua variabel

\>function F(x,y) := x^2+y^2

\>F(1,2), F(-1,3)


    5
    10

\>plot3d("F(x,y)",r=3):


![images/TugasAplikom6Luthfia25030630093-021.png](images/TugasAplikom6Luthfia25030630093-021.png)

## Fungsi Trigonometri Dua Variabel

\>function G(x,y) := sin(x)\*cos(y)

\>G(pi/2,0), G(pi/6,pi/3), G(0:0.5:2,1)


    1
    0.25
    [0,  0.259035,  0.454649,  0.538949,  0.491295]

\>plot3d("G(x,y)",r=pi):


![images/TugasAplikom6Luthfia25030630093-022.png](images/TugasAplikom6Luthfia25030630093-022.png)

# Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi
Maxima, yakni "limit". Fungsi "limit" dapat digunakan untuk menghitung
limit fungsi dalam bentuk ekspresi maupun fungsi yang sudah
didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang
nilai atau pada tak hingga (-inf, minf, dan inf). Limit kiri dan limit
kanan juga dapat dihitung, dengan cara memberi opsi "plus" atau
"minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind"
(tak tentu namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan
perhitungan secara lengkap, tidak hanya menampilkan hasilnya saja.


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$$$\lim_{x\rightarrow 3}{\frac{x^3-13\,x^2+51\,x-63}{x^3-4\,x^2-3\,x+
 18}}=-\frac{4}{5}$$Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik
fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-026.png](images/TugasAplikom6Luthfia25030630093-026.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$$$2\,\left(\lim_{x\rightarrow 0}{\frac{x\,\sin x}{1-\cos x}}\right)=4$$Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik
fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-029.png](images/TugasAplikom6Luthfia25030630093-029.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$$$\lim_{h\rightarrow 0}{\frac{\cot \left(7\,h\right)}{\cot \left(5\,h
 \right)}}=\frac{5}{7}$$Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0.
Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-032.png](images/TugasAplikom6Luthfia25030630093-032.png)

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=
 \frac{1}{24}$$Fungsi tersebut tidak terdefinisi di x=8 (bentuk 0/0), tetapi limitnya
ada, yakni 1/24. Pada grafik, titik (8, 1/24) digambar sebagai
lingkaran kosong (lubang).


\>plot2d("((x/8)^(1/3)-1)/(x-8)",0,16); plot2d(8,1/24,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-034.png](images/TugasAplikom6Luthfia25030630093-034.png)

\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$Fungsi ini kontinu di x=0, sehingga limitnya sama dengan nilai
fungsinya, yakni f(0)=-1 (titik penuh). Fungsi ini diskontinu di x=1/2
(asimtot tegak).


\>plot2d("1/(2\*x-1)",a=-2,b=0.45,c=-6,d=2); plot2d(0,-1,\>points,style="o#",\>add):


![images/TugasAplikom6Luthfia25030630093-036.png](images/TugasAplikom6Luthfia25030630093-036.png)

\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$Karena x^2-3x-10=(x-5)(x+2), untuk x tidak sama dengan 5 fungsinya
sama dengan x+2. Grafiknya berupa garis lurus yang berlubang di (5,7).


\>plot2d("(x^2-3\*x-10)/(x-5)",0,10); plot2d(5,7,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-038.png](images/TugasAplikom6Luthfia25030630093-038.png)

\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$Grafik fungsi mendekati garis y=1/2 (garis putus-putus merah) untuk x
yang semakin besar.


\>plot2d("sqrt(x^2+x)-x",0,100); plot2d("0.5+0\*x",0,100,style="--",color=red,\>add):


![images/TugasAplikom6Luthfia25030630093-040.png](images/TugasAplikom6Luthfia25030630093-040.png)

\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$Limit untuk x menuju 1 dari kanan:


\>$showev('limit(abs(x-1)/(x-1),x,1,plus))


$$\lim_{x\downarrow 1}{\frac{\left| x-1\right| }{x-1}}=1$$Limit kiri (-1) tidak sama dengan limit kanan (1), sehingga limit
fungsi di x=1 tidak ada. Grafiknya berupa fungsi tangga dengan
loncatan di x=1.


\>$showev('limit(abs(x-1)/(x-1),x,1))


$$\lim_{x\rightarrow 1}{\frac{\left| x-1\right| }{x-1}}={\it und}$$\>plot2d("abs(x-1)/(x-1)",a=-1,b=3,c=-1.5,d=1.5); plot2d([1,1],[-1,1],\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-044.png](images/TugasAplikom6Luthfia25030630093-044.png)

\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-046.png](images/TugasAplikom6Luthfia25030630093-046.png)

\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$Fungsi tidak terdefinisi di x=0, tetapi limitnya 0, karena sin(x^3)/x
= x^2 . sin(x^3)/x^3 dan sin(x^3)/x^3 menuju 1.


\>plot2d("sin(x^3)/x",-2,2); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-048.png](images/TugasAplikom6Luthfia25030630093-048.png)

\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,2,plus))


$$\lim_{t\downarrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$\>plot2d("x-sqrt(2-x)",0,2):


![images/TugasAplikom6Luthfia25030630093-054.png](images/TugasAplikom6Luthfia25030630093-054.png)

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{2\,x^2-5\,x-3}}=\frac{6}{7}$$Karena x^2-9=(x-3)(x+3) dan 2x^2-5x-3=(x-3)(2x+1), untuk x tidak sama
dengan 3 fungsinya sama dengan (x+3)/(2x+1), sehingga limitnya 6/7.


\>plot2d("(x^2-9)/(2\*x^2-5\*x-3)",0,6); plot2d(3,6/7,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-056.png](images/TugasAplikom6Luthfia25030630093-056.png)

\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$\>plot2d("(1-cos(x))/x",-2\*pi,2\*pi); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-058.png](images/TugasAplikom6Luthfia25030630093-058.png)

\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x
 \right| }}=-1$$Untuk x&gt;0 fungsinya (x+1)/(x-1) dan untuk x&lt;0 fungsinya (1-x)/(-x-1) =
(x-1)/(x+1). Keduanya menuju -1 untuk x menuju 0. Fungsi ini juga
mempunyai asimtot tegak x=-1 dan x=1.


\>plot2d("(x^2+abs(x))/(x^2-abs(x))",a=-0.9,b=0.9,c=-6,d=1); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-060.png](images/TugasAplikom6Luthfia25030630093-060.png)

\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>plot2d("(1+1/x)^x",0,1000):


![images/TugasAplikom6Luthfia25030630093-062.png](images/TugasAplikom6Luthfia25030630093-062.png)

\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$Fungsi (1+x)^(1/x) tidak terdefinisi di x=0, tetapi limitnya e. Titik
(0, e) digambar sebagai lubang.


\>plot2d("(1+x)^(1/x)",-0.9,2); plot2d(0,E,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-065.png](images/TugasAplikom6Luthfia25030630093-065.png)

\>$showev('limit((x/(x+k))^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{x}{x+k}\right)^{x}}=e^ {- k
  }$$\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$Limit ini sama dengan turunan e^x di x=2, yakni e^2 (sekitar 7,389).


\>plot2d("(exp(x)-exp(2))/(x-2)",0,4); plot2d(2,E^2,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-068.png](images/TugasAplikom6Luthfia25030630093-068.png)

\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-0.001,0.001):


![images/TugasAplikom6Luthfia25030630093-071.png](images/TugasAplikom6Luthfia25030630093-071.png)

# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, hitung nilai limit fungsi
tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.


## Fungsi Rasional (bentuk 0/0)

$$L_1(x)=\frac{x^2-4}{x-2}$$\>function L1(x) &= (x^2-4)/(x-2)


    
                                     2
                                    x  - 4
                                    ------
                                    x - 2
    

\>$showev('limit(L1(x),x,2)), $showev('limit(L1(x),x,inf)), $showev('limit(L1(x),x,minf))


$$\lim_{x\rightarrow 2}{\frac{x^2-4}{x-2}}=4$$$$\lim_{x\rightarrow \infty }{\frac{x^2-4}{x-2}}=\infty $$$$\lim_{x\rightarrow  -\infty }{\frac{x^2-4}{x-2}}= -\infty $$\>L1([1.9,1.99,1.999,2.001,2.01,2.1]) // nilai di sekitar x=2 mendekati 4


    [3.9,  3.99,  3.999,  4.001,  4.01,  4.1]

\>plot2d("L1(x)",-4,6); plot2d(2,4,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-076.png](images/TugasAplikom6Luthfia25030630093-076.png)

Grafik berupa garis y=x+2 yang berlubang di (2,4), dan naik/turun
tanpa batas untuk x menuju tak hingga/minus tak hingga.


## Fungsi Trigonometri

$$L_2(x)=\frac{\sin 3x}{x}$$\>function L2(x) &= sin(3\*x)/x


    
                                   sin(3 x)
                                   --------
                                      x
    

\>$showev('limit(L2(x),x,0)), $showev('limit(L2(x),x,inf)), $showev('limit(L2(x),x,pi))


$$\lim_{x\rightarrow 0}{\frac{\sin \left(3\,x\right)}{x}}=3$$$$\lim_{x\rightarrow \infty }{\frac{\sin \left(3\,x\right)}{x}}=0$$$$\lim_{x\rightarrow \pi}{\frac{\sin \left(3\,x\right)}{x}}=0$$\>L2([0.1,0.01,0.001]), L2([100,1000,10000])


    [2.9552,  2.99955,  3]
    [-0.00999756,  0.00021919,  -8.02665e-05]

\>plot2d("L2(x)",-2\*pi,2\*pi); plot2d(0,3,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-081.png](images/TugasAplikom6Luthfia25030630093-081.png)

\>plot2d("L2(x)",1,60); plot2d("0\*x",1,60,style="--",color=red,\>add):


![images/TugasAplikom6Luthfia25030630093-082.png](images/TugasAplikom6Luthfia25030630093-082.png)

Gambar kedua memperlihatkan osilasi yang semakin kecil menuju 0.


## Fungsi Eksponensial (bentuk 1 pangkat tak hingga)

$$L_3(x)=\left(1+\frac{2}{x}\right)^x$$\>function L3(x) &= (1+2/x)^x


    
                                    2     x
                                   (- + 1)
                                    x
    

\>$showev('limit(L3(x),x,inf)), $showev('limit(L3(x),x,0,plus)), $showev('limit(L3(x),x,1))


$$\lim_{x\rightarrow \infty }{\left(\frac{2}{x}+1\right)^{x}}=e^2$$$$\lim_{x\downarrow 0}{\left(\frac{2}{x}+1\right)^{x}}=1$$$$\lim_{x\rightarrow 1}{\left(\frac{2}{x}+1\right)^{x}}=3$$\>L3([10,100,1000,10000]), E^2


    [6.19174,  7.24465,  7.37431,  7.38758]
    7.38905609893

\>plot2d("L3(x)",0.01,100); plot2d("E^2+0\*x",0.01,100,style="--",color=red,\>add); ...  
\>     plot2d(0,1,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-087.png](images/TugasAplikom6Luthfia25030630093-087.png)

## Fungsi Logaritma

$$L_4(x)=x\ln x$$\>function L4(x) &= x\*log(x)


    
                                   x log(x)
    

\>$showev('limit(L4(x),x,0,plus)), $showev('limit(L4(x),x,inf)), $showev('limit(L4(x),x,1))


$$\lim_{x\downarrow 0}{x\,\log x}=0$$$$\lim_{x\rightarrow \infty }{x\,\log x}=\infty $$$$\lim_{x\rightarrow 1}{x\,\log x}=0$$\>L4([0.1,0.01,0.001,0.0001])


    [-0.230259,  -0.0460517,  -0.00690776,  -0.000921034]

\>plot2d("L4(x)",0.0001,2.5); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-092.png](images/TugasAplikom6Luthfia25030630093-092.png)

Fungsi tidak terdefinisi di x=0, tetapi limit kanannya 0.


## Fungsi Akar

$$L_5(x)=\frac{\sqrt{x+4}-2}{x}$$\>function L5(x) &= (sqrt(x+4)-2)/x


    
                               sqrt(x + 4) - 2
                               ---------------
                                      x
    

\>$showev('limit(L5(x),x,0)), $showev('limit(L5(x),x,inf)), $showev('limit(L5(x),x,5))


$$\lim_{x\rightarrow 0}{\frac{\sqrt{x+4}-2}{x}}=\frac{1}{4}$$$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x+4}-2}{x}}=0$$$$\lim_{x\rightarrow 5}{\frac{\sqrt{x+4}-2}{x}}=\frac{1}{5}$$\>L5([-0.01,-0.001,0.001,0.01])


    [0.250156,  0.250016,  0.249984,  0.249844]

\>plot2d("L5(x)",-4,12); plot2d(0,1/4,\>points,style="ow",\>add):


![images/TugasAplikom6Luthfia25030630093-097.png](images/TugasAplikom6Luthfia25030630093-097.png)

Merasionalkan pembilang memberikan L5(x)=1/(sqrt(x+4)+2), sehingga
limit di x=0 adalah 1/4.


## Fungsi Rasional dengan Asimtot

$$L_6(x)=\frac{2x^2+1}{x^2-1}$$\>function L6(x) &= (2\*x^2+1)/(x^2-1)


    
                                      2
                                   2 x  + 1
                                   --------
                                     2
                                    x  - 1
    

\>$showev('limit(L6(x),x,inf)), $showev('limit(L6(x),x,1,plus)), $showev('limit(L6(x),x,1,minus))


$$\lim_{x\rightarrow \infty }{\frac{2\,x^2+1}{x^2-1}}=2$$$$\lim_{x\downarrow 1}{\frac{2\,x^2+1}{x^2-1}}=\infty $$$$\lim_{x\uparrow 1}{\frac{2\,x^2+1}{x^2-1}}= -\infty $$\>plot2d("L6(x)",a=-5,b=5,c=-10,d=10); plot2d("2+0\*x",-5,5,style="--",color=red,\>add):


![images/TugasAplikom6Luthfia25030630093-102.png](images/TugasAplikom6Luthfia25030630093-102.png)

Asimtot datar y=2 (garis merah) dan asimtot tegak x=1 serta x=-1.


# Turunan Fungsi

Definisi turunan:


$$f'(x) = \lim_{h\to 0} \frac{f(x+h)-f(x)}{h}$$Berikut adalah contoh-contoh menentukan turunan fungsi dengan
menggunakan definisi turunan (limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan


$$2\,h\,x+h^2$$\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan


$$2\,x+h$$\>$limit(q,h,0) // nilai limit sebagai turunan


$$2\,x$$\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$Penjelasan (n bilangan asli). Menurut teorema binomial,


$$(x+h)^n=x^n+\binom{n}{1}x^{n-1}h+\binom{n}{2}x^{n-2}h^2+\cdots+h^n.$$Akibatnya


$$\frac{(x+h)^n-x^n}{h}=nx^{n-1}+\binom{n}{2}x^{n-2}h+\cdots+h^{n-1}.$$Semua suku setelah suku pertama memuat faktor h, sehingga menuju 0
untuk h menuju 0. Jadi limitnya n x^(n-1), yakni turunan x^n adalah n
x^(n-1). (Untuk n real sebarang rumus yang sama tetap berlaku, dan
dapat dibuktikan dengan menulis x^n = e^(n ln x).) Berikut pemeriksaan
dengan Maxima untuk n=5.


\>$expand(((x+h)^5-x^5)/h), $limit(%,h,0)


$$5\,x^4+10\,h\,x^3+10\,h^2\,x^2+5\,h^3\,x+h^4$$$$5\,x^4$$\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos 
 x$$Penjelasan. Dengan rumus jumlah dua sudut, sin(x+h) = sin x cos h +
cos x sin h, sehingga


$$\frac{\sin(x+h)-\sin x}{h}=\sin x\cdot\frac{\cos h-1}{h}+\cos x\cdot\frac{\sin h}{h}.$$Karena


$$\lim_{h\to 0}\frac{\cos h-1}{h}=0 \quad\text{dan}\quad \lim_{h\to 0}\frac{\sin h}{h}=1,$$maka limitnya sin x . 0 + cos x . 1 = cos x. Jadi turunan sin x adalah
cos x. Pemeriksaan dengan Maxima:


\>$trigexpand(sin(x+h))-sin(x), $limit((cos(h)-1)/h,h,0), $limit(sin(h)/h,h,0)


$$\cos h\,\sin x-\sin x+\sin h\,\cos x$$$$0$$$$1$$\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=
 \frac{1}{x}$$Penjelasan (x&gt;0, log adalah logaritma natural). Dengan sifat log a -
log b = log(a/b) dan k log a = log(a^k),


$$\frac{\log(x+h)-\log x}{h}=\frac{1}{h}\log\left(1+\frac{h}{x}\right)=\frac{1}{x}\log\left(1+\frac{h}{x}\right)^{x/h}.$$Misalkan u = h/x. Untuk h menuju 0, u juga menuju 0, dan menurut hasil
limit pada bagian sebelumnya (1+u)^(1/u) menuju e. Karena log kontinu,


$$\lim_{h\to 0}\frac{\log(x+h)-\log x}{h}=\frac{1}{x}\log e=\frac{1}{x}.$$Pemeriksaan dengan Maxima:


\>$limit((1+u)^(1/u),u,0)


$$e$$\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$\>&declare(x,noninteger);

\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


$$\lim_{h\rightarrow 0}{\frac{e^{x+h}-e^{x}}{h}}=e^{x}$$Tanpa perintah declare(x,noninteger) di atas, Maxima dapat memberikan
hasil yang tidak tepat untuk limit


$$\lim_{h\to 0}\frac{e^{x+h}-e^x}{h}.$$Oleh karena itu diperlukan trik khusus agar hasilnya benar, yakni
memfaktorkan e^x keluar dari pembilang.


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$showev('factor(E^(x+h)-E^x))


$${\it factor}\left(e^{x+h}-e^{x}\right)=\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


$$\lim_{x\rightarrow 0}{x^{x}}=1$$Berikut adalah kurva


$$y=x^x.$$Kurva didefinisikan untuk x&gt;0. Nilainya menuju 1 untuk x menuju 0 dari
kanan dan mencapai minimum di x=1/e.


\>plot2d("x^x",0.001,2); plot2d(0,1,\>points,style="ow",\>add); plot2d(1/E,(1/E)^(1/E),\>points,\>add):


![images/TugasAplikom6Luthfia25030630093-131.png](images/TugasAplikom6Luthfia25030630093-131.png)

\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=
 {\it infinity}$$Di sini Maxima juga bermasalah terkait limit:


$$\lim_{h\to 0} \frac{(x+h)^{x+h}-x^x}{h}.$$Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$Penjelasan. Untuk x&gt;0 tulis y = x^x, lalu ambil logaritma natural
kedua ruas: log y = x log x. Turunkan kedua ruas terhadap x
(diferensiasi implisit):


$$\frac{y'}{y}=\log x+x\cdot\frac{1}{x}=\log x+1 \;\Longrightarrow\; y'=x^x(\log x+1).$$Cara lain: x^x = e^(x log x), sehingga menurut aturan rantai (e^u)' =
e^u . u' dengan u = x log x dan u' = log x + 1. Hasilnya sama dengan
hasil limit di atas. Pemeriksaan dengan perintah diff Maxima:


\>$diff(x^x,x)


$$x^{x}\,\left(\log x+1\right)$$\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                            [kind(x, noninteger)]
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$Penjelasan (-1&lt;x&lt;1). Misalkan y = arcsin x, maka sin y = x dengan
-pi/2 &lt; y &lt; pi/2. Turunkan secara implisit terhadap x: cos y . y' = 1,
sehingga y' = 1/cos y. Dari identitas trigonometri sin^2 y + cos^2 y =
1 dan cos y &gt; 0 pada selang tersebut, diperoleh


$$\cos y=\sqrt{1-\sin^2 y}=\sqrt{1-x^2}\;\Longrightarrow\;\frac{d}{dx}\arcsin x=\frac{1}{\sqrt{1-x^2}}.$$Secara limit: misalkan k = arcsin(x+h) - arcsin x, maka h = sin(y+k) -
sin y, dan k menuju 0 jika h menuju 0, sehingga hasil bagi selisihnya
adalah kebalikan dari (sin(y+k)-sin y)/k yang menuju cos y.
Pemeriksaan dengan Maxima:


\>$diff(asin(x),x)


$$\frac{1}{\sqrt{1-x^2}}$$\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=
 \frac{1}{\cos ^2x}$$Penjelasan. Dengan identitas tan a - tan b = sin(a-b)/(cos a cos b)
(diperoleh dari rumus selisih dua sudut sinus),


$$\frac{\tan(x+h)-\tan x}{h}=\frac{\sin h}{h}\cdot\frac{1}{\cos(x+h)\cos x}.$$Untuk h menuju 0, sin(h)/h menuju 1 dan cos(x+h) menuju cos x,
sehingga


$$\lim_{h\to 0}\frac{\tan(x+h)-\tan x}{h}=\frac{1}{\cos^2x}=\sec^2x=1+\tan^2x.$$Pemeriksaan identitas dan turunan dengan Maxima:


\>$trigsimp(tan(x+h)-tan(x)-sin(h)/(cos(x+h)\*cos(x))), $trigsimp(diff(tan(x),x))


$$\frac{\cos x\,\sin \left(x+h\right)-\sin x\,\cos \left(x+h\right)-
 \sin h}{\cos x\,\cos \left(x+h\right)}$$$$\frac{1}{\cos ^2x}$$\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$Hasilnya adalah cosh(x), karena


$$\frac{e^x+e^{-x}}{2}=\cosh(x).$$\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom6Luthfia25030630093-147.png](images/TugasAplikom6Luthfia25030630093-147.png)

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Perbedaan diff dan diffc:


* 
diff(f,x) menghitung turunan secara numerik dengan rumus selisih
* (beda hingga) di sekitar x, misalnya (f(x+h)-f(x-h))/(2h) untuk h
* kecil. Hasilnya terpengaruh galat pemotongan (h tidak nol) dan galat
* pembulatan (pengurangan dua bilangan yang hampir sama).

* 
diffc(f,x) menghitung turunan dengan metode langkah kompleks
* (complex step), yakni f'(x) kira-kira sama dengan Im(f(x+ih))/h. Tidak
* ada pengurangan dua bilangan yang hampir sama, sehingga h dapat dibuat
* sangat kecil dan hasilnya jauh lebih akurat. Syaratnya, fungsi harus
* dapat dihitung untuk bilangan kompleks.


Pada contoh ini fungsi berosilasi sangat cepat di sekitar x=3
(turunannya besar), sehingga diff memberikan 1198,33 sedangkan diffc
memberikan 1198,7286..., yang sama dengan nilai eksak dari Maxima di
bawah ini.


\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3
 \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3
 \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+
 7.0\right) , x=3.0\right)=1198.728637211748$$\>plot2d(f,0,3.1):


![images/TugasAplikom6Luthfia25030630093-151.png](images/TugasAplikom6Luthfia25030630093-151.png)

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)


$$f\left(1\right)=5\,\cos 2-2\,\sin 2$$$$-3.899329036387075$$$$f\left(2\right)=5\,\cos 4-4\,\sin 4$$$$-0.2410081230863468$$\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


![images/TugasAplikom6Luthfia25030630093-156.png](images/TugasAplikom6Luthfia25030630093-156.png)

Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada
saat grafik fungsinya mencapai titik "puncak" tersebut: di setiap
titik puncak (maksimum/minimum lokal) kurva merah f'(x) memotong
sumbu-x, yakni f'(x)=0.


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, tentukan turunannya dengan
menggunakan definisi turunan (limit), menggunakan perintah diff, dan
secara manual (langkah demi langkah yang dihitung dengan Maxima)
seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi
turunannya pada sumbu koordinat yang sama.


## Fungsi polinomial

$$d_1(x)=x^3-2x$$\>function d1(x) &= x^3-2\*x


    
                                    3
                                   x  - 2 x
    

\>$showev('limit((d1(x+h)-d1(x))/h,h,0)) // (a) definisi limit


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3-2\,\left(x+h
 \right)+2\,x}{h}}=3\,x^2-2$$\>function dd1(x) &= diff(d1(x),x); $dd1(x) // (b) diff Maxima


$$3\,x^2-2$$\>diff(d1,2), diffc(d1,2), dd1(2) // (b) numerik di x=2


    10
    10
    10

\>p1 &= expand(d1(x+h)-d1(x)); $p1 // (c) pembilang dijabarkan


$$3\,h\,x^2+3\,h^2\,x+h^3-2\,h$$\>q1 &= ratsimp(p1/h); $q1 // dibagi h dan disederhanakan


$$3\,x^2+3\,h\,x+h^2-2$$\>$limit(q1,h,0) // limit untuk h menuju 0


$$3\,x^2-2$$\>plot2d(["d1(x)","dd1(x)"],-2,2,color=[blue,red]):


![images/TugasAplikom6Luthfia25030630093-163.png](images/TugasAplikom6Luthfia25030630093-163.png)

Turunan bernilai nol di x = -sqrt(2/3) dan x = sqrt(2/3), yakni di
titik maksimum dan minimum lokal d1.


## Fungsi Rasional

$$d_2(x)=\frac{1}{x^2+1}$$\>function d2(x) &= 1/(x^2+1)


    
                                      1
                                    ------
                                     2
                                    x  + 1
    

\>$showev('limit((d2(x+h)-d2(x))/h,h,0)) // (a)


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{\left(x+h\right)^2+1}-\frac{1
 }{x^2+1}}{h}}=-\frac{2\,x}{x^4+2\,x^2+1}$$\>function dd2(x) &= diff(d2(x),x); $dd2(x) // (b)


$$-\frac{2\,x}{\left(x^2+1\right)^2}$$\>diff(d2,1), diffc(d2,1), dd2(1)


    -0.5
    -0.5
    -0.5

\>p2 &= ratsimp(d2(x+h)-d2(x)); $p2 // (c) samakan penyebut


$$\frac{-2\,h\,x-h^2}{x^4+2\,h\,x^3+\left(h^2+2\right)\,x^2+2\,h\,x+h
 ^2+1}$$\>q2 &= ratsimp(p2/h); $q2


$$\frac{-2\,x-h}{x^4+2\,h\,x^3+\left(h^2+2\right)\,x^2+2\,h\,x+h^2+1}$$\>$limit(q2,h,0)


$$-\frac{2\,x}{x^4+2\,x^2+1}$$\>plot2d(["d2(x)","dd2(x)"],-4,4,color=[blue,red]):


![images/TugasAplikom6Luthfia25030630093-170.png](images/TugasAplikom6Luthfia25030630093-170.png)

## Fungsi Trigonometri

$$d_3(x)=\cos 2x$$\>function d3(x) &= cos(2\*x)


    
                                   cos(2 x)
    

\>$showev('limit((d3(x+h)-d3(x))/h,h,0)) // (a)


$$\lim_{h\rightarrow 0}{\frac{\cos \left(2\,\left(x+h\right)\right)-
 \cos \left(2\,x\right)}{h}}=-4\,\cos x\,\sin x$$\>function dd3(x) &= diff(d3(x),x); $dd3(x) // (b)


$$-2\,\sin \left(2\,x\right)$$\>diff(d3,pi/6), diffc(d3,pi/6), dd3(pi/6)


    -1.73205080757
    -1.73205080757
    -1.73205080757

Gunakan rumus jumlah dua sudut cos(2x+2h) = cos 2x cos 2h - sin 2x sin
2h, lalu dua limit dasar.


\>p3 &= cos(2\*x)\*cos(2\*h)-sin(2\*x)\*sin(2\*h)-cos(2\*x); $p3


$$-\sin \left(2\,h\right)\,\sin \left(2\,x\right)+\cos \left(2\,h
 \right)\,\cos \left(2\,x\right)-\cos \left(2\,x\right)$$\>$limit((cos(2\*h)-1)/h,h,0), $limit(sin(2\*h)/h,h,0)


$$0$$$$2$$\>$limit(p3/h,h,0)


$$-2\,\sin \left(2\,x\right)$$\>plot2d(["d3(x)","dd3(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom6Luthfia25030630093-178.png](images/TugasAplikom6Luthfia25030630093-178.png)

## Fungsi Eksponensial

$$d_4(x)=e^{3x}$$\>function d4(x) &= E^(3\*x)


    
                                      3 x
                                     E
    

\>$showev('limit(factor((d4(x+h)-d4(x))/h),h,0)) // (a)


$$\left(\lim_{h\rightarrow 0}{\frac{\left(e^{h}-1\right)\,\left(e^{2
 \,h}+e^{h}+1\right)}{h}}\right)\,e^{3\,x}=3\,e^{3\,x}$$\>function dd4(x) &= diff(d4(x),x); $dd4(x) // (b)


$$3\,e^{3\,x}$$\>diff(d4,0.5), diffc(d4,0.5), dd4(0.5)


    13.445067211
    13.445067211
    13.445067211

\>p4 &= factor(d4(x+h)-d4(x)); $p4 // (c) faktorkan e^(3x)


$$\left(e^{h}-1\right)\,\left(e^{2\,h}+e^{h}+1\right)\,e^{3\,x}$$\>$limit((E^(3\*h)-1)/h,h,0) // limit dasar


$$3$$\>$limit((E^(3\*h)-1)/h,h,0)\*E^(3\*x) // turunan = 3 e^(3x)


$$3\,e^{3\,x}$$\>plot2d(["d4(x)","dd4(x)"],-1.5,1,color=[blue,red]):


![images/TugasAplikom6Luthfia25030630093-185.png](images/TugasAplikom6Luthfia25030630093-185.png)

Grafik turunan (merah) selalu tiga kali grafik fungsinya (biru).


## Fungsi Akar

$$d_5(x)=\sqrt{x}$$\>function d5(x) &= sqrt(x)


    
                                   sqrt(x)
    

\>$showev('limit((d5(x+h)-d5(x))/h,h,0)) // (a)


$$\lim_{h\rightarrow 0}{\frac{\sqrt{x+h}-\sqrt{x}}{h}}=\frac{1}{2\,
 \sqrt{x}}$$\>function dd5(x) &= diff(d5(x),x); $dd5(x) // (b)


$$\frac{1}{2\,\sqrt{x}}$$\>diff(d5,4), diffc(d5,4), dd5(4)


    0.25
    0.25
    0.25

Kalikan pembilang dan penyebut dengan bentuk sekawan
sqrt(x+h)+sqrt(x).


\>num5 &= expand((sqrt(x+h)-sqrt(x))\*(sqrt(x+h)+sqrt(x))); &num5


    
                                      h
    

\>q5 &= num5/(h\*(sqrt(x+h)+sqrt(x))); $q5


$$\frac{1}{\sqrt{x+h}+\sqrt{x}}$$\>$limit(q5,h,0)


$$\frac{1}{2\,\sqrt{x}}$$\>plot2d(["d5(x)","dd5(x)"],a=0.01,b=4,c=0,d=3,color=[blue,red]):


![images/TugasAplikom6Luthfia25030630093-191.png](images/TugasAplikom6Luthfia25030630093-191.png)

## Fungsi Hasil Kali (aturan perkalian)

$$d_6(x)=x^2\sin x$$\>function d6(x) &= x^2\*sin(x)


    
                                   2
                                  x  sin(x)
    

\>$showev('limit((d6(x+h)-d6(x))/h,h,0)) // (a)


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2\,\sin \left(x+h
 \right)-x^2\,\sin x}{h}}=2\,x\,\sin x+x^2\,\cos x$$\>function dd6(x) &= diff(d6(x),x); $dd6(x) // (b)


$$2\,x\,\sin x+x^2\,\cos x$$\>diff(d6,1), diffc(d6,1), dd6(1)


    2.22324427549
    2.22324427548
    2.22324427548

Aturan perkalian: (uv)' = u'v + uv' dengan u=x^2 dan v=sin x.


\>$diff(x^2,x)\*sin(x)+x^2\*diff(sin(x),x)


$$2\,x\,\sin x+x^2\,\cos x$$\>plot2d(["d6(x)","dd6(x)"],-2\*pi,2\*pi,color=[blue,red]):


![images/TugasAplikom6Luthfia25030630093-196.png](images/TugasAplikom6Luthfia25030630093-196.png)

# Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu
maupun integral tentu. Untuk integral tak tentu (simbolik) sudah tentu
EMT menggunakan Maxima, sedangkan untuk perhitungan integral tentu EMT
sudah menyediakan beberapa fungsi yang mengimplementasikan algoritma
kuadratur (perhitungan integral tentu menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan
menggunakan Teorema Dasar Kalkulus:


$$\int_a^b f(x)\ dx = F(b)-F(a), \quad \text{ dengan  } F'(x) = f(x).$$Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat
digunakan untuk menentukan, baik integral tentu maupun tak tentu (jika
fungsinya memiliki antiderivatif). Untuk perhitungan integral tentu
fungsi integrate menggunakan metode numerik (kecuali fungsinya tidak
integrabel, kita tidak akan menggunakan metode ini).


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>plot2d("sin(x)",0,2\*pi):


![images/TugasAplikom6Luthfia25030630093-203.png](images/TugasAplikom6Luthfia25030630093-203.png)

\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7
 }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(
 2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1
 \right)\,\cos a$$\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral
lain.


$$erf(x) = \int \frac{e^{-x^2}}{\sqrt{\pi}} \ dx.$$Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung
integral tentu fungsi tersebut jika semua batasnya berhingga. Dalam
hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}$$\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/TugasAplikom6Luthfia25030630093-214.png](images/TugasAplikom6Luthfia25030630093-214.png)

Integral tentu


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}$$dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah
kurva y=f(x) tersebut. Langkah-langkahnya adalah sebagai berikut.


\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x

\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Hasilnya adalah:


$$\int_{0}^{\pi}{e^ {- x^2 }\;dx}=0.8362196102528469$$Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1)
dan jumlah nilai-nilai f(x) untuk x = 0.1, 0.2, 0.3, ..., 3.2.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Untuk mendapatkan nilai integral tentu yang mendekati nilai
sebenarnya, lebar sub-intervalnya dapat diperkecil lagi, sehingga
daerah di bawah kurva tertutup semuanya, misalnya dapat digunakan
lebar subinterval 0.001. Berikut percobaannya.


\>x=0:0.001:pi-0.001; 0.001\*sum(f(x+0.001)) // jumlah Riemann kanan, lebar 0.001


    0.885719054393

\>x=0:0.001:pi-0.001; 0.001\*sum(f(x)) // jumlah Riemann kiri, lebar 0.001


    0.886719002477

\>integrate("exp(-x^2)",0,pi) // nilai integral numerik (kuadratur Gauss adaptif)


    0.886219059173

\>&float(sqrt(%pi)/2\*erf(%pi)) // nilai acuan dari fungsi galat erf


    
                              0.8862190591728526
    

Dengan lebar 0.1 jumlah Riemann kanan bernilai 0,8362 (terlalu kecil,
karena f turun). Dengan lebar 0.001 jumlah kanan dan kiri bernilai
sekitar 0,88572 dan 0,88672. Rata-rata keduanya (aturan trapesium)
sangat dekat dengan nilai sebenarnya 0,886207...


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut
untuk batas-batas yang berhingga, namun integral tersebut dapat
dihitung secara eksak jika batas-batasnya tak hingga. Ini adalah salah
satu keajaiban di dalam matematika, yang terbatas tidak dapat dihitung
secara eksak, namun yang tak hingga malah dapat dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Bukti kebenaran hasil di atas. Misalkan


$$I=\int_0^\infty e^{-x^2}\,dx=\int_0^\infty e^{-y^2}\,dy.$$Kalikan kedua bentuk tersebut, maka diperoleh integral lipat dua pada
kuadran pertama:


$$I^2=\int_0^\infty\!\!\int_0^\infty e^{-(x^2+y^2)}\,dx\,dy.$$Dengan koordinat kutub x = r cos t, y = r sin t, dx dy = r dr dt, dan
kuadran pertama berarti 0 &lt;= t &lt;= pi/2, 0 &lt;= r &lt; tak hingga:


$$I^2=\int_0^{\pi/2}\!\!\int_0^\infty e^{-r^2}\,r\,dr\,dt=\int_0^{\pi/2}\left[-\tfrac12e^{-r^2}\right]_0^\infty dt=\int_0^{\pi/2}\tfrac12\,dt=\frac{\pi}{4}.$$Karena I &gt; 0, maka I = sqrt(pi)/2. Langkah-langkah ini dapat diperiksa
dengan Maxima dan secara numerik dengan EMT.


\>$showev('integrate(E^(-r^2)\*r,r,0,inf))


$$\int_{0}^{\infty }{r\,e^ {- r^2 }\;dr}=\frac{1}{2}$$\>$showev('integrate(integrate(E^(-r^2)\*r,r,0,inf),s,0,%pi/2)), $sqrt(rhs(%))


$$\frac{\pi}{4}=\frac{\pi}{4}$$$$\frac{\sqrt{\pi}}{2}$$\>integrate("exp(-x^2)",0,10), sqrt(pi)/2 // batas 10 sudah praktis tak hingga


    0.886226925453
    0.886226925453

Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif,
sehingga integral tentunya hanya dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))


$$\int_{0}^{1}{x^{x}\;dx}=\int_{0}^{1}{x^{x}\;dx}$$\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


![images/TugasAplikom6Luthfia25030630093-225.png](images/TugasAplikom6Luthfia25030630093-225.png)

Maxima gagal menghitung integral tentu tersebut secara langsung
menggunakan perintah integrate. Berikut kita lakukan seperti contoh
sebelumnya untuk mendapat hasil atau pendekatan nilai integral tentu
tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


$$\int_{0}^{1}{x^{x}\;dx}=0.7834935879025506$$Apakah hasil tersebut cukup baik? Perhatikan gambarnya: persegi
panjang menggunakan nilai di ujung kanan setiap subinterval, sehingga
ada sedikit kelebihan/kekurangan luas. Bandingkan dengan nilai numerik
EMT berikut.


\>integrate("x^x",0,1), romberg("x^x",0.0000001,1)


    0.783430510712
    0.783430410714

Hasil hampiran 0,78349 hanya berbeda sekitar 6e-5 dari nilai 0,783431,
jadi sudah cukup baik untuk lebar 0.01.


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$# Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva


![images/TugasAplikom6Luthfia25030630093-228.png](images/TugasAplikom6Luthfia25030630093-228.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara
analitik.


\>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} , x=0
  \right] $$\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=
 0.07581917135421037$$## Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva
tersebut.


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t))$$dengan


$$r(t) = 1 + \dfrac{\sin(3t)}{2},\quad 0\le t\le 2\pi.$$\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu


![images/TugasAplikom6Luthfia25030630093-234.png](images/TugasAplikom6Luthfia25030630093-234.png)

\>&kill(t)


    
                                     done
    

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)


$$r\left(t\right)=\frac{\sin \left(3\,t\right)}{2}+1$$\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=\cos t\,\left(\frac{\sin \left(3\,t\right)}{
 2}+1\right)$$\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=\sin t\,\left(\frac{\sin \left(3\,t\right)}{
 2}+1\right)$$\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


$${\it ds}\left(t\right)=\frac{\sqrt{4\,\cos \left(6\,t\right)+4\,
 \sin \left(3\,t\right)+9}}{2}$$\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


$$\frac{\int_{0}^{2\,\pi}{\sqrt{4\,\cos \left(6\,x\right)+4\,\sin 
 \left(3\,x\right)+9}\;dx}}{2}$$Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara umerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    9.0749467823

Luas daerah di dalam kurva kutub r=r(t) adalah


$$L=\frac12\int_0^{2\pi} r(t)^2\,dt.$$\>$showev('integrate(r(t)^2/2,t,0,2\*%pi)), $float(rhs(%))


$$\frac{\int_{0}^{2\,\pi}{\left(\frac{\sin \left(3\,t\right)}{2}+1
 \right)^2\;dt}}{2}=\frac{9\,\pi}{8}$$$$3.534291735288517$$\>integrate("(1+sin(3\*x)/2)^2/2",0,2\*pi) // pemeriksaan numerik


    3.53429173529

Jadi panjang kurva sekitar 9,0749 dan luas daerah di dalamnya 9pi/8.


Spiral Logaritmik


$$x=e^{ax}\cos x,\ y=e^{ax}\sin x.$$\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):


![images/TugasAplikom6Luthfia25030630093-244.png](images/TugasAplikom6Luthfia25030630093-244.png)

\>&kill(a) // hapus expresi a


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=e^{a\,t}\,\cos t$$\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=e^{a\,t}\,\sin t$$\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)


$${\it df}\left(t\right)=\sqrt{a^2+1}\,e^{a\,t}$$\>&assume(a\>0); S &=integrate(df(t),t,0,2\*%pi); $S // panjang kurva (spiral), dengan asumsi a\>0


$$\sqrt{a^2+1}\,\left(\frac{e^{2\,\pi\,a}}{a}-\frac{1}{a}\right)$$\>S(a=0.1) // Panjang kurva untuk a=0.1


    8.78817491636

Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Penyelesaian. Lingkaran berjari-jari r dapat dinyatakan secara
parametrik x = r cos t, y = r sin t, 0 &lt;= t &lt;= 2pi. Panjang kurvanya


$$K=\int_0^{2\pi}\sqrt{x'(t)^2+y'(t)^2}\,dt=\int_0^{2\pi}\sqrt{r^2\sin^2t+r^2\cos^2t}\,dt=\int_0^{2\pi} r\,dt=2\pi r.$$\>&assume(r\>0); xl &= r\*cos(t); yl &= r\*sin(t);

\>dsl &= trigsimp(sqrt(diff(xl,t)^2+diff(yl,t)^2)); $dsl // elemen panjang busur

\>$showev('integrate(dsl,t,0,2\*%pi)) // keliling lingkaran


$$2\,\pi\,r=2\,\pi\,r$$\>&forget(r\>0);

\>integrate("3+0\*x",0,2\*pi), 2\*pi\*3 // pemeriksaan numerik untuk r=3


    18.8495559215
    18.8495559215

\>t=linspace(0,2\*pi,1000); xs=3\*cos(t); ys=3\*sin(t); ...  
\>   i=1:cols(t)-1; sum(sqrt((xs[i+1]-xs[i])^2+(ys[i+1]-ys[i])^2)) // panjang poligon 999 sisi


    18.8495249153

Panjang poligon yang menghampiri lingkaran r=3 mendekati 6pi =
18,8496.


Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):


![images/TugasAplikom6Luthfia25030630093-251.png](images/TugasAplikom6Luthfia25030630093-251.png)

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5
 }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


![images/TugasAplikom6Luthfia25030630093-254.png](images/TugasAplikom6Luthfia25030630093-254.png)

Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang
ruas-ruas garis yang menghubungkan titik-titik pada parabola tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk
mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda
ulangi perhitungannya dengan nilai-nilai tersebut.


\>for dx=[0.1,0.05,0.01,0.001]; x=-1:dx:1; y=x^2; i=1:cols(x)-1; ...  
\>     dx|sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2)), end;


    [0.1,  2.95639]
    [0.05,  2.95751]
    [0.01,  2.95787]
    [0.001,  2.95789]

Semakin kecil jarak antartitik, hampirannya semakin mendekati nilai
eksak 2,957885715...


## Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan
koordinat Kartesius. Kita akan hitung panjang kurva dengan persamaan
implisit:


$$x^3+y^3-3xy=0.$$\>z &= x^3+y^3-3\*x\*y; $z


$$y^3-3\,x\,y+x^3$$\>plot2d(z,r=2,level=0,n=100):


![images/TugasAplikom6Luthfia25030630093-257.png](images/TugasAplikom6Luthfia25030630093-257.png)

Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


![images/TugasAplikom6Luthfia25030630093-258.png](images/TugasAplikom6Luthfia25030630093-258.png)

Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


$$l^3\,x^3+x^3-3\,l\,x^2$$$$\left[ x=\frac{3\,l}{l^3+1} , x=0 \right] $$Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan
Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


$$f\left(l\right)=\frac{3\,l}{l^3+1}$$Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat,
bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni x=f(l) dan
y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


![images/TugasAplikom6Luthfia25030630093-262.png](images/TugasAplikom6Luthfia25030630093-262.png)

Elemen panjang kurva adalah:


$$ds=\sqrt{f'(l)^2+(lf'(l)+f(l))^2}.$$\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)


$${\it ds}\left(l\right)=\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+
 36\,l^2+9}}{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}$$\>$integrate(ds(l),l,0,1)


$$\int_{0}^{1}{\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+36\,l^2+9}
 }{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}\;dl}$$Integral tersebut tidak dapat dihitung secara eksak menggunakan
Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari
0 sampai 1, kemudian hasilnya dikalikan 2.


\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y
dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan
fungsi yang diberikan.


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya


    2.95788571509

Bandingkan dengan nilai eksak di atas.


\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


    4.91748872168

Kita hitung panjang spiral Archimides berikut ini dengan fungsi
tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/TugasAplikom6Luthfia25030630093-266.png](images/TugasAplikom6Luthfia25030630093-266.png)

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk
perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas


$$\sqrt{\left(\cos x-x\,\sin x\right)^2+\left(\sin x+x\,\cos x\right)
 ^2}$$\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


$$\sqrt{x^2+1}$$$$\frac{{\rm asinh}\; \left(2\,\pi\right)+2\,\pi\,\sqrt{4\,\pi^2+1}}{
 2}$$    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):


![images/TugasAplikom6Luthfia25030630093-270.png](images/TugasAplikom6Luthfia25030630093-270.png)

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol


$$3\,x\,\sqrt{9\,x^2+4}$$\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


$$3\,\int_{0}^{\frac{1}{\sqrt{3}}}{x\,\sqrt{9\,x^2+4}\;dx}=3\,\left(
 \frac{7^{\frac{3}{2}}}{27}-\frac{8}{27}\right)$$$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\,x^2+4.0}\;dx}=
 2.337835372767141$$## Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu
titik pada lingkaran yang berputar ke kanan pada permukaan datar.
Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat
lingkaran pada saat t adalah:


$$(rt,r).$$Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan
posisinya pada saat t adalah:


$$(r(t-\sin(t)),r(1-\cos(t))).$$Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran
ketika t=0, t=pi/2, t=r*pi.


\>x &= r\*(t-sin(t))


    
                                r (t - sin(t))
    

\>y &= r\*(1-cos(t))


    
                                r (1 - cos(t))
    

Berikut kita gambar sikloid untuk r=1.


\>&kill(x); &kill(y)


    
                                     done
    

\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...  
\>     plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2,ex(2)],[1,ey(2)],color=red,\>add); ...  
\>     plot2d(ex(2),ey(2),\>points,\>add,color=red); ...  
\>     plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add);  ...  
\>     plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


![images/TugasAplikom6Luthfia25030630093-276.png](images/TugasAplikom6Luthfia25030630093-276.png)

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah
menduga bahwa panjang lintasan 1 putaran penuh sama dengan keliling
lingkaran!)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid


$$\sqrt{\sin ^2x+\cos ^2x-2\,\cos x+1}=\sqrt{2-2\,\cos x}$$\>ds &= trigsimp(ds); $ds


$$\sqrt{2-2\,\cos x}$$Karena 2-2cos x = 4 sin^2(x/2) dan sin(x/2) &gt;= 0 untuk 0 &lt;= x &lt;= 2pi,
elemen panjangnya sama dengan 2 sin(x/2).


\>$showev('integrate(2\*sin(x/2),x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


$$2\,\int_{0}^{2\,\pi}{\sin \left(\frac{x}{2}\right)\;dx}=8$$\>integrate("sqrt(2-2\*cos(x))",0,2\*pi) // hitung secara numerik


    8

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar
daripada keliling lingkarannya, yakni:


$$2\pi.$$## Kurvatur (Kelengkungan) Kurva

![images/TugasAplikom6Luthfia25030630093-281.png](images/TugasAplikom6Luthfia25030630093-281.png)

Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang
tidak lancip) di titik P didefinisikan melalui lingkaran oskulasi
(yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan,
paling banyak menyinggung kurva di sekitar P). Pusat dan radius
kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi.
Kelengkungan adalah kebalikan dari radius kelengkungan:


$$\kappa =\frac {1}{R}$$dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki
kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.) Definisi ini sulit dimanipulasi
dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu
digunakan definisi lain yang ekivalen.


## Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva Setiap

kurva diferensiabel dapat dinyatakan dengan persamaan parametrik
terhadap panjang kurva s:


$$\gamma(s) = (x(s),\ y(s)),$$dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


$$\|\gamma'(s)\|=\sqrt{x'(s)^2+y'(s)^2}=1.$$Ini berarti bahwa vektor singgung


$$\mathbf{T}(s)=(x'(s),\ y'(s))$$memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y
ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang arahnya
menuju pusat kurvatur, norm-nya merupakan nilai kurvatur
(kelengkungan):


$$ \begin{aligned}\mathbf{T}(s) &= \mathbf{\gamma}'(s),\\ \mathbf{T}^{2}(s) &=1\ \text{(konstanta)}\Rightarrow \mathbf{T}'(s)\cdot \mathbf{T}(s)=0\\ \kappa(s) &=\|\mathbf {T}'(s)\|= \|\mathbf{\gamma}''(s)\|=\sqrt{x''(s)^{2}+y''(s)^{2}}.\end{aligned}$$Nilai


$$R(s)=\frac{1}{\kappa(s)}$$disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


$$ k(s) = \pm\kappa(s)$$disebut nilai kelengkungan bertanda.


Contoh: Akan ditentukan kurvatur lingkaran


$$x=r\cos t,\ y= r\sin t.$$\>fx &= r\*cos(t); fy &=r\*sin(t);

\>&assume(t\>0,r\>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)


    
                                     r t
    

\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r

\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


$$\frac{1}{r}$$Untuk representasi parametrik umum, misalkan


$$x = x(t),\ y= y(t)$$merupakan persamaan parametrik untuk kurva bidang yang
terdiferensialkan dua kali. Kurvatur untuk kurva tersebut
didefinisikan sebagai


$$\begin{aligned}\kappa &= \frac{d\phi}{ds}=\frac{\frac{d\phi}{dt}}{\frac{ds}{dt}}\quad (\phi \text{ adalah sudut kemiringan garis singgung dan }s \text{ adalah panjang kurva})\\ &=\frac{\frac{d\phi}{dt}}{\sqrt{(\frac{dx}{dt})^2+(\frac{dy}{dt})^2}}= \frac{\frac{d\phi}{dt}}{\sqrt{x'(t)^2+y'(t)^2}}.\end{aligned}.$$Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai
berikut.


$$\begin{aligned}\sec^2\phi\frac{d\phi}{dt} &= \frac{d}{dt}\left(\tan\phi\right)= \frac{d}{dt}\left(\frac{dy}{dx}\right)= \frac{d}{dt}\left(\frac{dy/dt}{dx/dt}\right)= \frac{d}{dt}\left(\frac{y'(t)}{x'(t)}\right)=\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}.\\ & \\ \frac{d\phi}{dt} &= \frac{1}{\sec^2\phi}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{1}{1+\tan^2\phi}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{1}{1+\left(\frac{y'(t)}{x'(t)}\right)^2}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2+y'(t)^2}.\end{aligned}$$Jadi, rumus kurvatur untuk kurva parametrik


$$x=x(t),\ y=y(t)$$adalah


$$\kappa(t) = \frac{x'(t)y''(t)-x''(t)y'(t)}{\left(x'(t)^2+y'(t)^2\right)^{3/2}}.$$Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat
kutub


$$x=r(\theta)\cos\theta,\ y=r(\theta)\sin\theta,$$maka rumus kurvaturnya adalah


$$\kappa(\theta) = \frac{r(\theta)^2+2r'(\theta)^2-r(\theta)r''(\theta)}{\left(r(\theta)^2+r'(\theta)^2\right)^{3/2}}.$$Penurunan rumus. Tulis r=r(theta) dan gunakan rumus kurvatur
parametrik dengan parameter theta. Turunan pertama dan kedua x dan y
terhadap theta adalah


$$\begin{aligned}x' &= r'\cos\theta-r\sin\theta, & y' &= r'\sin\theta+r\cos\theta,\\ x'' &= r''\cos\theta-2r'\sin\theta-r\cos\theta, & y'' &= r''\sin\theta+2r'\cos\theta-r\sin\theta.\end{aligned}$$Dengan sin^2 + cos^2 = 1, semua suku campuran saling menghapus,
sehingga


$$x'y''-x''y'=r^2+2r'^2-rr'',\qquad x'^2+y'^2=r^2+r'^2.$$Substitusi ke rumus kurvatur parametrik memberikan rumus di atas.
Pemeriksaan dengan Maxima (rr adalah fungsi theta sebarang, theta
ditulis sebagai u):


\>&depends(rr,u);

\>xk &= rr\*cos(u); yk &= rr\*sin(u);

\>$trigsimp(expand(diff(xk,u)\*diff(yk,u,2)-diff(xk,u,2)\*diff(yk,u)))


$$-{\it rr}\,\left(\frac{d^2}{d\,u^2}\,{\it rr}\right)+2\,\left(
 \frac{d}{d\,u}\,{\it rr}\right)^2+{\it rr}^2$$\>$trigsimp(expand(diff(xk,u)^2+diff(yk,u)^2))


$$\left(\frac{d}{d\,u}\,{\it rr}\right)^2+{\it rr}^2$$Contoh: Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan
dengan persamaan parametrik


$$x=r\cos t,\ y=r\sin t.$$Nilai kelengkungan lingkaran tersebut adalah


$$\kappa(t)=\frac{x'(t)y''(t)-x''(t)y'(t)}{\left(x'(t)^2+y'(t)^2\right)^{3/2}}=\frac{r^2}{r^3}=\frac 1 r.$$Hasil cocok dengan definisi kurvatur suatu kelengkungan.


Kurva


$$y=f(x)$$dapat dinyatakan ke dalam persamaan parametrik


$$x=t,\ y=f(t),\ \text{ dengan } x'(t)=1,\ x''(t)=0,$$sehingga kurvaturnya adalah


$$\kappa(t) = \frac{y''(t)}{\left(1+y'(t)^2\right)^{3/2}}.$$Contoh: Akan ditentukan kurvatur parabola


$$y=ax^2+bx+c.$$\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)


$$y=a\,x^2+b\,x+c$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)
 ^{\frac{3}{2}}}$$\>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1


$$y=x^2+x+1$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola


$$k\left(x\right)=\frac{2}{\left(\left(2\,x+1\right)^2+1\right)^{
 \frac{3}{2}}}$$Berikut kita gambar parabola tersebut beserta kurva kelengkungan,
kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi di
titik puncak parabola. Perhatikan, puncak parabola dan jari-jari
lingkaran oskulasi di puncak parabola adalah


$$(-1/2,3/4),\ 1/k(2)=1/2,$$sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1 ...  
\>     ,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/TugasAplikom6Luthfia25030630093-313.png](images/TugasAplikom6Luthfia25030630093-313.png)

Untuk kurva yang dinyatakan dengan fungsi implisit


$$F(x,y)=0$$dengan turunan-turunan parsial


$$F_x=\frac{\partial F}{\partial x},\ F_y=\frac{\partial F}{\partial y},\ F_{xy}=\frac{\partial}{\partial y}\left(\frac{\partial F}{\partial x}\right),\ F_{xx}=\frac{\partial}{\partial x}\left(\frac{\partial F}{\partial x}\right),\ F_{yy}=\frac{\partial}{\partial y}\left(\frac{\partial F}{\partial y}\right),$$berlaku


$$F_x dx+ F_y dy = 0\text{ atau } \frac{dy}{dx}=-\frac{F_x}{F_y},$$sehingga kurvaturnya adalah


$$\kappa =\frac {F_y^2F_{xx}-2F_xF_yF_{xy}+F_x^2F_{yy}}{\left(F_x^2+F_y^2\right)^{3/2}}.$$Penurunan rumus. Pada kurva F(x,y)=0, y dipandang sebagai fungsi x.
Turunan pertamanya y' = -F_x/F_y. Turunkan sekali lagi terhadap x
(ingat F_x dan F_y juga bergantung pada y):


$$y''=-\frac{(F_{xx}+F_{xy}y')F_y-F_x(F_{xy}+F_{yy}y')}{F_y^2}=-\frac{F_y^2F_{xx}-2F_xF_yF_{xy}+F_x^2F_{yy}}{F_y^3}.$$Selain itu


$$1+y'^2=1+\frac{F_x^2}{F_y^2}=\frac{F_x^2+F_y^2}{F_y^2}.$$Substitusi ke rumus kurvatur y=f(x), yakni y''/(1+y'^2)^(3/2),
memberikan


$$\kappa=-\frac{F_y^2F_{xx}-2F_xF_yF_{xy}+F_x^2F_{yy}}{F_y^3}\cdot\frac{|F_y|^3}{\left(F_x^2+F_y^2\right)^{3/2}},$$sehingga nilai mutlaknya sama dengan rumus di atas (tandanya hanya
bergantung pada tanda F_y, yakni arah normal yang dipilih).
Pemeriksaan untuk lingkaran x^2+y^2-r^2=0 (hasilnya harus 1/r):


\>Fl &= x^2+y^2-r^2;

\>kl &= (diff(Fl,y)^2\*diff(Fl,x,2)-2\*diff(Fl,x)\*diff(Fl,y)\*diff(diff(Fl,x),y)+diff(Fl,x)^2\*diff(Fl,y,2))/(diff(Fl,x)^2+diff(Fl,y)^2)^(3/2); $kl


$$\frac{8\,y^2+8\,x^2}{\left(4\,y^2+4\,x^2\right)^{\frac{3}{2}}}$$\>$radcan(subst(r^2-x^2,y^2,ratsimp(kl)))


$$\frac{1}{r}$$Contoh 1: Parabola


$$y=ax^2+bx+c$$dapat dinyatakan ke dalam persamaan implisit


$$ax^2+bx+c-y=0.$$\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$-y+a\,x^2+b\,x+c$$\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy ...  
\>     &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)


    
                                  2 a x + b
    
    
                                     2 a
    
    
                                     - 1
    
    
                                      0
    
    
                                      0
    

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)
 ^{\frac{3}{2}}}$$Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola
biasa.


# Latihan

* 
Bukalah buku Kalkulus.

* 
Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
* tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di
* EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).

* 
Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah
* integral tentu dengan batas-batas yang menarik (Anda tentukan
* sendiri), seperti contoh-contoh tersebut.

* 
Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat
* diintegralkan (cari sedikitnya 3 fungsi).

* 
Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat
* yang sama.

* 
Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh
* dua kurva yang berpotongan di dua titik. (Cari dan gambar kedua kurva
* dan arsir (warnai) daerah yang dibatasi oleh keduanya.)

* 
Gunakan integral tentu untuk menghitung volume benda putar kurva y=
* f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b, yakni


$$V = \int_a^b \pi (f(x)^2\ dx.$$(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan.
Anda dapat mencari contoh-contoh bagaimana cara menggambar benda hasil
perputaran suatu kurva.)


- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari
x=a sampai x=b dengan menggunakan rumus:


$$S = \int_a^b \sqrt{1+(f'(x))^2} \ dx.$$(Pilih fungsi dan gambar kurvanya.)


- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t),
r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian dengan t=t1,
maka rumus di atas akan menjadi:


$$S=\int_{t_0}^{t_1} \sqrt{x'(t)^2+y'(t)^2}\ dt.$$* 
Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari
* buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
* a. koordinat Kartesius (persamaan y=f(x))
* b. koordinat kutub ( r=r(theta))
* c. persamaan parametrik x=x(t), y=y(t)
* d. persamaan implit F(x,y)=0

* 
Tentukan kurvatur masing-masing kurva dengan menggunakan keempat
* representasi tersebut (hasilnya harus sama).

* 
Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran
* oskulasi, dan salah satu lingkaran oskulasinya.


Fungsi bantu berikut mengarsir daerah antara kurva y=f(x) dan sumbu-x
dari x=a sampai x=b pada gambar yang sedang aktif.


\>function arsir(f$,a,b) ...


      x=linspace(a,b,200); y=f$(x);
      plot2d(x|flipx(x),y|zeros(1,cols(x)),>filled,style="/",fillcolor=blue,>add);
    endfunction
</pre>
## A. Lima fungsi yang mempunyai antiturunan

1. Fungsi polinomial


$$\int_0^2 (x^2+1)\,dx$$\>$showev('integrate(x^2+1,x)), $showev('integrate(x^2+1,x,0,2))


$$\int {x^2+1}{\;dx}=\frac{x^3}{3}+x$$$$\int_{0}^{2}{x^2+1\;dx}=\frac{14}{3}$$\>integrate("x^2+1",0,2), 14/3


    4.66666666667
    4.66666666667

\>plot2d("x^2+1",-0.5,2.5,-0.5,7.5); arsir("x^2+1",0,2):


![images/TugasAplikom6Luthfia25030630093-333.png](images/TugasAplikom6Luthfia25030630093-333.png)

2. Fungsi hasil kali aljabar-trigonometri (integral parsial)


$$\int_0^\pi x\sin x\,dx$$\>$showev('integrate(x\*sin(x),x)), $showev('integrate(x\*sin(x),x,0,%pi))


$$\int {x\,\sin x}{\;dx}=\sin x-x\,\cos x$$$$\int_{0}^{\pi}{x\,\sin x\;dx}=\pi$$\>integrate("x\*sin(x)",0,pi), pi


    3.14159265359
    3.14159265359

\>plot2d("x\*sin(x)",-0.5,3.5); arsir("x\*sin(x)",0,pi):


![images/TugasAplikom6Luthfia25030630093-337.png](images/TugasAplikom6Luthfia25030630093-337.png)

3. Fungsi rasional


$$\int_0^2 \frac{1}{x^2+4}\,dx$$\>$showev('integrate(1/(x^2+4),x)), $showev('integrate(1/(x^2+4),x,0,2))


$$\int {\frac{1}{x^2+4}}{\;dx}=\frac{\arctan \left(\frac{x}{2}\right)
 }{2}$$$$\int_{0}^{2}{\frac{1}{x^2+4}\;dx}=\frac{\pi}{8}$$\>integrate("1/(x^2+4)",0,2), pi/8


    0.392699081699
    0.392699081699

\>plot2d("1/(x^2+4)",-1,3,0,0.3); arsir("1/(x^2+4)",0,2):


![images/TugasAplikom6Luthfia25030630093-341.png](images/TugasAplikom6Luthfia25030630093-341.png)

4. Fungsi eksponensial


$$\int_0^2 e^{x/2}\,dx$$\>$showev('integrate(E^(x/2),x)), $showev('integrate(E^(x/2),x,0,2))


$$\int {e^{\frac{x}{2}}}{\;dx}=2\,e^{\frac{x}{2}}$$$$\int_{0}^{2}{e^{\frac{x}{2}}\;dx}=2\,e-2$$\>integrate("exp(x/2)",0,2), 2\*(E-1)


    3.43656365692
    3.43656365692

\>plot2d("exp(x/2)",-0.5,2.5,0,3.8); arsir("exp(x/2)",0,2):


![images/TugasAplikom6Luthfia25030630093-345.png](images/TugasAplikom6Luthfia25030630093-345.png)

5. Fungsi logaritma


$$\int_1^e \ln x\,dx$$\>$showev('integrate(log(x),x)), $showev('integrate(log(x),x,1,%e))


$$\int {\log x}{\;dx}=x\,\log x-x$$$$\int_{1}^{e}{\log x\;dx}=1$$\>integrate("log(x)",1,E)


    1

\>plot2d("log(x)",0.5,3); arsir("log(x)",1,E):


![images/TugasAplikom6Luthfia25030630093-349.png](images/TugasAplikom6Luthfia25030630093-349.png)

6. Fungsi akar (substitusi u = x^2+1)


$$\int_0^2 x\sqrt{x^2+1}\,dx$$\>$showev('integrate(x\*sqrt(x^2+1),x)), $showev('integrate(x\*sqrt(x^2+1),x,0,2))


$$\int {x\,\sqrt{x^2+1}}{\;dx}=\frac{\left(x^2+1\right)^{\frac{3}{2}}
 }{3}$$$$\int_{0}^{2}{x\,\sqrt{x^2+1}\;dx}=\frac{5^{\frac{3}{2}}}{3}-\frac{1
 }{3}$$\>integrate("x\*sqrt(x^2+1)",0,2), (5^(3/2)-1)/3


    3.39344662917
    3.39344662917

\>plot2d("x\*sqrt(x^2+1)",-0.5,2.5); arsir("x\*sqrt(x^2+1)",0,2):


![images/TugasAplikom6Luthfia25030630093-353.png](images/TugasAplikom6Luthfia25030630093-353.png)

## B. Tiga fungsi yang tidak mempunyai antiturunan elementer

Untuk fungsi-fungsi berikut, Maxima tidak dapat menyatakan
antiturunannya dengan fungsi elementer (hasilnya tetap berupa simbol
integral atau fungsi khusus seperti fungsi integral sinus, fungsi
integral eksponensial, dan fungsi gamma tak lengkap). Integral
tentunya dihitung secara numerik.


1.


$$\int_0^\pi \frac{\sin x}{x}\,dx$$\>$showev('integrate(sin(x)/x,x))


$$\int {\frac{\sin x}{x}}{\;dx}=\frac{i\,{\it gamma\_\_incomplete}
 \left(0 , -i\,x\right)-i\,{\it gamma\_\_incomplete}\left(0 , i\,x
 \right)}{2}$$\>integrate("sin(x)/x",0.0000001,pi), romberg("sin(x)/x",0.0000001,pi)


    1.85193695198
    1.85193695198

\>plot2d("sin(x)/x",-1,2\*pi); arsir("sin(x)/x",0.0000001,pi):


![images/TugasAplikom6Luthfia25030630093-356.png](images/TugasAplikom6Luthfia25030630093-356.png)

2.


$$\int_0^2 \sqrt{1+x^3}\,dx$$\>$showev('integrate(sqrt(1+x^3),x))


$$\int {\sqrt{x^3+1}}{\;dx}=\int {\sqrt{x^3+1}}{\;dx}$$\>integrate("sqrt(1+x^3)",0,2), romberg("sqrt(1+x^3)",0,2)


    3.2413092632
    3.2413092632

\>plot2d("sqrt(1+x^3)",-0.5,2.5,0,4.2); arsir("sqrt(1+x^3)",0,2):


![images/TugasAplikom6Luthfia25030630093-359.png](images/TugasAplikom6Luthfia25030630093-359.png)

3.


$$\int_1^2 \frac{e^x}{x}\,dx$$\>$showev('integrate(E^x/x,x))


$$\int {\frac{e^{x}}{x}}{\;dx}=-{\it gamma\_\_incomplete}\left(0 , -x
 \right)$$\>integrate("exp(x)/x",1,2), romberg("exp(x)/x",1,2)


    3.05911653965
    3.05911653965

\>plot2d("exp(x)/x",0.5,2.5,0,5.5); arsir("exp(x)/x",1,2):


![images/TugasAplikom6Luthfia25030630093-362.png](images/TugasAplikom6Luthfia25030630093-362.png)

Nilai-nilai hampirannya: Si(pi) = 1,85194; integral kedua = 3,24131;
integral ketiga = Ei(2)-Ei(1) = 3,05912.


C. Luas daerah di antara dua kurva


Kurva y = 4-x^2 dan garis y = x+2 berpotongan di dua titik.


\>&solve(4-x^2=x+2,x) // absis titik potong secara eksak


    
                               [x = 1, x = - 2]
    

\>x1=solve("4-x^2-(x+2)",-2.5), x2=solve("4-x^2-(x+2)",1.5) // secara numerik


    -2
    1

\>plot2d("4-x^2",-3,2); plot2d("x+2",-3,2,color=red,\>add); ...  
\>     x=linspace(x1,x2,200); xi=flipx(x); ...  
\>     plot2d(x|xi,(4-x^2)|(xi+2),\>filled,style="/",fillcolor=green,\>add); ...  
\>     plot2d([x1,x2],[x1+2,x2+2],\>points,\>add):


![images/TugasAplikom6Luthfia25030630093-363.png](images/TugasAplikom6Luthfia25030630093-363.png)

\>integrate("(4-x^2)-(x+2)",x1,x2) // luas daerah yang diarsir (numerik)


    4.5

\>$showev('integrate((4-x^2)-(x+2),x,-2,1)) // luas secara eksak


$$\int_{-2}^{1}{-x^2-x+2\;dx}=\frac{9}{2}$$Luas daerah yang dibatasi kedua kurva adalah 9/2 satuan luas.


## D. Volume benda putar

Kurva y = sqrt(x), 0 &lt;= x &lt;= 4, diputar mengelilingi sumbu-x.


$$V=\int_0^4 \pi\left(\sqrt{x}\right)^2dx=\int_0^4 \pi x\,dx=8\pi.$$\>$showev('integrate(%pi\*(sqrt(x))^2,x,0,4)), $float(rhs(%))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$$$25.13274122871834$$\>integrate("pi\*x",0,4), 8\*pi


    25.1327412287
    25.1327412287

\>plot2d("sqrt(x)",0,4,c=-2.5,d=2.5); plot2d("-sqrt(x)",0,4,style="--",\>add); arsir("sqrt(x)",0,4):


![images/TugasAplikom6Luthfia25030630093-368.png](images/TugasAplikom6Luthfia25030630093-368.png)

Visualisasi 3D benda putar: setiap titik (x, sqrt(x)) diputar sejauh s
(0 &lt;= s &lt;= 2pi) mengelilingi sumbu-x, sehingga (x, sqrt(x) cos s,
sqrt(x) sin s).


\>xs=linspace(0,4,40); ss=linspace(0,2\*pi,60)'; ...  
\>     X=xs+0\*ss; Y=sqrt(xs)\*cos(ss); Z=sqrt(xs)\*sin(ss); ...  
\>     plot3d(X,Y,Z,\>hue):


![images/TugasAplikom6Luthfia25030630093-369.png](images/TugasAplikom6Luthfia25030630093-369.png)

## E. Panjang kurva

Panjang kurva y = x^(3/2) dari x=0 sampai x=4:


$$S=\int_0^4\sqrt{1+\left(\tfrac32\sqrt{x}\right)^2}\,dx=\int_0^4\sqrt{1+\tfrac94x}\,dx=\frac{8}{27}\left(10\sqrt{10}-1\right).$$\>$showev('integrate(sqrt(1+diff(x^(3/2),x)^2),x,0,4)), $float(rhs(%))


$$\int_{0}^{4}{\sqrt{\frac{9\,x}{4}+1}\;dx}=\frac{8\,10^{\frac{3}{2}}
 }{27}-\frac{8}{27}$$$$9.073415289387793$$\>integrate("sqrt(1+9\*x/4)",0,4), 8/27\*(10\*sqrt(10)-1)


    9.07341528939
    9.07341528939

\>panjangkurva("x","x^(3/2)",0,4) // dengan fungsi panjangkurva di atas


    9.07341528938

\>x=0:0.5:4; y=x^(3/2); plot2d("x^(3/2)",0,4); plot2d(x,y,\>points,style="o#",\>add):


![images/TugasAplikom6Luthfia25030630093-373.png](images/TugasAplikom6Luthfia25030630093-373.png)

\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2)) // hampiran dengan 8 ruas garis


    9.0626432136

## F. Kurvatur elips dalam empat bentuk

Dipilih elips dengan setengah sumbu a=2 dan b=1 (bukan lingkaran dan
bukan parabola). Empat bentuk persamaannya:


$$\begin{aligned}&\text{a. Kartesius (setengah atas):} && y=\sqrt{1-\tfrac{x^2}{4}},\ -2\le x\le 2\\ &\text{b. Kutub:} && r(\theta)=\frac{2}{\sqrt{\cos^2\theta+4\sin^2\theta}}\\ &\text{c. Parametrik:} && x=2\cos t,\ y=\sin t,\ 0\le t\le 2\pi\\ &\text{d. Implisit:} && F(x,y)=\tfrac{x^2}{4}+y^2-1=0\end{aligned}$$Bentuk kutub diperoleh dengan substitusi x = r cos(theta), y = r
sin(theta) ke persamaan implisit: r^2 (cos^2/4 + sin^2) = 1.


a. Kurvatur dari bentuk Kartesius, kappa = -y''/(1+y'^2)^(3/2) (tanda
minus karena setengah atas elips cekung ke bawah).


\>function ye(x) &= sqrt(1-x^2/4); $'y=ye(x)


$$y=\sqrt{1-\frac{x^2}{4}}$$\>function ke(x) &= ratsimp(-diff(ye(x),x,2)/(1+diff(ye(x),x)^2)^(3/2)); $'kappa=ke(x)


$$\kappa=\frac{2\,\sqrt{4-x^2}}{\left(x^4-8\,x^2+16\right)\,\left(
 \frac{3\,x^2-16}{4\,x^2-16}\right)^{\frac{3}{2}}}$$b. Kurvatur dari bentuk kutub (u menyatakan theta).


\>function rpe(u) &= 2/sqrt(cos(u)^2+4\*sin(u)^2); $'r=rpe(u)


$$r=\frac{2}{\sqrt{4\,\sin ^2u+\cos ^2u}}$$\>function kpe(u) &= (rpe(u)^2+2\*diff(rpe(u),u)^2-rpe(u)\*diff(rpe(u),u,2))/(rpe(u)^2+diff(rpe(u),u)^2)^(3/2);


c. Kurvatur dari bentuk parametrik.


\>function kte(t) &= trigsimp((diff(2\*cos(t),t)\*diff(sin(t),t,2)-diff(2\*cos(t),t,2)\*diff(sin(t),t))/(diff(2\*cos(t),t)^2+diff(sin(t),t)^2)^(3/2)); $'kappa=kte(t)


$$\kappa=-\frac{2}{\sqrt{4-3\,\cos ^2t}\,\left(3\,\cos ^2t-4\right)}$$d. Kurvatur dari bentuk implisit.


\>Fe &= x^2/4+y^2-1; Ex &= diff(Fe,x); Ey &= diff(Fe,y); Exx &= diff(Fe,x,2); Eyy &= diff(Fe,y,2); Exy &= diff(diff(Fe,x),y);

\>function kie(x,y) &= ratsimp((Ey^2\*Exx-2\*Ex\*Ey\*Exy+Ex^2\*Eyy)/(Ex^2+Ey^2)^(3/2)); $'kappa=kie(x,y)


$$\kappa=\frac{16\,y^2+4\,x^2}{\left(16\,y^2+x^2\right)^{\frac{3}{2}}
 }$$Karena x^2/4 + y^2 = 1 pada elips, pembilang bentuk implisit selalu
bernilai 2, sama seperti pembilang bentuk parametrik.


Perbandingan keempat hasil di titik (1, sqrt(3)/2), yang bersesuaian
dengan t = pi/3 dan theta = arctan(sqrt(3)/2):


\>x0=1; y0=sqrt(3)/2;

\>ke(x0), kpe(arctan(y0/x0)), kte(pi/3), kie(x0,y0)


    0.341353966908
    0.341353966908
    0.341353966908
    0.341353966908

Perbandingan di beberapa titik lain pada kuadran pertama (selisihnya
harus nol, kecuali galat pembulatan):


\>tt=[0.3,0.7,1.1,1.4]; xx=2\*cos(tt); yy=sin(tt);

\>kte(tt), ke(xx)-kte(tt), kpe(arctan(yy/xx))-kte(tt), kie(xx,yy)-kte(tt)


    [1.41073,  0.594554,  0.321458,  0.258351]
    [1.84297e-14,  0,  0,  0]
    [0,  0,  0,  0]
    [0,  0,  0,  0]

Keempat representasi memberikan kurvatur yang sama, yakni


$$\kappa(t)=\frac{2}{\left(4\sin^2t+\cos^2t\right)^{3/2}}.$$Kurvatur terbesar ada di titik puncak (2,0), dengan kappa = 2 dan
jari-jari kelengkungan R = 1/2, sehingga lingkaran oskulasinya
berpusat di (2-1/2, 0) = (3/2, 0). Kurvatur terkecil di (0,1), dengan
kappa = 1/4 dan R = 4.


\>kte(0), 1/kte(0), kte(pi/2), 1/kte(pi/2)


    2
    0.5
    0.25
    4

Gambar: elips (biru), kurva kurvatur kappa(x) (merah), kurva jari-jari
kelengkungan R(x)=1/kappa(x) (hijau), dan lingkaran oskulasi di (2,0)
(oranye).


\>aspect(1.5); plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,a=-2.5,b=2.5,c=-1.5,d=4.5,color=blue); ...  
\>     plot2d("ke(x)",-1.98,1.98,color=red,\>add); ...  
\>     plot2d("1/ke(x)",-1.98,1.98,color=green,\>add); ...  
\>     plot2d("1.5+0.5\*cos(x)","0.5\*sin(x)",xmin=0,xmax=2\*pi,color=orange,\>add); ...  
\>     plot2d([2,1.5],[0,0],\>points,\>add):


![images/TugasAplikom6Luthfia25030630093-381.png](images/TugasAplikom6Luthfia25030630093-381.png)

# Barisan dan Deret

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh
pengguanaan EMT dan Maxima untuk menghitung limit barisan, rumus
jumlah parsial suatu deret, jumlah tak hingga suatu deret konvergen,
dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
perbagai panduan penggunaan Maxima di software Maxima atau dari
Internet.)


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di
antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan
* elemen-elemen beraturan (menggunakan titik dua ":");

* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);

* 
menggunakan perintah "iterate" atau "niterate";

* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk
* menghasilkan barisan simbolik;

* 
menggunakan fungsi biasa yang inputnya vektor atau barisan;

* 
menggunakan fungsi rekursif.


EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:


* 
sum: menghitung jumlah semua elemen suatu barisan

* 
cumsum: jumlah kumulatif suatu barisan

* 
differences: selisih antar elemen-elemen berturutan


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga
maupun deret tak hingga, dengan menggunakan perintah (fungsi) "sum".
Perhitungan dapat dilakukan secara numerik maupun simbolik dan eksak.


Berikut adalah beberapa contoh perhitungan barisan dan deret
menggunakan EMT.


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

# Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


$$x_{k+1}=g(x_k), \ x_0=x_0, k= 1, 2, 3, ..., n.$$Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi
dengan EMT. Contoh pertama menunjukkan pertumbuhan dari nilai awal
1000 dengan laju pertambahan 5%, selama 10 periode.


\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa
sekarang! Dengan bunga tabungan sebesar 6% per tahun atau 0.5% per
bulan dipotong pajak 20%, dan biaya administrasi 10000 per bulan,
tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan
habis diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


![images/TugasAplikom6Luthfia25030630093-383.png](images/TugasAplikom6Luthfia25030630093-383.png)

Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan
habis diambil oleh bank dengan ketentuan bunga dan biaya administrasi
seperti di atas.


Percobaan. Setiap bulan saldo x berubah menjadi (1+0.8r)x - 10000.
Saldo tidak berkurang jika bunga bersih 0.8 r x paling sedikit sama
dengan biaya administrasi 10000, yakni x &gt;= 10000/(0.8 . 0.005) =
2.500.000. Berikut dicoba beberapa saldo awal selama 130 bulan.


\>for A0=[1000000,2000000,2400000,2500000,2600000,3000000]; ...  
\>     s=iterate("(1+0.8\*r)\*x-10000",A0,n=130); A0|s[131], end;


    [1e+06,  -20425.8]
    [2e+06,  1.65986e+06]
    [2.4e+06,  2.33197e+06]
    [2.5e+06,  2.5e+06]
    [2.6e+06,  2.66803e+06]
    [3e+06,  3.34014e+06]

Kolom kedua adalah saldo setelah 130 bulan. Gambar berikut
memperlihatkan perkembangan saldo untuk saldo awal 2 juta (biru), 2,5
juta (merah, tetap), dan 3 juta (hijau).


\>plot2d(iterate("(1+0.8\*r)\*x-10000",2000000,n=130),color=blue,a=0,b=131,c=1500000,d=3500000); ...  
\>     plot2d(iterate("(1+0.8\*r)\*x-10000",2500000,n=130),color=red,\>add); ...  
\>     plot2d(iterate("(1+0.8\*r)\*x-10000",3000000,n=130),color=green,\>add):


![images/TugasAplikom6Luthfia25030630093-384.png](images/TugasAplikom6Luthfia25030630093-384.png)

Jadi tabungan minimal agar tidak habis adalah Rp2.500.000. Dengan
saldo awal lebih kecil, saldo terus menurun dan akhirnya habis; untuk
saldo awal Rp1.000.000 saldo habis setelah sekitar 10 tahun.


\>s=iterate("(1+0.8\*r)\*x-10000",1000000,n=200); nonzeros(s<0)[1]-1 // bulan pertama saldo negatif


    128

Berikut adalah perhitungan minimal tabungan agar aman di bank dengan
bunga sebesar r dan biaya administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10]


$$\left[ A=\frac{5\,a}{4\,r} \right] $$$$\left[ A=2500.0 \right] $$Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian
dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika
tidak ada penarikan), sedangkan jika tabungan awal kurang dari 2,5
juta, lama kelamaan akan berkurang meskipun tidak pernah dilakukan
penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada
penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()".
Fungsi ini menghitung nilai-nilai x[n] dari semua nilai sebelumnya,
x[1],...,x[n-1] yang diketahui. Berikut adalah contoh barisan
Fibonacci.


$$x_n = x_{n-1}+x_{n-2}, \quad x_1=1, \quad x_2 =1$$\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah
akar pangkat ke-n suku ke-n akan konvergen ke pecahan emas:


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasAplikom6Luthfia25030630093-389.png](images/TugasAplikom6Luthfia25030630093-389.png)

Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada
semua elemen sebelumnya. Pada contoh berikut, elemen ke-n merupakan
jumlah (n-1) elemen sebelumnya, dimulai dengan 1 (elemen ke-1). Jelas,
nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5, ....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan
fungsi.


Pada contoh berikut, digunakan iterasi


$$x_n =A \cdot x_{n-1},$$dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor
2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi
perpangkatan matriks "matrixpower()". Cara ini lebih cepat, karena
hanya menggunakan perkalian matriks sebanyak log_2(n).


$$x_n=A.x_{n-1}=A^2.x_{n-2}=A^3.x_{n-3}= ... = A^{n-1}.x_1.$$\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

# Spiral Theodorus

![images/TugasAplikom6Luthfia25030630093-392.png](images/TugasAplikom6Luthfia25030630093-392.png)

Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara
rekursif. Rumus rekursifnya adalah:


$$x_n = \left( 1 + \frac{i}{\sqrt{n-1}} \right) \, x_{n-1}, \quad x_1=1,$$yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17
bilangan kompleks, kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


![images/TugasAplikom6Luthfia25030630093-394.png](images/TugasAplikom6Luthfia25030630093-394.png)

Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut
menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/TugasAplikom6Luthfia25030630093-395.png](images/TugasAplikom6Luthfia25030630093-395.png)

Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif,
yang tidak memmerlukan indeks dan bilangan kompleks. Dalam hal ini
diigunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan
matriks yang memuat vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


![images/TugasAplikom6Luthfia25030630093-396.png](images/TugasAplikom6Luthfia25030630093-396.png)

# Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila
iterasinya tidak konvergen setelah ditunggu lama, Anda dapat
menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Iterasi tersebut konvergen ke penyelesaian persamaan


$$x = \cos(x).$$Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah
barisan interval yang memuat akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa
interval tersebut memuat akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil
iterasinya akan ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya
adalah perhitungan dengan interval bersifat terlalu longgar. Untuk
meingkatkan perhitungan pada ekspresi dapat digunakan pembagian
intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal,
dan intervalnya tidak semakin mengecil. Hasilnya berupa interval yang
memuat akar persamaan:


$$x = \frac{1}{2} \left( x + \frac{2}{x} \right).$$Satu-satunya solusi adalah latex: x = \sqrt2.


\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah
contoh fungsi vektor, yang menghasilkan rata-rata aritmetika dan
rata-rata geometri.


$$(a_{n+1},b_{n+1}) = \left( \frac{a_n+b_n}{2}, \sqrt{a_nb_n} \right)$$Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata
aritmetika dan geometri dari nilai-nilai awal.


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Iterasi pada interval dapat dilakukan dan stabil, namun tidak
menunjukkan bahwa limitnya pada batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Iterasi berikut konvergen sangat lambat.


$$x_{n+1} = \sqrt{x_n}.$$\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan
Steffenson:


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

# Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi
yang ditulis langsung pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk
menyimpan semua hasil iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):


![images/TugasAplikom6Luthfia25030630093-401.png](images/TugasAplikom6Luthfia25030630093-401.png)

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

# Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan
untuk melakukan iterasi. Berikut adalah beberapa contoh iterasi di
dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu
iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir iterasi
dan banyak iterasi sampai konvergen.


\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar
kuadrat 2, cukup cepat, konvergen pada iterasi ke-5, jika dimulai dari
hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya
dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


![images/TugasAplikom6Luthfia25030630093-402.png](images/TugasAplikom6Luthfia25030630093-402.png)

Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin
lambat, untuk nilai awal semakin besar, namun penambahnnya tidak
kontinu. Kita dapat menemukan kapan maksimum iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya
1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks
berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


$$x-\frac{x^3-1}{3\,x^2}$$Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10
kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);


Berikut adalah akar-akar polinomial di atas.


\>z=&solve(p)()


    [ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi
ke-10 ke masing-masing akar, kemudian digunakan untuk menghitung warna
yang akan digambar, yang menunjukkan limit untuk masing-masing nilai
awal.


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar
warna RGB sebagai matriks.


\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


![images/TugasAplikom6Luthfia25030630093-404.png](images/TugasAplikom6Luthfia25030630093-404.png)

# Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi
simbolik dengan Maxima dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


$$\left[ 1+x , 1+x+\frac{x^2}{2} , 1+x+\frac{x^2}{2}+\frac{x^3}{6}
  \right] $$Untuk mengubah barisan deret tersebut menjadi vektor string di EMT
digunakan fungsi mxm2str(). Selanjutnya, vektor string/ekspresi
hasilnya dapat digambar seperti menggambar vektor eskpresi pada EMT.


\>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x

\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut


![images/TugasAplikom6Luthfia25030630093-406.png](images/TugasAplikom6Luthfia25030630093-406.png)

Selain cara di atas dapat juga dengan cara menggunakan indeks pada
vektor/list yang dihasilkan.


\>$deret[3]


$$1+x+\frac{x^2}{2}+\frac{x^3}{6}$$\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


![images/TugasAplikom6Luthfia25030630093-408.png](images/TugasAplikom6Luthfia25030630093-408.png)

\>$sum(sin(k\*x)/k,k,1,5)


$$\sin x+\frac{\sin \left(2\,x\right)}{2}+\frac{\sin \left(3\,x
 \right)}{3}+\frac{\sin \left(4\,x\right)}{4}+\frac{\sin \left(5\,x
 \right)}{5}$$Berikut adalah cara menggambar kurva


$$y=\sin(x) + \dfrac{\sin 3x}{3} + \dfrac{\sin 5x}{5} + \ldots.$$\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


![images/TugasAplikom6Luthfia25030630093-411.png](images/TugasAplikom6Luthfia25030630093-411.png)

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan
kita akan menggambar kurva


$$y = \sum_{k=1}^{100} \dfrac{\sin(kx)}{k},\quad 0\le x\le 2\pi.$$\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/TugasAplikom6Luthfia25030630093-413.png](images/TugasAplikom6Luthfia25030630093-413.png)

# Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi
Maxima. Perintah mxmtable() berguna untuk menampilkan dan menggambar
barisan dan menghasilkan barisan sebagai vektor kolom.


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

![images/TugasAplikom6Luthfia25030630093-414.png](images/TugasAplikom6Luthfia25030630093-414.png)

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


$$\sum_{k=0}^{\infty }{\frac{1}{k+3^{k}}}=\sum_{k=0}^{\infty }{\frac{
 1}{k+3^{k}}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{-1+k}}{k}}=-\sum_{x=1
 }^{\infty }{\frac{\left(-1\right)^{x}}{x}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}=\sum_{k=1
 }^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}$$\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


$$\sum_{n=0}^{\infty }{\frac{1}{n!}}$$Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


$$a\,\sum_{k=0}^{\infty }{x^{k}}=\frac{a}{1-x}$$Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{x^{k}}{k!}}=\sum_{k=0}^{\infty }{\frac{x
 ^{k}}{k!}}$$\>$limit(sum(x^k/k!,k,0,n),n,inf)


$$\lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{x^{k}}{k!}}}$$\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{-k+k^2}}$$\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{-k+k^2}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{-k+k^2}}=\frac{99}{100}$$# Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di
sekitar x=a adalah:


$$f(x) = \sum_{k=0}^\infty \frac{(x-a)^k f^{(k)}(a)}{k!}.$$\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


$$e^{x}=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\frac{x^4}{24}+\frac{x^5}{120
 }+\frac{x^6}{720}+\frac{x^7}{5040}+\frac{x^8}{40320}+\frac{x^9}{
 362880}+\frac{x^{10}}{3628800}$$\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


$$\log x=-1-\frac{\left(-1+x\right)^2}{2}+\frac{\left(-1+x\right)^3}{
 3}-\frac{\left(-1+x\right)^4}{4}+\frac{\left(-1+x\right)^5}{5}-
 \frac{\left(-1+x\right)^6}{6}+\frac{\left(-1+x\right)^7}{7}-\frac{
 \left(-1+x\right)^8}{8}+\frac{\left(-1+x\right)^9}{9}-\frac{\left(-1
 +x\right)^{10}}{10}+x$$