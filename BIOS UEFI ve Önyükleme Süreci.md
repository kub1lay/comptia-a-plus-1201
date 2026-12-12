# BIOS/UEFI ve Önyükleme Süreci

## BIOS vs UEFI

| **Özellik** | **Legacy BIOS** | **UEFI** |
| --- | --- | --- |
| **Arayüz** | Yalnızca metin tabanlı, sadece klavye | Grafiksel arayüz, fare desteği |
| **Bölümleme Tablosu** | Yalnızca MBR (maks. 2 TB, 4 birincil bölüm) | GPT (maks. 128 bölüm, pratik boyut sınırı yok) |
| **Açılış Hızı** | Daha yavaş POST | Daha hızlı POST, hızlı önyükleme (Fast Boot) desteği |
| **Secure Boot** | Yok | Var |
| **Sürücü Desteği** | MBR sürücülerle sınırlı | Tam NVMe ve GPT sürücü desteği |
| **Mimari** | 16-bit | 32/64-bit |
| **Ağdan Önyükleme** | Temel PXE | Tam PXE ve HTTP önyükleme desteği |

> **Sınav İpucu:** Windows 11, **Secure Boot** açık **UEFI** ve bir **TPM 2.0** çipi gerektirir. Bir sistem Windows 11 çalıştıramıyorsa, donanımın uyumsuz olduğunu varsaymadan önce firmware içindeki UEFI ve TPM ayarlarını kontrol edin.
> 

## Temel BIOS/UEFI Ayarları

- **Önyükleme Sırası (Boot Order):** Sistemin işletim sistemini aramak için deneyeceği aygıtların öncelik listesidir. Kurulum için USB veya optik sürücüyü ilk sıraya, normal kullanım için HDD/SSD'yi ilk sıraya alın. Yanlış sıra seçimi (ör. boş bir USB takılıyken USB'nin ilk sırada olması) `"No boot device found"` hatasına yol açabilir.
- **Secure Boot:** İşletim sistemi önyükleyicisinin (bootloader) güvenilir bir otorite tarafından kriptografik olarak imzalanıp imzalanmadığını doğrular. İmzalanmamış veya zararlı işletim sistemlerinin yüklenmesini engeller. Bazı Linux dağıtımları veya özel önyükleme senaryoları için devre dışı bırakılması gerekebilir.
- **TPM (Trusted Platform Module):** Şifreleme anahtarlarını saklayan donanım çipidir (veya firmware tabanlı uygulaması olan **fTPM**). BitLocker ve Windows 11 için zorunludur. Windows kurulumundan önce UEFI içinde etkinleştirilmelidir.
- **Supervisor / Setup Parolası:** UEFI ayarlarına erişimi kısıtlar. Yetkisiz firmware değişikliklerine karşı koruma sağlar. Sistem/kullanıcı parolasından farklıdır.
- **User / System Parolası:** Sistemi POST aşamasında kilitler — işletim sistemi yüklenmeden önce parola girilmesi gerekir. Windows oturum açma parolasıyla aynı şey değildir.
- **Sanallaştırma (Virtualization — VT-x/AMD-V):** Hipervizörlerin donanım destekli sanallaştırmayı kullanabilmesi için UEFI'de etkinleştirilmelidir. Varsayılan olarak genellikle kapalıdır. Kapalıysa belirtisi: hipervizör hataları veya 64-bit sanal makinelerin (VM) başlamaması.
- **Fan Ayarları (Fan Settings):** Fan hız eğrilerini kontrol eder — dengeli (balanced), serin (cool), sessiz (quiet), fansız (fanless) veya özel (custom). Özel modda sıcaklık eşikleri ve fan hızları tanımlanır.
- **XMP / EXPO Profili:** RAM'in kutusunda yazan nominal hızında çalışmasını sağlar (ör. varsayılan DDR4-2133 yerine DDR4-3200). UEFI'den etkinleştirilmelidir — RAM'ler varsayılan olarak en düşük JEDEC hızında çalışır.

## POST (Power-On Self-Test — Açılışta Otomatik Test)

Sistem güç aldığında CPU, işletim sistemini yüklemeye çalışmadan önce tüm kritik donanımları kontrol eden firmware düzeyinde bir tanılama testi olan **POST**'u çalıştırır. POST şunları kontrol eder: CPU, RAM, ekran kartı, depolama denetleyicileri ve klavye. Sonuçlar görüntü gelmeden önce **bip kodlarıyla (beep codes)**, görüntü başladıktan sonra ise ekrandaki kodlarla bildirilir.

- **Bip Kodları (Beep Codes):** Bip seslerinin düzeni belirli POST arızalarını işaret eder. BIOS üreticisine göre (AMI, Award, Phoenix) değişir. Yaygın örnekler: **1 kısa bip** = POST başarılı (bazı anakartlarda), **1 uzun + 2 kısa bip** = ekran kartı arızası (AMI). Kesin kodlar için her zaman anakart dokümantasyonunu kontrol edin.
- **POST Kartı (POST Card):** PCIe yuvasına takılan ve POST kodlarını onaltılık (hex) sayılar olarak gösteren tanılama kartıdır. Sistem hiç açılmadığında ve bip sesi bile vermediğinde çok kullanışlıdır.
- **No POST (Açılış Testi Başarısız):** Sistem güç alıyor ancak hiçbir şey olmuyorsa şunları kontrol edin: güç kabloları (**24-pin ATX VE 4/8-pin CPU**), RAM'in tam oturup oturmadığı, ekran kartının yuvasına tam oturması ve CMOS sıfırlama (clear CMOS). Minimum donanımla açmayı deneyin (tek RAM çubuğu; dahili grafik iGPU varsa harici ekran kartını çıkararak).

> **Özet Benzetme:** POST, görev öncesi ekipman kontrolü gibidir — yola çıkmadan önce her parçanın çalıştığını doğrularsınız. Kontrolde bir şey başarısız olursa, sorunu görev sırasında değil çıkmadan önce çözersiniz. Başarısız bir POST bip kodu tam olarak hangi parçanın bozuk olduğunu söyler.
> 

## MBR vs GPT Bölümleme Tabloları

### MBR (Master Boot Record)

- Eski nesil bölümleme şemasıdır.
- En fazla **4 birincil bölüm** (veya 3 birincil + içinde mantıksal bölümler barındıran 1 genişletilmiş bölüm) destekler.
- Maksimum **2 TB** disk boyutu sınırı vardır.
- Legacy BIOS önyüklemesi için gereklidir.
- Diskin ilk 512 baytı önyükleme kodunu ve bölümleme tablosunu içerir.

### GPT (GUID Partition Table)

- Modern bölümleme şemasıdır.
- **128 bölüme kadar** destekler.
- Pratikte bir boyut sınırı yoktur; **2 TB'tan büyük diskler için zorunludur.**
- UEFI önyüklemesi için gereklidir.
- Yedeklilik amacıyla bölümleme tablosunun bir yedeğini diskin sonunda da saklar. Her bölümün benzersiz bir GUID (Globally Unique Identifier) kimliği vardır.