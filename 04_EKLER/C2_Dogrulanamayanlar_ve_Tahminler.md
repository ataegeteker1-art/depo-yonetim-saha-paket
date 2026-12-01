# C2 — Doğrulanamayan Veriler ve Tahminler

## 1. Mevzuat/entegrasyon — doğrulanamayanlar

| # | Konu | Durum | Ne yapılmalı |
|---|---|---|---|
| D1 | e-irsaliye 10M TL / e-fatura 3M TL eşiklerinin **resmi tebliğ metni** (509 güncel şekli) | Yalnız ikincil kaynaklar (birbiriyle tutarlı); GİB PDF'i açılamadı | Mali müşavirden teyit; ebelge.gib.gov.tr |
| D2 | 2025–2026'da 509 S.N.'yi değiştiren yeni tebliğ var mı | 573 S.N. (12.11.2024) sonrası resmi değişiklik bulunamadı; bir kaynak "1.1.2027'den itibaren tüm faturaların elektronik olması beklentisi" diyor | Takip edilmeli |
| D3 | Yapı müteahhitlerinin İDİS nedeniyle **1M TL e-irsaliye** kapsamına girip girmediği | İDİS kapsamı kesin, e-irsaliye bağı ikincil kaynaklı ve müteahhit özelinde belirsiz | **Sahada + mali müşavire sorulacak** (yüksek önem: e-irsaliye kapsamını değiştirir) |
| D4 | Tedarikçiye iadede sevk irsaliyesi zorunluluğu | Genel VUK 230 mantığına dayalı çıkarım | Mali müşavir |
| D5 | Logo Go 3 için REST desteği; Netsis 3 REST kapsamı; Mikro, Luca, Zirve, İşbaşı resmi API uç noktaları; Paraşüt stok/irsaliye uç noktaları | Resmi dokümanda doğrulanamadı | Program/sürüm sahada öğrenildikten sonra üreticiden doküman talebi |
| D6 | Özel entegratörlerin gelen e-irsaliye çekme API'leri (uç nokta, ücret) | Entegratöre özgü; genel kaynak yok | Firmanın entegratörü öğrenilince |
| D7 | Türkiye'nin KVKK md.9 kapsamında yeterlilik kararı verdiği ülke | Bulunamadı | kvkk.gov.tr (sertifika hatası nedeniyle açılamadı) |
| D8 | KVKK 2026/921 sayılı karar (konum/kamera mı, biyometrik mi) | Kaynaklar çelişkili | Konum takibi önerilecekse karar metni okunmalı |
| D9 | Kantar yazılımı–e-irsaliye ve hazır beton santrali entegrasyon standardı | Bulunamadı | Sahada marka/ürün öğrenilirse araştırılır |
| D10 | Nebim güncel durumu | Araştırılmadı (düşük olasılık) | Gerekirse |
| D11 | e-irsaliye cezası 2026 (17.000 TL/belge) | Tek ikincil kaynak | Kullanılacaksa teyit |

## 2. Piyasa/fiyat — fiyat yayınlamayanlar
| Ürün | Durum | Tahmin yöntemi (gerekirse A7 için) |
|---|---|---|
| Procore | ACV bazlı yıllık teklif | Tahmin edilmedi; KOBİ için aşırı |
| Buildertrend | Özel teklif formu | Tahmin edilmedi |
| Uyumsoft İnşaat ERP | Teklif | Logo Tiger 3 düzeyi (350 bin TL+ lisans) üst referans alınabilir [TAHMİN] |
| Gölge Şef Kurumsal | Teklif | Standart paket 8.999 TL/ay alt sınır |
| SAP Business One | SAP fiyat yayınlamıyor (yalnız ikincil partner verisi) | — |
| Netsis, Nebim, Sentez, Univera, DİA | Fiyat sayfası bulunamadı | Logo GO Wings / Mikro Jump bandı benzer segment referansı [TAHMİN] |
| Mikro Fly / Run | Fiyat sayfasında yer almıyor | — |
| Sortly Enterprise | Teklif | — |
| MobilRut >10 kullanıcı | Teklif | — |


## 3. Piyasa/fiyat — doğrulanamayanlar
- Paraşüt Ticari İşletme Programı fiyatı (sayfa açılmadı; arama özetindeki 940/11.280 başka pakete ait olabilir). Not: e-Fatura + Ön Muhasebe'deki 940 ₺ çelişki değil, yıllık liste fiyatının aylık karşılığı (A8-16).
- KolayBi', BizimHesap, İşbaşı özellik tiklerinin bir kısmı sayfa metninden okunamadı (matriste `?`).
- Odoo TR fiyat sayfası düzeni belirsiz (EUR vs USD 31,10 çelişkisi).
- Logo WMS fiyatı 2025 listesi; 2026 güncel WMS listesi bulunamadı.
- Urovo el terminali TL fiyatı; ribbon fiyatı; ücretli SSL fiyatı; dayanıklı (polyester) etiket fiyatı.
- KİK/EKAP stok/depo yazılımı ihale sonuç bedeli bulunamadı.
- Önceki Yazılımcı 2026 maaş anketi bulunamadı (2025 kullanıldı); Kariyer.net, Glassdoor, Youthall sayfaları doğrudan açılamadı.
- Bionluk'ta stok yazılımı ilan fiyatı bulunamadı.
- Kurulum/veri aktarımı/eğitim için ayrı Türkiye ajans fiyatı yok → adam-gün ile türetilecek.

