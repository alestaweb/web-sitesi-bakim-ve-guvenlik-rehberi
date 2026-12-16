# Site yazılımı ve eklenti güncellemeleri: güvenli güncelleme adımları ve 12 sık hata

Güncelleme bildirimi çıkınca iki tutum görülür. Bir grup "çalışıyor, dokunmayayım" der ve aylarca bekler. Öbür grup tek tıkla canlı sitede hepsini günceller ve bir şey bozulursa neyin bozduğunu bilemez. İkisi de risklidir. Bu yazı, kendi sitesini ya da müşterisinin sitesini yöneten kişiler için güncellemeyi düzene sokmayı anlatır.

## Güncelleme neden ertelenmemeli

Güvenlik güncellemelerinin çoğu, bilinen bir açığı kapatır. Açık duyurulduktan sonra herkes onu okuyabilir; saldırganlar da. Otomatik tarama araçları, internetteki siteleri eski sürüm numaralarına göre ayıklar. Siteniz küçük olsa da bu taramadan kaçmaz. OWASP'ın en sık görülen web güvenlik risklerini sıraladığı listede "güvenlik açığı bulunan ve eskimiş bileşenler" ayrı bir maddedir. CISA da yazılım güncellemelerinin çoğunun güvenlik riskini kapatmak için çıktığını ve otomatik güncellemenin açılmasını söyler.

Öte yandan güncelleme de bir değişikliktir ve değişiklik bozabilir. Çözüm, güncellemeyi geciktirmek değil, güvenli bir sırayla yapmaktır.

## Güvenli güncelleme sırası

1. Ne güncelleneceğini yazın: çekirdek yazılım, tema, eklentiler, sunucu paketleri.
2. Güncelleme notlarını okuyun. "Güvenlik" ve "uyumsuz değişiklik" başlıklarına bakın.
3. Tam yedek alın ve yedeğin açıldığını bir kez deneyin.
4. Mümkünse önce bir deneme kopyasında güncelleyin.
5. Tek seferde tek bileşeni güncelleyin. Hata çıkarsa suçlu bellidir.
6. Her güncellemeden sonra sitenin ana akışlarını elle deneyin: ana sayfa, arama, iletişim formu, giriş, sepet ya da ödeme adımı.
7. Sorun varsa yedeğe dönün, sorunu not edin ve eklenti yazarına bildirin.
8. Ne zaman, neyi, hangi sürümden hangi sürüme güncellediğinizi bir deftere yazın.

## 12 sık hata

**1. Hiç envanter tutmamak.** Hangi eklentinin kurulu olduğunu bilmiyorsanız hangisinin eskidiğini de bilemezsiniz. Liste çıkarın ve her güncellemede yenileyin.

**2. Yedeksiz güncellemek.** Yedek, geri dönüş yoludur. Yedek almadan başlanan güncelleme bozulursa elinizde geri dönecek bir şey kalmaz.

**3. Hepsini aynı anda güncellemek.** On eklenti birlikte güncellenir ve site açılmazsa hangisinin neden olduğu bulunamaz. Birer birer ilerleyin.

**4. Notları okumamak.** Bazı sürümler eski bir ayarı kaldırır ya da en düşük gereken çalışma ortamı sürümünü yükseltir. Not okunmazsa bu sürpriz canlı sitede yaşanır.

**5. Güncellemeyi yoğun saatte yapmak.** Ziyaretçinin ve satışın en çok olduğu saatte yapılan güncelleme, bozulursa en pahalı zararı verir. Sakin saati seçin.

**6. Sadece ana yazılımı güncelleyip eklentileri unutmak.** Saldırılar çoğu zaman ana yazılımdan çok, unutulmuş bir eklentiden gelir.

**7. Kullanılmayan eklenti ve temaları kapalı bırakıp silmemek.** Kapalı olsa da dosyası sunucuda durur ve açığı taşıyabilir. Kullanmıyorsanız kaldırın.

**8. Yazarı bırakmış eklentiye güvenmek.** Uzun süredir güncellenmeyen bir eklenti zamanla açık biriktirir. Alternatifini bulun ya da o işlevi başka yolla çözün.

**9. Resmî olmayan kaynaktan eklenti ve tema yüklemek.** Ücretli bir eklentinin "bedava" kopyası sık sık içinde gizli bir arka kapıyla gelir. Yalnızca geliştiricinin kendi sayfasından ya da resmî mağazadan indirin.

**10. Güncellemeden sonra test etmemek.** Sayfa açılıyor diye her şey çalışıyor sanılır. Formlar, ödeme adımı ve giriş ekranı sessizce bozulabilir. Küçük bir deneme listesi tutun.

**11. Sunucu tarafını unutmak.** Çalışma ortamı sürümü, veritabanı sunucusu ve işletim sistemi paketleri de güncellenir. Barındırma firmanız bunu yapıyorsa hangi sürümde olduğunuzu ve destek bitiş tarihini sorun.

**12. Güncelleme kaydı tutmamak.** Bir hafta sonra "form neden gelmiyor" sorusunun cevabı çoğu zaman "dün bir güncelleme yapıldı" olur. Defter bu aramayı dakikalara indirir.

## Otomatik güncelleme: ne zaman uygun

Küçük güvenlik sürümlerinde otomatik güncelleme çoğu site için mantıklıdır, çünkü açık kapanana kadar geçen süre kısalır. Büyük sürüm atlamalarında, ödeme alan sitelerde ve özel olarak yazılmış eklentisi olan sitelerde otomatik güncellemeyi kapalı tutup elle ve denemeyle yapmak daha güvenlidir. İki durumda da güncelleme olduğunu fark edecek bir uyarı kanalı (e-posta) kurun.

## Destek süresi biten yazılım

Kullandığınız yazılımın ya da çalışma ortamının desteği bittiyse güvenlik güncellemesi çıkmaz. Bu durumda güncellemeyi ertelemek yerine geçiş planı yapın: sürüm yükseltme, başka bir çözüme geçme ya da siteyi yeniden kurma. Plana tarih koyun.

## Kontrol listesi

- [ ] Kurulu bileşenlerin listesi güncel.
- [ ] Güncellemeden önce tam yedek alındı ve açılabildiği denendi.
- [ ] Güncelleme notları okundu.
- [ ] Mümkünse deneme kopyasında denendi.
- [ ] Bileşenler tek tek güncellendi.
- [ ] Güncelleme sonrası ana akışlar elle denendi.
- [ ] Kullanılmayan eklenti ve temalar silindi.
- [ ] Eklentiler yalnızca resmî kaynaktan indirildi.
- [ ] Sunucu tarafının sürümü ve destek tarihi biliniyor.
- [ ] Yapılan her güncelleme deftere yazıldı.

## Kaynaklar

- OWASP Top 10: Vulnerable and Outdated Components — https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/
- CISA, Update Software — https://www.cisa.gov/secure-our-world/update-software

Bu yazı eğitim amaçlıdır; sitenize özel güvenlik kararları için yetkili bir uzmana danışın.

Hazırlayan: AlestaSoft — İzmir
