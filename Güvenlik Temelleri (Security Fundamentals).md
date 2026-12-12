# Güvenlik Temelleri (Security Fundamentals)

## CIA Üçlüsü (CIA Triad)

- **Gizlilik (Confidentiality):** Veriye yalnızca yetkili kullanıcılar erişebilir. Şifreleme, erişim kontrolleri, kimlik doğrulama ve veri sınıflandırma ile sağlanır. **İhlal:** Verinin yetkisiz bir tarafa ifşa edilmesi.
- **Bütünlük (Integrity):** Verinin değiştirilmemiş veya bozulmamış olmasıdır. Hash (özetleme), dijital imzalar, sağlama toplamları (checksums) ve erişim kontrolleri ile sağlanır. **İhlal:** Verinin yetkisiz biçimde değiştirilmesi.
- **Erişilebilirlik (Availability):** Sistemlerin ve verilerin yetkili kullanıcılar tarafından ihtiyaç duyulduğunda erişilebilir olmasıdır. Yedeklilik (redundancy), yedeklemeler, RAID, failover ve UPS ile sağlanır. **İhlal:** Sistemin veya verinin erişilemez hale gelmesi (fidye yazılımı/ransomware, DDoS, donanım arızası).

> **Özet Benzetme:** CIA Üçlüsü görevin kendisidir. **Gizlilik** = bilmesi gereken prensibi. **Bütünlük** = istihbaratın doğru olduğuna güvenebilmek. **Erişilebilirlik** = ihtiyaç duyduğunda iletişimin ayakta olması. Bu üç ayaktan biri eksilirse görev tehlikeye girer.

## Kimlik ve Erişim Yönetimi (IAM)

- **Tanımlama (Identification):** Kim olduğunu iddia etmektir. Kullanıcı adı, çalışan numarası, e-posta adresi. Henüz doğrulanmamıştır.
- **Kimlik Doğrulama (Authentication):** İddia edilen kimliği kanıtlamaktır. Parola, PIN, biyometri, akıllı kart, güvenlik anahtarı (token).
- **Yetkilendirme (Authorization):** Kimlik doğrulandıktan sonra nelere erişmesine izin verildiğidir. İzinler, grup üyelikleri ve erişim kontrol listeleri (ACL) ile belirlenir.
- **Hesap Tutma / Denetim (Accounting / Auditing):** Kimliği doğrulanmış kullanıcıların ne yaptığını takip etmektir. Erişim, değişiklik ve eylem günlükleri (logs) tutulur. **İnkar Edememe (Non-repudiation):** Kullanıcı yaptığı eylemi inkar edemez.

## Güvenlik İlkeleri (Security Principles)

- **En Az Ayrıcalık (Least Privilege):** Kullanıcılara ve süreçlere yalnızca işlerini yapmaları için gereken minimum izinler verilir; fazlası verilmez. Ele geçirilen hesaplardan veya içeriden gelen tehditlerden doğacak zararı sınırlar.
- **Örtülü Reddetme (Implicit Deny):** Açıkça izin verilmedikçe varsayılan olarak reddetme ilkesidir. Güvenlik duvarları ve ACL'ler, açıkça izin verilmeyen tüm trafiği engeller. Açıkça reddetmeden (explicit deny — engellenecek her şeyi tek tek listelemek gerekir) çok daha güvenlidir.
- **Sıfır Güven (Zero Trust):** *Asla güvenme, her zaman doğrula.* Ağ konumundan bağımsız olarak her erişim isteği doğrulanır ve yetkilendirilir. İhlal varsayımıyla hareket eder — iç ağ trafiği bile güvensiz kabul edilir.
- **Derinlemesine Savunma (Defense in Depth):** Çok katmanlı güvenliktir; tek bir kontrole bel bağlanmaz. Fiziksel → Ağ → Ana Bilgisayar (Host) → Uygulama → Veri katmanları. Bir katmanı aşan saldırganı diğer katmanlar yavaşlatır veya durdurur.
- **Görevler Ayrılığı (Separation of Duties):** Tek bir kişinin hassas bir süreci tek başına tamamlayamamasıdır; iki veya daha fazla kişi gerekir. Kritik süreçlerde dolandırıcılığı ve iç tehditleri önler.
- **Bilmesi Gereken (Need to Know):** Erişim yalnızca belirli bir rol için gerekli olan bilgilere verilir. Aynı yetki düzeyine sahip kullanıcılar bile, işleri gerektirmiyorsa birbirlerinin verilerine erişemez.

## Kimlik Doğrulama Yöntemleri (Authentication Methods)

- **MFA Faktörleri:**
    - *Bildiğin bir şey (Something you know):* Parola, PIN, güvenlik sorusu.
    - *Sahip olduğun bir şey (Something you have):* Akıllı kart, donanım token, telefon/kimlik doğrulama uygulaması.
    - *Olduğun bir şey (Something you are):* Parmak izi, retina, yüz tanıma, ses.
    - Gerçek MFA, **iki FARKLI kategoriden** faktör gerektirir.
