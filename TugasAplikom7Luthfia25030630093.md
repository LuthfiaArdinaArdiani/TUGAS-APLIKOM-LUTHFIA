# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  

setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang
koordinat setPlotRange(r): pusat bidang koordinat (0,0) dan
batas-batas sumbu-x dan y adalah -r sd r plotPoint (P, "P"):
menggambar titik P dan diberi label "P" plotSegment (A,B, "AB", d):
menggambar ruas garis AB, diberi label "AB" sejauh d plotLine (g, "g",
d): menggambar garis g diberi label "g" sejauh d plotCircle
(c,"c",v,d): Menggambar lingkaran c dan diberi label "c" plotLabel
(label, P, V, d): menuliskan label pada posisi P


Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi turnLeft(v):   memutar  

vektor v ke kiri turnRight(v):  memutar vektor v ke kanan
normalize(v): normal vektor v crossProduct(v, w): hasil kali silang
vektor v dan w. lineThrough(A, B): garis melalui A dan B, hasilnya
[a,b,c] sdh. ax+by=c. lineWithDirection(A,v): garis melalui A searah
vektor v getLineDirection(g): vektor arah (gradien) garis g
getNormal(g): vektor normal (tegak lurus) garis g getPointOnLine(g):
titik pada garis g perpendicular(A, g):  garis melalui A tegak lurus
garis g parallel (A, g):  garis melalui A sejajar garis g
lineIntersection(g, h):  titik potong garis g dan h projectToLine(A,
g):   proyeksi titik A pada garis g distance(A, B):  jarak titik A dan
B distanceSquared(A, B):  kuadrat jarak A dan B quadrance(A, B):
kuadrat jarak A dan B areaTriangle(A, B, C):  luas segitiga ABC
computeAngle(A, B, C):   besar sudut &lt;ABC angleBisector(A, B, C):
garis bagi sudut &lt;ABC circleWithCenter (A, r): lingkaran dengan pusat
A dan jari-jari r getCircleCenter(c):  pusat lingkaran c
getCircleRadius(c):  jari-jari lingkaran c circleThrough(A,B,C):
lingkaran melalui A, B, C middlePerpendicular(A, B): titik tengah AB
lineCircleIntersections(g, c): titik potong garis g dan lingkaran c
circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2
planeThrough(A, B, C):  bidang melalui titik A, B, C


Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  

getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y
dengan titik A pada sisi positif (kanan/atas) garis quad(A,B): kuadrat
jarak AB spread(a,b,c): Spread segitiga dengan panjang sisi-sisi
a,b,c, yakni sin(alpha)^2 dengan alpha sudut yang menghadap sisi a.
crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga
dengan panjang sisi a, b, c. triplespread(sa,sb,sc): persamaan 3
spread sa,sb,sc yang membentuk suatu segitiga doublespread(sa): Spread
sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.


## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah
menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan
digambar pada satu bidang koordinat, sampai didefinisikan bidang
koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru


Sekarang tetapkan tiga titik dan gambarkan.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Lalu tiga ruas garis.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi geometri meliputi fungsi untuk membuat garis dan lingkaran.
Format garisnya adalah [a,b,c], yang mewakili garis dengan persamaan
ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis yang melalui A dan tegak lurus BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Dan titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambar hasilnya.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasAplikom7Luthfia25030630093-001.png](images/TugasAplikom7Luthfia25030630093-001.png)

Hitung luas ABC:


$$L_{\triangle ABC}= \frac{1}{2}AD.BC.$$\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langsung dengan fungsi


    1.5

Cara lain menghitung luas segitiga ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut di C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang lingkaran luar segitiga.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar

\>O=getCircleCenter(c); // titik pusat lingkaran c

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasAplikom7Luthfia25030630093-003.png](images/TugasAplikom7Luthfia25030630093-003.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat
lingkaran dalam adalah titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke gambar.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/TugasAplikom7Luthfia25030630093-004.png](images/TugasAplikom7Luthfia25030630093-004.png)

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


## Penyelesaian Latihan (Contoh 1)

Digunakan segitiga ABC dengan A=(1,0), B=(0,1), C=(2,2), titik pusat
lingkaran dalam P, jari-jari lingkaran dalam r, dan jari-jari
lingkaran luar R yang sudah dihitung di atas.


1. Titik singgung lingkaran dalam dengan sisi-sisi segitiga adalah
proyeksi titik P pada ketiga sisi. T1 pada BC, T2 pada AC, T3 pada AB.


\>T1=projectToLine(P,lineThrough(B,C))


    [0.632456,  1.31623]

\>T2=projectToLine(P,lineThrough(A,C))


    [1.31623,  0.632456]

\>T3=projectToLine(P,lineThrough(A,B))


    [0.5,  0.5]

\>distance(P,T1), distance(P,T2), distance(P,T3), r // ketiganya sama dengan r


    0.509653732104
    0.509653732104
    0.509653732104
    0.509653732104

\>setPlotRange(-0.5,2.5,-0.5,2.5); ...  
\>     plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>     plotSegment(A,B,"c"); plotSegment(B,C,"a"); plotSegment(A,C,"b"); ...  
\>     plotCircle(circleWithCenter(P,r),""); plotPoint(P,"P"); ...  
\>     plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3"):


![images/TugasAplikom7Luthfia25030630093-005.png](images/TugasAplikom7Luthfia25030630093-005.png)

2. Segitiga dengan titik-titik sudut T1, T2, T3 disebut segitiga
singgung (segitiga kontak).


\>color(3); plotSegment(T1,T2,""); plotSegment(T2,T3,""); plotSegment(T3,T1,""); color(1):


![images/TugasAplikom7Luthfia25030630093-006.png](images/TugasAplikom7Luthfia25030630093-006.png)

\>degprint(computeAngle(T2,T1,T3)), degprint(computeAngle(T1,T2,T3)), degprint(computeAngle(T1,T3,T2))


    54°13'2.91''
    54°13'2.91''
    71°33'54.18''

\>distance(T1,T2), distance(T2,T3), distance(T3,T1)


    0.966999966873
    0.826905214631
    0.826905214631

Besar setiap sudut segitiga singgung adalah setengah dari jumlah dua
sudut segitiga ABC yang berdekatan, yakni 90 derajat dikurangi
setengah sudut di depannya, sehingga segitiga singgung selalu lancip.
Karena segitiga ABC sama kaki (CA=CB), segitiga singgung T1T2T3 juga
sama kaki, dengan T1T3 = T2T3.


3. Luas segitiga singgung (diambil nilai mutlaknya).


\>abs(areaTriangle(T1,T2,T3))


    0.324341649025

4. Garis bagi sudut ketiga, yakni garis bagi sudut ABC. Titik P
terletak pada garis [a,b,c] jika a.P1+b.P2-c=0.


\>h3=angleBisector(A,B,C); h3[1]\*P[1]+h3[2]\*P[2]-h3[3] // hampir nol


    0

Cara lain: jarak P ke sisi BA dan ke sisi BC sama (keduanya r),
sehingga P terletak pada garis bagi sudut B. Jarak titik ke garis
dihitung sebagai jarak titik ke proyeksinya pada garis tersebut.


\>distance(P,projectToLine(P,lineThrough(B,A))), distance(P,projectToLine(P,lineThrough(B,C)))


    0.509653732104
    0.509653732104

\>color(5); plotLine(h3,""); color(1); ...  
\>     plotSegment(P,T1,"r"); plotSegment(P,T2,"r"); plotSegment(P,T3,"r"):


