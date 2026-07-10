# 13 — Regulatory Map

## Ana regülasyon kümeleri

### İmar ve planlama

- 3194 sayılı İmar Kanunu
- Planlı Alanlar İmar Yönetmeliği
- Plansız Alanlar İmar Yönetmeliği
- Mekânsal Planlar Yapım Yönetmeliği
- Belediye imar planları ve plan notları

### Kentsel dönüşüm

- 6306 sayılı Afet Riski Altındaki Alanların Dönüştürülmesi Hakkında Kanun
- 6306 uygulama yönetmeliği

### Yapı ve ruhsat

- Yapı ruhsatı
- Yapı kullanma izin belgesi
- Yapı denetim mevzuatı
- Deprem yönetmeliği
- Yangın yönetmeliği
- Enerji performansı mevzuatı

### Müteahhitlik

- Yapı Müteahhitlerinin Sınıflandırılması ve Kayıtlarının Tutulması Hakkında Yönetmelik
- Yetki belge grubu ve yeterlilik şartları

### Otopark

- Otopark Yönetmeliği
- Yerinde otopark / bedel / muafiyet / teknik ölçüler

## Ürün ilkesi

Regülasyon motoru “hukuki karar” vermez; ön kontrol ve risk bayrağı üretir.

Çıktı dili:

- “Uygundur” yerine: “Ön kontrolde engel görünmedi; resmi kurum doğrulaması gerekir.”
- “Yapılamaz” yerine: “Şu hüküm nedeniyle yüksek risk görünüyor; uzman kontrolü gerekir.”

## Regülasyon güncelleme sistemi

1. Kaynak listesi tutulur.
2. Değişiklikler düzenli izlenir.
3. Her değişiklik `RegulationChange` olarak kaydedilir.
4. Etkilenen rule ID’leri işaretlenir.
5. Rule Engine versiyonu güncellenir.
6. Eski analizlerde hangi rule versiyonunun kullanıldığı saklanır.
