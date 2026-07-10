# 10 — TKGM Parsel Sorgu

## Ne sağlar?

TKGM Parsel Sorgu; taşınmazlara ilişkin ada/parsel, idari birim, alan, pafta, nitelik ve koordinat/harita bilgisi gibi temel kadastro verilerini görüntüleme amacıyla kullanılır.

## Ürün için değeri

- Parsel lokasyonu
- Alan bilgisi
- Ada/parsel doğrulama
- Geometri/poligon analizi
- Komşu parsel analizi
- Harita tabanlı fırsat taraması

## Riskler

- Kullanım koşulları ve hukuki sınırlar
- Endpoint değişikliği
- Rate limit / IP / session / token
- Veri doğruluk sorumluluğu
- Tapu bilgisiyle uyumsuzluk halinde resmi kayıt esastır

## Ürün stratejisi

TKGM verisi kritik ama tek omurga olmamalı.

B planları:

1. Kullanıcı ada/parsel girer; sistem yalnızca ön doğrulama yapar.
2. Kullanıcı resmi imar/tapu belgesi yükler.
3. Belge OCR + LLM ile parse edilir.
4. Kritik kararlar “resmi belge ile doğrulanmadı” olarak işaretlenir.
5. İleri fazda kurumsal/izinli veri erişimi araştırılır.

## Otomasyon seviyesi

- Ön analiz: Orta
- Resmi karar: Düşük
- Tam otomasyon güveni: Düşük/Orta

## Kaynak notları

- TKGM Parsel Sorgu resmi uygulaması: https://parselsorgu.tkgm.gov.tr/
- TKGM CBS / Parsel Sorgulama: https://cbs.tkgm.gov.tr/parcel-query.html
