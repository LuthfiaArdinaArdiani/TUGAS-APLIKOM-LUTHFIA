# Menggambar Plot 3D dengan EMT
Ini adalah pengenalan plot 3D di Euler. Kita membutuhkan plot 3D untuk
memvisualisasikan fungsi dari dua variabel. Euler menggambar fungsi
tersebut menggunakan algoritma pengurutan untuk menyembunyikan bagian
di latar belakang. Secara umum, Euler menggunakan proyeksi pusat.
Standarnya adalah dari kuadran x-y positif menuju titik asal x=y=z=0,
tetapi sudut=0° terlihat dari arah sumbu y. Sudut pandang dan tinggi
dapat diubah. Euler dapat merencanakan


* 
permukaan dengan bayangan dan garis level atau rentang level,

* 
awan poin,

* 
kurva parametrik,

* 
permukaan implisit.


Plot 3D dari suatu fungsi menggunakan plot3d. Cara termudah adalah
dengan memplot ekspresi dalam x dan y. Parameter r mengatur kisaran
plot di sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",r=pi):


![images/TugasAplikom5Luthfia25030630093-001.png](images/TugasAplikom5Luthfia25030630093-001.png)

# Fungsi Dua Variabel

Untuk grafik fungsi, gunakan


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi dari dua variabel

* 
atau matriks data.


Standarnya adalah kotak kawat yang diisi dengan warna berbeda di kedua
sisi. Perhatikan bahwa jumlah default interval grid adalah 10, tetapi
plot menggunakan jumlah default 40x40 persegi panjang untuk membangun
permukaan. Ini bisa diubah.


* 
n=40, n=[40,40]: jumlah garis grid di setiap arah

* 
grid=10, grid=[10,10]: jumlah garis grid di setiap arah.


Kami menggunakan default n=40 dan grid=10.


\>plot3d("x^2+y^2"):


![images/TugasAplikom5Luthfia25030630093-002.png](images/TugasAplikom5Luthfia25030630093-002.png)

Interaksi pengguna dimungkinkan dengan &gt;parameter pengguna. Pengguna
dapat menekan tombol berikut.


* 
kiri, kanan, atas, bawah: putar sudut pandang

* 
+,-: memperbesar atau memperkecil

* 
a: menghasilkan anaglyph (lihat di bawah)

* 
l: beralih memutar sumber cahaya (lihat di bawah)

* 
spasi: reset ke default

* 
kembali: akhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)");

\>insimg;


![images/TugasAplikom5Luthfia25030630093-003.png](images/TugasAplikom5Luthfia25030630093-003.png)

Rentang plot untuk fungsi dapat ditentukan dengan


* 
a,b: rentang-x

* 
c,d: rentang-y

* 
r: persegi simetris di sekitar (0,0).

* 
n: jumlah subinterval untuk plot.


Ada beberapa parameter untuk menskalakan fungsi atau mengubah tampilan
grafik. fscale: skala ke nilai fungsi (defaultnya adalah &lt;fscale).
skala: angka atau vektor 1x2 untuk skala ke arah x dan y. bingkai:
jenis bingkai (default 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3):


![images/TugasAplikom5Luthfia25030630093-004.png](images/TugasAplikom5Luthfia25030630093-004.png)

Tampilan dapat diubah dengan berbagai cara.


* 
jarak: jarak pandang ke plot.

* 
zoom: nilai zoom.

* 
sudut: sudut terhadap sumbu y negatif dalam radian.

* 
tinggi: ketinggian tampilan dalam radian.


Nilai default dapat diperiksa atau diubah dengan fungsi view(). Ini
mengembalikan parameter dalam urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat membutuhkan lebih sedikit zoom. Efeknya lebih
seperti lensa sudut lebar. Dalam contoh berikut, sudut=0 dan tinggi=0
terlihat dari sumbu y negatif. Label sumbu untuk y disembunyikan dalam
kasus ini.


\>plot3d("x^2+y",distance=3,zoom=2,angle=0,height=0):


![images/TugasAplikom5Luthfia25030630093-005.png](images/TugasAplikom5Luthfia25030630093-005.png)

Plot terlihat selalu ke pusat kubus plot. Anda dapat memindahkan pusat
dengan parameter tengah.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasAplikom5Luthfia25030630093-006.png](images/TugasAplikom5Luthfia25030630093-006.png)

Plot diskalakan agar sesuai dengan kubus satuan untuk dilihat. Jadi
tidak perlu mengubah jarak atau zoom tergantung pada ukuran plot.
Namun, label mengacu pada ukuran sebenarnya. Jika Anda mematikannya
dengan scale=false, Anda perlu berhati-hati, bahwa plot masih cocok
dengan jendela plot, dengan mengubah jarak pandang atau zoom, dan
memindahkan pusat.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasAplikom5Luthfia25030630093-007.png](images/TugasAplikom5Luthfia25030630093-007.png)

Sebuah plot kutub juga tersedia. Parameter polar=true menggambar plot
polar. Fungsi tersebut harus tetap merupakan fungsi dari x dan y.
Parameter "fscale" menskalakan fungsi dengan skala sendiri. Jika
tidak, fungsi diskalakan agar sesuai dengan kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=gray):


![images/TugasAplikom5Luthfia25030630093-008.png](images/TugasAplikom5Luthfia25030630093-008.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=2pi,frame=3,zoom=4):


![images/TugasAplikom5Luthfia25030630093-009.png](images/TugasAplikom5Luthfia25030630093-009.png)

Rotasi parameter memutar fungsi dalam x di sekitar sumbu x.


* 
rotate=1: Menggunakan sumbu x

* 
rotate=2: Menggunakan sumbu z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasAplikom5Luthfia25030630093-010.png](images/TugasAplikom5Luthfia25030630093-010.png)

Berikut adalah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasAplikom5Luthfia25030630093-011.png](images/TugasAplikom5Luthfia25030630093-011.png)

# Plot Kontur

Untuk plot, Euler menambahkan garis grid. Sebagai gantinya
dimungkinkan untuk menggunakan garis level dan rona satu warna atau
rona berwarna spektral. Euler dapat menggambar tinggi fungsi pada plot
dengan bayangan. Di semua plot 3D, Euler dapat menghasilkan anaglyph
merah/sian.


* 
&gt;hue: Menyalakan bayangan cahaya alih-alih kabel.

* 
&gt;kontur: Memplot garis kontur otomatis pada plot.

* 
level=... (atau level): Sebuah vektor nilai untuk garis kontur.


Standarnya adalah level="auto", yang menghitung beberapa garis level
secara otomatis. Seperti yang Anda lihat di plot, level sebenarnya
adalah rentang level. Gaya default dapat diubah. Untuk plot kontur
berikut, kami menggunakan grid yang lebih halus untuk 100x100 poin,
skala fungsi dan plot, dan menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>     \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/TugasAplikom5Luthfia25030630093-012.png](images/TugasAplikom5Luthfia25030630093-012.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/TugasAplikom5Luthfia25030630093-013.png](images/TugasAplikom5Luthfia25030630093-013.png)

Bayangan default menggunakan warna abu-abu. Tetapi rentang warna
spektral juga tersedia.


* 
&gt;spektral: Menggunakan skema spektral default

* 
color=...: Menggunakan warna khusus atau skema spektral


Untuk plot berikut, kami menggunakan skema spektral default dan
menambah jumlah titik untuk mendapatkan tampilan yang sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasAplikom5Luthfia25030630093-014.png](images/TugasAplikom5Luthfia25030630093-014.png)

Alih-alih garis level otomatis, kita juga dapat mengatur nilai garis
level. Ini akan menghasilkan garis level tipis alih-alih rentang
level.


\>plot3d("x^2-y^2",0,1,0,1,angle=220°,level=-1:0.2:1,color=redgreen):


![images/TugasAplikom5Luthfia25030630093-015.png](images/TugasAplikom5Luthfia25030630093-015.png)

Dalam plot berikut, kami menggunakan dua pita level yang sangat luas
dari -0,1 hingga 1, dan dari 0,9 hingga 1. Ini dimasukkan sebagai
matriks dengan batas level sebagai kolom. Selain itu, kami melapisi
kisi dengan 10 interval di setiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/TugasAplikom5Luthfia25030630093-016.png](images/TugasAplikom5Luthfia25030630093-016.png)

Dalam contoh berikut, kami memplot himpunan, di mana f(x,y) = x^y -
y^x = 0 Kami menggunakan satu garis tipis untuk garis level.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasAplikom5Luthfia25030630093-017.png](images/TugasAplikom5Luthfia25030630093-017.png)

Dimungkinkan untuk menunjukkan bidang kontur di bawah plot. Warna dan
jarak ke plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasAplikom5Luthfia25030630093-018.png](images/TugasAplikom5Luthfia25030630093-018.png)

Berikut adalah beberapa gaya lagi. Kami selalu mematikan frame, dan
menggunakan berbagai skema warna untuk plot dan grid.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/TugasAplikom5Luthfia25030630093-019.png](images/TugasAplikom5Luthfia25030630093-019.png)

Ada beberapa skema spektral lainnya, bernomor dari 1 hingga 9. Tetapi
Anda juga dapat menggunakan warna=nilai, di mana nilai


* 
spektral: untuk rentang dari biru ke merah

* 
putih: untuk rentang yang lebih redup

* 
kuningbiru,ungu hijau,birukuning,hijaumerah

* 
biru kuning, hijau ungu, kuning biru, merah hijau


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasAplikom5Luthfia25030630093-020.png](images/TugasAplikom5Luthfia25030630093-020.png)

