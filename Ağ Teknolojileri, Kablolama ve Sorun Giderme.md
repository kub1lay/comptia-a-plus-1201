# Ağ Teknolojileri, Kablolama ve Sorun Giderme

## 1. Ağ Kablolama ve Araçlar

### Bükümlü Çift (Twisted Pair) Bakır Kablo Kategorileri

| Kategori | Maks. Hız | Maks. Mesafe | Standart | Notlar |
| :--- | :--- | :--- | :--- | :--- |
| **Cat 5** | 100 Mbps | 100 m | 100BASE-TX | Kullanımdan kalktı. Kurulum yapmayın. |
| **Cat 5e** | 1 Gbps | 100 m | 1000BASE-T | Mevcut kurulumlarda en yaygın olanı. Yeni kurulumlar için asgari kabul edilebilir seviye. |
| **Cat 6** | 1 Gbps / 10 Gbps | 100 m (1G) / 55 m (10G) | 10GBASE-T | Yeni kurulumlarda yaygın. 10G hızı 55 m ile sınırlıdır. |
| **Cat 6a** | 10 Gbps | 100 m | 10GBASE-T | Geliştirilmiş Cat 6. 100 metrede tam 10G sağlar. Daha kalın ve sert kablo. |
| **Cat 7** | 10 Gbps | 100 m | 10GBASE-T | Her çift ayrı korumalı + genel dış koruma. Veri merkezi kullanımı. |
| **Cat 8** | 25–40 Gbps | 30 m | 25/40GBASE-T | Yalnızca veri merkezi. ToR switch'ler ve sunucular arası kısa bağlantılar. |

**Kablo Koruma (Shielding) Türleri:**

* **UTP (Unshielded Twisted Pair):** En yaygın türdür. Koruma yoktur; elektromanyetik parazite (EMI) açıktır. Ofislerde kullanılır.
* **STP (Shielded Twisted Pair):** Genel folyo veya örgü korumaya sahiptir. Parazit kaynaklarının (motorlar, floresan lambalar) yakınında kullanılır.
* **F/UTP:** Dışta genel folyo koruma vardır, iç tel çiftleri korumasızdır.
* **S/FTP:** Dışta örgü koruma + her tel çiftinde ayrı folyo koruma. Maksimum koruma sağlar. Cat 7 ve Cat 8'de kullanılır.

### RJ-45 Kablolama Standartları

**T568A (Pin Sırası):**
1. Yeşil/Beyaz — 2. Yeşil — 3. Turuncu/Beyaz — 4. Mavi — 5. Mavi/Beyaz — 6. Turuncu — 7. Kahverengi/Beyaz — 8. Kahverengi

**T568B (Pin Sırası — ABD Standardı):**
1. Turuncu/Beyaz — 2. Turuncu — 3. Yeşil/Beyaz — 4. Mavi — 5. Mavi/Beyaz — 6. Yeşil — 7. Kahverengi/Beyaz — 8. Kahverengi

* **Düz Kablo (Straight-Through):** Her iki uçta aynı standart (T568B/T568B veya T568A/T568A). Farklı cihaz türlerini bağlar: PC → switch, switch → router.
* **Çapraz Kablo (Crossover):** Bir uçta T568A, diğer uçta T568B. Benzer cihazları doğrudan bağlar: PC → PC, switch → switch. Modern cihazlar **Auto-MDIX** kullandığı için çapraz kabloya artık pek ihtiyaç duyulmaz.
* **RJ-11:** 6-pin (6P2C veya 6P4C). Telefon hatları ve DSL modemler için kullanılır. RJ-45'ten küçüktür ve RJ-45 ile değiştirilemez.

> **Sınav İpucu:** T568B en yaygın standarttır. Pin sırasını mutlaka ezberleyin (**Turuncu/Beyaz, Turuncu, Yeşil/Beyaz, Mavi, Mavi/Beyaz, Yeşil, Kahverengi/Beyaz, Kahverengi**). Sınavda hangi rengin hangi pine denk geldiği sorulur.

