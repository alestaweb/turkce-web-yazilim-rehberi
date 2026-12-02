# Search Console'da "sayfa dizine eklenmedi" uyarısı: ne anlama gelir, ne zaman düzeltmeli?

Search Console'a ilk girdiğinizde "Sayfa dizine eklenmedi" başlıklı gri bir liste görürsünüz. Çoğu site sahibi bunu bir arıza sanır. Oysa bu listedeki satırların birçoğu normaldir. Bu yazı, listeyi okumayı ve gerçekten düzeltilmesi gereken satırları ayırmayı anlatır.

> Bu yazı eğitim amaçlıdır. Arama motorlarının davranışı zamanla değişebilir; ayrıntı için Google'ın kendi yardım sayfalarına bakın (en altta kaynaklar var).

## 1. Önce şunu sorun: bu raporu açmam gerekiyor mu?

Google'ın kendi yardım sayfası, 500 sayfadan küçük sitelerin bu raporu kullanmasının büyük olasılıkla gerekmediğini söyler. Küçük bir sitede önce üç basit arama yeterlidir:

1. Arama kutusuna site: yazıp alan adınızı ekleyin. Sitenizden örnek sayfalar çıkmalı.
2. Aynı aramaya sitenizin konusuyla ilgili bir iki kelime ekleyin.
3. Önemli bir sayfanın tam adresini site: ile birlikte aratın.

Bu aramalar sonuç veriyorsa siteniz dizindedir. Sonuç yoksa ve zamanınız varsa rapora bakın.

## 2. "Dizine eklenmedi" her zaman hata değildir

Google bazı sayfaları bilerek dizine almaz. Aşağıdaki durumlar normaldir:

- Robots.txt dosyasında bilerek engellediğiniz bölümler.
- Sayfada noindex etiketi varsa. Örneğin teşekkür sayfaları, sepet, arama sonucu sayfaları.
- Aynı içeriğin kopyası olan adresler.
- Sildiğiniz ve yerine bir şey koymadığınız sayfalar (404).

Raporun kendi ifadesiyle: tüm adresleriniz dizinde olmayacak ve olması da beklenmez. Önemli olan, önemli sayfalarınızın dizinde olmasıdır.

## 3. En sık görülen durumlar ve ne yapılacağı

### Bulundu, şu anda dizine eklenmedi
Google sayfayı buldu ama henüz taramadı. Google'ın açıklamasına göre çoğu zaman tarama, siteyi aşırı yükleyebileceği için ileri bir tarihe ertelenmiştir. Yeni bir siteyseniz bekleyin. Haftalardır sürüyorsa sunucunuzun yavaş ya da sık hata veriyor olup olmadığına bakın ve sayfaya site içinden bağlantı verin.

### Taranmış, şu anda dizine eklenmemiş
Google sayfayı gördü ama dizine almaya değer bulmadı. Bu satırda "Doğrulamayı başlat" düğmesi çözüm değildir. Sayfanın içeriğine bakın: çok kısa mı, başka bir sayfayla çok mu benziyor, okura yeni bir şey söylüyor mu? İçeriği zenginleştirmek ve sayfaya site içinden bağlantı vermek yardımcı olur.

### Kullanıcı tarafından seçilmiş standart sayfa olmadan kopya
Sayfa başka bir sayfanın kopyası ama hangisinin asıl sayfa olduğunu siz belirtmemişsiniz. Google birini seçmiş. Bu bir hata değildir. Yanlış sayfanın seçildiğini düşünüyorsanız asıl sayfaya canonical bağlantısı ekleyin.

### Google, kullanıcıdan farklı bir standart sayfa seçti
Siz bir adresi asıl sayfa olarak işaretlediniz, Google başka bir adresi seçti. Genellikle iki sayfa birbirine çok benzediği için olur. İki sayfanın gerçekten farklı olması gerekiyorsa içeriklerini birbirinden ayırın.

### Doğru canonical etiketli alternatif sayfa
Sayfa, asıl sayfaya doğru şekilde işaret ediyor. Google'a göre yapılacak bir şey yoktur.

### Yönlendirmeli sayfa
Yönlendirilen adres dizine alınmaz, yönlendirmenin gittiği adres alınır. Eski adreslerinizi 301 ile yeni adreslere yönlendirdiyseniz bu satırların dolu olması beklenen bir durumdur.

### Yumuşak 404
Sayfa "bulunamadı" demiyor ama içeriği de boş ya da çok az. Gerçekten silinmiş sayfalar için doğru 404 ya da 410 yanıtı verin. Sayfa olması gerekiyorsa içeriğini doldurun. Silinen sayfaları toplu halde ana sayfaya yönlendirmek de yumuşak 404 üretebilir.

