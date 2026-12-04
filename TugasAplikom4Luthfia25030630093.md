# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagai kurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Plot Dasar

Ada fungsi-fungsi dasar untuk membuat plot. Terdapat koordinat layar,
yang selalu berkisar dari 0 hingga 1024 di setiap sumbu, tidak peduli
apakah layar berbentuk persegi atau tidak. Dan terdapat koordinat
plot, yang dapat diatur dengan setplot(). Pemetaan antara koordinat
bergantung pada jendela plot saat ini. Misalnya, shrinkwindow() bawaan
menyisakan ruang untuk label sumbu dan judul plot.


Pada contoh ini, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk detail fungsi-fungsi tersebut, pelajari fungsi
inti EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook


![images/TugasAplikom4Luthfia25030630093-001.png](images/TugasAplikom4Luthfia25030630093-001.png)

\>reset;


Perlu dilakukan hold pada grafik, karena perintah plot() akan
menghapus jendela plot.


Untuk menghapus semua yang telah kita buat, gunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan titik dua (:). Cara lain adalah
perintah plot2d() diakhiri dengan titik koma (;), kemudian menggunakan
perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan di
dalam plot lain. Ini dilakukan dengan mendefinisikan jendela plot yang
lebih kecil. Perhatikan bahwa jendela ini tidak menyediakan ruang
untuk label sumbu di luar jendela plot. Kita harus menambahkan margin
secukupnya. Perhatikan bahwa kita menyimpan dan memulihkan jendela
penuh, dan menahan plot saat ini selagi kita menggambar sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasAplikom4Luthfia25030630093-002.png](images/TugasAplikom4Luthfia25030630093-002.png)

\>hold off;

\>window(ow);


Plot dengan beberapa gambar dicapai dengan cara yang sama. Ada fungsi
utilitas figure() untuk keperluan ini.


## Aspek Plot

Plot bawaan menggunakan jendela plot persegi. Anda dapat mengubahnya
dengan fungsi aspect(). Jangan lupa mengatur ulang aspek setelahnya.
Anda juga dapat mengubah nilai bawaan ini di menu dengan 'Set Aspect'
ke rasio aspek tertentu atau ke ukuran jendela grafik saat ini.
graphics window.


Namun Anda juga dapat mengubahnya untuk satu plot saja. Untuk itu,
ukuran area plot saat ini diubah, dan jendela diatur agar label
memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasAplikom4Luthfia25030630093-003.png](images/TugasAplikom4Luthfia25030630093-003.png)

\>aspect();

\>reset;


Fungsi reset() memulihkan pengaturan bawaan plot termasuk rasio aspek.


# Plot 2D di Euler

EMT Math Toolbox menyediakan plot 2D, baik untuk data maupun fungsi.
EMT menggunakan fungsi plot2d. Fungsi ini dapat memplot fungsi dan
data.


Dimungkinkan juga untuk membuat plot di Maxima menggunakan Gnuplot
atau di Python menggunakan Math Plot Lib.


Euler dapat membuat plot 2D dari


* 
ekspresi

* 
fungsi, variabel, atau kurva berparameter,

* 
vektor nilai x-y,

* 
kumpulan titik di bidang,

* 
kurva implisit dengan level atau daerah level.

* 
Complex function


Gaya plot mencakup berbagai gaya untuk garis dan titik, bar chart, dan
plot terarsir.


# Plot Ekspresi atau Variabel

Sebuah ekspresi tunggal dalam 'x' (mis. '4*x^2') atau nama suatu
fungsi (mis. 'f') menghasilkan grafik dari fungsi tersebut.


Berikut adalah contoh paling dasar, yang menggunakan rentang bawaan
dan menetapkan rentang y yang sesuai agar plot fungsi termuat dengan
baik.


Catatan: Jika Anda mengakhiri baris perintah dengan titik dua ':',
plot akan disisipkan ke dalam jendela teks. Jika tidak, tekan TAB
untuk melihat plot jika jendela plot tertutup.


\>plot2d("x^2"):


![images/TugasAplikom4Luthfia25030630093-004.png](images/TugasAplikom4Luthfia25030630093-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/TugasAplikom4Luthfia25030630093-005.png](images/TugasAplikom4Luthfia25030630093-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


![images/TugasAplikom4Luthfia25030630093-006.png](images/TugasAplikom4Luthfia25030630093-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya
gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai
dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan
nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter yang ditetapkan berikut


* 
a,b: rentang x (bawaan -2,2)

* 
c,d: rentang y (bawaan: skala menyesuaikan nilai)

* 
r: alternatif berupa radius di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):


![images/TugasAplikom4Luthfia25030630093-007.png](images/TugasAplikom4Luthfia25030630093-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/TugasAplikom4Luthfia25030630093-008.png](images/TugasAplikom4Luthfia25030630093-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/TugasAplikom4Luthfia25030630093-009.png](images/TugasAplikom4Luthfia25030630093-009.png)

Alternatif dari titik dua adalah perintah insimg(baris), yang
menyisipkan plot dengan jumlah baris teks tertentu.


Pada opsi-opsi tersebut, plot dapat diatur untuk tampil


* 
dalam jendela terpisah yang dapat diubah ukurannya,

* 
dalam jendela notebook.


Gaya yang lebih bervariasi dapat dicapai dengan perintah plot
tertentu.


Bagaimanapun, tekan tombol tab untuk melihat plot jika tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
figure(). Pada contoh, kita memplot x^1 sampai x^4 ke dalam 4 bagian
jendela. figure(0) mengatur ulang jendela bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/TugasAplikom4Luthfia25030630093-010.png](images/TugasAplikom4Luthfia25030630093-010.png)

Dalam plot2d(), terdapat gaya alternatif yang tersedia dengan grid=x.
Sebagai gambaran umum, kita tampilkan berbagai gaya grid dalam satu
gambar (lihat perintah figure() di bawah). Gaya grid=0 tidak
disertakan. Gaya ini tidak menampilkan grid maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/TugasAplikom4Luthfia25030630093-011.png](images/TugasAplikom4Luthfia25030630093-011.png)

Jika argumen-argumen plot2d() berupa sebuah ekspresi diikuti empat
angka, maka angka-angka tersebut adalah rentang x dan y untuk plot
tersebut.


Alternatifnya, a, b, c, d dapat ditentukan sebagai parameter yang
ditetapkan seperti a=... dst.


Pada contoh berikut, kita mengubah gaya grid, menambahkan label, dan
menggunakan label vertikal untuk sumbu-y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasAplikom4Luthfia25030630093-012.png](images/TugasAplikom4Luthfia25030630093-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasAplikom4Luthfia25030630093-013.png](images/TugasAplikom4Luthfia25030630093-013.png)

Gambar-gambar yang dihasilkan dengan menyisipkan plot ke jendela teks
disimpan dalam direktori yang sama dengan notebook, secara bawaan di
subdirektori bernama 'images'. Gambar-gambar ini juga digunakan oleh
ekspor HTML.


Anda dapat menandai gambar apapun dan menyalinnya ke clipboard dengan
Ctrl-C. Tentu saja, Anda juga dapat mengekspor grafik saat ini dengan
fungsi-fungsi di menu File.


Fungsi atau ekspresi dalam plot2d dievaluasi secara adaptif. Untuk
kecepatan lebih tinggi, matikan plot adaptif dengan &lt;adaptive dan
tentukan jumlah subinterval dengan n=... Ini hanya diperlukan dalam
kasus-kasus yang jarang terjadi.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/TugasAplikom4Luthfia25030630093-014.png](images/TugasAplikom4Luthfia25030630093-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/TugasAplikom4Luthfia25030630093-015.png](images/TugasAplikom4Luthfia25030630093-015.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d
menangkap kesalahan ini, dan mulai membuat plot saat fungsi sudah
terdefinisi. Ini berlaku untuk semua fungsi yang mengembalikan NAN di
luar rentang definisinya.


\>plot2d("log(x)",-0.1,2):


![images/TugasAplikom4Luthfia25030630093-016.png](images/TugasAplikom4Luthfia25030630093-016.png)

Parameter square=true (atau &gt;square) secara otomatis memilih rentang y
sehingga hasilnya adalah jendela plot persegi. Perhatikan bahwa secara
bawaan, Euler menggunakan ruang persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/TugasAplikom4Luthfia25030630093-017.png](images/TugasAplikom4Luthfia25030630093-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/TugasAplikom4Luthfia25030630093-018.png](images/TugasAplikom4Luthfia25030630093-018.png)

Jika Anda membutuhkan lebih banyak ruang untuk label sumbu-y, panggil
shrinkwindow() dengan parameter lebih kecil, atau atur nilai positif
untuk 'smaller' dalam plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/TugasAplikom4Luthfia25030630093-019.png](images/TugasAplikom4Luthfia25030630093-019.png)

Ekspresi simbolik juga dapat digunakan, karena disimpan sebagai
ekspresi string sederhana. expressions.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/TugasAplikom4Luthfia25030630093-020.png](images/TugasAplikom4Luthfia25030630093-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2


![images/TugasAplikom4Luthfia25030630093-021.png](images/TugasAplikom4Luthfia25030630093-021.png)

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)


