# Sitenizin telefondaki görünümü: kontrol listesi ve 12 sık hata

Bir sitenin ziyaretçilerinin çoğu telefondan gelir. Masaüstünde düzgün görünen sayfa telefonda küçük yazıyla, yan kaydırmayla ya da basılamayan düğmelerle karşınıza çıkabilir. Google da arama sonuçlarında sayfanın telefon sürümünü esas alır. Bu yazı, kendi sitenizi telefonda nasıl deneyeceğinizi ve en sık yapılan 12 hatayı anlatır.

## Önce kendiniz deneyin

Gerçek bir telefon her zaman en iyi sınavdır. Elinizde birden fazla cihaz yoksa tarayıcının geliştirici araçlarındaki cihaz simülasyonu da iş görür. Şu beş şeye bakın:

1. Sayfa ekrana sığıyor mu, yoksa yana kaydırma çıkıyor mu?
2. Yazıları yakınlaştırmadan okuyabiliyor musunuz?
3. Menü, arama ve sepet gibi düğmelere parmakla rahatça basabiliyor musunuz?
4. Form doldururken doğru klavye açılıyor mu (e-posta için @ işaretli, telefon için rakamlı)?
5. Yavaş bir bağlantıda sayfa makul sürede açılıyor mu?

## Sık yapılan 12 hata

### 1. Ekran genişliği bildirimi eksik

Sayfanın başlığında viewport meta etiketi yoksa telefon sayfayı masaüstü genişliğinde çizip küçültür. Yazılar ufalır, ziyaretçi sürekli yakınlaştırmak zorunda kalır. Etiket, sayfanın cihaz genişliğine göre çizilmesini söyler. MDN belgesi bu etiketin ne yaptığını ayrıntılı anlatır.

### 2. Sabit genişlikli öğeler

Tablolar, görseller ve gömülü videolar piksel olarak sabit genişlikte verilirse dar ekrandan taşar. Genişlikleri yüzde ya da en çok kapsayıcı kadar olacak şekilde tanımlayın. Geniş tablolar için kendi içinde yatay kaydırılan bir kutu kullanın, sayfanın tamamı yana kaymasın.

### 3. Çok küçük yazı

Gövde yazısını telefonda zor okunacak kadar küçük bırakmak ziyaretçiyi yoruyor. Gövde metni için yaygın uygulama 16 piksel civarıdır. Yazı boyutunu sabit pikselle kilitlemek yerine tarayıcı ayarına saygı gösteren göreli birimler kullanın; böylece yazı boyutunu büyüten kullanıcı da sorun yaşamaz.

### 4. Dokunma hedefleri küçük ve bitişik

Parmak, fare imleci kadar hassas değildir. WCAG 2.2 başarı ölçütü 2.5.8, işaretçi girdisi için hedefin en az 24 x 24 CSS pikselde olmasını ister. Daha küçük hedefler, çevrelerinde 24 piksellik boşluk kalacak biçimde yerleştirilirse kabul edilir. Alt alta dizilmiş küçük bağlantılar ve yan yana sıkışmış simgeler en sık ihlal edilen yerlerdir. Rahat kullanım için pratikte bundan daha büyük hedefler daha iyidir.

### 5. Üzerine gelince açılan menüler

Fareyle üzerine gelince açılan menülerin telefonda karşılığı yoktur. Menü, dokunmayla açılıp kapanmalı; alt menü öğeleri de dokunmayla ulaşılabilir olmalıdır.

### 6. Ekranı kaplayan açılır pencereler

Sayfa açılır açılmaz tüm ekranı kaplayan bülten, çerez ya da uygulama indirme pencereleri telefonda içeriği kapatır. Kapatma düğmesi küçükse ya da ekranın dışına taşıyorsa ziyaretçi siteden çıkar. Pencereyi küçük tutun, kapatma düğmesini rahat basılır yapın.

### 7. Masaüstünde olup telefonda olmayan içerik

Google, sitenin telefon sürümünü dizine eklemek için esas alır. Telefon sürümünde metin, görsel, video ya da yapılandırılmış veri eksikse bu içerik aramada hiç görünmeyebilir. Masaüstü ve telefon sürümlerinde aynı içeriğin bulunduğundan emin olun. Google'ın mobil öncelikli dizinleme belgesi bu konuda kontrol listesi verir.

### 8. Görseller telefonda gereksiz büyük

Masaüstü için hazırlanmış 3000 piksel genişliğindeki görsel telefona olduğu gibi inerse hem veri hem zaman harcar. Farklı ekran boyutları için uygun boyutta görsel sunun, ilk ekranın dışındaki görselleri geç yükleyin.

### 9. Yanlış klavye tipi

Telefon numarası alanında harf klavyesi açılması, ziyaretçiyi gereksiz yere yorar. E-posta, telefon ve sayı alanlarında ilgili girdi türünü kullanın; tarayıcı doğru klavyeyi kendisi açar.

### 10. Yatay yönde bozulan sayfa

Çoğu kişi telefonu yan çevirip kullanır. Sayfayı yalnızca dik yönde denediyseniz yatay modda taşma ya da kesilme olup olmadığına da bakın. Ekran yönünü kilitlemek, erişilebilirlik açısından gerekmedikçe doğru değildir.

### 11. Yakınlaştırmayı kapatmak

Viewport etiketinde kullanıcının yakınlaştırmasını engelleyen ayarlar, görme güçlüğü çeken ziyaretçiler için ciddi bir engeldir. Yakınlaştırmayı kapatmayın.

### 12. Yalnızca hızlı bağlantıda deneme

Siteyi kendi ofisinizdeki hızlı bağlantıda denemek yanıltır. Tarayıcı araçlarında bağlantıyı yavaşlatıp sayfanın açılışını izleyin. İçerik gecikiyorsa ya da yerleşim açılış sırasında sıçrıyorsa ilk ekrandaki görselleri ve yazı tiplerini gözden geçirin.

## Kısa kontrol listesi

- Viewport etiketi var ve yakınlaştırma serbest.
- Sayfa hiçbir ekran genişliğinde yana kaymıyor.
- Gövde yazısı yakınlaştırmadan okunuyor.
- Dokunma hedefleri en az 24 x 24 piksel ya da yeterli boşlukla ayrılmış.
- Menü ve alt menüler dokunmayla çalışıyor.
- Açılır pencereler içeriği kapatmıyor, kapatma düğmesi rahat basılıyor.
- Telefon ve masaüstü sürümlerinde aynı içerik var.
- Görseller telefona uygun boyutta ve ilk ekran dışındakiler geç yükleniyor.
- Form alanlarında doğru klavye açılıyor.
- Yatay ve dikey yönde sayfa düzgün.
- Yavaş bağlantıda açılış denendi.

## Resmî ve güvenilir kaynaklar

- W3C WCAG 2.2, Anlama belgesi 2.5.8 Hedef Boyutu (Asgari): https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- MDN, Viewport meta etiketi: https://developer.mozilla.org/en-US/docs/Web/HTML/Viewport_meta_tag
- Google Search Central, Mobil öncelikli dizinleme en iyi uygulamaları: https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing
- web.dev, Duyarlı web tasarımı temelleri: https://web.dev/articles/responsive-web-design-basics

Bu yazı eğitim amaçlıdır. Teknik ayrıntılar zamanla değişebilir; uygulamadan önce yukarıdaki kaynakları kontrol edin.

Hazırlayan: AlestaSoft
