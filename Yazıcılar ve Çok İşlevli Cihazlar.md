# Yazıcılar ve Çok İşlevli Cihazlar

## Yazıcı Türleri (Printer Types)

| Tür | Teknoloji | Hız | Kalite | Temel Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- |
| **Lazer (Laser)** | Isıyla kağıda sabitlenen toner (kuru toz) | Hızlı | Yüksek | Ofis belgeleri. Yüksek baskı hacmi. Sayfa başı düşük maliyet. |
| **Mürekkep Püskürtmeli (Inkjet)** | Püskürtme uçlarından (nozzle) sıvı mürekkep püskürtür | Orta | Mükemmel renk | Fotoğraf baskısı, ev kullanımı, düşük hacimli renkli baskı. |
| **Termal (Thermal)** | Termokromik kağıda ısı uygular | Hızlı | Düşük çözünürlük | Fişler, etiketler, kargo barkodları. Mürekkep/toner gerekmez. |
| **Vuruşlu / Nokta Vuruşlu (Impact / Dot Matrix)** | İğneler mürekkepli şeride vurarak kağıda basar | Yavaş | Düşük | Çok nüshalı karbon formlar. Gürültülüdür. Zorlu/gürültülü ortamlar. |
| **3D Yazıcı** | FDM (filament) veya SLA (reçine) | Yavaş | 3B nesneler | Prototipleme, özel parçalar, modeller. |

## Çok İşlevli Cihazlar (MFD / All-in-One — Domain 3.7)

* **İşlevler:** Tek bir kurumsal cihazda yazıcı, tarayıcı (Flatbed düz yataklı veya ADF otomatik beslemeli), fotokopi ve faks özelliklerini birleştirir.
* **Güvenli Yazdırma (Secure Print / Badging):** Belgeler kuyrukta bekletilir ve kullanıcı cihazın başında **kimlik kartını (badge)** okutana veya **PIN** girene kadar basılmaz (gizli belgelerin yazıcı tepsisinde kalmasını önler).
* **Ağ Tarama Hedefleri:** Taranan belgeler doğrudan ağ paylaşımına (**SMB**), **FTP** sunucusuna, **E-posta** adresine veya buluta gönderilebilir.
* **Baskı Dilleri (PDL):** **PCL** (HP standardı, hızlı ofis baskısı) ve **PostScript** (grafik/tasarım odaklı, sayfa düzeni hassasiyeti).

## Lazer Baskı Süreci — 7 Adım

1. **İşleme (Processing):** Yazdırma işi yazıcıya gönderilir. Veri, **RIP (Raster Image Processor)** tarafından raster (piksel) görüntüsüne dönüştürülür.
2. **Yükleme (Charging):** Birincil korona teli (primary corona wire) veya şarj silindiri, tüm tambur (drum) yüzeyine eşit ve yüksek voltajlı **negatif yük** uygular.
3. **Pozlama / Yazma (Exposing / Writing):** Lazer ışını, tonerin yapışması gereken yerlerdeki negatif yükü seçici olarak azaltır/kaldırır ve tambur üzerinde gizli bir görüntü (**latent image**) oluşturur.
4. **Geliştirme (Developing):** Negatif yüklü toner parçacıkları, tamburun daha az negatif olan (lazerin vurduğu) bölgelerine çekilir. Toner gizli görüntüye yapışır.
5. **Aktarma (Transferring):** Aktarım korona teli veya silindiri kağıda **pozitif yük** uygular; böylece negatif yüklü toneri tamburdan çekip kağıdın üzerine alır.
6. **Sabitleme (Fusing):** Fuser ünitesi (ısıtıcı silindir + basınç silindiri), yaklaşık 200°C (400°F) ısı ve basınç kullanarak toneri eritip kağıt liflerinin içine işler. Toneri kalıcı olarak sabitler.
7. **Temizleme (Cleaning):** Temizleme bıçağı (cleaning blade) tamburda kalan fazla toneri sıyırır. Silme lambası (erase lamp) veya şarj silindiri kalan elektrik yükünü boşaltarak tamburu bir sonraki sayfaya hazırlar.

> **Sınav İpucu:** 7 adımın sırası: **Processing → Charging → Exposing → Developing → Transferring → Fusing → Cleaning**. Ezberleme ipucu: **PCEDT FC** (*"Pretty Cool Elephants Don't Typically Fight Cats"*). Core 1 sınavında en çok test edilen konulardan biridir.

## Yazıcı Sorun Giderme (Printer Troubleshooting)

