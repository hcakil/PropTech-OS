# 24 — MVP Options

## MVP prensibi

Kod, en riskli varsayımı test etmeye yaramalıdır. En riskli varsayım şu anda teknik değil, ticari/operasyoneldir:

> Müteahhitler filtrelenmiş, analiz edilmiş kat karşılığı fırsat akışı için para/zaman/taahhüt verir mi?

## MVP A — Manuel Parsel Analiz Raporu

- Girdi: Ada/parsel veya imar belgesi
- Çıktı: 2 sayfalık fırsat/risk/fizibilite raporu
- Kod: Yok veya minimal
- Test: Müteahhit bunu tekrar ister mi?

## MVP B — Kat Karşılığı Teklif Simülatörü

- Girdi: Parsel alanı, emsal, satış fiyatı, maliyet, paylaşım oranı
- Çıktı: Kâr/paylaşım senaryoları
- Kod: Basit web/Excel olabilir
- Test: Müteahhit kendi fırsatlarını bununla hesaplar mı?

## MVP C — Blind Offer Room

- Girdi: Maskelenmiş fırsat
- Çıktı: Platform içi teklif ve karşı teklif
- Kod: Basit form + admin panel
- Test: Telefon/tam adres olmadan teklif verirler mi?

## MVP D — Askıdaki Plan Alarmı

- Girdi: İlçe/mahalle/ada/parsel takip listesi
- Çıktı: Plan değişikliği/askı alarmı
- Kod: Connector + bildirim
- Test: Müteahhitler/büyük yatırımcılar alarm için ödeme yapar mı?

## İlk önerilen sıra

1. MVP A manuel rapor
2. MVP B simülatör
3. MVP C blind teklif
4. MVP D veri ajanı

## Kod yazma koşulu

En az 10 müteahhit görüşmesi + 3 gerçek fırsat analizi + 1 ödeme/prepayment/LOI sinyali olmadan tam ürün yazılmamalı.
