# İşlemciler (Processors / CPUs)

## İşlemci Mimarisi (CPU Architecture)

* **x86 (32-bit):** Eski nesil mimaridir. En fazla **4 GB** adreslenebilir RAM ile sınırlıdır. Yalnızca 32-bit yazılımları çalıştırır. Hâlâ bazı gömülü sistemlerde bulunur.
* **x64 (64-bit):** PC'ler ve sunucular için güncel standarttır. Teorik olarak **16 exabyte** RAM adresleyebilir. Hem 32-bit hem de 64-bit yazılımları çalıştırır.
* **ARM:** RISC tabanlıdır. Mobil ve gömülü cihazlar (telefonlar, tabletler, IoT) için tasarlanmıştır. Düşük güç tüketimi sunar. **SoC (System on Chip)** yapısındadır — CPU, GPU ve RAM denetleyicisi tek bir çip (die) üzerinde birleştirilmiştir. Öykünme (emulation) olmadan x86/x64 yazılımlarını yerel olarak çalıştıramaz.

## RISC vs CISC

### RISC — Reduced Instruction Set Computing (İndirgenmiş Komut Seti)

* Küçük ve basit komut seti içerir.
* Her komut tek bir saat döngüsünde (clock cycle) çalışır.
* Görevleri tamamlamak için daha fazla komuta ihtiyaç duyar.
* Daha düşük güç tüketimi sağlar.
* **Örnekler:** ARM, MIPS, PowerPC.

### CISC — Complex Instruction Set Computing (Karmaşık Komut Seti)

* Geniş ve karmaşık komut seti içerir.
* Tek bir komut karmaşık görevleri yürütebilir.
* Daha az sayıda komuta ihtiyaç duyar.
* Daha yüksek güç tüketimine sahiptir.
* **Örnekler:** x86, x64 (Intel, AMD).

## İşlemci Özellikleri (CPU Features)

* **Çok Çekirdek (Multi-Core):** Tek bir fiziksel işlemci üzerinde birden fazla bağımsız işlem çekirdeği bulunur (çift çekirdek, dört çekirdek, sekiz çekirdek vb.). Her çekirdek kendi iş parçacığını (thread) eşzamanlı olarak yürütebilir.
* **Hyper-Threading (Intel) / SMT (AMD):** Eşzamanlı Çoklu İş Parçacığı (Simultaneous Multithreading). Tek bir fiziksel çekirdek, işletim sistemine iki mantıksal işlemci gibi görünür. Çoklu iş parçacıklı yüklerde verimi %30'a kadar artırabilir; ancak iki fiziksel çekirdeğe sahip olmakla aynı şey değildir.
* **Sanallaştırma Desteği (Virtualization Support):** **Intel VT-x / AMD-V**. Donanım destekli sanallaştırmadır. Type 1 veya Type 2 hipervizörleri tam performansta çalıştırmak için gereklidir. **BIOS/UEFI üzerinden etkinleştirilmelidir** — varsayılan olarak genellikle kapalı gelir.
* **Önbellek (Cache — L1/L2/L3):**
  * **L1:** En hızlı, en küçük, çekirdek başına özel (32–64 KB).
  * **L2:** Orta hız ve boyut, çekirdek başına özel (256 KB–1 MB).
  * **L3:** En büyük, tüm çekirdekler arasında ortak paylaşımlı (8–64 MB+).
  * Daha fazla önbellek = yavaş sistem RAM'ine daha az erişim ihtiyacı.
* **TDP (Thermal Design Power):** Watt cinsinden maksimum sürekli ısı çıkışıdır. Hangi soğutucunun gerektiğini belirler. 65W TDP'ye sahip bir CPU, en az 65W kapasiteli bir soğutucuya ihtiyaç duyar.
* **Saat Hızı (Clock Speed — GHz):** Saniyedeki döngü sayısıdır. Aynı mimari içinde yüksek değer = daha yüksek hız. **Temel saat hızı (Base clock)** garanti edilen hızdır; **Artırılmış saat hızı (Boost clock)** ise uygun sıcaklık ve güç koşullarında çıkılabilen maksimum hızdır.
* **Entegre Grafik (iGPU):** CPU çipinin içine yerleştirilmiş grafik birimidir. Paylaşımlı sistem RAM'ini kullanır. Genel kullanım ve hafif medya işleri için yeterlidir. Harici (discrete) ekran kartı takıldığında devre dışı bırakılır veya ek görev görür.

## İşlemci Aileleri (CPU Families)

| Intel | AMD | Kullanım Alanı |
| :--- | :--- | :--- |
| **Core i3** | **Ryzen 3** | Giriş seviyesi / bütçe dostu. Ofis işleri, hafif görevler. |
| **Core i5** | **Ryzen 5** | Orta seviye / ana akım. Çoğu kullanıcı için en iyi fiyat/performans dengesi. |
| **Core i7** | **Ryzen 7** | Yüksek performans. Oyun, içerik üretimi. |
| **Core i9** | **Ryzen 9** | Üst düzey kullanıcı (Enthusiast) / iş istasyonu (workstation). Maksimum çekirdek ve önbellek. |
| **Xeon** | **EPYC / Threadripper** | Sunucu ve veri merkezi. ECC RAM desteği, yüksek çekirdek sayısı, çoklu soket. |
| **Celeron / Pentium** | **Athlon** | Bütçe / gömülü sistemler. Temel bilgi işlem görevleri. |

### İşlemci Soket Örnekleri (CPU Socket Examples)

| Üretici | Soket | Nesil ve Notlar |
| :--- | :--- | :--- |
| **Intel** | LGA 1700 | Masaüstü Core 12., 13. ve 14. nesil; anakart BIOS desteğini kontrol edin |
| **Intel** | LGA 1851 | Core Ultra masaüstü Series 2 (Arrow Lake) |
| **AMD** | AM4 | Ryzen 1000–5000 serisi (PGA yapısında) |
| **AMD** | AM5 | Ryzen 7000 serisi ve sonrası (LGA yapısında) |
