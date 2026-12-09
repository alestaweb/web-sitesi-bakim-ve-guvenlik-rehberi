# İletişim formuna gelen spam: işe yarayan yöntemler ve 12 sık hata

Sitenize iletişim formu koydunuz, ilk haftalar birkaç gerçek mesaj geldi. Sonra bir sabah gelen kutusunda yüzlerce anlamsız mesaj buldunuz: yabancı dilde reklamlar, bağlantı dolu metinler, aynı cümlenin farklı adlarla tekrarı. Asıl sorun sinir bozucu olması değil. Gerçek bir müşterinin teklif isteği bu yığının içinde kayboluyor ve siz onu hiç görmüyorsunuz.

Bu yazı, site sahibinin ya da siteyi yöneten kişinin form spam'ini nasıl azaltacağını, hangi yöntemin neye yaradığını ve en sık yapılan hataları anlatıyor. Teknik ayrıntıya girmeden, geliştiricinizle konuşurken neyi isteyeceğinizi bilmeniz için yazıldı.

## Spam neden geliyor?

Formunuzu kimse elle bulmuyor. Botlar interneti tarayıp "form" gördükleri her sayfayı doldurur. Amaçları genellikle şunlardan biridir:

- Bağlantı yaymak: mesajın bir yerde yayımlanacağını ya da arama motoruna sızacağını umarlar.
- E-posta adresinizi doğrulamak: cevap gelirse adres "canlı" diye listelere eklenir.
- Formu başkasına saldırı aracı yapmak: form, girilen adrese otomatik "mesajınız alındı" e-postası gönderiyorsa, botlar başkalarının adresini yazıp sizin sitenizi istenmeyen e-posta gönderen bir makineye çevirir.
- Zayıf nokta aramak: alanlara garip karakterler yazıp formun nasıl tepki verdiğine bakarlar.

OWASP'ın otomatik tehditler listesinde "Spamming" ayrı bir başlık olarak geçer. Yani bu kişisel bir saldırı değil, açık olan her formun yaşadığı sıradan bir durumdur.

## Yöntemler: hangisi ne işe yarar?

Tek bir yöntem her şeyi çözmez. Katmanlı düşünmek gerekir: ucuz ve görünmez önlemler önce, ziyaretçiyi uğraştıran önlemler en sonda.

### 1. Görünmez tuzak alan

Formda insanların görmediği, botların ise doldurduğu bir alan bulunur. Bu alan doluysa mesaj sessizce atılır. Ziyaretçiye hiçbir yük getirmez, basit botların çoğunu durdurur. Dikkat: alan ekran okuyuculardan da gizlenmeli, yoksa görme engelli bir ziyaretçi onu doldurup mesajını kaybedebilir.

### 2. Süre kontrolü

İnsan bir formu birkaç saniyede dolduramaz; botlar ise sayfa açıldığı anda gönderir. Sayfanın açılışı ile gönderim arasında çok kısa süre geçmişse mesaj şüpheli sayılır. Bu da ziyaretçiye görünmez.

### 3. Hız sınırı

Aynı kaynaktan kısa sürede çok sayıda gönderim gelirse sonrakiler bir süre kabul edilmez. Toplu saldırıyı keser, gerçek ziyaretçiyi etkilemez. Sınırı çok sıkı koymayın: aynı ofisten birkaç kişinin yazması mümkündür.

### 4. İçerik süzgeci

Mesajda çok sayıda bağlantı varsa, formun beklenmedik bir dilde doldurulduğu açıksa, ad alanına bağlantı yazılmışsa mesaj "şüpheli" klasörüne alınır. Burada kural silmek değil ayırmaktır: şüpheli mesajlar haftada bir gözden geçirilir.

### 5. Doğrulama testi (bulmaca, kutucuk, resim seçme)

En bilinen yöntem budur ama en son düşünülmesi gereken de budur. W3C'nin bu konudaki notu, görsel ve işitsel doğrulama testlerinin engelli kullanıcılar için ciddi bir engel olduğunu açıkça anlatır. Bulmaca kullanacaksanız, ziyaretçiyi uğraştırmayan, arka planda puan veren türleri tercih edin ve test başarısız olduğunda ziyaretçiye başka bir yol (telefon, e-posta adresi) gösterin.

### 6. Otomatik cevabı sınırlamak

"Mesajınız alındı" e-postası, botların sizi başkalarına spam göndermek için kullandığı yerdir. Otomatik cevapta ziyaretçinin yazdığı metni tekrar etmeyin, bağlantı koymayın. Mümkünse otomatik cevabı tamamen kaldırıp ekranda "mesajınız alındı" yazısı göstermek yeterlidir.

## 12 sık hata

