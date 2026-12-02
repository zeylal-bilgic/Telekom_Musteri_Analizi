# Telekom Müşteri Kaybı Analizi

## Proje Hakkında

Bu projede telekom müşterilerine ait veriler incelenerek müşteri kaybı (churn) oranları farklı müşteri ve hizmet grupları arasında karşılaştırılmıştır. Veri hazırlama ve ilk kontroller Python ve Pandas ile, gruplara göre analizler ise MySQL sorgularıyla yürütülmüştür.

Çalışma, verideki örüntüleri betimlemeyi amaçlar. Bulgular tek başına müşteri kaybının nedenini kanıtlamaz.

## Projenin Amaçları

- CSV verisini Python ile okumak ve yapısını incelemek
- Eksik veya dönüştürülemeyen değerleri belirlemek
- Ham veriyi koruyarak analiz için ayrı bir temiz veri dosyası hazırlamak
- Müşteri kaybı oranlarını sözleşme, kıdem ve hizmet gruplarına göre karşılaştırmak
- Analiz sonuçlarını yorumlama sınırlarıyla birlikte raporlamak

## Kullanılan Araçlar

- Python 3
- Pandas
- MySQL Server
- MySQL Workbench

## Veri Seti

Analizde `WA_Fn-UseC_-Telco-Customer-Churn.csv` adlı CSV dosyası kullanılmıştır. İncelenen dosyada **7.043 satır ve 21 sütun** bulunmaktadır.

Veri seti; müşteri bilgileri, abonelik süresi, alınan hizmetler, sözleşme türü, ücretler ve müşterinin hizmetten ayrılıp ayrılmadığına ilişkin alanlar içerir. `Churn` sütunu, müşterinin ayrılıp ayrılmadığını gösterir.

## Veri Hazırlama

`TotalCharges` sütununda **11 boş değer** tespit edilmiştir. Bu değerler sıfırla doldurulmamış veya tahmin edilmemiş; ham veri korunarak temiz çalışma kopyasında eksik değer olarak ele alınmıştır.

İlk MySQL aktarımında 7.043 satırlık dosyadan 7.032 kayıt tabloya aktarılmıştır. Bu nedenle Python’daki dosya ile MySQL tablosunun kayıt sayıları karşılaştırılmalı ve analiz sonuçları yorumlanırken bu aktarım farkı göz önünde bulundurulmalıdır.

## Uygulanan Analizler

- Genel müşteri kaybı dağılımı
- Sözleşme türüne göre müşteri kaybı
- Müşteri kıdemine göre müşteri kaybı
- Teknik destek ve internet hizmeti türüne göre müşteri kaybı
- Yaşlı müşteri göstergesi ve bakmakla yükümlü olunan kişi durumuna göre müşteri kaybı
- Eksik değer ve yinelenen müşteri numarası kontrolleri

## Öne Çıkan Bulgular

- Veri setindeki 7.043 müşterinin 1.869’u (%26,54) hizmetten ayrılmış, 5.174’ü (%73,46) ayrılmamıştır.
- Aylık sözleşmeli müşterilerde ayrılma oranı %42,71; bir yıllık sözleşmelilerde %11,27; iki yıllık sözleşmelilerde %2,83 olarak hesaplanmıştır.
- Ayrılma oranı 0–12 ay kıdem grubunda %47,44; 49–72 ay grubunda %9,51 olarak bulunmuştur.
- Teknik destek almayan müşterilerde ayrılma oranı %41,64; teknik destek alanlarda %15,17’dir.
- Fiber internet grubunda ayrılma oranı %41,89; DSL grubunda %18,96 olarak hesaplanmıştır.

Bu oranlar, incelenen veri setindeki grupların karşılaştırmasını gösterir. Tek başına neden-sonuç ilişkisi kurmaz.

## Proje Yapısı

- `02_Veri/Ham/`: Ham CSV dosyasının bulunduğu klasör
- `02_Veri/Temiz/`: Analiz için hazırlanan temiz veri dosyalarının bulunduğu klasör
- `03_Python/`: Python ile veri okuma, kontrol ve hazırlama adımları

## Sınırlılıklar

- Sonuçlar kullanılan veri seti ve bu projede uygulanan analizlerle sınırlıdır.
- Grup oranları neden-sonuç ilişkisini kanıtlamaz.
- MySQL aktarımındaki 11 kayıt farkı ayrıca doğrulanmadan SQL sonuçları tüm 7.043 kayıt üzerinden hesaplanmış kabul edilmemelidir.
