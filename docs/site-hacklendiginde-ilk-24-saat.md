# Siteniz hacklendiğinde ilk 24 saat: adım adım

Müşteriniz "sitenize girince bahis sitesine gittim" diye yazdı, Google arama sonuçlarında hiç yazmadığınız ilaç başlıkları çıkıyor ya da barındırma firmanız "hesabınızdan toplu e-posta gidiyor" uyarısı gönderdi. Böyle bir sabah çoğu site sahibinin ilk refleksi her şeyi silip yeniden kurmak olur. Bu yazı, o ilk günü saat saat nasıl geçireceğinizi anlatıyor: neyi önce yapmalı, neye dokunmamalı, kime haber vermeli.

Hedef okur teknik ekibi olmayan site sahibi, küçük işletme ve haber sitesi editörüdür. Her adımı kendiniz yapmak zorunda değilsiniz; ama sırayı bilirseniz yardım aldığınız kişiyle doğru konuşursunuz.

## 0–1. saat: durumu dondurun

**1. Gerçekten saldırı mı, emin olun.** Siteyi kendi telefonunuzdan, mobil veriyle ve gizli sekmede açın. Bazı zararlı kodlar yalnız arama motorundan gelen ziyaretçiye ya da yalnız mobil cihaza farklı sayfa gösterir; yönetici olarak giriş yapmış hâlinizle bakarsanız hiçbir şey görmeyebilirsiniz. Google Search Console kullanıyorsanız "Güvenlik sorunları" raporuna bakın; Google bir sorun bulduysa orada örnek adreslerle yazar.

**2. Ekran görüntüsü ve not alın.** Ne gördünüz, saat kaçta, hangi adreste, kim bildirdi? Bu notlar hem giriş yolunu bulurken hem de kişisel veri ihlali bildirimi gerekirse işinize yarar.

**3. Hiçbir şeyi silmeyin.** Şüpheli dosyayı silmek ilk anda rahatlatır ama saldırganın nereden girdiğine dair izi de götürür. Giriş yolu kapanmazsa aynı kod birkaç gün içinde geri gelir.

**4. Barındırma firmanıza haber verin.** Çoğu firmanın bu durum için bir süreci vardır: hesabı geçici olarak kısıtlayabilir, sunucu günlüklerini (erişim kayıtlarını) saklayabilir, size dosya taraması sunabilir. Günlükler belirli bir süre sonra kendiliğinden silinir; ilk gün istemek önemlidir.

## 1–3. saat: kopya alın, kapıları kapatın

**5. Mevcut hâlin kopyasını alın.** Dosyalar, veritabanı ve erişebildiğiniz bütün günlükler. Bu kopya temiz yedek değildir; inceleme içindir. Ayrı bir yere, "olay kopyası" adıyla ve tarihiyle saklayın, asla siteye geri yüklemeyin.

**6. Ziyaretçiyi koruyun.** Site ziyaretçiyi zararlı bir yere yönlendiriyor ya da form üzerinden bilgi topluyorsa siteyi geçici olarak bakım sayfasına almak ziyaretçiye verilecek zararı durdurur. Bakım sayfası, "siteyi kapattık, sorun bitti" demek değildir; inceleme sürerken kullanılacak bir perdedir.

**7. Bütün parolaları değiştirin — temiz bir cihazdan.** Yönetim paneli, barındırma hesabı, dosya aktarım hesapları, veritabanı, alan adı firması, e-posta hesapları, ödeme ve kargo entegrasyonlarının anahtarları. Parolayı çalan şey sizin bilgisayarınızdaki bir zararlı yazılım olabilir; o yüzden değişikliği güvendiğiniz başka bir cihazdan yapın. Her hesap için ayrı parola kullanın ve açabildiğiniz her yerde iki adımlı doğrulamayı açın.

**8. Açık oturumları kapatın.** Parola değişikliği her sistemde eski oturumları düşürmez. Yönetim panelinde "tüm oturumlardan çıkış" seçeneği varsa kullanın; yoksa oturum anahtarlarının yenilenmesini yardım aldığınız kişiden isteyin.

