# Renk kontrastı: sitenizdeki yazıların okunup okunmadığını nasıl anlarsınız? 12 sık hata

Açık gri zemin üzerinde daha açık gri yazı şık görünebilir. Ama güneşli bir günde telefon ekranına bakan biri, yaşlı bir okur ya da hafif görme zorluğu olan biri o yazıyı seçemez. Renk kontrastı, yazı ile zemin arasındaki parlaklık farkıdır ve ölçülebilir. Bu yazıda ölçütün ne dediğini, nasıl kontrol edeceğinizi ve en sık yapılan 12 hatayı bulacaksınız.

## Kontrast oranı nedir?

Kontrast oranı, iki rengin parlaklığı karşılaştırılarak hesaplanan bir sayıdır. En düşük değer 1:1 (aynı renk), en yüksek değer 21:1 (beyaz zemin üzerinde siyah yazı) olur. Sayı büyüdükçe okunabilirlik artar.

Erişilebilirlik yönergesi WCAG 2.2, üç ayrı eşik tanımlar:

- Normal boyuttaki yazı için en az 4,5:1 (AA düzeyi).
- Büyük yazı için en az 3:1. W3C, büyük yazıyı 18 punto ve üzeri ya da 14 punto kalın yazı olarak tarif eder. Bu, ekranda kabaca 24 piksel ya da 18,5 piksel kalın yazıya denk gelir.
- Düğme kenarı, form alanı çerçevesi, simge gibi arayüz parçaları için en az 3:1 (Metin Dışı Kontrast, AA düzeyi).

Eşikler yuvarlanmaz. 4,49:1 değeri 4,5:1 şartını sağlamaz.

Daha sıkı bir ölçüt de var: AAA düzeyinde normal yazı için 7:1, büyük yazı için 4,5:1 istenir. Her sayfada bunu sağlamak zorunda değilsiniz ama uzun metinlerde hedeflemek okuru rahatlatır.

## Nasıl ölçülür?

1. Tarayıcının geliştirici araçlarında bir yazı öğesini seçin. Renk seçici, o yazının kontrast oranını gösterir ve eşiği geçip geçmediğini işaretler.
2. İki rengin onaltılık değerini herhangi bir kontrast hesaplama aracına girin. Çok sayıda ücretsiz araç var; hepsi aynı formülü kullanır.
3. Lighthouse ya da benzeri bir erişilebilirlik denetimi çalıştırın. Düşük kontrastlı yazıları listeler ama görselin üzerindeki yazıyı çoğu zaman yakalayamaz; onu gözle kontrol etmeniz gerekir.
4. Ekran görüntüsünü gri tonlamaya çevirin. Gri halde ayırt edemediğiniz bölümler büyük olasılıkla kontrast sorunludur.

## Sık yapılan 12 hata

### 1. Açık gri yazı, beyaz zemin
Yardımcı metinler, tarihler, dipnotlar çoğunlukla "dikkat çekmesin" diye çok açık griyle yazılır. Oysa bu metinler de içeriğin parçasıdır. Beyaz zeminde 4,5:1 için yazı rengi yaklaşık olarak orta-koyu griden daha açık olmamalı.

### 2. Yer tutucu metinler (placeholder)
Form alanlarının içindeki silik örnek metinler genellikle eşiğin altında kalır. Ayrıca yazı yazmaya başlayınca kaybolurlar. Alanın ne olduğunu placeholder'a bırakmayın, görünür bir etiket kullanın; placeholder kullanacaksanız yine de 4,5:1'i sağlayın.

### 3. Renkli zemin üzerinde beyaz yazı
Sarı, açık yeşil, turuncu ya da açık mavi düğmelerde beyaz yazı sık görülür ve çoğu zaman 3:1'e bile ulaşmaz. Marka renginiz açıksa yazıyı koyu yapın ya da zemini koyulaştırın.

### 4. Görselin üzerine yazılan başlık
Fotoğraf boyunca değişen parlaklık, aynı başlığın bir yerde okunup başka yerde kaybolmasına yol açar. Çözüm: yazının arkasına yarı saydam düz bir şerit koymak ya da fotoğrafı bu alanda koyulaştırmak. Mobil ve masaüstünde fotoğraf farklı kırpılıyorsa ikisini de ayrı ayrı kontrol edin.

### 5. Bağlantıyı yalnızca renkle ayırmak
Bağlantının çevresindeki metinden tek farkı renkse, renk körlüğü olan okur onu göremez. Altı çizili yazmak ya da kalın yapmak en basit çözümdür. Renkle ayırıyorsanız bağlantı rengi ile çevre metin arasında en az 3:1 fark olmalı ve ayrıca bağlantı rengi zemine karşı 4,5:1'i sağlamalı.

