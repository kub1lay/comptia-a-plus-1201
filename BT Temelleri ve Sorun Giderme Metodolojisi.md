# BT Temelleri ve Sorun Giderme Metodolojisi

## Bir BT Uzmanının Rolü (The Role of an IT Specialist)

* Donanım, yazılım ve ağ sorunlarını teşhis etmek ve çözmek.

* Yeni sistemleri ve çevre birimlerini kurmak ve yapılandırmak.

* Mevcut sistemler ve son kullanıcılar için sürekli destek sağlamak.

* **Temel beceriler:** Problem çözme, iletişim, dokümantasyon ve teknik bilgi.

## CompTIA Sorun Giderme Metodolojisi — 7 Adım

1. **Sorunu Tanımlayın (Identify the problem):**
   Kullanıcıya sorular sorun. Donanım, yazılım veya ortamdaki son değişiklikleri belirleyin. Olay günlüklerini (event logs) inceleyin. Kapsamı belirleyin — sorun tek bir kullanıcıda mı yoksa birçok kullanıcıda mı yaşanıyor?

2. **Olası Neden Teorisi Oluşturun (Establish a theory of probable cause):**
   Olası nedenleri değerlendirin, basitten başlayın ("fişe takılı mı?"). Karmaşık varsayımlara geçmeden önce en bariz ihtimalleri sorgulayın.

3. **Teoriyi Test Edin (Test the theory):**
   Fiziksel inceleme yapın, sorunu yeniden oluşturun (reproduce), dokümantasyonu kontrol edin. Teori doğrulandıysa → bir sonraki adıma geçin. Doğrulanmadıysa → **yeni bir teori oluşturun veya üst seviyeye yönlendirin (escalate).**

4. **Eylem Planı Oluşturun (Establish a plan of action):**
   Maliyet, zaman, kaynaklar ve etkiyi değerlendirin. Yetkili kişiden onay alın. Şirket politika ve prosedürlerine uyun.

5. **Çözümü Uygulayın (Implement the solution):**
   En uygun zamanı seçin (mümkünse mesai saatleri dışında). Etkilenen kullanıcılara bildirim yapın. Üretici talimatlarını izleyin. Her seferinde tek bir değişiklik yapın.

6. **Tam Sistem İşlevselliğini Doğrulayın (Verify full system functionality):**
   Çözümün çalıştığını onaylayın. Sorunun tekrar yaşanmaması için önleyici tedbirler (preventive measures) uygulayın.

7. **Bulguları, Eylemleri ve Sonuçları Belgeleyin (Document findings, actions, and outcomes):**
   Sorunun ne olduğunu, neyin sebep olduğunu, neyin çözdüğünü ve tekrarını önlemek için neler yapıldığını kayıt altına alın.

> **Sınav İpucu:** Bu metodoloji, teknik sorunlar için her seferinde uygulayacağınız standart yaklaşımdır. Sınavda senaryolar verilip "bir sonraki adım nedir?" diye sorulur; **sıralamayı ezbere bilin.** **"Teoriyi test et"** adımı her zaman **"Eylem planı oluştur"** adımından önce gelir.

> **Kritik Kural:** Sınav, bir teori **DOĞRULANMADIĞINDA** ne yapılacağını sıkça sorar — doğru cevap **yeni bir teori oluşturmak veya üst birime yönlendirmektir (escalate)**. Doğrulanmış bir teori olmadan asla doğrudan uygulama aşamasına atlamayın.

## Donanım, Depolama ve Ekran Sorun Giderme (Domain 5 — %28 Ağırlık)

### Sistem ve Anakart Arızaları (5.1)