Sumber cahaya dapat diubah dengan l dan tombol kursor selama interaksi
pengguna. Itu juga dapat diatur dengan parameter.


* 
cahaya: arah untuk cahaya

* 
amb: cahaya sekitar antara 0 dan 1


Perhatikan bahwa program tidak membuat perbedaan antara sisi plot.
Tidak ada bayangan. Untuk ini, Anda perlu Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)");

\>insimg;


![images/TugasAplikom5Luthfia25030630093-021.png](images/TugasAplikom5Luthfia25030630093-021.png)

Parameter warna mengubah warna permukaan. Warna garis level juga dapat
diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasAplikom5Luthfia25030630093-022.png](images/TugasAplikom5Luthfia25030630093-022.png)

Warna 0 memberikan efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasAplikom5Luthfia25030630093-023.png](images/TugasAplikom5Luthfia25030630093-023.png)

Permukaannya juga bisa transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasAplikom5Luthfia25030630093-024.png](images/TugasAplikom5Luthfia25030630093-024.png)

# Plot Implisit

Ada juga plot implisit dalam tiga dimensi. Euler menghasilkan
pemotongan melalui objek. Fitur plot3d termasuk plot implisit.
Plot-plot ini menunjukkan himpunan nol dari suatu fungsi dalam tiga
variabel. Solusi dari f(x,y,z) = 0 dapat divisualisasikan dalam
potongan sejajar dengan bidang x-y-, x-z- dan y-z.


* 
implisit=1: potong sejajar dengan bidang y-z

* 
implisit=2: potong sejajar dengan bidang x-z

* 
implisit=4: potong sejajar dengan bidang x-y


Tambahkan nilai-nilai ini, jika Anda suka. Dalam contoh kita plot M =
{(x,y,z) : x^2 + y^3 + zy = 1}


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasAplikom5Luthfia25030630093-025.png](images/TugasAplikom5Luthfia25030630093-025.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasAplikom5Luthfia25030630093-026.png](images/TugasAplikom5Luthfia25030630093-026.png)

# Merencanakan Data 3D

Sama seperti plot2d, plot3d menerima data. Untuk objek 3D, Anda perlu
menyediakan matriks nilai x-, y- dan z, atau tiga fungsi atau ekspresi
fx(x,y), fy(x,y), fz(x,y). gamma(t,s) = (x(t,s), y(t,s), z(t,s))
Karena x,y,z adalah matriks, kita asumsikan bahwa (t,s) melalui sebuah
kotak persegi. Hasilnya, Anda dapat memplot gambar persegi panjang di
ruang angkasa. Anda dapat menggunakan bahasa matriks Euler untuk
menghasilkan koordinat secara efektif. Dalam contoh berikut, kami
menggunakan vektor nilai t dan vektor kolom nilai s untuk membuat
parameter permukaan bola. Dalam gambar kita dapat menandai daerah,
dalam kasus kita daerah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/TugasAplikom5Luthfia25030630093-027.png](images/TugasAplikom5Luthfia25030630093-027.png)

Berikut adalah contoh, yang merupakan grafik fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasAplikom5Luthfia25030630093-028.png](images/TugasAplikom5Luthfia25030630093-028.png)

Namun, kita bisa membuat segala macam permukaan. Berikut adalah
permukaan yang sama dengan fungsi x = y z


\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/TugasAplikom5Luthfia25030630093-029.png](images/TugasAplikom5Luthfia25030630093-029.png)

Dengan lebih banyak usaha, kami dapat menghasilkan banyak permukaan.
Dalam contoh berikut, kita membuat tampilan bayangan dari bola yang
terdistorsi. Koordinat biasa untuk bola adalah gamma(t,s) =
(cos(t)cos(s), sin(t)sin(s), cos(s)) dengan 0 &lt;= t &lt;= 2pi,   -pi/2 &lt;=
s &lt;= pi/2. Kami mendistorsi ini dengan sebuah faktor d(t,s) =
(cos(4t)+cos(8s))/4.


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasAplikom5Luthfia25030630093-030.png](images/TugasAplikom5Luthfia25030630093-030.png)

Tentu saja, titik cloud juga dimungkinkan. Untuk memplot data titik
dalam ruang, kita membutuhkan tiga vektor untuk koordinat titik-titik
tersebut. Gayanya sama seperti di plot2d dengan points=true;


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasAplikom5Luthfia25030630093-031.png](images/TugasAplikom5Luthfia25030630093-031.png)

Dimungkinkan juga untuk memplot kurva dalam 3D. Dalam hal ini, lebih
mudah untuk menghitung titik-titik kurva. Untuk kurva di pesawat kami
menggunakan urutan koordinat dan parameter wire=true


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasAplikom5Luthfia25030630093-032.png](images/TugasAplikom5Luthfia25030630093-032.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasAplikom5Luthfia25030630093-033.png](images/TugasAplikom5Luthfia25030630093-033.png)

\>X=cumsum(normal(3,100)); ...  
\>     plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasAplikom5Luthfia25030630093-034.png](images/TugasAplikom5Luthfia25030630093-034.png)

EMT juga dapat memplot dalam mode anaglyph. Untuk melihat plot seperti
itu, Anda memerlukan kacamata merah/sian.


\>plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/TugasAplikom5Luthfia25030630093-035.png](images/TugasAplikom5Luthfia25030630093-035.png)

Seringkali, skema warna spektral digunakan untuk plot. Ini menekankan
ketinggian fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/TugasAplikom5Luthfia25030630093-036.png](images/TugasAplikom5Luthfia25030630093-036.png)

Euler juga dapat memplot permukaan berparameter, ketika parameternya
adalah nilai x-, y-, dan z dari gambar kotak persegi panjang dalam
ruang. Untuk demo berikut, kami mengatur parameter u- dan v-, dan
menghasilkan koordinat ruang dari ini.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasAplikom5Luthfia25030630093-037.png](images/TugasAplikom5Luthfia25030630093-037.png)

Berikut adalah contoh yang lebih rumit, yang megah dengan kacamata
merah/sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>     z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasAplikom5Luthfia25030630093-038.png](images/TugasAplikom5Luthfia25030630093-038.png)

# Plot Statistik

Plot bar juga dimungkinkan. Untuk ini, kita harus menyediakan


* 
x: vektor baris dengan n+1 elemen

* 
y: vektor kolom dengan n+1 elemen

* 
z: matriks nilai nxn.


z bisa lebih besar, tetapi hanya nilai nxn yang akan digunakan. Dalam
contoh, pertama-tama kita menghitung nilainya. Kemudian kita sesuaikan
x dan y, sehingga vektor berpusat pada nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/TugasAplikom5Luthfia25030630093-039.png](images/TugasAplikom5Luthfia25030630093-039.png)

Dimungkinkan untuk membagi plot permukaan menjadi dua atau lebih
bagian.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasAplikom5Luthfia25030630093-040.png](images/TugasAplikom5Luthfia25030630093-040.png)

Jika memuat atau menghasilkan matriks data M dari file dan perlu
memplotnya dalam 3D, Anda dapat menskalakan matriks ke [-1,1] dengan
scale(M), atau menskalakan matriks dengan &gt;zscale. Ini dapat
dikombinasikan dengan faktor penskalaan individu yang diterapkan
sebagai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/TugasAplikom5Luthfia25030630093-041.png](images/TugasAplikom5Luthfia25030630093-041.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasAplikom5Luthfia25030630093-042.png](images/TugasAplikom5Luthfia25030630093-042.png)

# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasAplikom5Luthfia25030630093-043.png](images/TugasAplikom5Luthfia25030630093-043.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kami ingin memutar kurva jantung di sekitar sumbu y. Berikut adalah
ungkapan, yang mendefinisikan hati: f(x,y) = (x^2 + y^2 - 1)^3 -
x^2.y^3. Selanjutnya kita atur x = r.cos(a),   y = r.sin(a).


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(
 3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Hal ini memungkinkan untuk mendefinisikan fungsi numerik, yang
memecahkan r, jika a diberikan. Dengan fungsi itu kita dapat memplot
jantung yang diputar sebagai permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/TugasAplikom5Luthfia25030630093-046.png](images/TugasAplikom5Luthfia25030630093-046.png)

Berikut ini adalah plot 3D dari gambar di atas yang diputar di sekitar
sumbu z. Kami mendefinisikan fungsi, yang menggambarkan objek.


\>function f(x,y,z) ...


      r=x^2+y^2;
      return (r+z^2-1)^3-r*z^3;
    endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,60,60],\>anaglyph):


![images/TugasAplikom5Luthfia25030630093-047.png](images/TugasAplikom5Luthfia25030630093-047.png)

# Plot 3D Khusus

Fungsi plot3d bagus untuk dimiliki, tetapi tidak memenuhi semua
kebutuhan. Selain rutinitas yang lebih mendasar, dimungkinkan untuk
mendapatkan plot berbingkai dari objek apa pun yang Anda suka.
Meskipun Euler bukan program 3D, ia dapat menggabungkan beberapa objek
dasar. Kami mencoba memvisualisasikan paraboloid dan garis
singgungnya.


\>function myplot ...


      y=0:0.01:1; x=(0.1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang framedplot() menyediakan frame, dan mengatur tampilan.


\>framedplot("myplot",[0.1,1,0,1,0,1],angle=-45°, ...  
\>     center=[0,0,-0.7],zoom=6):


![images/TugasAplikom5Luthfia25030630093-048.png](images/TugasAplikom5Luthfia25030630093-048.png)

Dengan cara yang sama, Anda dapat memplot bidang kontur secara manual.
Perhatikan bahwa plot3d() menyetel jendela ke fullwindow() secara
default, tetapi plotcontourplane() mengasumsikan itu.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/TugasAplikom5Luthfia25030630093-049.png](images/TugasAplikom5Luthfia25030630093-049.png)

