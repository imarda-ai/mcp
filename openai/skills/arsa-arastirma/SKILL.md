---
name: arsa-arastirma
description: Türkiye'de arsa, arazi ya da tarla alacak biri bölge soruyorsa kullan (hangi il, ilçe, mahalle; m² fiyatı; şehir hangi yöne büyüyor; devlet yatırımları; TOKİ ve Milli Emlak satışları). imarda MCP araçlarıyla veriye dayalı, yatırım tavsiyesi içermeyen bir bölge karşılaştırması çıkarır. Use when someone researches where to buy land in Turkey.
---

# Arsa araştırması (imarda.ai)

Amaç: kullanıcının sorusunu imarda araçlarından dönen veriyle cevaplamak. Sayı uydurma; araçta olmayan bilgi için "imarda verisinde yok" de.

## Sıra

1. Yer belli değilse: `il_sirala` ya da `ilce_sirala` (il vermeden). Bütçe varsa `azami_arsa_tl_m2`, küçük yerleri elemek için `asgari_nufus` kullan.
2. İl belliyse: `il_ozeti`, sonra `ilce_sirala` (o il) ve seçilen ilçeler için `ilce_ozeti`.
3. İlçe belliyse: `mahalle_sirala`, gerekirse `mahalle_ozeti`.
4. Yatırımlar sorulursa `il_yatirimlari`; uzun vadeli büyüme için `buyume_simulasyonu`.
5. Devletin sattığı arsalar için `devlet_arsalari`; bir ilanın fiyatını yorumlarken `fiyat_karsilastir`.

## Anlatım kuralları

- Önce kısa cevap, sonra karşılaştırma tablosu (en çok 5 satır), en sonda belirsizlikler.
- Bir ilanın fiyat farkını yalnız mahalle ortalamasına göre ver. İlçe ortalamasını ilçeleri karşılaştırırken kullan.
- Değer potansiyeli puanı (1–10) göreli bir sıradır, getiri tahmini değildir; güven düzeyini ("deneysel", "orta güven") aynen aktar.
- "Alın", "kazandırır", "kesin imara açılır", "garanti" gibi hüküm kurma. Bu veriler yatırım tavsiyesi değildir.
- Her yer için kayıttaki `sayfa` bağlantısını kaynak olarak ver.
- Tek parsel (ada/parsel) sorusu gelirse: bağlayıcıda parsel sorgusu yok; kullanıcıyı https://imarda.ai/panel/arsa-analizi adresine yönlendir. Bağlayıcı imar durumu için belediyeye başvurulması gerektiğini söyle.
- Kapsam dışı: konut/daire fiyatı, kira, Türkiye dışı.
