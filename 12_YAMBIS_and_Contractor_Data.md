# 12 — YAMBİS and Contractor Data

## Amaç

Müteahhitlerin yetki belgesi, belge grubu, aktif/pasif durumu, proje geçmişi ve bölge uygunluğunu doğrulamak.

## Resmi doğrulama

E-Devlet üzerinde “Müteahhit Bilgileri Sorgulama” hizmeti bulunur. Bu hizmette müteahhite ait yetki belge durumu ve belge grubu sorgulanabilir; fakat kimlik doğrulama gerektirir.

## Ürün kullanımı

- Müteahhit onboarding sırasında vergi no / yetki belge no istenir.
- Kullanıcı kendi e-Devlet doğrulamasını yapar veya belge yükler.
- Sistem belgeyi OCR/LLM ile parse eder.
- Kritik statüler manuel/hukuki doğrulama kuyruğuna alınır.

## Otomatik müteahhit listesi kaynakları

1. Google Maps — “Ankara inşaat firması”, “Çankaya müteahhit” vb.
2. LinkedIn şirket/kuruçu araması
3. Instagram proje paylaşımları
4. Ticaret odası/kamuya açık firma kayıtları
5. Belediye ruhsat panoları ve yapı tabelaları
6. Şantiye tabelaları / Google Street View
7. Yerel haberler ve proje tanıtımları

## Puanlama alanları

- İlçe odağı
- Aktif proje sayısı
- Yetki belgesi durumu
- Geçmiş proje teslimi
- Sermaye/finansman sinyali
- Web/Instagram/LinkedIn varlığı
- Kat karşılığı deneyimi
- Güven riski

## Risk

Müteahhit iletişim verisi kişisel veri veya ticari veri niteliğinde olabilir. KVKK ve platform kullanım amacı açısından dikkatli olunmalıdır.

## Kaynak notları

- e-Devlet Müteahhit Bilgileri Sorgulama: https://www.turkiye.gov.tr/csb-muteahhit-bilgileri-sorgulama
- ÇŞİDB 2026 yönetmelik değişikliği duyurusu: https://meslekihizmetler.csb.gov.tr/haberler/yapi-muteahhitligi-yonetmeliginde-degisiklik-resmi-gazete-de-yayimlandi-305161
