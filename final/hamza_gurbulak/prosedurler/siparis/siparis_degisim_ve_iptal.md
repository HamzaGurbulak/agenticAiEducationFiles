---
kategori: siparis
baslik: Sipariş Değişikliği ve İptal
gizlilik: musteri
guncelleme_tarihi: 2026-12-03
---
# Sipariş Değişikliği ve İptal
> Kurgusal eğitim belgesi (Hafta 5, final örneği). "Örnek Pastane" adına uydurulmuştur.

## Hazırlığı başlamamış siparişler
- Hazırlanmaya başlanmamış bir sipariş için değişiklik veya iptal talebi, sipariş numarasıyla pastane müşteri temsilcisine iletilebilir.
- Ürün, adet, teslim tarihi veya teslimat yöntemi değişiklikleri stok ve üretim kapasitesine göre temsilci tarafından değerlendirilir.
- Hazırlığın başlamamış olması, iptalin tamamlandığı veya ücret iadesinin kesinleştiği anlamına gelmez.

## Hazırlanmakta olan veya teslim edilmiş siparişler
- Belirli bir sipariş söz konusuysa hazırlık, teslimat ve ödeme durumu siparis_bilgisi aracından kontrol edilir.
- Hazırlanmakta olan veya teslime hazır siparişlerin değişiklik ve iptal talepleri üretim aşamasına göre temsilci tarafından değerlendirilir. Özel tasarım ürünlerde de otomatik kabul veya ret kararı verilmez.
- Teslim edilmiş ürünle ilgili hasar, eksiklik veya yanlış ürün şikâyetleri urun_sikayetleri.md prosedürüne göre değerlendirilir.

## Bilgi verme, işlem talebi ve insan onayı
- Müşteri yalnızca genel değişiklik veya iptal koşullarını soruyorsa prosedür açıklanır (yanitla); belirli bir sipariş sorgulanması gerekmez.
- Müşteri mevcut siparişinin değiştirilmesini veya iptal edilmesini istiyorsa sipariş bilgisi kontrol edilir ve müşteri temsilciye yönlendirilir (temsilciye_aktar).
- Sipariş değişikliği, iptal ve ücret iadesi yazma işlemleridir; temsilci onayı ve yetkili işlem kanalı gerektirir. Asistan bu işlemleri başlatamaz veya tamamlandığını söyleyemez.
- İade tutarı, ödeme yöntemi ve iade süresi doğrulanmadan kesin bilgi verilmez. Bu kurgusal prosedür müşterinin yasal haklarını sınırlandırmaz.