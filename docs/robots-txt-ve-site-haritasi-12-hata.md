# robots.txt ve site haritası: sık yapılan 12 hata ve doğruları

Bu yazı, kendi sitesini yöneten ya da yaptıran herkes için hazırlandı. İki küçük dosya, robots.txt ve site haritası (sitemap), arama motorlarının sitenizi nasıl gezdiğini belirler. Küçük görünürler ama yanlış bir satır, sitenizin tamamını aramadan düşürebilir.

## Önce iki dosyanın işi

- **robots.txt**, arama motoru robotlarına hangi bölümleri gezmemesini söyleyen bir metin dosyasıdır. Bir öneri listesidir, kilit değildir.
- **Site haritası**, robotlara "gezilmesini istediğim adresler bunlar" diyen listedir. Adresin dizine gireceğini garanti etmez, yalnız keşfi kolaylaştırır.

İkisi birbirini tamamlar ama aynı şey değildir. Biri engelleme, diğeri davet gibi düşünülebilir.

## 12 sık hata

### 1. robots.txt'yi gizleme aracı sanmak
Google'ın kendi belgesi açık yazıyor: robots.txt, bir sayfayı Google dışında tutma mekanizması değildir. Gezilmesi engellenen bir adres, başka sitelerden bağlantı aldıysa yine de sonuçlarda adres olarak görünebilir. Bir sayfanın dizine girmesini gerçekten istemiyorsanız noindex etiketi kullanın ya da sayfayı parolayla koruyun.

### 2. noindex koyduğu sayfayı robots.txt ile de engellemek
Robot sayfayı gezemezse sayfadaki noindex etiketini de göremez. İki önlemi birlikte kullanınca ikisi birbirini etkisiz bırakır. Sayfanın dizinden çıkmasını istiyorsanız önce gezilebilir bırakın, noindex'i okusun, sonra gerekirse engelleyin.

### 3. Dosyayı yanlış yere koymak
robots.txt sitenin kök dizininde durmalıdır. Alan adının hemen altında, yani sitenizin adresinden sonra "/robots.txt" yazınca açılmalı. Bir alt klasöre konan dosya okunmaz. Alt alan adlarının (örneğin blog. ile başlayan adres) her birinin kendi dosyası olur.

### 4. Tüm siteyi yanlışlıkla kapatmak
Yayına alırken test ortamından kalan "her şeyi engelle" satırı klasik bir kazadır. Bir yönlendirme ya da yeni tasarım sonrası robots.txt dosyasını açıp ilk bakılacak şey budur. Yayına çıkış kontrol listenize ekleyin.

### 5. Büyük küçük harf farkını gözden kaçırmak
Kurallar büyük küçük harfe duyarlıdır. Bir klasörü küçük harfle engellediyseniz, adresin büyük harfli yazılmış biçimi engellenmez. Sitenizde gerçekten hangi biçimin kullanıldığına bakın.

### 6. Joker karakteri yanlış kullanmak
Yıldız işareti yol kurallarında joker olarak çalışır. Ama ihtiyaçtan geniş bir kural, istemediğiniz sayfaları da kapsar. Her kuralı yazdıktan sonra birkaç gerçek adresle deneyin. Search Console içindeki robots.txt raporu ve URL Denetimi bunun için kullanılabilir.

### 7. Stil ve betik dosyalarını engellemek
Robotlar sayfayı tarayıcı gibi çizerek değerlendirir. Stil ve betik dosyalarına erişemezse sayfanızı bozuk ya da mobil uyumsuz sanabilir. Tasarımı oluşturan dosyaları engellemeyin.

### 8. Dosyayı yanlış kodlamayla kaydetmek
robots.txt, UTF-8 kodlu düz metin olmalıdır. Kelime işlemcide yazılıp kaydedilen dosyalarda kıvrık tırnak gibi karakterler girebilir ve kuralların bir kısmı okunmaz. Düz metin düzenleyicisi kullanın.