![images/TugasAplikom4Luthfia25030630093-022.png](images/TugasAplikom4Luthfia25030630093-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot


![images/TugasAplikom4Luthfia25030630093-023.png](images/TugasAplikom4Luthfia25030630093-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle


![images/TugasAplikom4Luthfia25030630093-024.png](images/TugasAplikom4Luthfia25030630093-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square


![images/TugasAplikom4Luthfia25030630093-025.png](images/TugasAplikom4Luthfia25030630093-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/TugasAplikom4Luthfia25030630093-026.png](images/TugasAplikom4Luthfia25030630093-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/TugasAplikom4Luthfia25030630093-027.png](images/TugasAplikom4Luthfia25030630093-027.png)

# Fungsi dengan Satu Parameter

Fungsi terpenting untuk plot bidang adalah plot2d(). Fungsi ini
diimplementasikan dalam bahasa Euler dalam file 'plot.e', yang dimuat
saat program dijalankan. bahasa Euler dalam file 'plot.e', yang dimuat
saat program dijalankan.


Berikut beberapa contoh menggunakan fungsi. Seperti biasa di EMT,
fungsi-fungsi yang bekerja untuk fungsi atau ekspresi lain, Anda dapat
meneruskan parameter tambahan (selain x) yang bukan variabel global ke
fungsi dengan parameter titik koma atau dengan koleksi panggilan.


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3


![images/TugasAplikom4Luthfia25030630093-028.png](images/TugasAplikom4Luthfia25030630093-028.png)

\>plot2d("f",0,1;0.4): // plot with a=0.4


![images/TugasAplikom4Luthfia25030630093-029.png](images/TugasAplikom4Luthfia25030630093-029.png)

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2


![images/TugasAplikom4Luthfia25030630093-030.png](images/TugasAplikom4Luthfia25030630093-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1


![images/TugasAplikom4Luthfia25030630093-031.png](images/TugasAplikom4Luthfia25030630093-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/TugasAplikom4Luthfia25030630093-032.png](images/TugasAplikom4Luthfia25030630093-032.png)

Berikut adalah ringkasan fungsi yang diterima


* 
ekspresi atau ekspresi simbolik dalam x

* 
fungsi atau fungsi simbolik berdasarkan nama seperti 'f'

* 
fungsi simbolik hanya dengan nama f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik,
nama saja sudah cukup. alone works.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/TugasAplikom4Luthfia25030630093-033.png](images/TugasAplikom4Luthfia25030630093-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabel sudah
cukup untuk memplotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/TugasAplikom4Luthfia25030630093-034.png](images/TugasAplikom4Luthfia25030630093-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/TugasAplikom4Luthfia25030630093-035.png](images/TugasAplikom4Luthfia25030630093-035.png)

Untuk gaya garis, tersedia berbagai opsi. Untuk gaya garis, tersedia
berbagai opsi. - style='...'. Pilih dari '-', '--', '-.', '.',
'.-.','-.-'.


- color: Lihat keterangan warna di bawah.


- thickness: Bawaan adalah 1.


Warna dapat dipilih sebagai salah satu warna bawaan, atau sebagai
warna RGB.


* 
0..15: indeks warna bawaan.

* 
konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow

* 
rgb(red,green,blue): parameter berupa bilangan real di [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasAplikom4Luthfia25030630093-036.png](images/TugasAplikom4Luthfia25030630093-036.png)

Berikut tampilan warna-warna yang telah didefinisikan sebelumnya di
EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/TugasAplikom4Luthfia25030630093-037.png](images/TugasAplikom4Luthfia25030630093-037.png)

Namun Anda dapat menggunakan warna apapun.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/TugasAplikom4Luthfia25030630093-038.png](images/TugasAplikom4Luthfia25030630093-038.png)

# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Cara plot lebih dari satu fungsi (beberapa fungsi) ke dalam satu
jendela dapat dilakukan dengan berbagai cara. Salah satu caranya
adalah menggunakan &gt;add pada beberapa pemanggilan plot2d selain
pemanggilan pertama. Fitur ini sudah kita gunakan pada contoh-contoh
di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasAplikom4Luthfia25030630093-039.png](images/TugasAplikom4Luthfia25030630093-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasAplikom4Luthfia25030630093-040.png](images/TugasAplikom4Luthfia25030630093-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/TugasAplikom4Luthfia25030630093-041.png](images/TugasAplikom4Luthfia25030630093-041.png)

Kita tambahkan titik perpotongan dengan label (pada posisi 'cl' untuk
tengah kiri), dan sisipkan hasilnya ke notebook. Kita juga menambahkan
judul pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasAplikom4Luthfia25030630093-042.png](images/TugasAplikom4Luthfia25030630093-042.png)

Pada demo berikut, kita memplot fungsi sinc(x)=sin(x)/x beserta
ekspansi Taylor orde ke-8 dan ke-16. Kita hitung ekspansi ini
menggunakan Maxima melalui ekspresi simbolik.


Plot ini dilakukan dalam perintah multi-baris berikut dengan tiga
pemanggilan plot2d(). Pemanggilan kedua dan ketiga memiliki flag &gt;add,
yang membuat plot menggunakan rentang sebelumnya.


Kita tambahkan kotak label yang menjelaskan fungsi-fungsinya.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/TugasAplikom4Luthfia25030630093-044.png](images/TugasAplikom4Luthfia25030630093-044.png)

Pada contoh berikut, kita membangkitkan Polinomial Bernstein.


$$B_i(x) = \binom{n}{i} x^i (1-x)^{n-i}$$\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/TugasAplikom4Luthfia25030630093-046.png](images/TugasAplikom4Luthfia25030630093-046.png)

Metode kedua adalah menggunakan pasangan matriks nilai-x dan matriks
nilai-y dengan ukuran yang sama.


Kita membangkitkan matriks nilai dengan satu Polinomial Bernstein di
setiap baris. Untuk ini, kita cukup menggunakan vektor kolom dari i.
Lihat pengantar tentang bahasa matriks untuk detail lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


![images/TugasAplikom4Luthfia25030630093-047.png](images/TugasAplikom4Luthfia25030630093-047.png)

Perhatikan bahwa parameter warna dapat berupa vektor. Maka setiap
warna digunakan untuk setiap baris dari matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasAplikom4Luthfia25030630093-048.png](images/TugasAplikom4Luthfia25030630093-048.png)

Metode lain adalah menggunakan vektor ekspresi (string). Anda kemudian
dapat menggunakan array warna, array gaya, dan array ketebalan dengan
panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/TugasAplikom4Luthfia25030630093-049.png](images/TugasAplikom4Luthfia25030630093-049.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


![images/TugasAplikom4Luthfia25030630093-050.png](images/TugasAplikom4Luthfia25030630093-050.png)

Kita dapat memperoleh vektor tersebut dari Maxima menggunakan
makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


![images/TugasAplikom4Luthfia25030630093-051.png](images/TugasAplikom4Luthfia25030630093-051.png)

Alternatif lain adalah menggunakan bahasa matriks Euler.


Jika sebuah ekspresi menghasilkan matriks fungsi-fungsi, dengan satu
fungsi di setiap baris, semua fungsi tersebut akan diplot dalam satu
plot.


Untuk itu, gunakan vektor parameter dalam bentuk vektor kolom. Jika
ditambahkan array warna, array tersebut akan digunakan untuk setiap
baris plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasAplikom4Luthfia25030630093-052.png](images/TugasAplikom4Luthfia25030630093-052.png)

Ekspresi dan fungsi satu baris dapat mengakses variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu
menggunakan fungsi dengan parameter tambahan, dan meneruskan parameter
tersebut sebagai parameter titik koma.


Pastikan untuk meletakkan semua parameter yang ditetapkan di akhir
perintah plot2d. Pada contoh kita meneruskan a=5 ke fungsi f, yang
kita plot dari -10 hingga 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasAplikom4Luthfia25030630093-053.png](images/TugasAplikom4Luthfia25030630093-053.png)

Alternatifnya, gunakan koleksi dengan nama fungsi dan semua parameter
tambahan. Daftar khusus ini disebut koleksi panggilan, dan itulah cara
yang dianjurkan untuk meneruskan argumen ke fungsi yang diteruskan
sebagai argumen ke fungsi lain.


Pada contoh berikut, kita menggunakan loop untuk memplot beberapa
fungsi (lihat tutorial tentang pemrograman untuk loop).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasAplikom4Luthfia25030630093-054.png](images/TugasAplikom4Luthfia25030630093-054.png)

Kita dapat mencapai hasil yang sama dengan cara berikut menggunakan
bahasa matriks EMT. Setiap baris matriks f(x,a) adalah satu fungsi.
Selain itu, kita dapat menetapkan warna untuk setiap baris matriks.
Klik dua kali pada fungsi getspectral() untuk penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasAplikom4Luthfia25030630093-055.png](images/TugasAplikom4Luthfia25030630093-055.png)

## Label Teks

Dekorasi sederhana dapat berupa


* 
judul dengan title='...'

* 
label sumbu-x dan y dengan xl='...', yl='...'

* 
label teks lain dengan label('...',x,y)


Perintah label akan memplot ke plot saat ini pada koordinat plot
(x,y). Perintah ini dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasAplikom4Luthfia25030630093-056.png](images/TugasAplikom4Luthfia25030630093-056.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/TugasAplikom4Luthfia25030630093-057.png](images/TugasAplikom4Luthfia25030630093-057.png)