| Belirti | Olası Nedenler | Çözüm Adımları | 
| ----- | ----- | ----- | 
| **Güç yok (No Power)** | Priz/kablo arızası, PSU anahtarı kapalı, arızalı PSU, gevşek 24-pin/EPS kablosu | Prizi ve güç kablosunu test edin, PSU şalterini kontrol edin, multimetre/PSU tester ile ölçün, kabloları yeniden oturtun. | 
| **POST Başarısız / Bip Kodları** | Gevşek RAM, GPU veya CPU güç kablosu | RAM ve GPU'yu çıkarıp yeniden oturtun; minimum donanımla (tek RAM) test edin; anakart kılavuzundan bip kodunu doğrulayın. | 
| **BSoD (Mavi Ekran)** | Hatalı RAM, bozuk sürücü (driver), disk hatası, aşırı ısınma | Hata kodunu (Stop Code) not alın, son sürücü/güncellemeyi geri alın, RAM testi (`mdsched`) ve disk sağlığı kontrolü yapın. | 
| **Aşırı Isınma / Kapanma** | Kurumuş termal macun, tozlu fanlar, arızalı soğutucu/pompa | Fanların döndüğünü doğrulayın, tozları basınçlı havayla temizleyin, termal macunu yenileyin. | 
| **Şişmiş Kapasitörler / Yanık Kokusu** | Voltaj dalgalanması, anakart veya PSU donanım arızası | Cihazı derhal kapatıp fişten çekin; anakartı veya PSU'yu değiştirin (onarım denenmez). | 
| **Tarih/Saat Sürekli Sıfırlanıyor** | Bitmiş CMOS pili | CR2032 pilini değiştirin ve BIOS/UEFI saat/önyükleme ayarlarını yeniden girin. | 

### Depolama ve RAID Arızaları (5.2)

| Belirti | Olası Nedenler | Çözüm Adımları | 
| ----- | ----- | ----- | 
| **Tıkırtı / Sürtünme Sesi (HDD)** | Mekanik okuma/yazma kafası veya motor arızası | **Derhal yedek alın** (mümkünse) ve sürücüyü değiştirin; mekanik arıza geri döndürülemez. | 
| **S.M.A.R.T. Uyarısı** | Sürücüde artan bozuk sektörler (bad sectors) veya yaklaşan disk arızası | Verileri hemen yedekleyin ve diski yenisiyle değiştirin. | 
| **Sürücü Algılanmıyor** | Gevşek SATA veri/güç kablosu, BIOS'ta kapalı port, arızalı disk | Kabloları kontrol edin, başka SATA portu/kablosu deneyin, BIOS/Disk Yönetimi'ni kontrol edin. | 
| **RAID Bozuldu (Degraded)** | Dizideki bir disk arızalandı (RAID 1, 5, 6, 10) | Arızalı diski aynı veya daha büyük kapasiteli sağlam bir diskle değiştirin ve **RAID rebuild** işlemini başlatın. | 
| **RAID Tamamen Çöktü** | Hata toleransını aşan sayıda disk kaybı (ör. RAID 0'da 1 disk, RAID 5'te 2 disk) | Diziyi yeniden oluşturun ve **harici yedekten** geri yükleyin. | 

### Ekran Teknolojileri (Domain 3.1) ve Ekran Sorunları (5.3)

* **Ekran Paneli Özeti:** **TN** (hızlı tepki, dar görüş açısı), **IPS** (doğru renkler, geniş görüş açısı), **VA** (yüksek kontrast), **OLED** (gerçek siyah, burn-in riski), **Mini-LED** (yüksek parlaklık, yerel karartma).

* **Temel Özellikler:** Yenileme hızı (**Hz** — saniyedeki kare sayısı), çözünürlük (1080p, 1440p, 4K), piksel yoğunluğu (**PPI**) ve renk gamı (sRGB, AdobeRGB).

| Belirti | Olası Nedenler | Çözüm Adımları | 
| ----- | ----- | ----- | 
| **Görüntü Yok / Siyah Ekran** | Yanlış giriş kaynağı (Input), gevşek kablo, kapalı monitör | Giriş kaynağını (HDMI/DP) seçin, kabloyu kontrol edin, farklı kablo/monitör ile test edin. | 
| **Çok Soluk Görüntü** | Arızalı arka aydınlatma (LED/CCFL) veya eski laptoplarda arızalı invertör | Fenerle ekrana yakından bakıp görüntü seçiliyorsa arka aydınlatma/invertör arızalıdır; panel veya invertör değiştirilir. | 
| **Ölü Piksel / Takılı Piksel** | Kalıcı panel transistör arızası | Takılı pikseller yazılım araçlarıyla bazen düzeltilebilir; ölü pikseller kalıcıdır (garanti kapsamını kontrol edin). | 
| **Ekran Yanması (Burn-in)** | Uzun süre sabit kalan parlak görüntü (özellikle OLED/plazma) | Ekran koruyucu kullanın; kalıcı yanmada panel değişimi gerekir. | 
| **Projektörde Soluk Görüntü / Kapanma** | Ömrü dolan projektör ampulü veya aşırı ısınan lamba filtresi | Hava filtresini temizleyin, lamba saatini kontrol edin ve projektör ampulünü değiştirin. | 
