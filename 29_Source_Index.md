# 29 — Source Index

Bu dosya araştırma kaynaklarının indeksidir. Her kaynak için güven seviyesi, kullanım amacı ve not tutulur.

## Resmi / yarı resmi kaynaklar

### TKGM Parsel Sorgu

- URL: https://parselsorgu.tkgm.gov.tr/
- Amaç: Parsel temel sorgu
- Güven: Yüksek
- Otomasyon riski: Orta/Yüksek

### TKGM CBS Parsel Sorgulama

- URL: https://cbs.tkgm.gov.tr/parcel-query.html
- Amaç: Parsel sorgulama açıklaması
- Güven: Yüksek

### Çankaya e-imar

- URL: https://imardurumu.cankaya.bel.tr/
- Amaç: İlçe imar sorgu
- Güven: Yüksek
- Otomasyon riski: Orta/Yüksek

### Etimesgut e-imar

- URL: https://keos.etimesgut.bel.tr/imardurumu/
- Amaç: İlçe imar sorgu
- Güven: Yüksek
- Otomasyon riski: Orta

### ABB Askı

- URL: https://planaski.ankara.bel.tr/planaski
- Amaç: İmar planı/parselasyon askı takibi
- Güven: Yüksek
- Otomasyon riski: Orta

### e-Devlet Müteahhit Bilgileri Sorgulama

- URL: https://www.turkiye.gov.tr/csb-muteahhit-bilgileri-sorgulama
- Amaç: Yetki belge durumu/grubu doğrulama
- Güven: Yüksek
- Otomasyon riski: Düşük; kimlik doğrulama gerekir

### ÇŞİDB Müteahhitlik yönetmelik değişikliği duyurusu

- URL: https://meslekihizmetler.csb.gov.tr/haberler/yapi-muteahhitligi-yonetmeliginde-degisiklik-resmi-gazete-de-yayimlandi-305161
- Amaç: Güncel yönetmelik değişikliği takibi
- Güven: Yüksek

## Özel / rakip kaynaklar

### Kolay İmar

- URL: https://www.kolayimar.com/
- Amaç: Rakip / pazar konumlandırması
- Güven: Orta

### İmar Geçer mi

- URL: https://imargecermi.com/
- Amaç: Rakip / otomatik imar analizi sinyali
- Güven: Orta

### Parselim

- URL: https://parselim.app/
- Amaç: Rakip / parsel ve imar sorgu deneyimi
- Güven: Orta

## Mevzuat kaynakları

Resmi mevzuat için öncelik sırası:

1. Resmî Gazete
2. mevzuat.gov.tr
3. Bakanlık duyuruları
4. Meslek odalarının karşılaştırma PDF’leri
5. Hukuk/finans portalları — yalnızca ikincil yorum olarak

---

## v0.2 Ek Kaynaklar — Çankaya Derinleşmesi

### Çankaya Belediyesi — İmar Durum Sorgulama hizmet sayfası

- URL: https://www.cankaya.bel.tr/hizmetler/imar-durum-sorgulama
- Amaç: Hizmet kapsamını ve belediyenin resmi açıklamasını anlamak
- Not: Yapılaşma koşulları, kullanım türü ve plan notları ürün alanları için çekirdek girdi olarak değerlendirildi.
- Güven: Yüksek

### e-Devlet — Çankaya Belediyesi İmar Durum Bilgisi Sorgulama

- URL: https://www.turkiye.gov.tr/cankaya-belediyesi-imar-durum-sorgulama
- Amaç: e-Devlet üzerinden sorgu akışı ve sonuç türlerini görmek
- Not: Harita ve plan notu başlıkları mevcut; doğrudan backend entegrasyonu değil, kullanıcı/self-service doğrulama yolu olarak değerlendirildi.
- Güven: Yüksek

### Çankaya Belediyesi — İmar Durum Belgesi Hazırlama

- URL: https://www.cankaya.bel.tr/hizmetler/imar-durum-belgesi-hazirlama
- Amaç: Resmi imar durum belgesi sürecini ve başvuru şartlarını anlamak
- Not: Resmi belge, mimari proje/inşaat ruhsat başvuru sürecinde yüksek güvenli kanıt olarak modellenmeli.
- Güven: Yüksek

### Çankaya Belediyesi — Dijital İmar İşlemleri

- URL: https://www.cankaya.bel.tr/hizmetler/dijital-imar-islemleri
- Amaç: Dijital başvuru kapsamını anlamak
- Not: Üyelik/giriş sonrası başvuru; MVP’de otomatikleştirilmemeli, checklist ve belge yönetimine dönüştürülmeli.
- Güven: Yüksek
