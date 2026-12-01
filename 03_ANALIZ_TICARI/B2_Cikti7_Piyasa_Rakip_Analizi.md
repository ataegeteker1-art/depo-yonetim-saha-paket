# B2 — Kaynaklı Piyasa ve Rakip Analizi

Sarıpekmez İnşaat – Dijital Depo ve Malzeme Yönetimi · Keşif aşaması · Hazırlanma: 30 Kasım 2026

> **Kod açıklaması:** Metindeki A1–A8 kodları çalışma dosyalarına atıftır: A1 = Senaryo haritası (S/M/G/P/K/H), A2 = Saha görüşme paketi (soru ID'leri), A3 = Stok kontrol haritası (STK/H/Z), A4 = Veri modeli, kritik veri alanları (KVA), modül kataloğu (MOD/EK), A5 = Mevzuat ve entegrasyon haritası (M/D), A6 = Piyasa veri tabloları ve rakip matrisi, A7 = Fiyatlandırma modeli, A8 = Kalite denetimi. Ham dosyalar: `01_AGENT_CIKTILARI/`.


---

# A7 — Bu Firma İçin Hazır Ürün Yeterli Olabilir mi?

**Tarih:** 2026-11-30 · **Dayanak:** A6_Rakip_Ozellik_Matrisi, A6_Piyasa_Veri_Tabloları (erişim 2026-11-30), A7 Çıktı 8 §7 TCO.
**Not:** Değerlendirme tarafsızdır. Firmanın ihtiyaçları henüz bilinmiyor; aşağıdaki her yargı **saha cevabına bağlıdır** `[VARSAYIM]`. Fiyatlar KDV hariçtir (aksi belirtilmedikçe).

---

## 1. Hazır ürün neden YETERLİ olabilir

1. **Maliyet farkı büyük.**
   - 5 yıllık TCO'da hazır ürünler 3–15 kullanıcı için **0,13–1,55 M TL**. Bu bantta KDV'si belirtilmemiş ürünler KDV hariç kabul edildi; BizimHesap yenilemeleri liste fiyatıyla hesaplandı.
   - Özel yazılım Temel'in 5 yıllık TCO'su ≈ **1,79 M TL**, Orta'nınki ≈ **3,16 M TL** (Çıktı 8 §7.3).
   - Firma başı fiyatlanan ürünlerde kullanıcı sayısı maliyeti değiştirmiyor: BizimHesap 8.352 TL/yıl; Gölge Şef 8.999 TL/ay, KDV belirtilmemiş.
2. **Hız ve risk.** Hazır ürün haftalar içinde kullanılabilir. Geliştirme, hata ve sürdürülebilirlik riski satıcıdadır. Hazır üründe, özel yazılımdaki küçük ekibe bağımlılık riski yoktur (Çıktı 9 R18–R19).
3. **Temel ihtiyaçlar karşılanıyor.** A6 matrisinde sayfa kanıtıyla görülenler:
   - Malzeme kartı, giriş ve çıkış: çoğu üründe ✔.
   - Depolar arası transfer: BizimHesap, MobilRut, Evobulut.
   - Sayım: MobilRut, Evobulut.
   - Barkod/mobil: MobilRut, Evobulut, Paraşüt.
   - e-irsaliye: Paraşüt, İşbaşı, KolayBi', MobilRut, Logo.
   - Bunlar Temel senaryonun büyük kısmıdır.
4. **İnşaat-özel ürünler var.** FieldApp, ŞantiyePro ve Gölge Şef'te şantiye bazlı mal kabul, irsaliye fotoğrafı/OCR, offline, satın alma talebi ve hakediş sayfa kanıtıyla görülüyor (A6 matrisi).
5. **Muhasebe zaten bir ön muhasebe SaaS'ında ise** (Paraşüt, BizimHesap, İşbaşı vb.) aynı ürünün stok/depo modülü entegrasyon ihtiyacını tamamen ortadan kaldırabilir.

## 2. Hazır ürün neden YETERSİZ kalabilir

1. **Hiçbir ürün sayfası, A4'teki 18 modül başlığının tamamını kanıtlamıyor** (A6 matrisi; `?` doğrulanamadı demektir, "yok" demek değildir). Özellikle:
   - **Depo-odaklı SaaS** (MobilRut, Evobulut): proje/şantiye maliyeti, satın alma talebi, onay akışı doğrulanamadı.
   - **Ön muhasebe SaaS'ları:** onaylı transfer, zimmet, offline ve şantiye maliyeti için kanıt yok.
   - **İnşaat-özel uygulamalar:** barkod okuma, iade, sayım, transfer onayı ve muhasebe/e-irsaliye entegrasyonu doğrulanamadı. Gölge Şef Standart'ta denetim izi yok (✖, yalnız Kurumsal'da).
2. **İnşaat malzeme akışlarının bir kısmı genel stok programına oturmayabilir** `[SEKTÖR-GENEL]`:
   - depoya hiç girmeyen doğrudan şantiye teslimi (KVA-04)
   - irsaliyenin birden fazla şantiyeye bölünmesi (KVA-05)
   - iki adımlı transfer + transit (KVA-10)
   - taşeron malzemesi (KVA-03)
   - kiralık kalıp/iskele (KVA-21)
3. **Kullanıcı başı fiyatlamada ölçek büyüdükçe fark kapanıyor.** 15 kullanıcılı MobilRut'un 5 yıllık TCO'su 1,55 M TL, özel Temel ise 1,79 M TL. MobilRut'ta 10 kullanıcının üstü teklife tabi.
4. **Birden fazla ürünü birleştirme ihtiyacı.** Muhasebe + depo + şantiye için 2–3 ayrı abonelik ve aralarında elle veri taşıma gerekebilir. Bu gizli iş gücü maliyeti TCO tablosunda yok.
5. **Veri sahipliği ve barındırma.** Bazı uluslararası ürünler (Zoho, Sortly, inFlow, Fieldwire) yurt dışında barındırılıyor. Bu durumda KVKK md.9 yükümlülüğü doğar (A5 M-13). Türk SaaS'larının barındırma yeri bu çalışmada doğrulanmadı.

## 3. Dengeyi değiştirecek saha cevapları

