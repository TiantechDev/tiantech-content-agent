# TIANTECH Weekly Mini Guide — 2026-W50

**Topic:** AI Agent Access Governance: six checks for tool permissions, identity separation and approval controls.

**Art direction:** A cinematic glass-and-metal agent orchestration core connected to isolated file, database, cloud and workflow resources, with a visible approval route and denied overbroad paths. Motifs: agent identity, scoped tools, approval gate, correlated activity trail.

![W50 original visual](../images/TIANTECH-AI-AGENT-ACCESS-GOVERNANCE-2026-W50.png)

## Blogger guide (939 whitespace-separated words)

# Yapay Zekâ Ajanlarında Yetki Yönetimi: 6 Soruda Erişim Kontrolü

Yapay zekâ ajanları yalnızca metin üretmekle kalmıyor; bağlı oldukları araçlar üzerinden dosya okuyabiliyor, kayıt arayabiliyor, iş akışı başlatabiliyor ve kurumsal sistemlerde işlem yapabiliyor. Bu kabiliyet, ajanın erişebildiği her kaynağı ve gerçekleştirebildiği her eylemi bir güvenlik sınırına dönüştürür. Risk yalnızca modelin yanlış yanıt vermesi değildir. Yanlış bağlam, kötü niyetli içerik veya hatalı bir araç çağrısı, ajanın sahip olduğu yetki ölçüsünde gerçek bir işleme dönüşebilir.

Bu mini rehber, kurum içinde kullanılan yapay zekâ ajanlarının araç ve veri erişimini altı gözlemlenebilir soruyla değerlendirmenizi sağlar. Prosedürleri değil, son dönemdeki gerçek ajan tanımlarını, erişim kayıtlarını ve işlem izlerini inceleyin. Kendi durumunuzu kontrol edin, puanlayın ve şu üç adımı uygulayın. Bu çalışma resmi denetim, sertifikasyon, hukuki görüş veya güvenlik garantisi değildir.

## Altı Evet/Hayır kontrolü

**1. Her ajanın sahibi, amacı ve iş kapsamı tanımlı mı?**  
Üretim, test ve kişisel çalışma alanlarındaki ajanların envanteri bulunuyor mu? Her kayıt; iş sahibi, teknik sorumlu, kullanım amacı, bağlı uygulamalar, veri sınıfları ve yaşam döngüsü durumunu gösteriyor mu? Deneme için açılmış, artık kullanılmayan veya sahibinin kurumdan ayrıldığı ajanlar ayrıca belirlenebiliyor mu? Sahibi belli olmayan bir ajan için erişim kararını kimin vereceği de belirsizdir.

**2. Ajan yalnızca görevi için gereken araçlara mı erişiyor?**  
Bir dokümanı özetlemesi gereken ajanın tüm dosya alanını taraması veya bir destek kaydını sınıflandıran ajanın kullanıcı hesabı yönetebilmesi gerekli olmayabilir. Araç kataloğunda okuma, yazma, silme, dışa aktarma ve yönetim eylemleri ayrı ayrı tanımlı mı? Kullanılmayan araçlar kapalı mı? Mümkün olduğunda salt okunur erişim ve dar kapsamlı kaynak izinleri tercih ediliyor mu?

**3. Kimlik bilgileri kullanıcı oturumundan ve diğer ajanlardan ayrılmış mı?**  
API anahtarı, OAuth token'ı veya servis kimliği nerede tutuluyor? Gizli değerler istemci tarafı istemlerine, sohbet geçmişine, kaynak koduna veya hata kayıtlarına düşüyor mu? Her ajan için ayrı kimlik ya da ayrıştırılabilir yetki bağlamı var mı? Ortak bir servis hesabı kullanılıyorsa hangi ajanın hangi işlemi yaptığını sonradan ayırmak mümkün mü? Kimlik bilgileri merkezi bir secret yönetiminde tutulmalı ve erişimleri sınırlandırılmalıdır.

**4. Yazma veya dış sistemde işlem yapma öncesinde uygun onay kapısı var mı?**  
E-posta gönderme, kayıt silme, ödeme başlatma, kullanıcı yetkisi değiştirme veya dış sisteme veri aktarma gibi sonuç doğuran eylemler yalnızca model kararına mı bırakılmış? İşlem riskine göre insan onayı, çift kontrol, limit veya ikinci bir doğrulama uygulanıyor mu? Onay ekranı, ajanın ne yapacağını, hangi kayıtları etkileyeceğini ve hangi veriyi dışarı aktaracağını açıkça gösteriyor mu?

