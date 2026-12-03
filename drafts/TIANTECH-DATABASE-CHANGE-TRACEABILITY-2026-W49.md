# TIANTECH W49 — Veritabanı Değişiklikleri: 7 Soruda İzlenebilirlik

Durum: SUPERSEDED — W43 (DB-SCHEMA-CHANGE-TRACEABILITY-2026-W43) ile mükerrer konu; yayımlanmayacak. W49 yerine NONPROD-DATA-MASKING-2026-W49 yayımlandı.
Kategori: Veri ve veritabanı güvenliği
Hedef kitle: DBA, SOC, veri güvenliği, uygulama sahipleri, iç kontrol
Temel vaat: Kendi durumunu kontrol et, puanla ve şu üç adımı uygula.

## Blogger taslağı (Türkçe)

Veritabanındaki kritik bir değişikliği kim yaptı, hangi talep üzerine yaptı ve üretim sisteminde ne değişti? Olay yaşandıktan sonra bu soruların cevabını bulmak çoğu kurumda beklenenden daha uzun sürer. Çünkü uygulama kayıtları, veritabanı audit olayları, değişiklik talepleri ve ayrıcalıklı erişim oturumları birbirinden kopuk tutulur. Bir log kaydının mevcut olması, tek başına değişikliğin izlenebilir olduğu anlamına gelmez. Asıl ihtiyaç, değişikliği talep eden kişiyle uygulayan hesabı, hedef nesneyi, zamanı, onayı ve sonucu ilişkilendirebilmektir.

Bu mini rehber, üretim veritabanlarında değişiklik izlenebilirliğini yedi gözlemlenebilir kontrolle değerlendirmek için hazırlanmıştır. Amaç resmi bir denetim, sertifikasyon veya güvenlik garantisi sunmak değildir. Ekiplerin mevcut kanıtlarını gözden geçirmesi ve en önemli eksikleri belirlemesi hedeflenir. Kontrolleri son otuz günün gerçek değişiklikleri üzerinden uygulayın. Varsayımlarla değil, kayıtlarla cevap verin.

### Yedi Evet/Hayır kontrolü

**1. Kritik değişikliklerin kapsamı tanımlı mı?** DDL işlemleri, yetki değişiklikleri, kritik tabloların toplu güncellemeleri, konfigürasyon müdahaleleri ve ayrıcalıklı hesap faaliyetleri için hangi olayların izleneceği yazılı mı? Yalnızca genel SQL sorgu sayısını tutmak yeterli değildir. Kapsamın sistem ve veri hassasiyetine göre belirlenmesi gerekir.

**2. İşlemi yapan gerçek kimlik belirlenebiliyor mu?** Servis hesabı veya paylaşımlı DBA hesabıyla yapılan değişikliklerde gerçek operatöre, oturuma veya onaylı otomasyon işine ulaşabiliyor musunuz? Bir hesap adı görünmesi, bireysel sorumluluğun kanıtlandığı anlamına gelmez. Bastion, PAM, deployment pipeline veya uygulama işlem kimliği ile eşleştirme gerekebilir.

**3. Değişiklik talebi ve onayı ilişkilendiriliyor mu?** Kritik üretim müdahalelerinin ticket, change request veya acil değişiklik kaydı var mı? Bu kayıtlar audit olaylarıyla ortak bir referans üzerinden eşleşiyor mu? Acil müdahaleler için sonradan onay ve gerekçe süreci de tanımlanmalıdır.

**4. Önceki ve sonraki durum kanıtlanabiliyor mu?** Özellikle şema, yetki ve kritik konfigürasyon değişikliklerinde neyin değiştiğini gösterecek güvenilir karşılaştırma, migration kaydı veya sürüm geçmişi var mı? Yalnızca 'ALTER çalıştırıldı' bilgisinin bulunması, etki analizini tamamlamaz.

**5. Kayıtların bütünlüğü ve zaman tutarlılığı korunuyor mu?** Logların yetkisiz silme veya değiştirmeye karşı korunması, merkezi toplanması ve saatlerin senkronize edilmesi sağlanıyor mu? Zaman kayması ve eksik audit olayları, olay sıralamasını ve kanıt değerini zayıflatır.

**6. Yüksek riskli değişiklikler için anlamlı alarm var mı?** Yetki yükseltme, audit kapatma, kritik nesne silme, beklenmeyen saatlerde DDL veya yetkisiz toplu veri değişiklikleri gibi senaryolar, bağlama uygun eşiklerle izleniyor mu? Her SQL komutunu alarma çevirmek yerine, iş etkisi ve beklenen faaliyetle ilişkilendirilmiş kurallar kullanın.

**7. Kanıttan sonuca giden süreç test edildi mi?** Son otuz günden seçilen bir kritik değişiklik için 'kim, ne, nerede, ne zaman, hangi onayla, hangi sonuçla' sorularına makul sürede cevap verebildiniz mi? Test sonucunda eksik kalan bağlantılar kaydedilip sorumlu kişilere atanıyor mu? Masa başında hazırlanmış prosedür yerine gerçek bir örnek üzerinden doğrulama yapın.

### Puanlama

Her kanıtlanmış **Evet = 1**, **Hayır = 0** puandır. Toplam puan 0 ile 7 arasındadır. **Low: 0–2**, temel izlenebilirlik zayıf; **Medium: 3–5**, bazı kanıtlar var ancak zincir eksik; **High: 6–7**, temel bağlantılar büyük ölçüde kurulmuş. High sonucu bile tüm risklerin giderildiğini göstermez. Kontrolün etkinliği örneklem kalitesine, sistem kapsamına ve log bütünlüğüne bağlıdır. Kanıtı bulunmayan bir kontrolü Evet saymayın.

### Öncelikli üç iyileştirme