Terdapat juga fungsi labelbox(), yang dapat menampilkan fungsi-fungsi
dan teks. Fungsi ini menerima vektor string dan warna, satu item untuk
setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/TugasAplikom4Luthfia25030630093-058.png](images/TugasAplikom4Luthfia25030630093-058.png)

Kotak secara bawaan dijangkarkan di sudut kanan atas, tetapi &gt;left
menjangkarkannya di sudut kiri atas. Anda dapat memindahkannya ke
posisi mana pun yang diinginkan. Posisi jangkar adalah sudut kanan
atas dari kotak, dan angka-angka adalah pecahan dari ukuran jendela
grafik. Lebar bersifat otomatis. automatic. Untuk plot titik, kotak
label juga bekerja. Tambahkan parameter &gt;points, atau vektor flag,
satu untuk setiap label. satu untuk setiap label. Pada contoh berikut,
hanya terdapat satu fungsi. Jadi kita dapat menggunakan string
alih-alih vektor string. Kita atur warna teks ke hitam pada contoh
ini. vektor string. Kita atur warna teks ke hitam pada contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/TugasAplikom4Luthfia25030630093-059.png](images/TugasAplikom4Luthfia25030630093-059.png)

Gaya plot ini juga tersedia di statplot(). Seperti di plot2d(), warna
dapat diatur untuk setiap baris plot. Terdapat plot khusus lainnya
untuk keperluan statistik (lihat tutorial tentang statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasAplikom4Luthfia25030630093-060.png](images/TugasAplikom4Luthfia25030630093-060.png)

Ada juga fungsi textbox().


Lebar secara bawaan adalah lebar maksimal baris teks. Namun dapat juga
diatur oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/TugasAplikom4Luthfia25030630093-061.png](images/TugasAplikom4Luthfia25030630093-061.png)

Label teks, judul, kotak label, dan teks lainnya dapat mengandung
string Unicode (lihat sintaks EMT untuk informasi lebih lanjut tentang
string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/TugasAplikom4Luthfia25030630093-062.png](images/TugasAplikom4Luthfia25030630093-062.png)

Label pada sumbu x dan y dapat bersifat vertikal, demikian juga
sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/TugasAplikom4Luthfia25030630093-063.png](images/TugasAplikom4Luthfia25030630093-063.png)

## LaTeX

Anda juga dapat memplot formula LaTeX jika Anda telah menginstal
sistem LaTeX. Saya merekomendasikan MiKTeX. Path ke binari 'latex' dan
'dvipng' harus ada di path sistem, atau Anda harus mengatur LaTeX di
menu opsi.


Perhatikan bahwa parsing LaTeX lambat. Jika Anda ingin menggunakan
LaTeX dalam plot animasi, sebaiknya panggil latex() sebelum loop
sekali dan gunakan hasilnya (sebuah gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label x dan y, label,
kotak label, dan judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/TugasAplikom4Luthfia25030630093-064.png](images/TugasAplikom4Luthfia25030630093-064.png)

Sering kali, kita menginginkan spasi yang tidak konform dan label teks
pada sumbu-x. Kita dapat menggunakan xaxis() dan yaxis() seperti yang
akan ditunjukkan nanti.


Cara termudah adalah membuat plot kosong dengan bingkai menggunakan
grid=4, kemudian menambahkan grid dengan ygrid() dan xgrid(). Pada
contoh berikut, kita menggunakan tiga string LaTeX untuk label pada
sumbu-x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/TugasAplikom4Luthfia25030630093-065.png](images/TugasAplikom4Luthfia25030630093-065.png)

Tentu saja, fungsi-fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter 'map' membantu menggunakan fungsi untuk vektor. Untuk


plot, hal itu tidak diperlukan. Namun untuk mendemonstrasikan bahwa
vektorisasi


berguna, kita tambahkan beberapa titik kunci ke plot pada x=-1, x=0
dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX. Kita
gunakan untuk


dua label dan sebuah kotak teks. Tentu saja, Anda hanya dapat
menggunakan


LaTeX jika Anda telah menginstal LaTeX dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/TugasAplikom4Luthfia25030630093-066.png](images/TugasAplikom4Luthfia25030630093-066.png)

## Interaksi Pengguna

Saat memplot fungsi atau ekspresi, parameter &gt;user memungkinkan
pengguna untuk memperbesar dan menggeser plot dengan tombol kursor
atau mouse. Pengguna dapat


* 
memperbesar dengan + atau -

* 
memindahkan plot dengan tombol kursor

* 
memilih jendela plot dengan mouse

* 
mengatur ulang tampilan dengan spasi

* 
keluar dengan enter


Tombol spasi akan mengatur ulang plot ke jendela plot asli.


Saat memplot data, flag &gt;user hanya akan menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/TugasAplikom4Luthfia25030630093-067.png](images/TugasAplikom4Luthfia25030630093-067.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/TugasAplikom4Luthfia25030630093-068.png](images/TugasAplikom4Luthfia25030630093-068.png)

Berikut ini mendemonstrasikan cara interaksi pengguna yang lebih
canggih (lihat tutorial tentang pemrograman untuk detail).


Fungsi bawaan mousedrag() menunggu kejadian mouse atau keyboard.
Fungsi ini melaporkan mouse ditekan, mouse digerakkan atau dilepas,
dan penekanan tombol. Fungsi dragpoints() memanfaatkan ini, dan
memungkinkan pengguna menarik titik mana pun dalam plot.


Kita membutuhkan fungsi plot terlebih dahulu. Sebagai contoh, kita
melakukan interpolasi pada 5 titik dengan polinomial. Fungsi harus
memplot ke area plot yang tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma dalam plot2d (d dan xp), yang
diteruskan ke evaluasi fungsi interp(). Tanpa ini, kita harus menulis
fungsi plotinterp() terlebih dahulu, mengakses nilai secara global.


Sekarang kita bangkitkan beberapa nilai acak, dan biarkan pengguna
menarik titik-titik tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasAplikom4Luthfia25030630093-069.png](images/TugasAplikom4Luthfia25030630093-069.png)

Ada juga fungsi yang memplot fungsi lain bergantung pada vektor
parameter, dan memungkinkan pengguna menyesuaikan parameter-parameter
tersebut.


Pertama kita perlu fungsi plot.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita perlu nama-nama untuk parameter, nilai awal, dan matriks
nx2 dari rentang, secara opsional sebuah baris judul.


Terdapat slider interaktif, yang memungkinkan pengguna mengatur nilai.
Fungsi dragvalues() menyediakan ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/TugasAplikom4Luthfia25030630093-070.png](images/TugasAplikom4Luthfia25030630093-070.png)

Dimungkinkan untuk membatasi nilai yang diseret ke bilangan bulat.
Sebagai contoh, kita menulis sebuah fungsi plot, yang memplot
polinomial Taylor berderajat n untuk fungsi kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita biarkan derajat n bervariasi dari 0 hingga 20 dalam 20
langkah. Hasil dari dragvalues() digunakan untuk memplot sketsa dengan
n tersebut, dan menyisipkan plot ke notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/TugasAplikom4Luthfia25030630093-071.png](images/TugasAplikom4Luthfia25030630093-071.png)

Berikut ini adalah demonstrasi sederhana dari fungsi tersebut.
Pengguna dapat menggambar di atas jendela plot, meninggalkan jejak
titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan, EMT menghitung tanda centang sumbu otomatis dan
menambahkan label pada setiap centang. Ini dapat diubah dengan
parameter grid. Gaya bawaan sumbu dan label dapat dimodifikasi. Selain
itu, label dan judul dapat ditambahkan secara manual. Untuk mengatur
ulang ke gaya bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


![images/TugasAplikom4Luthfia25030630093-072.png](images/TugasAplikom4Luthfia25030630093-072.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mengatur
bingkai ke warna biru.


Jika Anda ingin tanda centang sendiri, gunakan style=0, dan tambahkan
semuanya nanti.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


![images/TugasAplikom4Luthfia25030630093-073.png](images/TugasAplikom4Luthfia25030630093-073.png)

Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


![images/TugasAplikom4Luthfia25030630093-074.png](images/TugasAplikom4Luthfia25030630093-074.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/TugasAplikom4Luthfia25030630093-075.png](images/TugasAplikom4Luthfia25030630093-075.png)

Teks pada plot dapat diatur dengan label(). Pada contoh berikut, 'lc'
berarti bawah tengah. Ini menetapkan posisi label relatif terhadap
koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


![images/TugasAplikom4Luthfia25030630093-076.png](images/TugasAplikom4Luthfia25030630093-076.png)

Ada juga kotak teks.


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box


![images/TugasAplikom4Luthfia25030630093-077.png](images/TugasAplikom4Luthfia25030630093-077.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasAplikom4Luthfia25030630093-078.png](images/TugasAplikom4Luthfia25030630093-078.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/TugasAplikom4Luthfia25030630093-079.png](images/TugasAplikom4Luthfia25030630093-079.png)

Untuk kontrol lebih jauh, sumbu-x dan sumbu-y dapat dibuat secara
manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi
membutuhkan ruang untuk label di luar jendela plot. Gunakan
shrinkwindow() atau reset() untuk mengatur ulang ke nilai bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/TugasAplikom4Luthfia25030630093-080.png](images/TugasAplikom4Luthfia25030630093-080.png)