1. **Spam'i yalnız e-posta süzgecine bırakmak.** Mesajlar gelen kutusuna düşmese bile form çalışmaya devam eder, kayıtlar birikir ve gerçek mesajlar süzgece takılabilir. Sorun formda çözülmeli.
2. **Şüpheli mesajları doğrudan silmek.** Hiçbir süzgeç kusursuz değildir. Gerçek bir müşteri, mesajına bir bağlantı eklediği için kaybolabilir. Silmek yerine ayrı klasöre alın.
3. **Tuzak alanı yalnız renkle gizlemek.** Yazı rengini zemin rengiyle aynı yapmak ekran okuyucuyu kandırmaz. Gizleme hem görsel hem yardımcı teknolojiler için yapılmalı.
4. **Bulmacayı ilk ve tek önlem yapmak.** Ziyaretçiyi her seferinde uğraştırır, bazı ziyaretçileri tamamen dışarıda bırakır, gelişmiş botları da durdurmaz.
5. **Formu çalışmaz hâle getiren bir önlemi denememek.** Yeni bir önlem eklendikten sonra formu telefondan, farklı bir tarayıcıdan ve klavyeyle doldurup gönderin. Birçok site haftalarca mesaj almadığını "sakin dönem" sanır.
6. **Hata mesajında ne olduğunu söylememek.** "Gönderim başarısız" yazısı ziyaretçiye ne yapacağını söylemez. "Mesajınız gönderilemedi, lütfen birkaç dakika sonra tekrar deneyin ya da şu adrese yazın" gibi bir yol gösterin.
7. **Otomatik cevaba ziyaretçinin metnini koymak.** Botlar bu alana reklam yazıp sizin adınıza başkalarına gönderir. Alan adınızın itibarı düşer, sizin gerçek e-postalarınız da spam klasörüne gitmeye başlar.
8. **Formdan gelen e-postayı ziyaretçinin adresinden göndermek.** Form mesajı, ziyaretçinin adresi "gönderen" yapılarak iletilirse çoğu e-posta sağlayıcısı bunu sahte gönderim sayar. Gönderen sizin alan adınızdaki bir adres olmalı, ziyaretçinin adresi "yanıtla" alanına yazılmalı.
9. **Gereğinden fazla alan istemek.** Her yeni alan botları durdurmaz ama gerçek ziyaretçinin vazgeçme ihtimalini artırır. Ad, iletişim bilgisi ve mesaj çoğu iş için yeterlidir.
10. **Kişisel verileri süresiz saklamak.** Spam olsun olmasın formdan gelen her kayıt ad, e-posta, telefon gibi veriler taşır. Ne kadar saklanacağı belirlenmeli, süresi dolan ve spam olduğu kesin kayıtlar düzenli silinmeli. Aydınlatma metni de formun yanında olmalı.
11. **Aynı formu her sayfaya koymak.** Formun bulunduğu her sayfa botların bir giriş kapısıdır. Tek bir iletişim sayfası, takip ve süzme açısından daha kolaydır.
12. **Kimin bakacağını belirlememek.** Şüpheli klasörü, form bildirimlerinin gittiği adres, formun çalıştığının aylık kontrolü. Bunların sahibi belli değilse hiçbiri yapılmaz.

## Geliştiricinize sorabileceğiniz sorular

- Formda görünmez tuzak alan ve süre kontrolü var mı? Tuzak alan ekran okuyuculardan da gizli mi?
- Aynı kaynaktan gelen gönderimlere sınır uygulanıyor mu?
- Şüpheli mesajlar siliniyor mu, ayrı bir yere mi alınıyor? Ben onlara nereden bakabilirim?
- Form e-postası hangi adresten gönderiliyor? Ziyaretçinin adresi "yanıtla" alanında mı?
- Otomatik cevap var mı, içinde ziyaretçinin yazdığı bir şey geçiyor mu?
- Doğrulama testi kullanılıyorsa, test başarısız olan ziyaretçiye başka bir iletişim yolu gösteriliyor mu?
- Formdan gelen kayıtlar nerede ve ne kadar süre saklanıyor?

## Kontrol listesi

- [ ] Form telefondan, bilgisayardan ve yalnız klavyeyle doldurulup gönderildi, mesaj ulaştı.
- [ ] Görünmez tuzak alan var ve ekran okuyuculardan da gizli.
- [ ] Çok hızlı gönderilen formlar şüpheli sayılıyor.
- [ ] Aynı kaynaktan gelen toplu gönderimlere sınır var.
- [ ] Şüpheli mesajlar silinmiyor, ayrı bir yere alınıyor ve haftada bir bakılıyor.
- [ ] Doğrulama testi yalnız gerekirse ve arka planda çalışan türden kullanılıyor.
- [ ] Test başarısız olan ziyaretçiye başka bir iletişim yolu gösteriliyor.
- [ ] Otomatik cevapta ziyaretçinin metni ve bağlantı yok.
- [ ] Form e-postası sizin alan adınızdan gönderiliyor, ziyaretçinin adresi "yanıtla" alanında.
- [ ] Hata mesajları ziyaretçiye ne yapacağını söylüyor.
- [ ] Formdaki alan sayısı gerçekten gerekli olanlarla sınırlı.
- [ ] Formun yanında aydınlatma metni var, kayıtların saklama süresi belli.
- [ ] Formun çalıştığı ayda bir deneniyor ve bunun kimin işi olduğu belli.

## Resmî ve açık kaynaklar

- OWASP — Automated Threats to Web Applications: https://owasp.org/www-project-automated-threats-to-web-applications/
- W3C — Inaccessibility of CAPTCHA: https://www.w3.org/TR/turingtest/
- W3C WAI — WCAG 2.2, Erişilebilir Kimlik Doğrulama (3.3.8): https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html
- OWASP — Input Validation Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
- MDN — Client-side form validation: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation

---

*Hazırlayan: AlestaSoft*
