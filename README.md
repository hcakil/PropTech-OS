# PropTech OS v0.1 — Türkiye Kat Karşılığı / Gayrimenkul Geliştirme Beyni

**Durum:** Başlangıç bilgi tabanı  
**Tarih:** 2026-07-08  
**Odak:** Ankara, kat karşılığı inşaat, otomasyon-first PropTech

Bu repo bir ürün değildir. Bu repo, ürün kararlarını yönetmek için kurulmuş yaşayan bir bilgi sistemidir.

## Temel tez

Bu şirketin amacı “ilan sitesi” yapmak değildir. Amaç, Türkiye’de gayrimenkul geliştirme fırsatlarını veri, regülasyon, otomasyon ve doğrulanmış kullanıcı davranışı üzerinden sistematik şekilde analiz eden bir işletim sistemi kurmaktır.

Kat karşılığı inşaat ilk niş olabilir; fakat PropTech OS, kat karşılığı fikrini de sürekli sorgular.

## Karar disiplini

Her yeni fikir şu sorulara tabi tutulur:

1. Hangi manuel işi ortadan kaldırıyor?
2. Bu iş bugün nasıl yapılıyor?
3. Kullanıcı bunun için bugün para/zaman harcıyor mu?
4. Veri legal ve sürdürülebilir şekilde alınabiliyor mu?
5. Regülasyon riski var mı?
6. Otomasyon nerede başlıyor, nerede bitiyor?
7. İnsan müdahalesi kaçınılmaz mı?
8. İlk deney kod yazmadan yapılabilir mi?

## v0.1 kapsamı

Bu ilk sürüm şu parçaları içerir:

- Şirket vizyonu ve çalışma prensipleri
- Kat karşılığı sürecinin iş akışı
- Ankara odaklı veri ve belediye haritası
- Regülasyon haritası
- Veri kaynakları envanteri
- Mom Test görüşme sistemi
- Müteahhit bulma ve doğrulama sistemi
- Blind matching ve disintermediation savunması
- AI + Rule Engine mimarisi
- MVP ve deney taslakları
- Risk kayıtları ve karar defteri

## Web sürümü

Bu bilgi tabanı GitHub Pages üzerinden tarayıcıda okunabilir:

**https://hcakil.github.io/PropTech-OS/**

Yerelde denemek için: `npx serve .` veya herhangi bir static server ile `index.html` açın.

## Nasıl kullanılacak?

1. Her araştırma yeni bir dosyaya veya mevcut dosyanın “bulgular” kısmına eklenir.
2. Her varsayım `Assumption` olarak işaretlenir.
3. Her doğrulanmış bulgu kaynakla bağlanır.
4. Her ürün kararı `26_Decision_Log.md` içine işlenir.
5. Kod yazma kararı yalnızca `24_MVP_Options.md` ve `25_Experiment_Design.md` üzerinden verilir.

## Kural

Cursor’a bu repo verilmeden önce, hangi modülün neden yazılacağı netleşmiş olmalıdır.

Bu repo Cursor için “ürün brief’i” değil, şirketin beyni olacaktır.

---

## v0.2 Update — Çankaya e-imar derinleşmesi

Bu sürümde ilk ilçe bazlı veri fizibilite kartı eklendi:

- `11A_Cankaya_EImar_Feasibility_Card.md`

Ana karar: Çankaya e-imar ekranı MVP için değerli bir ön analiz kaynağıdır; fakat ilk üründe otomatik belediye scraping'i ana bağımlılık yapılmayacaktır. Ürün, belge/OCR + insan doğrulama + evidence-based Rule Engine modeliyle başlamalıdır.

Güncellenen dosyalar:

- `09_Data_Source_Inventory.md`
- `11_Ankara_Municipality_EImar.md`
- `14_Imar_Rule_Engine.md`
- `21_Risk_Register.md`
- `26_Decision_Log.md`
- `28_Research_Queue.md`
- `29_Source_Index.md`
