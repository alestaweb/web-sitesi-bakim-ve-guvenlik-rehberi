# Yönetici hesapları ve yetki temizliği: site sahipleri için 12 sık hata

Bir sitenin yönetim paneline giren kişi, sitenin içeriğini değiştirebilir, müşteri verisini görebilir, bazen de siteyi tamamen silebilir. Buna rağmen kimin hangi yetkiyle girebildiği çoğu işletmede yazılı değildir. Hesaplar ilk kurulumda açılır, sonra kimse bakmaz. Bir çalışan ayrılır, bir ajans değişir, bir stajyer geçici olarak yönetici yapılır ve bu hesaplar yıllarca açık kalır.

Bu yazı, site sahibinin ve onunla çalışan geliştiricinin kendi sitesinde yapabileceği hesap temizliğini anlatıyor. Teknik bilgi gerektirmeyen kısmı ağırlıklı. Amaç, "bu siteye şu an kimler girebiliyor?" sorusuna bir dakikada cevap verebilmek.

## Neden önemli

Saldırıların önemli bir kısmı karmaşık açıklarla değil, unutulmuş bir hesabın, tekrar kullanılan bir parolanın ya da gereğinden geniş verilmiş bir yetkinin kullanılmasıyla olur. OWASP, bozuk erişim denetimini web uygulamalarındaki en sık görülen risk grubunun başına koyuyor. Yani sorun çoğu zaman yazılımda değil, kimin neye erişebildiğinde.

## 12 sık hata

### 1. Kimlerin yönetici olduğunu bilmemek

Panelde kullanıcı listesini en son ne zaman açtınız? Listede tanımadığınız ya da artık çalışmayan biri varsa, sorun şimdiden var demektir. Listeyi yılda en az iki kez, her ekip değişikliğinden sonra da ayrıca kontrol edin.

### 2. Ayrılan kişinin hesabını kapatmamak

İşten ayrılan çalışan, sözleşmesi biten freelance geliştirici ya da değişen ajans için hesap kapatma işi, çıkış listesinin bir maddesi olmalı. Hesabı silmek yerine önce devre dışı bırakmak, o kişinin yazdığı içeriklerin kaybolmasını önler.

### 3. Ortak hesap kullanmak

"Herkes aynı yönetici hesabıyla giriyor" düzeninde bir değişikliği kimin yaptığı bilinmez. Biri ayrıldığında parolayı değiştirmek de herkesi etkiler, o yüzden çoğu zaman değiştirilmez. Her kişiye kendi hesabı verilmeli.

### 4. Herkese yönetici yetkisi vermek

İçerik giren birinin eklenti kurması, kullanıcı silmesi ya da ayarları değiştirmesi gerekmez. Çoğu panelde editör, yazar, moderatör gibi daha dar roller vardır. Kural basit: kişi işini yapmak için gereken en az yetkiyle başlar, ihtiyaç doğarsa artırılır.

### 5. Geçici yetkiyi geri almamak

"Bu hafta şu işi yapsın, yönetici yapalım" denir ve iş bittikten sonra yetki unutulur. Geçici yetki verirken takvime bitiş tarihi yazın. Tarih gelince ya yetkiyi alın ya da kalıcı olmasının gerekçesini kaydedin.

### 6. Varsayılan ya da tahmin edilebilir kullanıcı adı bırakmak

Kurulumdan kalan "admin" gibi kullanıcı adı, saldırgana işin yarısını verir. Parola tahmin denemeleri önce bu adlarla başlar. Yönetici hesabının adını sıradan bir ad yapmayın, mümkünse kişiye özel bir ad kullanın.

### 7. Parolayı tekrar kullanmak

Başka bir sitedeki parola sızdığında, aynı parolayı kullanan yönetici hesabı da tehlikeye girer. Her hesap için ayrı ve uzun bir parola gerekir. Bunu akılda tutmak mümkün olmadığından bir parola yöneticisi kullanmak en pratik yoldur. CISA'nın güçlü parola rehberi, uzunluğun karmaşıklıktan daha önemli olduğunu vurguluyor.

### 8. İki adımlı doğrulamayı yalnızca "isteyene" bırakmak