| Belirti | Olası Neden | Çözüm |
| :--- | :--- | :--- |
| **Boş sayfalar** | Boş toner/mürekkep, baskı kafası sorunu, yeni tonerdeki koruyucu şeridin çıkarılmaması | Sarf malzemesini değiştirin, toneri sallayın, koruyucu bandı çıkarın. |
| **Dikey çizgiler veya şeritler** | Kirli veya çizik tambur (drum), azalmış toner, kirli korona teli | Tamburu/korona telini temizleyin, toneri veya tamburu değiştirin. |
| **Lekeli / dağılan çıktı (Lazer)** | Fuser'ın yeterli sıcaklığa ulaşmaması, aşınmış fuser | Fuser ünitesini değiştirin. |
| **Lekeli çıktı (Inkjet)** | Tıkanmış baskı kafası, yanlış kağıt türü | Baskı kafası temizleme aracını çalıştırın, doğru kağıt kullanın. |
| **Hayalet görüntüler (silik tekrar)** | Tamburun tam temizlenmemesi, fuser sorunu | Tambur (drum) ünitesini veya fuser'ı değiştirin. |
| **Kağıt sıkışması (Paper jams)** | Aşınmış kağıt alma silindirleri (pickup rollers), yanlış kağıt, kağıdın düzgün yüklenmemesi, kağıt yolunda kalıntı | Silindirleri temizleyin/değiştirin, doğru kağıt kullanın, kalıntıları temizleyin. |
| **Kırışmış sayfalar** | Aşınmış çıkış silindirleri, nemli kağıt | Çıkış silindirlerini değiştirin, uygun saklanmış taze kağıt kullanın. |
| **Bozuk / anlamsız çıktı (Garbled)** | Yanlış veya bozuk sürücü, PDL uyuşmazlığı (PostScript vs PCL) | Doğru sürücüyü yeniden yükleyin, PDL ayarlarını doğrulayın. |
| **Renk kayması (Color misregistration)** | Renk katmanlarının hizasız olması | Kalibrasyon (calibration) yardımcı programını çalıştırın. |
| **Sürtünme / gıcırtı sesi** | Aşınmış dişliler, kağıt yolunda yabancı cisim | Kağıt yolunu temizleyin, aşınmışsa dişli grubunu değiştirin. |

## Türüne Göre Yazıcı Bakımı

* **Lazer — Toner:** Çıktı soluklaştığında değiştirin. Değiştirmeden önce birkaç sayfa daha almak için kartuşu nazikçe sallayarak toneri dağıtabilirsiniz. Yeni kartuşlardaki koruyucu film şeridini mutlaka çıkarın.
* **Lazer — Bakım Kiti (Maintenance Kit):** Fuser, aktarım silindiri ve kağıt alma silindirlerini içerir. Üreticinin belirttiği sayfa sayısında (genellikle 200.000–300.000 sayfa) değiştirin. Değişim sonrası sayfa sayacını sıfırlayın.
* **Lazer — Tambur (Drum):** Bazı tasarımlarda tonerden ayrıdır. Yeni tonere rağmen baskı kalitesi bozuksa değiştirin. **Işıktan koruyun** — ışığa duyarlıdır (photosensitive).
* **Inkjet — Kartuşlar:** Mürekkep azaldığında değiştirin. OEM veya uyumlu kartuş kullanın. Bazı yazıcılar siyah-beyaz baskı için bile tüm renkli kartuşların dolu olmasını şart koşar.
* **Inkjet — Baskı Kafası (Print Head):** Yazıcı yazılımından temizleme döngüsü çalıştırın. Birden fazla temizlik gerekebilir; ancak aşırı temizlik mürekkebi israf eder. Tıkanıklık varsa mürekkebin çözülüp kafanın açılması için bir gece beklemek bazen sorunu çözebilir.
* **Termal — Isıtma Elemanı:** İzopropil alkol ve pamuklu çubukla temizleyin. Kağıt rulolarını değiştirin — termal kağıdın raf ömrü sınırlıdır ve ısıya/ışığa duyarlıdır.
* **Impact (Vuruşlu) — Şerit:** Çıktı soluklaştığında mürekkep şeridini değiştirin. İğneler aşınmış veya kırılmışsa baskı kafasını değiştirin.

## Yazıcı Bağlantısı ve Paylaşımı

* **USB:** En yaygın yerel bağlantıdır. Doğrudan PC'den yazıcıya bağlanır.
* **Ethernet:** Ağ yazdırma. Yazıcı bir IP adresi alır; aynı LAN'daki tüm kullanıcılar yazdırabilir. Ofisler için tercih edilir.
* **Wi-Fi:** Kablosuz ağ yazdırma. Kullanıcılar için Ethernet ile aynı mantıktadır ancak kablosuzdur. **Wi-Fi Direct**, bir erişim noktası (WAP) olmadan doğrudan bağlantı sağlar.
* **Bluetooth:** Kısa menzillidir. Telefon/tabletten mobil yazdırma için kullanılır; menzil ve hızı sınırlıdır.
* **Bulut Yazdırma (Cloud Printing):** Google Cloud Print (kullanımdan kalktı), HP ePrint, AirPrint (Apple), Mopria (Android). İnternet üzerinden her yerden yazdırma imkanı sunar.
* **Yazıcı Paylaşımı (Printer Sharing):** Yazıcıyı bir Windows PC'ye bağlayıp paylaşıma açma. Diğer kullanıcılar `\\bilgisayaradi\yaziciadi` yoluyla bağlanır. Yazdırma işlerinin işlenebilmesi için **ana (host) PC'nin açık olması gerekir**.
