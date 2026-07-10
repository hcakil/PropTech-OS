# 16 — Otopark Rules

## Neden kritik?

Otopark yükümlülüğü, küçük parsellerde ve yoğun kentsel alanlarda projenin uygulanabilirliğini doğrudan etkileyebilir.

## İzlenecek bilgiler

- Kullanım türü
- Bağımsız bölüm sayısı
- Toplam inşaat alanı
- Parsel alanı
- Bodrum yapılabilirliği
- Rampa eğimi / manevra alanı
- Yol/cephe durumu
- Yerinde karşılanamayan otopark ihtiyacı
- Bedel/muafiyet/istisna ihtimali

## Güncel değişiklik takip notu

2025 sonunda Otopark Yönetmeliği’nde bazı eşiklerin değiştiğine dair kaynaklar bulunmuştur. Özellikle riskli yapı parsel eşiğinin 250 m²’den 500 m²’ye çıktığı ve hastanelerde otopark hesabına esas alanın 75 m²’den 85 m²’ye çıktığı haberleştirilmiştir. Bu tür değişiklikler Rule Engine versiyonlama gerektirir.

## Rule Engine yaklaşımı

- `PARKING_REQUIRED_COUNT`
- `PARKING_ON_SITE_FEASIBLE`
- `PARKING_EXCEPTION_CANDIDATE`
- `PARKING_COST_RISK`
- `PARKING_AUTHORITY_REVIEW_REQUIRED`

## Kaynak notları

- ÇŞİDB otopark sunumu/PDF: https://webdosya.csb.gov.tr/db/meslekihizmetler/haberler/otopark-20220328101753.pdf
- 2025 değişiklik haberi: https://www.tbb.gov.tr/tr/mevzuat-duyurulari/otopark-yonetmeliginde-degisiklik-yapilmasina-dair-yonetmelik-6
