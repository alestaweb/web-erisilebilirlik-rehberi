# Formlarda etiket ve hata mesajı: herkesin doldurabildiği form nasıl yapılır?

İletişim formu, üyelik formu, sipariş formu, bülten kaydı. Sitenizin kazandığı para ya da aldığı talep çoğunlukla bir formdan geçer. Form doldurulamıyorsa ziyaretçi sessizce gider ve siz nedenini hiç öğrenmezsiniz.

Formlarda sorun yaşayanlar yalnız ekran okuyucu kullananlar değildir. Fare kullanamayıp yalnız klavyeyle gezen biri, rengi ayırt edemeyen biri, telefonda tek elle yazan biri, formu aceleyle dolduran herkes aynı yerlerde takılır: neyi yazacağını anlamadığı alan ve neyi yanlış yaptığını söylemeyen hata mesajı.

Bu yazı site sahibi, içerik editörü ve form hazırlayan herkes içindir. Kod bilmeniz gerekmez; geliştiriciden ya da ajanstan ne isteyeceğinizi bilmeniz yeter.

## 1. Her alanın görünür bir etiketi olsun

Etiket, alanın yanında ya da üstünde duran "Ad soyad", "E-posta", "Telefon" gibi yazıdır. Üç kural yeterlidir:

- Etiket her zaman görünür olmalı. Yazmaya başlayınca kaybolan etiket, kişiyi neyi yazdığını unutmaya iter.
- Etiket, alanla teknik olarak bağlı olmalı. Bağlı değilse ekran okuyucu alana gelince "düzenleme kutusu" der, ne istediğini söylemez. Etiketin üzerine tıkladığınızda imleç alana geçiyorsa bağ doğru kurulmuş demektir. Bu deneme bir dakika sürer.
- Etiket kısa ve açık olmalı. "Bilgi" yerine "Sipariş numaranız", "Adres" yerine "Teslimat adresi".

## 2. Örnek metin etiketin yerini tutmaz

Alanın içinde silik harflerle duran ipucuna (placeholder) güvenmeyin. Sorunları şunlar:

- Yazmaya başlayınca kaybolur.
- Silik renk çoğu zaman okunacak kadar koyu değildir.
- Dolu bir alanda, kişi doldurduğu şeyin ne olduğunu göremez; sonradan kontrol etmek zorlaşır.
- Bazı ekran okuyucular bu metni hiç okumaz.

İpucu işe yarar, ama etiketin yerine değil yanına. Örneğin etiket "Telefon", ipucu "5xx xxx xx xx".

## 3. Zorunlu alanı ve biçimi önceden söyleyin

Kişi hatayı yaptıktan sonra değil, yazmadan önce bilmeli.

- Zorunlu alanları işaretleyin ve formun başında bunu bir cümleyle açıklayın: "Yıldızlı alanlar zorunludur." Yalnız yıldız yeterli değildir, çünkü yıldızın ne demek olduğunu herkes bilmez. Alan etiketine "(zorunlu)" yazmak en sağlam yoldur.
- Beklenen biçimi etiketin yanında yazın: "Doğum tarihi (gg.aa.yyyy)", "Parola (en az 12 karakter)".
- Kural çok uzunsa alandan önce, kısa bir not olarak verin. Kişi hatayı gördükten sonra kuralı keşfetmek zorunda kalmasın.

## 4. Hata mesajı üç şeyi söylemeli

Kötü hata mesajı: "Geçersiz giriş." İyi hata mesajı üç soruyu cevaplar:

1. Hangi alanda hata var?
2. Sorun ne?
3. Nasıl düzeltilir?

Örnekler:

- "E-posta: adresinizde @ işareti yok. Örnek: ad@ornek.com"
- "Telefon: 10 haneli yazın, başında 0 olmadan. Örnek: 5551234567"
- "Parola: en az 12 karakter gerekiyor, şu an 9 karakter var."

