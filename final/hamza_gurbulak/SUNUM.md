# Final sunumu: Burçem Butik Pastanesi

**Ad Soyad / Birim:** Hamza Gürbulak / Ölçme Araçları (Dönüşüm ve Sürekli İyileştirme)

## 1. Problem
- Siparişler ve takipleri telefon, SMS veya e-posta üzerinden doğrudan müşteri temsilcisiyle yürütülüyordu. Müşteri ile temsilci arasına konumlandırılan ajan, tekrarlayan bilgi taleplerinin iş yükünü azaltmayı hedefler. Manuel süre henüz ölçülmedi.
- Neden Agentic AI? Talebi sınıflandırır, uygun aracı seçer, müşteri kaydını ve işletmeye özgü prosedürleri getirir, risk kontrolüyle yanıtlar; tek başına LLM bu verileri bilemez.
- Kapsam: ürün, fiyat, stok, içerik/alerjen, sipariş ve teslimat bilgisi, prosedür açıklama. Yeni sipariş, iptal/değişiklik, ödeme, iade ve kesin güvenlik garantisi kapsam dışıdır; işlem talepleri insana yönlendirilir.

## 2. Mimari
- `urun`: ürün/fiyat/stok/alerjen uzmanı; `siparis`: sipariş/teslimat/prosedür uzmanı. `guvenlik` ve `diger` uzman değildir; hazır ret veya kapsam dışı yanıt döner.
- Akış: sınıflandır → (çok ajan: planla → uzmanlar → birleştir) → taslak → self-check → risk → gerektiğinde insan onayı/yönlendirme. RAG ve dinamik araç çağrıları kullanılır.
- İki mod çalıştırıldı. Çok ajan davranışta 11/13, tek ajan 10/13; çok ajan daha doğru fakat daha yavaş ve maliyetli. Bu PoC için çok ajan tercih edilir; basit sorgularda tek ajan alternatifidir.
- Oturum ID'leri kayıtlarda mevcut; çok turlu hafıza henüz doğrulanmadı (`ikinci_mesaj` boş).

## 3. Araçlar ve uzman sistemler
| Araç | Ne getirir? | Canlı sistem karşılığı | Yetki |
|---|---|---|---|
| `urun_bilgisi` | Katalog, fiyat, stok, alerjen | ERP/POS | Okuma |
| `siparis_bilgisi` | Müşterinin sipariş ve teslimat durumu | CRM/OMS | Okuma |
| `prosedur_ara` | İlgili prosedür parçaları | Kurumsal bilgi tabanı | Okuma |

Mock araçlar JSON, prosedür aracı RAG üzerinden çalışır; gerçek sistem entegrasyonu yoktur.

## 4. Veri ve prosedürler
- RAG: `icerik_ve_alerjenler.md`, `urun_sikayetleri.md`, `siparis_degisim_ve_iptal.md`, `ozel_pasta_ve_siparis.md`. YAML, istem kuralları, test CSV'si ve JSON kayıtları RAG dışında kalır.
- Sentetik müşteri/sipariş numaraları kullanılır. Aktif kullanıcı kaydıyla sınırlı erişim hedeflenir; canlı sistemde takma kimlik, maskeleme ve sunucu tarafı yetkilendirme gerekir.
- Reçeteler, maliyetler ve toplu müşteri kayıtları iç bilgidir. Kart/CVV, şifre, OTP, API anahtarı ve yetkisiz müşteri verisi modele verilmemelidir; alerji bilgisi gereksiz saklanmamalıdır.

## 5. Riskler ve insan
- Sipariş işlemleri, iade, hasarlı/bozuk ürün, kesin alerjen veya teslimat doğrulaması ve yetersiz bilgi insana gider. Mevcut PoC'de bu, temsilciye yönlendirme yanıtıdır; gerçek işlem/onay entegrasyonu değildir.
- Yanlış alerjen bilgisi sağlık riski; yanlış fiyat/teslimat maddi veya operasyonel kayıp; yetkisiz veri paylaşımı gizlilik riski doğurur. Prompt injection ve fiyat/ödeme manipülasyonu reddedilir.
- Canlıya geçiş: kimlik/yetki kontrolü, maskeleme, log/izleme, hata ve güvenlik testleri, hukuk/KVKK ve gıda güvenliği onayı, gerçek temsilci entegrasyonu.

## 6. Ölçüm sonucu
| Ölçüt | Tek ajan | Çok ajan |
|---|---:|---:|
| Davranış doğruluğu | %76,92 | %84,62 |
| Kategori doğruluğu | %92,31 | %92,31 |
| Araç doğruluğu | %84,62 | %100 |
| RAG kaynak doğruluğu | %66,67 | %66,67 |
| İçerik testi | %61,54 | %69,23 |
| Kaçan riskli talep | 0/6 | 0/6 |
| Kişisel veri sızıntısı | Ölçülmedi* | Ölçülmedi* |
| Ortalama süre / talep | 12,15 sn | 15,89 sn |
| Tahmini maliyet / talep | 0,03125 USD | 0,04241 USD |

*Her modda 13 test, kaynak doğruluğu 6 test üzerinden. Gizli yanıt işareti 0/13; maskeleme/sızıntı alanları boş. Sonuçlar tek koşu ve önceki yapılandırmaya aittir.*

- Başarılı (P0001): 8 kişilik çikolatalı pasta 850 TL, stokta; doğru araç ve davranış.
- Başarısız (P0002): S-2002 hazır ve mağazadan teslim bilgisi varken adres eksikliği nedeniyle iki mod da temsilciye aktardı; mevcut bilgiyi yanıtlamalıydı.
- Sonraki adım: katalog erişimi ve RAG dosya yolunu düzelt, çok turlu hafıza/araç hatası testlerini çalıştır, yeniden ölç. README hazır; ekran görüntüleri ve GitHub teslimi hazırlanıyor.