![images/TugasAplikom7Luthfia25030630093-007.png](images/TugasAplikom7Luthfia25030630093-007.png)

5. Ketiga jari-jari lingkaran dalam PT1, PT2, PT3 sudah digambar pada
gambar di atas, masing-masing tegak lurus sisi segitiga.


6. Luas lingkaran luar, luas lingkaran dalam, dan luas segitiga.


\>Lluar=pi\*R^2, Ldalam=pi\*r^2, L=areaTriangle(A,B,C)


    4.36332312999
    0.81601903655
    1.5

\>a=distance(B,C); b=distance(A,C); c=distance(A,B); s=(a+b+c)/2;

\>r\*s, a\*b\*c/(4\*R), L // L = r.s = abc/(4R)


    1.5
    1.5
    1.5

\>Ldalam/L, Lluar/L, Ldalam/Lluar, (r/R)^2


    0.544012691033
    2.90888208666
    0.187017787187
    0.187017787187

Hubungannya: L = r.s (s setengah keliling) dan L = abc/(4R), sehingga


$$L_{\text{dalam}}=\pi r^2=\frac{\pi L^2}{s^2},\qquad L_{\text{luar}}=\pi R^2=\pi\left(\frac{abc}{4L}\right)^2.$$Perbandingan luas lingkaran dalam dan luar sama dengan (r/R)^2. Untuk
setiap segitiga berlaku R &gt;= 2r (ketaksamaan Euler), sehingga luas
lingkaran luar selalu paling sedikit empat kali luas lingkaran dalam.


# Contoh 2: Geometri Simbolik

Kita dapat menghitung geometri eksak dan simbolik menggunakan Maxima.


File geometry.e menyediakan fungsi yang sama (dan lebih banyak lagi)
di Maxima. Namun, sekarang kita dapat menggunakan perhitungan
simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi garis dan lingkaran berfungsi sama seperti fungsi Euler, tetapi
menyediakan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita bisa mendapatkan persamaan garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$\frac{5}{3\,\sqrt{2}}$$$$1.178511301977579$$\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga bisa memotong garis dengan lingkaran, dan
lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan garis dengan lingkaran menghasilkan dua titik dan jumlah
titik potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasAplikom7Luthfia25030630093-022.png](images/TugasAplikom7Luthfia25030630093-022.png)

Hal yang sama di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap busur yang sama
adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasAplikom7Luthfia25030630093-024.png](images/TugasAplikom7Luthfia25030630093-024.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melalui kedua titik potong kedua lingkaran tersebut.
Garis ini merupakan garis sumbu (melalui titik tengah dan tegak lurus)
AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasAplikom7Luthfia25030630093-025.png](images/TugasAplikom7Luthfia25030630093-025.png)

Selanjutnya kita melakukan hal yang sama di Maxima dengan koordinat
umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Rumus titik potongnya cukup rumit, tetapi persamaan garisnya dapat
disederhanakan jika diselesaikan untuk y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$Hasilnya memang sama dengan garis sumbu yang dihitung dengan cara yang
sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


$$\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.$$Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


$$L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,$$atau bisa ditulis dalam bentuk lain:


$$L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}$$Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


$$L_{\triangle ABC}=\frac{1}{2}a\times y.$$Nilai y didapat dengan menyelesaikan sistem persamaan:


$$x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.$$\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], ...  
\>     "B(a,0)"); ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25);

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasAplikom7Luthfia25030630093-034.png](images/TugasAplikom7Luthfia25030630093-034.png)

\>&kill(sol); &kill(x); &kill(y); &kill(a); &kill(b); &kill(c)


    
                                     done
    

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                     2    2    2
                  - c  + b  + a
            [[x = --------------, y = 
                       2 a
              4      2  2      2  2    4      2  2    4
      sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    - --------------------------------------------------], 
                             2 a
            2    2    2
         - c  + b  + a
    [x = --------------, y = 
              2 a
            4      2  2      2  2    4      2  2    4
    sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    --------------------------------------------------]]
                           2 a
    

Ambil solusi untuk y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a
 \right)\,\left(c+b+a\right)}}{2\,a}$$Diperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+
 a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3\,\sqrt{39}}{4}$$Tentu saja, setiap segitiga siku-siku adalah kasus yang terkenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Jelas juga bahwa segitiga siku-siku tersebut adalah segitiga dengan
luas maksimal di antara segitiga dengan dua sisi 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga dengan panjang sisi 3, 4, x (1<= x <=7)


![images/TugasAplikom7Luthfia25030630093-038.png](images/TugasAplikom7Luthfia25030630093-038.png)

Kasus umum juga dapat diselesaikan.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$Sekarang mari kita cari himpunan semua titik di mana b+c=d untuk suatu
konstanta d. Diketahui bahwa ini adalah elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-
 \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c
 \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$Kemudian buat fungsinya.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); ...  
\>  
$$\frac{\left(d-c\right)^2-c^2+a^2}{2\,a}$$\>  $fy(a,c,d)


$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,
 \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$Sekarang kita dapat menggambar himpunan titik tersebut, untuk a=3,
d=5, dan sisi c bervariasi dari 1 hingga 4. Sudah diketahui bahwa
hasilnya berupa elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasAplikom7Luthfia25030630093-043.png](images/TugasAplikom7Luthfia25030630093-043.png)

Kita dapat memeriksa persamaan umum elips ini, yaitu


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)^2}{v^2}=1,$$dengan (xm,ym) adalah pusat, serta u dan v adalah setengah sumbu.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$Terlihat bahwa tinggi dan luas segitiga maksimal di titik puncak elips
(x tepat di tengah alas). Jadi, di antara segitiga dengan keliling
a+b+c=d, luasnya maksimal jika segitiga tersebut sama sisi. Hal ini
akan diturunkan secara analitis.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{
 \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,
 \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,
 a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$Kita mendapatkan nilai minimum yang dimiliki segitiga dengan salah
satu sisinya 0, dan penyelesaian a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0
  , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  , 
 \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$Ada juga metode Lagrange, yang memaksimalkan H(a,b,c)^2 dengan kendala
a+b+c=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d
            [[a = 0, b = -, c = -, la = 0], 
                         2      2
         d             d                d      d
    [a = -, b = 0, c = -, la = 0], [a = -, b = -, c = 0, la = 0], 
         2             2                2      2
                                3
         d      d      d       d
    [a = -, b = -, c = -, la = ---]]
         3      3      3       108
    

Kita dapat menggambar situasinya.


Pertama, tentukan titik-titiknya di Maxima.


\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,
 a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$Kemudian atur rentang gambar dan gambar titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/TugasAplikom7Luthfia25030630093-051.png](images/TugasAplikom7Luthfia25030630093-051.png)

Gambar ruas-ruas garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/TugasAplikom7Luthfia25030630093-052.png](images/TugasAplikom7Luthfia25030630093-052.png)

Hitung garis sumbu (garis tengah tegak lurus) sisi-sisinya di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Kemudian titik pusat lingkaran luarnya.


\>U &= lineIntersection(h,g);


Kita mendapatkan rumus jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c
 +b+a}}$$Tambahkan ke dalam gambar.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/TugasAplikom7Luthfia25030630093-054.png](images/TugasAplikom7Luthfia25030630093-054.png)

Dengan menggunakan geometri, kita memperoleh rumus sederhana


$$\frac{a}{\sin(\alpha)}=2r$$untuk radius. Kita bisa cek, apakah ini benar dengan Maxima. Maxima
akan memperhitungkan hal ini hanya jika kita mengkuadratkannya.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,
 \left(c+b-a\right)\,\left(c+b+a\right)}$$# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan oleh sebarang segitiga yang
