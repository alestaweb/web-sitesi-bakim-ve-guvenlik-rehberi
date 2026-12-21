# Sitenizdeki dosya yükleme alanları: 12 sık hata ve doğrusu

Bir sitede dosya yüklenebilen her yer, dışarıdan içeri açılmış bir kapıdır. İletişim formundaki "dosya ekle" düğmesi, iş başvurusundaki CV alanı, üyelerin profil fotoğrafı, yönetim ekranındaki görsel yükleme... Hepsi aynı soruyu sorar: gelen şeyin gerçekten istediğiniz dosya olduğundan nasıl emin olacaksınız?

Bu yazı, kendi sitesini ya da müşterisinin sitesini yöneten kişiler için yazıldı. Kod içermez; ne kontrol edeceğinizi ve geliştiricinize ne soracağınızı anlatır. Çerçeve, OWASP'ın dosya yükleme güvenliği rehberine dayanır.

## Ne ters gidebilir

- Zararlı dosya sunucuda çalıştırılabilir. Yüklenen bir betik dosyası site yazılımı tarafından çalıştırılırsa saldırgan siteyi ele geçirebilir.
- Depolama dolabilir. Çok büyük dosyalar ya da sıkıştırıldığında küçük, açıldığında devasa olan arşivler diski doldurup siteyi durdurabilir.
- Mevcut bir dosyanın üzerine yazılabilir.
- Yüklenen dosya herkese açıksa, içindeki etkin içerik ziyaretçilerinizi etkileyebilir.
- Siz, istemeden, yasa dışı ya da kişisel veri içeren dosyaların barındırıcısı olabilirsiniz.

Tek bir önlem yetmez. OWASP'ın da vurguladığı gibi amaç, birkaç önlemi üst üste koymaktır.

## 12 sık hata

**1. Her dosya türüne izin vermek.** Önce şunu yazın: bu alanda hangi türler gerekli? Fotoğraf alanına yalnız görsel, CV alanına yalnız PDF ve Word. İzin verilenler listesi, yasaklılar listesinden çok daha güvenlidir; çünkü yasaklı listede hep bir türü unutursunuz.

**2. Yalnız yasaklı uzantı listesine güvenmek.** "Şu uzantılar olmasın" yaklaşımı zayıftır. Aynı yorumlayıcıya bağlanan alternatif uzantılar, büyük-küçük harf oyunları ve çift uzantılar (örneğin görsel gibi görünen ama sonunda başka bir uzantı taşıyan adlar) bu listeleri aşar.

**3. Yalnız dosya adındaki uzantıya bakmak.** Uzantıyı kullanıcı belirler; dosyanın içeriği başka bir şey olabilir. Sunucu tarafında içeriğin gerçekten beyan edilen türde olup olmadığı da kontrol edilmelidir.

**4. Tarayıcının bildirdiği içerik türüne güvenmek.** Yükleme sırasında tarayıcının gönderdiği tür bilgisi, istek elle hazırlanarak kolayca değiştirilebilir. Tek başına kanıt sayılmaz.

**5. Kullanıcının verdiği dosya adını olduğu gibi saklamak.** Adı uygulama kendisi üretmelidir. Kullanıcı adı; özel karakterler, çok uzun adlar, üst klasöre çıkan yol parçaları ve aynı adlı dosyanın üzerine yazma riski taşır. Gerekirse özgün ad ayrıca veritabanında tutulur ve yalnız ekranda gösterilir.

**6. Boyut sınırı koymamak.** Hem tek dosya için hem toplam depolama için sınır olmalı. Sınır yalnızca sayfadaki bir uyarı metni değil, sunucu tarafında zorlanan bir kural olmalı.

**7. Yüklenen dosyaları çalıştırılabilir bir klasörde tutmak.** Dosyalar, site yazılımının kod olarak yorumlayacağı bir yerde durmamalı. Mümkünse site klasörünün dışında ya da ayrı bir depolama alanında saklanır. Yükleme klasöründe betik çalıştırmanın kapalı olduğunu hosting sağlayıcınıza ya da geliştiricinize bir kez sorun.

**8. Herkesin yükleme yapabilmesine izin vermek.** Gerçekten gerekmiyorsa, yükleme yalnız giriş yapmış ve yetkili kullanıcılara açık olmalı. Herkese açık formlarda ek koruma olarak sınırlama ve bot doğrulaması düşünülmelidir.

**9. Kişisel veri içeren dosyaları herkese açık adrese koymak.** Kimlik fotokopisi, CV, fatura gibi dosyalar tahmin edilebilir bir adreste durmamalı. İndirme, kullanıcıyı kontrol eden bir adımdan geçmeli. KVKK açısından bu dosyaların ne kadar süre saklanacağı da önceden belirlenmelidir.

**10. Görselleri işlemeden olduğu gibi sunmak.** Görselin yeniden kaydedilmesi (yeniden boyutlandırma ve yeniden kodlama), içine gömülmüş gereksiz bilgiyi büyük ölçüde temizler. Konum bilgisi gibi gizli üst veriler de ayıklanmış olur.

**11. Virüs taraması ve güncel kütüphane düşünmemek.** Yüklenen dosyaları tarayan bir hizmet varsa kullanın. Görsel ya da belge işleyen kütüphaneler eskirse, işlenen dosya üzerinden açık oluşabilir; bu bileşenler de güncelleme listenizde olmalı.

**12. Yükleme klasörünü hiç izlememek.** Beklenmedik bir uzantı, alışılmadık sayıda yeni dosya ya da gece yarısı oluşan dosyalar, sorunun ilk işaretidir. Klasörü ara sıra gözden geçirin ya da değişiklik uyarısı kurdurun.

## Çalışan bir düzen nasıl görünür

Doğru kurulmuş bir yükleme alanında şu olur: kullanıcı dosyayı seçer; sunucu izin verilen türler listesine bakar, içeriği doğrular, boyutu kontrol eder, dosyaya kendi ürettiği bir ad verir, çalıştırılamayan bir yere kaydeder. Gösterirken de doğrudan klasör adresi yerine uygulamanın kendi indirme adımını kullanır.

## Kontrol listesi

- [ ] Her yükleme alanı için izin verilen dosya türleri yazılı mı?
- [ ] Uzantı ve içerik birlikte, sunucu tarafında mı kontrol ediliyor?
- [ ] Dosya adını uygulama mı üretiyor?
- [ ] Tek dosya ve toplam boyut sınırı var mı?
- [ ] Yükleme klasöründe kod çalıştırma kapalı mı?
- [ ] Yüklemeyi kimler yapabiliyor, gerçekten gerekli mi?
- [ ] Kişisel veri içeren dosyalar herkese açık adreste mi?
- [ ] Saklama süresi belirlendi mi?
- [ ] Görseller yeniden işleniyor mu?
- [ ] Dosya işleyen kütüphaneler güncelleme listesinde mi?
- [ ] Yükleme klasörü düzenli gözden geçiriliyor mu?
- [ ] Bir sorun çıkarsa dosyaları kaldırıp sizi uyaracak bir yol var mı?

## Kaynaklar

- OWASP File Upload Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- OWASP Unrestricted File Upload: https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload
- KVKK Kurumu: https://www.kvkk.gov.tr

Bu yazı eğitim amaçlıdır, hukuki ya da teknik danışmanlık yerine geçmez.

Hazırlayan: AlestaSoft — İzmir
