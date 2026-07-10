# 14 — İmar Rule Engine

## Amaç

Parsel bazlı geliştirme potansiyelini deterministik kurallarla hesaplamak.

## Temel veri alanları

- İl / ilçe / mahalle
- Ada / parsel
- Parsel alanı
- Parsel geometrisi
- Yol cephesi
- Köşe parsel mi?
- İmar planı durumu
- Kullanım kararı
- TAKS
- KAKS / emsal
- Hmax / kat adedi
- Çekme mesafeleri
- Plan notları
- Terk/kamu alanı riski
- Otopark ihtiyacı
- 6306 / riskli yapı / riskli alan bilgisi

## İlk rule kategorileri

### 1. Girdi doğrulama

- Ada/parsel var mı?
- Mahalle uyumlu mu?
- Parsel alanı pozitif mi?
- Geometri alınabiliyor mu?

### 2. İmar uygunluk

- Uygulama imar planı var mı?
- Kullanım kararı konut/ticaret/karma mı?
- Plan notu kritik kısıt içeriyor mu?

### 3. Yapılaşma hesabı

- Emsale esas inşaat alanı
- TAKS taban alanı
- Kat adedi / Hmax
- Yaklaşık bağımsız bölüm sayısı

### 4. Teknik risk

- Otopark riski
- Cephe/yol genişliği riski
- Küçük parsel riski
- Geometri düzensizliği
- Komşu parsel/tevhid ihtiyacı

### 5. Finansal ön fizibilite

- Satılabilir alan tahmini
- Bölge m² satış fiyatı
- İnşaat maliyeti tahmini
- Arsa sahibi payı senaryoları
- Müteahhit brüt kâr tahmini

## AI rolü

AI şunları yapabilir:

- Plan notu özetleme
- Belge OCR sonrası alan çıkarımı
- Kullanıcıya anlaşılır rapor yazma
- Eksik veri sorularını üretme
- Riskleri önceliklendirme

AI şunları tek başına yapmamalı:

- Nihai imar uygunluk kararı
- Hukuki yorum
- Resmi ruhsat uygunluğu
- Kesin kârlılık beyanı

---

## v0.2 Ek — Evidence-based Rule Engine girdi kontratı

Rule Engine, doğrudan belediye ekranını değil, normalize edilmiş ve güven seviyesi atanmış `ZoningExtraction` objesini tüketmelidir.

### Minimum input contract

- parcel_id
- district
- neighborhood
- block_no
- parcel_no
- source_type
- confidence_level
- usage_decision
- kaks_or_emsal
- taks
- hmax_or_floor_count
- plan_note_text
- official_document_available
- missing_fields

### Rule Engine davranışı

1. Eksik veri varsa kesin hüküm vermeyecek.
2. Kaynak güven seviyesi düşükse rapora uyarı ekleyecek.
3. Resmi belge yoksa `preliminary_analysis_only=true` işaretleyecek.
4. AI açıklaması, sadece Rule Engine çıktısını yorumlayacak; mevzuat hükmü üretmeyecek.
5. Çelişkili kaynak varsa en yüksek güven seviyeli kaynak önceliklendirilecek.

### Önemli karar

Rule Engine'in ilk görevi “kaç daire çıkar?” sorusuna kesin cevap vermek değildir. İlk görevi şudur:

> Bu parselin geliştirme analizinde hangi veri eksik, hangi veri güvenilir, hangi konu uzman/insan doğrulaması istiyor?