tidak sama sisi. Garis ini melalui beberapa titik istimewa segitiga,
antara lain titik tinggi (ortosenter), pusat lingkaran luar, titik
berat, titik Exeter, dan pusat lingkaran sembilan titik.


Sebagai peragaan, kita hitung dan gambar garis Euler sebuah segitiga.


Pertama, kita definisikan titik-titik sudut segitiga di Euler.
Digunakan definisi dengan ::= agar titik-titik tersebut juga dikenal
dalam ekspresi simbolik (Maxima).


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek geometri, kita siapkan bidang gambar, lalu
tambahkan titik-titik ke dalamnya. Semua objek geometri berikutnya
ditambahkan ke gambar yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom7Luthfia25030630093-057.png](images/TugasAplikom7Luthfia25030630093-057.png)

Berikut luas segitiga menggunakan rumus determinan. Tentu saja, kita
harus mengambil nilai mutlak dari hasil ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien garis sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan juga persamaan garis tersebut.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan sebuah titik yang terletak
di sisi positif garis. Substitusi titik tersebut ke bentuk Hesse
menghasilkan jarak (positif) titik ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$Sekarang kita menghitung lingkaran luar ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Gambar lingkaran dan pusatnya. LL dan O bersifat simbolik, sehingga
keduanya dievaluasi secara numerik (dengan tanda ()) sebelum digambar.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasAplikom7Luthfia25030630093-064.png](images/TugasAplikom7Luthfia25030630093-064.png)

Kita dapat menghitung titik potong garis-garis tinggi segitiga ABC
(titik tinggi/ortosenter) dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan ke gambar.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasAplikom7Luthfia25030630093-067.png](images/TugasAplikom7Luthfia25030630093-067.png)

Titik berat seharusnya juga terletak pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/TugasAplikom7Luthfia25030630093-069.png](images/TugasAplikom7Luthfia25030630093-069.png)

Menurut teori, MH=2*MO. Untuk menunjukkannya, hasil bagi kedua jarak
perlu disederhanakan dengan radcan.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Tersedia juga fungsi untuk menghitung sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Rumus titik pusat lingkaran dalam tidak terlalu sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Hitung juga rumus jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Tambahkan ke dalam gambar.


\>color(5); plotCircle(LD()):


![images/TugasAplikom7Luthfia25030630093-074.png](images/TugasAplikom7Luthfia25030630093-074.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang
berjarak sama ke titik C dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar
sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasAplikom7Luthfia25030630093-076.png](images/TugasAplikom7Luthfia25030630093-076.png)

Kurva ini seharusnya dapat dinyatakan sebagai fungsi, tetapi pemecah
persamaan bawaan Maxima hanya dapat menemukan solusinya jika persamaan
dikuadratkan. Akibatnya, muncul juga solusi palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


$$y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$Menambahkan solusi pertama pada gambar menunjukkan bahwa itulah kurva
yang dicari. Menurut teori, kurva tersebut adalah parabola yang
diputar.


\>plot2d(&rhs(akar[1]),add=1):


![images/TugasAplikom7Luthfia25030630093-078.png](images/TugasAplikom7Luthfia25030630093-078.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jarak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik
T yang lain dan ulangi perhitungan-perhitungan di atas untuk
menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Contoh ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya
"Divine Proportions", Wildberger mengusulkan untuk mengganti konsep
klasik jarak dan sudut dengan kuadrans (quadrance) dan sebaran
(spread). Dengan kedua konsep ini, fungsi trigonometri dapat dihindari
pada banyak contoh, sehingga perhitungan tetap "rasional".


Berikut diperkenalkan kedua konsep tersebut dan diselesaikan beberapa
masalah. Di sini digunakan perhitungan simbolik Maxima, yang
sebenarnya menyembunyikan keunggulan utama trigonometri rasional,
yaitu bahwa perhitungannya dapat dilakukan hanya dengan kertas dan
pensil. Anda dipersilakan memeriksa hasilnya tanpa komputer.


Intinya, perhitungan rasional simbolik sering memberikan hasil yang
sederhana. Sebaliknya, trigonometri klasik menghasilkan bentuk
trigonometri yang rumit, yang hanya dapat dievaluasi menjadi hampiran
numerik.


\>load geometry;


Sebagai perkenalan, digunakan segitiga siku-siku dengan perbandingan
Mesir yang terkenal, yaitu 3, 4, dan 5. Perintah-perintah berikut
adalah perintah Euler untuk menggambar geometri bidang yang terdapat
dalam file Euler "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasAplikom7Luthfia25030630093-085.png](images/TugasAplikom7Luthfia25030630093-085.png)

Tentu saja


$$\sin(w_a)=\frac{a}{c},$$dengan w_a adalah besar sudut di A. Cara yang biasa untuk menghitung
sudut ini adalah dengan menggunakan invers fungsi sinus. Hasilnya
adalah sudut yang tidak "bulat", yang hanya dapat ditampilkan secara
hampiran.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Konsep pertama trigonometri rasional adalah kuadrans, yang
menggantikan jarak. Kuadrans tidak lain adalah kuadrat jarak. Pada
perhitungan berikut, a, b, dan c menyatakan KUADRANS sisi-sisinya.


Teorema Pythagoras menjadi a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua adalah sebaran (spread). Sebaran mengukur besarnya bukaan
antara dua garis. Nilainya 0 jika kedua garis sejajar dan 1 jika kedua
garis tegak lurus. Sebaran adalah kuadrat sinus sudut antara kedua
garis.


Sebaran garis AB dan AC pada gambar di atas didefinisikan sebagai


$$s_a = \sin(\alpha)^2 = \frac{a}{c},$$dengan a dan c adalah kuadrans sisi-sisi segitiga siku-siku yang salah
satu sudutnya berada di A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja nilai ini lebih mudah dihitung daripada sudutnya. Namun,
kita kehilangan sifat bahwa sudut dapat dijumlahkan dengan mudah.


Kita juga dapat mengubah nilai hampiran sudut wa menjadi sebaran, lalu
menampilkannya sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Aturan kosinus pada trigonometri klasik diterjemahkan menjadi "aturan
silang" (cross law) berikut.


$$(c+b-a)^2 = 4 b c \, (1-s_a)$$Di sini a, b, dan c adalah kuadrans sisi-sisi segitiga, dan s_a adalah
sebaran di titik sudut A. Seperti biasa, sisi a berhadapan dengan
sudut A.


Aturan ini sudah diimplementasikan dalam file geometry.e yang telah
dimuat ke Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(
 {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+
 \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,
 \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} \right] $$Untuk segitiga kita, diperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Aturan silang dapat digunakan untuk mencari sebaran di A. Caranya,
susun aturan silang untuk kuadrans a, b, dan c, lalu selesaikan untuk
sebaran sa yang belum diketahui.


Hal ini mudah dikerjakan dengan tangan, tetapi di sini digunakan
Maxima. Tentu saja hasilnya sama dengan yang sudah diperoleh.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$Hasil ini sudah kita ketahui. Definisi sebaran adalah kasus khusus
dari aturan silang.


Aturan silang juga dapat diselesaikan untuk a, b, c umum. Hasilnya
adalah rumus untuk menghitung sebaran suatu sudut segitiga jika
diketahui kuadrans ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,
 {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , 
 \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)
 \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{
 5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{
 3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}
 +25}{18} \right] =0 \right] $$Hasil tersebut dapat dijadikan fungsi. Fungsi seperti itu sudah
didefinisikan dalam file geometry.e.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, fungsi ini dapat digunakan untuk menghitung sudut
segitiga dengan panjang sisi-sisi


