# Site adresleri değişirken trafik kaybetmemek: 301 yönlendirme ve 12 hata

Yeni tasarım yayına girer, menüler yenilenir, sayfa adresleri "daha düzgün" hâle getirilir. Bir hafta sonra arama motorundan gelen ziyaretçi yarıya düşer. Çoğu zaman sebep tasarım değil, eski adreslerin yeni adreslere bağlanmamış olmasıdır. Google'ın dizinindeki eski bağlantılar artık "sayfa bulunamadı" der; yıllar içinde toplanan dış bağlantıların değeri de boşa gider.

Bu yazı; alan adını değiştiren, siteyi yeniden tasarlatan, kategori yapısını değiştiren ya da http'den https'e geçen site sahipleri için hazırlandı. Sunucu değiştirmek ama adresleri aynı bırakmak ayrı bir iştir; o konu için bu depodaki "Web sitesini yeni sunucuya taşırken kontrol listesi" yazısına bakabilirsiniz.

## 1. Hangi durumda bu yazı sizi ilgilendirir?

Sayfa adreslerinden en az biri değişiyorsa ilgilendirir. Sık görülen örnekler:

- Alan adı değişikliği: eskisite.com yerine yenisite.com.
- Alt alan adı değişikliği: magaza.ornek.com yerine ornek.com/magaza.
- Adres yapısı değişikliği: /urun.php?id=125 yerine /urunler/kirmizi-mont.
- Kategori adlarının değişmesi: /haberler/spor yerine /spor.
- www'li adresten www'siz adrese ya da http'den https'e geçiş.
- Sayfaların birleştirilmesi ya da kaldırılması.

## 2. 301 yönlendirme nedir?

Ziyaretçi ya da arama motoru eski adrese geldiğinde sunucu "bu sayfa kalıcı olarak şuraya taşındı" der ve onu yeni adrese gönderir. Bu cevabın kodu 301'dir; 308 de aynı anlamı taşır. Google, adres kalıcı olarak değiştiyse sunucu tarafında 301 ya da 308 kullanılmasını öneriyor.

302 ve 307 ise geçici yönlendirmedir. "Sayfa birkaç günlüğüne başka yerde" anlamına gelir. Google bu durumda arama sonuçlarında çoğunlukla eski adresi göstermeye devam eder. Kalıcı bir değişiklikte geçici yönlendirme kullanmak en sık yapılan hatalardan biridir.

## 3. İşin özü: eski adres → yeni adres listesi

Google'ın site taşıma belgesindeki ilk adım bir eşleme listesi hazırlamaktır. Bir tablo açın; ilk sütuna her eski adresi, ikinci sütuna karşılığı olan yeni adresi yazın.

Eski adresleri şu kaynaklardan toplayabilirsiniz:

- Mevcut site haritası dosyası.
- Search Console'daki Performans raporu: tıklama alan sayfalar.
- Search Console'daki Bağlantılar raporu: dış sitelerin en çok bağlantı verdiği sayfalar.
- Web analitiği aracınızdaki en çok ziyaret edilen sayfalar listesi.
- Sosyal medya paylaşımlarında, e-posta bültenlerinde ve basılı materyalde (broşür, kartvizit, karekod) kullandığınız adresler.

Her eski adres için üç seçenek vardır:

1. Yeni sitede karşılığı var: o sayfaya 301.
2. Birkaç sayfa tek sayfada birleşti: hepsini o tek sayfaya 301.
3. İçerik tamamen kaldırıldı ve karşılığı yok: 404 ya da 410 döndürün. Ana sayfaya göndermeyin (aşağıda 4. hataya bakın).

## 4. Sık yapılan 12 hata

**1. Yönlendirmeyi hiç yapmamak.** "Google yeni sayfaları nasılsa bulur" düşüncesi. Bulur, ama eski sayfanın biriktirdiği bağlantı değeri ve sıralama geçmişi yeni sayfaya kendiliğinden aktarılmaz.

**2. Geçici yönlendirme kullanmak.** Bazı yönetim panelleri ve eklentiler varsayılan olarak 302 kullanır. Kalıcı değişiklikte türü 301 olarak seçin.

**3. Yalnız ana sayfayı yönlendirmek.** Eski alan adını yeni alan adının ana sayfasına bağlayıp iç sayfaları unutmak. Ziyaretçi aradığı ürün yerine ana sayfaya düşer.

**4. Bütün eski adresleri ana sayfaya göndermek.** Google, alakasız tek bir hedefe toplu yönlendirmenin kullanıcının kafasını karıştıracağını ve bunun yumuşak 404 (soft 404) sayılabileceğini belirtiyor. Karşılığı olmayan sayfa için dürüst bir 404 sayfası daha iyidir.

**5. Yönlendirme zinciri kurmak.** A adresi B'ye, B de C'ye gidiyorsa bu bir zincirdir. Her yeniden tasarımda yeni kural eklenince zincir uzar. Google, zincirdeki adım sayısının düşük tutulmasını, ideal olarak 3'ü geçmemesini öneriyor. Eski kuralları güncelleyip her eski adresi doğrudan son hedefe bağlayın.

**6. Yönlendirme döngüsü.** A'dan B'ye, B'den yine A'ya giden kural. Tarayıcı "çok fazla yönlendirme" hatası verir, sayfa hiç açılmaz. Özellikle www ve https kuralları birlikte yazılınca çıkar.

