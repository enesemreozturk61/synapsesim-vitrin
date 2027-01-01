# SynapseSim

**Robotunu gerçeğinden önce çalıştırdığın robotik simülatörü.** Fizik, ışın izleme, ekran kartında eğitim ve ROS 2 tek uygulamada; hepsi 6 GB ekran kartlı bir dizüstünde çalışıyor.

![SynapseAlp yürüyor](onizleme/tanitim.webp)

Bu yürüyüşü kimse çizmedi: insansı robotumuz SynapseAlp onu 10 dakikalık eğitimde kendisi buldu.

> Burada yalnızca videolar, görseller ve ne yaptığımızın anlatımı var; kaynak kod yok. Gördüğün her şey **simülasyondur, gerçek robotla denenmemiştir.** Görüntüler uygulamanın kendi kayıtlarıdır.

**Projeler:** [Dronla teslimat](#dört-dron-sekiz-kutu-on-altı-ev) · [Su altı mağarası](#haritası-olmayan-mağarada-kayıp-kutu) · [Hastane](#her-odaya-doğru-ilaç) · [Yürüme ve takla](#önce-yürümek-sonra-geriye-takla) · [Depo](#banttan-rafa-el-değmeden) · [144 araçlık filo](#144-araç-144-ayrı-harita)

Videolar bu sayfada oynar. Uzun filmler büyük olduğu için bağlantısına tıklayınca iner.

---

## Dört dron, sekiz kutu, on altı ev

https://github.com/user-attachments/assets/edaf9cb9-140f-436e-8be3-a99ca5d2926e

Dört SynapseValkyrie, sekiz kutuyu depodan evlerin önündeki standlara taşır. Adresler ve kutu ağırlıkları her başlatmada yeniden çekilir, yani uçuşlar ezber değildir.

- Kutuyu elektromıknatısla tutar; dron yalnızca dört pervanesinin itişiyle uçar.
- Evlerin çevresinden dolaşır ve havada öteki dronlara yol verir.
- Rüzgâr ve türbülans açıktır.

| Ölçüm | Sonuç |
|---|---|
| Rastgele görev | 60 |
| Yerine ulaşan kutu | 480 / 480 |
| Standın ortasından ortalama sapma | 2,9 cm |

*Hafif rüzgârda. Kutuların yeri kamerayla bulunmaz, simülasyondan alınır.*

**[Tam filmi indir, 73 saniye, 83 MB](../../raw/main/filmler/dron_teslimat.mp4)**

---

## Haritası olmayan mağarada kayıp kutu

https://github.com/user-attachments/assets/c9493e1d-ed96-432d-870e-f6dc86136b9c

SynapseAbyss, daha önce görmediği karanlık bir su altı mağarasına girer, kayıp kutuyu bulur ve yüzeye çıkarır. Mağara ve kutunun yeri her başlatmada baştan üretilir.

- GPS, hazır harita ve dışarıdan yardım yoktur; araç yalnızca girişin yerini bilir.
- Karanlıkta sonarla görür ve haritasını kendisi çizer. Yerini sonar, hız ölçer, jiroskop ve basınçtan hesaplar.
- Kıskaç kutuyu yalnızca sürtünmeyle tutar; dönüş yolunu kendi haritasından bulur.
- Lambaların suda dağılan ışığı, lambanın camından başlayarak hesaplanır.

| Ölçüm | Sonuç |
|---|---|
| Kutuyla dönülen mağara | 40 / 40 |
| Ortalama tünel uzunluğu | 172 m |
| Kendi yer hesabının ortalama hatası | 13 cm |

*40 mağaranın 10'unda kayaya değdi.*

**[Tam filmi indir, 90 saniye, 51 MB](../../raw/main/filmler/magara.mp4)**

---

## Her odaya doğru ilaç

https://github.com/user-attachments/assets/702fa384-cf6b-4e2d-84ee-c09927d704b4

SynapseAlp ilaç arabasını iki eliyle iter, listedeki odalara girer ve her hastanın masasına doğru şişeyi koyar.

- Koridorda yerini lidarıyla bulur, yoldaki beklenmedik eşyanın çevresinden geçer.
- Liste her turda değişir; parmaklar şişeyi yalnızca sürtünmeyle tutar.
- Teslim edilen ilaç duvardaki ekranda yeşile döner.

| Ölçüm | Sonuç |
|---|---|
| Doğru masadaki ilaç | 160 / 160 |
| Eksiksiz tur | 40 / 40 |
| Düşme | 0 |

*40 turun 8'inde bir eşyaya değdi. Şişenin yerini veren bir kameranın bulunduğu varsayılır.*

**[Tam filmi indir, 89 saniye, 55 MB](../../raw/main/filmler/hastane.mp4)**

---

## Önce yürümek, sonra geriye takla

https://github.com/user-attachments/assets/7410933c-0165-414d-904f-8705443ca207

Yürüyüşü kimse göstermez. SynapseAlp'in kopyaları ekran kartında aynı anda dener, düşer ve öğrenir. Sonra aynı robot 40 cm'lik bir kasadan geriye takla atmayı öğrenir.

- Videodaki robotlar, eğitimin o andaki halidir: ilk saniyelerde düşerler, ikinci dakikada yirmisi de yürür.
- Taklada dışarıdan kuvvet yoktur, yalnızca eklem motorları çalışır.

| Ölçüm | Sonuç |
|---|---|
| İlk yürüyüşe kadar eğitim | 2 dakika |
| Ayakta biten takla | 298 / 300 |
| Aynı sınav, bağımsız bir fizik motorunda (MuJoCo) | 98 / 100 |

*Düz yerden takla atamaz, kasa gerekir. Eğitim kamerayla değil, eklem açıları, dönme hızı ve yer çekiminin yönüyle yapılır. Robotun kendi hızını ve yerini küçük bir hatayla bildiği varsayılır.*

**[Tam filmi indir, 71 saniye, 69 MB](../../raw/main/filmler/yurume_ve_takla.mp4)**

Aynı robot basamak çıkarken:

https://github.com/user-attachments/assets/f9bb7920-1c0e-4625-a122-a7b5f99e2428

---

## Banttan rafa, el değmeden

https://github.com/user-attachments/assets/e9ad9052-a21a-4055-8ee9-5b0dc02ea5c2

Taşıma bantları, SynapseBora kolları ve SynapseKervan araçları aynı fizik dünyasında birlikte çalışır.

- Bora kutuyu iki parmağıyla kaldırır ve bekleyen aracın çatalına koyar.
- Kervan öteki araçlara göre yol planlar ve kutuyu rafa bırakır.
- Kutuyu her yerde yalnızca sürtünme tutar.

| Ölçüm (iki kol, yedi araç, bir saatlik simülasyon) | Sonuç |
|---|---|
| Taşınan kutu | 289 |
| Düşen kutu ve çarpışma | 0 |
| Raftaki ortalama hata | 0,4 mm |

*Araçlar konumlarını burada simülasyondan alır.*

---

## 144 araç, 144 ayrı harita

https://github.com/user-attachments/assets/14326c3d-2985-4920-9379-c7fd4c3a7377

Her SynapseScout konumunu ve haritasını kendi 2B LiDAR'ından çıkarır (SLAM). Salonun planı hiçbirine verilmez. Videonun sağ üstünde bütün haritalar üst üste görünür.

- Araçlar yolunu kendisi bulur, kavşaklarda sırayla geçer ve sıradaki hedefe gider.

| Ölçüm | 48 araç, 600 s | 144 araç, 240 s |
|---|---|---|
| Ulaşılan hedef | 603 | 162 |
| Çarpışma | 0 | 0 |
| Ortalama konum hatası | 3,1 cm | 2,8 cm |

*Kendi SLAM ve navigasyonumuzdur, ROS 2 Nav2 değildir. Araçların başlangıç yeri bilinir, zemin düzdür.*

---

## Yedi özgün robot

Hepsini kendimiz tasarladık.

### SynapseAlp, insansı robot

Yürümeyi ekran kartında öğrendi, düşünce kendi kalkar.

https://github.com/user-attachments/assets/615a54a2-5d70-4bd5-ac76-2a6e1313f2f7

### SynapseScout, otonom kara aracı

Haritasını LiDAR'ıyla çıkarır; 144 araçlık filonun üyesi.

https://github.com/user-attachments/assets/c2e302b3-d2b5-42aa-a74f-c848ef19ef73

### SynapseValkyrie, dört rotorlu dron

Kutuları evlere taşıyan dron.

https://github.com/user-attachments/assets/133866a0-390b-439d-aaea-b5ed29c31d09

### SynapseAbyss, su altı aracı

Sonarı ve kıskacıyla mağaradan kutu çıkarır.

https://github.com/user-attachments/assets/a2416ef2-66ec-4511-b132-f859c7ed8f22

### SynapseBaja, arazi aracı

Bağımsız süspansiyonuyla bozuk zeminde gider.

https://github.com/user-attachments/assets/1e7712f1-3eb4-4c07-92c2-02b9d3667271

### SynapseBora, altı eksenli kol

Banttaki kutuyu aracın çatalına koyar.

https://github.com/user-attachments/assets/c591b19b-bc1e-41e7-99ba-082b0665e0a1

### SynapseKervan, depo aracı

Kutuları raflara yerleştirir.

https://github.com/user-attachments/assets/b45d7a47-f776-4a3b-bd0d-dc1d9697f574

---

## Uygulamadan görüntüler

| Işın izlemeyle orman | Işın izlemeyle fabrika avlusu |
|---|---|
| ![SynapseAlp ormanda](gorseller/alp_orman.jpg) | ![Fabrika avlusu](gorseller/avlu_rtx.jpg) |

| 3B LiDAR ışınları | SynapseBaja orman zemininde |
|---|---|
| ![LiDAR](gorseller/lidar.jpg) | ![Baja](gorseller/baja_orman.jpg) |

| Standart çizici | Donanımla ışın izleme |
|---|---|
| ![Standart](gorseller/depo_standart.jpg) | ![RTX](gorseller/depo_rtx.jpg) |

**Etiketini kendi çizen resimler.** Yapay görme eğitimi için kutular, maskeler ve derinlik elle çizilmeden çıkar:

| Kutular | Maskeler ve 3B kutular | Derinlik |
|---|---|---|
| ![Kutular](gorseller/etiket_kutu.jpg) | ![Maskeler](gorseller/etiket_maske.jpg) | ![Derinlik](gorseller/etiket_derinlik.jpg) |

| Stüdyo penceresi | SynapseAlp yakından | SynapseScout'un kamerasından |
|---|---|---|
| ![Arayüz](gorseller/arayuz.jpg) | ![Alp](gorseller/alp_ayrinti.jpg) | ![Kamera](gorseller/robot_kamerasi.jpg) |

---

## Ölçümler hakkında

Bütün sayılar kendi ölçümümüzdür ve simülasyona aittir. Ölçüm bilgisayarı: RTX 4050 Laptop 6 GB, i5-13420H.

Orman, fabrika avlusu ve mahalle sahnelerindeki taranmış modeller [Poly Haven](https://polyhaven.com) arşivindendir (CC0).

Videoların ve görsellerin bütün hakları saklıdır. İzinsiz kopyalanamaz, yeniden yayımlanamaz ve ticari olarak kullanılamaz.