# Animasi

Euler dapat menggunakan frame untuk menghitung animasi terlebih
dahulu. Salah satu fungsi yang memanfaatkan teknik ini adalah rotate.
Itu dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi
memanggil addpage() untuk setiap plot baru. Akhirnya itu menjiwai
plot. Silakan pelajari sumber rotasi untuk melihat lebih detail.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasAplikom5Luthfia25030630093-050.png](images/TugasAplikom5Luthfia25030630093-050.png)

# Menggambar Povray

Dengan bantuan file Euler povray.e, Euler dapat menghasilkan file
Povray. Hasilnya sangat bagus untuk dilihat. Anda perlu menginstal
Povray (32bit atau 64bit) dari http://www.povray.org/, dan meletakkan
sub-direktori "bin" dari Povray ke jalur lingkungan, atau mengatur
variabel "defaultpovray" dengan path lengkap yang menunjuk ke
"pvengine.exe". Antarmuka Povray dari Euler menghasilkan file Povray
di direktori home pengguna, dan memanggil Povray untuk mengurai
file-file ini. Nama file default adalah current.pov, dan direktori
default adalah eulerhome(), biasanya c:\Users\Username\Euler. Povray
menghasilkan file PNG, yang dapat dimuat oleh Euler ke dalam buku
catatan. Untuk membersihkan file-file ini, gunakan povclear(). Fungsi
pov3d memiliki semangat yang sama dengan plot3d. Ini dapat
menghasilkan grafik fungsi f(x,y), atau permukaan dengan koordinat
X,Y,Z dalam matriks, termasuk garis level opsional. Fungsi ini memulai
raytracer secara otomatis, dan memuat adegan ke dalam notebook Euler.
Selain pov3d(), ada banyak fungsi yang menghasilkan objek Povray.
Fungsi-fungsi ini mengembalikan string, yang berisi kode Povray untuk
objek. Untuk menggunakan fungsi ini, mulai file Povray dengan
povstart(). Kemudian gunakan writeln(...) untuk menulis objek ke file
adegan. Terakhir, akhiri file dengan povend(). Secara default,
raytracer akan dimulai, dan PNG akan dimasukkan ke dalam notebook
Euler. Fungsi objek memiliki parameter yang disebut "look", yang
membutuhkan string dengan kode Povray untuk tekstur dan hasil akhir
objek. Fungsi povlook() dapat digunakan untuk menghasilkan string ini.
Ini memiliki parameter untuk warna, transparansi, Phong Shading dll.
Perhatikan bahwa alam semesta Povray memiliki sistem koordinat lain.
Antarmuka ini menerjemahkan semua koordinat ke sistem Povray. Jadi
Anda dapat terus berpikir dalam sistem koordinat Euler dengan z
menunjuk vertikal ke atas, dan x,y,z sumbu dalam arti tangan kanan.
Anda perlu memuat file povray.


\>load povray;


Pastikan, direktori bin Povray ada di jalur. Jika tidak, edit variabel
berikut sehingga berisi path ke povray yang dapat dieksekusi.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Untuk kesan pertama, kami memplot fungsi sederhana. Perintah berikut
menghasilkan file povray di direktori pengguna Anda, dan menjalankan
Povray untuk ray tracing file ini. Jika Anda memulai perintah berikut,
GUI Povray akan terbuka, menjalankan file, dan menutup secara
otomatis. Karena alasan keamanan, Anda akan ditanya, apakah Anda ingin
mengizinkan file exe untuk dijalankan. Anda dapat menekan batal untuk
menghentikan pertanyaan lebih lanjut. Anda mungkin harus menekan OK di
jendela Povray untuk mengakui dialog awal Povray.


\>pov3d("x^2+y^2",zoom=3);


![images/TugasAplikom5Luthfia25030630093-051.png](images/TugasAplikom5Luthfia25030630093-051.png)

Kita dapat membuat fungsi menjadi transparan dan menambahkan hasil
akhir lainnya. Kami juga dapat menambahkan garis level ke plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=20°, ...  
\>     look=povlook(blue,0.2),level=-1:0.5:1,zoom=3.8);


![images/TugasAplikom5Luthfia25030630093-052.png](images/TugasAplikom5Luthfia25030630093-052.png)

Terkadang perlu untuk mencegah penskalaan fungsi, dan menskalakan
fungsi dengan tangan. Kami memplot himpunan titik di bidang kompleks,
di mana produk dari jarak ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=1.5, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=45°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/TugasAplikom5Luthfia25030630093-053.png](images/TugasAplikom5Luthfia25030630093-053.png)

# Merencanakan dengan Koordinat

Alih-alih fungsi, kita dapat memplot dengan koordinat. Seperti pada
plot3d, kita membutuhkan tiga matriks untuk mendefinisikan objek.
Dalam contoh kita memutar fungsi di sekitar sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,8)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,height=20°,axis=0,zoom=4,light=[10,-5,5]);


![images/TugasAplikom5Luthfia25030630093-054.png](images/TugasAplikom5Luthfia25030630093-054.png)

Dalam contoh berikut, kami memplot gelombang teredam. Kami
menghasilkan gelombang dengan bahasa matriks Euler. Kami juga
menunjukkan, bagaimana objek tambahan dapat ditambahkan ke adegan
pov3d. Untuk pembuatan objek, lihat contoh berikut. Perhatikan bahwa
plot3d menskalakan plot, sehingga cocok dengan kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=5,axis=0,add=povsphere([0,0,0.5],0.1,povlook(green)), ...  
\>     w=500,h=300);


![images/TugasAplikom5Luthfia25030630093-055.png](images/TugasAplikom5Luthfia25030630093-055.png)

Dengan metode bayangan canggih dari Povray, sangat sedikit titik yang
dapat menghasilkan permukaan yang sangat halus. Hanya di perbatasan
dan dalam bayang- bayang triknya mungkin menjadi jelas. Untuk ini,
kita perlu menambahkan vektor normal di setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaannya adalah [x,y,Z]. Kami menghitung dua turunan ke
x dan y ini dan mengambil produk silang sebagai normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kami mendefinisikan normal sebagai produk silang dari turunan ini, dan
mendefinisikan fungsi koordinat.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kami hanya menggunakan 25 poin.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/TugasAplikom5Luthfia25030630093-056.png](images/TugasAplikom5Luthfia25030630093-056.png)

Berikut ini adalah simpul Trefoil yang dilakukan oleh A. Busser di
Povray. Ada versi yang ditingkatkan dari ini dalam contoh. See:
Examples\Trefoil Knot | Trefoil Knot Untuk tampilan yang bagus dengan
tidak terlalu banyak titik, kami menambahkan vektor normal di sini.
Kami menggunakan Maxima untuk menghitung normal bagi kami. Pertama,
ketiga fungsi koordinat sebagai ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian kedua vektor turunan ke x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang normal, yang merupakan produk silang dari dua turunan.


\>dn &= crossproduct(dx,dy);


Kami sekarang mengevaluasi semua ini secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor normal adalah evaluasi dari ekspresi simbolik dn[i] untuk
i=1,2,3. Sintaks untuk ini adalah &amp;"ekspresi"(parameters). Ini adalah
alternatif dari metode pada contoh sebelumnya, di mana kita
mendefinisikan ekspresi simbolik NX, NY, NZ terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(gray), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/TugasAplikom5Luthfia25030630093-057.png](images/TugasAplikom5Luthfia25030630093-057.png)

Kami juga dapat menghasilkan grid dalam 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/TugasAplikom5Luthfia25030630093-058.png](images/TugasAplikom5Luthfia25030630093-058.png)

Dengan povgrid(), kurva dimungkinkan.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/TugasAplikom5Luthfia25030630093-059.png](images/TugasAplikom5Luthfia25030630093-059.png)

# Objek Povray

Di atas, kami menggunakan pov3d untuk memplot permukaan. Antarmuka
povray di Euler juga dapat menghasilkan objek Povray. Objek-objek ini
disimpan sebagai string di Euler, dan perlu ditulis ke file Povray.
Kami memulai output dengan povstart().


\>povstart(zoom=4);


Pertama kita mendefinisikan tiga silinder, dan menyimpannya dalam
string di Euler. Fungsi povx() dll. hanya mengembalikan vektor
[1,0,0], yang dapat digunakan sebagai gantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(green)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String berisi kode Povray, yang tidak perlu kita pahami pada saat itu.


