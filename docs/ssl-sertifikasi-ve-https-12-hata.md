# SSL sertifikası ve HTTPS: site sahiplerinin sık yaptığı 12 hata

Adres çubuğunda "Güvenli değil" uyarısı görmek, ziyaretçinin siteden çıkması için çoğu zaman yeterlidir. Sertifika sorunlarının büyük kısmı teknik bilgi gerektirmez; unutulan yenileme, eksik yönlendirme ya da sayfada kalmış eski bir http adresi yüzünden çıkar. Bu yazıda sık görülen 12 hatayı ve doğrusunu bulacaksınız.

## Kısa bilgi: HTTPS ne sağlar?

HTTPS, tarayıcı ile site arasındaki trafiği şifreler ve ziyaretçinin gerçekten sizin sitenize bağlandığını doğrular. Bunu bir sertifika sağlar. Sertifikanın bir bitiş tarihi vardır; tarih geçince tarayıcı tam sayfa uyarı gösterir ve çoğu ziyaretçi geri döner.

## 1. Bitiş tarihini takip etmemek

En sık görülen hata budur. Ücretli sertifikalarda yılda bir, ücretsiz otomatik sertifikalarda daha sık yenileme gerekir. Örneğin Let's Encrypt varsayılan sertifikaları 90 gün geçerlidir ve proje 60 günde bir yenilemeyi önerir.

Doğrusu: Bitiş tarihini takvime yazın, 30 gün öncesine hatırlatma kurun. Otomatik yenileme kullanıyorsanız çalıştığını da kontrol edin; otomatik yenileme sessizce durabilir.

## 2. Otomatik yenilemenin çalıştığını varsaymak

Hosting değişikliği, DNS değişikliği ya da güvenlik duvarı kuralı yenileme doğrulamasını bozabilir. Sertifika sorunsuz görünür, sonra bir sabah süresi dolmuş çıkar.

Doğrusu: Her ay sertifikanın bitiş tarihine bakın. Tarih ilerlemiyorsa yenileme çalışmıyor demektir.

## 3. Alan adının yalnız bir biçimini kapsamak

Sertifika "ornek.com" için alınmış ama "www.ornek.com" kapsam dışında kalmış olabilir. Ziyaretçi www ile yazınca uyarı görür.

Doğrusu: Sertifikanın hem kök alan adını hem www biçimini hem de kullandığınız alt alan adlarını kapsadığından emin olun.

## 4. http adresini https adresine yönlendirmemek

Sertifika kurulu olsa bile eski http adresi açık kalırsa sitenizin iki kopyası yaşar. Ziyaretçi şifresiz sürümde kalabilir, arama motoru iki adresi ayrı sayfa gibi görebilir.

Doğrusu: Bütün http isteklerini kalıcı yönlendirme (301) ile https karşılığına gönderin. Yönlendirmenin tek adımda olmasına dikkat edin; http'den önce www'ye, oradan https'e giden zincirler yavaşlatır.

## 5. Karışık içerik bırakmak

Sayfa https ile açılıyor ama içindeki bir görsel, betik ya da stil dosyası http adresinden yükleniyorsa buna karışık içerik denir. Tarayıcılar iki türü ayırır: görsel, video ve ses gibi pasif içerik; betik ve stil dosyası gibi sayfanın davranışını etkileyen aktif içerik. Aktif karışık içerik çoğu tarayıcıda engellenir ve sayfanın bir kısmı çalışmaz. Pasif olanlar da kilit simgesini bozar.

Doğrusu: Sayfa kaynağında ve veritabanındaki içerikte "http://" ile başlayan kendi adreslerinizi arayıp https olarak güncelleyin. Eski haberlerdeki görsel adresleri en çok unutulan yerdir.

## 6. Canonical ve site haritasında http adresi bırakmak

Sitenizi https'e taşıdıktan sonra canonical etiketi, site haritası ve yapılandırılmış veri hâlâ http adreslerini gösteriyorsa arama motoruna çelişkili bilgi verirsiniz.

Doğrusu: Canonical, site haritası, robots dosyasındaki harita adresi ve sosyal medya paylaşım etiketlerini https olarak güncelleyin.

## 7. Search Console ve analiz araçlarını güncellememek

Taşımadan sonra https sürümü için mülk eklenmezse veriler ayrı yerlerde birikir ya da hiç görünmez.

