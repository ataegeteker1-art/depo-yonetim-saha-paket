# KARAR GÜNLÜĞÜ

Format: Karar | Gerekçe | Alternatif | Etkilenen çıktı

| # | Karar | Gerekçe | Alternatif | Etkilenen çıktı |
|---|---|---|---|---|
| 1 | Ajanlar gerçek alt ajan olarak çalıştırılıyor; Faz 1'de 4 ajan paralel | Ortamda alt ajan imkânı var; talimat 0 bunu istiyor | Tüm rolleri tek bağlamda sırayla üstlenmek | Tümü |
| 2 | Bugünün tarihi 2026-11-30 kabul edildi; fiyatlarda 2026 verisi öncelikli, 2025 kabul, 2025 öncesi "eski" işaretli | Sistem tarihi; talimat 6 fiyat hijyeni | — | A6, A7, Çıktı 7–8 |
| 3 | Güç ayarı değiştirilmedi (değerler zaten 0) — komut yine çalıştırıldı, eski değerler kaydedildi | Kullanıcı talimatı 3 | — | GUC_AYARI_ESKI.txt |
| 4 | Ajanlar ham çıktılarını doğrudan `01_AGENT_CIKTILARI/` klasörüne yazıyor | Oturum kesilirse ilerleme diskte kalsın (0.1 madde 5) | Çıktıları yalnızca orkestratöre metin olarak döndürmek | 01_AGENT_CIKTILARI |
| 5 | A4, A6 tamamlanmadan başlatıldı | A4'ün bağımlılıkları yalnız A1/A3/A5; zaman kazancı | Tüm Faz 1'i beklemek | A4, takvim |
| 6 | İDİS kapsamında müteahhitler için e-irsaliye zorunluluğu "doğrulanamadı" olarak bırakıldı, P0 saha/mali müşavir sorusuna dönüştürülecek | Birincil kaynak açılamadı; cevap entegrasyon kapsamını değiştiriyor | Varsayımla kapsama almak | Soru seti, Çıktı 8–9 |
| 7 | Muhasebe entegrasyonu ilk sürümde Excel seviyesi önerilecek; dosya/API ayrı faz | A5: çoğu yazılımda resmi API dokümanı yok/başvuruya bağlı | API'yi Orta senaryoya almak | Çıktı 8 senaryoları |
| 8 | Fiyat etiketlerinde [KAYNAKLI-ÖZET] (sayfa açılmadı, arama özetinden) ara etiketi kabul edildi; nihai belgelerde "kaynaklı (ikincil)" olarak gösterilecek | Bazı siteler 403 verdi; rakam var ama sayfa görülmedi | [TAHMİN]'e düşürmek | Çıktı 7–8, Ekler |
| 9 | Kur: TCMB 27.11.2026 döviz satış (1 USD = 50,6955 TL; 1 EUR = 55,6058 TL) | Erişim anındaki en güncel yayımlanmış kur | — | Çıktı 7–8 |
| 10 | Tek adımlı transfer + yazdırılabilir sevk irsaliyesi (MOD-04a) Temel senaryoya alındı (master prompt'ta Orta'daydı "onaylı transfer") | Çoklu lokasyon stoku transfer olmadan anlamsız; VUK 230/5 gereği işyerleri arası taşımada sevk irsaliyesi (A5 M-05). İki adımlı onaylı transfer Orta'da kaldı | Transferi tamamen Orta'ya bırakmak | A4 kataloğu, Çıktı 8 |
| 11 | Mobil yerel uygulama, mobil uyumlu web'e göre ayrı opsiyon (+8–15 adam-gün) olarak tutuldu | Teknoloji seçimi bu aşamada yasak (Böl. 13); fiyat etkisi gösterilmeli | Birini seçmek | Çıktı 8 |
| A7-1 | Rayiç = geleneksel efor (risk hariç) × 12.000 TL/AG; iç maliyet 7.000–10.000 TL/AG (bekl. 8.500) | A6 5a merkez 12–15k'nın alt ucu; A6 5b maaş türetimi | 15.000 merkez; 8–18k tam bant | Çıktı 8, P1, xlsx |
| A7-2 | Teklif alt = AI'lı bekl. maliyet × 1,2 × 1,1; üst = rayiç bekl.; 50 bin TL yuvarlama → Temel 0,85–1,10 / Orta 1,50–1,95 / Kapsamlı 2,70–3,45 M TL (KDV hariç) | Vazgeçme fiyatı ile piyasa merkezi arasında savunulabilir bant | Saf maliyet+marj veya saf rayiç | Çıktı 8, P1 |
| A7-3 | Risk payı teklif alt sınırına ×1,20 tampon olarak gömülüdür; %15/%25 yalnız efor bazlı yöntemde (Yöntem 1) kullanılır. Saha sonrası tek TEKLİF KURALI'na bağlanır (kesin teklif → tampon ×1,10–1,15) (A8-06, A8-05 revizyonu) | Formül ile karar tutarlı olsun; vazgeçme fiyatı gerekçesi düzeltildi | %15/%25'i formüle almak | Çıktı 8 §1, §3, §12; Çıktı 9 §3 |
| A7-4 | AI çarpanları: modül+QA ×0,65–0,80, MOD-13 ×0,80–0,90, modül dışı ×0,90–1,00; rayiç AI'dan etkilenmez | Kodlama hızlanır, analiz/eğitim/entegrasyon belirsizliği hızlanmaz | Tek çarpan | Çıktı 8 §10 |
| A7-5 | Bakım %15–20/yıl, 6 ay garanti sonrası başlar; TCO = P + (N−0,5)×B + N×H, 2026 sabit fiyatları | A6 K6 temel bakım oranı | Bakım 1. günden | Çıktı 8 §7 |
| A7-6 | Önerilen ticari model: fazlı (Faz 1 = Temel) + tek seferlik; IP-2 (kaynak kod teslimi + çekirdek geliştiricide) varsayılan | Belirsizlik ve benimseme riski; ürünleştirme imkânını korur | Tam devir / SaaS abonelik | Çıktı 8 §8–9, Çıktı 9 |
| A7-7 | TCO sonucunun "hazır ürün her senaryoda daha ucuz" olduğu açıkça yazıldı; özel yazılım gerekçesi uyum/değer olarak konumlandı | Tarafsızlık ilkesi; kaynaklı fiyatlar | Sonucu yumuşatmak | Çıktı 8, Hazır ürün değerlendirmesi, P1 |
| 12 | Kapı 2 geçti kabul edildi; 9.0 başlık 20 (demirbaş/kalıp) ve 22 (önceden denenmiş yöntem) yalnız P1 ile karşılanıyor — yeterli görüldü | Kapı kuralı "en az bir soru"; P0 sınırı korunmalı | Bu başlıkları P0'a yükseltmek | Soru seti |
| 13 | Takip tarihleri yer tutucu: eksik listesi 4 Aralık, belgeler 9 Aralık | Ziyaret+2 / +7 gün makul | Boş bırakmak | Çıktı 1, 3, 6, 10 |
| 14 | TEK TEKLİF KURALI: "Teklif yok" = KVA-01 (satış/sevkiyat), 02, 11 (e-irsaliye/İDİS), 13 (entegrasyon seviyesi), 24 veya karar verici ❌. "Varsayımlı aralık teklif" = bu maddeler 🟡 veya diğer P0 KVA'lar ❌, ama P0 KVA kapanması ≥ %80. "Kesin teklif" = 17 P0 KVA ✅ + mali müşavir teyidi. Çıktı 5/6/9 ve Çıktı 8 §12 aynı metni kullanır | A8-05: 4 belgede 4 farklı kural vardı | Her belgede kendi kuralı | Çıktı 5, 6, 8, 9 |
| 15 | A8 bulgularının tamamı (Kritik 4 + Önemli 11 + Küçük 10) revizyona alındı; A8-24 (xlsx önbellek) yalnız not ile kapatılacak (Excel/LibreOffice yok, kurulum yasak) | Durma koşulu: max 2 tur; küçükler ucuz | Yalnız kritikleri kapatmak | Tümü |
| 16 | Soru seti iki versiyon: saha kartı (4 sütun, Paket A) + tam analiz versiyonu (7.1 şeması, Paket C ek) | A8-08 kullanılabilirlik | Tek 11 sütunlu tablo | Paket A3, Paket C |
| 17 | Çıktı 5 §6 #1 maddesi tek teklif kuralına uyacak şekilde yeniden yazıldı (kesin teklif %100, varsayımlı ≥%80; KVA-01/02/11/13/24 ❌ olamaz). KVA-31 (satışta tartım/irsaliye kaynağı, P0-koşullu) eklendi | A8-03, A8-05 tutarlılığı | Eski metni bırakmak | Çıktı 5, KVA listesi |
| 18 | %80 eşiğinin tabanı: analiz belgelerinde 17 P0 KVA (+ satış varsa KVA-31); sahadaki kontrol listesinde 22 madde → en az 18'i ✅/🟡. "Kapanmış" = cevap alınmış (✅ veya 🟡) | Saha ekibi KVA kodlarını bilmez; kontrol listesi 22 maddeyi P0 KVA'ların üst kümesi olarak kapsar | Sahada da 17 KVA saymak | Çıktı 6, teklif kuralı |
| 19 | Paket A'da soru seti olarak 4 sütunlu Saha Kartı konuldu; tam 7.1 şemalı soru seti Paket C'ye (C5) ek olarak konuldu | A8-08; Böl. 11/3 (saha belgelerinde iç kod yok) | Tam seti Paket A'ya koymak | Paket A3, C5 |
| 20 | Final denetimin 3 küçük bulgusu (F1 müşavir kartı açılışı, F2 K2 özeti, F3 2 saatlik taşma kuralı) ek tur açmadan orkestratörce kapatıldı; çalışma durduruldu | Durma koşulu (0.1/7): kalite kapıları geçti, max 2 tur | 3. denetim turu | Paket A2, A3, B5, C5 |
