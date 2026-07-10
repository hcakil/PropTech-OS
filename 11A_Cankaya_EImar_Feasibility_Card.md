# 11A — Çankaya E-İmar Veri Fizibilite Kartı

**Versiyon:** v0.2  
**Araştırma tarihi:** 2026-07-08  
**Statü:** İlk derinleşme / kanıt toplanacak  
**Karar seviyesi:** Ürün mimarisi ve data strategy için kritik

---

## 1. Kısa sonuç

Çankaya, Ankara MVP için en değerli ilçelerden biri olabilir; fakat **tam otomatik, arka planda çalışan, güvenilir bir e-imar veri çekme connector'ı** ilk günden ürünün ana bağımlılığı yapılmamalıdır.

Çankaya için doğru başlangıç kararı:

> **E-imar ekranı ön analiz kaynağıdır; resmi imar durum belgesi hukuki/işlemsel doğrulama kaynağıdır. MVP, bu ikisini ayrı veri güven seviyeleri olarak modellemelidir.**

Bu nedenle PropTech OS veri mimarisinde her parsel için tek bir “imar sonucu” değil, **kanıta dayalı çok kaynaklı imar kayıt sistemi** kurulmalıdır.

---

## 2. Neden Çankaya ilk derinleşme ilçesi?

Çankaya; Ankara’da konut, ofis, dönüşüm ve kat karşılığı geliştirme potansiyelinin yüksek olduğu ilçelerden biridir. MVP açısından avantajı, kullanıcıların ilgisini çekebilecek yüksek değerli parseller barındırmasıdır. Dezavantajı ise imar planı, plan notu, kentsel dönüşüm, yoğunluk ve parsel özelindeki istisnaların ticari sonucu ciddi şekilde değiştirebilmesidir.

Bu yüzden Çankaya’da yapılacak sistem “basit ada/parsel sorgusu” olarak değil, **imar verisi + plan notu + resmi belge + finansal model + risk bayrakları** şeklinde düşünülmelidir.

---

## 3. Gözlenen resmi/yarı-resmi erişim yolları

### 3.1 Standalone Çankaya e-imar ekranı

**URL:** https://imardurumu.cankaya.bel.tr/

Gözlenen giriş modları:

- Ada/parsel ile sorgu
- Adres ile sorgu
- Haritadan sorgu

Ekranda görünen önemli alanlar:

- Mahalle seçimi
- Ada
- Parsel
- Cadde/sokak
- Kapı numarası
- IP adresi
- Günlük işlem
- Toplam işlem

**Ürün yorumu:**  
IP adresi, günlük işlem ve toplam işlem alanlarının görünmesi, sistemin kullanım yoğunluğunu takip ettiğini veya sorgu sayısı metriklerini tuttuğunu düşündürür. Bu, yüksek frekanslı otomatik çekim stratejisinin kırılgan olabileceğine dair erken sinyaldir.

**Tespit edilen tedarikçi izi:**  
Sayfa altında Mosk Bilişim ibaresi görülüyor. Bu, altyapının belediye içi özel geliştirme değil, harici/özel sağlayıcı destekli olabileceğini düşündürür. Connector tasarımında vendor bazlı değişiklik riski dikkate alınmalıdır.

---

### 3.2 Çankaya Belediyesi hizmet açıklama sayfası

**URL:** https://www.cankaya.bel.tr/hizmetler/imar-durum-sorgulama

Belediye hizmet açıklamasına göre e-belediye üzerinden parsel veya ada bilgileri ile imar durumu sorgulanabiliyor; hizmet yapılaşma koşulları, kullanım türü ve plan notları gibi bilgilere erişim amacı taşıyor.

**Ürün yorumu:**  
Bu sayfa e-imar ekranındaki verinin ürün açısından hangi alanlara odaklanması gerektiğini gösterir:

- Yapılaşma koşulları
- Kullanım türü
- Plan notları

Bunlar Rule Engine için çekirdek girdi alanlarıdır.

---