Berikut adalah contoh lain, di mana string Unicode digunakan dan sumbu
berada di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasAplikom4Luthfia25030630093-081.png](images/TugasAplikom4Luthfia25030630093-081.png)

# Menggambar Data 2D

Jika x dan y adalah vektor data, data ini akan digunakan sebagai
koordinat x dan y dari sebuah kurva. Dalam hal ini, a, b, c, dan d,
atau radius r dapat ditentukan, atau jendela plot akan menyesuaikan
secara otomatis dengan data. Alternatifnya, &gt;square dapat diatur untuk
mempertahankan rasio aspek persegi.


Memplot ekspresi hanyalah singkatan untuk plot data. Untuk plot data,
Anda membutuhkan satu atau lebih baris nilai-x, dan satu atau lebih
baris nilai-y. Dari rentang dan nilai-x, fungsi plot2d akan menghitung
data yang akan diplot, secara bawaan dengan evaluasi adaptif fungsi.
Untuk plot titik gunakan '&gt;points', untuk garis dan titik campuran
gunakan '&gt;addpoints'.


Namun Anda dapat memasukkan data secara langsung.


* 
Gunakan vektor baris untuk x dan y untuk satu fungsi.

* 
Matriks untuk x dan y diplot baris per baris.


Berikut adalah contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasAplikom4Luthfia25030630093-082.png](images/TugasAplikom4Luthfia25030630093-082.png)

Data juga dapat diplot sebagai titik. Gunakan points=true untuk itu.
Plot bekerja seperti poligon, namun hanya menggambar sudut-sudutnya.


* 
style='...': Pilih dari '[]', '&lt;&gt;', 'o', '.', '..', '+', '*', '[]#',
* '&lt;&gt;#', 'o#', '..#', '#', '|'.


Untuk memplot kumpulan titik gunakan &gt;points. Jika warna berupa vektor
warna, setiap titik


mendapatkan warna berbeda. Untuk matriks koordinat dan vektor kolom,
warna diterapkan ke baris matriks.


Parameter &gt;addpoints menambahkan titik ke segmen garis untuk plot
data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points


![images/TugasAplikom4Luthfia25030630093-083.png](images/TugasAplikom4Luthfia25030630093-083.png)

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


![images/TugasAplikom4Luthfia25030630093-084.png](images/TugasAplikom4Luthfia25030630093-084.png)

# Menggambar Daerah Yang Dibatasi Kurva

Plot data sebenarnya adalah poligon. Kita juga dapat memplot kurva
atau kurva terisi.


* 
filled=true mengisi plot.

* 
style='...': Pilih dari '#', '/', '\', '\/'.

* 
fillcolor: Lihat keterangan warna di atas untuk warna yang tersedia.


Warna isi ditentukan oleh argumen 'fillcolor', dan &lt;outline opsional
mencegah penggambaran batas untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


![images/TugasAplikom4Luthfia25030630093-085.png](images/TugasAplikom4Luthfia25030630093-085.png)

Pada contoh berikut kita memplot elips terisi dan dua heksagon terisi
menggunakan Pada contoh berikut kita memplot elips terisi dan dua
heksagon terisi menggunakan kurva tertutup dengan 6 titik dengan gaya
isi berbeda.


\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasAplikom4Luthfia25030630093-086.png](images/TugasAplikom4Luthfia25030630093-086.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasAplikom4Luthfia25030630093-087.png](images/TugasAplikom4Luthfia25030630093-087.png)

Contoh lain adalah segi tujuh, yang kita buat dengan 7 titik pada
lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/TugasAplikom4Luthfia25030630093-088.png](images/TugasAplikom4Luthfia25030630093-088.png)

Berikut adalah himpunan nilai maksimum dari empat kondisi linear yang
kurang dari atau sama dengan 3. Ini adalah A[k].v&lt;=3 untuk semua baris
dari A. Untuk mendapatkan sudut yang bagus, kita gunakan n yang
relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasAplikom4Luthfia25030630093-089.png](images/TugasAplikom4Luthfia25030630093-089.png)

Poin utama dari bahasa matriks adalah bahwa ia memungkinkan pembuatan
tabel fungsi dengan mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Sekarang kita memiliki vektor x dan y dari nilai-nilai. plot2d() dapat
memplot nilai-nilai ini


sebagai kurva yang menghubungkan titik-titik. Plot dapat diisi. Dalam
hal ini


hasilnya bagus karena aturan winding yang digunakan untuk


pengisian.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasAplikom4Luthfia25030630093-090.png](images/TugasAplikom4Luthfia25030630093-090.png)

Vektor interval diplot terhadap nilai-x sebagai daerah terisi


antara batas bawah dan batas atas interval.


Ini dapat berguna untuk memplot kesalahan komputasi. Namun juga dapat


digunakan untuk memplot kesalahan statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/TugasAplikom4Luthfia25030630093-091.png](images/TugasAplikom4Luthfia25030630093-091.png)

Jika x adalah vektor terurut, dan y adalah vektor interval, maka
plot2d akan memplot rentang terisi dari interval di bidang. Gaya isi
sama dengan gaya poligon. of polygons.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasAplikom4Luthfia25030630093-092.png](images/TugasAplikom4Luthfia25030630093-092.png)

Dimungkinkan untuk mengisi daerah nilai untuk fungsi tertentu. Untuk


ini, level harus berupa matriks 2xn. Baris pertama adalah batas bawah


dan baris kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasAplikom4Luthfia25030630093-093.png](images/TugasAplikom4Luthfia25030630093-093.png)

Kita juga dapat mengisi rentang nilai seperti


$$-1 \le (x^2+y^2)^2-x^2+y^2 \le 0.$$\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/TugasAplikom4Luthfia25030630093-095.png](images/TugasAplikom4Luthfia25030630093-095.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/TugasAplikom4Luthfia25030630093-096.png](images/TugasAplikom4Luthfia25030630093-096.png)

# Grafik Fungsi Parametrik

Nilai-nilai x tidak perlu diurutkan. (x,y) hanya mendeskripsikan
sebuah kurva. Jika x diurutkan, kurva tersebut merupakan grafik dari
sebuah fungsi. curve is a graph of a function. Pada contoh berikut,
kita memplot spiral Pada contoh berikut, kita memplot spiral


$$\gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t)) Kita perlu menggunakan banyak titik agar tampak halus atau menggunakan fungsi adaptive() untuk mengevaluasi ekspresi (lihat fungsi adaptive() untuk detail lebih lanjut). mengevaluasi ekspresi (lihat fungsi adaptive() untuk detail lebih lanjut).$$\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/TugasAplikom4Luthfia25030630093-098.png](images/TugasAplikom4Luthfia25030630093-098.png)

Alternatifnya, dimungkinkan untuk menggunakan dua ekspresi untuk
kurva. Contoh Alternatifnya, dimungkinkan untuk menggunakan dua
ekspresi untuk kurva. Contoh berikut memplot kurva yang sama seperti
di atas.


\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/TugasAplikom4Luthfia25030630093-099.png](images/TugasAplikom4Luthfia25030630093-099.png)

Pada contoh berikut, kita memplot kurva


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t))$$dengan


$$r(t) = 1 + \dfrac{\sin(3t)}{2}.$$\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasAplikom4Luthfia25030630093-102.png](images/TugasAplikom4Luthfia25030630093-102.png)

# Menggambar Grafik Bilangan Kompleks

Array bilangan kompleks juga dapat diplot. Maka titik-titik grid akan
dihubungkan. Jika jumlah garis grid ditentukan (atau vektor 1x2 dari
garis grid) dalam argumen cgrid, maka hanya garis-garis grid tersebut
yang terlihat.


Matriks bilangan kompleks secara otomatis akan diplot sebagai grid di
bidang kompleks.


Pada contoh berikut, kita memplot peta lingkaran satuan di bawah
fungsi eksponensial. Parameter cgrid menyembunyikan beberapa kurva
grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/TugasAplikom4Luthfia25030630093-103.png](images/TugasAplikom4Luthfia25030630093-103.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/TugasAplikom4Luthfia25030630093-104.png](images/TugasAplikom4Luthfia25030630093-104.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/TugasAplikom4Luthfia25030630093-105.png](images/TugasAplikom4Luthfia25030630093-105.png)

Vektor bilangan kompleks secara otomatis diplot sebagai kurva di
bidang kompleks dengan bagian real dan imajiner.


Pada contoh, kita memplot lingkaran satuan dengan


$$\gamma(t) = e^{it}$$\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/TugasAplikom4Luthfia25030630093-107.png](images/TugasAplikom4Luthfia25030630093-107.png)

# Plot Statistik

Terdapat banyak fungsi yang dikhususkan untuk plot statistik. Salah
satu plot yang sering digunakan adalah plot kolom. digunakan adalah
plot kolom.


Jumlah kumulatif dari nilai terdistribusi normal 0-1 menghasilkan
jalan acak.


\>plot2d(cumsum(randnormal(1,1000))):


![images/TugasAplikom4Luthfia25030630093-108.png](images/TugasAplikom4Luthfia25030630093-108.png)