- **Windows Hello:** Microsoft'un biyometrik ve PIN tabanlı kimlik doğrulama çerçevesidir. Seçenekler: PIN, parmak izi, yüz tanıma (IR kamera), FIDO2 güvenlik anahtarı. PIN cihaza özeldir — parola ile aynı riski taşımaz.
- **SSO (Single Sign-On / Tek Oturum Açma):** Bir kez kimlik doğrulayarak birden fazla sisteme erişim sağlar. **SAML** yaygın kullanılan protokoldür. Active Directory, Windows etki alanı için SSO sağlar. Parola ezberleme yükünü (password fatigue) azaltır ancak hesap ele geçirilirse tek bir hata noktası (single point of failure) oluşturur.
- **OTP (Tek Kullanımlık Parola):** Yalnızca tek kullanım için geçerlidir. **TOTP** = Zaman tabanlı (Google Authenticator, 30 saniyede bir yenilenir). **HOTP** = Sayaç tabanlı. Tekrar saldırılarını (replay attacks) önler.
- **Donanım Token (Hard Token):** Fiziksel güvenlik anahtarı (YubiKey, RSA SecurID). OTP üretir veya FIDO2 protokolünü kullanır. Oltalama saldırılarına (phishing) karşı dirençlidir — kod belirli web sitesi URL'sine bağlıdır.
- **Yazılım Token (Soft Token):** Akıllı telefondaki kimlik doğrulama uygulaması (Google Authenticator, Microsoft Authenticator, Duo). TOTP kodları üretir. Donanım token'dan daha az güvenlidir (telefon ele geçirilebilir) ancak SMS'ten çok daha güvenlidir.

> **Sınav İpucu:** Parola + PIN = **MFA DEĞİLDİR** (ikisi de "bildiğin bir şey"). Parola + kimlik doğrulama uygulaması = **MFA'dır** ("bildiğin" + "sahip olduğun"). Parmak izi + yüz tanıma = **MFA DEĞİLDİR** (ikisi de "olduğun bir şey"). İki faktör mutlaka **iki FARKLI kategoriden** gelmelidir.

## NTFS vs Paylaşım (Share) İzinleri

- **NTFS İzinleri:** Hem **yerelde** (doğrudan erişim) hem de **ağ üzerinden** geçerlidir. Ayrıntılıdır: Full Control, Modify, Read & Execute, List Folder Contents, Read, Write. Varsayılan olarak üst klasörden miras alınır (inherited). Birden fazla izin çakıştığında **en kısıtlayıcı olan** kazanır (Deny her zaman Allow'u ezer).
- **Paylaşım (Share) İzinleri:** **YALNIZCA ağ üzerinden** erişilirken geçerlidir (yerelde geçerli değildir). Basittir: Full Control, Change, Read. Yönetimi kolaydır ancak daha az ayrıntılıdır.
- **Etkin İzinler (Effective Permissions):** Ağ üzerinden erişimde **HEM NTFS hem de Share izinleri** birlikte uygulanır ve iki kümenin birleşiminden **EN KISITLAYICI OLANI** geçerli olur. Örnek: NTFS = Full Control, Share = Read → Ağ üzerinden etkin izin = **Read**.
- **Miras Alma (Inheritance):** NTFS izinleri üst klasörden alt klasörlere ve dosyalara akar. Özel izinler ayarlamak için belirli klasörlerde miras alma devre dışı bırakılabilir (break inheritance). Açıkça tanımlanan (explicit) izinler miras alınanların önüne geçer.

> **Sınav İpucu:** Yerel erişim = yalnızca NTFS izinleri geçerlidir. Ağ erişimi = hem NTFS hem Share izinleri uygulanır, en kısıtlayıcı birleşim kazanır. Sınav bu ayrımı çok sever — kullanıcının yerelden mi yoksa ağ üzerinden mi eriştiğini anlamak için senaryoyu dikkatle okuyun.

## Şifreleme Kavramları (Encryption Concepts)

- **Hashing (Özetleme):** Tek yönlü fonksiyondur. Girdi → sabit uzunlukta özet (digest). Geriye döndürülemez. Bütünlüğü doğrulamak için kullanılır (**MD5, SHA-256**). Aynı girdi her zaman aynı hash'i üretir; en küçük değişiklik tamamen farklı bir hash üretir (**avalanche effect / çığ etkisi**).
- **Simetrik Şifreleme (Symmetric):** Şifreleme ve şifre çözme için **aynı anahtar** kullanılır. Hızlıdır. Zorluğu anahtar dağıtımıdır — anahtarı karşı tarafa güvenli şekilde nasıl ulaştırırsınız? **AES, 3DES.** Büyük hacimli veri şifrelemesi için kullanılır.
- **Asimetrik Şifreleme (Asymmetric):** **Açık/özel (public/private) anahtar çifti** kullanır. Açık anahtar şifreler (herkes şifreleyebilir), özel anahtar çözer (yalnızca sahibi çözebilir). Anahtar dağıtımı sorununu çözer ancak yavaştır. **RSA, ECC.** Anahtar değişimi ve kimlik doğrulama için kullanılır.
- **Dijital İmza (Digital Signature):** Gönderen mesajın hash'ini alır ve kendi **ÖZEL (private)** anahtarıyla şifreler. Alıcı, gönderenin **AÇIK (public)** anahtarıyla şifreyi çözer, mesajın hash'ini yeniden hesaplar ve karşılaştırır. Kimliği (authentication) ve mesaj bütünlüğünü kanıtlar.
- **TPM (Trusted Platform Module):** Kriptografik anahtarları güvenli biçimde saklayan donanım çipidir (veya firmware fTPM). **BitLocker** tam disk şifrelemesi için kullanır. Anahtarlar TPM'den asla düz metin olarak çıkmaz. Windows 11 için zorunludur.
- **HSM (Hardware Security Module):** Kriptografik anahtar depolama ve işlemleri için çıkarılabilir/harici özel donanım cihazıdır. Kurumsal PKI ve ödeme sistemlerinde kullanılır. Anakart üzerindeki TPM'den daha taşınabilirdir.
- **BitLocker:** Windows tam disk şifreleme aracıdır. TPM veya USB başlangıç anahtarı gerektirir. Tüm birimi (volume) şifreler; disk çıkarılıp başka bilgisayara takılsa bile veriyi korur. Kurtarma anahtarı (recovery key) Active Directory veya Microsoft hesabına yedeklenmelidir.
