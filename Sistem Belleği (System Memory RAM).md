# Sistem Belleği (System Memory / RAM)

## RAM Temelleri

RAM (Random Access Memory — Rastgele Erişimli Bellek) **geçicidir (volatile)** — elektrik kesildiğinde içindeki tüm veriler silinir. CPU, hızlı erişim için aktif olarak kullanılan veri ve komutları RAM'de tutar. Daha fazla RAM = diske takas (swapping) yapmadan aynı anda daha fazla uygulamanın çalışabilmesi demektir.

## DDR Nesilleri

| Nesil | Hız Aralığı | DIMM Pin | SO-DIMM Pin | Voltaj | Durum |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DDR3** | 800–2133 MT/s | 240 | 204 | 1.5V | Eski nesil (Legacy) |
| **DDR4** | 2133–3200 MT/s | 288 | 260 | 1.2V | Yaygın kullanım |
| **DDR5** | 4800+ MT/s | 288 | 262 | 1.1V | Güncel / yeni sistemler |

> **Sınav İpucu:** DDR nesilleri **birbiriyle değiştirilemez**. Her neslin çentik (notch) konumu, pin sayısı (ör. DDR3 240 pin iken DDR4 288 pindir) ve çalışma voltajı farklıdır. Yanlış nesil bir RAM fiziksel olarak yuvaya oturmaz.

## Bellek Modül Türleri ve Kanal Yapıları

* **DIMM (Dual Inline Memory Module):** Tam boyutlu masaüstü RAM'idir. Modül başına 64-bit veri yolu sunar.
* **SO-DIMM (Small Outline DIMM):** Dizüstü bilgisayarlar ve küçük form faktörlü sistemler içindir. DIMM'in yaklaşık yarı uzunluğundadır. Elektriksel özellikleri aynıdır, yalnızca fiziksel boyutu farklıdır.
* **Tek Kanal (Single-Channel):** Tek bir DIMM veya uyumsuz DIMM'ler. 64-bit veri yolu; daha düşük bant genişliği.
* **Çift Kanal (Dual-Channel):** Eşleşen yuvalara (aynı renkli) takılan iki uyumlu DIMM. 128-bit veri yolu sağlar. Doğru yuvalar (ör. A2+B2 veya A1+B1) için anakart kılavuzunu kontrol edin.
* **Dört Kanal (Quad-Channel):** Dört uyumlu DIMM. 256-bit veri yolu sunar. Yüksek bant genişliği gerektiren iş istasyonlarında ve sunucularda kullanılır.
* **ECC RAM (Error Correcting Code):** Tek bitlik bellek hatalarını sessizce tespit eder ve düzeltir. Sunucularda ve kritik iş istasyonlarında zorunludur. ECC destekli CPU ve anakart gerektirir; standart tüketici anakartlarıyla uyumlu değildir.
* **Registered / Tamponlu (RDIMM):** Bellek denetleyicisi ile DRAM arasında bir kayıt (register) çipi bulunur. Kanal başına daha fazla DIMM takılmasına olanak tanır. Sunucularda kullanılır; UDIMM'e göre gecikmesi biraz daha yüksektir.
* **Unregistered / Tamponsuz (UDIMM):** Standart tüketici RAM'idir. Kayıt çipi yoktur. Gecikmesi daha düşüktür ancak kanal başına takılabilecek DIMM sayısı daha sınırlıdır.

## Sanal Bellek (Virtual Memory)

Fiziksel RAM dolduğunda işletim sistemi, depolama diskinin bir bölümünü taşma alanı olarak kullanır — buna Windows'ta **page file (sayfa dosyası)**, Linux'ta **swap space (takas alanı)** denir. Sanal bellek, fiziksel RAM'e kıyasla belirgin biçimde daha yavaştır (nanosaniyelere karşı milisaniyeler). Sıkça sanal bellek kullanan bir sistemin daha fazla fiziksel RAM'e ihtiyacı vardır. **Belirtisi:** Yüksek disk aktivitesiyle birlikte yavaş performans.

> **Sınav İpucu:** Bir sistem sürekli disk yoğunluğuyla (disk thrashing) yavaş çalışıyorsa, en uygun maliyetli çözüm **daha fazla RAM eklemektir**. Sanal bellek geçici bir tampon çözümdür, asıl çözüm değildir.

## Bellek Sorun Giderme İpuçları

* **No POST / Bip Kodu:** RAM modülü yuvaya tam oturmamış olabilir; çıkarıp mandallar tık sesiyle kapanana kadar yeniden oturtun veya tek modülle test edin.
* **Farklı Hızlarda RAM Kullanımı:** Aynı nesil ama farklı frekanslı iki RAM takılırsa sistem otomatik olarak **en düşük hızlı modülün hızında** çalışır.
* **Bellek Testi:** Rastgele BSoD veya uygulama çökmelerinde Windows Bellek Tanılama (`mdsched.exe`) veya **MemTest86** ile RAM hatalarını kontrol edin.
