# HTTPS'e geçtikten sonra "güvenli değil" uyarısı: karışık içerik ve 12 sık hata

Sitenize SSL sertifikası kurdunuz, adres çubuğunda kilit göreceğinizi düşündünüz. Ama kilit yok, ya da sayfanın bir yeri bozuk: görseller gelmiyor, menü çalışmıyor, form gönderilmiyor. Çoğu zaman sebep sertifika değil, **karışık içeriktir**.

Bu yazı, karışık içeriğin ne olduğunu, nasıl bulunacağını ve en sık yapılan 12 hatayı anlatır.

## Karışık içerik nedir?

Sayfanız https ile açılıyor, ama içindeki bazı parçalar (görsel, betik, stil dosyası, yazı tipi, video, iframe) http ile çağrılıyor. Güvenli kanaldan gelen sayfanın içine güvensiz kanaldan gelen parça karışmış olur.

Neden önemli? Güvensiz kanaldan gelen bir parçayı ağdaki biri okuyabilir veya değiştirebilir. En tehlikelisi betiklerdir: değiştirilmiş bir betik sayfanın her yerini değiştirebilir. Görseller bile yanıltıcı bilgi göstermek için değiştirilebilir.

Tarayıcılar bu konuda şöyle davranır (MDN belgesine göre): görsel, video ve ses isteklerini otomatik olarak https'e yükseltmeyi dener; diğer türlerdeki güvensiz istekleri engeller. Yani sonuç çoğu zaman "uyarı" değil, **bozuk sayfadır**: engellenen betik yüzünden menü açılmaz, engellenen stil dosyası yüzünden tasarım dağılır.

## Karışık içeriği nasıl bulursunuz?

1. Sayfayı tarayıcıda açın, geliştirici araçlarındaki konsol bölümüne bakın. Engellenen her istek için bir mesaj vardır ve hangi adresin sorun çıkardığı yazar.
2. Sayfanın kaynak kodunda "http://" aramanın yanında, adresi iki eğik çizgiyle başlayan ve protokolü olmayan çağrıları da kontrol edin.
3. Önemli sayfaları tek tek değil, şablon düzeyinde düşünün: ana sayfa, makale sayfası, kategori sayfası, ürün sayfası, iletişim sayfası. Her şablonda bir kez bulduğunuz hata yüzlerce sayfayı düzeltir.
4. Arama motorunuzun site tarama raporlarına ve Search Console'a bakın; güvenlik veya sayfa deneyimi uyarıları çıkabilir.

## En sık yapılan 12 hata

**1. Sadece ana sayfaya bakmak.** Ana sayfa temiz görünür, ama eski yazıların içindeki görseller hâlâ http ile çağrılıyordur. Her sayfa türünden örnek açın.

**2. Veritabanındaki eski adresleri unutmak.** Ayarlarda site adresini değiştirmek yetmez. Yıllar önce yazılmış içeriklerde görsel ve bağlantı adresleri http ile kayıtlıdır. Bunları toplu olarak güncelleyin, ama önce yedek alın.

**3. Dış kaynakları http ile çağırmak.** Eski bir sayaç, harita, yazı tipi veya betik kodu http ile ekleniyor olabilir. Çoğu hizmet artık https sunar; yeni kodu hizmetin güncel anlatımından alın.

**4. Protokolü elle yazmak.** Kendi sitenizin görsellerini tam adresle (http ile başlayan) yazmak yerine, aynı sitedeki dosyalar için sitenin kökünden başlayan yol kullanın. Böylece protokol değişse bile bozulmaz.

**5. Sadece yönlendirmeye güvenmek.** http adreslerini https'e yönlendirmek iyidir, ama sayfanın içindeki çağrıları düzeltmez. Yönlendirme ile içerik düzeltmesi ayrı işlerdir.

**6. Stil dosyasının içindeki adresleri atlamak.** Arka plan görseli, yazı tipi dosyası gibi çağrılar stil dosyasının içindedir. Sayfa kaynağında görünmez, konsolda görünür.

**7. Eklentilerin, temanın ve hazır bileşenlerin ayarlarını kontrol etmemek.** Slider, galeri, canlı destek, çerez bildirimi gibi bileşenlerin kendi ayar sayfasında eski adresler tutulabilir.

**8. Formun gönderim adresini düzeltmemek.** Sayfa https, formun hedef adresi http ise tarayıcı uyarır ve bilgiler güvensiz gider. Üyelik, ödeme ve iletişim formlarını ayrıca deneyin.

**9. Gömülü videoları ve iframe'leri unutmak.** Eski makalelere yapıştırılmış gömme kodlarında http kalmış olabilir. Video sitelerinin güncel gömme kodunu kullanın.

**10. Sertifikayı yeni alıp www ve çıplak alan adını ayrı düşünmek.** Sertifika yalnız birini kapsıyorsa diğer adres uyarı verir. İkisinin de https ile açıldığını ve tek adrese yönlendiğini kontrol edin.

**11. Önbelleği temizlememek.** Düzeltmeyi yaptınız ama site önbelleği, tarayıcı veya ağ katmanı eski sayfayı sunuyor. Düzeltmeden sonra önbelleği temizleyip sayfayı gizli pencerede deneyin.

**12. Uyarıyı tek bir tarayıcıda denemek.** Bir tarayıcı otomatik yükseltip görseli gösterir, başkası göstermez. Bilgisayar ve telefondaki en az iki tarayıcıda deneyin.

## Düzeltme sırası

1. Önce yedek alın.
2. Konsoldaki uyarılardan engellenen betik ve stil dosyalarını düzeltin; çünkü sayfayı bozan onlardır.
3. Sonra görseller, videolar ve gömülü içerikler.
4. En son eski içeriklerdeki toplu adres güncellemesini yapın.
5. Önbelleği temizleyin ve her sayfa türünü yeniden açın.

## Kontrol listesi

- [ ] Her şablon türünden bir sayfa https ile açılıyor ve kilit görünüyor
- [ ] Konsolda karışık içerik mesajı yok
- [ ] Eski yazılardaki görsel ve gömme adresleri güncel
- [ ] Stil dosyalarındaki arka plan ve yazı tipi adresleri https
- [ ] Formlar https adresine gönderiliyor
- [ ] Hem www hem çıplak alan adı geçerli sertifikayla açılıyor
- [ ] Önbellek temizlendi, iki farklı tarayıcıda denendi

## Kaynaklar

- MDN: Mixed content — https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content
- web.dev: What is mixed content? — https://web.dev/articles/what-is-mixed-content
- Google Search Central: Site taşıma ve adres değişikliği — https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes

Bu yazı genel bilgilendirme amaçlıdır.

Hazırlayan: AlestaSoft — İzmir
