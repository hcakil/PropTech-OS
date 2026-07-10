# 02 — Founder Assumptions

Bu dosya, kurucunun ilk varsayımlarını tutar. Bunlar doğru kabul edilmez; test edilir.

## Varsayım A — Tam otomasyon güçlü rekabet avantajıdır

- Durum: Mantıklı fakat kısmen riskli.
- Test: Hangi akışlar tamamen otomatik yapılabiliyor? Hangileri insan gerektiriyor?
- Risk: Tam otomasyon takıntısı, ödeme yapacak kullanıcı problemini gölgeleyebilir.

## Varsayım B — Kat karşılığı işlemlerinde yüksek komisyon olduğu için pazar caziptir

- Durum: Muhtemelen doğru.
- Test: Ankara’da bir kat karşılığı anlaşmada emlakçı/komisyoncu ortalama ne kazanıyor? Ödeme hangi aşamada doğuyor?
- Risk: Yüksek komisyon = yazılım satışı anlamına gelmez. Komisyon, güven/ilişki/ağ üzerine ödeniyor olabilir.

## Varsayım C — Müteahhitler yeni arsa bulmak için para harcar

- Durum: Test edilmesi gerekir.
- Mom Test kanıtı: Son 6 ayda kaç arsa baktı, kim getirdi, kaçına komisyon verdi, hangi fırsatı kaçırdı?

## Varsayım D — Arsa sahipleri sisteme kendileri parsel ekler

- Durum: Zayıf varsayım.
- Neden: Arsa sahibi düşük frekanslı kullanıcıdır. Yılda bir işlem yapabilir.
- Alternatif: İlk talep tarafı müteahhit, arz tarafı manuel/yarı otomatik toplanır.

## Varsayım E — Belediye ve TKGM verisi düzenli çekilebilir

- Durum: Teknik olarak parçalı; sürdürülebilirlik belirsiz.
- B planı: Kullanıcı belgesi yükleme, manuel doğrulama, resmi belge talebi, veri ortaklıkları.