**9. Yönetici hesaplarını sayın.** Tanımadığınız, son günlerde açılmış ya da yetkisi yükseltilmiş hesap var mı? Böyle bir hesabı silmeden önce adını, açılış tarihini ve e-posta adresini not edin.

## 3–8. saat: giriş yolunu bulun

Temizlikten önce bu soruya cevap aramak işin en önemli kısmıdır. Sık rastlanan giriş yolları şunlardır:

- **Güncellenmemiş eklenti, tema ya da yazılım sürümü.** Bilinen ve yaygın istismar edilen açıklar için kamuya açık listeler vardır; yazılımınızın sürümünü bu listelerle karşılaştırın.
- **Çalınmış ya da tahmin edilmiş parola.** Aynı parolanın başka bir sitede de kullanılmış olması en sık nedenlerden biridir.
- **Dosya yükleme alanı.** Resim yükleme formundan resim gibi görünen bir betik yüklenmiş olabilir.
- **Eski, unutulmuş kopya.** "Deneme", "eski", "yedek" adlı alt klasörde duran ve hiç güncellenmeyen eski bir site kopyası.
- **Ortak hesap.** Ayrılan bir çalışan ya da eski bir hizmet sağlayıcının hâlâ açık duran erişimi.

Bakılacak yerler:

**10. Son değişen dosyalar.** Saldırının fark edildiği günden geriye doğru son değişen dosyaları listeleyin. Yükleme klasörlerinde resim yerine çalıştırılabilir dosya olması açık bir işarettir.

**11. Erişim günlükleri.** Şüpheli dosyaya ilk istek ne zaman, hangi adresten geldi? O saatten hemen önce hangi sayfaya istek atılmış? Giriş yolu çoğu zaman bu iki satırın arasındadır.

**12. Veritabanı.** Yalnız dosyalar değil, içerik de değiştirilmiş olabilir: yazıların altına gizli bağlantı eklenmesi, ayarlar tablosuna yönlendirme adresi yazılması, yeni yönetici kaydı. Son eklenen ve son değişen kayıtlara bakın.

**13. Zamanlanmış görevler ve e-posta yönlendirmeleri.** Saldırganlar temizlikten sonra geri dönebilmek için zamanlanmış görev ya da e-postanızı kendilerine kopyalayan bir yönlendirme kuralı bırakabilir. Barındırma panelinizde ve e-posta hesabınızda bu iki ayarı kontrol edin.

## 8–16. saat: temizleyin ya da temiz yedeğe dönün

**14. Temiz yedeği seçin.** Saldırının başladığı tarihi bulduysanız ondan önceki bir yedeği seçin. Tarihi bilmiyorsanız "en son yedek" temiz değildir; zararlı kod haftalarca sessiz kalmış olabilir.

**15. Yedeği yükledikten sonra açığı kapatın, sonra siteyi açın.** Yedek, açığın olduğu eski yazılımı da geri getirir. Sıra şudur: yedeği yükle, yazılımı ve eklentileri güncelle, kullanılmayanları kaldır, parolaları yeniden kontrol et, sonra perdeyi kaldır.

**16. Yedek yoksa ya da çok eskiyse** temizliği yazılımı bilen birine yaptırın. Yalnız görünen zararlı dosyaları silmek yetmez; yazılımın çekirdek dosyalarını resmî kaynaktan temiz olarak yeniden yüklemek, içerik ve yüklenen dosyaları tek tek gözden geçirmek gerekir.

**17. Temizlikten sonra yeniden deneyin.** Siteyi yine telefondan, gizli sekmede, arama sonucundan tıklayarak açın. Arama motoru ziyaretçisine farklı sayfa gösteren zararlıları bu yolla görürsünüz.

## 16–24. saat: bildirimler ve kapanış

**18. Kişisel veri etkilendi mi?** Üye bilgileri, sipariş kayıtları, form gönderimleri saldırganın erişebildiği yerdeyse bu bir kişisel veri ihlali olabilir. Kişisel Verileri Koruma Kurulu, ihlalin Kurula ve ilgili kişilere en kısa sürede ve en geç 72 saat içinde bildirilmesine karar vermiştir. Bu süre ihlali öğrendiğiniz andan itibaren işler; ilk 24 saat içinde bir hukukçuyla bu soruyu konuşmaya başlamak gerekir.

