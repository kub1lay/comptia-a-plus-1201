# Kablolar, Konektörler ve Arayüzler

## USB Standartları

| **Standart** | **Yıl** | **Maks. Hız** | **Konektör** | **Diğer Adı** |
| --- | --- | --- | --- | --- |
| USB 1.1 | 1998 | 12 Mbps | Type-A, Type-B | Full Speed |
| USB 2.0 | 2000 | 480 Mbps | Type-A, Mini, Micro | Hi-Speed |
| USB 3.0 | 2008 | 5 Gbps | Type-A (mavi), Type-C | USB 3.1 Gen 1 / SuperSpeed |
| USB 3.1 | 2013 | 10 Gbps | Type-C | USB 3.1 Gen 2 / SuperSpeed+ |
| USB 3.2 | 2017 | 20 Gbps | Type-C | Gen 2×2 |
| USB4 | 2019 | 40 Gbps | Yalnızca Type-C | Thunderbolt 3 ile birleştirildi |

> **Sınav İpucu:** USB 3.0 portları **mavi** renklidir. USB 3.1 Gen 1 = USB 3.0 (5 Gbps) demektir. USB 3.1 Gen 2 = 10 Gbps'tir. İsimlendirme kasıtlı olarak kafa karıştırıcıdır — hangi hızın hangi ada denk geldiğini mutlaka bilin.

### USB Konektör Türleri

- **Type-A:** Dikdörtgendir. Bilgisayar/ana cihaz (host) tarafındaki standart konektördür. Neredeyse her bilgisayarda bulunur. USB 1.1'den USB 3.2'ye kadar kullanılır.
- **Type-B:** Karedir. Büyük çevre birimleri (yazıcılar, tarayıcılar) tarafında bulunur. Günümüzde daha az yaygındır.
- **Mini-B:** Type-B'den daha küçüktür. Eski kameralar ve cihazlarda kullanılırdı. Büyük ölçüde kullanımdan kalkmıştır.
- **Micro-B:** Yassı ve küçüktür. Eski Android telefonların standardıydı. Bütçe dostu cihazlarda hâlâ yaygındır.
- **Type-C:** Çift yönlüdür — ters takma ihtimali yoktur. USB 3.1+, USB4 ve Thunderbolt 3/4/5 için kullanılır. Güç, veri ve görüntü aktarımı için tek konektördür.

## Thunderbolt Arayüzü

| **Sürüm** | **Hız** | **Konektör** | **Notlar** |
| --- | --- | --- | --- |
| TB 1 | 10 Gbps | Mini DisplayPort | DisplayPort cihazlarıyla uyumludur. |
| TB 2 | 20 Gbps | Mini DisplayPort | İki TB1 kanalını birleştirir. |
| TB 3 | 40 Gbps | USB-C | 2×4K ekran destekler. USB4 ile birleştirildi. |
| TB 4 | 40 Gbps | USB-C | TB3'e göre daha sıkı sertifikasyona sahiptir. Zincirleme (daisy-chain) 4 cihaza kadar destekler. |
| TB 5 | 80+ Gbps | USB-C | En yeni nesildir. 3×4K veya 1×8K ekran destekler. |

> **Sınav İpucu:** Thunderbolt portları şimşek simgesi (**⚡**) ile tanımlanır. TB3 ve TB4, USB-C konektörünü kullanır ancak USB-C ile **aynı şey değildir**. Bir Thunderbolt cihazı standart bir USB-C portuna takıldığında yalnızca USB hızlarında çalışır, Thunderbolt hızlarına çıkamaz.

## Görüntü Konektörleri (Video Connectors)