\>c1


    cylinder { &lt;-1,0,0&gt;, &lt;1,0,0&gt;, 1
     texture { pigment { color rgb &lt;0.564706,0.0627451,0.0627451&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang Anda lihat, kami menambahkan tekstur ke objek dalam tiga
warna berbeda. Itu dilakukan oleh povlook(), yang mengembalikan string
dengan kode Povray yang relevan. Kita dapat menggunakan warna Euler
default, atau menentukan warna kita sendiri. Kami juga dapat
menambahkan transparansi, atau mengubah cahaya sekitar.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek persimpangan, dan menulis hasilnya
ke file.


\>writeln(povintersection([c1,c2,c3]));


Persimpangan tiga silinder sulit untuk divisualisasikan, jika Anda
belum pernah melihatnya sebelumnya.


\>povend;


![images/TugasAplikom5Luthfia25030630093-060.png](images/TugasAplikom5Luthfia25030630093-060.png)

Fungsi berikut menghasilkan fraktal secara rekursif. Fungsi pertama
menunjukkan, bagaimana Euler menangani objek Povray sederhana. Fungsi
povbox() mengembalikan string, yang berisi koordinat kotak, tekstur,
dan hasil akhir.


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">      if n==1 then writeln(onebox(x,y,z,h));
      else
        h=h/3;
        fractal(x,y,z,h,n-1);
        fractal(x+2*h,y,z,h,n-1);
        fractal(x,y+2*h,z,h,n-1);
        fractal(x,y,z+2*h,h,n-1);
        fractal(x+2*h,y+2*h,z,h,n-1);
        fractal(x+2*h,y,z+2*h,h,n-1);
        fractal(x,y+2*h,z+2*h,h,n-1);
        fractal(x+2*h,y+2*h,z+2*h,h,n-1);
        fractal(x+h,y+h,z+h,h,n-1);
      endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


![images/TugasAplikom5Luthfia25030630093-061.png](images/TugasAplikom5Luthfia25030630093-061.png)

Perbedaan memungkinkan memotong satu objek dari yang lain. Seperti
persimpangan, ada bagian dari objek CSG Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kami mendefinisikan objek di Povray, alih-alih
menggunakan string di Euler. Definisi ditulis ke file segera.
Koordinat kotak -1 berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini di povobject(), yang mengembalikan
string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kami menghasilkan kubus kedua, dan memutar dan menskalakannya sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita ambil selisih kedua benda tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/TugasAplikom5Luthfia25030630093-062.png](images/TugasAplikom5Luthfia25030630093-062.png)

# Fungsi Implisit

Povray dapat memplot himpunan di mana f(x,y,z)=0, seperti parameter
implisit di plot3d. Namun, hasilnya terlihat jauh lebih baik. Sintaks
untuk fungsinya sedikit berbeda. Anda tidak dapat menggunakan output
dari ekspresi Maxima atau Euler.


\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan sintaks yang berbeda dalam
ekspresi.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/TugasAplikom5Luthfia25030630093-063.png](images/TugasAplikom5Luthfia25030630093-063.png)

# Objek Jala

Dalam contoh ini, kami menunjukkan cara membuat objek mesh, dan
menggambarnya dengan informasi tambahan. Kami ingin memaksimalkan xy
di bawah kondisi x+y=1 dan menunjukkan sentuhan tangensial dari garis
level.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kami tidak dapat menyimpan objek dalam string seperti sebelumnya,
karena terlalu besar. Jadi kita mendefinisikan objek dalam file Povray
menggunakan declare. Fungsi povtriangle() melakukan ini secara
otomatis. Itu dapat menerima vektor normal seperti pov3d().


Berikut ini mendefinisikan objek mesh, dan langsung menulisnya ke
dalam file.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram, yang akan berpotongan dengan
permukaan.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tulis permukaan dikurangi dua cakram.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tulis dua persimpangan.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tulis titik maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu dan selesaikan


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/TugasAplikom5Luthfia25030630093-064.png](images/TugasAplikom5Luthfia25030630093-064.png)

# Anaglyph di Povray

Untuk menghasilkan anaglyph untuk kacamata merah/sian, Povray harus
berjalan dua kali dari posisi kamera yang berbeda. Ini menghasilkan
dua file Povray dan dua file PNG, yang dimuat dengan fungsi
loadanaglyp(). Tentu saja, Anda memerlukan kacamata merah/sian untuk
melihat contoh berikut dengan benar. Fungsi pov3d() memiliki sakelar
sederhana untuk menghasilkan anaglyphs.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/TugasAplikom5Luthfia25030630093-065.png](images/TugasAplikom5Luthfia25030630093-065.png)

Jika Anda membuat adegan dengan objek, Anda perlu menempatkan generasi
adegan ke dalam fungsi, dan menjalankannya dua kali dengan nilai yang
berbeda untuk parameter anaglyph.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semua ini. Parameternya seperti di
povstart() dan povend() digabungkan.


\>povanaglyph("myscene",zoom=4.5);


![images/TugasAplikom5Luthfia25030630093-066.png](images/TugasAplikom5Luthfia25030630093-066.png)

# Mendefinisikan Objek sendiri

Antarmuka Povray Euler berisi banyak objek. Tapi Anda tidak terbatas
pada ini. Anda dapat membuat objek sendiri, yang menggabungkan objek
lain, atau objek yang sama sekali baru. Kami mendemonstrasikan sebuah
torus. Perintah Povray untuk ini adalah "torus". Jadi kami
mengembalikan string dengan perintah ini dan parameternya. Perhatikan
bahwa torus selalu berpusat di titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Inilah torus pertama kami.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita gunakan objek ini untuk membuat torus kedua, diterjemahkan
dan diputar.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita menempatkan objek-objek ini ke dalam sebuah adegan.
Untuk tampilan, kami menggunakan Phong Shading.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
&gt;povend();


calls the Povray program. However, in case of errors, it does not
display the error. You should therefore use


&gt;povend(&lt;exit);


if anything did not work. This will leave the Povray window open.


\>povend(h=320,w=480);


![images/TugasAplikom5Luthfia25030630093-067.png](images/TugasAplikom5Luthfia25030630093-067.png)

Berikut adalah contoh yang lebih rumit. Kami memecahkan Ax &lt;= b, x &gt;=
0, c.x -&gt; Max. dan menunjukkan titik layak dan optimal dalam plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa, apakah contoh ini memiliki solusi sama
sekali.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, sudah.


Selanjutnya kita mendefinisikan dua objek. Yang pertama adalah pesawat


$$a \cdot x \leq b$$\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian kita mendefinisikan persimpangan dari semua setengah ruang
dan sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Kita sekarang dapat merencanakan adegannya.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut ini adalah lingkaran di sekitar optimal.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>   povlook(red,0.9)));


Dan kesalahan ke arah yang optimal.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kami menambahkan teks ke layar. Teks hanyalah objek 3D. Kita perlu
menempatkan dan memutarnya menurut pandangan kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=125°)); ...  
\>   povend();


![images/TugasAplikom5Luthfia25030630093-069.png](images/TugasAplikom5Luthfia25030630093-069.png)

# Lebih Banyak Contoh

Anda dapat menemukan beberapa contoh lagi untuk Povray di Euler di
file berikut.


  <a href="Examples/Dandelin Spheres.html">Examples/Dandelin Spheres</a>


  <a href="Examples/Donat Math.html">Examples/Donat Math</a>


  <a href="Examples/Trefoil Knot.html">Examples/Trefoil Knot</a>


  <a href="Examples/Optimization by Affine Scaling.html">Examples/Optimization by Affine Scaling</a>


# Dandelin Spheres

Bola Dandelin adalah dua bola yang berada di dalam kerucut dan
menyinggung bidang pemotong kerucut. Titik singgung bola dengan bidang
adalah fokus elips hasil perpotongan kerucut dengan bidang tersebut.
Contoh ini menghitung pusat dan jari-jari kedua bola, lalu
menggambarnya dalam 2D dan 3D dengan Povray.


Pertama, kita menghitung jari-jari bola-bola tersebut.


Jika Anda melihat gambar di bawah ini, Anda akan melihat bahwa kita
membutuhkan dua lingkaran yang menyentuh dua garis yang membentuk
kerucut, dan satu garis yang membentuk bidang yang memotong kerucut
tersebut.


Kami menggunakan berkas geometri Euler untuk ini.


\>load geometry;


Pertama, dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian baris ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasAplikom5Luthfia25030630093-070.png](images/TugasAplikom5Luthfia25030630093-070.png)

Sekarang kita ambil sebuah titik umum pada sumbu y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jarak ke g1.


\>d1 &= distance(P,projectToLine(P,g1))


    
                               2               2  2
                              a  u      2     a  u
                       sqrt((------ - u)  + ---------)
                              2               2     2
                             a  + 1         (a  + 1)
    

Hitung jarak ke g.


\>d &= distance(P,projectToLine(P,g))


    
                                                    2
                             u + 2     2   (2 u - 1)
                       sqrt((----- - u)  + ----------)
                               5               25
    

Kemudian, carilah titik pusat dari kedua lingkaran tersebut, di mana
jaraknya sama.


\>sol &= solve(d1^2=d^2,u)


    
                                 2           2
                 - sqrt(5) sqrt(a  + 1) + 2 a  + 2
            [u = ---------------------------------, 
                                2
                             4 a  - 1
                                                        2           2
                                          sqrt(5) sqrt(a  + 1) + 2 a  + 2
                                      u = -------------------------------]
                                                        2
                                                     4 a  - 1
    

Ada dua solusi.


Kami mengevaluasi solusi simbolik, dan menemukan kedua pusat, serta
kedua jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambarlah lingkaran-lingkaran tersebut pada gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasAplikom5Luthfia25030630093-071.png](images/TugasAplikom5Luthfia25030630093-071.png)

## Plot dengan Povray

Sekarang gambar dalam 3D dengan Povray. Kita memuat fungsi Povray dan
memulai adegan.


Pertama, kita memuat fungsi povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Selanjutnya kita menulis kedua bola tersebut ke dalam file Povray.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);