### Bulunamadı (404)
Yalnızca kendi sitenizden bağlantı verdiğiniz ya da site haritasına koyduğunuz 404 adreslerini düzeltin. Sayfa taşındıysa 301 yönlendirmesi verin. Başka sitelerin verdiği bozuk bağlantılar için uğraşmanız gerekmez.

### Sunucu hatası (5xx)
Googlebot sitenize ulaşamadı, istek zaman aşımına uğradı ya da sunucu meşguldü. Raporun yanındaki Tarama İstatistikleri bölümünde sunucu durumuna bakın. Sunucunuz yetersiz kalıyorsa barındırma firmanıza danışın. Bazen güvenlik duvarı ya da bot koruması Googlebot'u yanlışlıkla engeller; bunu da kontrol edin.

## 4. Raporu okurken sık yapılan 8 yanlış

1. Gri adreslerin hepsini hata sanmak.
2. Toplam sayının kendi tahminiyle birebir tutmasını beklemek.
3. Dizinde olan sayfanın her aramada çıkacağını sanmak. Dizinde olmak ile sıralamada görünmek aynı şey değildir.
4. Sayfayı aramadan gizlemek için robots.txt kullanmak. Google'ın belgesine göre bu önerilmez, çünkü Google noindex etiketini göremez. Gizlemek için noindex ya da oturum şartı kullanılır.
5. Her gün "dizine eklenmesini iste" düğmesine basmak. Google sayfalarınızı kendiliğinden yeniden tarar; yalnızca önemli bir değişiklik yaptıysanız ve bir haftadan uzun süredir fark etmediyse isteyin.
6. Filtre ve sıralama adreslerinin (renk, fiyat, sıralama gibi parametreler) hepsini dizine almaya çalışmak. Aynı listeyi başka sırayla gösteren adreslerin dizine alınmaması normaldir.
7. Düzelttikten sonra "Doğrulamayı başlat" demeyi unutmak. Doğrulama birkaç gün sürebilir; sonuç bildirimle gelir.
8. Site haritasına engelli ya da noindex'li adresleri koymak. Bu, hata sayısında ani artışa yol açabilir.

## 5. Tek bir sayfa için: URL Denetimi aracı

Belirli bir sayfanın durumunu öğrenmek için rapor yerine URL Denetimi aracını kullanın. Adresi yapıştırın; araç sayfanın dizinde olup olmadığını, Google'ın hangi adresi asıl sayfa saydığını ve en son ne zaman tarandığını söyler. "Canlı URL'yi test et" düğmesi sayfanın şu anki hâlini Google'ın gözünden gösterir. Sayfa dizinde yoksa nedenini de buradan okursunuz.

## 6. Yeni bir sitede ilk hafta

- Ana sayfanın dizine alınmasını isteyin. Google'a göre yeni bir site için en iyi ilk adım budur.
- Siteyi bir site haritasıyla tanıtın.
- Her sayfaya site içinden en az bir bağlantı verin. Google bir sayfayı ancak başka bir sayfadan ya da site haritasından bulabilir.
- Yeni bir sayfanın dizine girmesi bir hafta ya da daha uzun sürebilir. İstek göndermek süreyi garanti altına almaz.

## 7. Kontrol listesi

- [ ] Önemli sayfalarım için site: aramasını yaptım.
- [ ] Önemli sayfalarımı URL Denetimi aracıyla tek tek kontrol ettim.
- [ ] Gri listedeki her nedeni tek tek okudum; "normal" olanları ayırdım.
- [ ] robots.txt dosyam önemli bir bölümü engellemiyor.
- [ ] Önemli sayfalarımda yanlışlıkla noindex etiketi yok.
- [ ] Taşınan sayfalarım 301 ile yeni adrese gidiyor.
- [ ] Silinen sayfalarım doğru 404 ya da 410 yanıtı veriyor.
- [ ] Site haritamda yalnızca dizine girmesini istediğim, çalışan adresler var.
- [ ] Aynı içeriğin farklı adresleri için canonical bağlantısı kullanıyorum.
- [ ] Bir düzeltme yaptıysam "Doğrulamayı başlat" dedim ve birkaç gün bekledim.

## Resmî kaynaklar

- Google Search Console Yardım: Sayfa dizine ekleme raporu (support.google.com/webmasters/answer/7440203)
- Google Search Console Yardım: URL Denetimi aracı
- Google Arama Merkezi: Google Arama nasıl çalışır

Hazırlayan: AlestaSoft — İzmir
