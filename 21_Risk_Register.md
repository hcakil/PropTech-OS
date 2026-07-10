# 21 — Risk Register

| Risk | Olasılık | Etki | Durum | Azaltma |
|---|---:|---:|---|---|
| Belediye verisi otomatik çekilemez | Yüksek | Yüksek | Açık | Belge yükleme + manuel doğrulama + connector bazlı yaklaşım |
| TKGM kullanım koşulları scraping’i engeller | Orta/Yüksek | Yüksek | Açık | Resmi/izinli erişim araştır; scraping’i omurga yapma |
| Müteahhitler platformu bypass eder | Yüksek | Yüksek | Açık | Blind matching, kademeli bilgi açma, sözleşme, kredi/başarı modeli |
| Arsa sahibi platforma gelmez | Orta | Orta | Açık | İlk talep tarafı müteahhit; arzı manuel/yarı otomatik oluştur |
| Regülasyon hatalı yorumlanır | Orta | Çok yüksek | Açık | Rule Engine + versiyonlama + uzman kontrolü |
| KVKK ihlali | Orta | Yüksek | Açık | Minimum veri, açık rıza, hukuki danışmanlık |
| AI yanlış güven verir | Orta | Yüksek | Açık | AI açıklayıcı; karar motoru deterministik; uyarı dili |
| Pazar ödeme yapmaz | Orta | Çok yüksek | Açık | Mom Test + concierge deney + prepayment sinyali |
| Ürün fazla genişler | Yüksek | Orta | Açık | Ankara + 1 segment + 1 iş akışı |

---

## v0.2 Yeni Risk — Belediye e-imar connector bağımlılığı

**Risk ID:** R-DATA-ANK-001  
**Alan:** Data acquisition  
**Açıklama:** Çankaya gibi ilçe e-imar sistemlerinden planlı otomatik veri çekme JS/session/IP/günlük işlem/bot koruması veya kullanım şartları nedeniyle sürdürülemez olabilir.  
**Olasılık:** Orta-Yüksek  
**Etki:** Yüksek  
**Mitigasyon:**

- MVP’de scraping ana bağımlılık yapılmayacak.
- Belge yüklemeli/OCR tabanlı evidence modeli kurulacak.
- İnsan doğrulama adımı tutulacak.
- Resmi belge ile e-imar ekranı ayrı güven seviyelerinde saklanacak.
- Connector'lar ilçe bazlı ve opsiyonel olacak.

**Karar bağlantısı:** `26_Decision_Log.md` D-0002