### Kablo Araçları

* **Crimper (Pense):** RJ-45 (veya RJ-11) konektörünü kabloya çakar. Tek harekette keser, soyar ve sıkar. Kablo kalınlığına uygun konektör kullanılmalıdır.
* **Punchdown Tool:** İletkenleri patch panellerdeki ve keystone jaklardaki IDC (Insulation Displacement Connector) yuvalarına oturtur. **110-type** ve **Krone** yaygın bıçak tipleridir.
* **Cable Tester (Kablo Test Cihazı):** Tamamlanmış kabloda sürekliliği ve doğru pin eşlemesini doğrular. Bağlantı hatalarını, kopuklukları (open) ve kısa devreleri (short) yakalar. Temel modeller sürekliliğe, gelişmiş modeller sinyal kalitesine bakar.
* **Toner Probe (Ton Üreteci ve Prob):** İki parçalı araçtır: ton üreteci bir uca bağlanır, prob ise sinyali algılayarak duvar, kablo demeti ve tavan içindeki kabloyu takip eder. Etiketlenmemiş kabloları bulmak için kullanılır.
* **Loopback Plug (Geri Döngü Fişi):** TX (gönderim) ve RX (alım) pinlerini birbirine bağlar. Switch veya uzun kablo hattına ihtiyaç duymadan NIC/alıcı-verici portunun gönderip alabildiğini tek başına test eder.
* **Cable Stripper (Kablo Soyucu):** İç iletkenlere zarar vermeden dış kılıfı soyar. Doğru derinlik ayarı kritiktir.
* **Network TAP:** İzleme ve analiz için ağ trafiğini yakalar. **Pasif TAP** trafiği etkilemeden kopyalar; **Aktif TAP** çok hafif gecikme ekleyebilir. Paket yakalama ve IDS kurulumu için kullanılır.

### Fiber Optik Kablo ve Konektörler