**1. Değişiklik–kimlik–onay eşleştirmesi kurun.** Kritik veritabanı olaylarına ticket ID, deployment ID, operatör ve hedef sistem bilgisi bağlayın. Paylaşımlı hesapları envanterleyin; gerçek kullanıcıyı bulamadığınız oturumları ayrı risk olarak işaretleyin. Başlangıç için en kritik iki veritabanını ve son otuz günün değişikliklerini seçin.

**2. Risk odaklı audit ve alarm kapsamını iyileştirin.** DDL, ayrıcalık değişiklikleri ve audit mekanizmasına müdahaleler için platforma uygun kayıt politikaları belirleyin. Beklenen bakım pencerelerini ve otomasyon hesaplarını kurallara dahil edin. Yanlış pozitifleri azaltırken kritik olayların görünürlüğünü kaybetmeyin; değişikliklerden sonra test senaryoları çalıştırın.

**3. Aylık izlenebilirlik tatbikatı yapın.** Her ay rastgele bir kritik değişiklik seçin. Ticket, operatör, audit kaydı, önce/sonra farkı ve onay bilgilerini tek zaman çizelgesinde birleştirin. Eksikleri, sahiplerini ve hedef düzeltme tarihlerini kaydedin. Sonraki ay aynı eksiklerin kapanıp kapanmadığını ölçün.



Uygulama sırasında farklı veritabanı motorlarının audit yeteneklerini aynı kabul etmeyin. Oracle, PostgreSQL ve SQL Server üzerinde olay kapsamı, oturum bağlamı ve performans etkisi farklılaşabilir. Önce pilot ortamda kayıtların gerçekten üretildiğini, merkezi sisteme ulaştığını ve kritik iş yükünü olumsuz etkilemediğini doğrulayın. Saklama süresi, erişim yetkileri ve kişisel veri gerekliliklerini kurum politikasına göre değerlendirin. Böylece görünürlük kazanırken yeni bir operasyonel risk oluşturmazsınız.

### Uzman değerlendirmesi

İzlenebilirliğin ölçüsü toplanan log sayısı değil, bir değişiklik hakkında güvenilir ve tutarlı açıklama üretebilme kapasitesidir. Veritabanı audit kayıtları, PAM oturumları, CI/CD iş geçmişi ve ITSM talepleri farklı kaynaklarda bulunabilir; bunların ilişkilendirilmesi, tek bir platform kurmaktan daha önemli olabilir. Özellikle servis hesapları ve otomatik dağıtımlar için gerçek sorumluluk zinciri açık tanımlanmalıdır. Kapsamı bir anda bütün sistemlere yaymak yerine, iş açısından kritik veritabanlarından başlayın ve kanıt zincirini test ederek genişletin. Bu değerlendirme bir resmi denetimin yerine geçmez; ekiplerin uygulanabilir iyileştirme önceliklerini belirlemesine yardımcı olur.

## Kişisel LinkedIn taslağı

Bir üretim veritabanında kritik bir değişiklik yapıldığında, sadece SQL logunu görmek yeterli mi?

Benim için asıl soru şu: Değişikliği kim talep etti, kim uyguladı, hangi onayla yaptı ve sistemde ne değişti?

Bu hafta veritabanı değişikliklerinin izlenebilirliğini 7 soruda ele aldım. Kapsam tanımı, gerçek operatör kimliği, change kaydı, önce/sonra farkı, log bütünlüğü, risk odaklı alarmlar ve gerçek bir örnek üzerinden doğrulama.

Her kanıtlanmış Evet 1 puan. 0–2 Low, 3–5 Medium, 6–7 High. Bu bir denetim sonucu değil; eksikleri görünür kılan pratik bir öz değerlendirme.

Başlangıç için üç adım öneriyorum: Kritik değişiklikleri operatör ve onay kayıtlarıyla eşleştirin. DDL ve ayrıcalık değişiklikleri için bağlama duyarlı audit kuralları oluşturun. Her ay bir gerçek değişikliği baştan sona yeniden izleyin.

Log hacmini büyütmek yerine kanıt zincirini güçlendirmek, olay müdahalesini de denetlenebilirliği de iyileştirir.

#VeritabanıGüvenliği #DeğişiklikYönetimi #VeriGüvenliği #SiberGüvenlik

## Company LinkedIn draft (English)

A database change log can tell you that a command ran. Can it also tell you who requested the change, who executed it, what approval existed, and what actually changed?

This week's TIANTECH practical mini-guide focuses on database change traceability through seven evidence-based YES/NO checks: scope, attributable identity, change approval, before-and-after evidence, log integrity, risk-based alerting, and end-to-end verification.

Score one point for every control you can demonstrate with evidence. Low: 0–2. Medium: 3–5. High: 6–7. These bands are a self-assessment aid, not an audit opinion or security guarantee.

Start with three actions: connect change events to operator identities and tickets; improve audit coverage for high-risk DDL and privilege changes; and run a monthly traceability exercise using a real production change.

The objective is not more logs. It is a defensible chain of evidence that teams can reconstruct when it matters.

#TIANTECH #TIANTECHINOVASYON #DatabaseSecurity #ChangeManagement

## Görsel sanat yönetimi

Konuya özel motifler: kontrollü veritabanı şema değişikliği, kimlik/onay bağlantısı, önce-sonra nesne farkı, değiştirilemez zaman çizelgesi. Görsel; karanlık kurumsal veri merkezinde gerçekçi katmanlı veri nesneleri, yetkilendirilmiş değişiklik akışı ve zaman tutarlı kanıt izi üzerinden, soyut ağ süslemeleri yerine değişiklik izlenebilirliğini anlatmalı. Henüz yüksek kaliteli PNG oluşturulup görsel olarak incelenmediğinden yayın kapısı kapalıdır.
