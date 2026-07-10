# 09 — Data Source Inventory

## Veri kaynakları sınıflandırması

| Kaynak | Veri | Otomasyon | Risk | Not |
|---|---|---:|---:|---|
| TKGM Parsel Sorgu | Ada/parsel, alan, geometri, nitelik | Orta | Orta/Yüksek | Kullanım şartları ve teknik değişiklik riski |
| Belediyeler e-imar | KAKS/TAKS, plan notu, kat, kullanım | Düşük/Orta | Yüksek | İlçe bazlı farklılık var |
| ABB Askı | İmar planları, parselasyon, askı verileri | Orta | Orta | JS tabanlı ama değerli sinyal |
| e-Devlet Müteahhit Bilgileri | Yetki belge grubu/durumu | Düşük | Düşük/Orta | Kimlik doğrulama gerektirir |
| Ticaret Sicil / Oda kayıtları | Firma bilgisi | Orta | Orta | Toplama ve kullanım koşulları kontrol edilmeli |
| Google Maps | Firma keşfi | Orta | Orta | API/ToS ile ilerlenmeli |
| Sahibinden / ilan siteleri | Arsa ilanları, fiyat sinyali | Düşük/Orta | Yüksek | Scraping riski yüksek |
| Belediye ruhsat/duyuru sayfaları | Aktif proje sinyali | Orta | Orta | İlçe bazlı |
| Uydu/harita | Yapı stoku, boş arsa, yoğunluk | Orta | Orta | Lisans maliyeti olabilir |

## Veri stratejisi

Veri boru hattı tek bir scraping kaynağına bağlı olmamalıdır. Her kritik alan için en az 2 alternatif tanımlanmalıdır.

## Kanonik veri objeleri

- Parcel
- ZoningStatus
- PlanNote
- RegulationRule
- DevelopmentPotential
- Contractor
- Project
- Offer
- Negotiation
- RiskFlag
- EvidenceSource

---

## v0.2 Ek — Çankaya veri kaynağı sınıflandırması

Çankaya için veri tek bir kaynak olarak değil, güven seviyelerine ayrılmış kanıt katmanları olarak saklanmalıdır.

| Seviye | Kaynak | Güven | Kullanım |
|---|---|---:|---|
| L0 | Kullanıcı beyanı | Düşük | İlk kayıt / ön filtre |
| L1 | Manuel e-imar sorgusu | Orta | Ön analiz |
| L2 | E-imar çıktısı / ekran görüntüsü / PDF | Orta-Yüksek | Extraction + kanıt |
| L3 | e-Devlet imar durum sonucu | Yüksek | Müzakere öncesi doğrulama |
| L4 | Resmi imar durum belgesi | En yüksek | Ciddi teklif / niyet mektubu / hukuki işlem |

Bu model sadece Çankaya için değil, tüm Ankara ilçe connector'ları için genel şablon olarak kullanılmalıdır.
