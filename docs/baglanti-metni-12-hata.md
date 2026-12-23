# Bağlantı metni: "buraya tıklayın" yerine ne yazmalı? 12 sık hata

Bir sayfadaki bağlantılar, ziyaretçinin nereye gideceğini önceden söylemelidir. "Tıklayın", "devamı", "burada" gibi metinler ekranı gören biri için bile belirsizdir. Ekran okuyucu kullanan biri için ise çoğu zaman anlamsızdır: ekran okuyucular sayfadaki bütün bağlantıları tek bir liste olarak okuyabilir ve o listede on tane "devamı" yan yana durur.

Bu yazı, bağlantı metnini yazarken sık yapılan 12 hatayı ve doğrusunu anlatır. Eğitim amaçlıdır.

## Neden önemli?

- Ekran okuyucu kullanan ziyaretçiler çoğu zaman sayfayı baştan sona okumaz; bağlantı listesinden gezinir.
- Telefonda hızlı göz gezdiren herkes önce bağlantı metinlerine bakar.
- Arama motorları bağlantı metninden, gidilen sayfanın konusu hakkında ipucu alır.
- W3C'nin WCAG 2.2 ölçütlerinden 2.4.4 (Bağlantı Amacı, Bağlam İçinde) A seviyesindedir: bağlantının amacı, bağlantı metninden ya da aynı cümle, paragraf, liste öğesi ve tablo hücresi gibi bağlamdan anlaşılabilmelidir. Yalnızca bağlantı metninden anlaşılması ise AAA seviyesindeki 2.4.9'dur.

## Hata 1: "Buraya tıklayın"

Okuyan, tıkladığında ne olacağını bilmez. Onun yerine gidilecek yerin adını yazın: "Kargo iade formunu indirin".

## Hata 2: "Devamı" ve "Daha fazla" tekrarları

Haber ve blog listelerinde her özetin sonuna aynı "Devamı" bağlantısı konur. Bağlantı listesinde hepsi aynı görünür. Çözüm: başlığın kendisini bağlantı yapın ya da metne gizli bir tamamlama ekleyin ("Devamı: Yeni kargo fiyatları").

## Hata 3: Çıplak adres

Uzun bir adresin bağlantı metni olarak yazılması, ekran okuyucuda harf harf okunmasına yol açabilir. Adresin yerine sayfanın adını yazın.

## Hata 4: Aynı metin, farklı adres

Sayfada üç tane "Detaylar" bağlantısı varsa ve üçü de farklı yere gidiyorsa kullanıcı hangisinin ne olduğunu ayırt edemez. Aynı yere giden bağlantılar aynı metni, farklı yere gidenler farklı metni taşımalıdır.

## Hata 5: Bağlantının dosya olduğunu söylememek

PDF, Word ya da büyük bir video açılacaksa metinde belirtin: "Fiyat listesi (PDF, 2 MB)". Mobil kullanıcı, beklemediği bir dosyanın inmesinden hoşlanmaz.

## Hata 6: Yeni sekmede açılmayı söylememek

Bağlantı yeni sekmede açılıyorsa bunu metinde ya da bir simgeyle belirtin. Beklenmedik sekme, özellikle ekran okuyucu kullananları ve telefonda gezenleri şaşırtır. Mümkünse yeni sekmeyi yalnızca gerçekten gerektiğinde kullanın.

## Hata 7: Görsel bağlantıda alternatif metin olmaması

Yalnızca bir görselden oluşan bağlantıda, görselin alternatif metni bağlantı metni sayılır. Boş bırakılırsa bağlantı "bağlantı" diye okunur. Alternatif metne görselin tarifini değil, bağlantının gittiği yeri yazın: "Ana sayfaya dön" gibi.

## Hata 8: Bağlantıyı yalnızca renkle ayırmak

Bağlantı metni çevresindeki yazıdan sadece renkle ayrılıyorsa, renk körlüğü olan okuyucu onu göremeyebilir. Altı çizgi koruyun ya da yeterli kontrast ve ek bir işaret kullanın.

## Hata 9: Çok uzun bağlantı metni

Tam bir paragrafı bağlantı yapmak, hem listede hem sayfada kalabalık yaratır. Birkaç kelime yeterlidir: gidilecek yeri anlatan kısa bir ifade.

## Hata 10: Cümlenin başına belirsiz bağlantı koymak

Belirsiz bir bağlantı kaçınılmazsa, W3C'nin önerisi onu cümlenin başına değil sonuna koymaktır; böylece ekran okuyucu önce bağlamı okur, sonra bağlantıyı.

## Hata 11: Menüde ve altbilgide aynı belirsiz adlar

"Bilgi", "Ürünler", "Hizmetler" gibi çok genel adlar, hangi sayfaya gidildiğini söylemez. Menü adı sayfa başlığıyla uyumlu olsun.

## Hata 12: İkon bağlantısına ad vermemek

Sosyal medya ya da paylaşım simgesi olarak konan bağlantılarda metin yoksa ekran okuyucu yalnızca "bağlantı" der. Simgeye, gittiği yeri anlatan bir ad ekleyin.

## Hızlı deneme

1. Sayfadaki bağlantıları tek tek kopyalayıp alt alta yazın. Her biri tek başına ne anlatıyor?
2. Tarayıcınızın ya da bir ekran okuyucunun bağlantı listesini açın ve aynı şeyi bakın.
3. Aynı metni taşıyan ama farklı yere giden bağlantıları işaretleyin.

## Kontrol listesi

- [ ] "Buraya tıklayın", "devamı", "detay" tek başına kullanılmıyor.
- [ ] Aynı yere giden bağlantılar aynı, farklı yere gidenler farklı metin taşıyor.
- [ ] Dosya bağlantılarında tür ve boyut yazıyor.
- [ ] Yeni sekmede açılan bağlantılar belirtiliyor.
- [ ] Görsel ve simge bağlantılarının adı var.
- [ ] Bağlantılar yalnızca renkle ayrılmıyor.
- [ ] Bağlantı metinleri kısa ve gidilecek yeri anlatıyor.

## Resmî ve ek kaynaklar

- W3C, Link Purpose (In Context): https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html
- W3C, Link Purpose (Link Only): https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-link-only.html
- W3C teknik G91 (bağlantı metni): https://www.w3.org/WAI/WCAG22/Techniques/general/G91

Hazırlayan: AlestaSoft