\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita menghasilkan bidang yang dibatasi oleh kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita membuat dua titik pada lingkaran, di mana bola-bola
tersebut menyentuh kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita menghasilkan dua titik di mana bola-bola tersebut
menyentuh bidang. Ini adalah fokus dari elips tersebut.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita menghitung perpotongan P1P2 dengan bidang tersebut.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita menghasilkan pita abu-abu, di mana bola-bola tersebut
menyentuh kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Tutup file tersebut, lalu jalankan program Povray.


\>povend();


![images/TugasAplikom5Luthfia25030630093-072.png](images/TugasAplikom5Luthfia25030630093-072.png)

Untuk kacamata merah/sian, adegan di atas dibungkus dalam sebuah
fungsi bernama scene, lalu dirender dengan povanaglyph(). Isi fungsi
scene sama dengan seluruh perintah writeln di atas, mulai dari
povstart sampai sebelum povend.


\>function scene () ...


     global a,u,dd,g,g1,defaultpointsize;
     writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
     writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
     writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
     gp=g();
     pc=povcone([0,0,0],0,[0,0,a],1,"");
     vp=[gp[1],0,gp[2]]; dp=gp[3];
     writeln(povplane(vp,dp,povlook(blue,0.5),pc));
     P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
     writeln(povpoint(P1,povlook(yellow)));
     P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
     writeln(povpoint(P2,povlook(yellow)));
     P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
     writeln(povpoint(P3,povlook(yellow)));
     P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
     writeln(povpoint(P4,povlook(yellow)));
     t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
     writeln(povpoint(P5,povlook(yellow)));
     writeln(povsegment(P1,P2,povlook(yellow)));
     writeln(povsegment(P5,P3,povlook(yellow)));
     writeln(povsegment(P5,P4,povlook(yellow)));
     pcw=povcone([0,0,0],0,[0,0,a],1.01);
     pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
     writeln(povintersection([pcw,pc1],povlook(gray)));
     pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
     writeln(povintersection([pcw,pc2],povlook(gray)));
     endfunction
</pre>
\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/TugasAplikom5Luthfia25030630093-073.png](images/TugasAplikom5Luthfia25030630093-073.png)

# Donat Math

Pertama-tama, mari kita buat donat yang benar-benar bagus. Kita
menggunakan Povray untuk itu dengan shading Phong. Perintah-perintah
ini hanya berfungsi jika Anda telah menginstal Povray dengan benar.


\>load povray;

\>povstart(angle=0,height=40°);

\>function povdonat (r1,r2,look="") := "torus {"+r1+","+r2+look+"}";

\>writeln(povobject(povdonat(1,0.5),povlook(red,\>phong),xrotate(90°)));

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

\>povend();


![images/TugasAplikom5Luthfia25030630093-074.png](images/TugasAplikom5Luthfia25030630093-074.png)

Torus adalah bayangan dari silinder berdasarkan pemetaan berikut.


\>function phi(x,t,z) &= [x\*cos(t),x\*sin(t),z]


    
                           [cos(t) x, sin(t) x, z]
    

Bagi Euler, kita membutuhkan koordinat x, y, dan z dari pemetaan ini.


\>function phix(x,t,z) &= phi(x,t,z)[1];

\>function phiy(x,t,z) &= phi(x,t,z)[2];

\>function phiz(x,t,z) &= phi(x,t,z)[3];


Sekarang kita membuat silinder dengan lingkaran yang berpusat di x=R,
y=0, z=0 dengan tinggi 2pi.


\>s=linspace(0,2pi,40); t=s';

\>R=1; r=0.5;

\>x=R+r\*cos(s); y=t; z=r\*sin(s);

\>pov3d(x,y,z,zoom=4);


![images/TugasAplikom5Luthfia25030630093-075.png](images/TugasAplikom5Luthfia25030630093-075.png)

Transformasi phi memetakan silinder ini ke donat. Setiap titik
dipetakan dengan phi.


\>X=phix(x,y,z); Y=phiy(x,y,z); Z=phiz(x,y,z);

\>pov3d(X,Y,Z,zoom=3.8);


![images/TugasAplikom5Luthfia25030630093-076.png](images/TugasAplikom5Luthfia25030630093-076.png)

Berikut adalah gambar yang sama dalam Euler. Kita menggunakan -Z,
karena bayangan Euler default didasarkan pada sisi permukaan yang
benar.


\>plot3d(X,Y,-Z,\>hue,zoom=3):


    Matrix 53x17 and 11x11 not compatible in size!
    computehue:
        O=ones(size(x,y,z));
    framedsolidhue:
        hue=computehue(x1,y1,z1,light,amb,max,huecolor); 
    Try "trace errors" to inspect local variables after errors.
    plot3d:
        =cp,=cplevel,=cpcolor,=cpdelta,=linewidth);

Gambar berikut adalah Anaglif untuk kacamata merah/sian yang
menunjukkan kerangka kawat torus dengan detail yang lebih sedikit.


\>s=linspace(0,2pi,10); t=s'; ...  
\>   R=1; r=0.5; ...  
\>   X=phix(R+r\*cos(s),t,r\*sin(s)); ...  
\>   Y=phiy(R+r\*cos(s),t,r\*sin(s)); ...  
\>   Z=phiz(R+r\*cos(s),t,r\*sin(s)); ...  
\>   plot3d(X,Y,Z,\>wire,zoom=5,<frame,\>anaglyph):


![images/TugasAplikom5Luthfia25030630093-077.png](images/TugasAplikom5Luthfia25030630093-077.png)

Anda membutuhkan kacamata merah/sian untuk dapat menikmati gambar ini.


## Volume dan Permukaan

Volume sebuah Donat dapat dihitung dengan teorema sentroid Pappus.
Teorema ini menyatakan bahwa untuk suatu area A pada bidang yang
diputar mengelilingi satu sumbu, yang tidak memotong area tersebut dan
berada pada bidang yang sama, maka


$$V=Ad=2\pi r_cA$$di mana A adalah luas, dan d adalah panjang lingkaran yang dilalui
pusat gravitasi A dalam satu putaran.


Untuk donat dengan jari-jari mayor 1 dan jari-jari minor 1/2, kita
memutar area A berikut.


\>t=linspace(0,2pi,100); ...  
\>   plot2d(1+cos(t)/2,sin(t)/2,\>filled,r=2); ...  
\>   ctext("A",toscreen(1,0)); ...  
\>   plot2d(-1+cos(t)/2,sin(t)/2,\>filled,\>add,style="O",r=2); ...  
\>   insimg;


![images/TugasAplikom5Luthfia25030630093-079.png](images/TugasAplikom5Luthfia25030630093-079.png)

Dengan jari-jari mayor R dan jari-jari minor r, kita peroleh


$$V=2\pi R\,\pi r^2=2\pi^2Rr^2$$Rumus Pappus dapat diturunkan dengan cara yang sederhana, jika kita
membayangkan sebuah elemen kecil dA dengan luas A pada jari-jari r.
Dengan memutarnya, akan terbentuk tabung kecil dengan volume tertentu.


$$dV=2\pi r\,dA$$Kesimpulannya, kita melihat bahwa kita harus mengintegrasikan r di
atas A, yang sama dengan nilai rata-rata r pada A. Memang benar.


$$r_c=\frac{1}{A}\int r\,dA$$\>2\*pi^2\*1\*0.5^2


    4.93480220054

Menggunakan rumus transformasi


$$\mathrm{Vol}\,\phi(K)=\int_K \det D(\phi)$$juga mudah. Bahkan, determinannya sama dengan x


\>&jacobian(phi(x,y,z),[x,y,z]), &det(%)|trigreduce


    
                          [ cos(y)  - x sin(y)  0 ]
                          [                       ]
                          [ sin(y)   x cos(y)   0 ]
                          [                       ]
                          [   0         0       1 ]
    
    
                                      x
    

Jadi kita harus mengintegrasikan x di atas silinder.


$$\int_0^{2\pi}\int_A x\,dA\,d\phi=2\pi r_C A$$Luas permukaan Torus dapat dihitung dengan teorema kedua Pappus.


$$S=2\pi s_cL$$i mana L adalah panjang lintasan di sekitar A, dan sc adalah pusat
gravitasi lintasan. Untuk Torus kita, kita mendapatkan


$$S=(2\pi R)(2\pi r)=4\pi^2rR$$\>4\*pi^2\*1\*0.5


    19.7392088022

Untuk torus (seperti halnya bola), mengubah jari-jari minor dengan
nilai kecil dr akan mengubah volume sebesar Sdr. Dengan demikian, luas
permukaannya adalah turunan dari volume terhadap r.


\>&diff(2\*pi^2\*R\*r^2,r)


    
                                      2
                                  4 pi  r R
    

## Potongan

Kami suka memotong donat dengan bidang y=c, dan mempelajari
potongan-potongan ini.


Perintah-perintah berikut memanggil Povray untuk menghasilkan versi
terpotong dari donat kita.


\>povstart(angle=0°,height=40°,light=[0,-0.1,1],zoom=3.6);

\>donat=povobject(povdonat(1,0.5),xrotate(90°));


Sekarang kita mendefinisikan sebuah fungsi yang menghasilkan silinder
untuk pemotongan tersebut.


\>function cut(y1,y2) := povcylinder([0,y1,0],[0,y2,0],2);


Sekarang, sebuah vektor untuk potongan-potongannya.


\>a=linspace(-1.5,1.5,21);


Silinder pemotong disimpan dalam vektor string.


\>s=[]; for i=1 to (length(a)-1)/2; s=s|cut(a[2\*i],a[2\*i+1]); end;


Bentuklah gabungan dari potongan-potongan tersebut.


\>cuts=povunion(s);


