# Mobil Cihazlar (Mobile Devices)

## Mobil Cihaz Türleri (Mobile Device Types)

| Cihaz Türü | Temel Özellikler |
| :--- | :--- |
| **Dizüstü Bilgisayar (Laptop)** | Tam işletim sistemi, katlanır (clamshell) tasarım, değiştirilebilir bileşenler |
| **Tablet** | Dokunmatik odaklı arayüz, genellikle ARM tabanlı, sınırlı onarılabilirlik |
| **Akıllı Telefon (Smartphone)** | Hücresel bağlantı, GPS, NFC, biyometrik sensörler |
| **E-Kitap Okuyucu (E-reader)** | E-ink (elektronik mürekkep) ekran, uzun pil ömrü, sınırlı işlevsellik |
| **Giyilebilir Teknoloji (Akıllı Saat)** | Akıllı telefonla eşleşir, sağlık sensörleri içerir, tek başına sınırlı yeteneğe sahiptir |
| **AR/VR Başlıkları** | Uzamsal bilişim (spatial computing) — kurumsal destekte büyüyen bir alan |

## Dizüstü Bilgisayar Bileşenleri (Laptop Components)

* **RAM (SO-DIMM):** Dizüstü bilgisayarlar SO-DIMM kullanır (masaüstü DIMM'in yarı uzunluğundadır; DDR4 260-pin, DDR5 262-pin). Bazı ultrabook'larda RAM anakarta lehimlidir — yükseltilemez.
* **Depolama (Storage):** M.2 NVMe SSD (en hızlı), M.2 SATA SSD veya 2.5" SATA SSD. Ultrabook'larda genellikle lehimli NVMe bulunur — yükseltme önemliyse satın almadan önce teknik özellikleri kontrol edin.
* **Batarya (Battery):** Şarj edilebilir lityum-iyon veya lityum-polimer. Dahili (ultrabook'lar) veya çıkarılabilir (eski dizüstü bilgisayarlar). Kapasite **mAh** veya **Wh** cinsinden ölçülür. Şişmiş batarya = kullanımı derhal durdurun (yangın/patlama riski).
* **Ekran (Display):** LCD (TN/IPS) veya OLED panel. Anakarta **eDP (embedded DisplayPort)** şerit kablosu ile bağlanır (eski standart: **LVDS**). Arka aydınlatma: LED veya eski nesil CCFL. CCFL arka aydınlatmalar için **invertör (inverter)** gereklidir (eski nesil).
* **Kablosuz Ağ Kartı (Wireless NIC):** M.2 Key E veya mini PCIe kart. Genellikle aynı kart üzerinde hem Wi-Fi hem de Bluetooth destekler. Anten kabloları ekran kapağının içinden geçer.
* **Dokunmatik Yüzey (Touchpad):** Dahili işaretleme aygıtı. Dahili USB veya PS/2 üzerinden bağlanır. Bazılarında ayrı sol/sağ tuşlar vardır; bazılarında ise tüm yüzey tuş olarak çalışır (**clickpad**).
* **Web Kamerası / Mikrofon:** Ekran çerçevesine (bezel) gömülüdür. Dahili USB üzerinden bağlanır. Gizlilik odaklı tasarımlarda fiziksel kapak (shutter) ile kapatılabilir.
* **Biyometri (Biometrics):** Parmak izi okuyucu (touchpad veya güç tuşu üzerinde) ya da IR kamera (Windows Hello yüz tanıma). **Windows Hello** = PIN, parmak izi, yüz tanıma veya güvenlik anahtarı.
* **NFC:** Yakın Alan İletişimi (Near Field Communication). ~4 cm menzil. Temassız ödemeler, çevre birimi eşleştirme ve dokundur-bağlan (tap-to-connect) için kullanılır.
* **Sayısallaştırıcı (Digitizer):** Ekran üzerindeki dokunmatik katmandır. **Kapasitif** (parmak dokunuşu) veya **aktif kalem** (basınca duyarlı stylus destekleyen digitizer). İkisi bir arada (convertible) dizüstü bilgisayarlarda ve tabletlerde kullanılır.

## Mobil Cihaz Bağlantıları (Mobile Device Connectivity)

* **Wi-Fi (802.11):** Kablosuz LAN. `802.11a/b/g` = eski nesil. `802.11n` (Wi-Fi 4) = 600 Mbps, 2.4/5 GHz. `802.11ac` (Wi-Fi 5) = 3.5–6.9 Gbps (akış sayısına bağlı), 5 GHz. `802.11ax` (Wi-Fi 6/6E) = 9.6 Gbps, 2.4/5/6 GHz.
* **Bluetooth:** Kısa menzil (~10 m). Çevre birimleri (kulaklık, klavye, fare), dosya aktarımı ve araç sesi için kullanılır. **Eşleştirme (Pairing):** Cihazlar ilk bağlantıda güvenlik anahtarı değişimi yapar. **BT 5.0+** = 40 m menzil ve daha hızlı aktarım.
* **Hücresel (Cellular):** SIM veya **eSIM** (anakarta gömülü, yazılımla etkinleştirilen SIM) gerektirir. **4G LTE** = 10–150 Mbps. **5G Sub-6** = 100–300 Mbps. **5G mmWave** = 1+ Gbps (yalnızca yoğun kentsel alanlar). **Hotspot / Tethering**, hücresel veriyi Wi-Fi, USB veya Bluetooth üzerinden paylaşır.
* **GPS:** Küresel Konumlandırma Sistemi. **Pasiftir** — uydulardan sinyal alır, sinyal göndermez. Navigasyon ve konum servisleri için kullanılır. **Yardımlı GPS (A-GPS)**, konumu daha hızlı sabitlemek (fix) için hücresel ağ veya Wi-Fi verisini kullanır.
* **NFC:** ~4 cm menzil. Temassız ödemeler (Apple Pay, Google Pay), kartlı geçiş ve hızlı cihaz eşleştirme (NFC ile başlatılan Bluetooth bağlantısı).
* **Uçak Modu (Airplane Mode):** TÜM kablosuz radyoları devre dışı bırakır (hücresel, Wi-Fi, Bluetooth, NFC). Çoğu cihazda uçak modundayken Wi-Fi ve Bluetooth tek tek yeniden açılabilir.
* **IR (Kızılötesi):** Görüş hattı (line-of-sight) gerektirir. Kısa menzillidir. Bazı telefonlarda TV kumandası yerine kullanılır. Modern cihazlarda yaygın değildir.

## Mobil Cihaz Yönetimi (MDM) ve Aksesuarlar

### Temel MDM İşlevleri (Domain 1.3)

| İşlev / Politika | Açıklama |
| :--- | :--- |
| **Uzaktan Silme (Remote Wipe)** | Kaybolan veya çalınan cihazdaki tüm verileri uzaktan siler. |
| **Parola ve Şifreleme Zorunluluğu** | PIN/biyometrik kilit ve tam disk şifrelemeyi zorunlu kılar. |
| **Uygulama Yönetimi (MAM)** | Kurumsal cihazlara hangi uygulamaların yüklenebileceğini kontrol eder. |
| **Profil Dağıtımı** | Wi-Fi, VPN ve e-posta yapılandırmalarını cihazlara otomatik gönderir. |
| **Coğrafi Sınırlama (Geofencing)** | Cihazın konumuna göre erişim veya kısıtlama kurallarını tetikler. |
| **BYOD vs COPE** | **BYOD:** Kişisel cihazda iş erişimi (container/MAM). **COPE:** Şirket mülkiyetinde, kişisel kullanıma da izin verilen cihaz. |

### Bağlantı İstasyonları (Docking Stations) ve Portlar

* **Docking Station / Port Replicator:** Tek bir USB-C veya Thunderbolt kablosu üzerinden monitör, Ethernet (RJ-45), USB ve ses çıkışlarını çoğaltır.
* **Yaygın Mobil Portlar:** USB-A, USB-C, Thunderbolt 3/4 (40 Gbps, daisy-chaining), HDMI, Mini DisplayPort, SD/microSD okuyucu, 3.5mm ses jakı.

## Mobil Sorun Giderme (Mobile Troubleshooting)

* **Şişmiş Batarya (Swollen Battery):** Kullanımı derhal durdurun. Lityum şişmesi kimyasal bozulmayı gösterir. Yangın ve patlama riski vardır. Kesinlikle delmeyin veya şarj etmeyin. Yetkili bir geri dönüşüm veya onarım merkezine götürün.
* **Aşırı Isınma (Overheating):** Arka planda CPU tüketen uygulamaları kontrol edin. Şarj ederken kılıfı çıkarın (kılıf ısı dağılımını engeller). Doğrudan güneş ışığı altında şarj etmekten kaçının. **Throttling:** Cihazın ısıyı düşürmek için kendi hızını kasıtlı olarak yavaşlatmasıdır.
* **Ekran Sorunları (Screen Issues):** **Soluk ekran** = arızalı arka aydınlatma veya düşük parlaklık ayarı. **Hayalet dokunuş (Ghost touch)** = digitizer kalibrasyon hatası veya hasarı. **Ölü piksel** = kalıcı ekran kusuru. **Titreme (Flickering)** = gevşek ekran kablosu veya arızalanan ekran.
* **Düşük Pil Ömrü (Poor Battery Life):** Ekran parlaklığını (en büyük tüketici), arka plan uygulama yenilemeyi, konum servislerini ve push e-postaları kontrol edin. Pil sağlığı şarj döngüleriyle azalır — **%80 sağlığın altında** batarya değişimi düşünülmelidir.
* **Bağlantı Sorunları (Connectivity Issues):** Tüm radyoları sıfırlamak için uçak modunu açıp kapatın. Wi-Fi ağını unutup tekrar bağlanın. Hücresel sinyal gücünü kontrol edin. Sorun devam ederse ağ ayarlarını sıfırlayın (kayıtlı Wi-Fi parolalarını siler).
* **Zararlı Yazılım Belirtileri (Malware Indicators):** Beklenmedik veri kullanımı, aşırı pil tüketimi, izinsiz kamera/mikrofon erişimi, beklenmedik açılır pencereler, yeni bilinmeyen uygulamalar ve yavaş performans. Son çare olarak fabrika ayarlarına sıfırlayın (factory reset).
* **Hatalı Şarj (Improper Charging):** Doğru watt değerinde şarj cihazı kullanın — çok düşük watt yavaş şarj eder, çok yüksek veya uyumsuz şarj cihazı bataryaya zarar verebilir. Şarj sırasında hafif ısınma normaldir ancak aşırı sıcaklık arıza belirtisidir. Kabloyu ve portu hasar veya kir açısından kontrol edin.

## Dizüstü Bilgisayar Söküm En İyi Uygulamaları

* **Her adımı belgeleyin:** Söküm öncesinde ve sırasında fotoğraf çekin.
* **Doğru aletleri kullanın:** Plastik açma aparatı (spudger/pry tool), yıldız (Phillips) ve Torx tornavidalar, cımbız.
* **Vidaları düzenli tutun:** Manyetik bir mat kullanın veya vidaları etiketlenmiş bir kağıda bantlayın.
* **Batarya bağlantısını kesin:** Herhangi bir dahili bileşen üzerinde çalışmadan önce mutlaka bataryayı ayırın.
* **ESD bilekliği kullanın:** Dizüstü bilgisayarlar kompakt tasarımları nedeniyle masaüstü bilgisayarlardan daha ESD'ye (elektrostatik deşarj) karşı daha hassastır.
* **Referans kılavuzlara bakın:** Modele özel söküm adımları için üretici dokümantasyonunu veya iFixit rehberlerini inceleyin.
* **Şerit kablolara ve ZIF konektörlere özen gösterin:** Kabloyu çekmeden önce mutlaka kilit mandalını (locking tab) yukarı kaldırın.
