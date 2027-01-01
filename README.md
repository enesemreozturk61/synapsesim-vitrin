# SynapseSim

**Robotunu gerçeğinden önce çalıştırdığın robotik simülatörü.** Fizik, ışın izleme, ekran kartında eğitim ve ROS 2 tek uygulamada; hepsi 6 GB ekran kartlı bir dizüstünde çalışıyor.

[![SynapseAlp yürüyor](onizleme/tanitim.webp)](videolar/tanitim.mp4)

Bu yürüyüşü kimse çizmedi: insansı robotumuz SynapseAlp onu 10 dakikalık eğitimde kendisi buldu.

> Burada yalnızca videolar, görseller ve ne yaptığımızın anlatımı var; kaynak kod yok. Gördüğün her şey **simülasyondur, gerçek robotla denenmemiştir.** Görüntüler uygulamanın kendi kayıtlarıdır.

**Projeler:** [Dronla teslimat](#dört-dron-sekiz-kutu-on-altı-ev) · [Su altı mağarası](#haritası-olmayan-mağarada-kayıp-kutu) · [Hastane](#her-odaya-doğru-ilaç) · [Yürüme ve takla](#önce-yürümek-sonra-geriye-takla) · [Depo](#banttan-rafa-el-değmeden) · [144 araçlık filo](#144-araç-144-ayrı-harita)

Önizlemeye tıklayınca videosu, "tam film" bağlantısı varsa uzun hali açılır. Video tarayıcıda oynamazsa dosya sayfasındaki indirme düğmesini kullan.

---

## Dört dron, sekiz kutu, on altı ev

[![Dronla teslimat](onizleme/proje_drone.webp)](videolar/proje_drone.mp4)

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

**[Tam film, 73 saniye](filmler/dron_teslimat.mp4)**

---

## Haritası olmayan mağarada kayıp kutu

[![Su altı mağarası](onizleme/proje_magara.webp)](videolar/proje_magara.mp4)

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

**[Tam film, 90 saniye](filmler/magara.mp4)**

---

## Her odaya doğru ilaç

[![Hastanede ilaç dağıtımı](onizleme/proje_hastane.webp)](videolar/proje_hastane.mp4)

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

**[Tam film, 89 saniye](filmler/hastane.mp4)**

---

## Önce yürümek, sonra geriye takla

[![Yürüme ve takla eğitimi](onizleme/proje_takla.webp)](videolar/proje_takla.mp4)

Yürüyüşü kimse göstermez. SynapseAlp'in kopyaları ekran kartında aynı anda dener, düşer ve öğrenir. Sonra aynı robot 40 cm'lik bir kasadan geriye takla atmayı öğrenir.

- Videodaki robotlar, eğitimin o andaki halidir: ilk saniyelerde düşerler, ikinci dakikada yirmisi de yürür.
- Taklada dışarıdan kuvvet yoktur, yalnızca eklem motorları çalışır.

| Ölçüm | Sonuç |
|---|---|
| İlk yürüyüşe kadar eğitim | 2 dakika |
| Ayakta biten takla | 298 / 300 |
| Aynı sınav, bağımsız bir fizik motorunda (MuJoCo) | 98 / 100 |

*Düz yerden takla atamaz, kasa gerekir. Eğitim kamerayla değil, eklem açıları, dönme hızı ve yer çekiminin yönüyle yapılır. Robotun kendi hızını ve yerini küçük bir hatayla bildiği varsayılır.*

**[Tam film, 71 saniye](filmler/yurume_ve_takla.mp4)** · [Alp basamak çıkıyor](videolar/alp_basamak.mp4)

---

## Banttan rafa, el değmeden

[![Otomatik depo](onizleme/proje_depo.webp)](videolar/proje_depo.mp4)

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

[![144 araçlık filo](onizleme/proje_filo.webp)](videolar/proje_filo.mp4)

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

Hepsini kendimiz tasarladık. Resme tıkla, robotun videosu açılsın.

| | | |
|---|---|---|
| [![Alp](gorseller/robot_alp.jpg)](videolar/robot_alp.mp4) **SynapseAlp**, insansı | [![Scout](gorseller/robot_scout.jpg)](videolar/robot_scout.mp4) **SynapseScout**, otonom kara aracı | [![Valkyrie](gorseller/robot_valkyrie.jpg)](videolar/robot_valkyrie.mp4) **SynapseValkyrie**, dört rotorlu dron |
| [![Abyss](gorseller/robot_abyss.jpg)](videolar/robot_abyss.mp4) **SynapseAbyss**, su altı aracı | [![Baja](gorseller/robot_baja.jpg)](videolar/robot_baja.mp4) **SynapseBaja**, arazi aracı | [![Bora](gorseller/robot_bora.jpg)](videolar/robot_bora.mp4) **SynapseBora**, altı eksenli kol |
| [![Kervan](gorseller/robot_kervan.jpg)](videolar/robot_kervan.mp4) **SynapseKervan**, depo aracı | | |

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