**5. Araç çağrıları ve sonuçları izlenebilir biçimde kaydediliyor mu?**  
Hangi ajan, hangi kimlikle, hangi aracı, ne zaman ve hangi kaynak üzerinde kullandı? İstek kimliği, karar/onay bilgisi, sonuç ve hata kaydı ilişkilendirilebiliyor mu? Hassas veri içeren tam istemleri gereksiz yere loglamak yerine güvenli metadata ve maskeleme kullanılıyor mu? Kayıtlar değiştirilmeye karşı korunuyor ve olay incelemesinde erişilebilir durumda mı?

**6. Ajanın yetkileri ve bağlantıları düzenli olarak gözden geçirilip kapatılıyor mu?**  
Ajanın amacı değiştiğinde veya proje sona erdiğinde araç izinleri, token'lar, webhook'lar ve veri bağlantıları güncelleniyor mu? Süreli kimlik bilgileri sona erdiğinde yenileme ve iptal işlemleri kayıt altına alınıyor mu? Kullanılmayan ajanlar ve bağlantılar için kapatma sahibi ve tarihi belli mi? Gözden geçirme sıklığı risk ve değişiklik hacmiyle uyumlu mu?

## Puanlama

Kanıtla doğrulanabilen her Evet 1 puan, Hayır 0 puandır. Toplam puan 0–6 arasındadır.

- **Low (0–2):** Ajan envanteri, araç sınırları veya kimlik ayrımı zayıf olabilir. Öncelik kontrolsüz erişimi görünür kılmak ve gereksiz yetkileri kapatmaktır.
- **Medium (3–4):** Bazı temel kontroller vardır; ancak onay, kayıt veya yaşam döngüsü adımlarından en az birinde tutarsızlık bulunabilir.
- **High (5–6):** Kontroller büyük ölçüde tanımlı ve kanıtlanabilir durumdadır. Değişiklikler, yeni araçlar ve yeni ajan sürümleri sonrasında etkinliği yeniden doğrulayın.

Kanıtı bulunmayan kontrolü Evet saymayın. High sonucu ajanın güvenli olduğunu veya tüm saldırı senaryolarının engellendiğini kanıtlamaz.

## Öncelikli üç iyileştirme

**1. Ajan ve araç envanterini çıkarın.**  
Önce üretim ortamında çalışan ajanları ve bağlı araçlarını listeleyin. Her biri için iş sahibi, teknik sorumlu, amaç, veri erişimi, yazma/silme yetkisi ve son gözden geçirme tarihini kaydedin. Sahibi olmayan veya iş amacı doğrulanamayan ajanların dış sistem erişimini inceleme tamamlanana kadar durdurun.

**2. Yetkiyi görev ve işlem bazında daraltın.**  
Araç izinlerini tek bir geniş rol olarak vermeyin. Okuma, oluşturma, değiştirme, silme ve yönetim işlemlerini ayırın. Ajanın yalnızca ihtiyaç duyduğu kaynaklara erişmesini sağlayın; mümkün olan yerde salt okunur kimlik, kapsamı sınırlandırılmış token ve süreli bağlantı kullanın. Kimlik bilgilerini secret yönetiminde tutun; ortak anahtarların hangi ajan tarafından kullanıldığını ayırt edemiyorsanız kimlikleri ayrıştırın.

**3. Riskli eylemlere onay ve iz kaydı ekleyin.**  
Dışarıya veri gönderme veya kalıcı değişiklik yapma gibi eylemleri risk seviyesine göre onaya bağlayın. Onay kaydında hedefi, işlem türünü ve etkilenecek kaynakları gösterin. Ajan kimliği, araç, zaman, istek korelasyon kimliği, onay ve sonuç bilgisini merkezi log/SIEM ortamına aktarın. Token iptali ve ajan kapatma adımlarını da olay müdahale prosedürüne ekleyin.

## Uzman değerlendirmesi

Ajan güvenliğinde temel tasarım ilkesi, modele duyulan güveni değil, ajanın fiilen kullanabildiği yetkiyi sınırlamaktır. İyi yazılmış bir sistem talimatı tek başına erişim kontrolü değildir. Modelin davranışı değişebilir; bağlı aracın API yetkisi ise teknik olarak ne yapılabileceğini belirler. Bu nedenle kontrol, istem metninden başlayıp kimlik sağlayıcısına, araç sunucusuna, kaynak izinlerine ve kayıt altyapısına kadar uzanmalıdır.

