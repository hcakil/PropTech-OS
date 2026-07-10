# 26 — Decision Log

## Karar formatı

Her karar şu formatla yazılır:

- Tarih
- Karar
- Alternatifler
- Gerekçe
- Risk
- Geri alma koşulu
- Kaynaklar

---

## 2026-07-08 — PropTech OS ile başlama kararı

### Karar

Kod yazmadan önce PropTech OS bilgi tabanı oluşturulacak.

### Gerekçe

- Regülasyon ve veri belirsizliği yüksek.
- Tam otomasyon hedefi teknik ve hukuki olarak parçalı.
- Yanlış ürünü kodlama riski yüksek.
- Önce sistematik araştırma ve karar hafızası gerekli.

### Geri alma koşulu

Eğer 2-3 hafta içinde hiçbir ödeme/talep sinyali alınamaz ve otomasyon alanı netleşmezse kat karşılığı nişi yeniden değerlendirilir.

---

## 2026-07-08 — İlk şehir Ankara

### Karar

İlk araştırma ve doğrulama Ankara’da yapılacak.

### Gerekçe

- Kurucu yakınlığı
- İlçe bazlı e-imar sistemleri erişilebilir
- Müteahhit görüşmeleri yüz yüze yapılabilir

---

## 2026-07-08 — İlk ödeme tarafı butik müteahhit

### Karar

İlk doğrulama arsa sahibinden değil, butik müteahhitten başlatılacak.

### Gerekçe

- Daha yüksek frekanslı problem
- Sürekli fırsat ihtiyacı
- Para kazanma tarafı müteahhit

---

## D-0002 — Çankaya e-imar MVP bağımlılığı yapılmayacak

**Tarih:** 2026-07-08  
**Karar:** Çankaya e-imar ekranı değerli bir veri kaynağıdır; ancak MVP’de planlı otomatik scraping ana ürün bağımlılığı yapılmayacaktır.  

**Gerekçe:**

- Çankaya e-imar ekranında IP/günlük işlem/toplam işlem alanları görünür.
- Sorgu ekranı ön analizdir; resmi imar durum belgesi ayrı başvuru süreci gerektirir.
- e-Devlet sorgu yolu ve resmi belge süreci daha yüksek güvenli ama doğrudan ürün backend'i için otomatik veri feed'i değildir.
- İlk ürün değeri veri çekmekten çok veriyi yorumlamak, riskleri göstermek ve fizibilite üretmek olmalıdır.

**Alternatifler:**

1. İlk günden scraper yazmak — reddedildi.
2. Belediye anlaşması beklemek — çok yavaş.
3. Belge/OCR + insan doğrulama + Rule Engine — kabul edildi.

**Sonraki adım:** `EIMAR-CANKAYA-001` manuel alan envanteri.