Menggunakan dua baris menunjukkan jalan dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/TugasAplikom4Luthfia25030630093-109.png](images/TugasAplikom4Luthfia25030630093-109.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/TugasAplikom4Luthfia25030630093-110.png](images/TugasAplikom4Luthfia25030630093-110.png)

Fungsi ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/TugasAplikom4Luthfia25030630093-111.png](images/TugasAplikom4Luthfia25030630093-111.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/TugasAplikom4Luthfia25030630093-112.png](images/TugasAplikom4Luthfia25030630093-112.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/TugasAplikom4Luthfia25030630093-113.png](images/TugasAplikom4Luthfia25030630093-113.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/TugasAplikom4Luthfia25030630093-114.png](images/TugasAplikom4Luthfia25030630093-114.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/TugasAplikom4Luthfia25030630093-115.png](images/TugasAplikom4Luthfia25030630093-115.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/TugasAplikom4Luthfia25030630093-116.png](images/TugasAplikom4Luthfia25030630093-116.png)

Untuk memplot distribusi statistik eksperimental, Anda dapat
menggunakan distribution=n dengan plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


![images/TugasAplikom4Luthfia25030630093-117.png](images/TugasAplikom4Luthfia25030630093-117.png)

Atau Anda dapat menghitung distribusi dari data dan memplot hasilnya
dengan &gt;bar di plot3d, atau dengan plot kolom.


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


![images/TugasAplikom4Luthfia25030630093-118.png](images/TugasAplikom4Luthfia25030630093-118.png)

Fungsi statplot() menetapkan gaya dengan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/TugasAplikom4Luthfia25030630093-119.png](images/TugasAplikom4Luthfia25030630093-119.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/TugasAplikom4Luthfia25030630093-120.png](images/TugasAplikom4Luthfia25030630093-120.png)

Selain itu, data dapat diplot sebagai bar. Dalam hal ini, x harus
diurutkan dan satu elemen lebih panjang dari y. Bar akan memanjang
dari x[i] ke x[i+1] dengan nilai y[i]. Jika x memiliki ukuran yang
sama dengan y, x akan diperpanjang satu elemen dengan spasi terakhir.


Gaya isi dapat digunakan seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/TugasAplikom4Luthfia25030630093-121.png](images/TugasAplikom4Luthfia25030630093-121.png)

Data untuk plot bar (bar=1) dan histogram (histogram=1) dapat
ditentukan secara eksplisit dalam xv dan yv, atau dapat dihitung dari
distribusi empiris di xv dengan &gt;distribution (atau distribution=n).
Histogram dari nilai-nilai xv akan dihitung secara otomatis dengan
&gt;histogram. Jika &gt;even ditentukan, nilai-nilai xv akan dihitung dalam
interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/TugasAplikom4Luthfia25030630093-122.png](images/TugasAplikom4Luthfia25030630093-122.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/TugasAplikom4Luthfia25030630093-123.png](images/TugasAplikom4Luthfia25030630093-123.png)

\>columnsplot(m,k):


![images/TugasAplikom4Luthfia25030630093-124.png](images/TugasAplikom4Luthfia25030630093-124.png)

\>plot2d(random(600)\*6,histogram=6):


![images/TugasAplikom4Luthfia25030630093-125.png](images/TugasAplikom4Luthfia25030630093-125.png)

Untuk distribusi, terdapat parameter distribution=n, yang menghitung
nilai secara otomatis dan mencetak distribusi relatif dengan n
subinterval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/TugasAplikom4Luthfia25030630093-126.png](images/TugasAplikom4Luthfia25030630093-126.png)

Dengan parameter even=true, ini akan menggunakan interval bilangan
bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/TugasAplikom4Luthfia25030630093-127.png](images/TugasAplikom4Luthfia25030630093-127.png)

Perhatikan bahwa ada banyak plot statistik yang mungkin berguna. Lihat
tutorial tentang statistik.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/TugasAplikom4Luthfia25030630093-128.png](images/TugasAplikom4Luthfia25030630093-128.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/TugasAplikom4Luthfia25030630093-129.png](images/TugasAplikom4Luthfia25030630093-129.png)

Ada juga banyak plot khusus untuk statistik. Boxplot menunjukkan
kuartil dari distribusi ini dan banyak outlier. Menurut definisi,
outlier dalam boxplot adalah data yang melebihi 1,5 kali rentang 50%
tengah dari plot.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/TugasAplikom4Luthfia25030630093-130.png](images/TugasAplikom4Luthfia25030630093-130.png)

Plot implisit menampilkan garis level yang memenuhi f(x,y)=level, di
mana 'level' dapat berupa nilai tunggal atau vektor nilai. Jika
level='auto', akan ada nc garis level, yang akan tersebar merata
antara nilai minimum dan maksimum fungsi. Warna yang lebih gelap atau
lebih terang dapat ditambahkan dengan &gt;hue untuk menunjukkan nilai
fungsi. Untuk fungsi implisit, xv harus berupa fungsi atau ekspresi
dari parameter x dan y, atau, alternatifnya, xv dapat berupa matriks
nilai. fungsi implisit, xv harus berupa fungsi atau ekspresi dari
parameter x dan y, atau,


Euler dapat menandai garis level


$$f(x,y) = c$$Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c,
Anda dapat menggunakan plot2d() dengan plot implisitnya di bidang.
Parameter untuk c adalah level=c, di mana c dapat berupa vektor garis
level. Selain itu, skema warna dapat digambar di latar belakang untuk
menunjukkan nilai fungsi untuk setiap titik dalam plot. Parameter 'n'
menentukan kehalusan plot. nilai fungsi untuk setiap titik dalam plot.
Parameter 'n' menentukan kehalusan plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/TugasAplikom4Luthfia25030630093-132.png](images/TugasAplikom4Luthfia25030630093-132.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0


![images/TugasAplikom4Luthfia25030630093-133.png](images/TugasAplikom4Luthfia25030630093-133.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice


![images/TugasAplikom4Luthfia25030630093-134.png](images/TugasAplikom4Luthfia25030630093-134.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


![images/TugasAplikom4Luthfia25030630093-135.png](images/TugasAplikom4Luthfia25030630093-135.png)

Ini juga berlaku untuk plot data. Namun Anda harus menentukan rentang


untuk label sumbu.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/TugasAplikom4Luthfia25030630093-136.png](images/TugasAplikom4Luthfia25030630093-136.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/TugasAplikom4Luthfia25030630093-137.png](images/TugasAplikom4Luthfia25030630093-137.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/TugasAplikom4Luthfia25030630093-138.png](images/TugasAplikom4Luthfia25030630093-138.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/TugasAplikom4Luthfia25030630093-139.png](images/TugasAplikom4Luthfia25030630093-139.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/TugasAplikom4Luthfia25030630093-140.png](images/TugasAplikom4Luthfia25030630093-140.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/TugasAplikom4Luthfia25030630093-141.png](images/TugasAplikom4Luthfia25030630093-141.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/TugasAplikom4Luthfia25030630093-142.png](images/TugasAplikom4Luthfia25030630093-142.png)

Dimungkinkan juga untuk mengisi himpunan


$$a \le f(x,y) \le b$$dengan rentang level.


Dimungkinkan untuk mengisi daerah nilai untuk fungsi tertentu. Untuk
ini, level harus berupa matriks 2xn. Baris pertama adalah batas bawah
dan baris kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasAplikom4Luthfia25030630093-144.png](images/TugasAplikom4Luthfia25030630093-144.png)

Plot implisit juga dapat menampilkan rentang level. Maka level harus
berupa matriks 2xn dari interval level, di mana baris pertama berisi
awal dan baris kedua berisi akhir setiap interval. Alternatifnya,
vektor baris sederhana dapat digunakan untuk level, dan parameter dl
memperluas nilai level ke interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/TugasAplikom4Luthfia25030630093-145.png](images/TugasAplikom4Luthfia25030630093-145.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/TugasAplikom4Luthfia25030630093-146.png](images/TugasAplikom4Luthfia25030630093-146.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/TugasAplikom4Luthfia25030630093-147.png](images/TugasAplikom4Luthfia25030630093-147.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/TugasAplikom4Luthfia25030630093-148.png](images/TugasAplikom4Luthfia25030630093-148.png)

Dimungkinkan juga untuk menandai daerah


$$a \le f(x,y) \le b.$$Ini dilakukan dengan menambahkan level dengan dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/TugasAplikom4Luthfia25030630093-150.png](images/TugasAplikom4Luthfia25030630093-150.png)

Dimungkinkan untuk menentukan level tertentu. Misalnya, kita dapat
memplot solusi dari persamaan seperti


$$x^3-xy+x^2y^2=6$$\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/TugasAplikom4Luthfia25030630093-152.png](images/TugasAplikom4Luthfia25030630093-152.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Tidak ada grid atau tanda centang sumbu di sini. Selain itu, kita
menggunakan jendela penuh untuk plot.


Kita panggil reset sebelum menguji plot ini untuk memulihkan
pengaturan bawaan grafik. Ini tidak diperlukan, jika Anda yakin plot
Anda berfungsi.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/TugasAplikom4Luthfia25030630093-153.png](images/TugasAplikom4Luthfia25030630093-153.png)