### Çeşitlilik hedefleri
| Hedef | Sonuç | Durum |
|---|---|---|
| Türkiye SaaS ≥ 5 ürün | Paraşüt, BizimHesap, Logo İşbaşı, KolayBi', MobilRut, Evobulut, Stok Pratik = **7** (+ 3 uluslararası) | ✔ Ulaşıldı |
| İnşaat özel ≥ 3 çözüm | KontrolJet/santiye.de, Gölge Şef, FieldApp, ŞantiyePro, Fieldwire fiyatlı = **5** (+ Procore, Buildertrend, Uyumsoft teklif bazlı) | ✔ Ulaşıldı |
| Özel geliştirme ≥ 5 kaynak | Vayes, Mostidea, Ininia, Karekod, Pratik Hesaplama, Techsy, Lemon.io, Upwork, Armut + 4 maaş kaynağı = **13** | ✔ Ulaşıldı (KİK verisi yok) |


## 4. Kaynak oranı
Etiketli tablo satırı sayımı (A8 revizyonu sonrası; "iletişime geçin"/"doğrulanamadı" satırları hariç; 5b maaş satırları dahil): toplam **97** kayıt → `[KAYNAKLI]` **85**, `[KAYNAKLI-ÖZET]` **10**, `[KAYNAKLI-türetim]` **1** (Mostidea 15.000 TL/AG, TL ÷ AG ile türetildi), `[TAHMİN]` **1** (kurulum/eğitim satırı; ayrıca MobilRut yıllık tutarı ve 5b türetimi satır içi tahmin). Paraşüt Ticari İşletme satırı "doğrulanamadı"ya alındı.

| Küme | [KAYNAKLI] | [KAYNAKLI-ÖZET] | [KAYNAKLI-türetim] | [TAHMİN] |
|---|---|---|---|---|
| 1 SaaS | 21 | 0 | 0 | 0 |
| 2 ERP stok modülü | 12 | 0 | 0 | 0 |
| 3 İnşaat özel | 6 | 0 | 0 | 0 |
| 4 WMS/ERP | 8 | 0 | 0 | 0 |
| 5 Özel geliştirme | 9 | 7 | 1 | (türetim) |
| 6 Ek hizmet | 14 | 1 | 0 | 1 |
| 7 Donanım | 15 | 2 | 0 | 0 |

- Sayfa görülerek kaynaklı: 85/97 = **%88**
- Özet ve türetim dahil kaynaklı: 96/97 = **%99**
- Kalite Kapısı 1 eşiği (%80 [KAYNAKLI]) **sağlandı**; özetten gelen 10 kalem (çoğu maaş/freelance verisi) teklif öncesi tekrar kontrol edilmeli.


## 5. Başlıca tahminler `[TAHMİN]` (hesap mantığı ilgili belgede)

| Tahmin | Değer | Mantık / dayanak | Nerede |
|---|---|---|---|
| Modül eforu (yalnız modül, AI desteksiz tek geliştirici) | Temel 35–59 · Orta 72–121 · Kapsamlı 131–249 adam-gün | Modül × karmaşıklık; deneyim bazlı | B1 (modül kataloğu) |
| Koşullu modüller | Satış/sevkiyat 12–22 · Kiralık ekipman 6–12 · Taşeron 5–10 · Kantar 5–15 adam-gün | Aynı | B1 |
| Entegrasyon eforu | Excel 2–6 · dosya 8–15 · tek yönlü API 15–30 · çift yönlü 25–45 · gelen e-irsaliye 10–20 adam-gün | Seviye tablosu | B4 (mevzuat bölümü) |
| İç maliyet | 7.000–10.000 TL/adam-gün (beklenen 8.500) | 2025 maaş anketi türetimi | B3 |
| Rayiç günlük ücret | 12.000 TL/adam-gün (bant 8.000–18.000) | Ajans/freelance ilanları | B3 |
| AI destekli geliştirme etkisi | Efor −%18–21, maliyet −%14–17; rayiç değişmez | Varsayımsal çarpanlar | B3 §10 |
| Önerilen teklif bandı (KDV hariç) | Temel 0,85–1,10 · Orta 1,50–1,95 · Kapsamlı 2,70–3,45 M TL | Alt: AI'lı maliyet × 1,2 × 1,1; üst: rayiç | B3 §4 |
| Yıllık bakım | Teklifin %15–20'si, 6 ay garanti sonrası | Tek TR kaynağı (2024 verisi) + global + ajans aylık sabit | B3 |
| ROI (hayali örnek firma, Orta) | Geri dönüş ≈43 ay (bant 23–137 ay) | Örnek girdiler; firma verisi yok | B3 §11 |
| Donanım paketleri | H1 ≈36–40 bin · H2 ≈72–94 bin TL | E-ticaret ilan fiyatları | B3 §4.1 |
| Yol haritası süreleri | Faz 1: 6–10 hafta + 4 hafta pilot; Faz 2: 8–12; Faz 3: 10–16 hafta | Efor bandından türetim | B5 |