### 3.3 e-Devlet Çankaya Belediyesi imar durum bilgisi sorgulama

**URL:** https://www.turkiye.gov.tr/cankaya-belediyesi-imar-durum-sorgulama

Gözlenen bilgiler:

- Hizmet Çankaya Belediyesi işbirliği ile e-Devlet Kapısı altyapısı üzerinden sunuluyor.
- Yaklaşık işlem süresi 4 dakika olarak belirtiliyor.
- İşlem 2 aşamalı görünüyor.
- Sorgu türleri: adres bilgileriyle sorgu, ada/parsel bilgileriyle sorgu.
- Sonuçta harita ve plan notu başlıkları görünüyor.

**Ürün yorumu:**  
Bu yol, doğrudan scraping için uygun bir kaynak olarak değil, **kullanıcı doğrulamalı resmi/self-service veri edinme yolu** olarak düşünülmelidir. MVP’de kullanıcıdan “e-Devlet/Çankaya sorgu çıktısı veya ekran görüntüsü/PDF” yüklemesi istenebilir; sistem bunu OCR/LLM ile yapılandırabilir.

---

### 3.4 Resmi imar durum belgesi hazırlama süreci

**URL:** https://www.cankaya.bel.tr/hizmetler/imar-durum-belgesi-hazirlama

Gözlenen bilgiler:

- İmar durum belgesi, parselin yürürlükteki imar planlarına göre yapılaşma koşulları hakkında resmi bilgi sağlar.
- Mimari proje ve inşaat ruhsat başvurusunda zorunlu olduğu belirtilir.
- Başvuruyu mal sahipleri veya mal sahipleri adına vekaletli gerçek/tüzel kişiler yapabilir.
- Başvurulacak ada/parselde uygulama imar planı yapılmış olmalıdır.
- Parselasyon planı yapılmış olmalı; devam eden mahkeme süreci, ifraz veya tevhid işlemleri bulunmamalıdır.
- Tapu/tapu kayıt örneği, kimlik, şirket evrakları ve vekaletname gibi belgeler istenir.
- Başvuru dijital platform üzerinden yapılır ve belediye resmi yazı ile dönüş yapar.

**Ürün yorumu:**  
Kat karşılığı sürecinde “ticari ön analiz” ile “resmi işlem” ayrılmalıdır. Bizim otomasyonumuz ilk aşamada ticari ön analiz sunabilir; hukuki/resmi karar için resmi imar durum belgesini “yüksek güvenli kanıt” olarak istemelidir.

---

### 3.5 Dijital imar işlemleri

**URL:** https://www.cankaya.bel.tr/hizmetler/dijital-imar-islemleri

Bu hizmette dijital platforma üyelik ve giriş sonrası başvuru yapılabildiği, İmar Durumu Başvurusu ve Yapı Aplikasyon Projesi Onayı gibi süreçlerin dijital kapsamda olduğu görülüyor.

**Ürün yorumu:**  
MVP’de bu akış doğrudan otomatikleştirilmemeli. Ancak ürün, arsa sahibine “resmi belge edinme checklist’i” ve “yükleme alanı” sunabilir. Uzun vadede belediye/kurumsal anlaşma varsa daha resmi entegrasyon değerlendirilebilir.

---

## 4. Otomasyon fizibilite seviyesi

| Otomasyon seviyesi | Çankaya için durum | Yorum |
|---|---:|---|
| Manuel sorgu | Yüksek | İnsan operatör veya kullanıcı ada/parsel/adres girerek sorgu yapabilir. |
| Kullanıcı yüklemeli belge/OCR | Yüksek | Resmi veya yarı resmi çıktı yüklenirse AI yapılandırabilir. |
| Yarı otomatik browser flow | Orta | Ekran JS tabanlı olabilir; akış değişirse kırılır. Rate/limit sinyali var. |
| API-like endpoint tersine mühendisliği | Belirsiz / riskli | Hukuki ve operasyonel risk değerlendirilmeden yapılmamalı. |
| Planlı yüksek hacimli scraping | Düşük | IP/günlük işlem göstergeleri ve belediye sistemi hassasiyeti nedeniyle MVP bağımlılığı olmamalı. |
| Resmi veri anlaşması | Düşük bugün, yüksek stratejik değer | Uzun vadede en güvenli ve savunulabilir yol olabilir. |