| Saha cevabı (KVA) | Hazır ürün lehine | Özel yazılım lehine |
|---|---|---|
| KVA-01 Satış/sevkiyat | Yok veya basit fatura satışı (ön muhasebe SaaS'ı karşılar) | Stoktan satış + şantiye tüketimi + sevkiyat birlikte, kendine özgü akış |
| KVA-13 Muhasebe programı | Muhasebe bir SaaS'ta ve stok modülü var; ya da dış müşavir + Excel yeterli | Masaüstü ERP'den farklı bir sistemle sıkı entegrasyon şart, ama ERP'nin kendi stok modülü saha ihtiyacını karşılamıyor |
| KVA-02 / 24 Lokasyon ve kullanıcı | 1–2 lokasyon, ≤5 kullanıcı | Çok lokasyon, 10+ kullanıcı (kullanıcı başı SaaS pahalanır) |
| KVA-10 / 23 Transfer ve onay | Tek adımlı transfer, onay yok | İki adımlı onaylı transfer, görevler ayrılığı, tutar eşiği |
| KVA-15 / 14 Proje maliyeti | Şantiye = lokasyon yeterli, yalnız miktar | Proje/maliyet merkezi hiyerarşisi + değer + transferde maliyet aktarımı |
| KVA-04 / 05 / 03 / 21 İnşaat-özel akışlar | Yok veya nadir | Sık ve parasal etkisi büyük |
| KVA-25 İnternet | Var | Yok + barkodlu sayım/mal kabul birlikte isteniyor (hazır üründe offline + barkod kombinasyonu doğrulanmadı) |
| Önceki deneyim (konu 22) | Bir hazır ürün denenmiş, bırakılma nedeni eğitim/disiplin | Denenmiş, bırakılma nedeni ürünün akışa uymaması (kanıtla) |
| ROI baz verisi | Kayıp/zaman kaybı küçük (yıllık brüt fayda < 0,85 M TL; Orta senaryo 36 ayda bile geri dönmez) | Yıllık brüt fayda ≥ 1,12 M TL (Orta senaryo 24 ayda geri döner, Çıktı 8 §11.3) |

## 4. Öneri

- **Sahada hazır ürün seçeneğini açıkça masada tutun.** Firma ihtiyaçlarını "zorunlu / olsa iyi" diye ayırın.
- Zorunlu ihtiyaçların ≥ %80'ini karşılayan 2–3 hazır ürün varsa, ziyaret sonrasında **demo ile doğrulayın** ve firmaya bunu söyleyin. Bu durumda ekibin rolü kurulum, veri aktarımı ve eğitim danışmanlığına dönebilir (5–10 AG; ≈60–120 bin TL `[TAHMİN]`).
- Zorunlu ihtiyaçların önemli kısmı hazır ürünlerde yoksa ve bu açık para kaybettiriyorsa, özel yazılım savunulabilir hâle gelir. Bu durumda **Faz 1 (Temel, 0,85–1,10 M TL)** ile başlanması önerilir.
- Ekip ürünleştirmeyi düşünüyorsa Model D (kurucu müşteri) maliyet farkını büyük ölçüde kapatır (Çıktı 8 §8).


---

# A6 — Piyasa Veri Tabloları (Kaynaklı)

**Hazırlayan:** A6 Piyasa & Rakip Araştırmacısı · **Erişim/derleme tarihi:** 2026-11-30 (tüm URL'ler bu tarihte erişildi)
**Kapsam:** Bölüm 6 / A6 kartındaki 7 küme. Şema: Bölüm 7.3.
**Kur (TL çevirileri için):** TCMB 27.11.2026 döviz satış kuru — **1 USD = 50,6955 TL; 1 EUR = 55,6058 TL** (kaynak: https://www.tcmb.gov.tr/kurlar/202611/27112026.xml; 30.11.2026 kuru henüz yayımlanmamıştı, `today.xml` de 27.11.2026'yı döndürdü). Çeviriler bilgi amaçlıdır; fatura kuru farklı olabilir.

**Okuma kuralları**
- Lisans/abonelik bedelleri (Küme 1–4) ile özel geliştirme/proje bedelleri (Küme 5) **ayrı tablolardadır; birbirine eklenmez.** Karşılaştırma yalnızca A7'nin TCO hesabında, aynı süre bazında yapılır.
- `[KAYNAKLI]` = fiyat, belirtilen URL'de sayfa açılarak görüldü. `[KAYNAKLI-ÖZET]` = sayfa doğrudan açılamadı (403/410/boş), fiyat yalnızca arama motoru sonuç özetinde görüldü; kaynaklı sayılır ama zayıf kanıttır, teklif öncesi tekrar kontrol edilmeli. `[TAHMİN]` = hesap mantığı yazılı türetim.
- "Eski" = 2025 öncesine ait veya 2024 verisine dayandığı açıkça yazan kaynak.
- Satıcı/ajans sayfaları ticari çıkarlı kaynaklardır; rakamlar "ilan edilen fiyat"tır, pazarlık sonrası fiyat değildir.

---

## KÜME 1 — Türkiye SaaS stok/depo ve ön muhasebe (stok modüllü) yazılımları

| Ürün/Firma | Kategori | Paket/Kapsam | Fiyat | Para birimi | KDV | Model | Birim | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Paraşüt | SaaS | e-Fatura + Ön Muhasebe (stok-ürün takibi, e-irsaliye, mobil uygulama + barkod okuma) | 1.450 | TL | Hariç | Aylık | Firma | https://www.parasut.com/on-muhasebe-fiyatlari | 2026-11-30 | [KAYNAKLI] | Aylık ödeme fiyatı. Sayfadaki üstü çizili 940 ₺ çelişki değil: yıllık liste fiyatının (11.280 ₺) aylık karşılığı (11.280/12). A8 teyidi: 02.11–31.12.2026 yeni aboneye %20 kampanya |
| Paraşüt | SaaS | e-Fatura + Ön Muhasebe — yıllık | 9.024 | TL | Hariç | Yıllık (toplam) | Firma | https://www.parasut.com/on-muhasebe-fiyatlari | 2026-11-30 | [KAYNAKLI] | ≈752 ₺/ay; **kampanyalı** (liste 11.280 ₺/yıl + KDV; kampanya 31.12.2026'ya kadar). TCO'da yenileme yıllarında liste fiyatı kullanılmalı |
| Paraşüt | SaaS | Paraşüt XL (kayıt limitleri aşılınca geçilen paket) | 2.610 / 20.304 | TL | **Dahil** | Aylık / Yıllık | Firma | https://www.parasut.com/on-muhasebe-fiyatlari | 2026-11-30 | [KAYNAKLI] | Başlangıçta satın alınamıyor |
| Paraşüt | SaaS | Ticari İşletme Programı (stok + çoklu depo takibi) | — | TL | — | — | Firma | https://www.parasut.com/lp-ticari-isletme-programi | 2026-11-30 | doğrulanamadı | Arama özetindeki 940 / 11.280 rakamları büyük olasılıkla e-Fatura + Ön Muhasebe paketinin liste fiyatının yanlış ürüne atanması (A8-16); sayfa açılmadı, fiyat kullanılmamalı |
| BizimHesap | SaaS | Temel Ticaret (ön muhasebe; stok ve depo takibi, depolar arası transfer, kritik stok) | 696 (yıllık ödemede; yıllık 8.352) | TL | Hariç | Aylık eşdeğer / Yıllık | Firma, sınırsız kullanıcı | https://www.bizimhesap.com/fiyatlar | 2026-11-30 | [KAYNAKLI] | Aylık/yıllık fiyatlar **süreli %20 kampanya** (yeni abone); liste 870/ay, 10.440/yıl + KDV. TCO yenilemelerinde liste fiyatı kullanılmalı |
| BizimHesap | SaaS | Tam Ticaret (Temel + e-ticaret, çift taraflı stok entegrasyonu) | 880 (yıllık 10.560) | TL | Hariç | Aylık eşdeğer / Yıllık | Firma, sınırsız kullanıcı | https://www.bizimhesap.com/fiyatlar | 2026-11-30 | [KAYNAKLI] | Süreli %20 kampanya (liste 1.100/ay, 13.200/yıl); e-irsaliye ve barkod sayfada belirtilmemiş |
| Logo İşbaşı | SaaS | Ön Muhasebe Paketi (stok takibi) | 463 / 5.550 | TL | Hariç | Aylık / Yıllık | Firma | https://www.isbasi.com/fiyatlar | 2026-11-30 | [KAYNAKLI] | Yıllıkta %25 indirim ibaresi |
| Logo İşbaşı | SaaS | e-Dönüşüm + Ön Muhasebe | 738 / 8.850 | TL | Hariç | Aylık / Yıllık | Firma | https://www.isbasi.com/fiyatlar | 2026-11-30 | [KAYNAKLI] | e-irsaliye gönderimi e-Dönüşüm paketinde; depo özelliği belirtilmemiş |
| KolayBi' | SaaS | Ofis Standart (stok, depo, e-irsaliye — çıkarımsal) | 10.800/yıl veya 1.550/ay | TL | **Dahil** | Yıllık / Aylık | Firma | https://www.kolaybi.com/fiyatlar | 2026-11-30 | [KAYNAKLI] | Özellik tiklerini sayfa metninden okuyamadık; stok/depo/e-irsaliye yalnız Ofis paketlerinde görünüyor |
| KolayBi' | SaaS | Ofis PLUS | 12.000 | TL | Dahil | Yıllık | Firma | https://www.kolaybi.com/fiyatlar | 2026-11-30 | [KAYNAKLI] | Sadece yıllık |
| MobilRut (Barkosoft) | SaaS (depo odaklı) | Depo Programı: sınırsız depo, transfer, mal kabul, sevk, sayım, barkod/el terminali/telefon kamerası | 1.950 | TL | **KDV yok** (4691 s. Kanun istisnası; hizmetlere +%20) | Aylık (yıllıkta 2 ay bedava ≈19.500/yıl [TAHMİN-hesap]) | Kullanıcı (1–10; üstü teklif) | https://www.mobilrut.com/fiyatlar/ | 2026-11-30 | [KAYNAKLI] | Türkiye'de depo-özel SaaS için en net fiyatlı örnek |
| MobilRut | SaaS eklenti | API Standart / Profesyonel | 2.500 / 5.000 (yıllık 25.000 / 50.000) | TL | KDV yok | Aylık / Yıllık | Firma | https://www.mobilrut.com/fiyatlar/ | 2026-11-30 | [KAYNAKLI] | Muhasebe entegrasyonu için referans |
| Evobulut | SaaS | Stok modülü (Ön Muhasebe/Satış/ERP Bulut içinde) — başlangıç | 475'ten başlayan | TL | Belirtilmemiş | Aylık | Firma (karşılaştırma tablosunda 5 kullanıcı) | https://www.evobulut.com/stok-takip-programi | 2026-11-30 | [KAYNAKLI] | Kullanıcı ve modüle göre artıyor; sınırsız depo, transfer, QR/barkod, mobil sayım |
| Stok Pratik | SaaS | Hazır bulut paket (kademe belirtilmemiş) | ~149'dan başlayan | TL | Belirtilmemiş | Aylık | Firma | https://stokpratik.com.tr/blog/magazacilik-yazilimi/stok-takip-programi-fiyatlari-2026-hazir-paket-mi-oezel-program-mi/ | 2026-11-30 | [KAYNAKLI] | Satıcının kendi blogu; "gibi" ifadesiyle verilmiş, zayıf |
| Uluslararası referans: Zoho Inventory | SaaS | Standard (500 sipariş/ay, 2 kullanıcı, 2 lokasyon) | 29 (≈1.470 TL) | USD | Hariç | Aylık (yıllık faturalama) | Organizasyon | https://www.zoho.com/inventory/pricing/ | 2026-11-30 | [KAYNAKLI] | — |
| Zoho Inventory | SaaS | Professional (3.000 sipariş, 2 kullanıcı, 4 lokasyon) | 79 (≈4.005 TL) | USD | Hariç | Aylık (yıllık) | Organizasyon | https://www.zoho.com/inventory/pricing/ | 2026-11-30 | [KAYNAKLI] | — |
| Zoho Inventory | SaaS | Premium (6 lokasyon, barkod üretimi, bin) | 129 (≈6.540 TL) | USD | Hariç | Aylık (yıllık) | Organizasyon | https://www.zoho.com/inventory/pricing/ | 2026-11-30 | [KAYNAKLI] | — |
| Zoho Inventory | SaaS | Enterprise (7 kullanıcı, 10 lokasyon) | 249 (≈12.623 TL) | USD | Hariç | Aylık (yıllık) | Organizasyon | https://www.zoho.com/inventory/pricing/ | 2026-11-30 | [KAYNAKLI] | — |
| Sortly | SaaS | Advanced (2 kullanıcı, 500 kalem, QR etiket) | 49 liste / 24 ilk yıl kampanya (≈2.484 / 1.217 TL); yıllık 288 | USD | Belirtilmemiş | Aylık / Yıllık | Firma | https://www.sortly.com/pricing/ | 2026-11-30 | [KAYNAKLI] | %50 ilk yıl kampanyası (yeni müşteri) |
| Sortly | SaaS | Ultra (5 kullanıcı, 2.000 kalem, barkod, satın alma siparişi) | 149 liste / 74 kampanya (≈7.554 / 3.751 TL); yıllık 888 | USD | Belirtilmemiş | Aylık / Yıllık | Firma | https://www.sortly.com/pricing/ | 2026-11-30 | [KAYNAKLI] | Kampanya |
| Sortly | SaaS | Premium (8 kullanıcı, rol yetkileri) | 299 liste / 149 kampanya; yıllık 1.788 (≈90.644 TL/yıl) | USD | Belirtilmemiş | Aylık / Yıllık | Firma | https://www.sortly.com/pricing/ | 2026-11-30 | [KAYNAKLI] | Kampanya |
| inFlow Inventory | SaaS | Lite (2 kullanıcı, 1 lokasyon) / Core (5, 5) / Pro (10, sınırsız) / Max (20) | 99 / 299 / 499 / 699 (≈5.019 / 15.158 / 25.297 / 35.436 TL) | USD | Belirtilmemiş | Aylık (yıllık faturalama) | Firma | https://www.inflowinventory.com/software-pricing-inflow-2026 | 2026-11-30 | [KAYNAKLI] | +499 USD (≈25.297 TL) zorunlu onboarding; mobil Stockroom eklentisi 39 USD/ay'dan |

**Küme 1 çıkarımı (KDV ayrı bandlar):**
- **KDV hariç fiyat yayınlayanlar:** Logo İşbaşı 463 – Paraşüt 1.450 TL/ay/firma (BizimHesap 696–880 kampanyalı, liste 870–1.100). KDV dahil karşılığı ≈ 556 – 1.740 TL.
- **KDV dahil fiyat yayınlayanlar:** KolayBi' 900 (yıllık eşdeğer) – 1.550 TL/ay (aylık ödeme) → KDV hariç ≈ 750 – 1.292 TL.
- **KDV istisnalı (4691):** MobilRut Depo **1.950 TL/kullanıcı/ay** (ödenen = gösterilen).
- KDV durumu sayfada olmayanlar (Evobulut, Stok Pratik, uluslararası ürünler) bandlara katılmadı. Bu ürünler muhasebe-merkezli; şantiye bazlı maliyet, onaylı transfer ve zimmet çoğunda yok/doğrulanamadı (bkz. Rakip Özellik Matrisi).

---

## KÜME 2 — Ön muhasebe/ERP yazılımlarının stok modülleri (KOBİ; lisans + modül + yıllık bakım)

| Ürün/Firma | Kategori | Paket/Kapsam | Fiyat | Para birimi | KDV | Model | Birim | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Logo GO Wings | ERP modülü | Ana paket 1 kullanıcı (Stok: irsaliye, sipariş, maliyetlendirme, dinamik birim; muhasebe, duran varlık, talep yönetimi dahil) — Esnek Plan 1 | 134.500 ilk yıl / 13.500 yenileme | TL | Hariç | Yıllık abonelik | 1 kullanıcı | https://cdn.logo.com.tr/files/logocomtr//Uploads/Documents/logo-go-wings-fiyat-listesi.pdf | 2026-11-30 | [KAYNAKLI] | Liste 7 Ocak 2026'dan geçerli; tavsiye fiyat, bağlayıcı değil |
| Logo GO Wings | ERP modülü | Ana paket — Plan 2 / Plan 3 | 67.300 / 23.800 · 35.000 / 29.400 (ilk yıl / yenileme) | TL | Hariç | Yıllık abonelik | 1 kullanıcı | aynı PDF | 2026-11-30 | [KAYNAKLI] | Plan seçimi ilk yıl ↔ yenileme dengesini değiştirir |
| Logo GO Wings | ERP modülü | Kullanıcı artırımı +2 / +5 / +10 (Plan 1) | 72.000 / 165.700 / 259.700 (yenileme 7.200 / 16.600 / 26.000) | TL | Hariç | Yıllık abonelik | Ek kullanıcı paketi | aynı PDF | 2026-11-30 | [KAYNAKLI] | — |
| Logo GO Wings | ERP modülü | e-İrsaliye (1 firma), Plan 1 | 42.200 / 4.250 (eLogo özel entegratör ile ilk yıl ücretsiz) | TL | Hariç | Yıllık abonelik | Firma | aynı PDF | 2026-11-30 | [KAYNAKLI] | — |
| Logo GO Wings | ERP modülü | Barkod Etiket Tasarımı ve Basımı / ExcelTrans (Plan 1) | 32.900 / 75.000 ilk yıl | TL | Hariç | Yıllık abonelik | Firma | aynı PDF | 2026-11-30 | [KAYNAKLI] | — |
| Mikro Jump | ERP modülü | Ana paket | 52.650 ilk / 21.950 yenileme (12 ay sonra) | TL | Belirtilmemiş | İlk alım + yıllık yenileme | Firma (ek kullanıcı 20'ye kadar, fiyatı yok) | https://www.mikro.com.tr/fiyat-listesi | 2026-11-30 | [KAYNAKLI] | Sayfada "Kiralık / Lisans" sekmesi; gösterilen fiyatın hangi modele ait olduğu belirsiz |
| Mikro Jump | ERP modülü | e-İrsaliye modülü | 23.200 / 9.650 | TL | Belirtilmemiş | İlk / yıllık yenileme | Firma | https://www.mikro.com.tr/fiyat-listesi | 2026-11-30 | [KAYNAKLI] | — |
| Mikro Jump | ERP modülü | e-Fatura+e-Arşiv / Üretim / Karar Destek | 51.900/21.600 · 41.800/17.450 · 22.750/9.500 | TL | Belirtilmemiş | İlk / yıllık yenileme | Firma | https://www.mikro.com.tr/fiyat-listesi | 2026-11-30 | [KAYNAKLI] | — |
| Logo (genel) | Bakım | LEM (Logo Enterprise Membership) yıllık bakım oranı — Tiger 3 | Lisans liste fiyatının %13'ü | % | — | Yıllık | Kurulu konfigürasyon | https://cdn.logo.com.tr/files/logocomtr/Uploads/Documents/logo-tiger-3-price-list.pdf | 2026-11-30 | [KAYNAKLI] | İlk yıl LEM ücretsiz; geç yenilemede +%10 |
| Microsoft Dynamics 365 Business Central | ERP (bulut) | Essentials / Premium / Team Members | 80 / 110 / 8 (≈4.056 / 5.577 / 406 TL) | USD | Hariç | Aylık (yıllık taahhüt) | Kullanıcı | https://www.microsoft.com/tr-tr/dynamics-365/products/business-central/pricing | 2026-11-30 | [KAYNAKLI] | Partner kurulum bedeli hariç |
| Odoo | ERP (bulut) | Standart (tüm uygulamalar) | 11,90 yıllık / 14,90 aylık (≈662 / 829 TL) | EUR | KDV durumu sayfada yok | Aylık, kullanıcı başı | Kullanıcı | https://www.odoo.com/tr_TR/pricing | 2026-11-30 | [KAYNAKLI] | İlk 12 ay indirimli olabilir; sayfa düzeni belirsiz (üstü çizili 14,80/18,60). Bir arama özeti aynı sayfada 31,10 USD gösterdi — çelişki, teklif öncesi kontrol |
| Odoo | ERP (bulut) | Özel (çoklu şirket, Studio, API) | 22,90 / 27,90 (≈1.273 / 1.551 TL) | EUR | KDV durumu sayfada yok | Aylık | Kullanıcı | https://www.odoo.com/tr_TR/pricing | 2026-11-30 | [KAYNAKLI] | Partner uyarlama hariç |

---

## KÜME 3 — İnşaat sektörüne özel çözümler

| Ürün/Firma | Kategori | Paket/Kapsam | Fiyat | Para birimi | KDV | Model | Birim | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|---|---|---|---|---|
| KontrolJet / santiye.de (TR) | İnşaat özel | Tüm modüller (PDKS, Ekibim, İSG, Şantiye [stok dahil], Hakediş [onay zinciri], Kalite); 1 GB/kullanıcı | 900 / 10.800 | TL | **Dahil** | Aylık / Yıllık | Kullanıcı | https://kontroljet.com/fiyat/ | 2026-11-30 | [KAYNAKLI] | Ek depolama 300 ₺/GB/ay |
| Gölge Şef (TR) | İnşaat özel | Başlangıç/Taşeron (15 personel; depo yok) | 4.999 | TL | KDV durumu sayfada yok | Aylık | Firma | https://golgesef.com/ | 2026-11-30 | [KAYNAKLI] | — |
| Gölge Şef (TR) | İnşaat özel | Standart Şantiye (50 personel; depo + irsaliye, demirbaş zimmet, konum doğrulamalı giriş) | 8.999 | TL | KDV durumu sayfada yok (A8 teyit etti) | Aylık | Firma | https://golgesef.com/ | 2026-11-30 | [KAYNAKLI] | Kurumsal: teklif (audit log, on-premise) |
| FieldApp (TR) | İnşaat özel | Basic (1 şantiye, 1 yönetici) / Pro (5/5) / Premium (10/10) — stok/depo, satın alma talebi, fiş-irsaliye OCR, hakediş-metraj, offline | 149,99 / 599,99 / 899,99 | TL | KDV durumu sayfada yok (A8 teyit etti) | Aylık | Şantiye + yönetici kullanıcı | https://fieldapp.com.tr/ | 2026-11-30 | [KAYNAKLI] | Sınırsız saha ekibi; 30 gün deneme |
| ŞantiyePro (TR) | İnşaat özel (mobil uygulama) | Haftalık / Aylık / Yıllık (reklamsız; depo-envanter, gelen malzeme–irsaliye karşılaştırma, hakediş, offline) | 229 / 899 / 1.839,99 | TL | Belirtilmemiş | Haftalık / Aylık / Yıllık | Hesap | https://santiyepro.app/ | 2026-11-30 | [KAYNAKLI] | Sayfa fiyatları "yaklaşık", kesin fiyat mağaza ödeme ekranında; ücretsiz reklamlı sürüm var |
| Fieldwire (Hilti) | İnşaat özel (uluslararası) | Pro / Business / Business Plus | 39 / 64 / 89 (≈1.977 / 3.245 / 4.512 TL) | USD | Belirtilmemiş | Aylık (yıllık faturalama) | Kullanıcı | https://www.fieldwire.com/pricing/ | 2026-11-30 | [KAYNAKLI] | Basic ücretsiz (5 kullanıcı, 3 proje); malzeme/stok modülü belirtilmemiş |
| Procore | İnşaat özel (uluslararası) | Ürün bazlı, yıllık inşaat hacmine (ACV) göre; sınırsız kullanıcı | Yayınlanmıyor | — | — | Yıllık peşin | Firma | https://www.procore.com/pricing | 2026-11-30 | — | "İletişime geçin" listesinde |
| Buildertrend | İnşaat özel (uluslararası) | Özel teklif; sınırsız kullanıcı/proje; yıllık peşin %10 indirim | Yayınlanmıyor | — | — | — | Firma | https://buildertrend.com/pricing/ | 2026-11-30 | — | "İletişime geçin" listesinde |
| Uyumsoft İnşaat ERP (TR) | İnşaat özel ERP | Hakediş, proje maliyet, satın alma | Yayınlanmıyor | — | — | — | — | https://uyumsoft.com/insaat-erp | 2026-11-30 | — | "İletişime geçin" listesinde |

---

## KÜME 4 — WMS / kurumsal ERP (üst sınır referansı — bu firma için büyük olasılıkla aşırı)

| Ürün/Firma | Kategori | Paket/Kapsam | Fiyat | Para birimi | KDV | Model | Birim | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Logo Tiger 3 | ERP | Ana paket (1 kullanıcı) | 350.100 | TL | Hariç | Tek sefer lisans + yıllık LEM (%13) | 1 kullanıcı | https://cdn.logo.com.tr/files/logocomtr/Uploads/Documents/logo-tiger-3-price-list.pdf | 2026-11-30 | [KAYNAKLI] | 7 Ocak 2026'dan geçerli; ilk yıl LEM ücretsiz |
| Logo Tiger 3 | ERP | Kullanıcı artırımı +5 / +10 (LEM'li) | 504.700 / 908.200 | TL | Hariç | Tek sefer | Kullanıcı paketi | aynı PDF | 2026-11-30 | [KAYNAKLI] | LEM'siz 555.100 / 999.000 |
| Logo Tiger 3 | ERP | e-İrsaliye (1 firma) | 45.100 (LEM'li) | TL | Hariç | Tek sefer | Firma | aynı PDF | 2026-11-30 | [KAYNAKLI] | eLogo özel entegratör ile ücretsiz |
| Logo Tiger 3 | ERP | Barkod etiket tasarım-basım / ExcelTrans | 35.100 / 123.700 | TL | Hariç | Tek sefer | Firma | aynı PDF | 2026-11-30 | [KAYNAKLI] | — |
| Logo WMS | WMS | Logo WMS (1 kullanıcı) / +5 kullanıcı | 218.000 / 125.400 | TL | Hariç | Tek sefer + yıllık LEM | Kullanıcı | https://cdn.logo.com.tr/files/logocomtr/Uploads/Documents/logo-warehouse-management-solutions-price-list.pdf | 2026-11-30 | [KAYNAKLI] | **Eski değil ama 2025 listesi** (7 Ocak 2025'ten geçerli); 2026 enflasyonu yansımamış |
| Logo WMS Platform | WMS | 1 kullanıcı / +10 kullanıcı | 575.800 / 787.100 | TL | Hariç | Tek sefer + yıllık LEM | Kullanıcı | aynı PDF | 2026-11-30 | [KAYNAKLI] | 2025 listesi |
| Logo WMS | Hizmet | Eğitim hizmeti (WMS / WMS Platform) | 32.500 / 39.100 | TL | Hariç | Adam-gün | Gün | aynı PDF | 2026-11-30 | [KAYNAKLI] | Kurumsal partner adam-gün referansı (2025) |
| SAP Business One | ERP | Professional User (on-premise) / bulut | ~2.700 tek sefer (≈150.136 TL) / ~91 kullanıcı/ay (≈5.060 TL) | EUR | Belirtilmemiş | Tek sefer / Aylık | Kullanıcı | https://nordflux.de/tr/bilgi/sap-business-one-maliyetleri-lisansin-disinda-otomasyon-ne-kadar-tutar | 2026-11-30 | [KAYNAKLI] | İkincil kaynak (Alman partner listeleri, Ağu 2026); SAP fiyat yayınlamıyor; bakım %20–21,5 |
| Netsis (Logo), Nebim, Sentez, Univera, DİA | ERP | — | Yayınlanmıyor / bulunamadı | — | — | — | — | (dia.com.tr/fiyatlar 404) | 2026-11-30 | — | "İletişime geçin / doğrulanamadı" listesinde |

---

## KÜME 5 — Firmaya özel yazılım geliştirme (PROJE BEDELİ / ADAM-GÜN — lisans tablolarıyla karıştırılmaz)

### 5a. Adam-gün / saat ücretleri

| Kaynak | Kategori | Kapsam | Fiyat | Para birimi | KDV | Model | Birim | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Vayes (ajans, yayınlı 2026 tarifesi) | Özel geliştirme | Genel geliştirme | 8.000–12.000 | TL | Hariç | Adam-gün | Gün | https://www.vayes.com.tr/en-iyi-web-tasarim-ajanslari | 2026-11-30 | [KAYNAKLI] | Son güncelleme 10.09.2026 |
| Mostidea (ajans rehberi) | Özel geliştirme | Backend/frontend/mobil/PM tabloları (ima edilen sabit oran) | 15.000 | TL | Belirtilmemiş | Adam-gün | Gün | https://www.mostidea.com.tr/ozel-yazilim-gelistirme-maliyetleri-2026-rehberi-adam-gun-ornekli-analiz | 2026-11-30 | [KAYNAKLI-türetim] | Aralık 2025 yayını; oran tablolardan türetildi (TL ÷ A/G) |
| Ininia (ajans) | Özel geliştirme | Teklif hesap oranı | 18.000 | TL | Belirtilmemiş | Adam-gün | Gün | https://ininia.com/blog/ozel-yazilim-gelistirme-fiyat-teklifleri-nasil-alinir-2026 | 2026-11-30 | [KAYNAKLI] | 27.01.2026 |
| Pratik Hesaplama | Özel geliştirme | Junior / Senior / Mimar / PM / QA günlük | 2.000–3.500 / 4.000–7.500 / 6.000–12.000 / 5.000–9.000 / 2.500–5.000 | TL | Belirtilmemiş | Günlük | Gün | https://pratikhesaplama.com/yazilim-is-maliyet-hesaplama | 2026-11-30 | [KAYNAKLI] | **ESKİ** — sayfa "2024 büyük şehir ortalaması" diyor (yayın 29.01.2025); maliyet tabanı gibi davranıyor, ajans satış fiyatı değil |
| Lemon.io (TR geliştirici medyanı, 2026) | Özel geliştirme (freelance) | Mid / Senior | 28 / 42 USD/saat → 8 saatlik gün ≈ 11.356 / 17.034 TL | USD | — | Saat | Saat | https://lemon.io/rate-calculator/turkey/ | 2026-11-30 | [KAYNAKLI-ÖZET] | Kendi ağındaki sözleşmeler; sayfa açılmadı, arama özeti |
| Upwork (TR, JSON geliştiriciler kategori sayfası) | Özel geliştirme (freelance) | Tipik aralık | 25–50 USD/saat → ≈10.139–20.278 TL/gün | USD | — | Saat | Saat | https://www.upwork.com/hire/json-developers/tr/ | 2026-11-30 | [KAYNAKLI-ÖZET] | Niş kategori; Upwork genel sayfası 403 |
| Logo WMS eğitim (kurumsal partner) | Hizmet referansı | Eğitim | 32.500–39.100 | TL | Hariç | Adam-gün | Gün | Logo WMS PDF (Küme 4) | 2026-11-30 | [KAYNAKLI] | Kurumsal ERP partnerlerinin üst bandı (2025) |

### 5b. Maaş verisinden adam-gün maliyet türetimi

| Kaynak | Rol / Kıdem | Net aylık | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|
| Hemenhesap | Yazılım geliştirici Mid (3–5 yıl) / Senior (6–10 yıl) | 75.000 / 130.000 TL | https://www.hemenhesap.com/hesap/maas/yazilim-gelistirici | 2026-11-30 | [KAYNAKLI-ÖZET] | Arama özeti |
| Kariyer.net | Back-End Geliştirici ortalama (2026) | 76.150 TL | https://www.kariyer.net/pozisyonlar/back+end+gelistirici/maas | 2026-11-30 | [KAYNAKLI-ÖZET] | Sayfa 403; kıdemli ortalaması (70.825) genel ortalamadan düşük — veri seti zayıf |
| Eleman.net | Yazılımcı ortalama (2026) min–ort–maks | 42.600 – 68.900 – 119.300 TL | https://www.eleman.net/meslek/yazilimci/maas | 2026-11-30 | [KAYNAKLI-ÖZET] | İlan/özgeçmiş verisi |
| Önceki Yazılımcı Maaş Anketi 2025 (9.056 katılımcı) | Full Stack Middle / Senior | 73.500 / 122.500 TL | https://www.tamindir.com/haber/yazilimci-maaslari-2025_94742/ | 2026-11-30 | [KAYNAKLI-ÖZET] | 2025 anketi (2026 anketi bulunamadı) |

**Türetim [TAHMİN]:** Mid net ~75.000 TL → işveren maliyeti ≈ net × 1,65–1,75 ≈ 124.000–131.000 TL/ay (brüte çevirme + SGK işveren payı varsayımı; kesin bordro hesabı yapılmadı). Faturalanabilir ~18 gün/ay → **≈ 6.900–7.300 TL/gün iç maliyet**. Senior net ~130.000 TL → ≈ 215.000–230.000 TL/ay → **≈ 12.000–12.800 TL/gün iç maliyet**. Ajans genel gider + kâr çarpanı 1,4–2,0 eklenince satış fiyatı ≈ **9.700–25.600 TL/gün** — yayınlı ajans oranlarıyla (8.000–18.000) uyumlu.

**Küme 5 adam-gün bulgusu:** Kaynaklı Türkiye ajans/freelance satış oranları **8.000–18.000 TL/adam-gün** (merkez ≈ 12.000–15.000); kurumsal ERP partner eğitim günü 32.500–39.100 TL üst referans; 2024 bazlı eski kaynak 2.000–7.500 TL (maliyet tabanı, eski).

### 5c. Proje bedeli aralıkları (ilan edilen)

| Kaynak | Kategori | Kapsam | Fiyat | Para birimi | KDV | Model | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|---|---|---|---|
| Vayes | Özel geliştirme | Özel web yazılım projesi / CRM-B2B portal sınıfı | 150.000–750.000 / 250.000–750.000 | TL | Hariç | Tek sefer | https://www.vayes.com.tr/en-iyi-web-tasarim-ajanslari | 2026-11-30 | [KAYNAKLI] | Güncelleme 14.10.2026 |
| Ininia | Özel geliştirme | Kurumsal web uygulaması / Mobil uygulama / Özel platform | 1.100.000–2.400.000 / 850.000–1.700.000 / 1.300.000+ | TL | Belirtilmemiş | Tek sefer | https://ininia.com/blog/ozel-yazilim-gelistirme-fiyat-teklifleri-nasil-alinir-2026 | 2026-11-30 | [KAYNAKLI] | 18.000 TL/AG bazlı |
| Mostidea | Özel geliştirme | ERP sınıfı 50–100 AG / Web 20–40 AG / Mobil 25–50 AG | 17.000–35.000 USD (≈0,86–1,77 M TL) / 6.500–10.000 USD / 7.000–16.000 USD | USD | Belirtilmemiş | Tek sefer | https://www.mostidea.com.tr/ozel-yazilim-gelistirme-maliyetleri-2026-rehberi-adam-gun-ornekli-analiz | 2026-11-30 | [KAYNAKLI] | Aralık 2025; örnek web backend projesi 60 AG = 900.000 TL |
| Karekod (blog, Mayıs 2026) | Özel geliştirme | Özel yazılım web projesi / SaaS platform / Özel panel (90+ gün) | 102.000–2.002.000+ / 252.000–5.002.000+ / 752.000+ | TL | Belirtilmemiş | Tek sefer | https://www.karekod.org/blog/web-site-fiyati/ | 2026-11-30 | [KAYNAKLI] | 27.05.2026 |
| Armut (talep verisi) | Özel geliştirme (freelance) | "Yazılım geliştirme" ortalama talep aralığı | 4.500–200.000 | TL | Belirtilmemiş | Tek sefer | https://armut.com/fiyatlari/yazilim-gelistirme_26 | 2026-11-30 | [KAYNAKLI-ÖZET] | Sayfa 403; düşük bütçeli müşteri talepleri, alt sınır gerçekçi değil |
| Techsy (hesaplayıcı) | Özel geliştirme | İç araç (internal tool) temel / standart | 50–90 K USD / 90–180 K USD | USD | — | Tek sefer | https://techsy.io/tr/kaynaklar/araclar/ozel-yazilim-maliyet-hesaplayici | 2026-11-30 | [KAYNAKLI] | ~120 USD/saat global karma oran — Türkiye piyasasını yansıtmıyor, yalnız üst referans |
| KİK/EKAP ihale sonuçları | Özel geliştirme | Stok/depo yazılımı kamu ihalesi | — | — | — | — | (arama sonuçsuz) | 2026-11-30 | doğrulanamadı | EKAP aramada stok/depo yazılımı sözleşme bedeli bulunamadı |

---

## KÜME 6 — Ek hizmet kalemleri

| Kalem / Firma | Kategori | Kapsam | Fiyat | Para birimi | KDV | Model | Birim | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Bakım-destek oranı (Pratik Hesaplama) | Hizmet | Temel / Standart / Premium / 7-24 | %15–20 / %20–25 / %25–35 / %35–50 | % ilk geliştirme bedeli | — | Yıllık | Proje | https://pratikhesaplama.com/yazilim-is-maliyet-hesaplama | 2026-11-30 | [KAYNAKLI] | Türkiye kaynağı. **Eskilik:** aynı sayfa 2024 verisine dayanıyor (yayın 29.01.2025); oran olarak kullanılabilir, eskiliği belirtilmeli. Tek TR yüzde kaynağı; Techsy (global) ve ajans aylık sabit bakımı (Vayes 120–480 bin TL/yıl) ile üçgenlenmeli |
| Bakım-destek oranı (Techsy) | Hizmet | Özel yazılım yıllık bakım | %15–25 | % ilk geliştirme | — | Yıllık | Proje | https://techsy.io/tr/kaynaklar/araclar/ozel-yazilim-maliyet-hesaplayici | 2026-11-30 | [KAYNAKLI] | Türkçe sayfa, global odaklı |
| Bakım oranı — paket yazılım (Logo LEM) | Hizmet referansı | Lisans bedelinin yıllık %'si | %13 | % lisans | — | Yıllık | Lisans | Logo Tiger 3 / WMS PDF | 2026-11-30 | [KAYNAKLI] | Paket ürün bakımı; özel yazılıma birebir uygulanmaz |
| Bakım oranı — SAP B1 | Hizmet referansı | On-premise yıllık bakım | %20–21,5 | % lisans/sözleşme | — | Yıllık | Lisans | https://nordflux.de/tr/bilgi/sap-business-one-maliyetleri-lisansin-disinda-otomasyon-ne-kadar-tutar | 2026-11-30 | [KAYNAKLI] | İkincil |
| Bakım (aylık sabit) — Vayes | Hizmet | Bakım ve destek | 10.000–40.000/ay (120.000–480.000/yıl) | TL | Hariç | Aylık | Proje | https://www.vayes.com.tr/en-iyi-web-tasarim-ajanslari | 2026-11-30 | [KAYNAKLI] | — |
| Teknik bakım (aylık) — Karekod | Hizmet | Teknik bakım | 2.000–25.000/ay | TL | Belirtilmemiş | Aylık | Proje | https://www.karekod.org/blog/web-site-fiyati/ | 2026-11-30 | [KAYNAKLI] | Web sitesi ağırlıklı |
| Natro XCloud Medium (TR) | Barındırma | 2 vCPU / 4 GB / 60 GB SSD | 484,46 | TL | Belirtilmemiş | Aylık | Sunucu | https://www.karekod.org/blog/vds-fiyatlari/ | 2026-11-30 | [KAYNAKLI] | İkincil derleme (25.09.2026); Natro sayfası doğrudan açılmadı (404) |
| Natro XCloud Pro (TR) | Barındırma | 4 vCPU / 8 GB / 200 GB SSD | 1.454,34 | TL | Belirtilmemiş | Aylık | Sunucu | https://www.karekod.org/blog/vds-fiyatlari/ | 2026-11-30 | [KAYNAKLI] | İkincil |
| Lunhost (TR) | Barındırma | 2 Core / 4 GB / 40 GB NVMe · 4 Core / 8 GB / 60 GB | 144,90 · 249,90 | TL | Belirtilmemiş | Aylık | Sunucu | https://www.karekod.org/blog/vds-fiyatlari/ | 2026-11-30 | [KAYNAKLI] | Düşük maliyetli sağlayıcı; SLA belirsiz |
| AWS / Azure / Google Cloud — Türkiye lokasyonu | Barındırma notu | — | — | — | — | — | — | https://aws.amazon.com/de/about-aws/whats-new/2026/05/aws-local-zones-istanbul-turkiye/ ; https://cloud.google.com/blog/products/infrastructure/new-google-cloud-region-coming-to-turkiye/ | 2026-11-30 | [KAYNAKLI-ÖZET] | **Düzeltme:** "TR bölgesi yok" notu kısmen eskidi — AWS İstanbul **Local Zone** 20.05.2026'da GA (tam bölge değil, Frankfurt'a bağlı). Google Cloud Türkiye bölgesi (Turkcell ile) 2028–29 hedefli. Azure TR duyurusu bulunamadı |
| .com.tr alan adı — METUnic | Alan adı | Kayıt / yenileme | 109 / 299 | TL | Hariç | Yıllık | Alan adı | https://www.karekod.org/blog/domain-fiyatlari/ | 2026-11-30 | [KAYNAKLI] | Derleme 02.11.2026 |
| .com.tr — Natro / Turhost | Alan adı | İlk yıl kampanya / yenileme | 1,49 / 19,99 USD (Natro); 1,49 / 14,99 USD (Turhost) → yenileme ≈ 1.013 / 760 TL | USD | Belirtilmemiş | Yıllık | Alan adı | https://www.karekod.org/blog/domain-fiyatlari/ | 2026-11-30 | [KAYNAKLI] | İlk yıl kampanyalı |
| .com — METUnic | Alan adı | Kayıt / yenileme | 589,76 / 782,22 | TL | Hariç | Yıllık | Alan adı | https://www.karekod.org/blog/domain-fiyatlari/ | 2026-11-30 | [KAYNAKLI] | — |
| SSL | Sertifika | DV SSL (Let's Encrypt ücretsiz) | — | — | — | — | — | — | 2026-11-30 | doğrulanamadı | Ücretli SSL fiyatı kaynakla bulunamadı; DV için ücretsiz sertifika yaygın [SEKTÖR-GENEL] |
| Google Play Console | Mağaza | Geliştirici hesabı | 25 (≈1.267 TL) | USD | — | Tek sefer | Hesap | https://support.google.com/googleplay/android-developer/answer/6112435?hl=en | 2026-11-30 | [KAYNAKLI] | — |
| Apple Developer Program | Mağaza | Geliştirici hesabı | 99 (≈5.019 TL) | USD | — | Yıllık | Hesap | https://developer.apple.com/support/enrollment/ | 2026-11-30 | [KAYNAKLI] | Yerel para birimiyle tahsil edilebilir |
| Kurulum / veri aktarımı / eğitim (özel yazılım) | Hizmet | — | Ayrı fiyat bulunamadı | — | — | — | — | — | 2026-11-30 | [TAHMİN] | Adam-gün oranıyla (5a) çarpılarak hesaplanmalı; Logo partner eğitim günü 32.500–39.100 TL üst referans; inFlow onboarding 499 USD SaaS referansı |

**Bakım oranı bulgusu:** Türkiye kaynaklı **%15–20 (temel) – %20–25 (standart)** yıllık, ilk geliştirme bedeli üzerinden; paket yazılımda Logo LEM %13; SAP %20–21,5. Ajanslar oran yerine **aylık sabit (10.000–40.000 TL)** de yayınlıyor.

**Ek kaynak araması (A8-15, 3 arama hakkının 2'si kullanıldı):** Yüzde oranı veren ikinci bir bağımsız Türkiye kaynağı **bulunamadı**. Bulunanlar yalnızca yapısal: TÜBİTAK BİLGEM Yazılım Bakım Rehberi bakımın kapsamını tanımlıyor ama oran vermiyor (https://bilgem.tubitak.gov.tr/wp-content/uploads/sites/8/TUBITAK-BILGEM_YTE-YazilimBakimRehberi.pdf). İTO RPA hizmet alımı teknik şartnamesi ise canlıya geçişten sonra 1 yıl ücretsiz garanti bakım, sonraki 2 yıl için ayrı fiyat istiyor (https://ito.org.tr/documents/Duyurular/2025_dokumanlar/stanbul-tcaret-odasi-yapay-zeka-destekl-robotk-surec-otomasyonu-rpa-hzmet-alimi-teknk-sartnames.pdf; içeriği arama özetinden görüldü). Bu, "ilk yıl garanti, sonra ücretli bakım" modeline kamu tarafından bir örnek. Sonuç: %15–20 oranı **tek TR kaynağına (2024 verisi) ve global Techsy'ye** dayanıyor; ajans aylık sabit bedelleriyle çapraz kontrol edilmeli.

---

## KÜME 7 — Barkod/QR donanım (Türkiye e-ticaret; tüm fiyatlar perakende ilan fiyatı, aksi yazmadıkça KDV dahil varsayılır ancak sayfa teyidi yok)

| Ürün | Kategori | Model/Kapsam | Fiyat | Para birimi | KDV | Model | Birim | Kaynak URL | Erişim | Doğrulama | Not |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Zebra TC21 | Donanım – el terminali | Android 10→14, 1D/2D, 3/32 GB, IP67 | 19.636,50 (en ucuz) | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/el-terminali.html | 2026-11-30 | [KAYNAKLI] | Adaptör/kablo ayrı satılıyor (MediaMarkt sayfası); MediaMarkt fiyat göstermedi |
| Honeywell EDA52 | Donanım – el terminali | 4/64 GB, 2D | 20.948,61 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/el-terminali.html | 2026-11-30 | [KAYNAKLI] | 6/128 GB 26.003,75 |
| Honeywell EDA51 | Donanım – el terminali | 4/64 GB, 2D | 22.500 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/el-terminali.html | 2026-11-30 | [KAYNAKLI] | — |
| Newland Speedata SD35 Leo | Donanım – el terminali | 4G, Wi-Fi, NFC, GPS, Android | 15.511,18 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/newland.html | 2026-11-30 | [KAYNAKLI] | En düşük fiyatlı Android terminal |
| Newland MT9300 | Donanım – el terminali | 5,5" Android, GPS, NFC | 32.928 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/newland.html | 2026-11-30 | [KAYNAKLI] | — |
| Newland MT90 | Donanım – el terminali | Android 13, 1D/2D | 21.313–21.511 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.mediamarkt.com.tr/tr/product/_newland-mt90-w4-cm30-do-barkod-okuyucu-siyah-171409689.html | 2026-11-30 | [KAYNAKLI-ÖZET] | Sayfa açıldı ama fiyat göstermedi; rakam arama özetinden (MediaMarkt/Teknosa) |
| Point Mobile PM45 / PM84 | Donanım – el terminali | Android, Wi-Fi+BT | 10.597,87 / 20.051,08 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/el-terminali.html | 2026-11-30 | [KAYNAKLI] | — |
| Datalogic Memor 11 | Donanım – el terminali | Android, karekod | 21.921,03 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/el-terminali.html | 2026-11-30 | [KAYNAKLI] | — |
| Urovo (DT40, CT58S) | Donanım – el terminali | — | — | — | — | — | — | https://www.akakce.com/el-terminali.html | 2026-11-30 | doğrulanamadı | TL fiyatlı Android Urovo ilanı bulunamadı |
| Zebra ZD220T | Donanım – etiket yazıcı | Termal transfer, USB, 203 dpi | 9.131 | TL | **Dahil** | Tek sefer | Adet | https://www.mediamarkt.com.tr/tr/product/_zebra-zd220t-thermal-thermal-transfer-usb-203-dpi-t0eg00ez-zd22042-barkod-yazici-171252332.html | 2026-11-30 | [KAYNAKLI] | Pazaryeri satıcısı (Teknoraks); teslimat 3–7 Ara 2026 |
| TSC TE200 / TE210 | Donanım – etiket yazıcı | Masaüstü TT | 8.208,28 / 9.673,38 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/tsc.html | 2026-11-30 | [KAYNAKLI] | — |
| TSC Alpha-3R | Donanım – mobil etiket yazıcı | Taşınabilir (şantiye/araç) | 12.959,52 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/tsc.html | 2026-11-30 | [KAYNAKLI] | Sahada etiket basımı için |
| Godex G500 / GE300 | Donanım – etiket yazıcı | Masaüstü TT | 9.365,01 / 8.749,17 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.akakce.com/godex.html | 2026-11-30 | [KAYNAKLI] | — |
| Eko termal etiket | Sarf | 25x50 mm, 500 adet/rulo | 86,20 | TL | Belirtilmemiş | Tek sefer | Rulo | https://www.akakce.com/barkod-etiketi.html | 2026-11-30 | [KAYNAKLI] | ≈0,17 TL/etiket |
| Eko termal etiket | Sarf | 100x55 mm, 500 adet | 297,28 | TL | Belirtilmemiş | Tek sefer | Rulo | https://www.akakce.com/barkod-etiketi.html | 2026-11-30 | [KAYNAKLI] | ≈0,59 TL/etiket (raf/palet etiketi boyu) |
| Eko termal etiket (Zebra) | Sarf | 50x100 mm, 15 rulo / 7.500 adet | 1.825 | TL | Belirtilmemiş | Tek sefer | Koli | https://www.akakce.com/barkod-etiketi.html | 2026-11-30 | [KAYNAKLI] | ≈0,24 TL/etiket. Ribbon fiyatı bulunamadı. Açık alan/şantiye için polyester/dayanıklı etiket fiyatı araştırılmadı |
| Samsung Galaxy A17 4/128 GB | Donanım – Android telefon alternatifi | Kamera ile barkod/QR okuma | ~12.800–14.000 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.epey.com/akilli-telefonlar/samsung-galaxy-a17.html | 2026-11-30 | [KAYNAKLI-ÖZET] | Sayfa 403; arama özeti. 5G 6/128: ~14.450–14.750 TL. Dayanıklılık (IP/düşme) el terminalinden düşük |
| USB barkod okuyucu | Donanım | Masaüstü okuyucu | 300–500 | TL | Belirtilmemiş | Tek sefer | Adet | https://www.evobulut.com/stok-takip-programi | 2026-11-30 | [KAYNAKLI] | Satıcı sayfasındaki genel ifade |

---

## Ekler

### Kullanılan kur
- TCMB 27.11.2026 döviz satış: **USD 50,6955 TL · EUR 55,6058 TL** — https://www.tcmb.gov.tr/kurlar/202611/27112026.xml (erişim 2026-11-30). Çapraz kontrol: TCMB 11.11.2026 USD satış 50,2282 / EUR 55,9810 (foreks.com haber başlığı).

### "Fiyat için iletişime geçin" listesi (fiyat yayınlanmıyor)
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

### Doğrulanamayanlar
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

### [KAYNAKLI] oranı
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

### Kaynak listesi (tekil URL + erişim tarihi)

Tüm URL'lere **2026-11-30** tarihinde erişildi. Sayfası açılamayan kaynakların rakamları tablolarda `[KAYNAKLI-ÖZET]` veya "doğrulanamadı" olarak işaretli.

| # | URL | Erişim |
|---|---|---|
| 1 | https://www.tcmb.gov.tr/kurlar/202611/27112026.xml | 2026-11-30 |
| 2 | https://www.parasut.com/on-muhasebe-fiyatlari | 2026-11-30 |
| 3 | https://www.parasut.com/lp-ticari-isletme-programi | 2026-11-30 |
| 4 | https://www.bizimhesap.com/fiyatlar | 2026-11-30 |
| 5 | https://www.isbasi.com/fiyatlar | 2026-11-30 |
| 6 | https://www.kolaybi.com/fiyatlar | 2026-11-30 |
| 7 | https://www.mobilrut.com/fiyatlar/ | 2026-11-30 |
| 8 | https://www.evobulut.com/stok-takip-programi | 2026-11-30 |
| 9 | https://stokpratik.com.tr/blog/magazacilik-yazilimi/stok-takip-programi-fiyatlari-2026-hazir-paket-mi-oezel-program-mi/ | 2026-11-30 |
| 10 | https://www.zoho.com/inventory/pricing/ | 2026-11-30 |
| 11 | https://www.sortly.com/pricing/ | 2026-11-30 |
| 12 | https://www.inflowinventory.com/software-pricing-inflow-2026 | 2026-11-30 |
| 13 | https://cdn.logo.com.tr/files/logocomtr//Uploads/Documents/logo-go-wings-fiyat-listesi.pdf | 2026-11-30 |
| 14 | https://www.mikro.com.tr/fiyat-listesi | 2026-11-30 |
| 15 | https://cdn.logo.com.tr/files/logocomtr/Uploads/Documents/logo-tiger-3-price-list.pdf | 2026-11-30 |
| 16 | https://www.microsoft.com/tr-tr/dynamics-365/products/business-central/pricing | 2026-11-30 |
| 17 | https://www.odoo.com/tr_TR/pricing | 2026-11-30 |
| 18 | https://kontroljet.com/fiyat/ | 2026-11-30 |
| 19 | https://golgesef.com/ | 2026-11-30 |
| 20 | https://fieldapp.com.tr/ | 2026-11-30 |
| 21 | https://santiyepro.app/ | 2026-11-30 |
| 22 | https://www.fieldwire.com/pricing/ | 2026-11-30 |
| 23 | https://www.procore.com/pricing | 2026-11-30 |
| 24 | https://buildertrend.com/pricing/ | 2026-11-30 |
| 25 | https://uyumsoft.com/insaat-erp | 2026-11-30 |
| 26 | https://cdn.logo.com.tr/files/logocomtr/Uploads/Documents/logo-warehouse-management-solutions-price-list.pdf | 2026-11-30 |
| 27 | https://nordflux.de/tr/bilgi/sap-business-one-maliyetleri-lisansin-disinda-otomasyon-ne-kadar-tutar | 2026-11-30 |
| 28 | https://www.vayes.com.tr/en-iyi-web-tasarim-ajanslari | 2026-11-30 |
| 29 | https://www.mostidea.com.tr/ozel-yazilim-gelistirme-maliyetleri-2026-rehberi-adam-gun-ornekli-analiz | 2026-11-30 |
| 30 | https://ininia.com/blog/ozel-yazilim-gelistirme-fiyat-teklifleri-nasil-alinir-2026 | 2026-11-30 |
| 31 | https://pratikhesaplama.com/yazilim-is-maliyet-hesaplama | 2026-11-30 |
| 32 | https://lemon.io/rate-calculator/turkey/ | 2026-11-30 |
| 33 | https://www.upwork.com/hire/json-developers/tr/ | 2026-11-30 |
| 34 | https://www.hemenhesap.com/hesap/maas/yazilim-gelistirici | 2026-11-30 |
| 35 | https://www.kariyer.net/pozisyonlar/back+end+gelistirici/maas | 2026-11-30 |
| 36 | https://www.eleman.net/meslek/yazilimci/maas | 2026-11-30 |
| 37 | https://www.tamindir.com/haber/yazilimci-maaslari-2025_94742/ | 2026-11-30 |
| 38 | https://www.karekod.org/blog/web-site-fiyati/ | 2026-11-30 |
| 39 | https://armut.com/fiyatlari/yazilim-gelistirme_26 | 2026-11-30 |
| 40 | https://techsy.io/tr/kaynaklar/araclar/ozel-yazilim-maliyet-hesaplayici | 2026-11-30 |
| 41 | https://www.karekod.org/blog/vds-fiyatlari/ | 2026-11-30 |
| 42 | https://aws.amazon.com/de/about-aws/whats-new/2026/05/aws-local-zones-istanbul-turkiye/ | 2026-11-30 |
| 43 | https://cloud.google.com/blog/products/infrastructure/new-google-cloud-region-coming-to-turkiye/ | 2026-11-30 |
| 44 | https://www.karekod.org/blog/domain-fiyatlari/ | 2026-11-30 |
| 45 | https://support.google.com/googleplay/android-developer/answer/6112435?hl=en | 2026-11-30 |
| 46 | https://developer.apple.com/support/enrollment/ | 2026-11-30 |
| 47 | https://bilgem.tubitak.gov.tr/wp-content/uploads/sites/8/TUBITAK-BILGEM_YTE-YazilimBakimRehberi.pdf | 2026-11-30 |
| 48 | https://ito.org.tr/documents/Duyurular/2025_dokumanlar/stanbul-tcaret-odasi-yapay-zeka-destekl-robotk-surec-otomasyonu-rpa-hzmet-alimi-teknk-sartnames.pdf | 2026-11-30 |
| 49 | https://www.akakce.com/el-terminali.html | 2026-11-30 |
| 50 | https://www.akakce.com/newland.html | 2026-11-30 |
| 51 | https://www.mediamarkt.com.tr/tr/product/_newland-mt90-w4-cm30-do-barkod-okuyucu-siyah-171409689.html | 2026-11-30 |
| 52 | https://www.mediamarkt.com.tr/tr/product/_zebra-zd220t-thermal-thermal-transfer-usb-203-dpi-t0eg00ez-zd22042-barkod-yazici-171252332.html | 2026-11-30 |
| 53 | https://www.akakce.com/tsc.html | 2026-11-30 |
| 54 | https://www.akakce.com/godex.html | 2026-11-30 |
| 55 | https://www.akakce.com/barkod-etiketi.html | 2026-11-30 |
| 56 | https://www.epey.com/akilli-telefonlar/samsung-galaxy-a17.html | 2026-11-30 |


---

# A6 — Rakip Özellik Matrisi

**Erişim tarihi:** 2026-11-30 · **Revizyon:** A8-21 (◐ eklendi) · **Sütunlar:** Görev kartındaki modül başlıkları (A4 modül kataloğu + inşaat için "Proje/şantiye maliyet"). Bu dosya yazılırken A4 kataloğu henüz klasörde yoktu; başlıklar A4 kartındaki modül listesinden alındı.
**Hücre kuralı:** ✔ = ürünün kendi fiyat/ürün sayfasında açıkça var · ◐ = kısmi (özelliğin bir kısmı var; ör. mobil uygulama var ama barkod okuma yok, ya da "proje" etiketi var ama maliyet derinliği bilinmiyor) · ✖ = sayfada açıkça yok veya bu pakete dahil değil denmiş · ? = sayfadan doğrulanamadı (yok demek değildir). Tüm hücreler **[KAYNAKLI]** (kaynak = aşağıdaki URL, 2026-11-30); `?` hücreleri satıcı demosunda veya dokümantasyonunda doğrulanmalı.
**Not:** `?` oranı yüksek; bu bir eksiklik değil, fiyat sayfalarının özellik detayını vermemesinden kaynaklanıyor. Özellikle ERP ürünlerinde (Logo, Mikro) transfer/iade/sayım standart olması muhtemel ama sayfa kanıtı olmadan ✔ yazılmadı.

## Matris

| Ürün (paket) | Malzeme kartları | Giriş/mal kabul | Çıkış/sarf | Transfer | İade | Sayım | Raporlama/dashboard | Kullanıcı-rol-onay | Mobil/barkod-QR | Belge fotoğrafı/OCR | Satın alma talebi | Demirbaş/zimmet | Muhasebe/e-irsaliye entegrasyonu | Excel import | Offline | Bildirimler | Audit log | Proje/şantiye maliyet |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **TÜRKİYE SaaS** | | | | | | | | | | | | | | | | | | |
| Paraşüt (e-Fatura + Ön Muhasebe) | ✔ | ✔ | ✔ | ? | ? | ? | ✔ | ? | ✔ | ? | ? | ? | ✔ | ? | ? | ✔ | ? | ? |
| BizimHesap (Temel Ticaret) | ✔ | ✔ | ✔ | ✔ | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ◐ |
| Logo İşbaşı (e-Dönüşüm + Ön Muhasebe) | ✔ | ✔ | ✔ | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? |
| KolayBi' (Ofis Standart) | ✔ | ✔ | ✔ | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ✔ | ? | ? |
| MobilRut (Depo Programı) | ✔ | ✔ | ✔ | ✔ | ? | ✔ | ✔ | ? | ✔ | ? | ? | ✔ | ✔ | ? | ? | ? | ? | ? |
| Evobulut (stok modülü) | ✔ | ✔ | ✔ | ✔ | ? | ✔ | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ? | ✔ | ✔ | ? |
| **ERP (KOBİ / kurumsal)** | | | | | | | | | | | | | | | | | | |
| Logo GO Wings (ana paket + opsiyonlar) | ✔ | ✔ | ✔ | ? | ? | ? | ✔ | ? | ✔ | ? | ✔ | ✔ | ✔ | ✔ | ? | ? | ? | ? |
| Mikro Jump (ana paket + modüller) | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? |
| Logo Tiger 3 (ana paket + opsiyonlar) | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ✔ | ✔ | ? | ? | ? | ? |
| **İNŞAAT ÖZEL** | | | | | | | | | | | | | | | | | | |
| KontrolJet / santiye.de | ✔ | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ |
| Gölge Şef (Standart Şantiye) | ? | ✔ | ? | ? | ? | ? | ✔ | ✔ | ◐ | ✔ | ? | ✔ | ? | ? | ✔ | ? | ✖ | ✔ |
| FieldApp (Pro/Premium) | ✔ | ✔ | ✔ | ? | ? | ? | ✔ | ✔ | ◐ | ✔ | ✔ | ? | ? | ? | ✔ | ? | ? | ✔ |
| ŞantiyePro (ücretli plan) | ✔ | ✔ | ✔ | ? | ? | ? | ✔ | ✔ | ◐ | ✔ | ✔ | ? | ? | ? | ✔ | ✔ | ? | ✔ |
| Fieldwire (Business Plus) | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? | ? | ? | ✔ |
| Buildertrend | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ? | ✔ |
| **ULUSLARARASI STOK SaaS** | | | | | | | | | | | | | | | | | | |
| Zoho Inventory (Premium) | ✔ | ? | ? | ✔ | ? | ? | ? | ? | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ? | ? |
| Sortly (Ultra/Premium) | ✔ | ? | ? | ? | ? | ? | ? | ✔ | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ✔ | ? |
| inFlow Inventory (Core) | ✔ | ✔ | ? | ? | ? | ? | ? | ✔ | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ? | ? |

## Hücre dayanakları (önemli ✔/✖ notları)

| Ürün | Dayanak (sayfadaki ifade özeti) | URL |
|---|---|---|
| Paraşüt | "Stok-ürün takibi", e-İrsaliye, Android/iOS uygulama ve barkod okuma; kritik stok uyarısı (kılavuz); ön muhasebe raporları | https://www.parasut.com/on-muhasebe-fiyatlari ; https://www.parasut.com/kullanim-kilavuzu/stok-takibi-yapmak |
| BizimHesap | "Stok ve Depo Takibi": varyant stok, kritik stok uyarısı, depolar arası transfer; e-Belge altında "proje takibi" (◐ proje: yalnız proje etiketi, maliyet derinliği bilinmiyor) | https://www.bizimhesap.com/fiyatlar |
| Logo İşbaşı | Ön Muhasebe paketinde stok takibi; e-Dönüşüm paketinde e-İrsaliye gönderimi | https://www.isbasi.com/fiyatlar |
| KolayBi' | Stok/depo/e-irsaliye yalnız Ofis paketlerinde (tik işaretleri metinden okunamadı — çıkarımsal ✔); kritik stok bildirimi | https://www.kolaybi.com/fiyatlar ; https://kolaybi.com/en/stock-tracking-software |
| MobilRut | Sınırsız depo, depolar arası transfer, mal kabul, sevk, sayım + fark raporu; el terminali/telefon kamerası barkod; Saha Varlık Takibi (SVT, demirbaş benzeri) ayrı ücretli; e-Dönüşüm altında e-irsaliye | https://www.mobilrut.com/fiyatlar/ ; https://www.mobilrut.com/stok-takip-programi/ |
| Evobulut | Sınırsız depo, transfer fişi, EAN-13/Code-128/QR, mobil sayım, depo bazlı raporlar, kritik stok uyarısı, "kim-ne-ne zaman" hareket geçmişi | https://www.evobulut.com/stok-takip-programi |
| Logo GO Wings | Ana paket: Stok (İrsaliye, Sipariş, Maliyetlendirme, Dinamik Birimleme), Duran Varlık, Talep Yönetimi, Tablo/Pivot Rapor; opsiyon: ExcelTrans, Barkod Etiket Basımı, e-İrsaliye | https://cdn.logo.com.tr/files/logocomtr//Uploads/Documents/logo-go-wings-fiyat-listesi.pdf |
| Mikro Jump | Modül listesi: e-İrsaliye, Karar Destek Yönetimi; stok fonksiyonları fiyat sayfasında ayrıca listelenmemiş | https://www.mikro.com.tr/fiyat-listesi |
| Logo Tiger 3 | Opsiyon: Barcode Label Design and Printing, Exceltrans, e-Dispatch (e-irsaliye) | https://cdn.logo.com.tr/files/logocomtr/Uploads/Documents/logo-tiger-3-price-list.pdf |
| KontrolJet | Şantiye modülü açıklamasında "stok"; Hakediş'te "onay zinciri" | https://kontroljet.com/fiyat/ |
| Gölge Şef | Standart: depo ve irsaliye yönetimi, demirbaş/ekipman zimmeti, mobil saha uygulaması, offline veri girişi, günlük iş fotoğrafı, amir onayı, PDF/Excel rapor, hakediş; **audit log yalnızca Kurumsal pakette (Standart için ✖)**; barkod yalnız giriş (login) için (Mobil/barkod ◐: mobil var, barkod okuma yok) | https://golgesef.com/ |
| FieldApp | Stok/Depo, Satın Alma Talepleri, Fiş & İrsaliye Tarama (OCR), Hakediş & Metraj, offline, Android/iOS, roller (Sahip/Yönetici/Teknik Ofis); barkod belirtilmemiş (Mobil/barkod ◐: mobil var, barkod okuma doğrulanamadı) | https://fieldapp.com.tr/ |
| ŞantiyePro | Depo & Envanter (giriş/çıkış, kritik stok uyarısı), Tedarik Listesi (4 aşamalı talep), Gelen Malzeme–irsaliye karşılaştırma, Sözleşme/hakediş, offline, GPS'li fotoğraf; QR yalnız eşleştirme için, barkod okuma yok (Mobil/barkod ◐: mobil var, barkod yok) | https://santiyepro.app/ |
| Fieldwire | Fotoğraf + 360°, formlar; bütçe yalnız Business Plus; malzeme/offline belirtilmemiş | https://www.fieldwire.com/pricing/ |
| Buildertrend | Bills and Purchase Orders, Job Costing Budget, mobil uygulamalar; envanter belirtilmemiş | https://buildertrend.com/pricing/ |
| Zoho Inventory | Barkod üretimi (Premium+), çoklu lokasyon, satın alma ve transfer siparişleri (genel özellik) | https://www.zoho.com/inventory/pricing/ |
| Sortly | QR/barkod etiket, aktivite geçmişi (Premium'da sınırsız), satın alma siparişi (Ultra), rol yetkileri (Premium) | https://www.sortly.com/pricing/ |
| inFlow | Purchasing & Receiving, barkodlama, mobil (Stockroom eklentisi), alan bazlı erişim + PO onayı (üst planlar) | https://www.inflowinventory.com/software-pricing-inflow-2026 |

**Matrise alınmayanlar:** Procore, Odoo, Logo WMS, SAP B1, Business Central — fiyat/teklif modeli kaydedildi ancak bu çalışmada özellik sayfası incelenmedi; hepsi `?` olacağından satır eklenmedi.

## Gözlem (kanıta dayalı, taraflı olmadan)
- **Sayfa kanıtıyla en çok sütunu karşılayan Türkiye ürünleri inşaat-özel mobil uygulamalar** (FieldApp, ŞantiyePro, Gölge Şef): mal kabul, foto/OCR, offline, talep ve şantiye bazlı hakediş var. Mobil/barkod ise yalnızca kısmi (◐): mobil uygulama var, barkod okuma yok ya da doğrulanamadı. **İade, sayım, transfer onayı ve muhasebe/e-irsaliye entegrasyonu** da sayfalarda doğrulanamadı.
- **Depo-odaklı SaaS** (MobilRut, Evobulut) transfer/sayım/barkod tarafında güçlü; **proje/şantiye maliyeti, satın alma talebi, belge OCR ve onay akışı** doğrulanamadı.
- **Ön muhasebe SaaS'ları** e-irsaliye/muhasebe entegrasyonunda güçlü; şantiye operasyonu (onaylı transfer, zimmet, offline, şantiye maliyeti) tarafında kanıt yok.
- Hiçbir ürün sayfası 18 sütunun tamamını kanıtlamıyor. Bu durum "hazır ürün yetersiz" demek değildir; saha ziyaretinde hangi sütunların firma için **zorunlu** olduğu netleştikten sonra 2–3 adayın demo ile doğrulanması gerekir [VARSAYIM].

