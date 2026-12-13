# Klavye ile gezinme: sitenizi fare olmadan deneyin ve 12 sık hata

Her ziyaretçi fare kullanmaz. Hareket kısıtı olanlar, ekran okuyucu kullananlar, bileği ağrıyanlar ve sadece hızlı olmak isteyenler Tab, Shift+Tab, Enter, Boşluk, ok tuşları ve Esc ile gezer. Sitenizin klavyeyle kullanılamıyor olması, bu kişiler için sitenin hiç çalışmaması demektir.

İyi haber şu: bunu test etmek için araç gerekmez. Fareyi bir kenara koyun ve sitenizde bir sipariş ya da iletişim formu doldurmayı deneyin.

## 5 dakikalık deneme

1. Sayfayı açın, fareye dokunmadan Tab tuşuna basın.
2. İlk Tab'ta ne olduğuna bakın. İdeal olan, sayfanın başında "Ana içeriğe geç" gibi bir bağlantının çıkmasıdır.
3. Tab ile sayfada ilerleyin. Her adımda odağın nerede olduğunu gözünüzle takip edebiliyor musunuz?
4. Menüleri, açılır listeleri, pencereleri ve formları sadece klavyeyle açıp kapatmayı deneyin.
5. Bir yerde sıkışıp kalırsanız ya da odak ekrandan kaybolursa, not alın. Bulduğunuz her sorun gerçek bir ziyaretçiyi de durdurur.

## Hangi ölçütlerle ilgili?

WCAG 2.2 rehberinde bu konu birkaç ölçüte dağılır. Hepsi A ya da AA düzeyindedir, yani çoğu uyum beklentisinde karşınıza çıkar.

- 2.1.1 Klavye (A): Fareyle yapılan her işlem klavyeyle de yapılabilmelidir.
- 2.1.2 Klavye tuzağı olmaması (A): Odak bir bileşene girdiyse klavyeyle çıkabilmelidir.
- 2.4.1 Bloklara atlama (A): Her sayfada tekrarlanan menüyü atlayıp içeriğe geçmenin bir yolu olmalıdır.
- 2.4.3 Odak sırası (A): Sıra, sayfanın anlamına uygun ve mantıklı olmalıdır.
- 2.4.7 Odak görünürlüğü (AA): Odaklanan öğe gözle ayırt edilebilmelidir.
- 2.4.11 Odak gizlenmemesi, asgari (AA, WCAG 2.2'de yeni): Odaklanan öğe, sizin eklediğiniz içerik tarafından tamamen örtülmemelidir.

## 12 sık hata

### 1. Odak çerçevesini kaldırmak
Tasarım "çirkin duruyor" diye odak çizgisini tamamen kapatmak en yaygın hatadır. Klavye kullanıcısı nerede olduğunu göremez. Çizgiyi kaldırmak yerine markanıza uyan, belirgin bir odak biçimi tasarlayın.

### 2. Odak çizgisinin arka planla karışması
Çizgi var ama zeminle aynı tonda. Hem odaklı hem odaksız hâlin yan yana nasıl göründüğüne bakın; fark ilk bakışta anlaşılmalıdır.

### 3. Tıklanabilir ama Tab'a girmeyen öğeler
Düğme gibi davranan ama gerçek düğme olmayan bir kutu, klavyeyle hiç seçilemez. Mümkünse tarayıcının kendi düğme ve bağlantı öğelerini kullanın; bunlar klavye desteğini hazır getirir.

### 4. Sadece fareyle açılan menüler
Üzerine gelince açılan menü, klavyeyle odaklanınca da açılmalı, içindeki bağlantılara Tab ile ulaşılabilmeli ve Esc ile kapanabilmelidir.

### 5. Klavye tuzağı
Bir video oynatıcıya, harita pencereye ya da açılır pencereye Tab ile girip çıkamamak ciddi bir engeldir. Üçüncü taraf bileşenleri ayrıca deneyin.

### 6. Açılır pencerede odağın arkada kalması
Pencere açılınca odak pencerenin içine taşınmalı, kapanınca pencereyi açan öğeye geri dönmelidir. Arkadaki sayfada gezmeye devam eden odak kullanıcıyı kaybettirir.

### 7. Yapışkan üst çubuğun odaklı öğeyi örtmesi
Sayfada hep görünen başlık çubuğu, çerez bandı ya da sohbet balonu, Tab ile gelen öğeyi tamamen kapatabilir. Aşağı doğru Tab'layıp odaklı öğenin ekranda görünür kaldığından emin olun.

### 8. Atlama bağlantısının olmaması
Her sayfada 30 menü öğesini tek tek geçmek zorunda kalan kullanıcı çabuk vazgeçer. Sayfanın en başına, odaklanınca görünen bir "içeriğe geç" bağlantısı koyun.

### 9. Mantıksız odak sırası
Görsel düzen CSS ile değiştirilince Tab sırası ekrandaki sıradan kopabilir. Odak sağa, sola, aşağı rastgele zıplıyorsa sıra bozuktur.

### 10. Tab sırasını sayılarla zorlamak
Öğelere büyük tabindex sayıları vermek sırayı bozar ve bakımı zorlaştırır. Sırayı sayfanın kaynak sırasıyla doğal tutmak çoğu zaman en sağlam yoldur.

### 11. Form hatalarının klavyeyle bulunamaması
Gönder'e basınca çıkan hata mesajı ekranın başka bir yerinde kalıyor ve odak yerinde duruyorsa, kullanıcı neyin yanlış olduğunu bulamaz. Odağı hata özetine ya da ilk hatalı alana taşıyın.

### 12. Kaydırıcı, tarih seçici, sekme gibi özel bileşenlerin ok tuşlarına yanıt vermemesi
Özel yapılmış bileşenler Tab ile gelir ama içinde ok tuşları, Enter ve Boşluk çalışmazsa yarım kalmıştır. Bu bileşenleri, beklenen tuş davranışlarını tarif eden WAI-ARIA yazım kılavuzuna göre kontrol edin.

## Kontrol listesi

- [ ] Fareyi bırakıp sipariş ya da iletişim formunu baştan sona doldurdum.
- [ ] Sayfanın başında içeriğe atlama bağlantısı var.
- [ ] Her etkileşimli öğede odak çizgisi görünüyor.
- [ ] Odak çizgisi zeminden belirgin biçimde ayrılıyor.
- [ ] Menüler ve açılır listeler klavyeyle açılıp Esc ile kapanıyor.
- [ ] Hiçbir bileşende klavye tuzağı yok.
- [ ] Açılır pencere odağı içeri alıyor ve kapanınca geri veriyor.
- [ ] Yapışkan çubuklar odaklı öğeyi örtmüyor.
- [ ] Odak sırası ekrandaki okuma sırasıyla uyumlu.
- [ ] Form hataları klavye kullanıcısına da gösteriliyor.
- [ ] Ekranı yüzde 200 büyütünce de aynı denemeyi tekrarladım.
- [ ] Mobil ekran okuyucuyla en az bir sayfayı gezdim.

## Resmî ve güvenilir kaynaklar

- W3C, WCAG 2.2 Anlama belgeleri: Keyboard (2.1.1), No Keyboard Trap (2.1.2), Bypass Blocks (2.4.1), Focus Order (2.4.3), Focus Visible (2.4.7), Focus Not Obscured Minimum (2.4.11)
- https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html
- https://www.w3.org/WAI/WCAG22/Understanding/bypass-blocks.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html

Bu yazı eğitim amaçlıdır, hukuki görüş değildir.

Hazırlayan: AlestaSoft