---

## 5. Veri güven seviyeleri

PropTech OS’de Çankaya için her veri parçası şu güven seviyelerinden biriyle saklanmalıdır:

### L0 — Kullanıcı beyanı

Örnek: “Ada 123, parsel 4, emsal 2.00.”  
Güven: Düşük.  
Kullanım: İlk kayıt, ön değerlendirme.

### L1 — E-imar ekranından manuel görülen bilgi

Örnek: Kullanıcı veya operatör Çankaya e-imar ekranından bakar.  
Güven: Orta.  
Kullanım: Ön analiz, fırsat skoru, müteahhit filtreleme.

### L2 — E-imar çıktısı / ekran görüntüsü / PDF

Örnek: Kullanıcı sorgu sonucunu belge olarak yükler.  
Güven: Orta-Yüksek.  
Kullanım: AI extraction, plan notu analizi, kanıt bağlantısı.

### L3 — e-Devlet sonucu / resmi dijital çıktı

Örnek: e-Devlet üzerinden alınmış imar durum bilgisi.  
Güven: Yüksek.  
Kullanım: Müzakere öncesi doğrulama.

### L4 — Belediyeden alınmış resmi imar durum belgesi

Örnek: imar durum belgesi, resmi yazı.  
Güven: En yüksek.  
Kullanım: Niyet mektubu, proje fizibilitesi, hukuki/teknik karar.

---

## 6. Normalleştirilmesi gereken veri alanları

### 6.1 Parsel kimliği

- İl
- İlçe
- Mahalle
- Ada
- Parsel
- Adres bilgisi
- Kaynak URL
- Sorgu tarihi
- Veri güven seviyesi

### 6.2 İmar yapılaşma bilgileri

- Kullanım kararı
- Emsal / KAKS
- TAKS
- Hmax / kat yüksekliği
- Kat adedi
- Çekme mesafeleri
- Ön bahçe / yan bahçe / arka bahçe notları
- Plan notu referansı
- Plan onay tarihi
- Plan değişikliği/revizyon notu

### 6.3 Risk ve istisna alanları

- Uygulama imar planı var mı?
- Parselasyon planı var mı?
- İfraz/tevhid ihtimali var mı?
- Devam eden mahkeme süreci bilgisi var mı?
- 6306/riskli yapı ilişkisi var mı?
- Sit/koruma/özel alan ihtimali var mı?
- Yol genişliği kısıtı var mı?
- Otopark hesabı belirsiz mi?
- Plan notu belirsiz mi?
- Resmi belge yoksa güven uyarısı

### 6.4 Ticari fizibilite alanları

- Arsa alanı
- Yaklaşık inşaat alanı
- Satılabilir alan tahmini
- Daire/dükkan tip senaryoları
- Bölge m² satış fiyatı tahmini
- İnşaat maliyeti tahmini
- Müteahhit payı senaryoları
- Arsa sahibi beklenti senaryoları
- Brüt kâr aralığı
- Risk-adjusted deal score

---

## 7. Connector mimarisi önerisi

Çankaya için ilk günden “scraper” değil, **Evidence-Based Connector** tasarlanmalı.

```text
Parcel Input
  ↓
Evidence Collector
  ↓
Source Classifier
  ↓
OCR / Extraction / Manual Verification
  ↓
Normalized Zoning Record
  ↓
Confidence Scoring
  ↓
Rule Engine
  ↓
Commercial Feasibility Report
```

### 7.1 Ana obje: ParcelRecord

- parcel_id
- city
- district
- neighborhood
- block_no
- parcel_no
- created_by
- created_at
- status

### 7.2 Ana obje: ZoningEvidence