**7. Sorgu parametrelerini unutmak.** /urun.php?id=125 gibi adreslerde her ürünün ayrı kurala ihtiyacı vardır. Tek bir genel kural bütün ürünleri aynı sayfaya gönderebilir.

**8. Yeni sitede noindex'i açık bırakmak.** Yapım aşamasında arama motorları engellenir; yayın günü bu engel kaldırılmazsa yeni sayfalar dizine girmez. Google'ın belgesi de yayın öncesi noindex kurallarının listesini hazırlayıp taşıma sırasında kaldırmayı öneriyor.

**9. Eski siteyi robots.txt ile kapatmak.** Arama motoru eski adresi tarayamazsa yönlendirmeyi de göremez. Eski adresler açık kalmalı ve yönlendirme cevabı vermelidir.

**10. Site içi bağlantıları güncellememek.** Menü, alt bilgi, yazı içi bağlantılar ve görsel adresleri hâlâ eski adresi gösteriyorsa her tıklama gereksiz bir yönlendirmeden geçer. Eşleme listesiyle iç bağlantıları da yeni adreslere çevirin; standart (canonical) etiketler ve site haritası da yeni adresleri göstermeli.

**11. Yönlendirmeleri erken kaldırmak.** "Üç ay oldu, artık gerek yok" denip kurallar silinir. Google bu süreyi genellikle en az bir yıl olarak veriyor. Dış sitelerdeki bağlantılar ve basılı materyaldeki adresler yıllarca yaşadığı için mümkünse kalıcı tutun.

**12. Eski alan adının süresini doldurmak.** Alan adı yenilenmezse bütün yönlendirmeler bir gecede kaybolur ve adres başkasının eline geçebilir. Taşımadan sonra eski alan adını en az birkaç yıl yenilemeye devam edin.

## 5. Alan adı değişiyorsa: Search Console Adres Değişikliği aracı

Alan adı ya da alt alan adı değiştiğinde, yönlendirmeler kurulduktan sonra Search Console'daki Adres Değişikliği aracıyla Google'a taşınmayı bildirin. Google'ın yardım sayfasına göre:

- Araç yalnız belirttiğiniz alanı taşır; alt alan adlarını (www dahil) ayrıca bildirmeniz gerekir.
- İki mülk de (eski ve yeni) sizin adınıza doğrulanmış olmalıdır.
- Bildirim 180 gün boyunca geçerlidir; bu sürede istek iptal edilebilir.
- Google, eski adreslerden trafik gelmeye devam ediyorsa yönlendirmelerin en az 180 gün, daha iyisi daha uzun süre korunmasını öneriyor.

Yalnız sayfa adresleri değişiyor, alan adı aynı kalıyorsa bu araç gerekmez; doğru yönlendirmeler ve güncel site haritası yeterlidir.

## 6. Yayından sonra ne beklemeli?

Google'ın belgesi, taşıma sırasında sıralamalarda geçici dalgalanma olabileceğini söylüyor. Büyük sitelerde bütün adreslerin yeniden taranması haftalar sürebilir. Bu dönemde:

- İlk gün eşleme listesindeki adresleri tek tek ya da toplu bir kontrol aracıyla deneyin: her eski adres tek adımda doğru sayfaya 301 vermeli.
- Search Console'da yeni site haritasını gönderin; Sayfa dizine ekleme raporunda "Bulunamadı (404)" ve "Yönlendirmeli sayfa" sayılarını haftalık izleyin.
- 404 alan eski adresleri listeleyip eşlemeye ekleyin.
- Sunucunun yoğun taramaya dayanacağından emin olun; Google taşıma sonrasında yeni siteyi bir süre normalden yoğun tarar.
- Google İşletme Profili, sosyal medya hesapları, pazar yeri mağaza bilgileri ve e-posta imzalarındaki adresleri güncelleyin.

## 7. Kontrol listesi

- [ ] Hangi adreslerin değiştiği belli
- [ ] Eski adresler site haritası, Search Console ve analitikten toplandı
- [ ] Her eski adresin karşılığı tabloda yazılı
- [ ] Karşılığı olmayan sayfalar 404/410 dönüyor, ana sayfaya gitmiyor
- [ ] Yönlendirmeler 301 (ya da 308), geçici değil
- [ ] Zincir yok: her eski adres tek adımda son hedefe gidiyor
- [ ] Döngü yok: www/https kuralları birlikte denendi
- [ ] Parametreli eski adresler ayrıca ele alındı
- [ ] Yeni sitede noindex kaldırıldı
- [ ] Eski adresler robots.txt ile engellenmedi
- [ ] Site içi bağlantılar, standart etiketler ve site haritası yeni adresleri gösteriyor
- [ ] Alan adı değiştiyse Adres Değişikliği aracı kullanıldı (www varyantı dahil)
- [ ] Yönlendirmeler en az bir yıl, mümkünse süresiz duracak
- [ ] Eski alan adının yenilemesi takvime yazıldı
- [ ] İlk dört hafta 404 ve yönlendirme raporları izlenecek

## Resmî kaynaklar

- [Google Arama Merkezi — URL değişiklikleriyle site taşıma](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes?hl=tr)
- [Google Arama Merkezi — Yönlendirmeler ve Google Arama](https://developers.google.com/search/docs/crawling-indexing/301-redirects?hl=tr)
- [Search Console Yardım — Adres Değişikliği aracı](https://support.google.com/webmasters/answer/9370220?hl=tr)
- [MDN — 301 Moved Permanently](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301)

---

Hazırlayan: AlestaSoft