Ayrıca mesajda suçlayıcı dil kullanmayın. "Yanlış girdiniz" yerine "Adres biçimi eksik görünüyor" demek, kişiyi formdan soğutmaz.

## 5. Hatayı yalnız renkle göstermeyin

Alanın çerçevesini kırmızıya boyayıp başka bir şey yapmazsanız, rengi ayırt edemeyen biri hatayı hiç fark etmez. Sebep görmeyen ekran okuyucu kullanıcısı için de durum aynıdır.

- Hata mesajı yazıyla verilsin.
- Yanına bir simge ya da "Hata:" sözcüğü eklensin.
- Mesaj, ilgili alanın hemen yanında ya da altında dursun. Sayfanın tepesinde tek bir kırmızı kutu varsa, kişi hangi alana döneceğini bulamaz.

## 6. Hata olunca kişiyi hataya götürün

Gönder düğmesine basıldı ve üç alan hatalı. Sayfa yenilendi, hiçbir şey olmamış gibi duruyor. Ekran okuyucu kullanıcısı bunu yeni bir sayfa gibi baştan dinlemek zorunda kalır; klavye kullanan kişi ise odağı yine sayfanın başında bulur.

Çözüm basit:

- Formun üstünde kısa bir özet: "3 alanda düzeltme gerekiyor." Her satır ilgili alana bağlantı olsun.
- Odak bu özete ya da ilk hatalı alana taşınsın.
- Kişinin yazdığı doğru bilgiler silinmesin. Hata yüzünden formun tamamını yeniden doldurmak, en sık görülen vazgeçme nedenlerindendir.

## 7. Aynı bilgiyi iki kez istemeyin

WCAG 2.2 ile gelen kurallardan biri, aynı oturumda daha önce verilmiş bilginin tekrar sorulmamasıdır. Teslimat adresiyle fatura adresi aynıysa "Fatura adresim teslimat adresimle aynı" kutusu koyun. İkinci adım, ilk adımda yazılanı hazır getirsin. Ancak güvenlik gerektiren durumlar (parolayı doğrulamak gibi) bunun dışındadır.

## 8. Tarayıcının otomatik doldurmasına izin verin

Ad, e-posta, telefon, adres gibi alanlar tarayıcı ya da telefon tarafından tek dokunuşla doldurulabilir. Bu, el titremesi olan, yazmakta zorlanan ya da telefonda küçük klavyeyle uğraşan biri için büyük kolaylıktır. Form hazırlayan kişiden alanların amaçlarının tarayıcıya tanıtılmasını isteyin. Doğru yapılmışsa tarayıcı adı, e-postayı, adresi kendisi önerir. Bunu denemek için telefonunuzda formu açın: öneri çıkıyorsa iş tamam demektir.

## 9. Parola ve doğrulama kodu alanlarına dikkat

- Parola alanına yapıştırmayı engellemeyin. Parola yöneticisi kullanan kişi böylece güvenli parola kullanabilir. Yapıştırmayı engellemek güvenlik sağlamaz, tersine zayıf parola seçmeye iter.
- SMS ile gelen kodu elle yazmak zorunda bırakmayın; telefon bu kodu öneriyorsa kabul edin.
- Yalnız "resimdeki harfleri yaz" gibi tek yollu doğrulama koymayın; alternatifi olsun.

## 10. Önemli işlemlerde son bir kontrol imkânı verin

Sipariş vermek, ödeme yapmak, kalıcı bir kayıt silmek gibi geri dönüşü zor işlemlerde en az biri olmalı:

- Gönderdikten sonra belirli bir süre içinde geri alma
- Göndermeden önce bilgileri gösteren bir özet sayfası
- Hata varsa düzeltme fırsatı

Yanlış basılan bir düğmenin faturası kişiye çıkmamalı.

## 11. Gönderildi mesajını da duyurun