| **Konektör** | **Sinyal** | **Ses** | **Temel Bilgiler** |
| --- | --- | --- | --- |
| **VGA** | Analog | Hayır | 15-pin DB-15 (HD-15). Eski nesildir. Projektörlerde ve eski monitörlerde hâlâ yaygındır. Doğal olarak dijital sinyal taşıyamaz. |
| **DVI-A** | Yalnızca Analog | Hayır | Analog DVI'dır. Pasif adaptör ile VGA'ya bağlanabilir. |
| **DVI-D** | Yalnızca Dijital | Hayır | Dijital DVI'dır. Tek bağlantı (Single-link: 3.96 Gbps) veya Çift bağlantı (Dual-link: 7.92 Gbps). |
| **DVI-I** | Her İkisi (Hibrit) | Hayır | Entegre (Integrated) yapıdadır — hem analog hem dijital sinyal taşır. En esnek DVI türüdür. |
| **HDMI** | Dijital | Evet | Tek kablo üzerinden ses + görüntü taşır. TV ve monitörler için tüketici standardıdır. HDR, ARC, CEC destekler. Sürümler: 1.4 = 4K@30Hz, 2.0 = 4K@60Hz, 2.1 = 8K. |
| **DisplayPort** | Dijital | Evet | PC ve profesyonel standarttır. **MST** (tek porttan birden fazla monitörü zincirleme bağlama) ve Adaptive Sync (G-Sync/FreeSync) destekler. **Mini DisplayPort** = aynı sinyal, daha küçük konektör (eski MacBook'larda ve Thunderbolt 1/2'de kullanılır). |

> **Sınav İpucu:** **DVI-I** hem analog hem dijital taşır — VGA'ya (analog) veya DVI-D'ye (dijital) bağlanabilir. **DVI-D** ise yalnızca dijitaldir — aktif dönüştürücü olmadan VGA'ya bağlanamaz. VGA'dan DVI-D'ye geçişte pasif adaptör değil, **aktif dönüştürücü** gerekir.

## Depolama Arayüz Kabloları (Storage Interface Cables)

- **SATA Veri (7-pin):** L şeklindedir. HDD/SSD'yi anakartın SATA portuna bağlar. Maksimum **6 Gbps** (SATA III). Maksimum kablo uzunluğu **1 metre**.
- **SATA Güç (15-pin):** Güç kaynağından (PSU) sürücüye gider. Veri kablosundan daha geniştir. **3.3V, 5V ve 12V** güç sağlar.
- **eSATA:** Harici (External) SATA. Harici sürücüler içindir. Dahili SATA ile aynı hızdadır (6 Gbps). **Güç taşımaz** — harici sürücünün ayrı bir güç kaynağına ihtiyacı vardır.
- **M.2:** Doğrudan anakart üzerinde bulunan küçük form faktörlü yuvadır. Hem SATA (daha yavaş) hem de NVMe/PCIe (hızlı) destekler. Anahtar (Key) türleri: **M key** (NVMe), **B key** (SATA/NVMe), **B+M key** (her ikisi). Anakart özelliklerini kontrol edin — her M.2 yuvası NVMe desteklemez.
- **Molex (4-pin):** IDE sürücüler, fanlar ve eski cihazlar için kullanılan eski tip güç konektörüdür. Renkler: **Kırmızı = 5V, Sarı = 12V, Siyah = Toprak (Ground)**. Yerini SATA güç kablosuna bırakmaktadır.
- **IDE/PATA:** Eski nesil 40/80-pin şerit kablodur. SATA öncesinde kullanılırdı. Kablo başına iki sürücü destekler (Master/Slave). Modern sistemlerde tamamen kullanımdan kalkmıştır.

## Adaptör Kablolar (Aktif vs Pasif)

- **Aktif Adaptör (Active Adapter):** Sinyal biçimini dönüştüren elektronik devre içerir (ör. dijitalden analoğa). Sinyal türü değiştiğinde zorunludur. Örnek: DisplayPort → VGA, HDMI → VGA.
- **Pasif Adaptör (Passive Adapter):** Yalnızca konektör şeklini dönüştürür — sinyal dönüşümü yapmaz. Sinyal türleri birbiriyle uyumlu olmalıdır. Örnek: Mini HDMI → HDMI, Mini DisplayPort → DisplayPort.

> **Sınav İpucu:** Aktif vs Pasif farkı sınavda çok sık çıkar. Dijitalden analoğa dönüştürüyorsanız (HDMI→VGA, DP→VGA) mutlaka **aktif adaptör** kullanmalısınız. Pasif adaptörler yalnızca uyumlu sinyal türleri arasında (dijitalden dijitale) çalışır.