Özellikle araç çıktıları ve ajan tarafından okunan dokümanlar güvenilir talimat kabul edilmemelidir. Bir web sayfası, e-posta veya dosya içeriği ajana beklenmeyen bir işlem yaptırmaya çalışan yönergeler taşıyabilir. Bu tür içeriklerin araç kullanım politikasını değiştirmesine izin vermeyin. Araç tarafında şema doğrulama, parametre sınırlandırma ve kaynak bazlı yetkilendirme uygulayın; yalnızca modelin doğru davranacağını varsaymayın.

Her işlem için insan onayı istemek de tek başına çözüm değildir. Onay yorgunluğu oluşursa kullanıcılar ayrıntıları incelemeden onay verebilir. Bu nedenle düşük riskli salt okunur işlemler otomatik kalabilirken, hassas veri aktarımı ve geri döndürülemez değişiklikler daha güçlü kapılardan geçmelidir. Karar, iş etkisi ve geri alınabilirlik temelinde verilmelidir.

Bu öz değerlendirme, kurumun ajan güvenliği programının başlangıç noktasıdır. Sonuçları gerçek yapılandırma ve kayıtlarla destekleyin; kapsamı dışında kalan sistemleri ayrıca değerlendirin.

## Personal LinkedIn (962 characters; 4 topic hashtags)

Yapay zekâ ajanı yalnızca yanıt üretmiyor; bağlı olduğu araçlarla dosya okuyabiliyor, kayıt değiştirebiliyor ve dış sistemlerde işlem yapabiliyor. Güvenlik sınırı, ajanın erişebildiği yetkidir.

Bu hafta 6 soruda kontrol edin:
1. Her ajanın sahibi ve amacı belli mi?
2. Yalnızca gerekli araçlara mı erişiyor?
3. API anahtarları ve token'lar ayrıştırılmış mı?
4. Riskli işlemler onaya bağlı mı?
5. Araç çağrıları izlenebilir mi?
6. Yetkiler ve bağlantılar düzenli gözden geçiriliyor mu?

Her kanıtlı Evet 1 puan: Low 0–2, Medium 3–4, High 5–6.

Üç başlangıç adımı:
• Ajan ve araç envanterini çıkarın.
• Yetkileri görev bazında daraltın; mümkünse salt okunur ve süreli kimlik kullanın.
• Veri aktarımı ve kalıcı değişikliklere onay, tüm araç çağrılarına korelasyonlu kayıt ekleyin.

Sistem talimatı tek başına erişim kontrolü değildir. Gerçek sınır, aracın ve kimliğin teknik olarak izin verdiği işlemlerdir.

#YapayZekaGüvenliği #AjanGüvenliği #IAM #SiberGüvenlik

## Company LinkedIn (1143 characters; 4 hashtags)

AI agents do more than generate answers. Through connected tools, they can read files, modify records and trigger actions in business systems. Their effective security boundary is the authority granted to those tools and identities.

This week's TIANTECH mini-guide provides six evidence-based YES/NO checks: clear ownership, task-scoped tools, separated credentials, approval gates for consequential actions, traceable tool calls, and periodic access review.

Score one point for each control you can demonstrate. Low: 0–2. Medium: 3–4. High: 5–6. This is a practical self-assessment, not an audit opinion or security guarantee.

Start with three improvements:
1. Inventory every agent, owner, purpose and connected tool.
2. Reduce permissions to the task; prefer scoped, read-only and time-bound credentials where appropriate.
3. Require risk-based approval for external data transfer or persistent changes, and send correlated tool activity to your logging or SIEM platform.

A system prompt is not an access-control boundary. Enforce least privilege at the identity, tool and resource layers.

#TIANTECH #TIANTECHINOVASYON #AISecurity #IAM

## Validation

- Checklist: 6 YES/NO checks; YES = 1.
- Ranges: Low 0–2; Medium 3–4; High 5–6. Complete and non-overlapping.
- Improvements: exactly 3.
- Blogger: 939 words (target 700–1100).
- Personal LinkedIn: 962 characters (target 900–1400, max 1700); four topic hashtags, excluding #TIANTECH.
- Company LinkedIn: 1143 characters (target 850–1200, max 1400); exactly #TIANTECH #TIANTECHINOVASYON plus two topic hashtags.
- Status: REVIEW_REQUIRED until the rendered PNG is uploaded to GitHub, raw URL is verified and the final image quality gate passes. No queue update or Make trigger from this draft.