### 9. Site haritasına dizinde olmaması gereken adresleri koymak
Yönlendirilen, hata veren, noindex olan ya da başka bir adrese kanonik olarak bağlanmış sayfalar haritada olmamalı. Harita, "dizine girmesini istediğim kesin adresler" listesidir. İçinde çöp varsa Search Console raporları da gürültülü olur.

### 10. Göreli ya da yarım adres yazmak
Haritadaki adresler tam ve mutlak olmalı: http ya da https ile başlayıp alan adını içeren adresler. "/urunler/kalem" gibi kısaltılmış biçim doğru değildir. Sitenizin tercih ettiği biçimi (www'lu ya da www'suz, https) her yerde aynı kullanın.

### 11. Boyut sınırlarını aşmak
Tek bir site haritası dosyası sıkıştırılmamış hâliyle en fazla 50 MB ve 50.000 adres taşıyabilir. Büyük sitelerde birden çok dosya yapılır ve bunları listeleyen bir ana harita (sitemap index) kullanılır. Dosya UTF-8 kodlu olmalıdır.

### 12. priority ve changefreq değerlerine umut bağlamak
Google bu iki alanı yok sayıyor. Sonuç almak için uğraşmanıza gerek yok. Sayfanın son değişiklik tarihini (lastmod) ise yalnız gerçekten tutarlı ve doğruysa kullanın. Her sayfanın tarihi sürekli "bugün" görünürse robotlar bu alana güvenmeyi bırakır. Tarih, sayfanın içeriği gerçekten değiştiğinde güncellenmeli.

## Haritayı robotlara nasıl duyurursunuz

İki yol var ve ikisi birlikte kullanılabilir:

- Search Console'da "Site haritaları" bölümünden adresi göndermek,
- robots.txt dosyasının içine "Sitemap:" ile başlayan ve haritanın tam adresini veren bir satır eklemek. Bu satır birden çok kez yazılabilir.

Gönderdikten sonra Search Console'da durumun "Başarılı" olduğunu ve okunan adres sayısının beklediğinizle uyuştuğunu kontrol edin.

## Dikkat edilecekler

- Yönetim paneli, sepet, arama sonuç sayfaları gibi değeri olmayan bölümleri gezilmesin diye engellemek makuldür. Ama bunlar güvenlik önlemi değildir; gerçekten gizli olan şey parola arkasında durmalıdır.
- robots.txt herkese açık bir dosyadır. İçine yazdığınız yollar, gizlemek istediğiniz bölümlerin listesini de herkese gösterir.
- Bir CMS ya da eklenti bu dosyaları sizin için üretiyorsa, üretilen sonucu yine de açıp okuyun.

## Yayın öncesi kontrol listesi

- [ ] robots.txt, alan adının kökünde açılıyor ve UTF-8 düz metin
- [ ] Tüm siteyi kapatan bir satır yok
- [ ] Stil, betik ve görsel dosyaları engellenmemiş
- [ ] Dizine girmesini istemediğim sayfalar noindex ile işaretli ve gezilebilir durumda
- [ ] Site haritasında yalnız 200 dönen, kanonik ve dizine girebilir adresler var
- [ ] Haritadaki adresler tam ve mutlak, tercih edilen alan adı biçimiyle yazılmış
- [ ] Tek harita 50 MB ve 50.000 adresi aşmıyor, aşıyorsa ana harita kullanılıyor
- [ ] Harita Search Console'a gönderildi ve robots.txt içinde Sitemap satırı var
- [ ] lastmod yalnız gerçek değişiklikte güncelleniyor

## Resmî kaynaklar

- Google Search Central: robots.txt'ye giriş: https://developers.google.com/search/docs/crawling-indexing/robots/intro
- Google Search Central: robots.txt dosyası oluşturma: https://developers.google.com/search/docs/crawling-indexing/robots/create-robots-txt
- Google Search Central: site haritası oluşturma: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap

Bu yazı eğitim amaçlıdır. Arama motorlarının davranışı zamanla değişebilir; güncel bilgi için yukarıdaki belgelere bakın.

Hazırlayan: AlestaSoft
