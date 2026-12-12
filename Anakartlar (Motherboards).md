# Anakartlar (Motherboards)

## Form Faktörleri (Boyut Standartları)

| Form Faktörü | Boyutlar | PCIe Yuvaları | Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **ATX** | 12" × 9.6" | 7'ye kadar | Standart masaüstü kule kasa (tower). En yüksek genişletilebilirlik. |
| **Micro-ATX (mATX)** | 9.6" × 9.6" | 4'e kadar | Bütçe dostu / kompakt sistemler. ATX kasalara da uyar. |
| **Mini-ITX** | 6.7" × 6.7" | 1 | Küçük form faktörlü (SFF), HTPC, NUC tarzı sistemler. |
| **E-ATX** | 12" × 13" | 8'e kadar | İş istasyonu / sunucu. E-ATX uyumlu kasa gerektirir. |

> **Sınav İpucu:** Küçük form faktörleri (mATX, Mini-ITX) daha büyük kasalara sığar; ancak büyük form faktörleri küçük kasalara **SIĞMAZ**. Bir Mini-ITX anakart ATX kasaya takılabilir; fakat bir ATX anakart Mini-ITX kasaya takılamaz.

## Temel Anakart Bileşenleri

* **CPU Soketi (CPU Socket):** Intel **LGA** (Land Grid Array — pinler soket üzerindedir) kullanır. AMD, AM4 için **PGA** (Pin Grid Array — pinler işlemci üzerindedir) kullanırken AM5 soketinde **LGA**'ya geçmiştir. Soket tipi işlemci uyumluluğunu belirler; farklı soket tipleri asla karıştırılmamalıdır.
* **ZIF Soket (Zero Insertion Force):** Sıfır Yerleştirme Kuvveti. Kaldıraç mekanizması sayesinde işlemci güç uygulamadan yuvaya oturur — pinlerin eğilmesini önler. Modern işlemci soketlerinin çoğu ZIF yapısındadır.
* **DIMM Yuvaları (DIMM Slots):** RAM modüllerini tutar. Çift kanal (dual-channel) çalışma için renk kodlu çiftler halinde tasarlanmıştır; çift kanal performansı için eşleşen modülleri aynı renkli yuvalara takın.
* **PCIe Yuvaları (PCIe Slots):** Ekran kartları için **x16**; capture kartları, NVMe adaptörleri ve NIC'ler için **x4/x8**; temel genişletme kartları için **x1** kullanılır. Daha küçük bir kart daha büyük bir yuvaya sığar (kartın kendi maksimum hızında çalışır).
* **M.2 Yuvası (M.2 Slot):** NVMe SSD'leri doğrudan PCIe veri yoluna bağlar; SATA'dan çok daha hızlıdır. Bazı yuvalar yalnızca SATA modunda M.2 destekler — NVMe sürücü almadan önce anakart özelliklerini kontrol edin.
* **SATA Portları:** L şeklindedir. Genellikle anakart başına 4–8 adet bulunur. HDD, SSD ve optik sürücüleri bağlar.
* **24-pin ATX (P1):** Güç kaynağından (PSU) gelen ana anakart güç konektörüdür. Tam olarak oturtulmalıdır — gevşek veya kısmi bağlantı sistemin açılmamasına (boot failure) neden olur.
* **4/8-pin EPS:** İşlemci (CPU) yardımcı güç bağlantısıdır. CPU soketinin yanında yer alır. Sistemin POST (açılış testi) aşamasını geçmesi için zorunludur — montaj sırasında sıkça unutulur.
* **Ön Panel Başlıkları (Front Panel Headers):** Güç tuşu, sıfırlama (reset) tuşu, HDD aktivite LED'i, güç LED'i, USB 2.0, USB 3.0 ve ön ses bağlantılarıdır. İnce 1 ve 2 pinli konektörlerdir; tam pin dizilimi için anakart kılavuzunu kontrol edin.
* **CMOS Pili:** **CR2032** lityum düğme pildir. Sistemde elektrik yokken BIOS/UEFI ayarlarını (tarih, saat, önyükleme sırası) korur. Pil bittiğinde sistem her kapanıp açıldığında tarih/saati sıfırlar; pili değiştirip ayarları yeniden girin.
* **Yonga Seti (Chipset):** CPU, RAM, depolama ve PCIe aygıtları arasındaki iletişimi yönetir. Eski sistemlerdeki **Kuzey Köprüsü (Northbridge)** işlevleri (bellek denetleyicisi, PCIe) artık işlemcinin içine entegredir. **Güney Köprüsü (Southbridge)** — güncel Intel platformlarında **PCH (Platform Controller Hub)** — USB, SATA, ses ve ağ gibi daha yavaş G/Ç (I/O) birimlerini yönetir.
* **Arka Panel Kapağı (I/O Shield):** Anakarttan önce kasaya takılan metal plakadır. Arka port boşluğunu kapatır. Anakartın port dizilimiyle birebir eşleşmelidir — anakart kutusundan çıkar.

## Genişletme Kartları (Expansion Cards)

* **GPU (Ekran Kartı):** Kendi VRAM'ine sahip özel grafik işlemcisidir. PCIe x16 yuvasını kullanır. Oyun, CAD ve video düzenleme için gereklidir. DisplayPort, HDMI, DVI çıkışlarına sahiptir. Üst düzey kartlar PSU'dan ek 6/8-pin PCIe güç bağlantısı ister.
* **Ses Kartı (Sound Card):** Özel ses işleme kartıdır. PCIe x1 kullanır. Dahili (onboard) sese göre ses kalitesini artırır ve özel DAC/ADC sunar.
* **Capture Kartı (Görüntü Yakalama Kartı):** Harici kaynaklardan (kameralar, oyun konsolları) video/ses girişi yakalar. Canlı yayın (streaming) ve kayıt için kullanılır. Dahili (PCIe) veya harici (USB) sürümleri vardır.
* **NIC (Ağ Arayüz Kartı):** Ağ bağlantısı ekler veya yükseltir. Bakır (RJ-45) veya fiber (SFP) olabilir. Yalnızca 1G dahili porta sahip bir sisteme 10G yeteneği kazandırabilir.
* **Yükseltici Kart (Riser Card):** Kartın farklı bir açıyla/yönde takılabilmesi için PCIe yuvasını uzatır. Küçük form faktörlü (SFF) kasalarda ve sunucularda yaygındır.

## Anakart Montaj Sırası

1. **Dokümantasyonu inceleyin:** Kasa ile form faktörü uyumluluğunu, CPU soketini ve RAM tipini doğrulayın.
2. **I/O Shield'ı kasaya takın:** Anakartı yerleştirmeden önce kasa arka boşluğuna oturtun.
3. **Yükseltme vidalarını (Standoffs) takın:** Form faktörüne uygun deliklere kasa yükseltme ayaklarını yerleştirin.
4. **CPU, soğutucu ve RAM'i önceden takın:** Anakartı kasaya koymadan önce düz bir yüzeyde çalışmak daha kolay olduğu için bu parçaları dışarıda monte edin.
5. **Anakartı hizalayın ve sabitleyin:** Yükseltme vidaları ve I/O Shield üzerine oturtun. Vidalarla sabitleyin — aşırı sıkmayın.
6. **Tüm güç kablolarını bağlayın:** 24-pin ATX, 4/8-pin CPU ve varsa GPU için PCIe güç bağlantıları.
7. **Veri kablolarını ve ön panel bağlantılarını yapın:** SATA kablolarını ve ön panel pinlerini takın; kablo düzenlemesini (cable management) tamamlayın.