Dan tuliskan bentuk donat tanpa potongan ke dalam file tersebut.


\>writeln(povdifference(donat,cuts,povlook(red)));

\>povend();


![images/TugasAplikom5Luthfia25030630093-087.png](images/TugasAplikom5Luthfia25030630093-087.png)

Kita tidak dapat melakukan hal yang sama di Euler. Tetapi ada plot
implisit, yang membutuhkan rumus untuk permukaan donat. Untuk
menurunkan rumus ini, kita menghitung jarak suatu titik ke lingkaran
pusat donat.


$$\sqrt{\left(\sqrt{x^2+y^2}-R\right)^2+z^2}$$Ini harus sama dengan r.


\>expr &= (sqrt(x^2+y^2)-R)^2+z^2-r^2


    
                               2    2      2    2    2
                        (sqrt(y  + x ) - R)  + z  - r
    

\>plot3d(expr,implicit=1,r=1.5,<frame,zoom=5,\>user,title="Putar gambar"):


![images/TugasAplikom5Luthfia25030630093-089.png](images/TugasAplikom5Luthfia25030630093-089.png)

Untuk selanjutnya, Anda perlu kacamata merah/sian Anda lagi.


\>plot3d(expr,implicit=1,r=1.5,<frame,zoom=5,height=40°,n=20,\>anaglyph):


![images/TugasAplikom5Luthfia25030630093-090.png](images/TugasAplikom5Luthfia25030630093-090.png)

Untuk plot implisit dari potongan-potongan tersebut, kita perlu
mengganti y=c dan kemudian mentransformasikan dengan z=y ke bidang xy.


\>expr1 &= expr with y=c with z=y


    
                               2    2      2    2    2
                        (sqrt(x  + c ) - R)  + y  - r
    

Berikut beberapa potongan untuk y=0.4,0.5,0.6,0.7.


\>figure(2,2); ...  
\>   for k=1:4; figure(k); plot2d(&expr1 with c=0.3+k\*0.1,r=1.5,level=0); end; ...  
\>   figure(0):


![images/TugasAplikom5Luthfia25030630093-091.png](images/TugasAplikom5Luthfia25030630093-091.png)

# Trefoil Knot

Simpul trefoil adalah kurva tertutup di ruang yang membentuk simpul
tiga daun. Di sini permukaan tabung di sekeliling kurva digambar
dengan plot3d dan Povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Permukaan simpul digambar sebagai permukaan parametrik dengan dua
parameter u dan v. Pasangan gambar kedua memakai modus anaglif.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)'; ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=3.2);

\>plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],anaglyph=1,zoom=2.2):


![images/TugasAplikom5Luthfia25030630093-092.png](images/TugasAplikom5Luthfia25030630093-092.png)

Tampilan anaglif 3D dari simpul ini.


\>plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],anaglyph=1,zoom=2.2):


![images/TugasAplikom5Luthfia25030630093-093.png](images/TugasAplikom5Luthfia25030630093-093.png)

Gunakan kacamata merah/sian untuk melihat ini.


Ganti angka '3' dengan '5' dan Anda akan mendapatkan simpul 5_1. Tentu
saja, simpul torus apa pun dapat diperoleh dengan cara ini...


\>x:=(4\*(1+.4\*sin(5\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.4\*sin(5\*v))+cos(u))\*sin(2\*v); z=sin(u)+2\*cos(5\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1], ...  
\>   zoom=2.8,anaglyph=1):


![images/TugasAplikom5Luthfia25030630093-094.png](images/TugasAplikom5Luthfia25030630093-094.png)

Saya mencoba menjelaskan hal ini, dan memperbaiki tampilannya dengan
membuat radius tabung lebih konsisten.


Pertama, kurva tersebut didasarkan pada kurva dengan koordinat
berikut.


\>function fx (t) &= 4\*(1+sin(3\*t)/3)\*sin(2\*t)


    
                                      sin(3 t)
                          4 sin(2 t) (-------- + 1)
                                         3
    

\>function fy (t) &= 4\*(1+sin(3\*t)/3)\*cos(2\*t)


    
                                      sin(3 t)
                          4 cos(2 t) (-------- + 1)
                                         3
    

Kurva-kurva ini mengelilingi lingkaran satuan dua kali dengan
pergantian jari-jari secara periodik.


\>t=linspace(-pi,pi,400); ...  
\>   plot2d(fx(t),fy(t),r=5):


![images/TugasAplikom5Luthfia25030630093-095.png](images/TugasAplikom5Luthfia25030630093-095.png)

Jika kita menambahkan ketinggian pada kurva ini, kita akan mendapatkan
kurva yang membentuk simpul 3D.


\>function fz(t) &= 2\*cos(3\*t)


    
                                  2 cos(3 t)
    

Putar gambar dengan tombol kursor untuk mendapatkan gambaran
simpulnya. Atau tekan 'a' untuk menghasilkan anaglif, jika Anda
memiliki kacamata merah/sian.


\>plot3d(fx(t),fy(t),fz(t),wire=1,\>user,zoom=4,<frame, ...  
\>   title=" Press cursor keys, a, space, or return."):


![images/TugasAplikom5Luthfia25030630093-096.png](images/TugasAplikom5Luthfia25030630093-096.png)

\>function f(t) &= [fx(t),fy(t),fz(t)]


    
                         sin(3 t)                   sin(3 t)
            [4 sin(2 t) (-------- + 1), 4 cos(2 t) (-------- + 1), 
                            3                          3
                                                               2 cos(3 t)]
    

Selanjutnya kita tambahkan tabung pada bagian lengkung.


Alih-alih sekadar memutar lingkaran di sekitar sumbu x, kita
menghitung vektor turunan dari kurva tersebut.


\>function df(t) &= diff(f(t),t)


    
                         sin(3 t)
            [8 cos(2 t) (-------- + 1) + 4 sin(2 t) cos(3 t), 
                            3
                                              sin(3 t)
            4 cos(2 t) cos(3 t) - 8 sin(2 t) (-------- + 1), - 6 sin(3 t)]
                                                 3
    

\>function w1(t) &= [df(t)[2],-df(t)[1],0]


    
                                               sin(3 t)
            [4 cos(2 t) cos(3 t) - 8 sin(2 t) (-------- + 1), 
                                                  3
                                   sin(3 t)
                     - 8 cos(2 t) (-------- + 1) - 4 sin(2 t) cos(3 t), 0]
                                      3
    

\>function w2(t) &= crossproduct(df(t),w1(t));

\>function g(s,t,r) &= f(t)+r\*(cos(s)\*w1(t)/norm(w1(t))+sin(s)\*w2(t)/norm(w2(t)));

\>function gx(s,t) &= g(s,t,r)[1];

\>function gy(s,t) &= g(s,t,r)[2];

\>function gz(s,t) &= g(s,t,r)[3];

\>s=linspace(pi,-pi,160)';

\>r=1;

\>fullwindow; plot3d(gx(s,t),gy(s,t),gz(s,t),\>hue, ...  
\>   <frame,zoom=3.8,max=0.7,amb=0):


![images/TugasAplikom5Luthfia25030630093-097.png](images/TugasAplikom5Luthfia25030630093-097.png)

## Menggunakam Povray

Gambar yang sama dengan Povray memberi bayangan cahaya yang lebih
halus.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

\>pov3d(gx(s,t),gy(s,t),gz(s,t),zoom=5,axis=0, ...  
\>   look=povlook(gray,\>phong));


![images/TugasAplikom5Luthfia25030630093-098.png](images/TugasAplikom5Luthfia25030630093-098.png)

Adegan berikut membutuhkan waktu cukup lama untuk ditulis dan
diproses. Mohon bersabar. Di sistem saya, prosesnya memakan waktu
sekitar 30 detik.


\>pov3d(gx(s,t),gy(s,t),gz(s,t),zoom=5,axis=0, ...  
\>   look=povlook(gray,),\>anaglyph);


![images/TugasAplikom5Luthfia25030630093-099.png](images/TugasAplikom5Luthfia25030630093-099.png)

\>povclear();


# Optimization by Affine Scaling

Oleh R. Grothmann


Kita mendemonstrasikan sebuah metode untuk optimasi dari Vanderbei dan
penulis lain pada tahun 1985-1986. Ada implementasi metode ini di
Euler, yang mungkin berguna.


Pertama, kita mendemonstrasikan metode titik dalam (inner method)
untuk contoh berikut.


$$x+y+z=3,\qquad x,y,z\ge0$$$$x+2y+3z\to\text{Min.}$$Penyelesaiannya adalah [3,0,0].


\>shortformat; A=[1,1,1]; b=[3]; c=[1,2,3]; x=[1;1;1];


Jika kita mulai dengan x ini, kita mendapatkan nilai target 6.


\>c.x


    6

Metode titik dalam bergerak dari x&gt;0 ke x&gt;0 dengan menggunakan arah
turun (direction of descent). Untuk menemukan arah seperti itu, kita
memproyeksikan c ke kernel dari A.


Pertama kita memproyeksikan c ke bayangan (image) dari A', yang tegak
lurus terhadap kernel dari A.


\>y=fit(A',c')


    2

Dalam kasus kita, metode Gram-Schmidt dapat digunakan.


\>(A.c')/(A.A')


    2

Sekarang kita mencari proyeksi ke kernel dari A. latex: v=c-A^Ty


\>v=c'-A'.y


           -1 
            0 
            1 

Kita dapat berjalan ke arah ini sampai mencapai batas. Sebagai
gantinya, kita hanya berjalan setengah jalan, dan tetap berada di
dalam kuadran positif.