Terkadang, Anda mungkin ingin memplot sesuatu yang hampir tidak bisa
dilakukan plot2d.


Pada fungsi berikut, kita membuat plot impuls logaritmik. plot2d dapat
membuat plot logaritmik, namun tidak untuk bar impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai-nilai berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/TugasAplikom4Luthfia25030630093-154.png](images/TugasAplikom4Luthfia25030630093-154.png)

Mari kita animasikan kurva 2D menggunakan plot langsung. Perintah
plot(x,y) hanya memplot kurva ke jendela plot. setplot(a,b,c,d)
mengatur jendela ini.


Fungsi wait(0) memaksa plot untuk muncul di jendela grafik. Jika
tidak, gambar ulang terjadi pada interval waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan sembarang tombol untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT menggunakan parameter 'logplot' untuk skala logaritmik. EMT
menggunakan parameter 'logplot' untuk skala logaritmik.


Plot logaritmik dapat dibuat menggunakan skala logaritmik di y dengan
logplot=1, atau menggunakan skala logaritmik di x dan y dengan
logplot=2, atau di x dengan logplot=3.


* 
logplot=1: logaritmik-y
*  - logplot=2: logaritmik x-y
*  - logplot=3: logaritmik-x


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/TugasAplikom4Luthfia25030630093-155.png](images/TugasAplikom4Luthfia25030630093-155.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/TugasAplikom4Luthfia25030630093-156.png](images/TugasAplikom4Luthfia25030630093-156.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/TugasAplikom4Luthfia25030630093-157.png](images/TugasAplikom4Luthfia25030630093-157.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/TugasAplikom4Luthfia25030630093-158.png](images/TugasAplikom4Luthfia25030630093-158.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/TugasAplikom4Luthfia25030630093-159.png](images/TugasAplikom4Luthfia25030630093-159.png)

Ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/TugasAplikom4Luthfia25030630093-160.png](images/TugasAplikom4Luthfia25030630093-160.png)

# Latihan Soal-Soal Plot 2D dengan EMT

Bagian ini berisi 10 contoh penyelesaian masalah menggambar kurva/plot
2D yang diambil dari topik buku Aljabar, Trigonometri, Kalkulus dan
Geometri Analitik.


## Soal 1 (Aljabar): Grafik Fungsi Kuadrat

Soal: Gambarlah grafik fungsi berikut pada interval [-1,5], tentukan
akar-akar, titik puncak, dan titik potong sumbu-y, lalu tandai pada
grafik.


$$f(x)=x^2-4x+3$$Penyelesaian:


\>expr &= x^2-4\*x+3;

\>$&factor(expr)


$$\left(x-3\right)\,\left(x-1\right)$$\>$&solve(expr=0,x)


$$\left[ x=3 , x=1 \right] $$\>x1=solve(expr,0), x2=solve(expr,4)


    1
    3

\>x0=solve(&diff(expr,x),1), y0=expr(x0)


    2
    -1

\>$&expr with x=0


$$3$$\>plot2d(expr,-1,5,title="f(x)=x^2-4x+3",xl="x",yl="f(x)",grid=6);

\>plot2d([x1,x2,x0,0],[0,0,y0,expr(0)],\>points,\>add,color=red);

\>label("Puncak",x0,y0,pos="lc"):


![images/TugasAplikom4Luthfia25030630093-165.png](images/TugasAplikom4Luthfia25030630093-165.png)

Output:


- Bentuk faktor: (x-1)(x-3)


- Akar: x = 1 dan x = 3


- Puncak: x = 2, f(2) = -1, jadi titik (2,-1) (nilai minimum)


- Titik potong sumbu-y: f(0) = 3


Grafik: parabola membuka ke atas. Titik merah menandai akar, puncak,
dan titik potong sumbu-y.


## Soal 2 (Aljabar): Fungsi Rasional dan Asimtot

Soal: Gambarlah grafik fungsi rasional berikut beserta asimtot tegak
dan asimtot miringnya.


$$f(x)=\frac{x^2-1}{x-2}$$Penyelesaian:


\>expr &= (x^2-1)/(x-2);

\>$&partfrac(expr,x)


$$x+\frac{3}{x-2}+2$$\>$&limit(expr-(x+2),x,inf)


$$0$$\>$&solve(expr=0,x)


$$\left[ x=-1 , x=1 \right] $$\>$&expr with x=0


$$\frac{1}{2}$$\>$&solve(diff(expr,x)=0,x)


$$\left[ x=2-\sqrt{3} , x=\sqrt{3}+2 \right] $$\>xa=2-sqrt(3), xb=2+sqrt(3), expr(xa), expr(xb)


    0.267949192431
    3.73205080757
    0.535898384862
    7.46410161514

\>plot2d(expr,-3,1.95,-10,15,title="f(x)=(x^2-1)/(x-2)",color=blue,thickness=2);

\>plot2d(expr,2.05,7,\>add,color=blue,thickness=2);

\>plot2d("x+2",\>add,style="--",color=red);

\>plot2d([2,2],[-10,15],\>add,style="--",color=gray);

\>plot2d([xa,xb],[expr(xa),expr(xb)],\>points,\>add,color=black):


![images/TugasAplikom4Luthfia25030630093-172.png](images/TugasAplikom4Luthfia25030630093-172.png)

Output:


- Bentuk pecahan parsial: x + 2 + 3/(x-2)


- Asimtot miring: y = x + 2 (limit selisihnya = 0)


- Asimtot tegak: x = 2


- Akar: x = -1 dan x = 1, dan f(0) = 1/2


- Turunan nol di x = 0.27 (f = 0.54) dan x = 3.73 (f = 7.46)


Grafik: dua cabang kurva biru dipisah garis putus-putus abu-abu (x =
2). Garis putus-putus merah adalah asimtot miring. Titik hitam adalah
maksimum lokal (kiri) dan minimum lokal (kanan).


## Soal 3 (Trigonometri): Transformasi Grafik Sinus

Soal: Gambarlah grafik berikut dan bandingkan dengan y=sin(x) pada
interval [0,2pi]. Tentukan amplitudo, periode, dan pergeseran fase.


$$y=2\sin\left(2x-\frac{\pi}{3}\right)$$Penyelesaian:


\>A=2; B=2; C=pi/3;

\>periode=2\*pi/B, fase=C/B, pi/6


    3.14159265359
    0.523598775598
    0.523598775598

\>xx=linspace(0,2\*pi,1000); y=A\*sin(B\*xx-C);

\>max(y), min(y)


    1.99998245406
    -1.99998245406

\>expr &= 2\*sin(2\*x-pi/3);

\>xnol=solve(expr,0.5), xpuncak=solve(&diff(expr,x),1)


    0.523598775598
    1.308996939

\>expr(0)


    -1.73205080757

\>plot2d("sin(x)",0,2\*pi,-2.5,2.5,color=blue,title="y=sin(x) dan y=2 sin(2x-pi/3)");

\>plot2d(expr,\>add,color=red,thickness=2);

\>plot2d([xnol,xpuncak],[0,expr(xpuncak)],\>points,\>add,color=black):


![images/TugasAplikom4Luthfia25030630093-174.png](images/TugasAplikom4Luthfia25030630093-174.png)

Output:


- Periode = 3.1416 (pi), pergeseran fase = 0.5236 (pi/6)


- Nilai maksimum sekitar 2 dan minimum sekitar -2, jadi amplitudo = 2


- Titik nol pertama: x = 0.5236; puncak pertama: x = 1.3090


- Nilai di x = 0: -1.7321


Grafik: kurva merah dua kali lebih tinggi dari kurva biru, memuat dua
gelombang penuh pada [0,2pi], dan bergeser pi/6 ke kanan.


## Soal 4 (Trigonometri): Jumlah Sinus dan Kosinus

Soal: Gambarlah sin(x), cos(x), dan jumlahnya pada [0,2pi], lalu
tunjukkan bahwa


$$\sin x+\cos x=\sqrt{2}\,\sin\left(x+\frac{\pi}{4}\right)$$Penyelesaian:


\>R=sqrt(1^2+1^2), a=atan(1), pi/4


    1.41421356237
    0.785398163397
    0.785398163397

\>xx=linspace(0,2\*pi,1000);

\>max(abs(sin(xx)+cos(xx)-R\*sin(xx+a)))


    0

\>expr &= sin(x)+cos(x);

\>xmaks=solve(&diff(expr,x),1), expr(xmaks)


    0.785398163397
    1.41421356237

\>xmin=solve(&diff(expr,x),4), expr(xmin)


    3.92699081699
    -1.41421356237

\>xn1=solve(expr,2), xn2=solve(expr,5)


    2.35619449019
    5.49778714378

\>plot2d(["sin(x)","cos(x)","sin(x)+cos(x)"],0,2\*pi,-1.6,1.6, ...  
\>     color=[blue,red,black],title="sin(x) (biru), cos(x) (merah), jumlah (hitam)");

\>plot2d([xmaks,xmin,xn1,xn2],[expr(xmaks),expr(xmin),0,0],\>points,\>add,color=black):


![images/TugasAplikom4Luthfia25030630093-176.png](images/TugasAplikom4Luthfia25030630093-176.png)

Output:


- R = 1.4142 dan a = 0.7854 (pi/4)