**19. Arama motoruna haber verin.** Google, Search Console'da sitenizi "saldırıya uğramış" olarak işaretlediyse temizlikten sonra aynı rapordan inceleme isteyebilirsiniz. İstekte ne bulduğunuzu, neyi temizlediğinizi ve açığı nasıl kapattığınızı kısa ve açık yazın.

**20. Müşterilere ne söyleyeceğinizi belirleyin.** Ziyaretçiler zararlı bir sayfaya yönlendirildiyse ya da e-postalarınızdan sahte ileti gittiyse sessiz kalmak güveni daha çok zedeler. Kısa ve dürüst bir duyuru yeterlidir: ne oldu, ne zaman fark edildi, ne yapıldı, ziyaretçinin yapması gereken bir şey var mı.

**21. Olay notunu tamamlayın.** Tarih, ne görüldü, giriş yolu, yapılanlar, değişen parolalar, kimlere bildirim yapıldı. Bu not hem bir sonraki olayda zaman kazandırır hem de "gerekli tedbirler alındı mı" sorusuna verilecek cevabın parçasıdır.

## Bu günü yaşamamak için

Hacklenen sitelerin büyük kısmında şu üç şeyden biri eksiktir: güncel yazılım, her hesapta ayrı parola ve iki adımlı doğrulama, geri yüklemesi denenmiş yedek. Olaydan sonraki hafta bu üçünü düzene sokmak, bir sonraki "ilk 24 saat"i büyük olasılıkla önler.

## Kontrol listesi

- [ ] Site mobil veriyle ve gizli sekmede kontrol edildi, Search Console "Güvenlik sorunları" raporuna bakıldı
- [ ] Ekran görüntüsü ve saatli not alındı
- [ ] Barındırma firmasına haber verildi, günlüklerin saklanması istendi
- [ ] Mevcut hâlin "olay kopyası" alındı (geri yüklenmeyecek)
- [ ] Gerekirse site bakım sayfasına alındı
- [ ] Bütün parolalar temiz bir cihazdan değiştirildi, iki adımlı doğrulama açıldı
- [ ] Açık oturumlar kapatıldı, yönetici hesapları sayıldı
- [ ] Son değişen dosyalar, yükleme klasörleri ve erişim günlükleri incelendi
- [ ] Veritabanında yeni yönetici, gizli bağlantı ve yönlendirme ayarı arandı
- [ ] Zamanlanmış görevler ve e-posta yönlendirme kuralları kontrol edildi
- [ ] Giriş yolu bulundu ve kapatıldı
- [ ] Saldırı öncesi tarihli yedek yüklendi ya da temizlik yapıldı; yazılım güncellendi
- [ ] Site temizlikten sonra arama sonucundan tıklanarak yeniden denendi
- [ ] Kişisel veri etkisi değerlendirildi (72 saat sınırı)
- [ ] Gerekirse Search Console'dan inceleme istendi
- [ ] Müşterilere kısa duyuru yapıldı, olay notu tamamlandı

## Resmî kaynaklar

- **Search Console Yardımı — Güvenlik sorunları raporu** — https://support.google.com/webmasters/answer/9044101?hl=tr
- **web.dev — Yardım edin, sanırım saldırıya uğradım** — https://support.google.com/webmasters/answer/2600725?hl=tr
- **Google Arama Merkezi — Sitenizde kötüye kullanımı önleme** — https://developers.google.com/search/docs/monitor-debug/security?hl=tr
- **Kişisel Verileri Koruma Kurumu** — https://www.kvkk.gov.tr
- **USOM — Ulusal Siber Olaylara Müdahale Merkezi** — https://www.usom.gov.tr
- **CISA — Bilinen istismar edilen açıklar kataloğu** — https://www.cisa.gov/known-exploited-vulnerabilities-catalog

*Bu yazı eğitim amaçlıdır, hukuki görüş değildir. Kişisel veri ihlali bildirimi için bir hukukçuya danışın.*

---

*Hazırlayan: AlestaSoft*