\>xnew=x-v/2


          1.5 
            1 
          0.5 

Nilai yang baru lebih baik. Ingat, kita meminimumkan!


\>c.xnew


    5

Untuk langkah berikutnya, kita menggunakan matriks transformasi.


$$D=\begin{pmatrix}x_1&&\\&\ddots&\\&&x_n\end{pmatrix}^{-1}$$Ini menghasilkan masalah yang setara.


$$AD\tilde x=b,\qquad \tilde x>0$$$$c^TD\tilde x\to\text{Min.}$$Triknya adalah bahwa x sekarang menjadi vektor (1,1,1), yang berada di
tengah kuadran positif, dan menjanjikan penurunan yang cepat.


\>x=xnew; d=x'; tA=A\*d; tc=d\*c;


Kita melakukan hal yang sama seperti di atas pada masalah yang setara.


\>y=fit(tA',tc');


Kita mendapatkan arah turun.


\>v=tc'-tA'.y


     -0.64286 
      0.57143 
      0.78571 

Kita dapat berjalan sejauh nilai berikut.


\>lambda=max(1/v')


    1.75

Tetapi kita hanya berjalan setengah dari jarak itu. Perhatikan bahwa
kita berjalan menjauhi vektor (1,1,1).


\>txnew=1-lambda\*v/2


       1.5625 
          0.5 
       0.3125 

Transformasikan kembali.


\>xnew=txnew\*d'


       2.3438 
          0.5 
      0.15625 

Nilainya memang lebih kecil.


\>c.txnew


    3.5

Proses ini disebut penskalaan affine (affine scaling).


Kita memuat file yang berisi fungsinya. Fungsi ini belum menjadi
bagian inti Euler.(File: affinescaling.e)


\>load affinescaling;


Berikut adalah rincian implementasinya.


\>type affinescaling


    function affinescaling (A: real, b: column real, c: vector real,  ..
    gamma: number positive, x: none column real, history, infinite ..
    )
    
    ## Default for gamma : 0.9
    ## Default for x : none
    ## Default for history : 0
    ## Default for infinite : 4.5036e+11
    
        n=cols(A);
        if x==none then
            u=b-sum(A);
            A=A|u;
            x=ones(cols(A),1);
            c=c|infinite;
        endif;
        z=c.x;
        if history then X=x; endif;
        repeat
            d=ones(1,cols(A));
            d=x';
            tA=A*d; tc=c*d;
            y=fit(tA',tc');
            v=tc'-tA'.y;
            while !all(v~=0);
            if all(v&lt;=0) then
                error("Problem unbounded");
            endif;
            i=nonzeros(v&gt;0);
            lambda=gamma/max(v[i]');
            tx=x/d'-lambda*v;
            x=d'*tx;
            znew=c.x;
            if history then X=X|x; endif;
            while znew&lt;z;
            z=znew;
        end
        if history then return {x[1:n],X[1:n]};
        else return x[1:n];
        endif;
    endfunction

\>{xopt,X}=affinescaling(A,b,c,gamma=0.5,x=[1,1,1]',\>history); xopt,


            3 
            0 
            0 

Kita dapat memplot titik-titiknya dalam 3D menggunakan Povray. Ini
hanya berfungsi jika Povray sudah terpasang dan direktori "bin"-nya
ada di variabel lingkungan PATH.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

\>povstart(distance=9,center=[0,0,1],angle=140°);

\>loop 1 to 8; writeln(povpoint(X[:,#]',povlook(red),0.05)); end;

\>writeAxes(-0.5,3,-0.5,3,-0.5,3);

\>writeln(povplane([1,1,1],3,povlook(blue,0.5),povbox([0,0,0],[4,4,4],look="")));

\>povend();


![images/TugasAplikom5Luthfia25030630093-105.png](images/TugasAplikom5Luthfia25030630093-105.png)

## Masalah Lain

Sebagai contoh sederhana kedua, kita mendemonstrasikan masalah
berikut.


$$x_1+x_2\le1000,\qquad 4x_1+5x_2\le4500,\qquad x_1,x_2\ge0$$$$5x_1+6x_2\to\max$$Ini ditulis sebagai berikut (dengan variabel slack).


\>A=[1,1;4,5]|id(2)


            1         1         1         0 
            4         5         0         1 

\>b=[1000;4500]


         1000 
         4500 

\>c=-[5,6,0,0]


    [-5,  -6,  0,  0]

Metode simpleks tidak mengalami masalah sama sekali.


\>simplex(A,b,c,eq=0,\>min,\>check)


          500 
          500 
            0 
            0 

Algoritmanya juga bekerja. Namun, hasilnya hanya berupa hampiran. Kita
dapat mulai dari sana untuk menemukan titik sudut terdekat.


\>affinescaling(A,b,c)


       499.99 
       500.01 
            0 
            0 

## Elips

Contoh lain adalah


$$\cos(\phi)x+2\sin(\phi)y\le1,\qquad x,y\ge0$$$$x+y\to\text{Max.}$$Sudutnya berjalan dari 0 sampai 90 derajat. Himpunan layaknya berupa
elips.


\>phi=linspace(0,pi/2,50)'; A=cos(phi)|2\*sin(phi);

\>b=ones(rows(A),1);

\>c=[1,1];


Menggunakan metode simpleks.


\>xopt=simplex(A,b,c,\>max,\>check)


      0.89814 
         0.22 

Mari kita plot himpunan layaknya.


\>P=feasibleArea(A,b);

\>plot2d(P[1],P[2],a=-0.2,b=1,c=-0.2,d=1,\>filled);

\>plot2d(xopt[1],xopt[2],\>points,\>add):


![images/TugasAplikom5Luthfia25030630093-110.png](images/TugasAplikom5Luthfia25030630093-110.png)

Sekarang kita tambahkan variabel slack, dan menggunakan penskalaan
affine.


\>tA=A|id(rows(A));

\>tc=-c|zeros(1,rows(A));


Kita memilih titik dalam dengan menghitung semua variabel slack.


\>x=[0.1,0.1]'; x=x\_(b-A.x);

\>{xopt,X}=affinescaling(tA,b,tc,0.5,x,\>history);


Kita membuang variabel slack, dan mendapatkan hasil yang sama.


\>xopt[1:2]


      0.89814 
         0.22 

Tetapi lintasan yang ditempuh algoritma ini cukup berbeda dari metode
simpleks, yang berjalan mengitari titik-titik sudut di batas.


\>plot2d(X[1],X[2],\>add):


![images/TugasAplikom5Luthfia25030630093-111.png](images/TugasAplikom5Luthfia25030630093-111.png)

Berikut adalah banyaknya langkah yang ditempuh algoritma.


\>cols(X)


    29

Dengan gamma=0,9, algoritma membutuhkan langkah yang lebih sedikit.


\>{xopt,X}=affinescaling(tA,b,tc,0.9,x,\>history);

\>cols(X)


    17

\>plot2d(X[1],X[2],color=blue,\>add):


![images/TugasAplikom5Luthfia25030630093-112.png](images/TugasAplikom5Luthfia25030630093-112.png)

## Masalah Dual

Lebih baik menggunakan masalah dual di sini, karena matriksnya hanya
berukuran 2x51.


\>lopt=affinescaling(A',c',b');


Kita mencari dua lambda yang aktif.


\>{xs,js}=sort(-lopt); j=js[1:cols(A)]


           16 
           15 

Kemudian kita menyelesaikan untuk mendapatkan solusi primal.


\>x=A[j]\\b[j]


      0.89814 
         0.22 

# Latihan Soal

Variabel simbolik dari bagian sebelumnya dihapus dahulu agar tidak
bentrok dengan variabel pada latihan.


\>&kill(a,d,g,P,sol,u,fx,fy,fz,f,df,w1,w2,gx,gy,gz,phi,phix,...  
\>   phiy,phiz,X,Y,Z,N,NX,NY,NZ,dx,dy,dn,x,y,z,r,s,t,ekspresi,fr)


    
                                     done
    

## Soal 1

Gambarkan permukaan z=x^2-x-6+y^2, yaitu fungsi kuadrat f(x)=x^2-x-6
yang diperluas dengan suku y^2, lalu tentukan nilai minimumnya.


\>plot3d("x^2-x-6+y^2",r=4,title="z=x^2-x-6+y^2"):


![images/TugasAplikom5Luthfia25030630093-113.png](images/TugasAplikom5Luthfia25030630093-113.png)

\>x=0.5; x^2-x-6


    -6.25

$$z=x^2-x-6+y^2,\qquad z_{\min}=f\left(\tfrac12\right)$$Penjelasan: Grafik berupa mangkuk terbuka ke atas yang melengkung ke
segala arah. Permukaan hanya memiliki satu titik terendah di dasar
mangkuk, dan ketinggian titik itulah nilai minimum yang dicari.


## Soal 2

Gambarkan permukaan z=-x^2-3x+2-y^2, yaitu fungsi kuadrat
f(x)=-x^2-3x+2 yang diperluas dengan suku -y^2, lengkap dengan garis
kontur, lalu tentukan nilai maksimumnya.


\>plot3d("-x^2-3\*x+2-y^2",r=4,\>contour,\>spectral,n=100,title="z=-x^2-3x+2-y^2"):


![images/TugasAplikom5Luthfia25030630093-115.png](images/TugasAplikom5Luthfia25030630093-115.png)

\>x=-1.5; -x^2-3\*x+2


    4.25

$$z=-x^2-3x+2-y^2,\qquad z_{\max}=f\left(-\tfrac32\right)$$Penjelasan: Grafik berupa kubah dengan garis kontur berbentuk
lingkaran sepusat yang makin rapat ke arah tepi, dan warna berubah
dari merah di puncak ke biru di bawah. Permukaan hanya memiliki satu
puncak di tengah kontur, dan ketinggian puncak itulah nilai maksimum
yang dicari.


## Soal 3

Gambarkan permukaan z=-3x^2+4x+4-y^2, yaitu fungsi kuadrat
f(x)=-3x^2+4x+4 yang diperluas dengan suku -y^2, lengkap dengan bidang
kontur di bawahnya, lalu tentukan nilai maksimumnya.


\>plot3d("-3\*x^2+4\*x+4-y^2",r=3,\>hue,\>cp,cpcolor=spectral,title="z=-3x^2+4x+4-y^2"):


![images/TugasAplikom5Luthfia25030630093-117.png](images/TugasAplikom5Luthfia25030630093-117.png)

\>x=2/3; -3\*x^2+4\*x+4


    5.3333

$$z=-3x^2+4x+4-y^2,\qquad z_{\max}=f\left(\tfrac23\right)$$Penjelasan: Grafik berupa kubah yang sempit ke arah sumbu x dan lebih
landai ke arah sumbu y, dengan proyeksi garis tingginya tergambar di
bidang bawahnya. Puncak kubah tepat berada di atas pusat proyeksi
kontur, dan ketinggiannya adalah nilai maksimum yang dicari.


## Soal 4

Daerah segitiga dengan titik sudut (0,0), (5,0), dan (0,9) diputar
mengelilingi (a) sumbu x dan (b) sumbu y. Gambarkan kedua benda
putarnya dan hitung volume eksaknya.


\>th=linspace(0,2\*pi,60); rho=[0,9,0]'; zz=[5,0,0]';

\>plot3d(rho\*cos(th),rho\*sin(th),zz+0\*th,\>hue,color=blue,title="Diputar mengelilingi sumbu x"):


![images/TugasAplikom5Luthfia25030630093-119.png](images/TugasAplikom5Luthfia25030630093-119.png)

\>Va=1/3\*pi\*9^2\*5


    424.12

\>rho=[0,5,0]'; zz=[0,0,9]';

\>plot3d(rho\*cos(th),rho\*sin(th),zz+0\*th,\>hue,color=green,title="Diputar mengelilingi sumbu y"):


![images/TugasAplikom5Luthfia25030630093-120.png](images/TugasAplikom5Luthfia25030630093-120.png)

\>Vb=1/3\*pi\*5^2\*9


    235.62

$$V_x=\frac13\pi\cdot9^2\cdot5=135\pi,\qquad V_y=\frac13\pi\cdot5^2\cdot9=75\pi$$Penjelasan: Grafik pertama berupa kerucut yang lebar dan pendek,
sedangkan grafik kedua berupa kerucut yang lebih ramping dan tinggi.
Keduanya terbentuk dari segitiga yang sama, tetapi volumenya berbeda
karena jari- jari alas dan tingginya saling bertukar.


## Soal 5

Daerah segitiga dengan titik sudut (0,0), (6,0), dan (6,4) diputar
mengelilingi sumbu y. Gambarkan benda putarnya dan hitung volume
eksaknya.


\>th=linspace(0,2\*pi,60); rho=[0,6,6,0]'; zz=[0,0,4,0]';

\>plot3d(rho\*cos(th),rho\*sin(th),zz+0\*th,\>hue,color=red,title="Silinder berlubang kerucut"):


![images/TugasAplikom5Luthfia25030630093-122.png](images/TugasAplikom5Luthfia25030630093-122.png)

\>V=pi\*6^2\*4-1/3\*pi\*6^2\*4


    301.59

$$V=\pi\cdot6^2\cdot4-\frac13\pi\cdot6^2\cdot4=96\pi$$Penjelasan: Grafik berupa silinder yang di dalamnya berlubang
berbentuk kerucut dengan puncak di tengah alas, sehingga seperti
mangkuk bersudut. Volume benda adalah volume silinder utuh dikurangi
volume lubang kerucut.


## Soal 6

Daerah setengah lingkaran dengan diameter vertikal sepanjang 6 diputar
mengelilingi diameter tersebut. Gambarkan benda putarnya, lalu
tentukan luas permukaan dan volume eksaknya.


\>t=linspace(0,2\*pi,80); s=linspace(-pi/2,pi/2,40)';

\>plot3d(3\*cos(s)\*cos(t),3\*cos(s)\*sin(t),3\*sin(s),\>hue,color=red,title="Bola"):


![images/TugasAplikom5Luthfia25030630093-124.png](images/TugasAplikom5Luthfia25030630093-124.png)

\>A=4\*pi\*3^2


    113.1

\>V=4/3\*pi\*3^3


    113.1

$$A=4\pi\cdot3^2=36\pi,\qquad V=\frac43\pi\cdot3^3=36\pi$$Penjelasan: Grafik berupa bola merah yang bulat sempurna dengan kisi
mengikuti garis bujur dan lintang. Karena benda putarnya bola, luas
permukaan dan volumenya dihitung dari satu ukuran saja, yaitu
jari-jarinya.


## Soal 7

Lingkaran berjari-jari 1 diputar mengelilingi garis horizontal yang
terletak 4 satuan di bawah pusat lingkaran. Gambarkan torus yang
terbentuk dari persamaan parameternya dan hitung volumenya.


\>u=linspace(0,2\*pi,40); v=linspace(0,2\*pi,80)';

\>plot3d((4+cos(u))\*cos(v),(4+cos(u))\*sin(v),sin(u)+0\*v,\>hue,color=orange,title="Torus"):


![images/TugasAplikom5Luthfia25030630093-126.png](images/TugasAplikom5Luthfia25030630093-126.png)

\>V=2\*pi^2\*4\*1^2


    78.957

$$x=(4+\cos u)\cos v,\ y=(4+\cos u)\sin v,\ z=\sin u,\qquad V=\left(\pi r^2\right)\left(2\pi R\right)=8\pi^2$$Penjelasan: Grafik berupa donat dengan lubang di tengah dan tabung
yang melingkar mulus. Volumenya diperoleh dari luas lingkaran yang
diputar dikalikan panjang lintasan pusat lingkaran saat berputar.


## Soal 8

Sebuah kapsul obat berbentuk silinder dengan belahan bola di kedua
ujungnya memuat pil bola berdiameter 4 mm; panjang bagian silinder 10
mm. Gambarkan kapsulnya dan hitung volume eksak ruang kapsul di luar
pil.


\>s1=linspace(-pi/2,0,15); s2=linspace(0,pi/2,15);

\>rho=(2\*cos(s1)|2\*cos(s2))'; zz=(2\*sin(s1)|10+2\*sin(s2))';

\>th=linspace(0,2\*pi,60);

\>plot3d(rho\*cos(th),rho\*sin(th),zz+0\*th,\>hue,color=red,title="Kapsul"):


![images/TugasAplikom5Luthfia25030630093-128.png](images/TugasAplikom5Luthfia25030630093-128.png)

\>V=pi\*2^2\*10+4/3\*pi\*2^3-4/3\*pi\*2^3


    125.66

$$V=\left(40\pi+\frac{32\pi}{3}\right)-\frac{32\pi}{3}=40\pi$$Penjelasan: Grafik berupa kapsul berbentuk tabung panjang yang kedua
ujungnya membulat, halus dan simetris dari atas ke bawah. Kedua ujung
membulat membentuk satu bola yang sama besar dengan pil, sehingga
ruang di luar pil sama dengan volume bagian tabungnya saja.


## Soal 9

Gambarkan dengan Povray permukaan z=2x^2-5x-3+y^2, yaitu fungsi
kuadrat f(x)=2x^2-5x-3 yang diperluas dengan suku y^2, lalu tentukan
nilai minimumnya.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

\>pov3d("2\*x^2-5\*x-3+y^2",r=3,zoom=3);


![images/TugasAplikom5Luthfia25030630093-130.png](images/TugasAplikom5Luthfia25030630093-130.png)

\>x=1.25; 2\*x^2-5\*x-3


    -6.125

$$z=2x^2-5x-3+y^2,\qquad z_{\min}=f\left(\tfrac54\right)$$Penjelasan: Gambar Povray menampilkan mangkuk hijau mengilap yang
terbuka ke atas dengan sumbu koordinat di dalamnya, dan bayangan
cahaya membuat lengkungannya tampak nyata. Titik terendah berada di
dasar mangkuk, dan ketinggian titik itulah nilai minimum yang dicari.


## Soal 10

Daerah setengah lingkaran dengan diameter 4 in diputar mengelilingi
diameternya. Gambarkan benda putarnya dengan Povray dan hitung volume
eksaknya.


\>s=linspace(0,2\*pi,60); t=linspace(-pi/2,pi/2,30)';

\>pov3d(2\*cos(t)\*cos(s),2\*cos(t)\*sin(s),2\*sin(t),zoom=4,look=povlook(green,\>phong));


![images/TugasAplikom5Luthfia25030630093-132.png](images/TugasAplikom5Luthfia25030630093-132.png)

\>V=4/3\*pi\*2^3


    33.51

$$V=\frac43\pi\cdot2^3=\frac{32\pi}{3}$$Penjelasan: Gambar Povray menampilkan bola hijau mengilap yang bulat
sempurna dengan bayangan cahaya halus pada permukaannya. Volume bola
dihitung dari jari-jari setengah lingkaran yang diputar.