$$a, \quad a, \quad \frac{4a}{7}$$Hasilnya rasional, sesuatu yang tidak mudah diperoleh jika menggunakan
trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Berikut sudut tersebut dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang kita coba contoh yang lebih umum.


Ditentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Luthfia25030630093-098.png](images/TugasAplikom7Luthfia25030630093-098.png)

Dengan teorema Pythagoras, jarak antara dua titik mudah dihitung.
Pertama digunakan fungsi distance dari file geometry.e. Fungsi
distance menggunakan geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$File geometry.e juga memuat fungsi untuk menghitung kuadrans antara
dua titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiganya bukan
segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$Pertama, hitung sudut dengan cara tradisional. Fungsi computeAngle
menggunakan metode biasa berdasarkan hasil kali titik dua vektor.
Hasilnya berupa hampiran bilangan titik mengambang (floating point).


$$A=<1,2>\quad B=<4,3>,\quad C=<0,4>$$$$\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC$$$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta$$$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}$$\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan kertas dan pensil, hal yang sama dapat dilakukan menggunakan
aturan silang. Kuadrans a, b, dan c disubstitusikan ke aturan silang,
lalu diselesaikan untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^2=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$Hasil yang sama diberikan oleh fungsi spread yang didefinisikan dalam
"geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima memperoleh hasil yang sama dengan trigonometri biasa jika kita
memaksanya. Maxima menyederhanakan bentuk sin(arccos(...)) menjadi
pecahan. Kebanyakan siswa tidak dapat melakukan hal ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah sebaran di B diketahui, kita dapat menghitung (kuadrans)
tinggi ha pada sisi a. Ingat bahwa


$$s_b=\frac{h_a}{c}$$menurut definisi.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat dengan program geometri C.a.R., yang dapat
menggambar kuadrans dan sebaran.


![images/TugasAplikom7Luthfia25030630093-114.png](images/TugasAplikom7Luthfia25030630093-114.png)

Menurut definisi, panjang ha adalah akar kuadrat dari kuadransnya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang luas segitiga dapat dihitung. Jangan lupa bahwa kita sedang
bekerja dengan kuadrans!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan biasa memberikan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang masalah ini diselesaikan secara umum.


\>&remvalue(a,b,c,sb,ha);


Pertama dihitung sebaran di B untuk segitiga dengan sisi a, b, dan c.
Lalu dihitung kuadrat luasnya ("kuadrea"), difaktorkan dengan Maxima,
dan diperoleh rumus Heron yang terkenal.


Memang, hal ini sulit dilakukan dengan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$## Aturan Sebaran Tripel

Kelemahan sebaran adalah bahwa sebaran tidak dapat dijumlahkan seperti
sudut.


Namun, tiga sebaran pada sebuah segitiga memenuhi aturan "sebaran
tripel" (triple spread) berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk sebarang tiga sudut yang jumlahnya 180°.


$$\alpha+\beta+\gamma=\pi$$Karena sebaran sudut


$$\alpha, \pi-\alpha$$sama, aturan sebaran tripel juga berlaku jika


$$\alpha+\beta=\gamma$$Karena sebaran sudut negatif juga sama, aturan sebaran tripel juga
berlaku jika


$$\alpha+\beta+\gamma=0$$Sebagai contoh, kita dapat menghitung sebaran sudut 60°, yaitu 3/4.
Persamaannya mempunyai solusi kedua, yaitu ketika semua sebaran
bernilai 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Sebaran sudut 90° jelas sama dengan 1. Jika dua sudut berjumlah 90°,
sebaran-sebarannya memenuhi persamaan sebaran tripel dengan a, b, 1.
Perhitungan berikut menghasilkan a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$Karena sebaran 180°-t sama dengan sebaran t, rumus sebaran tripel juga
berlaku jika salah satu sudut merupakan jumlah atau selisih dua sudut
lainnya.


Dengan demikian, kita dapat mencari sebaran sudut rangkap. Perhatikan
bahwa ada dua solusi. Solusi pertama dijadikan fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Berikut situasi yang sudah kita kenal.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Luthfia25030630093-129.png](images/TugasAplikom7Luthfia25030630093-129.png)

Kita hitung panjang garis bagi sudut di A, tetapi untuk a, b, c umum.


\>&remvalue(a,b,c);


Pertama dihitung sebaran setengah sudut di A menggunakan rumus sebaran
tripel.


Masalah yang sama muncul lagi: rumus ini mempunyai dua solusi, dan
kita harus memilih yang benar. Solusi yang lain berkaitan dengan
setengah dari sudut 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$Periksa untuk segitiga Mesir (3, 4, 5).


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Sudut tersebut dapat ditampilkan di Euler setelah sebarannya diubah ke
radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah titik potong garis bagi sudut A dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/TugasAplikom7Luthfia25030630093-134.png](images/TugasAplikom7Luthfia25030630093-134.png)

Periksa kedua sudut pada contoh khusus ini.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang dihitung panjang garis bagi AP.


Digunakan aturan sinus pada segitiga APC. Aturan sinus menyatakan
bahwa


$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$berlaku pada sebarang segitiga. Jika dikuadratkan, aturan ini menjadi
"aturan sebaran" (spread law)


$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_c}$$dengan a, b, c menyatakan kuadrans.


Karena sebaran sudut CPA adalah 1-sa2, diperoleh bisa/1 = b/(1-sa2),
sehingga bisa (kuadrans garis bagi sudut) dapat dihitung.


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Periksa rumus ini untuk nilai-nilai segitiga Mesir.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Titik P juga dapat dihitung dengan rumus sebaran.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$Nilainya sama dengan yang diperoleh dengan rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/TugasAplikom7Luthfia25030630093-139.png](images/TugasAplikom7Luthfia25030630093-139.png)

Maxima dapat digunakan untuk menyelesaikan rumus sebaran tripel untuk
sudut-sudut di pusat O terhadap r. Dengan demikian diperoleh rumus
kuadrat jari-jari lingkaran luar dalam kuadrans sisi-sisinya.


Kali ini Maxima menghasilkan beberapa solusi kompleks, yang kita
abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]) ...  
\>     ; $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Hasilnya dapat dijadikan fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Periksa hasilnya untuk titik-titik A, B, C.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


    1

Faktanya, sebaran sudut CBA hanya bergantung pada b dan r. Inilah
teorema sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Jadi sebaran sudut keliling tersebut adalah b/(4r), dan terlihat bahwa
sudut keliling yang menghadap tali busur b adalah setengah sudut
pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$# Contoh 6: Jarak Minimal pada Bidang

## Catatan Awal

Fungsi yang memetakan setiap titik M pada bidang ke jarak AM antara
titik tetap A dan M mempunyai kurva ketinggian (garis kontur) yang
cukup sederhana, yaitu lingkaran-lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="Jika terlihat elips, buat jendela gambar berbentuk persegi"):


![images/TugasAplikom7Luthfia25030630093-143.png](images/TugasAplikom7Luthfia25030630093-143.png)

Grafiknya juga cukup sederhana, yaitu bagian atas sebuah kerucut.


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasAplikom7Luthfia25030630093-144.png](images/TugasAplikom7Luthfia25030630093-144.png)

Tentu saja nilai minimum 0 dicapai di A.


## Dua Titik

Sekarang perhatikan fungsi MA+MB dengan A dan B dua titik tetap. Sudah
diketahui bahwa kurva ketinggiannya berupa elips dengan titik fokus A
dan B, kecuali nilai minimum AB yang dicapai di sepanjang ruas garis
[AB].


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasAplikom7Luthfia25030630093-145.png](images/TugasAplikom7Luthfia25030630093-145.png)

