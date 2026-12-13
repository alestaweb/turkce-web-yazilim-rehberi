# Sitenizdeki görseller: boyut, biçim ve geç yükleme için 12 sık hata

Bu yazı, kendi sitesini yöneten ya da yaptıran herkes için hazırlandı. Bir sayfanın indirme boyutunun büyük kısmı çoğu zaman görsellerden gelir. Görselleri doğru hazırlamak, sayfayı hızlandırmanın en az emek isteyen yollarından biridir. Aşağıda sık yapılan 12 hatayı ve doğrusunu bulacaksınız.

## Önce üç kavram

- **Boyut (piksel):** Görselin genişliği ve yüksekliği. Ekranda 400 piksel genişliğinde görünecek bir görseli 4000 piksel olarak yüklemek, ziyaretçiye gereksiz yere on kat fazla veri indirtmektir.
- **Sıkıştırma ve biçim:** JPEG, PNG, WebP gibi biçimler aynı görseli farklı dosya boyutlarıyla saklar. Fotoğraflar için kayıplı sıkıştırma, logo ve çizimler için kayıpsız ya da vektör biçim uygundur.
- **Geç yükleme (lazy loading):** Henüz ekrana girmeyen görselleri sayfa açılırken indirmeyip, ziyaretçi yaklaştıkça indirmek.

## 12 sık hata

### 1. Görseli olduğundan büyük yüklemek
Telefondan çıkan 4000 pikselik fotoğrafı doğrudan siteye yüklemek yaygın bir hatadır. Görselin sayfada en fazla ne kadar yer kaplayacağına bakın ve o boyutun yaklaşık iki katını (yüksek çözünürlüklü ekranlar için) geçmeyin.

### 2. Her görsel için tek boyut kullanmak
Masaüstünde 1200 piksel gereken görsel, telefonda 400 piksel yeter. Tarayıcıya birden fazla boyut sunarsanız her cihaz kendisine uygun olanı seçer. Birçok site yönetim sistemi bunu otomatik yapar; ayarını kontrol edin.

### 3. Fotoğrafı PNG olarak kaydetmek
PNG kayıpsızdır ve fotoğraflarda çok büyük dosyalar üretir. Fotoğraf için JPEG ya da WebP, logo ve basit çizimler için PNG ya da SVG tercih edin.

### 4. Sıkıştırmayı hiç denememek
Kayıplı biçimlerde kalite ayarını biraz düşürmek, gözle fark edilmeden dosya boyutunu belirgin biçimde küçültür. Birkaç farklı görselde deneyin ve sonucu kendi gözünüzle onaylayın.

### 5. Yeni biçimleri bilmemek
WebP gibi daha yeni biçimler, aynı görünümde çoğunlukla daha küçük dosya verir. Yaygın tarayıcıların çoğu WebP'yi destekliyor; yine de ziyaretçilerinizin kullandığı tarayıcılarla deneyin.

### 6. Animasyonlu GIF kullanmak
GIF dosyaları, aynı hareketin kısa video biçimine göre çok daha büyük olur. Uzun animasyonlar için sessiz, döngülü video daha hafif bir çözümdür.

### 7. Sayfanın en üstündeki görseli geç yüklemek
Geç yükleme yararlıdır ama her görsele uygulanmaz. Sayfa açıldığında hemen görünen görseller, özellikle sayfadaki en büyük görsel, geç yüklenmemelidir. Aksi halde sayfa daha geç belirir ve hız raporundaki en büyük öğe süresi uzar.

### 8. Sayfanın altındaki görselleri geç yüklememek
Tersi de hata: yüzlerce görselin olduğu uzun bir haber ya da ürün listesinde, ekranın altındaki görseller de sayfa açılırken indiriliyorsa ziyaretçi hiç görmeyeceği veriyi indirmiş olur. Ekrana girmeyen görselleri geç yükleyin.

### 9. Genişlik ve yükseklik bilgisini vermemek
Tarayıcı, görselin boyutunu bilmiyorsa yer ayırmaz. Görsel inince metin aşağı kayar. Bu kayma, hız raporlarındaki yerleşim kayması ölçüsünü bozar ve okurken rahatsız eder. Her görsel için genişlik ve yükseklik bilgisini verin.

### 10. Dosya adını ve alternatif metni boş bırakmak
"IMG_4821" gibi adlar ve boş alternatif metin, hem erişilebilirlik hem arama için fırsat kaçırmaktır. Dosyayı konusunu anlatan kısa bir adla kaydedin; anlam taşıyan görseller için alternatif metin yazın, yalnızca süs olan görselleri boş bırakın.

### 11. Başkasının görselini doğrudan bağlamak
Başka bir siteden görselin adresini kopyalayıp kendi sayfanıza koymak hem telif sorunu doğurur hem de o site görseli kaldırdığında sayfanızda boş kutu bırakır. Görseli kendiniz hazırlayın ya da kullanım hakkı olan bir kaynaktan alıp kendi sunucunuzdan yayınlayın.

### 12. Yayından sonra ölçmemek
Yaptığınız değişikliğin işe yarayıp yaramadığını görmek için önce ve sonra ölçün. Google'ın ücretsiz sayfa hızı aracı hangi görselin büyük olduğunu doğrudan listeler.

## Kontrol listesi

- [ ] Hiçbir görsel ekranda göründüğünün iki katından büyük boyutla yüklenmiyor
- [ ] Fotoğraflar JPEG ya da WebP, logolar SVG ya da PNG
- [ ] Sıkıştırma kalitesi gözle denendi
- [ ] Animasyonlu GIF yerine kısa video düşünüldü
- [ ] Sayfanın en üstündeki görsel geç yüklenmiyor
- [ ] Ekranın altındaki görseller geç yükleniyor
- [ ] Her görselin genişlik ve yükseklik bilgisi var
- [ ] Anlamlı görsellerde alternatif metin var
- [ ] Görseller kendi sunucunuzdan yayınlanıyor, kullanım hakları var
- [ ] Değişiklikten önce ve sonra hız ölçüldü

## Kaynaklar

- web.dev: Browser-level image lazy loading for the web (https://web.dev/articles/browser-level-image-lazy-loading)
- web.dev: Optimize your images (https://web.dev/learn/images/performance-issues)

Bu yazı genel bilgilendirme amaçlıdır; sitenizin yapısına göre uygulama değişebilir.

Hazırlayan: AlestaSoft — İzmir
