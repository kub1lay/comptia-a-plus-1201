# Depolama Aygıtları (Storage Devices)

## Depolama Türleri

| **Tür** | **Arayüz** | **Yaklaşık Hız** | **Artıları** | **Eksileri** |
| --- | --- | --- | --- | --- |
| **HDD** | SATA | 80–160 MB/s | GB başına ucuz. Yüksek kapasite. | Yavaş. Hareketli parçalar. Kırılgan (düşmeye karşı). Sesli. |
| **SSD (SATA)** | SATA | ~550 MB/s | Hareketli parça yok. Sessiz. Dayanıklı. HDD'ye göre hızlı. | SATA arayüzü ile sınırlıdır. GB başına HDD'den pahalıdır. |
| **SSD (NVMe)** | PCIe/M.2 | 3.000–7.000 MB/s | Mevcut en hızlı seçenek. Düşük gecikme. | GB başına en pahalı. Soğutucu plaka olmadan ısınabilir. |
| **Optane (Intel)** | PCIe/M.2 | Yüksek IOPS | Aşırı düşük gecikme. Önbellekleme (cache) için harika. | Üretimi durduruldu. Sınırlı kapasite seçenekleri. |

### Temel Depolama Kavramları

- **HDD RPM Hızları:** **5.400 RPM** (5.5ms gecikme, arşiv/dizüstü), **7.200 RPM** (4.2ms, standart masaüstü/NAS), **10.000 RPM** (3ms, kurumsal), **15.000 RPM** (2ms, en yüksek performans).
- **SSD Aşınma Dengeleme (Wear Leveling):** Flash bellek hücreleri yazma işlemiyle aşınır. Wear leveling, ömrü en üst düzeye çıkarmak için yazma işlemlerini tüm hücrelere eşit dağıtır. SSD denetleyicisi tarafından yönetilir.
- **SSD Dayanıklılığı (TBW):** Terabytes Written — üreticinin belirlediği toplam yazma ömrüdür. 600 TBW dereceli bir SSD, beklenen arıza öncesi 600 TB veri yazabilir. Tüketici SSD'leri: 150–600 TBW. Kurumsal SSD'ler: 1.000+ TBW.

## RAID Seviyeleri

| **RAID** | **Adı** | **Min. Disk** | **Hata Toleransı** | **Kullanılabilir Alan** | **Notlar** |
| --- | --- | --- | --- | --- | --- |
| **RAID 0** | Striping (Şeritleme) | 2 | Yok | %100 | Hızlıdır. Tek bir disk arızası = tüm verinin kaybı. |
| **RAID 1** | Mirroring (Yansılama) | 2 | 1 disk | %50 | Birebir kopya. En hızlı kurtarma. GB başına maliyetli. |
| **RAID 5** | Stripe + Parity | 3 | 1 disk | (N-1) disk | En yaygın kurumsal yapı. Eşlik (parity) verisi tüm disklere dağıtılır. |
| **RAID 6** | Çift Parity (Double) | 4 | 2 disk | (N-2) disk | Daha iyi koruma. Büyük HDD'ler için önerilir (uzun yeniden oluşturma süresi nedeniyle). |
| **RAID 10** | Yansıların Şeritlenmesi | 4 | Her yansıda 1 | %50 | En iyi performans + yedeklilik. Pahalıdır. Veritabanları için idealdir. |

> **Sınav İpucu:** **RAID bir yedekleme (backup) DEĞİLDİR.** RAID disk arızasına karşı korur; ancak yanlışlıkla silmeye, fidye yazılımına (ransomware), yangına veya hırsızlığa karşı korumaz. Her zaman ayrı yedekler tutun. RAID 0 sıfır hata toleransına sahiptir — HERHANGİ bir diskin bozulması tüm verinin kaybedilmesine yol açtığı için riski artırır.

## Çıkarılabilir Depolama (Removable Storage)

- **USB Flash Bellek:** USB üzerinden taşınabilir flash bellek. Veri aktarımı ve önyüklenebilir (bootable) kurulum medyası için yaygın olarak kullanılır.
- **Harici HDD/SSD:** USB/eSATA bağlantılı kutu içindeki sürücü. Kabul edilebilir hız için USB 3.0 veya üzeri tercih edilmelidir.
- **SD Kart:** Secure Digital. Tam boyutlu SD, miniSD, microSD. Hız sınıfları: Class 10, UHS-I, UHS-II, V30, V60, V90 (video hız sınıfı).
- **Optik (CD/DVD/Blu-ray):** Veri lazerle okunur/yazılır. **CD** = 700 MB, **DVD** = 4.7–8.5 GB, **Blu-ray** = 25–50 GB. Medya dağıtımı ve arşivleme için kullanılır; yerini büyük ölçüde USB ve çevrimiçi akışa bırakmıştır.
- **Manyetik Bant (Tape):** Yalnızca sıralı erişim (sequential access — yavaştır). TB başına son derece ucuzdur.
