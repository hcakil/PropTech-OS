# 11 — Ankara Municipality E-İmar Map

## Ana bulgu

Ankara’da e-imar sistemi tek tip değildir. İlçe belediyeleri farklı yazılımlar, farklı sorgu formları ve farklı veri erişim biçimleri kullanır.

## Örnekler

### Çankaya

- Ada/parsel, adres ve haritadan sorgulama seçenekleri mevcut.
- Sistem günlük işlem/IP bilgisi gösterebiliyor.
- Bu, kullanım yoğunluğu takibi veya limit mekanizması olabileceğini düşündürür.

### Etimesgut

- Netcad/KEOS altyapısı kullanıyor gibi görünür.
- Adres, ada/parsel ve haritadan seçme akışı mevcut.

### Keçiören

- KBS tabanlı harita sistemi görülüyor.
- E-imar başvuru/işlem süreçlerinde e-Devlet girişi akışı bulunabilir.

### Yenimahalle

- Kent rehberi/e-belediye yönlendirmeleri var.
- Parsel/katman tabanlı sorgu altyapısı ayrıca incelenmeli.

## Ürün çıkarımı

Tek “belediye scraper” yoktur. İlçe bazlı connector gerekir.

Connector olgunluk seviyeleri:

1. Manual Check
2. Semi-Automated Browser Flow
3. API-like Endpoint
4. Reliable Scheduled Connector
5. Official/Contracted Data Feed

## İlk hedef

İlk 4 ilçe için veri fizibilite kartı çıkarılacak:

- Çankaya
- Etimesgut
- Keçiören
- Yenimahalle

Her kartta:

- URL
- Sorgu parametreleri
- CAPTCHA/session var mı?
- Sonuç formatı
- Plan notu var mı?
- İmar durumu indirilebilir mi?
- Günlük limit var mı?
- Hukuki kullanım notu

## Kaynak notları

- Çankaya e-imar: https://imardurumu.cankaya.bel.tr/
- Etimesgut e-imar: https://keos.etimesgut.bel.tr/imardurumu/
- ABB Askı: https://planaski.ankara.bel.tr/planaski
- ABB Kent Rehberi: https://kentrehberi.ankara.bel.tr/

---

## v0.2 Derinleşme — Çankaya

İlk detaylı ilçe kartı oluşturuldu:

- `11A_Cankaya_EImar_Feasibility_Card.md`

### Çankaya için ara karar

Çankaya e-imar ekranı MVP için değerli bir ön analiz kaynağıdır; ancak ilk sürümde planlı otomatik scraping ana bağımlılık yapılmamalıdır. Sistem, kullanıcı/operatör tarafından edinilen e-imar çıktısı, e-Devlet sonucu veya resmi imar durum belgesi üzerinden çalışan **evidence-based imar kayıt modeli** ile başlamalıdır.

### Neden?

- Ekranda IP/günlük işlem/toplam işlem alanları görülüyor.
- Resmi belge süreci ayrı ve daha yüksek güven seviyesine sahip.
- e-Devlet üzerinden ayrıca imar durum bilgisi sorgu akışı mevcut.
- Belediyenin resmi imar durum belgesi süreci tapu, vekalet, başvuru ve resmi yazı dönüşü gerektirebiliyor.

### Ürün kararı

MVP’de öncelik:

1. Belge yükleme
2. OCR/LLM extraction
3. İnsan review
4. Rule Engine
5. Ticari fizibilite raporu
6. Müteahhit eşleştirme

Belediye connector otomasyonu ikinci fazda değerlendirilecek.