- evidence_id
- parcel_id
- source_type: user_claim / eimar_manual / eimar_file / edevlet / official_document
- source_url
- file_path
- captured_at
- captured_by
- confidence_level
- contains_personal_data
- legal_review_required

### 7.3 Ana obje: ZoningExtraction

- extraction_id
- evidence_id
- extracted_fields_json
- extraction_method: manual / OCR / LLM / parser
- extraction_confidence
- human_review_status
- reviewer_notes

### 7.4 Ana obje: RuleEngineResult

- result_id
- parcel_id
- zoning_extraction_id
- rules_applied
- warnings
- blockers
- missing_data
- score
- generated_at

---

## 8. Çankaya için No-Go şartları

Aşağıdaki durumlardan biri gerçekleşirse Çankaya connector’ı MVP için otomatik veri çekme moduna alınmamalıdır:

1. CAPTCHA veya bot koruması görünür şekilde devreye girerse.
2. Sorgu sayısı/IP limiti düşükse veya kısa sürede bloklama oluyorsa.
3. Kullanım şartları otomatik erişimi yasaklıyorsa.
4. Sonuçlar sık sık eksik veya tutarsız dönüyorsa.
5. Plan notları makine tarafından güvenle okunamıyorsa.
6. Kişisel veri içeren çıktıların saklanması KVKK açısından belirsizse.
7. Resmi belge ile e-imar sonucu arasında anlamlı farklar çıkıyorsa.
8. Connector bakım maliyeti ürün değerinden yüksek hale geliyorsa.

---

## 9. Fallback / B planı

Çankaya’da otomatik veri çekme sürdürülemezse ürün ölmemelidir. B planı şudur:

### B1 — Belge yüklemeli model

Kullanıcı imar durum belgesi, e-Devlet çıktısı, e-imar ekran görüntüsü veya plan notu PDF’i yükler. Sistem OCR/LLM ile alanları çıkarır, güven skoru verir ve eksikleri işaretler.

### B2 — Operatör destekli doğrulama

MVP döneminde arka planda insan operatör e-imar sorgusu yapar. Kullanıcı bunu “otomatik rapor” olarak görür, fakat ürün içi kayıt bunun human-in-the-loop olduğunu bilir.

### B3 — Resmi belge checklist’i

Arsa sahibi/müteahhit için resmi imar durum belgesi alma sürecini adım adım gösteren checklist ve belge yönetimi sunulur.

### B4 — Plan değişikliği/askı takibi

ABB Askı ve belediye duyuru sistemleri takip edilerek “bu parsel/mahalle çevresinde plan değişikliği var mı?” alarmı üretilir.

### B5 — Ücretli analiz servisi

Tam otomasyon yoksa bile ürün “parsel fizibilite raporu” olarak satılabilir. Otomasyon arkada veri toplama, OCR, rule engine ve rapor üretiminde değer sağlar.

---

## 10. MVP kararına etkisi

Çankaya dosyası şu stratejiyi destekler:

> **MVP’de belediye scraping'i ana ürün bağımlılığı yapılmayacak. Bunun yerine parsel + belge + insan doğrulaması + rule engine + ticari rapor akışı kurulacak.**

Bu karar full otomasyon vizyonundan vazgeçmek değildir. Tam tersine, tam otomasyonun kurulacağı alanları doğru sıralamaktır.

Önce otomatikleştirilecekler:

1. Belge okuma
2. Alan çıkarımı
3. Eksik veri tespiti
4. Kural çalıştırma
5. Fizibilite hesaplama
6. Rapor üretimi
7. Müteahhit filtreleme

Daha sonra otomatikleştirilecekler:

1. Belediye connector'ları
2. Plan değişikliği izleme
3. Parsel fırsat tarama
4. Otomatik eşleştirme
5. Teklif/müzakere workflow'u

---

## 11. İlk deney planı

### Deney ID: EIMAR-CANKAYA-001

**Amaç:** Çankaya e-imar ekranından çıkan veri alanlarını gerçek parseller üzerinde belgelemek.