### 6. Hata ve başarı mesajlarını yalnızca renkle göstermek
Kırmızı çerçeve "hata", yeşil çerçeve "tamam" demek olabilir ama renkleri ayırt edemeyen biri için ikisi aynıdır. WCAG'ın Renk Kullanımı ölçütü (A düzeyi), bilginin yalnızca renkle iletilmemesini ister. Mesajın yanına metin ve simge ekleyin: "Telefon numarası eksik" gibi.

### 7. Odak çerçevesini kaldırmak ya da silik bırakmak
Klavye ile gezen okur, hangi öğede olduğunu odak çerçevesinden anlar. Çerçeveyi tamamen silmek büyük bir erişilebilirlik hatasıdır. Silik bırakmak da öyle: odak göstergesi komşu renklere karşı en az 3:1 olmalı.

### 8. Form alanı çerçevesinin görünmemesi
Çok açık gri çerçeveli bir giriş kutusu beyaz sayfada kaybolur. Alanın nerede olduğunu anlamayı sağlayan görsel bilgi 3:1 şartına tabidir. Çerçeve ya da zemin farkı bunu sağlamalı.

### 9. Pasif görünen ama aslında aktif düğmeler
Bazı tasarımlar etkin düğmeyi bile açık renkle gösterir; kullanıcı düğmenin tıklanabilir olduğunu anlamaz. Gerçekten devre dışı olan öğeler kontrast şartından muaftır, ama etkin öğeler değildir. İkisini birbirinden net ayırın.

### 10. Seçili durumu belli etmeyen sekmeler ve menüler
Seçili sekme ile seçili olmayanlar arasındaki fark yalnızca çok hafif bir ton ise okur hangi sayfada olduğunu kaçırır. Seçili durumu belirten çizgi, zemin ya da simge komşu renklere karşı 3:1 sağlamalı.

### 11. Koyu temada kontrastı denememek
Koyu tema ekliyorsanız renkleri tersine çevirmek yetmez. Koyu gri zemin üzerinde orta gri yazı kolayca 4,5:1'in altına düşer. Her iki temayı ayrı ayrı ölçün.

### 12. Yalnızca masaüstünde bakmak
Telefonda parlaklık düşük, ekran güneş altında, yazı daha küçük olabilir. Kontrastı sınırda bırakmayın; eşiğin biraz üzerinde kalmak pratikte işe yarar. Kendi telefonunuzda dışarıda bir kez deneyin.

## Neler kontrastın dışında kalır?

W3C'nin belgesi bazı istisnaları sayar:

- Etkin olmayan (devre dışı) arayüz öğelerindeki yazı.
- Yalnızca süs amaçlı, bilgi taşımayan yazı.
- Fotoğrafın içinde tesadüfen görünen yazı, örneğin sokaktaki bir tabela.
- Logo ve marka adı yazısı.

Logonuz bu şartın dışında olsa da bir düğmenin ya da menünün içine yazdığınız yazı dışında değildir.

## Hızlı kontrol listesi

- [ ] Normal yazıların hepsi zemine karşı en az 4,5:1 mi?
- [ ] 18 punto ve üzeri ya da 14 punto kalın başlıklar en az 3:1 mi?
- [ ] Form alanı çerçeveleri, simgeler ve düğme kenarları en az 3:1 mi?
- [ ] Odak çerçevesi görünür ve en az 3:1 mi?
- [ ] Bağlantılar yalnızca renkle değil, ayrıca çizgi ya da kalınlıkla da ayrılıyor mu?
- [ ] Hata ve başarı durumları renkle birlikte metin ya da simge de taşıyor mu?
- [ ] Görselin üzerindeki yazılar hem masaüstü hem telefonda ölçüldü mü?
- [ ] Koyu tema varsa ayrıca ölçüldü mü?
- [ ] Placeholder metinleri eşiği geçiyor mu, etiket ayrıca var mı?
- [ ] Sayfa gri tonlamada denendi mi?

## Resmî kaynaklar

- W3C, WCAG 2.2 Anlama belgesi: Contrast (Minimum) — https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- W3C, WCAG 2.2 Anlama belgesi: Non-text Contrast — https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- W3C, WCAG 2.2 Anlama belgesi: Use of Color — https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- W3C, WCAG 2.2 Anlama belgesi: Contrast (Enhanced) — https://www.w3.org/WAI/WCAG22/Understanding/contrast-enhanced.html

Bu yazı eğitim amaçlıdır; yasal bir görüş değildir.

Hazırlayan: AlestaSoft