- Selisih terbesar sin(x)+cos(x) dengan R sin(x+a) sangat kecil
(sekitar 1e-15), jadi identitas terbukti


- Maksimum 1.4142 di x = 0.7854; minimum -1.4142 di x = 3.9270


- Nol di x = 2.3562 dan x = 5.4978 Grafik: kurva hitam (jumlah)
amplitudonya 1.41, lebih tinggi dari sin dan cos.


## Soal 5 (Trigonometri/Koordinat Polar): Kardioid

Soal: Gambarlah kurva polar berikut dan arsir daerahnya. Hitung luas
daerahnya.


$$r=1+\cos\theta,\quad 0\le\theta\le 2\pi$$Penyelesaian:


\>$&integrate((1+cos(t))^2/2,t,0,2\*pi)


$$\frac{3\,\pi}{2}$$\>$&float(%)


$$4.71238898038469$$\>integrate("(1+cos(x))^2/2",0,2\*pi)


    4.71238898038

\>t=linspace(0,2\*pi,1000); r=1+cos(t);

\>max(r), min(r)


    2
    0

\>plot2d(r\*cos(t),r\*sin(t),r=2, ...  
\>   \>filled,fillcolor=yellow,title="Kardioid r=1+cos(t)",\>square):


![images/TugasAplikom4Luthfia25030630093-180.png](images/TugasAplikom4Luthfia25030630093-180.png)

Output:


- Luas simbolik: 3 pi / 2


- Luas desimal: 4.7124 (hasil numerik sama)


- Jarak terjauh dari titik asal: 2, terdekat: 0


Grafik: kurva tertutup berbentuk hati dengan titik lancip di titik
asal, terjauh di (2,0), dan daerah dalamnya berwarna kuning.


## Soal 6 (Kalkulus I): Garis Singgung Kurva

Soal: Tentukan persamaan garis singgung kurva berikut di titik dengan
x=2, lalu gambarkan kurva dan garis singgungnya.


$$f(x)=x^3-3x$$Penyelesaian:


\>fx &= x^3-3\*x;

\>$&diff(fx,x)


$$3\,x^2-3$$\>m &= diff(fx,x) with x=2


    
                                      9
    

\>y0 &= fx with x=2


    
                                      2
    

\>garis &= expand(m\*(x-2)+y0)


    
                                   9 x - 16
    

\>$&solve(diff(fx,x)=0,x)


$$\left[ x=-1 , x=1 \right] $$\>plot2d(fx,-2.5,3,-10,20,title="f(x)=x^3-3x dan garis singgung di x=2",color=blue,thickness=2);

\>plot2d(garis,\>add,color=red,style="--");

\>plot2d(2,fx(2),\>points,\>add,color=black);

\>label("(2,2)",2,2,pos="cr"):


![images/TugasAplikom4Luthfia25030630093-184.png](images/TugasAplikom4Luthfia25030630093-184.png)

Output:


- Turunan: 3x^2 - 3


- Kemiringan di x = 2: m = 9, dan f(2) = 2


- Garis singgung: y = 9x - 16