Grafiknya lebih menarik.


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasAplikom7Luthfia25030630093-146.png](images/TugasAplikom7Luthfia25030630093-146.png)

Pembatasan pada garis (AB) lebih dikenal, yaitu grafik fungsi
|x+1|+|x-1|.


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasAplikom7Luthfia25030630093-147.png](images/TugasAplikom7Luthfia25030630093-147.png)

## Tiga Titik

Untuk tiga titik, keadaannya tidak sesederhana itu. Tidak banyak yang
tahu bahwa MA+MB+MC mencapai nilai minimum di satu titik pada bidang,
tetapi titik tersebut tidak mudah ditentukan.


1) Jika salah satu sudut segitiga ABC lebih dari 120° (misalnya di A),
minimum dicapai di titik sudut tersebut (nilai minimumnya AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasAplikom7Luthfia25030630093-148.png](images/TugasAplikom7Luthfia25030630093-148.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Minimum terletak di A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Luthfia25030630093-149.png](images/TugasAplikom7Luthfia25030630093-149.png)

2) Jika semua sudut segitiga ABC kurang dari 120°, minimum dicapai di
titik F di bagian dalam segitiga, yaitu satu-satunya titik yang
melihat ketiga sisi segitiga dengan sudut yang sama (masing-masing
120°).


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasAplikom7Luthfia25030630093-150.png](images/TugasAplikom7Luthfia25030630093-150.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Luthfia25030630093-151.png](images/TugasAplikom7Luthfia25030630093-151.png)

Menggambar ulang gambar di atas dengan perangkat lunak geometri
merupakan kegiatan yang menarik; misalnya, ada perangkat lunak
berbasis Java yang memiliki perintah "garis kontur".


Semua hal di atas ditemukan oleh Pierre de Fermat, seorang hakim
Prancis. Ia berkorespondensi dengan para pencinta matematika lain
seperti pastor Marin Mersenne dan Blaise Pascal, yang bekerja di
bidang perpajakan. Karena itu, titik F yang membuat FA+FB+FC minimal
disebut titik Fermat segitiga. Namun, tampaknya beberapa tahun
sebelumnya Torricelli dari Italia telah menemukan titik ini lebih dulu
daripada Fermat. Bagaimanapun, menurut tradisi titik ini dinamai F.


## Empat Titik

Langkah berikutnya adalah menambahkan titik keempat D dan mencoba
meminimumkan MA+MB+MC+MD. Bayangkan Anda adalah operator TV kabel yang
ingin mencari lokasi antena agar dapat melayani empat desa dengan
kabel sependek mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasAplikom7Luthfia25030630093-152.png](images/TugasAplikom7Luthfia25030630093-152.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasAplikom7Luthfia25030630093-153.png](images/TugasAplikom7Luthfia25030630093-153.png)

Masih ada nilai minimum, dan minimum tersebut tidak dicapai di salah
satu titik A, B, C, maupun D.


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya pada kasus ini koordinat titik optimalnya rasional atau
hampir rasional, yaitu (1/7, 1/7). Titik tersebut adalah titik potong
kedua diagonal segi-4 konveks dengan titik sudut A, B, D, C (diagonal
AD dan BC), karena untuk setiap titik M berlaku MA+MD &gt;= AD dan MB+MC
&gt;= BC, dengan kesamaan hanya jika M terletak pada kedua diagonal.


\>lineIntersection(lineThrough(A,D),lineThrough(B,C)), [1/7,1/7]


    [0.142857,  0.142857]
    [0.142857,  0.142857]

Sekarang ABCD berupa persegi. Kita harapkan titik optimalnya adalah
pusat persegi ABCD.


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasAplikom7Luthfia25030630093-154.png](images/TugasAplikom7Luthfia25030630093-154.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasAplikom7Luthfia25030630093-155.png](images/TugasAplikom7Luthfia25030630093-155.png)

\>neldermin("f",[0.2,0.2]) // titik optimal untuk persegi


    [0,  0]

# Contoh 7: Bola Dandelin dengan Povray

Bagian Povray pada contoh ini memerlukan program POV-Ray (versi 3.7)
yang sudah terpasang, dan lokasi pvengine.exe ditentukan pada variabel
defaultpovray di bawah. Bagian 2D (irisan kerucut dan lingkaran
Dandelin) dapat dijalankan tanpa POV-Ray.


Pertama dihitung jari-jari kedua bola.


Pada gambar di bawah terlihat bahwa diperlukan dua lingkaran yang
menyinggung dua garis pembentuk kerucut, serta satu garis yang
mewakili bidang pemotong kerucut.


Untuk itu digunakan file geometry.e dari Euler.


\>load geometry;


Pertama, dua garis pembentuk kerucut (dengan puncak di titik asal dan
kemiringan a).


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian garis ketiga, yaitu irisan bidang pemotong.


\>gb &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Gambar semuanya sejauh ini (dengan a=2).


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(gb(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasAplikom7Luthfia25030630093-156.png](images/TugasAplikom7Luthfia25030630093-156.png)

Sekarang ambil titik sebarang pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jaraknya ke g1.


\>dg1 &= distance(P,projectToLine(P,g1)); $dg1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$Hitung jaraknya ke garis bidang gb.


\>dg &= distance(P,projectToLine(P,gb)); $dg


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$Cari pusat kedua lingkaran, yaitu titik-titik yang jaraknya ke g1 dan
ke gb sama.


\>sol &= solve(dg1^2=dg^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Ada dua solusi.


Solusi simbolik tersebut dievaluasi untuk memperoleh kedua pusat dan
kedua jari-jarinya.


\>u := sol()


    [0.333333,  1]

\>dd := dg()


    [0.149071,  0.447214]

Gambar kedua lingkaran ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>color(1); insimg;


![images/TugasAplikom7Luthfia25030630093-160.png](images/TugasAplikom7Luthfia25030630093-160.png)

Kedua lingkaran merah adalah irisan bola-bola Dandelin. Setiap bola
menyinggung kerucut (garis biru) dan bidang pemotong (garis hitam).
Titik singgung bola dengan bidang adalah kedua titik fokus elips hasil
irisan kerucut dan bidang.


\>P3=projectToLine([0,u[1]],gb()), P4=projectToLine([0,u[2]],gb())


    [-0.0666667,  0.466667]
    [0.2,  0.6]

\>plotPoint(P3,"F1"); plotPoint(P4,"F2"); insimg;


![images/TugasAplikom7Luthfia25030630093-161.png](images/TugasAplikom7Luthfia25030630093-161.png)

## Gambar dengan Povray

Selanjutnya semua objek digambar dengan Povray. Jika Anda mengubah
salah satu perintah dalam urutan perintah Povray berikut, jalankan
kembali semua perintah dengan Shift-Return.


Pertama, muat fungsi-fungsi povray dan tentukan lokasi program
POV-Ray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Atur adegan (scene) dengan tepat.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Tulis kedua bola ke file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Tulis kerucutnya (transparan).


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Buat bidang pemotong yang dibatasi oleh kerucut.


\>gp=gb();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Buat dua titik pada lingkaran tempat bola menyinggung kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian dua titik tempat bola menyinggung bidang. Keduanya adalah
titik fokus elips.


\>P3=projectToLine([0,u[1]],gb()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],gb()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Hitung titik potong P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Hubungkan titik-titik tersebut dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Buat pita abu-abu tempat bola menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


![images/TugasAplikom7Luthfia25030630093-162.png](images/TugasAplikom7Luthfia25030630093-162.png)

Untuk memperoleh gambar anaglif, semua perintah di atas dimasukkan ke
dalam sebuah fungsi adegan. Fungsi ini akan dipanggil dua kali.


\>function scene () ...


    global a,u,dd,gb,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=gb();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],gb()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],gb()); P4=[P4[1],0,P4[2]];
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
Diperlukan kacamata merah/sian untuk melihat efek tiga dimensi
berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/TugasAplikom7Luthfia25030630093-163.png](images/TugasAplikom7Luthfia25030630093-163.png)