| Özellik | Tek Modlu Fiber (SMF) | Çok Modlu Fiber (MMF) |
| :--- | :--- | :--- |
| **Çekirdek / Işık** | 9 µm çekirdek. Tek ışık yolu. Lazer kaynağı. | 50 veya 62.5 µm çekirdek. Birden fazla ışık yolu. LED/VCSEL. |
| **Mesafe** | Uzun mesafe (bazı standartlarda 40+ km). | Kısa mesafe (10G hızda OM4 ile ~550 m'ye kadar). |
| **Kılıf Rengi** | Sarı (Yellow) | Turuncu (OM1/OM2), Turkuaz/Aqua (OM3/OM4), Açık Yeşil/Lime (OM5) |
| **Kullanım Alanı** | Binalar arası, kampüs, WAN bağlantıları. | Bina içi, veri merkezi, kısa hatlar. |
| **Maliyet** | Daha pahalı alıcı-vericiler (transceivers). | Daha ucuz alıcı-vericiler. |

**Fiber Konektörler:**

* **LC (Lucent/Local Connector):** Küçük form faktörlü, RJ-45 tarzı mandallı. Modern veri merkezlerinde ve SFP/SFP+ modüllerde en yaygın olanıdır.
* **SC (Subscriber Connector):** Kare yapılı, it-çek mekanizmalı. Eski standarttır ama hâlâ yaygındır.
* **ST (Straight Tip):** Yuvarlak, süngü/çevirmeli kilitli (bayonet). Eski kurulumlarda ve bazı askeri/kamu ağlarında bulunur.
* **MT-RJ:** Tek bir küçük konektörde çift fiber (duplex) taşır. Daha az yaygındır.

### Koaksiyel Kablolar

* **Yapısı:** İç iletken → dielektrik yalıtkan → örgü koruma (EMI koruması ve topraklama) → dış kılıf.
* **F-Type Konektör:** Kablo TV (CATV) ve kablo modemler için vidalı konektör. Kablonun merkez iletkeni doğrudan pin görevi görür.
* **BNC Konektör:** Çevirmeli kilit (twist-lock). Eski 10BASE-2 Ethernet (Thinnet), CCTV ve test cihazlarında kullanılır.
* **RG-6 vs RG-59:** **RG-6**, daha kalın iletkenli ve daha iyi korumalı modern standarttır (kablo modem, uydu). **RG-59** daha incedir, mesafe uzadıkça sinyal kaybı artar (kısa CCTV hatları).

### Bakır Kablo Sorunları

* **Zayıflama (Attenuation):** Sinyal mesafe uzadıkça zayıflar (maksimum kablo uzunluğu sınırlarının nedeni budur). Sınır aşılırsa veri hataları ve kopmalar olur.
* **Sinyal Karışması (Crosstalk):** Bir tel çiftindeki sinyalin yan çifte karışmasıdır. **NEXT** (Yakın Uç — gönderen tarafta), **FEXT** (Uzak Uç — alan tarafta). Tellerin bükülmesi bu sorunu azaltır.
* **EMI (Elektromanyetik Parazit):** Motor, floresan lamba, mikrodalga gibi dış kaynaklardan gelir. STP kablo veya kablo kanalı (conduit) ile önlenir.
* **Açık Devre (Open):** Kopuk iletken — süreklilik yoktur. Sert bükülme, ezilme veya hatalı çakım (crimp) nedeniyle oluşur.
* **Kısa Devre (Short):** Temas etmemesi gereken iki iletkenin birbirine değmesidir (hatalı çakım veya fazla soyulmuş yalıtkan).
* **Empedans Uyuşmazlığı (Impedance Mismatch):** Kablo empedansının cihazla uyuşmamasıdır (genellikle koaksiyel kabloda). Sinyal yansımalarına ve veri hatalarına yol açar.

## 2. İnternet Bağlantı Türleri

* **DSL (Digital Subscriber Line):** Mevcut telefon hatlarını kullanır. **ADSL** asimetriktir (indirme yüklemeden hızlı), **VDSL** daha hızlıdır. Hız, sağlayıcının santraline (CO) olan mesafeyle sınırlıdır.
* **Kablo (Cable):** CATV koaksiyel altyapısını (F-type konektör, DOCSIS standardı) kullanır. DSL'den hızlıdır ancak bant genişliği komşularla paylaşılır (yoğun saatlerde yavaşlayabilir).
* **Fiber (FTTH/FTTP):** Eve/Binaya kadar fiber. En hızlı tüketici seçeneğidir; simetrik hızlar sunar. Binadaki **ONT** (Optical Network Terminal) fiberi Ethernet'e çevirir.
* **Sabit Kablosuz (Fixed Wireless):** Noktadan noktaya veya çok noktaya radyo bağlantısı. Görüş hattı (line of sight) gerektirir; kablo/fiber olmayan kırsal alanlarda kullanılır.
* **Hücresel (4G LTE / 5G):** 4G LTE: 10–50 Mbps; 5G Sub-6: 100–300 Mbps; 5G mmWave: 1+ Gbps (kısa menzil). Birincil veya yedek (failover) hat olarak kullanılır.
* **Uydu (Satellite):** Gökyüzünü gören her yerde çalışır. Yüksek gecikme (jeostasyoner uydularda 600ms+, Starlink LEO uydularında ~20–40ms). Hava koşullarından etkilenir.

## 3. IP Adresleme (IPv4 ve IPv6)

### IPv4 Adresleme

* **Biçim:** 32-bit adres; noktalı ondalık (dotted-decimal) gösterimde 0–255 arası dört oktet (örn. `192.168.1.100`).
* **Alt Ağ Maskesi (Subnet Mask):** Ağ ve host kısımlarını ayırır. `255.255.255.0` = `/24` (son oktet host); `255.255.0.0` = `/16` (son iki oktet host).
* **Özel (Private) Aralıklar:** `10.0.0.0/8` (Sınıf A), `172.16.0.0–172.31.255.255/12` (Sınıf B), `192.168.0.0/16` (Sınıf C). İnternette yönlendirilemezler; internete çıkmak için **NAT** gerektirirler.
* **Loopback:** `127.0.0.1`. Her zaman yerel makineyi gösterir; ağ donanımı olmadan TCP/IP yığınını test eder.
* **APIPA:** `169.254.x.x` (`169.254.0.0/16`). DHCP başarısız olduğunda otomatik atanır. Cihaz yalnızca aynı segmentteki diğer APIPA adreslerine ulaşabilir; DHCP arızası belirtisidir.
* **Broadcast:** Bir alt ağdaki son adrestir (örn. `/24` ağda `192.168.1.255`). Alt ağdaki tüm cihazlara gider; router'lar broadcast trafiğini iletmez.
* **Varsayılan Ağ Geçidi (Default Gateway):** Router'ın yerel alt ağdaki IP adresidir. Yerel ağ dışına giden trafik buraya gönderilir. Yanlış veya eksikse yerel ağ (LAN) çalışır ama **internet çalışmaz**.

> **Sınav İçin Sınıflı (Classful) Adresleme:** Sınıf A = `1–126.x.x.x` (`/8`), Sınıf B = `128–191.x.x.x` (`/16`), Sınıf C = `192–223.x.x.x` (`/24`), Sınıf D = `224–239` (multicast), Sınıf E = `240–255` (ayrılmış/deneysel). `127.x.x.x` loopback içindir.

### IPv6 Adresleme

* **Biçim:** 128-bit; iki nokta üst üste ile ayrılmış 4'lü hex basamaktan oluşan 8 grup (örn. `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).
* **Kısaltma Kuralları:** 1) Grupların başındaki sıfırları sil (`0042` → `42`). 2) Ardışık tamamen sıfır olan bir grubu `::` ile değiştir (adreste **yalnızca bir kez** kullanılabilir; örn. `2001:db8::1`).
* **Loopback:** `::1` (IPv4'teki `127.0.0.1` karşılığı).
* **Link-Local:** `FE80::/10`. Her IPv6 arayüzünde otomatik oluşturulur. Yalnızca yerel bağlantı içindir, yönlendirilmez (APIPA'nın aksine her zaman mevcuttur, hata göstergesi değildir).
* **Global Unicast:** `2000::/3`. İnternette yönlendirilebilen genel IPv6 adresleridir.
* **Broadcast Yoktur:** IPv6 broadcast yerine **multicast** kullanır (`FF02::1` tüm düğümler, `FF02::2` tüm router'lar).

## 4. Kablosuz Ağlar (Wi-Fi) ve SOHO Yapılandırması

### 802.11 Standartları Özeti

| Standart | Bant | Maks. Hız (Teorik) | Temel Özellik |
| :--- | :--- | :--- | :--- |
| **802.11a** | 5 GHz | 54 Mbps | İlk 5 GHz standardı |
| **802.11b** | 2.4 GHz | 11 Mbps | İlk yaygınlaşan standart |
| **802.11g** | 2.4 GHz | 54 Mbps | 802.11b ile geriye dönük uyumlu |
| **802.11n (Wi-Fi 4)** | 2.4 / 5 GHz | 600 Mbps | MIMO teknolojisini getirdi |
| **802.11ac (Wi-Fi 5)** | 5 GHz | 6.9 Gbps | MU-MIMO, beamforming |
| **802.11ax (Wi-Fi 6)** | 2.4 / 5 GHz | 9.6 Gbps | OFDMA, geliştirilmiş verimlilik |
| **802.11ax (Wi-Fi 6E)** | 2.4 / 5 / **6 GHz** | 9.6 Gbps | 6 GHz bandı — yoğun ortamlarda daha az parazit, daha kısa menzil |

### Kablosuz Kanallar ve Güvenlik Protokolleri

* **2.4 GHz Kanalları:** ABD'de 11 kanal; yalnızca **1, 6 ve 11** numaralı kanallar birbirleriyle çakışmaz (non-overlapping). Duvarlardan geçişi iyidir, menzili uzundur ancak parazite açıktır.
* **5 GHz Kanalları:** Çakışmayan çok daha fazla kanal; daha yüksek hız, daha kısa etkili menzil.
* **6 GHz (Wi-Fi 6E):** En fazla çakışmayan kanal; yüksek yoğunluklu ortamlarda kısa menzilde en iyi performansı verir.
* **WEP / WPA:** **Kullanımdan kalktı** (güvensiz, kolayca kırılır).
* **WPA2:** Asgari güncel standart (AES şifreleme; TKIP kullanılmamalıdır).
* **WPA3:** **Önerilen** güncel standart (SAE ile çevrimdışı sözlük saldırılarına dayanıklıdır).

### SOHO Ağ Donanımları ve Temel Ayarlar

| Cihaz | İşlev |
| :--- | :--- |
| **Modem** | İSS sinyalini (kablo, DSL, fiber) Ethernet'e dönüştürür. |
| **Router (Katman 3)** | Yerel ağ ile internet arasındaki trafiği IP'ye göre yönlendirir; NAT sağlar. |
| **Switch (Katman 2)** | Yerel ağdaki kablolu cihazları MAC adresine göre bağlar. **Unmanaged:** Tak-çalıştır. **Managed:** VLAN, QoS ve port yönetimi destekler. |
| **Wireless Access Point (WAP)** | Kablolu ağı kablosuz (Wi-Fi) olarak genişletir. |
| **Patch Panel** | Duvarlardan gelen kabloları düzenli biçimde sonlandırır; switch'lere kısa patch kablolarla bağlanır. |

* **SOHO Router Kritik Ayarları:** DHCP havuzu tanımlama, DNS yönlendirme, Default Gateway (`192.168.1.1`), NAT ve Port Forwarding, WPA3/WPA2 SSID güvenliği, **varsayılan yönetici parolasını değiştirme** ve **firmware'i güncelleme**.

## 5. Protokoller, Portlar ve Ağ Yapılandırması

### TCP vs UDP

| Özellik | TCP | UDP |
| :--- | :--- | :--- |
| **Bağlantı** | Bağlantı yönelimli (3-way handshake: `SYN → SYN-ACK → ACK`) | Bağlantısız (Gönder ve unut) |
| **Güvenilirlik** | Garantili teslimat. Kayıp paketleri yeniden iletir. | Garanti yok. Paketler sırasız gelebilir veya kaybolabilir. |
| **Hız** | Daha yavaş (onay/ACK ek yükü nedeniyle) | Daha hızlı (el sıkışma ve ACK yok) |
| **Sıralama** | Sıralı — doğru sırada yeniden birleştirilir | Sırasız — uygulama kendisi yönetmelidir |
| **Kullanım Alanları** | HTTP/S, FTP, SSH, SMTP — doğruluğun önemli olduğu durumlar | DNS, DHCP, VoIP, video akışı, oyun — hızın doğruluktan önemli olduğu senaryolar |

### İyi Bilinen Portlar (Well-Known Ports)

| Port | Protokol | Hizmet | Açıklama |
| :--- | :--- | :--- | :--- |
| **20/21** | TCP | FTP | Dosya Aktarım Protokolü |
| **22** | TCP | SSH / SFTP | Güvenli Kabuk / Güvenli Dosya Aktarımı |
| **23** | TCP | Telnet | Uzaktan erişim (şifresiz, güvensiz) |
| **25** | TCP | SMTP | Basit Posta Aktarım Protokolü |
| **53** | TCP/UDP | DNS | Alan Adı Sistemi |
| **67/68** | UDP | DHCP | Dinamik IP Atama (67 sunucu, 68 istemci) |
| **80** | TCP | HTTP | Web trafiği (şifresiz) |
| **110** | TCP | POP3 | E-posta indirme (sunucudan siler) |
| **123** | UDP | NTP | Ağ Zaman Protokolü |
| **137–139** | TCP/UDP | NetBIOS | Eski Windows dosya/ad paylaşımı |
| **143** | TCP | IMAP | E-posta senkronizasyonu (sunucuda tutar) |
| **161/162** | UDP | SNMP | Ağ Yönetimi (161 sorgu, 162 trap/uyarı) |
| **389** | TCP | LDAP | Dizin Hizmetleri |
| **443** | TCP | HTTPS | TLS üzerinden güvenli HTTP |
| **445** | TCP | SMB | Windows Dosya Paylaşımı |
| **514** | UDP | Syslog | Merkezi günlük (log) toplama |
| **587** | TCP | SMTP Alt | Kimlik doğrulamalı e-posta gönderimi |
| **993** | TCP | IMAPS | SSL/TLS üzerinden IMAP |
| **995** | TCP | POP3S | SSL/TLS üzerinden POP3 |
| **3389** | TCP | RDP | Uzak Masaüstü Protokolü |

> **Port Aralıkları:** `0–1023` = Well-Known (sistem servisleri), `1024–49151` = Registered (uygulamalar için IANA tarafından atanır), `49152–65535` = Dynamic/Ephemeral (istemcilerin giden bağlantıları için geçici portlar).

### Ağ Yapılandırma Kavramları

* **DHCP:** IP, alt ağ maskesi, varsayılan ağ geçidi ve DNS sunucusunu otomatik atar. **DORA** süreci: *Discover → Offer → Request → Acknowledge*. Kiralama (lease) temellidir; süre bitince IP havuza döner.
* **DNS ve Kayıt Türleri:** Alan adlarını IP adreslerine çözer (Hiyerarşi: Root → TLD → Yetkili sunucu).
  * `A`: IPv4 adresi | `AAAA`: IPv6 adresi | `CNAME`: Başka bir ada takma ad (alias) | `MX`: E-posta sunucusu | `PTR`: Ters sorgu (IP'den isme) | `SOA`: Yetki başlangıcı | `NS`: Ad sunucusu | `TXT`: Doğrulama metinleri (SPF, DKIM).
* **VLAN:** Sanal LAN. Yönetilen bir switch'i mantıksal olarak ayrı broadcast alanlarına böler. VLAN'lar arası trafik için Katman 3 yönlendirme (routing) gerekir. Güvenliği ve performansı artırır.
* **VPN:** İnternet üzerinden şifreli tünel kurar. Protokoller: OpenVPN, WireGuard, IPsec, L2TP/IPsec, SSL/TLS VPN.
* **NAT / PAT:** Özel IP adreslerini internet erişimi için genel IP adresine çevirir. **PAT (Port Address Translation / Overload NAT)**, bağlantıları port numaralarıyla takip ederek çok sayıda özel IP'nin tek bir genel IP'yi paylaşmasını sağlar.

## 6. Ağ Hizmetleri ve Güvenlik Cihazları

### Sunucu Türleri ve Portları

| Sunucu Türü | İşlev | Portlar |
| :--- | :--- | :--- |
| **Dosya / Yazıcı** | Ağda dosya ve yazıcı paylaşır | 445 (SMB), 139 (NetBIOS) |
| **Web** | Web sitelerini ve uygulamalarını barındırır | 80 (HTTP), 443 (HTTPS) |
| **Mail (Gönderim)** | Alan adları arasında e-posta gönderir | 25 (SMTP), 587 (submission) |
| **Mail (POP3)** | Postayı istemciye indirir (sunucudan kaldırır) | 110 (düz), 995 (TLS) |
| **Mail (IMAP)** | Postayı cihazlar arasında eşitler (sunucuda kalır) | 143 (düz), 993 (TLS) |
| **DNS** | Alan adlarını IP adreslerine çözer | 53 (TCP/UDP) |
| **DHCP** | IP yapılandırmasını otomatik atar | 67 (sunucu), 68 (istemci) UDP |
| **LDAP / AD** | Dizin hizmetleri, kimlik doğrulama | 389 (düz), 636 (TLS) |
| **Syslog** | Merkezi log toplama | 514 UDP |
| **NTP** | Saat senkronizasyonu | 123 UDP |
| **SNMP** | Ağ cihazı izleme | 161 (sorgular), 162 (trap'ler) UDP |

### Ağ Cihazları ve Özel Sistemler

* **Proxy Sunucusu:** HTTP/S isteklerini denetler, uygunsuz siteleri engeller, bant genişliğini azaltmak için içerik önbellekler, kullanıcı gezintisini loglar ve iç IP adreslerini internetten gizler.
* **UTM (Unified Threat Management):** Güvenlik duvarı, IDS/IPS, antivirüs, spam filtreleme, VPN ve içerik filtrelemeyi tek cihazda birleştirir (KOBİ ortamlarında yaygındır).
* **IDS (Saldırı Tespit Sistemi):** Trafiği izler ve şüpheli aktivitelerde uyarı verir. **Pasiftir** — tespit eder ama **engellemez**.
* **IPS (Saldırı Önleme Sistemi):** Hat üzerinde (inline) çalışır ve şüpheli trafiği **aktif olarak engeller**. Yanlış pozitifler (false positives) meşru trafiği kesebilir.
* **SCADA / ICS:** Endüstriyel ekipmanları (enerji santralleri, su arıtma, üretim) kontrol eder. Ağa bağlandığında kritik altyapı riski taşır; eski sistemler genellikle modern güvenlikten yoksundur.
* **IoT Cihazları:** Akıllı kameralar, termostatlar, hoparlörler, kilitler. Varsayılan güvenlikleri zayıftır. Ayrı bir **VLAN**'da izole edilmeli, varsayılan parolaları değiştirilmeli ve firmware'leri güncel tutulmalıdır.
* **Legacy / EOL Sistemler:** Kullanım ömrü dolmuş (End-of-Life) donanım/yazılımlar artık yama almaz. Ana ağdan izole edilmeli, asla internete açık bırakılmamalı ve geçiş planlanmalıdır.

## 7. Ağ Sorun Giderme

### Kablolu Bağlantı Sorunları

* Patch kablosunu her iki uçtan kontrol edin; önce sağlam olduğu bilinen bir kablo deneyin.
* NIC ve switch portundaki bağlantı ışıklarını (link lights) doğrulayın — sabit veya yanıp sönen yeşil olmalıdır.
* NIC'i tek başına test etmek için **loopback fişi**, kabloyu doğrulamak için **kablo test cihazı** kullanın.
* Hız ve duplex ayarlarını kontrol edin — auto/auto uyuşmazlığı düşük performansa yol açar.
* **Port flapping** (bağlantının sürekli kopup gelmesi) olup olmadığına bakın — arızalı kablo veya NIC belirtisidir.

### Kablosuz (Wi-Fi) Sorunları

* Wi-Fi'ın açık olduğundan emin olun (uçak modu kapalı olmalı).
* Sinyal gücünü kontrol edin — erişim noktasına (WAP) yaklaşın veya ek bir AP ekleyin.
* Kanal çakışması/parazit için **Wi-Fi analizörü** kullanarak en temiz kanalı bulun.
* **2.4 GHz** = daha uzun menzil, daha fazla parazit. **5 GHz** = daha kısa menzil, daha hızlı, daha az yoğunluk.
* Kimlik doğrulama başarısız olursa SSID ve güvenlik anahtarını kontrol edin; ağı unutup (Forget) yeniden bağlanın.

### VoIP Sorun Giderme

* **Gecikme (Latency):** Tek yönlü milisaniye gecikmesi. Kabul edilebilir ses kalitesi için **<150ms** olmalıdır.
* **Jitter:** Paket gecikmesindeki dalgalanma. **<30ms** olmalıdır; yüksek jitter kesik veya robotik sese neden olur.
* **Paket Kaybı (Packet Loss):** Kayıp paketler. %1'lik kayıp bile ses kalitesini belirgin şekilde bozar.
* **QoS (Quality of Service):** Ağ üzerinde VoIP trafiğine diğer daha az acil trafikten öncelik verir. Yönetilen switch'ler ve router'lar üzerinden yapılandırılır.
