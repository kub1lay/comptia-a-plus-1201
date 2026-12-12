# Sanallaştırma ve Bulut Bilişim

## Hipervizör Türleri (Hypervisor Types)

* **Type 1 — Bare Metal:** Doğrudan donanım üzerinde çalışır; arada ana işletim sistemi (host OS) katmanı yoktur. En iyi performansı ve kaynak verimliliğini sunar. Kurumsal standarttır. **Örnekler:** VMware ESXi, Microsoft Hyper-V (sunucu rolü), Proxmox, Xen, KVM.
* **Type 2 — Hosted:** Mevcut bir işletim sisteminin (host OS) üzerinde bir uygulama olarak çalışır. Önce ana işletim sisteminin açılması gerekir. Kurulumu daha kolaydır, performansı biraz daha düşüktür. **Örnekler:** VMware Workstation, Oracle VirtualBox, Parallels (macOS).

> **Sınav İpucu:** Type 1 = kurumsal/sunucu (bare metal, en verimli). Type 2 = masaüstü/geliştirici (işletim sistemi üzerinde, kullanımı kolay). Sınav bir senaryo verip hangi tür olduğunu soracaktır: Başka bir işletim sistemi olmadan doğrudan sunucuda çalışıyorsa **Type 1**; Windows veya macOS içinde çalışıyorsa **Type 2**'dir.

## Sanallaştırma Kullanım Alanları

* **Sandboxing (Korumalı Alan):** Yazılımları veya zararlı yazılımları ana sisteme risk vermeden izole bir ortamda test etmek.
* **Eski Sistem Desteği (Legacy Support):** Modern donanımlarda veya güncel işletim sistemlerinde çalışmayan eski işletim sistemi ve yazılımları çalıştırmak.
* **Çapraz Platform Testi (Cross-Platform Testing):** Aynı fiziksel makinede Linux, Windows ve macOS çalıştırmak.
* **Eğitim / Laboratuvar Ortamları:** Canlı (production) sistemleri etkilemeden test ortamları kurup silmek.
* **Sunucu Konsolidasyonu (Server Consolidation):** Düşük kapasiteyle çalışan çok sayıda fiziksel sunucuyu daha az sayıda güçlü makine üzerindeki sanal makinelerle (VM) değiştirmek; donanım, güç ve soğutma maliyetlerini düşürür.
* **Konteyner Sanallaştırma (Container Virtualization):** Ana işletim sistemi çekirdeğini (kernel) paylaşan hafif, işletim sistemi düzeyinde sanallaştırmadır. **Docker** endüstri standardıdır. Tam sanal makinelere göre çok daha hızlı başlar ancak izolasyonu daha azdır.
* **Uygulama Sanallaştırma (Application Virtualization):** Uygulamaları tam bir işletim sistemi olmadan izole konteynerlerde çalıştırmak. Örnek: Citrix XenApp.

## Bulut Dağıtım ve Hizmet Modelleri

### Dağıtım Modelleri (Deployment Models)

* **Public (Genel Bulut):** Çok kiracılıdır (multi-tenant). Bulut hizmet sağlayıcısı (CSP) sahip olur ve yönetir. Örnek: AWS, Azure, GCP. En ucuzdur, kontrol en azdır.
* **Private (Özel Bulut):** Tek bir kuruluşa özeldir. Şirket içinde (on-prem) veya barındırılan (hosted) olabilir. En yüksek kontrolü sunar ancak maliyeti en yüksektir.
* **Community (Topluluk Bulutu):** Ortak ihtiyaçları olan kuruluşlar (kamu kurumları, sağlık sektörü vb.) tarafından paylaşılır. Maliyet ve kontrol bölüşülür.
* **Hybrid (Hibrit Bulut):** Yukarıdakilerin karışımıdır. Hassas veriler şirket içinde (on-prem) tutulurken, ölçeklenebilir iş yükleri genel bulutta çalıştırılır.

### Hizmet Modelleri (Service Models)

* **IaaS (Infrastructure as a Service):** İşletim sistemini ve üstünü (uygulama, veri) siz yönetirsiniz; sağlayıcı fiziksel donanımı yönetir. **Hedef kitle:** Sistem yöneticileri (sysadmins). **Örnek:** AWS EC2, Azure VMs.
* **PaaS (Platform as a Service):** Uygulamayı ve veriyi siz yönetirsiniz; sağlayıcı işletim sistemini ve altyapıyı yönetir. **Hedef kitle:** Geliştiriciler / veritabanı yöneticileri. **Örnek:** Google App Engine.
* **SaaS (Software as a Service):** Her şeyi sağlayıcı yönetir; siz yalnızca uygulamayı kullanırsınız. **Hedef kitle:** Son kullanıcılar. **Örnek:** Office 365, Gmail.

> **Sınav İpucu:** Hedef kitleyi aklınızda tutun: **IaaS → Sistem Yöneticileri**, **PaaS → Geliştiriciler/DBA'ler**, **SaaS → Son Kullanıcılar**. Ne kadar çok katmanı siz yönetirseniz, kontrolünüz ve sorumluluğunuz o kadar artar. Sağlayıcı ne kadar çok yönetirse, kontrolünüz azalır ama yönetim yükünüz de o kadar hafifler.

### Bulut Bilişim Temel Özellikleri (Domain 4.2)

* **Esneklik (Rapid Elasticity):** Trafik veya iş yükü arttığında kaynakların (CPU, RAM, depolama) otomatik olarak genişletilmesi, yük azaldığında küçültülmesi.
* **Ölçümlü Kullanım (Metered Usage):** Kullandığın kadar öde modeli; kaynak tüketiminin saatlik/GB bazında ölçülüp faturalandırılması.
* **Yüksek Erişilebilirlik (High Availability):** Yedekli veri merkezleri ve otomatik yük devretme (failover) sayesinde kesintisiz erişim.
* **Çok Kiracılılık (Multitenancy):** Birden fazla müşterinin aynı fiziksel sunucu altyapısını mantıksal olarak izole edilmiş şekilde paylaşması.
* **Dosya Senkronizasyonu:** OneDrive, Google Drive gibi araçlarla cihazlar arasında bulut tabanlı dosya eşitleme.