Doğrusu: Search Console'da https sürümünü ekleyin ve site haritasını yeniden gönderin. Analiz aracında site adresi ayarını güncelleyin.

## 8. Sertifika zincirini eksik kurmak

Bazı sertifikalar ara sertifikayla birlikte kurulmalıdır. Zincir eksikse masaüstü tarayıcıda sorun görünmeyebilir, ama bazı telefonlarda ya da eski cihazlarda uyarı çıkar.

Doğrusu: Kurulumdan sonra sertifikayı bir dış denetim aracıyla test edin ve zincirin tam olduğunu doğrulayın. Telefondan da açıp bakın.

## 9. Ücretli sertifikanın daha güvenli olduğunu sanmak

Ücretli sertifikanın şifreleme gücü ücretsizden farklı olmaz. Fark; doğrulama düzeyi, garanti ve destekte olur. Bir işletme sitesi için alan adı doğrulamalı sertifika çoğu zaman yeterlidir. Önemli olan sertifikanın geçerli ve doğru kurulmuş olmasıdır.

Doğrusu: Neye ihtiyacınız olduğuna göre karar verin, ama hangisini seçerseniz seçin yenileme sorumluluğunu net bir kişiye verin.

## 10. HSTS'yi düşünmeden açmak

HSTS başlığı, tarayıcıya siteye belirli bir süre yalnız https ile bağlanmasını söyler. Süre uzun verilip sonra sertifika bozulursa ziyaretçiler uyarıyı atlayıp siteye giremez. Alt alan adlarını kapsayan seçenek de, o alt alanlardan birinde https yoksa sorun çıkarır.

Doğrusu: Önce kısa bir süreyle (birkaç gün) deneyin, her şey sorunsuzsa süreyi kademeli artırın. Alt alan adlarının tamamında https çalıştığından emin olmadan kapsama seçeneğini açmayın.

## 11. Üçüncü taraf hizmetlerin adreslerini unutmak

Ödeme sayfası, yorum eklentisi, harita ya da canlı destek gibi dışarıdan yüklenen parçalar http adresi kullanıyorsa sayfa karışık içerik hatası verir.

Doğrusu: Dışarıdan yüklenen her bileşenin https adresini kullandığından emin olun. Sağlayıcı https desteklemiyorsa o bileşeni değiştirmeyi düşünün.

## 12. Sorun çıktığında uyarıyı geçmeyi öğütlemek

Ziyaretçiye ya da müşterinize "uyarıyı kabul edip devam edin" demek, kendi sitenize güvensizliği öğretmektir. Ayrıca gerçek bir sahte site saldırısında da aynı davranışı alışkanlık hâline getirir.

Doğrusu: Sorunu hemen düzeltin. Düzelene kadar sitede kısa bir bilgilendirme yayınlayın ve ödeme gibi hassas işlemleri geçici olarak kapatın.

## Kontrol listesi

- Sertifikanın bitiş tarihi takvimde ve en az bir kişide kayıtlı.
- Otomatik yenileme varsa ayda bir bitiş tarihi kontrol ediliyor.
- Kök alan adı, www ve kullanılan alt alan adları sertifika kapsamında.
- http adresleri tek adımda https karşılığına kalıcı yönlendiriliyor.
- Sayfalarda http ile başlayan görsel, betik ve stil adresi kalmadı.
- Canonical, site haritası ve robots dosyası https adreslerini gösteriyor.
- Search Console ve analiz aracı https sürümüne göre ayarlı.
- Sertifika zinciri bir dış araçla ve telefonda test edildi.
- HSTS açıldıysa süre kademeli artırıldı, alt alan adları kontrol edildi.
- Dışarıdan yüklenen bileşenlerin hepsi https kullanıyor.

## Resmî ve güvenilir kaynaklar

- Let's Encrypt sık sorulan sorular (sertifika süreleri ve yenileme): https://letsencrypt.org/docs/faq/
- web.dev, karışık içerik nedir: https://web.dev/articles/what-is-mixed-content
- MDN, karışık içerik: https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content
- MDN, Strict-Transport-Security başlığı: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security

Bu yazı eğitim amaçlıdır. Sunucunuza özel ayarlar için hosting sağlayıcınızın belgelerine de bakın.

Hazırlayan: AlestaSoft