# Contoh 8: Geometri Bumi

Pada bagian ini dilakukan beberapa perhitungan geometri bola.
Fungsi-fungsinya terdapat dalam file "spherical.e" di folder contoh
EMT. File tersebut perlu dimuat terlebih dahulu.


\>load "spherical.e";


Posisi geografis dinyatakan dengan vektor dua koordinat dalam radian
(lintang utara dan bujur timur; nilai negatif untuk lintang selatan
dan bujur barat). Berikut koordinat Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Posisi ini dapat ditampilkan dengan sposprint (cetak posisi pada
bola).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Tambahkan dua kota lagi, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama dihitung vektor dari satu titik ke titik lain pada bola ideal.
Vektor ini berbentuk [arah, jarak] dalam radian. Untuk menghitung
jarak di bumi, jarak tersebut dikalikan dengan jari-jari bumi pada
garis lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini adalah hampiran yang cukup baik. Fungsi berikut menggunakan
hampiran yang lebih baik. Pada jarak sedekat ini, hasilnya hampir
sama.


\>esdist(FMIPA,Semarang)-\>" km", // perkiraan jarak FMIPA-Semarang


    88.0114026318 km

Ada fungsi untuk menghitung arah (heading) dengan memperhitungkan
bentuk bumi yang elipsoid. Hasilnya ditampilkan dengan format khusus.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut segitiga pada bola lebih dari 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Kelebihan sudut ini dapat digunakan untuk menghitung luas segitiga.
Catatan: untuk segitiga kecil, hasilnya tidak akurat karena galat
pengurangan asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2", // perkiraan luas segitiga FMIPA-Solo-Semarang


    2116.02948749 km^2

Ada fungsi untuk keperluan ini, yang menggunakan garis lintang
rata-rata segitiga untuk menghitung jari-jari bumi, dan menangani
galat pembulatan untuk segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke suatu posisi. Vektor memuat arah
dan jarak, keduanya dalam radian. Untuk memperoleh vektor digunakan
svector, dan untuk menambahkan vektor ke posisi digunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi tersebut mengasumsikan bumi berbentuk bola ideal. Hal
yang sama untuk bumi elipsoid:


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Sekarang contoh yang lebih besar, yaitu Tugu Jogja dan Monas Jakarta
(koordinatnya dicari dengan Google Earth).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya 429,66 km. Kita memperoleh hampiran
yang baik.


\>esdist(Tugu,Monas)-\>" km", // perkiraan jarak Tugu Jogja - Monas Jakarta


    431.565659488 km

Arahnya sama dengan yang dihitung oleh Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, posisi tujuan tidak lagi tepat jika arah dan jarak tersebut
ditambahkan ke posisi awal. Hal ini karena fungsi inversnya tidak
dihitung secara eksak, melainkan dengan hampiran jari-jari bumi di
sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Meskipun demikian, kesalahannya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja kita tidak dapat berlayar dengan arah tetap dari satu
tempat ke tempat lain jika ingin menempuh jalur terpendek. Bayangkan
Anda terbang ke arah timur laut dari titik mana pun di bumi; Anda akan
berputar menuju kutub utara. Lingkaran besar tidak mengikuti arah yang
tetap!


Perhitungan berikut menunjukkan bahwa kita akan meleset dari tujuan
jika menggunakan arah yang sama selama perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang, mulai dari Tugu, tambahkan 10 kali sepersepuluh jarak dengan
arah awal menuju Monas.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya meleset cukup jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, ambil dua titik di bumi pada garis lintang yang
sama.


\>P1=[30°,10°]; P2=[30°,50°];


Jalur terpendek dari P1 ke P2 bukanlah lingkaran garis lintang 30°,
melainkan jalur yang lebih pendek yang berangkat 10° lebih ke utara di
P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita terus mengikuti arah kompas ini, kita akan berputar
menuju kutub utara! Jadi arah perjalanan harus disesuaikan. Secara
kasar, arah disesuaikan setiap 1/10 dari jarak total.


\>p=P1; dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya tidak tepat, karena sedikit kesalahan bertambah jika arah
yang sama diikuti terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Hampiran yang baik diperoleh jika arah disesuaikan setiap 1/100 dari
jarak total dari Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh barisan posisi GPS di
sepanjang lingkaran besar menuju Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita tulis sebuah fungsi yang menggambar bumi, kedua posisi, dan
posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambar semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/TugasAplikom7Luthfia25030630093-164.png](images/TugasAplikom7Luthfia25030630093-164.png)

Atau gunakan plot3d untuk memperoleh tampilan anaglif. Tampilan ini
terlihat sangat bagus dengan kacamata merah/sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasAplikom7Luthfia25030630093-165.png](images/TugasAplikom7Luthfia25030630093-165.png)

# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut berada di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


- Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisi-sisinya merupakan garis singgung lingkaran yang sama, yakni
lingkaran dalam segi-4 tersebut).


- Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis
bagi sudutnya bertemu di satu titik.


- Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


- Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis singgung
apabila hasil kali panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu elips jika diketahui kedua titik fokusnya, misalnya
P dan Q. Ingat, elips dengan fokus P dan Q adalah tempat kedudukan
titik-titik yang jumlah jaraknya ke P dan ke Q selalu sama (konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat, hiperbola dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih (mutlak) jaraknya ke P dan ke Q
selalu sama (konstan).


## Penyelesaian Latihan 1: Segi-n Beraturan

Titik sudut ke-k (k = 0, 1, ..., n-1) adalah


$$P_k=\left(O_1+r\cos\left(t_0+\frac{2\pi k}{n}\right),\ O_2+r\sin\left(t_0+\frac{2\pi k}{n}\right)\right),$$dengan t0 = pi/2 untuk n ganjil (satu titik sudut tepat di atas pusat)
dan t0 = 0 untuk n genap (dua titik sudut di kanan dan kiri pusat,
segaris mendatar dengan pusat). Fungsi segin menghasilkan matriks 2 x
n yang kolom-kolomnya adalah titik-titik sudut.


\>function segin(n,r,O) ...


      if mod(n,2)==1 then t0=pi/2; else t0=0; endif;
      t=t0+(0:n-1)*2*pi/n;
      return [O[1]+r*cos(t); O[2]+r*sin(t)];
    endfunction
</pre>
Fungsi plotsegin menggambar lingkaran luar, sisi-sisi, titik-titik
sudut, dan titik pusat segi-n.


\>function plotsegin(n,r,O) ...


      V=segin(n,r,O);
      plotCircle(circleWithCenter(O,r),"");
      for k=1 to n;
        plotSegment(V[,k]',V[,mod(k,n)+1]',"");
        plotPoint(V[,k]',"");
      end;
      plotPoint(O,"O");
      return V;
    endfunction
</pre>
Fungsi luaspoligon menghitung luas poligon dengan rumus tali sepatu
(shoelace).


\>function luaspoligon(V) ...


      n=cols(V); i2=(2:n)|1;
      return abs(sum(V[1]*V[2,i2]-V[1,i2]*V[2]))/2;
    endfunction
</pre>
Contoh n ganjil: segi-5 beraturan dengan pusat O=(0,0) dan r=1.


\>aspect(1); setPlotRange(-1.5,1.5,-1.5,1.5); V5=plotsegin(5,1,[0,0]); insimg;


![images/TugasAplikom7Luthfia25030630093-167.png](images/TugasAplikom7Luthfia25030630093-167.png)

\>V5 // titik-titik sudut segi-5


                0     -0.951057     -0.587785      0.587785      0.951057 
                1      0.309017     -0.809017     -0.809017      0.309017 

\>distance(V5[,1]',V5[,2]'), 2\*sin(pi/5) // panjang sisi = 2r sin(pi/n)


    1.17557050458
    1.17557050458

\>luaspoligon(V5), 5/2\*sin(2\*pi/5) // luas = (n/2) r^2 sin(2pi/n)


    2.37764129074
    2.37764129074

Contoh n genap: segi-6 beraturan dengan pusat O=(1,1) dan r=2.


\>setPlotRange(-1.5,3.5,-1.5,3.5); V6=plotsegin(6,2,[1,1]); insimg;


![images/TugasAplikom7Luthfia25030630093-168.png](images/TugasAplikom7Luthfia25030630093-168.png)

\>V6


    Real 2 x 6 matrix
    
                3             2             0            -1     ...
                1       2.73205       2.73205             1     ...

\>distance(V6[,1]',V6[,2]'), 2\*2\*sin(pi/6) // sisi segi-6 sama dengan r


    2
    2

\>luaspoligon(V6), 6/2\*2^2\*sin(2\*pi/6)


    10.3923048454
    10.3923048454

Segi-3, segi-4, segi-7, dan segi-8 beraturan sekaligus (r=1).


\>setPlotRange(-1.2,9.2,-1.6,1.6); V=plotsegin(3,1,[0,0]); V=plotsegin(4,1,[2.7,0]); ...  
\>     V=plotsegin(7,1,[5.4,0]); V=plotsegin(8,1,[8.1,0]); insimg;


![images/TugasAplikom7Luthfia25030630093-169.png](images/TugasAplikom7Luthfia25030630093-169.png)

## Penyelesaian Latihan 2: Parabola melalui Tiga Titik

Dipilih titik-titik P1(-1,2), P2(1,-2), dan P3(3,6). Substitusi ke y =
ax^2 + bx + c menghasilkan SPL


$$\begin{aligned} a-b+c&=2\\ a+b+c&=-2\\ 9a+3b+c&=6\end{aligned}$$\>P1=[-1,2]; P2=[1,-2]; P3=[3,6];

\>M=[P1[1]^2,P1[1],1; P2[1]^2,P2[1],1; P3[1]^2,P3[1],1]; v=[P1[2];P2[2];P3[2]];

\>abc=M\\v // penyelesaian SPL: [a; b; c]


              1.5 
               -2 
             -1.5 

\>&solve([k1-k2+k3=2,k1+k2+k3=-2,9\*k1+3\*k2+k3=6],[k1,k2,k3]) // secara eksak dengan Maxima


    
                               3                   3
                        [[k1 = -, k2 = - 2, k3 = - -]]
                               2                   2
    

Jadi persamaan parabolanya y = 1,5x^2 - 2x - 1,5.


\>setPlotRange(-3,5,-4,10); plotPoint(P1,"P1"); plotPoint(P2,"P2"); plotPoint(P3,"P3"); ...  
\>     plot2d("abc[1]\*x^2+abc[2]\*x+abc[3]",-3,5,color=red,\>add):


![images/TugasAplikom7Luthfia25030630093-171.png](images/TugasAplikom7Luthfia25030630093-171.png)

\>abc[1]\*[P1[1],P2[1],P3[1]]^2+abc[2]\*[P1[1],P2[1],P3[1]]+abc[3] // cek: harus [2,-2,6]


    [2,  -2,  6]

## Penyelesaian Latihan 3: Segi-4 Garis Singgung

Fungsi berikut menguji apakah keempat garis bagi sudut segi-4 ABCD
bertemu di satu titik. Titik I adalah titik potong garis bagi sudut A
dan B; e3 dan e4 adalah jarak (bertanda) titik I ke garis bagi sudut C
dan D. Jika e3 dan e4 nol, keempat garis bagi bertemu di I.


\>function cekgarissinggung(A,B,C,D) ...


      l1=angleBisector(D,A,B); l2=angleBisector(A,B,C);
      l3=angleBisector(B,C,D); l4=angleBisector(C,D,A);
      I=lineIntersection(l1,l2);
      e3=(l3[1]*I[1]+l3[2]*I[2]-l3[3])/norm(l3[1:2]);
      e4=(l4[1]*I[1]+l4[2]*I[2]-l4[3])/norm(l4[1:2]);
      return {I,e3,e4};
    endfunction
</pre>
\>function plotsegi4(A,B,C,D) ...


      plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");
      plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,""); plotSegment(D,A,"");
      color(5);
      plotLine(angleBisector(D,A,B),""); plotLine(angleBisector(A,B,C),"");
      plotLine(angleBisector(B,C,D),""); plotLine(angleBisector(C,D,A),"");
      color(1);
    endfunction
</pre>
Contoh (a). Titik-titik sudut A, B, C, D berikut diperoleh sebagai
titik potong garis-garis x cos(t) + y sin(t) = 1 untuk t = 0, 100°,
200°, dan 290°. Koordinatnya:


\>tg=[0,100,200,290]\*pi/180; G=cos(tg)'|sin(tg)'|ones(4,1);

\>A=lineIntersection(G[4],G[1]), B=lineIntersection(G[1],G[2]), ...  
\>     C=lineIntersection(G[2],G[3]), D=lineIntersection(G[3],G[4])


    [1,  -0.700208]
    [1,  1.19175]
    [-1.3473,  0.777862]
    [-0.597672,  -1.28171]

\>{I,e3,e4}=cekgarissinggung(A,B,C,D); I, e3, e4


    [0,  0]
    0
    0

e3 dan e4 bernilai (hampir) nol, jadi keempat garis bagi sudut bertemu
di titik I, sehingga ABCD adalah segi-4 garis singgung. Jari-jari
lingkaran dalam adalah jarak I ke salah satu sisi; jaraknya ke keempat
sisi sama.


\>rI=distance(I,projectToLine(I,lineThrough(A,B)))


    1

\>distance(I,projectToLine(I,lineThrough(B,C))), distance(I,projectToLine(I,lineThrough(C,D))), distance(I,projectToLine(I,lineThrough(D,A)))


    1
    1
    1

\>setPlotRange(-2.5,1.7,-3.2,2.2); plotsegi4(A,B,C,D); ...  
\>     plotPoint(I,"I"); color(2); plotCircle(circleWithCenter(I,rI),""); color(1); insimg;


![images/TugasAplikom7Luthfia25030630093-172.png](images/TugasAplikom7Luthfia25030630093-172.png)

Syarat panjang sisi. Hitung jumlah dan hasil kali panjang sisi-sisi
yang berhadapan.


\>AB=distance(A,B); BC=distance(B,C); CD=distance(C,D); DA=distance(D,A);

\>AB+CD, BC+DA // jumlah sisi berhadapan


    4.0837147234
    4.0837147234

\>AB\*CD, BC\*DA // hasil kali sisi berhadapan


    4.14671260549
    4.05245688363

Jumlah sisi-sisi yang berhadapan sama (AB+CD = BC+DA), tetapi hasil
kalinya tidak sama. Jadi syarat yang benar adalah teorema Pitot:
segi-4 konveks merupakan segi-4 garis singgung jika dan hanya jika
jumlah panjang sisi-sisi yang berhadapan sama. (Syarat hasil kali sisi
berhadapan sama berlaku untuk segi-4 harmonik, yaitu segi-4 tali busur
khusus, bukan untuk segi-4 garis singgung; pada layang-layang kedua
syarat kebetulan sama-sama terpenuhi.)


Alasan teorema Pitot: dari setiap titik sudut, dua ruas garis singgung
ke lingkaran dalam sama panjang. Jika panjang ruas-ruas singgung dari
A, B, C, D adalah p, q, s, w, maka AB = p+q, BC = q+s, CD = s+w, DA =
w+p, sehingga AB+CD = p+q+s+w = BC+DA.


Contoh (b). Persegi panjang 4 x 2 bukan segi-4 garis singgung.


\>A=[0,0]; B=[4,0]; C=[4,2]; D=[0,2];

\>{I,e3,e4}=cekgarissinggung(A,B,C,D); I, e3, e4


    [2,  2]
    -1.41421356237
    1.41421356237

\>distance(A,B)+distance(C,D), distance(B,C)+distance(D,A)


    8
    4

\>setPlotRange(-1,5,-2,4); plotsegi4(A,B,C,D); plotPoint(I,"I"); insimg;


![images/TugasAplikom7Luthfia25030630093-173.png](images/TugasAplikom7Luthfia25030630093-173.png)

Di sini e3 tidak nol: keempat garis bagi tidak bertemu di satu titik
(terlihat dua titik potong yang berbeda), dan jumlah sisi berhadapan
tidak sama (8 dan 4). Jadi persegi panjang ini tidak mempunyai
lingkaran dalam.


## Penyelesaian Latihan 4: Elips dengan Fokus P dan Q

Dipilih fokus P(-1,-0.5), Q(2,1), dan jumlah jarak 2a = 5. Pusat elips
M adalah titik tengah PQ, c = |PQ|/2, dan b = sqrt(a^2-c^2). Dengan
vektor satuan e1 searah PQ dan e2 tegak lurus e1, elips dapat ditulis
secara parametrik


$$X(t)=M+a\cos t\,\mathbf{e}_1+b\sin t\,\mathbf{e}_2,\qquad 0\le t\le 2\pi.$$\>P=[-1,-0.5]; Q=[2,1]; s=5; // s = 2a = jumlah jarak

\>M=(P+Q)/2; c=norm(Q-P)/2; a=s/2; b=sqrt(a^2-c^2); e1=(Q-P)/norm(Q-P); e2=[-e1[2],e1[1]];

\>M, a, b, c


    [0.5,  0.25]
    2.5
    1.85404962177
    1.67705098312

\>t=linspace(0,2\*pi,400); X=M[1]+a\*cos(t)\*e1[1]+b\*sin(t)\*e2[1]; Y=M[2]+a\*cos(t)\*e1[2]+b\*sin(t)\*e2[2];

\>setPlotRange(-3,4,-3,3.5); plotPoint(P,"P"); plotPoint(Q,"Q"); plotPoint(M,"M"); ...  
\>     plot2d(X,Y,color=red,\>add); T=[X[60],Y[60]]; plotPoint(T,"T"); ...  
\>     plotSegment(P,T,""); plotSegment(Q,T,""); insimg;


![images/TugasAplikom7Luthfia25030630093-175.png](images/TugasAplikom7Luthfia25030630093-175.png)

Pemeriksaan: jumlah jarak setiap titik pada kurva ke P dan Q.


\>dsum=sqrt((X-P[1])^2+(Y-P[2])^2)+sqrt((X-Q[1])^2+(Y-Q[2])^2); min(dsum), max(dsum)


    5
    5

\>distance(T,P)+distance(T,Q)


    5

Cara lain: elips sebagai kurva ketinggian (kontur) fungsi jumlah jarak
pada tingkat 5. Hasilnya berimpit dengan kurva merah di atas.


\>setPlotRange(-3,4,-3,3.5); plotPoint(P,"P"); plotPoint(Q,"Q"); ...  
\>     plot2d("sqrt((x-P[1])^2+(y-P[2])^2)+sqrt((x-Q[1])^2+(y-Q[2])^2)",level=s,add=1,contourcolor=blue); insimg;


![images/TugasAplikom7Luthfia25030630093-176.png](images/TugasAplikom7Luthfia25030630093-176.png)

## Penyelesaian Latihan 5: Hiperbola dengan Fokus P dan Q

Digunakan fokus yang sama, P(-1,-0.5) dan Q(2,1), dengan selisih jarak
mutlak 2a = 2 (harus lebih kecil dari |PQ|). Maka a = 1 dan b =
sqrt(c^2-a^2). Kedua cabang hiperbola dapat ditulis secara parametrik


$$X(u)=M\pm a\cosh u\,\mathbf{e}_1+b\sinh u\,\mathbf{e}_2,\qquad u\in\mathbb{R},$$dengan asimtot melalui M berarah a e1 + b e2 dan a e1 - b e2.


\>s=2; a=s/2; b=sqrt(c^2-a^2); a, b, c


    1
    1.34629120178
    1.67705098312

\>u=linspace(-2,2,300); ...  
\>     X1=M[1]+a\*cosh(u)\*e1[1]+b\*sinh(u)\*e2[1]; Y1=M[2]+a\*cosh(u)\*e1[2]+b\*sinh(u)\*e2[2]; ...  
\>     X2=M[1]-a\*cosh(u)\*e1[1]+b\*sinh(u)\*e2[1]; Y2=M[2]-a\*cosh(u)\*e1[2]+b\*sinh(u)\*e2[2];

\>setPlotRange(-4,5,-4,5); plotPoint(P,"P"); plotPoint(Q,"Q"); plotPoint(M,"M"); ...  
\>     plot2d(X1,Y1,color=red,\>add); plot2d(X2,Y2,color=red,\>add); ...  
\>     color(5); plotLine(lineWithDirection(M,a\*e1+b\*e2),""); plotLine(lineWithDirection(M,a\*e1-b\*e2),""); color(1); ...  
\>     T=[X1[200],Y1[200]]; plotPoint(T,"T"); plotSegment(P,T,""); plotSegment(Q,T,""); insimg;


![images/TugasAplikom7Luthfia25030630093-178.png](images/TugasAplikom7Luthfia25030630093-178.png)

Pemeriksaan: selisih jarak mutlak setiap titik pada kedua cabang.


\>d1v=abs(sqrt((X1-P[1])^2+(Y1-P[2])^2)-sqrt((X1-Q[1])^2+(Y1-Q[2])^2)); min(d1v), max(d1v)


    2
    2

\>d2v=abs(sqrt((X2-P[1])^2+(Y2-P[2])^2)-sqrt((X2-Q[1])^2+(Y2-Q[2])^2)); min(d2v), max(d2v)


    2
    2

\>abs(distance(T,P)-distance(T,Q))


    2

Cara lain dengan kontur fungsi selisih jarak mutlak pada tingkat 2:


\>setPlotRange(-4,5,-4,5); plotPoint(P,"P"); plotPoint(Q,"Q"); ...  
\>     plot2d("abs(sqrt((x-P[1])^2+(y-P[2])^2)-sqrt((x-Q[1])^2+(y-Q[2])^2))",level=s,add=1,contourcolor=blue); insimg;


![images/TugasAplikom7Luthfia25030630093-179.png](images/TugasAplikom7Luthfia25030630093-179.png)