"Mesajınız gönderildi" yazısı ekranda belirdiğinde, ekran okuyucu kullanıcı bunu fark etmeyebilir. Başarı ya da hata mesajlarının yardımcı teknolojiye otomatik bildirilmesini form hazırlayana söyleyin. Ayrıca başarı mesajı kısa bir sonraki adımı da içersin: "Talebiniz alındı. Yanıtı iki iş günü içinde e-postanıza göndereceğiz."

## En sık yapılan 10 hata

1. Etiket yok, yalnız silik ipucu var.
2. Etiket alanla bağlı değil; etiketine tıklayınca alana gidilmiyor.
3. Zorunlu alan yalnız renkle ya da yalnız yıldızla belirtilmiş.
4. Hata mesajı "Geçersiz giriş" gibi muğlak.
5. Hata yalnız kırmızı çerçeveyle gösteriliyor.
6. Hatada sayfa yenileniyor, yazılanlar siliniyor.
7. Odak hata özetine taşınmıyor.
8. Parola alanına yapıştırma engellenmiş.
9. Aynı bilgi iki ayrı adımda isteniyor.
10. Başarı mesajı yalnız göze görünüyor.

## Kendi formunuzu 10 dakikada deneyin

1. Fareyi bırakın, yalnız Tab ve Enter ile formu doldurun. Her alana ulaşabiliyor, her düğmeyi basabiliyor musunuz?
2. Formu boş gönderin. Hata mesajları anlaşılır mı, hangi alanda olduğu belli mi?
3. Sayfayı siyah beyaz görüntüleyin ya da ekran görüntüsünü gri tonlamaya çevirin. Hatalar hâlâ fark ediliyor mu?
4. Telefonunuzda formu açın. Alanlar otomatik doluyor mu?
5. Bir hata yapın, düzeltin. Yazdıklarınız silinmeden kaldı mı?
6. Bir arkadaşınıza formu verin, tek kelime açıklama yapmadan doldurmasını izleyin. Takıldığı yer sizin düzeltmeniz gereken yerdir.

## Kontrol listesi

- [ ] Her alanın görünür etiketi var
- [ ] Etiketine tıklayınca imleç alana geçiyor
- [ ] İpucu etiketin yerine değil yanına konmuş
- [ ] Zorunlu alanlar yazıyla belirtilmiş
- [ ] Beklenen biçim (tarih, telefon, parola kuralı) önceden yazılmış
- [ ] Hata mesajı alanı, sorunu ve çözümü söylüyor
- [ ] Hata yalnız renkle gösterilmiyor
- [ ] Hatada odak hata özetine ya da ilk hatalı alana gidiyor
- [ ] Doğru girilen bilgiler hatada silinmiyor
- [ ] Parola alanına yapıştırma serbest
- [ ] Aynı bilgi aynı oturumda iki kez istenmiyor
- [ ] Geri dönüşü zor işlemlerde özet ya da geri alma var
- [ ] Başarı ve hata mesajları yardımcı teknolojiye bildiriliyor

## Resmî ve güvenilir kaynaklar

- **W3C WAI — Formlar eğitimi** — https://www.w3.org/WAI/tutorials/forms/
- **W3C WAI — Etiketler** — https://www.w3.org/WAI/tutorials/forms/labels/
- **W3C WAI — Kullanıcı bildirimleri** — https://www.w3.org/WAI/tutorials/forms/notifications/
- **WCAG 2.2 — 3.3.1 Hata tanımlama** — https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html
- **WCAG 2.2 — 3.3.2 Etiketler ya da yönergeler** — https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html
- **WCAG 2.2 — 3.3.3 Hata önerisi** — https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html
- **WCAG 2.2 — 3.3.7 Gereksiz tekrarlanan giriş** — https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html

*Bu yazı eğitim amaçlıdır, hukuki görüş değildir. Yasal erişilebilirlik yükümlülüğünüzü yürürlükteki metinden ve ilgili kurumdan teyit edin.*

---

*Hazırlayan: AlestaSoft*
