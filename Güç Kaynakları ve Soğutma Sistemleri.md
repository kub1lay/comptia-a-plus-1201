# Güç Kaynakları ve Soğutma Sistemleri

## Güç Kaynakları (PSU — Power Supply Units)

Prizden gelen alternatif akımı (AC — 110V/220V), bilgisayar bileşenleri için düzenlenmiş düşük voltajlı doğru akıma (DC) dönüştürür. Çıkış voltajları: **3.3V** (mantık devreleri), **5V** (eski sürücüler, USB) ve **12V** (motorlar, CPU, GPU).

- **Watt Değeri (Wattage):** Toplam sürekli güç çıkışıdır. Zirve yük (peak load) + **%20–30 ek pay (headroom)** bırakacak şekilde seçilmelidir. Yetersiz güç kaynağı, yük altında rastgele çökmelere ve kararsızlığa neden olur.
- **80 PLUS Sertifikası:** Verimlilik derecesidir. **80 PLUS (%80)** → **Bronze (%82)** → **Silver (%85)** → **Gold (%87)** → **Platinum (%90)** → **Titanium (%94)**. Yüksek verimlilik = daha az ısı ve daha düşük elektrik maliyeti.
- **Modüler (Modular):** Tüm kablolar sökülebilir. En iyi hava akışı ve kablo yönetimini sağlar; en pahalı seçenektir.
- **Yarı Modüler (Semi-Modular):** Temel kablolar (24-pin, EPS) sabittir, diğerleri sökülebilir. Maliyet ve esneklik arasında iyi bir denge sunar.
- **Modüler Olmayan (Non-Modular):** Tüm kablolar kalıcı olarak bağlıdır. En ucuz seçenektir; düzenli kablo yönetimi yapılmazsa kasa içinde karmaşaya yol açar.
- **Yedekli Güç Kaynağı (Redundant PSU):** Tek bir sunucu veya iş istasyonunda iki PSU bulunur. Biri arızalanırsa diğeri anında devralır. Çalışırken değiştirilebilir (**hot-swappable**). Kurumsal/sunucu standardıdır.

### PSU Konektörleri

| **Konektör** | **Pin Sayısı** | **Amaç** | **Notlar** |
| --- | --- | --- | --- |
| **ATX Ana Güç (P1)** | 24-pin | Anakart ana güç bağlantısı | 20+4 tasarımı sayesinde eski 20-pin anakartlarla geriye dönük uyumludur. |
| **EPS / CPU** | 4 veya 8-pin | İşlemci (CPU) gücü | CPU soketinin yanındadır. Zorunludur — takılmazsa sistem POST yapmaz. |
| **PCIe Güç** | 6 veya 8-pin | Ekran kartı (GPU) gücü | 6-pin = **75W**, 8-pin = **150W**. Üst düzey GPU'lar bir veya iki adet gerektirir. |
| **SATA Güç** | 15-pin | SATA sürücüler | 3.3V, 5V ve 12V sağlar. Tek bir kablo üzerinde zincirleme (daisy-chain) bağlanır. |
| **Molex** | 4-pin | Eski sürücüler, fanlar, adaptörler | Kırmızı = 5V, Sarı = 12V, Siyah = Toprak. Kullanımdan kalkmaktadır. |
| **Mini-Molex / Berg** | 4-pin | Disket (Floppy) sürücüler | Eski nesildir. Günümüzde tamamen kullanımdan kalkmıştır. |

## Soğutma Sistemleri (Cooling Systems)

- **Soğutucu Blok (Heat Sink):** CPU üzerine monte edilen bakır veya alüminyum kanatlı bloktur. Isıyı iletim (conduction) yoluyla işlemciden çeker, taşınım (convection) yoluyla havaya dağıtır. Bakır ısıyı daha iyi iletir; alüminyum ise daha hafif ve ucuzdur.
- **Termal Macun (Thermal Paste / TIM):** Termal Arayüz Malzemesi. CPU yüzeyi ile soğutucu tabanı arasındaki mikroskobik hava boşluklarını doldurur. Isı transferi için kritiktir — eksik veya kurumuş macun aşırı ısınmaya yol açar. Merkeze bezelye tanesi büyüklüğünde uygulanır (baskı altında yayılır).
- **CPU Fanı (Aktif Hava Soğutma):** Soğutucu blok üzerine takılan fandır. Anakart tarafından sıcaklığa bağlı olarak **PWM** (Pulse Width Modulation) ile kontrol edilir. **4-pin PWM fan** = değişken hız. **3-pin fan** = sabit hız veya voltaj kontrollü.
- **Kasa Fanları (Case Fans):** Ön/alt fanlar (**Intake**) serin havayı içeri çeker; arka/üst fanlar (**Exhaust**) sıcak havayı dışarı atar. Dengeli hava akışı = en ideal soğutma. Girişten fazla egzoz = **negatif basınç** (aralıklardan toz çeker). Egzozdan fazla giriş = **pozitif basınç** (toz filtrelerinden süzülür).
- **Sıvı Soğutma (AIO — All-in-One):** Hazır kapalı devre sıvı soğutmadır. CPU üzerinde su bloğu, pompa, hortumlar ve kasaya monte edilen radyatörden oluşur. Yüksek TDP'li işlemcilerde hava soğutmaya göre daha sessiz ve etkilidir. Radyatör boyutları: **120mm, 240mm, 360mm** (büyük = daha fazla soğutma kapasitesi).
- **Özel Sıvı Soğutma (Custom Loop):** Ayrı rezervuar, pompa, bloklar, borular ve radyatörle kurulan kendin-yap sıvı soğutmadır. Maksimum soğutma performansı sunar; kurulumu ve bakımı karmaşıktır ve sızıntı riski taşır.
- **Pasif Soğutma (Passive Cooling):** Fan yoktur — tamamen soğutucu bloğun yüzey alanına ve doğal hava akımına dayanır. Tamamen sessizdir. Düşük güç/düşük TDP'li sistemlerle sınırlıdır (NUC'lar, gömülü sistemler, bazı NAS cihazları).

> **Kritik Uyarı:** Termal macun ve soğutucu takılı olmadan bir bilgisayarı — çok kısa süreliğine bile — asla çalıştırmayın. Soğutmasız bir işlemci, tam yükte açılış sırasında birkaç saniye içinde kalıcı hasar görebilir.