İki adımlı doğrulama, parola sızsa bile girişi engelleyen en etkili ek önlemdir. Yönetici ve editör hesaplarında zorunlu olmalı, "isteyen açsın" bırakılmamalı. Mümkünse SMS yerine kimlik doğrulama uygulaması ya da donanım anahtarı tercih edilir. Kurtarma kodlarını ise bilgisayarda değil, güvenli bir yerde saklayın.

### 9. Parolayı e-posta, mesaj ya da dosya içinde göndermek

Parola yazışmada bir kez geçtiyse orada kalır. Geliştiriciye erişim vermek gerektiğinde parola paylaşmak yerine, kişiye kendi hesabını açın. Bu mümkün değilse parolayı paylaşımdan sonra hemen değiştirin.

### 10. Sitenin dışındaki hesapları unutmak

Yönetim paneli tek giriş kapısı değildir. Barındırma paneli, alan adı hesabı, e-posta yönetimi, dosya aktarım erişimi, veritabanı yönetimi, Google Search Console ve Analytics, reklam hesapları ve sosyal medya sayfaları da aynı listeye girer. Alan adı hesabının tek kişinin kişisel e-postasına bağlı olması çok sık görülen bir risktir; o kişi ayrıldığında alan adının kontrolü de gider.

### 11. Girişleri ve yetki değişikliklerini izlememek

Yönetici hesabıyla gece yarısı yapılan bir giriş ya da yeni açılmış bir yönetici hesabı, görülmesi gereken bir işaret. Panel giriş kaydı tutuyorsa açın, tutmuyorsa barındırma tarafındaki erişim kayıtlarına bakın. Yeni yönetici eklendiğinde e-posta bildirimi gelmesini sağlayın.

### 12. Kurtarma e-postasını ve telefon numarasını güncel tutmamak

Parola sıfırlama bağlantısı, eski bir e-postaya ya da kullanılmayan bir numaraya gidiyorsa, hesabı ya kendiniz geri alamazsınız ya da sıfırlama bağlantısını bir başkası alır. Kurtarma bilgileri her hesap denetiminde kontrol edilir.

## Üç aylık hesap denetimi

1. Her sistem için kullanıcı listesini açın: panel, barındırma, alan adı, e-posta, analiz ve arama konsolu.
2. Her kullanıcı için "bu kişi hâlâ çalışıyor mu, bu yetkiye gerçekten ihtiyacı var mı?" diye sorun.
3. İhtiyacı olmayanın hesabını devre dışı bırakın, yetkisi fazla olanı düşürün.
4. Ortak hesap varsa kişisel hesaplara bölün ve ortak hesabı kapatın.
5. İki adımlı doğrulamanın herkeste açık olduğunu doğrulayın.
6. Kurtarma e-postası ve telefon bilgilerini kontrol edin.
7. Sonucu tarihiyle birlikte kısa bir notla kaydedin: kim baktı, ne değişti.

## Kontrol listesi

- Yönetici listesi güncel ve her kişinin adı biliniyor.
- Ayrılan herkesin hesabı kapatıldı.
- Ortak hesap yok.
- Her kişi yalnızca işi için gereken yetkiye sahip.
- Geçici yetkilerin bitiş tarihi var.
- Varsayılan kullanıcı adı kullanılmıyor.
- Her hesapta ayrı ve uzun bir parola var.
- Yönetici ve editör hesaplarında iki adımlı doğrulama zorunlu.
- Alan adı, barındırma ve e-posta hesapları kurumsal bir adrese bağlı.
- Giriş kayıtları ve yeni yönetici bildirimi açık.
- Kurtarma e-postası ve telefonu güncel.
- Üç aylık denetim takvimde.

## Kaynaklar

- OWASP Top 10, Bozuk Erişim Denetimi: https://owasp.org/Top10/A01_2021-Broken_Access_Control/
- OWASP Yetkilendirme Kontrol Listesi: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- CISA, güçlü parolalar: https://www.cisa.gov/secure-our-world/use-strong-passwords
- CISA, çok adımlı doğrulama: https://www.cisa.gov/secure-our-world/turn-mfa

Bu yazı eğitim amaçlıdır; her sitenin yapısı farklıdır, kendi sisteminize uyarlayın.

Hazırlayan: AlestaSoft