- Singgung mendatar (f'=0) di x = -1 dan x = 1


Grafik: kurva biru berbentuk kubik, garis merah putus-putus
menyinggung kurva di titik hitam (2,2).


## Soal 7 (Kalkulus I): Titik Ekstrem, Kecekungan, dan Turunan

Soal: Untuk fungsi berikut pada [0,4], tentukan titik ekstrem lokal
dan titik belok, lalu gambarkan f bersama f'.


$$f(x)=x^3-6x^2+9x+1$$Penyelesaian:


\>fx &= x^3-6\*x^2+9\*x+1;

\>$&factor(diff(fx,x))


$$3\,\left(x-3\right)\,\left(x-1\right)$$\>$&solve(diff(fx,x)=0,x)


$$\left[ x=3 , x=1 \right] $$\>$&diff(fx,x,2)


$$6\,x-12$$\>$&diff(fx,x,2) with x=1


$$-6$$\>$&diff(fx,x,2) with x=3


$$6$$\>$&solve(diff(fx,x,2)=0,x)


$$\left[ x=2 \right] $$\>$&fx with x=1


$$5$$\>$&fx with x=3


$$1$$\>$&fx with x=2


$$3$$\>plot2d(fx,0,4,-4,10,title="f (biru) dan f' (hijau)",color=blue,thickness=2);

\>plot2d(&diff(fx,x),\>add,color=green,style="--");

\>plot2d([1,3],[fx(1),fx(3)],\>points,\>add,color=red);

\>plot2d(2,fx(2),\>points,\>add,color=black):


![images/TugasAplikom4Luthfia25030630093-195.png](images/TugasAplikom4Luthfia25030630093-195.png)

Output:


- f'(x) = 3(x-1)(x-3), titik kritis x = 1 dan x = 3


- f''(x) = 6x - 12; f''(1) = -6 (maksimum), f''(3) = 6 (minimum)


- f(1) = 5, f(3) = 1


- f''(x) = 0 di x = 2, f(2) = 3 (titik belok)


Grafik: titik merah (1,5) adalah puncak dan (3,1) adalah lembah. Kurva
hijau f' memotong sumbu-x di x = 1 dan x = 3. Titik hitam (2,3) adalah
titik belok.


## Soal 8 (Kalkulus II): Luas Daerah di Antara Dua Kurva

Soal: Hitung dan gambarkan luas daerah yang dibatasi oleh kedua kurva


$$y=x^2 \quad\text{dan}\quad y=2-x^2$$Penyelesaian:


\>f1 &= x^2; f2 &= 2-x^2;

\>$&solve(f1=f2,x)


$$\left[ x=-1 , x=1 \right] $$\>A &= integrate(f2-f1,x,-1,1)


    
                                      8
                                      -
                                      3
    

\>$&float(A)


$$2.666666666666667$$\>integrate("(2-x^2)-x^2",-1,1)


    2.66666666667

\>plot2d(f1,-1.5,1.5,-0.5,2.5,title="Daerah antara y=x^2 dan y=2-x^2", ...  
\>   color=blue,thickness=2);

\>plot2d(f2,\>add,color=red,thickness=2);

\>xs=linspace(-1,1,200); xr=linspace(1,-1,200);

\>plot2d(xs|xr,(2-xs^2)|(xr^2),\>filled,\>add,fillcolor=yellow):


![images/TugasAplikom4Luthfia25030630093-199.png](images/TugasAplikom4Luthfia25030630093-199.png)

Output:


- Titik potong: x = -1 dan x = 1


- Luas simbolik: 8/3


- Luas desimal: 2.6667 (hasil numerik sama)


Grafik: parabola biru dan merah berpotongan di (-1,1) dan (1,1).
Daerah kuning di antara keduanya adalah luas yang dicari.


## Soal 9 (Geometri Analitik): Lingkaran dan Garis Singgungnya

Soal: Gambarlah lingkaran berikut dan garis singgungnya di titik
P(6,5).


$$(x-3)^2+(y-1)^2=25$$Penyelesaian:


\>cx=3; cy=1; R=5; Px=6; Py=5;

\>(Px-cx)^2+(Py-cy)^2, R^2


    25
    25

\>mr=(Py-cy)/(Px-cx), mt=-1/mr


    1.33333333333
    -0.75

\>$&expand(5-3/4\*(x-6))


$$\frac{19}{2}-\frac{3\,x}{4}$$\>$&solve([(x-3)^2+(y-1)^2=25,y=5-3/4\*(x-6)],[x,y])


$$\left[ \left[ x=6 , y=5 \right]  \right] $$\>t=linspace(0,2\*pi,1000);

\>plot2d(cx+R\*cos(t),cy+R\*sin(t),cx=3,cy=1,r=6, ...  
\>   \>square,title="Lingkaran dan garis singgung di (6,5)",color=blue,thickness=2);

\>plot2d("Py+mt\*(x-Px)",\>add,color=red);

\>plot2d([cx,Px],[cy,Py],\>add,style="--",color=black);

\>plot2d([cx,Px],[cy,Py],\>points,\>add,color=red):


![images/TugasAplikom4Luthfia25030630093-203.png](images/TugasAplikom4Luthfia25030630093-203.png)

Output:


- (6-3)^2 + (5-1)^2 = 25 = R^2, jadi P terletak pada lingkaran


- Kemiringan jari-jari: 1.3333 (4/3)


- Kemiringan garis singgung: -0.75 (-3/4)


- Persamaan garis singgung: y = 19/2 - 3x/4


- Sistem lingkaran dan garis hanya punya satu solusi: x = 6, y = 5
(garis menyentuh lingkaran tepat di P)


Grafik: lingkaran biru berpusat di (3,1), garis hitam putus-putus
adalah jari-jari ke P, garis merah adalah garis singgung.


## Soal 10 (Kalkulus II): Kurva Parametrik Sikloida

Soal: Gambarlah sikloida berikut untuk 0&lt;=t&lt;=4pi. Hitung panjang dan
luas di bawah satu busurnya (0&lt;=t&lt;=2pi).


$$x(t)=t-\sin t,\quad y(t)=1-\cos t$$Penyelesaian:


\>xt &= t-sin(t); yt &= 1-cos(t);

\>$&diff(xt,t)


$$1-\cos t$$\>$&diff(yt,t)


$$\sin t$$\>integrate("sqrt((1-cos(x))^2+sin(x)^2)",0,2\*pi)


    8

\>A &= integrate(yt\*diff(xt,t),t,0,2\*pi)


    
                                     3 pi
    

\>$&float(A)


$$9.42477796076938$$\>aspect(1); t=linspace(0,4\*pi,2000);

\>plot2d(t-sin(t),1-cos(t),title="Sikloida x=t-sin(t), y=1-cos(t)", ...  
\>   color=blue,thickness=2):


![images/TugasAplikom4Luthfia25030630093-208.png](images/TugasAplikom4Luthfia25030630093-208.png)

\>aspect();


Output:


- Turunan: x'(t) = 1 - cos(t) dan y'(t) = sin(t)


- Panjang satu busur: 8


- Luas di bawah satu busur: 3 pi, desimalnya 9.4248


Grafik: dua busur sikloida berurutan. Titik lancip di x = 0, 2pi, 4pi,
dan tinggi maksimum 2 di x = pi dan x = 3pi.


# Rujukan Lengkap Fungsi plot2d()

  function plod2d (xy,yv,btest,a,b,c,d,xmin,xmax,r,n,..  
  logplot,grid,frame,framecolor,square,color,thickness,style,..  
  auto,add,user,delta,points,addpoints,pointstyle,bar,histogram,..  
  distribution,even,steps,own,adaptive,hue,level,contour,..  
  nc,filled,fillcolor,outline,title,xl,yl,maps,contourcolor,..  
  contourwidth,ticks,margin,clipping,cx,cy,insimg,spectral,..  
  cgrid,vertical,smaller,dl,niveau,levels)  

Fungsi plot serbaguna untuk plot di bidang (plot 2D). Fungsi ini dapat
membuat plot fungsi satu variabel, plot data, kurva di bidang, bar
plot, grid bilangan kompleks, dan plot implisit fungsi dua variabel.


Parameter


x,y       : persamaan, fungsi, atau vektor data


a,b,c,d   : Area plot (bawaan a=-2,b=2)


r         : jika r diatur, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r dapat berupa vektor [rx,ry] atau vektor
[rx1,rx2,ry1,ry2].


xmin,xmax : rentang parameter untuk kurva


auto      : Tentukan rentang y secara otomatis (bawaan)


square    : jika benar, coba pertahankan rentang x-y persegi


n         : jumlah interval (bawaan adalah adaptif)


grid      : 0 = tidak ada grid dan label,


            1 = sumbu saja,


            2 = grid normal (lihat di bawah untuk jumlah garis grid)


            3 = sumbu di dalam


            4 = tanpa grid


            5 = grid penuh termasuk margin


            6 = tanda centang pada bingkai


            7 = sumbu saja


            8 = sumbu saja, sub-tanda centang


frame     : 0 = tanpa bingkai


framecolor: warna bingkai dan grid


margin    : angka antara 0 dan 0,4 untuk margin di sekitar plot


color     : Warna kurva. Jika ini adalah vektor warna,


            akan digunakan untuk setiap baris matriks plot. Untuk


            plot titik, harus berupa vektor kolom. Jika digunakan
vektor baris atau


            matriks warna penuh untuk plot titik, akan digunakan untuk


            setiap titik data.


thickness : ketebalan garis untuk kurva


            Nilai ini dapat lebih kecil dari 1 untuk garis yang sangat
tipis.


style     : Gaya plot untuk garis, penanda, dan isian.


            Untuk titik gunakan


            '[]', '&lt;&gt;', '.', '..', '...',


            '*', '+', '|', '-', 'o'


            '[]#', '&lt;&gt;#', 'o#' (bentuk terisi)


            '[]w', '&lt;&gt;w', 'ow' (tidak transparan)


            Untuk garis gunakan


            '-', '--', '-.', '.', '.-.','-.-', '-&gt;'


            Untuk poligon terisi atau bar plot gunakan


            '#', '#O', 'O', '/', '\', '\/',


            '+', '|', '-', 't'


points    : plot titik tunggal alih-alih segmen garis


addpoints : jika benar, plot segmen garis dan titik


add       : tambahkan plot ke plot yang sudah ada


user      : aktifkan interaksi pengguna untuk fungsi


delta     : ukuran langkah untuk interaksi pengguna


bar       : bar plot (x adalah batas interval, y adalah nilai
interval)


histogram : memplot frekuensi x dalam n subinterval


distribution=n : memplot distribusi x dengan n subinterval


even      : gunakan nilai integer untuk histogram otomatis.


steps     : memplot fungsi sebagai fungsi tangga (steps=1,2)


adaptive  : gunakan plot adaptif (n adalah jumlah minimum langkah)


level     : plot garis level dari fungsi implisit dua variabel


outline   : menggambar batas dari rentang level.


Jika nilai level adalah matriks 2xn, rentang level akan digambar


dalam warna menggunakan gaya isian yang diberikan. Jika outline benar,
akan


digambar dalam warna kontur. Dengan fitur ini, daerah


f(x,y) antara batas-batas dapat ditandai.


hue       : tambahkan warna hue ke plot level untuk menunjukkan nilai


            fungsi


contour   : Gunakan plot level dengan level otomatis


nc        : jumlah garis level otomatis


title     : judul plot (bawaan '')


xl, yl    : label untuk sumbu x dan y


smaller   : jika &gt;0, akan ada lebih banyak ruang di kiri untuk label.


vertical  :


  Mengaktifkan atau menonaktifkan label vertikal. Ini mengubah
variabel global


  verticallabels secara lokal untuk satu plot. Nilai 1 hanya mengatur
teks vertikal,


  nilai 2 menggunakan label numerik vertikal pada sumbu y.


filled    : isi plot dari kurva


fillcolor : warna isi untuk bar dan kurva terisi


outline   : batas untuk poligon terisi


logplot   : atur plot logaritmik


            1 = logplot di y,


            2 = logplot di xy,


            3 = logplot di x


own       :


  Sebuah string, yang menunjuk ke rutinitas plot sendiri. Dengan
&gt;user, Anda mendapatkan


  interaksi pengguna yang sama seperti di plot2d. Rentang akan diatur


  sebelum setiap pemanggilan ke fungsi Anda.


maps      : memetakan ekspresi (0 lebih cepat), fungsi selalu
dipetakan.


contourcolor : warna garis kontur


contourwidth : lebar garis kontur


clipping  : mengatur kliping (bawaan adalah benar)


title     :


  Ini dapat digunakan untuk mendeskripsikan plot. Judul akan muncul di
atas


  plot. Selain itu, label untuk sumbu x dan y dapat ditambahkan dengan


  xl='string' atau yl='string'. Label lain dapat ditambahkan dengan


  fungsi label() atau labelbox(). Judul dapat berupa string


  unicode atau gambar formula Latex.


cgrid     :


  Menentukan jumlah garis grid untuk plot grid kompleks.


  Harus merupakan pembagi dari ukuran matriks dikurangi 1 (jumlah


  subinterval). cgrid dapat berupa vektor [cx,cy].


Gambaran Umum


Fungsi ini dapat memplot


* 
ekspresi, koleksi panggilan, atau fungsi satu variabel,

* 
kurva parametrik,

* 
data x terhadap data y,

* 
fungsi implisit,

* 
bar plot,

* 
grid kompleks,

* 
poligon.


Jika fungsi atau ekspresi untuk xv diberikan, plot2d() akan menghitung


nilai dalam rentang yang diberikan menggunakan fungsi atau ekspresi.
Ekspresi


harus berupa ekspresi dalam variabel x. Rentang harus


didefinisikan dalam parameter a dan b kecuali rentang bawaan


[-2,2] yang digunakan. Rentang y akan dihitung secara otomatis,


kecuali jika c dan d ditentukan, atau radius r, yang menghasilkan
rentang


[-r,r] untuk x dan y. Untuk plot fungsi, plot2d akan menggunakan


evaluasi adaptif fungsi secara bawaan. Untuk mempercepat


plot untuk fungsi yang rumit, matikan ini dengan &lt;adaptive, dan


secara opsional kurangi jumlah interval n. Selain itu, plot2d()


akan secara bawaan menggunakan pemetaan. Yaitu, ia akan menghitung
plot elemen


demi elemen. Jika ekspresi atau fungsi Anda dapat menangani


vektor x, Anda dapat mematikan itu dengan &lt;maps untuk evaluasi lebih
cepat.


Perhatikan bahwa plot adaptif selalu dihitung elemen demi elemen.


Jika fungsi atau ekspresi untuk xv dan untuk yv keduanya ditentukan,


plot2d() akan menghitung kurva dengan nilai xv sebagai koordinat x


dan nilai yv sebagai koordinat y. Dalam hal ini, rentang harus


didefinisikan untuk parameter menggunakan xmin, xmax. Ekspresi yang
terdapat


dalam string harus selalu berupa ekspresi dalam variabel parameter x.


# Kesimpulan

Berdasarkan materi yang telah dipelajari, dapat disimpulkan bahwa EMT
menyediakan berbagai teknik untuk menggambar dan mengolah grafik 2D,
mulai dari fungsi sederhana hingga grafik yang lebih kompleks.


Fungsi plot2d() merupakan salah satu fungsi utama yang fleksibel dan
dapat digunakan untuk menghasilkan berbagai jenis grafik 2D.