**Girdi:** 20 gerçek ada/parsel.  
**Yöntem:** Manuel sorgu.  
**Kaydedilecek alanlar:**

- Sonuç geliyor mu?
- Hangi alanlar görünüyor?
- Plan notu var mı?
- Harita var mı?
- PDF/print/download var mı?
- Sorgu süresi kaç saniye?
- Aynı sorgu tekrarlandığında sonuç değişiyor mu?
- Günlük işlem sayacı nasıl değişiyor?
- Herhangi bir CAPTCHA/bloklama var mı?

**Başarı kriteri:** 20 parselin en az 15’inde anlamlı yapılaşma/plan notu bilgisi elde edilebilmesi.

---

### Deney ID: EIMAR-CANKAYA-002

**Amaç:** E-imar sonucu ile resmi imar durum belgesinin uyuşma seviyesini ölçmek.

**Girdi:** 3-5 arsa sahibi/müteahhitten izinli resmi belge.  
**Yöntem:** E-imar ekranındaki bilgi ile resmi belge alanlarını karşılaştırma.  
**Başarı kriteri:** Kritik alanlarda yüksek uyuşma; uyuşmayan alanların sınıflandırılması.

---

### Deney ID: EIMAR-CANKAYA-003

**Amaç:** Kullanıcı yüklemeli belge/OCR akışının çalışıp çalışmadığını test etmek.

**Girdi:** 10 PDF/ekran görüntüsü.  
**Yöntem:** OCR + LLM extraction + insan review.  
**Başarı kriteri:** Kullanım kararı, emsal/KAKS, TAKS, yükseklik, plan notu gibi alanların en az %80 doğrulukla çıkarılması.

---

## 12. Ürün notu: Full otomasyon nerede gerçekçi?

Çankaya özelinde “belediye ekranından sınırsız ve sürekli veri çekme” full otomasyon için en zayıf noktadır.

Buna karşılık şu alanlarda full otomasyon daha gerçekçidir:

- Kullanıcı veya operatör tarafından yüklenen belgeden alan çıkarma
- Kural motoru ile risk bayrağı üretme
- Eksik veri listesi çıkarma
- Daire/m²/kâr senaryosu hesaplama
- Müteahhit tercihleriyle eşleştirme
- Teklif akışını platform içinde tutma
- Belge/karar/audit trail oluşturma

Dolayısıyla ürünün ilk otomasyon çekirdeği **data acquisition** değil, **data interpretation + decision automation** olmalıdır.

---

## 13. Karar

**Karar:** Çankaya, Ankara MVP için araştırılmaya devam edilsin; fakat otomatik belediye scraping'i MVP bağımlılığı yapılmasın.

**Gerekçe:**

- Değerli pazar/ilçe.
- E-imar sorgu yolları mevcut.
- Resmi belge süreci dijitalleşmiş görünüyor.
- Ancak IP/günlük işlem görünürlüğü, JS tabanlı ekran ve resmi belge ayrımı nedeniyle doğrudan tam otomatik veri çekme kırılgan.

**Sonraki adım:** EIMAR-CANKAYA-001 manuel veri alanı envanteri yapılacak.

---

## 14. Kaynaklar

1. Çankaya Belediyesi e-imar sorgu ekranı: https://imardurumu.cankaya.bel.tr/
2. Çankaya Belediyesi — İmar Durum Sorgulama hizmet açıklaması: https://www.cankaya.bel.tr/hizmetler/imar-durum-sorgulama
3. e-Devlet — Çankaya Belediyesi İmar Durum Bilgisi Sorgulama: https://www.turkiye.gov.tr/cankaya-belediyesi-imar-durum-sorgulama
4. Çankaya Belediyesi — İmar Durum Belgesi Hazırlama: https://www.cankaya.bel.tr/hizmetler/imar-durum-belgesi-hazirlama
5. Çankaya Belediyesi — Dijital İmar İşlemleri: https://www.cankaya.bel.tr/hizmetler/dijital-imar-islemleri
