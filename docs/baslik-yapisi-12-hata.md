# Sayfa başlıkları (h1–h6): doğru sıra ve 12 sık hata

Bir web sayfasında başlıklar yalnızca büyük yazı değildir. Ekran okuyucu kullanan biri sayfayı başlıktan başlığa atlayarak gezer; arama motorları ve çeviri araçları da başlıklardan sayfanın konusunu çıkarır. Bu yazı, başlık düzeninin nasıl kurulacağını ve en sık yapılan 12 hatayı anlatır.

## Başlıklar neden önemli?

- Görme engelli kullanıcılar sayfayı baştan sona dinlemek yerine başlık listesine bakıp istedikleri bölüme atlar.
- Klavye ile gezenler ve uzun sayfayı hızlı taramak isteyenler için başlıklar sayfanın haritasıdır.
- WCAG 2.2 ölçütlerinden 1.3.1 (Bilgi ve İlişkiler, A seviyesi) görsel olarak başlık gibi görünen şeyin kodda da başlık olarak işaretlenmesini ister. 2.4.6 (Başlıklar ve Etiketler, AA seviyesi) başlıkların konuyu anlatmasını ister.

## Temel kural

Başlıklar bir kitabın içindekiler listesi gibi düşünülmelidir:

1. Sayfanın ana konusu için bir h1.
2. Ana bölümler h2.
3. Bir h2'nin alt bölümleri h3, onun altı h4 ve böyle devam eder.
4. Başlık seviyesi görünüşe göre değil, içeriğin hiyerarşisine göre seçilir. Boyut ve renk stil dosyasından ayarlanır.

## 12 sık hata

### 1. Başlığı yalnızca kalın ve büyük yazıyla yapmak
Editörde yazıyı kalın yapıp puntosunu büyütmek göze başlık gibi görünür, ama ekran okuyucu bunu düz paragraf sayar. Başlık için editörün başlık biçimini kullanın.

### 2. Başlığı küçük yazı istediği için seçmek
"h2 çok büyük, h4 kullanayım" demek hiyerarşiyi bozar. Doğrusu h2'yi seçip boyutunu stil ile küçültmektir.

### 3. Sayfada hiç h1 olmaması
Sayfanın ne hakkında olduğunu söyleyen bir ana başlık bulunmalıdır. Çoğu tema h1'i site adına verir ve yazı başlığı h2 olarak kalır; bu durumda yazı sayfalarında h1 yazı başlığı olmalıdır.

### 4. Birden fazla h1 kullanmak
Standart birden fazla h1'e kesin bir yasak koymaz, ancak tek h1 hem okuyucu hem araçlar için en anlaşılır düzendir. Her sayfada tek ve o sayfaya özgü bir h1 hedefleyin.

### 5. Seviye atlamak
h2'den doğrudan h4'e geçmek içindekiler listesinde bir basamak eksik bırakmak gibidir. Okuyucu bir bölümün kaybolduğunu düşünür. Seviyeleri sırayla inin; yukarı çıkarken ise istediğiniz kadar atlayabilirsiniz (h4'ten h2'ye dönmek doğaldır).

### 6. Menü, kenar çubuğu ve alt bilgi başlıklarını yanlış seviyeye koymak
"Son yazılar", "Kategoriler", "Bizi takip edin" gibi yan alanlar sık sık h2 olarak işaretlenir ve ana içeriğin bölümleriyle karışır. Bunlar sayfanın ana akışının parçası değilse ya düşük seviye başlık olmalı ya da sayfa bölgesi (nav, aside, footer) ile ayrılmalıdır.

### 7. Başlıkları süs için kullanmak
Boşluk bırakmak, çerçeve çizmek ya da yazıyı vurgulamak için h3 kullanmak, ekran okuyucu listesini anlamsız satırlarla doldurur. Başlık yalnız bir bölümü adlandırdığında kullanılır.

### 8. Boş başlık bırakmak
Editörde bir satır boşluk bırakıp başlık biçimi uygulamak, ekran okuyucuda "başlık, seviye 2" diye okunan ama içi boş bir satır oluşturur. Yayından önce boş başlıkları temizleyin.

### 9. Başlıkların içeriği anlatmaması
"Devamı", "Detaylar", "Bilgi" gibi başlıklar başlık listesinde tek başına bir şey söylemez. Başlığı listeden tek başına okuyan biri bölümün konusunu anlayabilmelidir.

### 10. Başlığı resim içine koymak
Başlık metni görselin içinde duruyorsa ekran okuyucu, çeviri aracı ve arama motoru onu okuyamaz. Başlık gerçek metin olsun; görsel gerekiyorsa arka plan olarak kullanın.

### 11. Başlık sırasının görsel sıradan farklı olması
Stil dosyası ile sütunlar yer değiştirdiğinde ekranda görünen sıra ile kodlardaki sıra ayrışabilir. Ekran okuyucu kod sırasını izler. Görünen sırayı değiştirdiyseniz başlık akışını da gözden geçirin.

### 12. Uzun sayfayı hiç bölmemek
Başlıksız beş bin kelimelik bir yazı, okuyucuyu da araçları da yorar. Her ana fikir için bir ara başlık ekleyin; ara başlıklar kısa ve konuyu açık anlatan cümleler olsun.

## Nasıl kontrol edilir?

- Tarayıcı eklentilerinin başlık yapısı görünümü sayfadaki h1–h6 sırasını liste olarak gösterir. Listeyi baştan sona okuyun: sayfanın konusunu anlatıyor mu, atlanan seviye var mı?
- Ekran okuyucunun başlık listesini açın (Windows'ta NVDA ücretsizdir) ve yalnız başlıklarla gezmeyi deneyin.
- Stil dosyasını kapatıp sayfaya bakın. Başlıklar hâlâ başlık gibi duruyorsa işaretleme doğrudur.

## Yayın öncesi kontrol listesi

- Sayfada tek bir h1 var ve sayfanın konusunu anlatıyor.
- Seviyeler sırayla iniyor, atlama yok.
- Başlık seçimi boyuta göre değil hiyerarşiye göre yapılmış.
- Kalın yazıyla yapılmış sahte başlık yok.
- Boş başlık yok.
- Menü ve yan alan başlıkları ana akışı bozmuyor.
- Başlıklar tek başına okunduğunda anlamlı.
- Başlık metni görselin içinde değil.
- Uzun yazılar ara başlıklarla bölünmüş.

## Resmî kaynaklar

- W3C WAI, Başlıklar eğitimi: https://www.w3.org/WAI/tutorials/page-structure/headings/
- WCAG 2.2, Bilgi ve İlişkiler (1.3.1): https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- WCAG 2.2, Başlıklar ve Etiketler (2.4.6): https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html

Bu yazı eğitim amaçlıdır; hukuki görüş değildir.

Hazırlayan: AlestaSoft
