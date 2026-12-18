# 404 sayfası ve kırık bağlantılar: site sahipleri için 12 sık hata

Bir ziyaretçi silinmiş ya da yanlış yazılmış bir adrese geldiğinde sitenizin ne gösterdiği, hem o kişinin sitede kalıp kalmayacağını hem de arama motorunun sitenizi nasıl anladığını etkiler. Bu yazı, "sayfa bulunamadı" ekranının nasıl hazırlanacağını ve kırık bağlantıların nasıl yönetileceğini anlatır.

## Önce temel: 404 ve 410 nedir?

- **404 (Bulunamadı):** Sunucu bu adreste bir şey bulamadı. Sayfa hiç olmamış, yanlış yazılmış ya da kaldırılmış olabilir.
- **410 (Kalıcı olarak kaldırıldı):** Sayfa bilerek ve kalıcı olarak silindi. Arama motorları bu iki durumu genellikle benzer işler; 410 yalnızca niyeti daha açık söyler.
- **Soft 404:** Sayfa aslında yok, ama sunucu "200 (tamam)" kodu döndürüyor. Ziyaretçi "bulunamadı" yazısını görür, arama motoru ise sayfanın var olduğunu sanır. Google bu duruma "soft 404" adını verir ve Search Console'da ayrı bir durum olarak raporlar.

## 12 sık hata

### 1. Güzel 404 sayfası yapıp durum kodunu 200 bırakmak
En yaygın hata budur. Ekranda "Sayfa bulunamadı" yazar ama sunucu 200 döndürür. Sayfanın gerçekten 404 kodu döndürdüğünü tarayıcının geliştirici araçlarında, ağ sekmesinden kontrol edin.

### 2. Silinen her sayfayı ana sayfaya yönlendirmek
Yüzlerce eski adresi tek bir hedefe, genellikle ana sayfaya, toplu yönlendirmek ziyaretçiyi şaşırtır. Arama motorları da bunu çoğu zaman soft 404 sayılır. Karşılığı olan bir sayfa varsa oraya, yoksa 404 ya da 410 verin.

### 3. Karşılığı olan sayfayı yönlendirmeden silmek
Adresi değişen ya da birleştirilen bir sayfa için doğrusu 301 yönlendirmedir. Yönlendirme ayrıntıları için bu depodaki 301 yönlendirme yazısına bakın.

### 4. 404 sayfasını boş ve çıkışsız bırakmak
Ziyaretçiye yalnızca "404" yazıp bırakmayın. Site menüsü, arama kutusu, ana sayfa bağlantısı ve en çok okunan birkaç sayfa bağlantısı koyun.

### 5. Hatayı ziyaretçinin suçuymuş gibi anlatmak
"Yanlış adres girdiniz" yerine "Aradığınız sayfa bulunamadı, taşınmış ya da kaldırılmış olabilir" gibi nötr bir dil kullanın.

### 6. Sitenin kendi içinde kırık bağlantı bırakmak
Ziyaretçiyi 404'e sizin kendi sayfanız götürüyorsa asıl sorun orada. Menüde, yan bölümlerde ve eski yazıların içinde silinmiş sayfalara giden bağlantıları düzenli tarayın. Ücretsiz tarayıcı araçları ya da Search Console raporları bu iş için yeterlidir.

### 7. Site haritasında silinmiş adresleri tutmak
Site haritası yalnızca çalışan ve dizine eklenmesini istediğiniz sayfaları içermelidir. Silinen sayfayı haritadan da çıkarın; aksi halde arama motoru her taramada 404 ile karşılaşır.

### 8. Dışarıya verilen kırık bağlantıları görmezden gelmek
Başka sitelere verdiğiniz bağlantılar zamanla kırılır. Kaynak gösterdiğiniz sayfalar kaldırıldıysa bağlantıyı güncelleyin ya da kaldırın.

### 9. Başka sitelerden gelen kırık bağlantıları fark etmemek
Size gelen bağlantı yanlış yazılmış ya da eski adrese işaret ediyor olabilir. Search Console'daki taramada bulunan 404 adresleri arasında dışarıdan gelenleri ayıklayın; değerli olanları doğru sayfaya yönlendirin.

### 10. Her 404'ü acil sorun saymak
Hiç var olmamış rastgele adreslerin 404 vermesi normaldir ve sitenize zarar vermez. Önemli olan, olması gereken sayfaların 404 vermemesidir. Raporu önem sırasına göre okuyun: trafik alan, bağlantı alan ya da site içinden bağlanan adresler önce.

### 11. Geçici bakımı 404 ile yapmak
Site ya da bir bölüm kısa süreliğine kapanıyorsa 404 yerine 503 (geçici olarak hizmet verilemiyor) kodunu kullanmak daha doğrudur. 404 uzun süre sürerse arama motoru sayfayı dizinden çıkarabilir.

### 12. 404 sayfasını hiç izlememek
Ayda bir tarama yapıp 404 veren adres sayısına bakmak yeterlidir. Ani artış çoğu zaman bir yönlendirme kuralının bozulduğunu, bir eklentinin adresleri değiştirdiğini ya da bir bağlantının yanlış yayınlandığını gösterir.

## Kendi sitenizde 5 dakikada deneme

1. Adres çubuğuna sitenizin ardından rastgele bir kelime yazın (var olmayan bir sayfa).
2. Çıkan sayfanın sizin tasarımınızda ve çıkış bağlantılı olduğunu doğrulayın.
3. Tarayıcı geliştirici araçlarında ağ sekmesini açıp sayfanın durum kodunun 404 olduğuna bakın.
4. Search Console'da sayfa dizine ekleme raporunda "bulunamadı (404)" ve "soft 404" satırlarına göz atın.

## Kontrol listesi

- [ ] Var olmayan adres gerçekten 404 (ya da 410) dönüyor
- [ ] 404 sayfasında menü, arama ve ana sayfa bağlantısı var
- [ ] Silinen sayfaların karşılığı varsa 301 ile ilgili sayfaya gidiyor
- [ ] Toplu "hepsi ana sayfaya" yönlendirmesi yok
- [ ] Site haritasında silinmiş adres yok
- [ ] Site içi kırık bağlantılar düzenli taranıyor
- [ ] Geçici bakım için 503 kullanılıyor
- [ ] Ayda bir 404 sayısı kontrol ediliyor

## Kaynaklar

- Google Search Central: HTTP durum kodları ve ağ hataları, soft 404 açıklaması: https://developers.google.com/search/docs/crawling-indexing/http-network-errors
- Google Search Central blog: Soft 404'lere veda: https://developers.google.com/search/blog/2008/08/farewell-to-soft-404s
- MDN: 404 Not Found: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404
- MDN: 410 Gone: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/410

Bu yazı eğitim amaçlıdır.

Hazırlayan: AlestaSoft
