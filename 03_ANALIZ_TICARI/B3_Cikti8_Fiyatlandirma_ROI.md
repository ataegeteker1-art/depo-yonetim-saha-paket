# B3 — Kapsam Bazlı Rayiç Bedel, Fiyatlandırma Modeli ve ROI

Sarıpekmez İnşaat – Dijital Depo ve Malzeme Yönetimi · Keşif aşaması · Hazırlanma: 30 Kasım 2026

> **Kod açıklaması:** Metindeki A1–A8 kodları çalışma dosyalarına atıftır: A1 = Senaryo haritası (S/M/G/P/K/H), A2 = Saha görüşme paketi (soru ID'leri), A3 = Stok kontrol haritası (STK/H/Z), A4 = Veri modeli, kritik veri alanları (KVA), modül kataloğu (MOD/EK), A5 = Mevzuat ve entegrasyon haritası (M/D), A6 = Piyasa veri tabloları ve rakip matrisi, A7 = Fiyatlandırma modeli, A8 = Kalite denetimi. Ham dosyalar: `01_AGENT_CIKTILARI/`.


---

# A7 — Çıktı 8: Kapsam Bazlı Rayiç Bedel ve Fiyatlandırma Modeli

**Hazırlayan:** A7 Ticari Değerleme & Fiyatlandırma · **Tarih:** 2026-11-30 · **Saha ziyareti:** 2 Aralık 2026
**Girdi:** A4_Modul_Katalogu (efor), A4_Kritik_Veri_Alanlari (KVA), A5_Mevzuat_Entegrasyon_Haritasi (entegrasyon seviyeleri, KVKK), A6_Piyasa_Veri_Tablolari + A6_Rakip_Ozellik_Matrisi (fiyatlar).
**Formüllü model:** `03_ANALIZ_TICARI/Fiyat_ROI_Modeli.xlsx`. Saha sonrası yalnızca sarı hücreler güncellenir. Bu dokümandaki tüm rakamlar o modelle aynı mantıkla hesaplandı.

> **Okuma kuralları**
> - **Tüm tutarlar KDV HARİÇ TL'dir.** Aksi yazılmadıkça faturalamada %20 KDV eklenir. A6'da KDV'si "belirtilmemiş" olan fiyatlar olduğu gibi alındı ve tablolarda işaretlendi.
> - **Kur:** TCMB 27.11.2026 döviz satış (1 USD = 50,6955 TL; 1 EUR = 55,6058 TL).
> - **Lisans/abonelik bedeli (hazır ürün) ile proje bedeli (özel yazılım) ayrı tablolardadır.** İkisi yalnızca §7.3'te, aynı süre bazında TCO olarak yan yana konur.
> - **Firma hakkında hiçbir bilgi doğrulanmadı.** Efor, kapsam ve ROI rakamlarının tamamı `[TAHMİN]`dir. Sahadan sonra KVA cevaplarıyla güncellenir (§11).
> - Etiketler: `[KAYNAKLI]` = A6 satırına dayanır (A6'daki URL ve erişim tarihiyle) · `[TAHMİN]` = hesap mantığı yazılıdır · `[VARSAYIM]` = doğrulanması gerekir.

---

## 0. Yönetici özeti (fiyatlar KDV hariç)

| Senaryo | Toplam efor (geleneksel, risk hariç) | Önerilen teklif aralığı | Yıllık bakım | 5 yıllık TCO (özel yazılım, beklenen) |
|---|---|---|---|---|
| **Temel** | 64–117 adam-gün | **0,85–1,10 M TL** | 128–220 bin TL | ≈1,79 M TL |
| **Orta** | 114–210 adam-gün | **1,50–1,95 M TL** | 225–390 bin TL | ≈3,16 M TL |
| **Kapsamlı** | 194–384 adam-gün | **2,70–3,45 M TL** | 405–690 bin TL | ≈5,65 M TL |

- **Dürüst sonuç:** Kaynaklı hazır ürün fiyatlarıyla bakıldığında, 3, 8 ve 15 kullanıcının hepsinde, 3 yıllık da 5 yıllık da TCO'da **hazır ürün daha ucuz** (en ucuzu 0,11 M TL, en pahalısı 1,55 M TL). Bu yüzden özel yazılımın gerekçesi maliyet olamaz. Gerekçe ancak **uyum** olabilir: hazır ürünlerin karşılamadığı zorunlu ihtiyaçlar ve bunların firmaya verdiği zarar. Bu, sahada kanıtlanmalıdır (`A7_Hazir_Urun_Degerlendirmesi.md`).
- **AI destekli geliştirme** beklenen efor ve maliyeti yaklaşık **%14–17** düşürüyor. Rayiç bedeli düşürmüyor, çünkü rayiç piyasanın ödediği bedeldir. Kazanç **marj ve teslim süresi** olarak görünür (§10).
- **Fiyatı en çok oynatacak sahadan gelecek cevaplar:** KVA-01 (satış var mı: +0,34–0,62 M), KVA-13 (muhasebe entegrasyon seviyesi: −0,35 ile +0,55 M arası), KVA-25 (offline: ±0,16–0,36 M) (§11).

---

## 1. Üç kavramın ayrımı

| Kavram | Tanım | Bu modelde nasıl hesaplandı | Kaynak |
|---|---|---|---|
| **Maliyet** | Geliştiren ekibin gerçek iş gücü + araç + altyapı maliyeti | Efor × **iç maliyet gün ücreti 7.000–10.000 TL** (beklenen 8.500) + AI araç maliyeti | A6 5b maaş türetimi: mid ≈ 6.900–7.300, senior ≈ 12.000–12.800 TL/gün `[TAHMİN]` |
| **Rayiç bedel** | Piyasanın bu kapsam için tipik olarak ödediği bedel | **Geleneksel** efor (AI'sız, risk hariç) × **rayiç gün ücreti 12.000 TL**. Piyasa proje bantlarıyla çapraz kontrol edildi (§6.2) | A6 5a: TR ajans/freelance satış oranı 8.000–18.000, merkez 12.000–15.000 TL/AG `[KAYNAKLI]`. 12.000 = merkezin alt ucu |
| **Teklif fiyatı** | Strateji, risk ve değere göre verilen karar | **Alt sınır** = AI'lı beklenen maliyet × 1,20 (risk tamponu) × 1,10 (asgari marj). **Üst sınır** = rayiç beklenen. İkisi de 50 bin TL'ye yuvarlandı | A7 kararı (KARAR_GUNLUGU) |

**Neden bu kural:** Alt sınır, **AI kazanımının gerçekleştiği ve risk payının %20'ye kadar kullanıldığı durumda zarar etmeyen** fiyattır. AI kazanımı gerçekleşmezse alt sınırda zarar riski vardır. Geleneksel beklenen maliyet × 1,20 şöyle çıkıyor: Temel 0,92 · Orta 1,66 · Kapsamlı 2,95 M; üçü de alt sınırın üstünde. Bu durumda teklif **aralığın üst yarısında** verilmelidir. Üst sınır rayiç merkezidir: küçük ve yeni bir ekibin kurumsal ajans fiyatının üstüne çıkması savunulamaz.

**Risk payı nerede kullanılıyor:** Teklif aralığında risk payı, alt sınıra **×1,20 tampon** olarak gömülüdür; üst sınır (rayiç) risk payı içermez. §3'teki %15 / %25 risk payı **yalnız efor bazlı yöntemde (Yöntem 1, §5)** kullanılır (KARAR_GUNLUGU A7-3).

---

## 2. Kapsam senaryoları (A4 §3 ile birebir)

| Senaryo | Dahil modüller (A4 ID) | Modül eforu (AG) |
|---|---|---|
| **Temel** | MOD-01 Malzeme kartları · 02 Giriş/mal kabul · 03 Çıkış/sarf · **04a Tek adımlı transfer + yazdırılabilir sevk irsaliyesi** · 07a Temel raporlar + Excel dışa aktarım (L0) · 08a Kullanıcı/sabit rol · 14 Excel import (L1) · 17a Temel denetim izi | **35–59** |
| **Orta** | Temel + 04b İki adımlı onaylı transfer/transit · 05 İade · 06 Sayım · 07b Yönetici dashboard · 08b Yetki + onay akışı · 09 Mobil/barkod-QR · 10a Belge fotoğrafı · 16a Uygulama içi bildirim · 17b Alan bazlı değişiklik izi | **72–121** |
| **Kapsamlı** | Orta + 07c Gelişmiş raporlama · 11 Satın alma talebi · 12 Demirbaş/zimmet · **13 Muhasebe L2/L3 + E1 gelen e-irsaliye (18–50)** · 15 Offline · 16b E-posta/anlık bildirim + min stok · 18 Proje/şantiye maliyet | **131–249** |

- **Hiçbir senaryoya dahil değil, koşullu (§11):** EK-01 Satış/sevkiyat · EK-02 Kiralık ekipman · EK-03 Taşeron hakediş · EK-04 Kantar · E2 e-irsaliye düzenleme · OCR · yerel mobil uygulama · dış API.
- **Master prompt'tan tek sapma:** MOD-04a Temel'e alındı (A4 kararı, KARAR_GUNLUGU #10). Gerekçe VUK 230/5: işyerleri arasında taşımada sevk irsaliyesi gerekir (A5 M-05).

---

## 3. Efor hesabı `[TAHMİN]`

**Yöntem:** Modül eforu (A4) + PM (modül toplamının %10–15'i) + QA/UAT (modül toplamının %15–20'si; **MOD-13'e uygulanmaz**, çünkü A5 aralıklarında test/doküman zaten var) + modül dışı sabit kalemler (A4 §4) + risk payı (%15 alt banda, %25 üst banda). "Risk payı dahil" satırı yalnız Yöntem 1'e girdi verir; teklif aralığında risk ×1,20 tampon olarak uygulanır (§1).

**Modül dışı sabit kalemler, senaryoya göre (AG):** A4 §4 aralıkları senaryo ölçeğine dağıtıldı.

| Kalem | Temel | Orta | Kapsamlı | A4 aralığı |
|---|---|---|---|---|
| Saha sonrası analiz/gereksinim | 4–6 | 5–7 | 6–8 | 4–8 |
| Teknik altyapı ve kurulum | 3–5 | 3–6 | 4–6 | 3–6 |
| Dokümantasyon | 2–3 | 3–4 | 4–5 | 2–5 |
| Eğitim | 2–4 | 3–5 | 4–6 | 2–6 |
| Veri aktarımı ve temizlik | 3–8 | 3–10 | 5–15 | 3–15 |
| Açılış sayımı desteği | 2–4 | 2–5 | 3–6 | 2–6 |
| Pilot / paralel çalışma / ilk dönem destek | 4–6 | 5–8 | 6–10 | 4–10 |
| KVKK/idari destek | 0–1 | 0–2 | 1–2 | 0–2 |
| **Toplam** | **20–37** | **24–47** | **33–58** | |

**Senaryo efor tablosu (adam-gün):**

| Kalem | Temel | Orta | Kapsamlı |
|---|---|---|---|
| Modül eforu | 35–59 | 72–121 | 131–249 (MOD-13: 18–50) |
| PM (%10–15) | 3,5–8,9 | 7,2–18,2 | 13,1–37,4 |
| QA/UAT (%15–20, MOD-13 hariç) | 5,3–11,8 | 10,8–24,2 | 17,0–39,8 |
| Modül dışı sabit | 20–37 | 24–47 | 33–58 |
| **Toplam, risk hariç (geleneksel)** | **63,8–116,6** (bekl. 90,2) | **114,0–210,4** (bekl. 162,2) | **194,0–384,2** (bekl. 289,1) |
| Risk payı dahil (%15 / %25) | 73,3–145,8 | 131,1–262,9 | 223,2–480,2 |
| **AI destekli, risk hariç** | 46,4–100,7 (bekl. 73,6; **−%18**) | 80,1–177,7 (bekl. 128,9; **−%21**) | 137,4–324,7 (bekl. 231,0; **−%20**) |
| AI destekli geliştirici-ay (bekl., 18 gün/ay) | 4,1 | 7,2 | 12,8 |
| Takvim tahmini (2 kişilik ekip, müşteri bekleme payı dahil) | 2,5–3 ay | 4–5 ay | 7–9 ay |

**AI çarpanları `[TAHMİN]`:** Modül + QA eforu ×0,65–0,80 · MOD-13 entegrasyonu ×0,80–0,90 (dış API ve dokümantasyon belirsizliği AI ile azalmaz) · modül dışı kalemler ×0,90–1,00 (analiz, eğitim, pilot ve veri temizliği insan işidir).

---

## 4. Senaryo fiyat tablosu (PROJE BEDELİ — KDV HARİÇ TL)

| Senaryo | Dahil modüller | Efor aralığı (AG, geleneksel → AI'lı bekl.) | **Maliyet** (AI destekli; aralık / beklenen) | **Rayiç aralığı** | **Önerilen teklif aralığı** | Yıllık bakım/destek (%15–20) | Barındırma (yıllık) |
|---|---|---|---|---|---|---|---|
| **Temel** | §2 Temel | 64–117 → 74 | 0,34–1,05 M / **0,66 M** | **0,77–1,40 M** (bekl. 1,08 M) | **0,85–1,10 M** | 128–220 bin (≈11–18 bin/ay) | 6–12 bin |
| **Orta** | §2 Orta | 114–210 → 129 | 0,59–1,85 M / **1,15 M** | **1,37–2,52 M** (bekl. 1,95 M) | **1,50–1,95 M** | 225–390 bin (≈19–33 bin/ay) | 12–18 bin |
| **Kapsamlı** | §2 Kapsamlı | 194–384 → 231 | 1,02–3,38 M / **2,06 M** | **2,33–4,61 M** (bekl. 3,47 M) | **2,70–3,45 M** | 405–690 bin (≈34–58 bin/ay) | 24–36 bin |

**Notlar:**
- **Maliyet** = AI'lı efor × iç gün ücreti (alt banda 7.000, üst banda 10.000, beklenene 8.500 TL) + AI araç maliyeti (7.500 TL/geliştirici-ay `[TAHMİN]`). Karşılaştırma için geleneksel (AI'sız) beklenen maliyet: Temel 0,77 M · Orta 1,38 M · Kapsamlı 2,46 M.
- **Teklif beklenen değerinde brüt marj** (AI'lı beklenen maliyete göre): yaklaşık **%33** (Temel 0,975 M / Orta 1,725 M / Kapsamlı 3,075 M).
- **Yıllık bakım** = teklif bedelinin %15–20'si `[KAYNAKLI]`, A6 Küme 6'ya göre. Bakım oranı üç kaynakla üçgenlendi:
  - Tek Türkiye kaynağı: Pratik Hesaplama "temel %15–20". **Eski:** sayfa 2024 verisine dayanıyor (yayın 29.01.2025). Oran olarak kullanılabilir.
  - Techsy (global): %15–25.
  - Ajans aylık sabit bakımı: Vayes 10–40 bin TL/ay = **120–480 bin TL/yıl**.
  - Çapraz kontrol: Temel'in alt bakımı (128 bin TL/yıl) Vayes'in alt sınırına (120 bin) yakın; Orta ve Kapsamlı Vayes bandının içinde ya da üst ucunda.

  Alt değer = teklif alt × %15, üst değer = teklif üst × %20. Kapsam: hata giderme, güvenlik/sürüm güncellemesi, yedekleme takibi, iş saatinde destek. **Yeni geliştirme bakıma dahil değildir**; değişiklik talebi olarak fiyatlanır. Karşılaştırma: ajansların aylık sabit bakım ücreti 10.000–40.000 TL (Vayes, A6 K6, KDV hariç).
- **Garanti:** Canlıya geçişten sonra 6 ay hata garantisi teklife dahildir ve bakım ücreti bu sürenin sonunda başlar (A7 kararı).
- **Barındırma** (Türkiye'de VDS, KVKK md.9 yükü yok, A5 M-13): Temel/Orta için Natro XCloud Medium 484 TL/ay – Pro 1.454 TL/ay; ucuz seçenek Lunhost 145–250 TL/ay `[KAYNAKLI]` (A6 K6, karekod derlemesi, **KDV belirtilmemiş**). Kapsamlı için canlı + test ortamı olarak iki sunucu varsayıldı. Alan adı .com.tr 299 TL/yıl (METUnic, KDV hariç). Yedekleme ve izleme bu bantların içinde `[TAHMİN]`. Barındırma müşteri adına açılırsa doğrudan müşteri öder; teklife maliyet + yönetim bedeli olarak eklenir.
- **Yerel sunucu tercih edilirse:** Altyapı +2–4 AG (A4 §4), ayrıca sunucu donanımı ve uzaktan destek eforu eklenir (§11).

### 4.1 Donanım — OPSİYONEL, AYRI TABLO (proje bedeline dahil değildir)

Fiyatlar perakende ilan fiyatıdır. **KDV belirtilmemiş**; perakendede çoğunlukla KDV dahildir. Kaynak A6 Küme 7 (akakce/mediamarkt/epey, 2026-11-30).

| Paket | İçerik | Tutar (TL) | Ne zaman |
|---|---|---|---|
| **H0 — Kendi cihazlar** | Kullanıcıların mevcut telefonları, kamera ile QR okuma | 0 | Temel; mobil kullanım az. KVKK ve cihaz yönetimi notu: şirket verisi kişisel cihazda kalır |
| **H1 — Telefon tabanlı** | 2× Android telefon (Galaxy A17, 12.800–14.000 `[KAYNAKLI-ÖZET]`) + 1× masaüstü etiket yazıcı (TSC TE200 8.208 – TE210 9.673; Zebra ZD220T 9.131 KDV dahil) + 1× USB okuyucu (300–500) + 1 koli etiket, 7.500 adet (1.825) | **≈36.000–40.000** | Orta (MOD-09) |
| **H2 — El terminali** | 3× Android el terminali (Newland SD35 15.511 – Honeywell EDA51 22.500) + 1× masaüstü yazıcı (8.208–9.673) + 1× mobil yazıcı (TSC Alpha-3R 12.960) + 2 koli etiket (3.650) + USB okuyucu | **≈72.000–94.000** | Orta/Kapsamlı; yoğun sayım ve açık alan kullanımı |
| Sarf (yıllık) | Etiket 0,17–0,59 TL/adet (boyuta göre). Ribbon ve dayanıklı polyester etiket fiyatı **bulunamadı** | Kullanıma bağlı | Etiketlenen kalem sayısı sahada öğrenilir |

---

## 5. Yöntem 1 — Efor bazlı fiyat

Modül × adam-gün × gün ücreti + PM/test/doküman payı + risk payı. Hesap geleneksel (AI'sız) efor ve piyasa gün ücretiyle yapıldı. **Bu, bir ajansın vereceği tipik teklifin göstergesidir.**

| Senaryo | Risk dahil efor (AG) | × 10.000 TL (alt) | × 15.000 TL (üst) | Beklenen (orta efor × 12.000) |
|---|---|---|---|---|
| Temel | 73,3–145,8 | 0,73 M | 2,19 M | **1,31 M** |
| Orta | 131,1–262,9 | 1,31 M | 3,94 M | **2,36 M** |
| Kapsamlı | 223,2–480,2 | 2,23 M | 7,20 M | **4,22 M** |

Bant geniş, çünkü kapsam ve gün ücreti belirsizliği üst üste biniyor. Saha sonrası KVA'lar kapanınca efor aralığının yaklaşık **%30–40 daralması** beklenir (A4 §3).

## 6. Yöntem 2 — Piyasa bazlı (ilan edilen özel geliştirme proje bantları, A6 5c)

| Kaynak `[KAYNAKLI]` (A6 5c, 2026-11-30) | İlan edilen bant | KDV | Bu kapsamla eşleşme |
|---|---|---|---|
| Vayes — özel web yazılım / CRM-B2B portal | 150 bin–750 bin / 250 bin–750 bin TL | Hariç | Küçük ajans/freelance alt segmenti. Temel'in rayiç alt sınırının altında; mobil, onay ve entegrasyon içermeyen dar kapsam |
| Mostidea — ERP sınıfı 50–100 AG | 17–35 bin USD ≈ **0,86–1,77 M TL** | Belirtilmemiş | **Temel** (64–117 AG) ile örtüşüyor |
| Mostidea — örnek web backend 60 AG | 900 bin TL (15.000 TL/AG) | Belirtilmemiş | Temel alt-orta |
| Ininia — kurumsal web uygulaması / mobil uygulama | **1,1–2,4 M** / 0,85–1,7 M TL | Belirtilmemiş | **Orta** (web + mobil iş akışı) |
| Karekod — özel panel (90+ gün) / SaaS platform | 752 bin+ / 252 bin–5,0 M+ TL | Belirtilmemiş | Kapsamlı üst sınırı açık uçlu |
| Techsy — iç araç temel / standart (global ~120 USD/saat) | 50–90 bin USD ≈ 2,5–4,6 M / 90–180 bin USD ≈ 4,6–9,1 M TL | — | Yalnız üst referans; Türkiye piyasasını yansıtmıyor |

**Piyasa bazlı sonuç:** Temel ≈ **0,75–1,75 M** · Orta ≈ **1,1–2,4 M** · Kapsamlı ≈ **2,0 M+** (yayınlanmış üst sınır net değil). Önerilen teklif aralıkları üç senaryoda da bu bantların **alt-orta** kısmında. Not: Freelance/küçük ajans tarafında 0,3–0,7 M TL bandında daha ucuz teklifler gelebilir (Vayes, Armut talep verisi). Rekabette fark analiz, destek ve süreklilik ile anlatılmalı; fiyatla yarışılmamalı.

## 7. Yöntem 3 — TCO bazlı (alternatif: hazır ürün)

**Varsayımlar:** 2026 sabit fiyatları kullanıldı (reel). Fiyat artışlarının hazır ürün aboneliğini ve özel yazılım bakımını benzer oranda etkilediği varsayıldı `[VARSAYIM]`. Donanım iki seçenekte de aynı olduğu için hariç tutuldu. Hazır ürünün özellik açığı fiyatlanmadı (A6 matrisi, `?`/✖ hücreleri).

### 7.1 Hazır ürün — LİSANS/ABONELİK bedelleri (proje bedeli değildir)

Geçiş/kurulum tutarları tek seferliktir `[TAHMİN]`: SaaS için 90 bin TL (5–10 AG × 12.000: veri aktarımı, açılış sayımı desteği, eğitim; bu işler hazır üründe de gerekir, A4 §4). ERP için partner uyarlaması 225 bin TL (10–20 AG × 15.000; Logo partner eğitim günü 32.500 TL üst referans, A6 K4).

| Ürün (paket) — A6 satırı | Birim fiyat | KDV | Model | Yıllık @3 kull. | @8 | @15 | Geçiş |
|---|---|---|---|---|---|---|---|
| BizimHesap Temel Ticaret (K1) | 8.352 TL/yıl ilk yıl (süreli %20 kampanya); **yenileme liste 10.440 TL/yıl** (870/ay); sınırsız kullanıcı | Hariç | Yıllık, firma | 8.352 ilk / 10.440 yen. | aynı | aynı | 90.000 |
| FieldApp Pro ≤5 / Premium ≤10 yönetici (K3) | 599,99 / 899,99 TL/ay | Belirtilmemiş | Aylık, şantiye+yönetici | 7.200 | 10.800 | 21.600 (2×Premium `[TAHMİN]`) | 90.000 |
| KontrolJet (K3) | 10.800 TL/kullanıcı/yıl KDV dahil → **9.000 hariç** | Dahil→hariç çevrildi | Yıllık, kullanıcı | 27.000 | 72.000 | 135.000 | 90.000 |
| MobilRut Depo (K1) | 1.950 TL/kullanıcı/ay; yıllık ödemede 2 ay bedava ≈ 19.500/yıl | **KDV yok** (4691 istisnası) | Yıllık, kullanıcı (>10 teklif) | 58.500 | 156.000 | 292.500 (doğrusal `[TAHMİN]`) | 90.000 |
| Gölge Şef Standart (K3) | 8.999 TL/ay | Belirtilmemiş | Aylık, firma (50 personel) | 107.988 | 107.988 | 107.988 | 90.000 |
| Odoo Standart (K2) | 11,90 EUR/kullanıcı/ay, yıllık ödeme (≈662 TL) | Belirtilmemiş | Yıllık, kullanıcı | 23.822 | 63.524 | 119.108 | 225.000 |
| Logo GO Wings Plan 1 (K2) | 1 kullanıcı 134.500 ilk yıl / 13.500 yenileme; +2 / +5 / +10 kullanıcı artırımı | Hariç | Yıllık abonelik | 206.500 ilk / 20.700 yen. | 372.200 / 37.300 | 538.200 / 53.900 | 225.000 |

**KDV dipnotu:** KDV'si belirtilmemiş 3 ürün (FieldApp, Gölge Şef, Odoo) KDV hariç kabul edildi. Fiyatları KDV dahilse TCO'ları %16,7 düşer; sonuç değişmez. MobilRut KDV'den istisna, KontrolJet dahilden hariçe çevrildi. Odoo fiyat sayfasında EUR/USD çelişkisi var (A6). Logo'da e-irsaliye (eLogo ile ilk yıl ücretsiz) ve barkod opsiyonları hariç tutuldu.

### 7.2 Özel yazılım — PROJE + bakım + barındırma (kullanıcı sayısından bağımsız)

Formül: **TCO(N) = Teklif + (N − 0,5) × yıllık bakım + N × barındırma.** İlk 6 ay garanti olduğu için bakım N − 0,5 yıl üzerinden hesaplanır.

| Senaryo | Teklif (bekl.) | Bakım/yıl (%17,5) | Barındırma/yıl | **TCO 3 yıl** (bant) | **TCO 5 yıl** (bant) |
|---|---|---|---|---|---|
| Temel | 0,975 M | 170.625 | 9.000 | **1,43 M** (1,19–1,69) | **1,79 M** (1,45–2,15) |
| Orta | 1,725 M | 301.875 | 15.000 | **2,52 M** (2,10–2,98) | **3,16 M** (2,57–3,80) |
| Kapsamlı | 3,075 M | 538.125 | 30.000 | **4,51 M** (3,78–5,28) | **5,65 M** (4,64–6,74) |

### 7.3 TCO karşılaştırması — aynı süre bazında (KDV hariç TL)

| Seçenek | 3 yıl @3 | 3 yıl @8 | 3 yıl @15 | 5 yıl @3 | 5 yıl @8 | 5 yıl @15 |
|---|---|---|---|---|---|---|
| BizimHesap Temel Ticaret | 119.232 | 119.232 | 119.232 | 140.112 | 140.112 | 140.112 |
| FieldApp | 111.600 | 122.400 | 154.800 | 126.000 | 144.000 | 198.000 |
| KontrolJet | 171.000 | 306.000 | 495.000 | 225.000 | 450.000 | 765.000 |
| MobilRut | 265.500 | 558.000 | 967.500 | 382.500 | 870.000 | 1.552.500 |
| Gölge Şef Standart | 413.964 | 413.964 | 413.964 | 629.940 | 629.940 | 629.940 |
| Odoo Standart (+ partner) | 296.465 | 415.572 | 582.323 | 344.108 | 542.620 | 820.538 |
| Logo GO Wings (+ partner) | 472.900 | 671.800 | 871.000 | 514.300 | 746.400 | 978.800 |
| **Özel yazılım — Temel** | 1.428.563 | 1.428.563 | 1.428.563 | 1.787.813 | 1.787.813 | 1.787.813 |
| **Özel yazılım — Orta** | 2.524.688 | 2.524.688 | 2.524.688 | 3.158.438 | 3.158.438 | 3.158.438 |
| **Özel yazılım — Kapsamlı** | 4.510.313 | 4.510.313 | 4.510.313 | 5.646.563 | 5.646.563 | 5.646.563 |

**TCO yorumu (tarafsız):**
1. **Maliyet karşılaştırmasında özel yazılım her durumda pahalı.** Özel yazılıma en yakın hazır ürün, 15 kullanıcılı MobilRut'tur: 5 yıllık TCO 1,55 M TL, özel Temel ise 1,79 M TL. 15 kullanıcıda Logo GO Wings'in 5 yıllık TCO'su 0,98 M TL.
2. Kullanıcı sayısı arttıkça **kullanıcı başı ücretli SaaS** (MobilRut, KontrolJet, Odoo) özel yazılıma yaklaşır. Firma başı ücretli ürünlerde (BizimHesap, Gölge Şef) kullanıcı sayısı fark yaratmaz.
3. Bu karşılaştırmada hazır ürünlerin **özellik açığı sıfır** kabul edildi. Hiçbir ürün sayfası, A4'teki 18 modül başlığının tamamını kanıtlamıyor (A6 matrisi). Açık ne kadar büyükse ve ne kadar pahalıysa (Excel'le yürütülen yan süreçler, kayıp, uyarlama bedeli), denge o kadar değişir.
4. **Özel yazılımın TCO'da rekabetçi olabileceği tek ticari yol** ürünleştirme modelidir: IP geliştiricide kalır, müşteri "kurucu müşteri" olarak indirimli kurulum + abonelik öder (§8 Model D). Bu durumda Orta kapsamın 3 yıllık TCO'su ≈ 1,1–1,6 M TL olur.

---

## 8. Ticari model seçenekleri (KDV hariç)

| Model | Yapı | Temel | Orta | Kapsamlı | Kime uygun / risk |
|---|---|---|---|---|---|
| **A — Tek seferlik + yıllık bakım** | Proje bedeli. Ödeme önerisi: %30 sözleşmede / %30 pilot teslimde / %30 canlıya geçişte / %10 kabul + 30 gün. 6 ay garanti, sonra bakım %15–20/yıl | 0,85–1,10 M + 128–220 bin/yıl | 1,50–1,95 M + 225–390 bin/yıl | 2,70–3,45 M + 405–690 bin/yıl | Nakdi olan, kodun kendisinde kalmasını isteyen müşteri. Geliştirici açısından en temiz model |
| **B — Kurulum + aylık abonelik** | Kurulum = beklenen teklifin %35'i. Aylık ücret = [kalan bedel × 1,15 (finansman) + 2,5 yıllık bakım + 3 yıllık barındırma] ÷ 36; bakım 36 aya eşit yayılır. 36 aydan sonra yalnız bakım + barındırma | Kurulum ≈ 341 bin + 32,8 bin/ay → sonra ≈ 15 bin/ay | Kurulum ≈ 604 bin + 58,0 bin/ay → sonra ≈ 26 bin/ay | Kurulum ≈ 1,08 M + 103,7 bin/ay → sonra ≈ 47 bin/ay | Peşin ödemek istemeyen müşteri. 3 yıllık TCO, Model A'dan ≈ %6,7 yüksek. Geliştirici tahsilat riski taşır; asgari 36 ay taahhüt ve erken çıkış bedeli şart |
| **C — Fazlı teslim (MVP → genişleme)** | Faz 1 = Temel (pilot: 1 depo + 1 şantiye) · Faz 2 = Orta ekleri · Faz 3 = Kapsamlı ekleri. Fazlama payı +%5–10 (yeniden planlama, regresyon testi) `[TAHMİN]` | **Faz 1: 0,85–1,10 M** | **Faz 2: +0,70–0,95 M** | **Faz 3: +1,25–1,65 M** | **Önerilen başlangıç.** Kapsam belirsizliğini ve benimseme riskini düşürür; her faz ayrı karar noktasıdır. Toplam bedel tek seferden biraz yüksektir |
| **D — Ürünleştirme / kurucu müşteri** | IP geliştiricide. Müşteri teklifin %20–30'u kadar kurulum + aylık abonelik öder. Firmaya özgü uyarlamalar ayrıca fiyatlanır | Kurulum 0,20–0,30 M + 12–18 bin/ay | Kurulum 0,35–0,50 M + 20–30 bin/ay (3 yıl TCO ≈ 1,1–1,6 M) | Kurulum 0,6–0,9 M + 35–50 bin/ay | Yalnız geliştirici bu yazılımı başka inşaat firmalarına satmayı **ciddi olarak** planlıyorsa. Geliştirici yaklaşık 0,6–1,0 M TL (Orta) yatırım riskini üstlenir `[TAHMİN]` |

**Öneri `[VARSAYIM]`:** **Model C + A.** Faz 1'i sabit fiyatla verin; Faz 2–3'ü pilot sonrası güncellenmiş kapsamla tekliflendirin. Ekip ürünleştirmeyi düşünüyorsa Faz 1'i Model D ile yapmak, kaynak kod ve IP konusunu baştan doğru kurar.

---

## 9. Fikri mülkiyet (IP) ve kaynak kodu seçenekleri

| Seçenek | Kod kimde | IP kimde | Fiyat etkisi `[TAHMİN]` | Müşteri için | Geliştirici için |
|---|---|---|---|---|---|
| **IP-1 Tam devir** | Müşteride (teslim) | Müşteride. Geliştirici yeniden kullanamaz | Teklif **üst bandı** veya +%15–30 | Tam kontrol; başka firmayla bakım yapabilir | Ürünleştirme imkânı kalmaz; her proje sıfırdan başlar |
| **IP-2 Kaynak kod teslimi + karma hak (önerilen)** | Müşteride | Genel çekirdek (stok hareket motoru, kullanıcı/rol, raporlama altyapısı) geliştiricide. Firmaya özgü kurallar, raporlar ve **tüm veriler** müşteride. Müşteriye süresiz, devredilemez kullanım ve değiştirme hakkı | **Baz teklif** | Kodu alır, bakımı başkasına verebilir. Verisi ve süreç bilgisi kendisinde kalır | Çekirdeği yeniden kullanabilir. Müşteriye özgü iş kuralları ve veriler başka müşteriyle paylaşılmaz (ticari sır maddesi) |
| **IP-3 Lisans + kaynak kod emaneti (escrow)** | Geliştiricide; emanette bir kopya | Geliştiricide | Baz −%5–10, bakım sözleşmesi zorunlu | Geliştirici bakımı bırakır veya faaliyetini sonlandırırsa kod müşteriye açılır | Ürünleştirmeye en uygun. Emanet düzeni ve maliyeti netleştirilmeli |
| **IP-4 Ürünleştirme / kurucu müşteri** (Model D) | Geliştiricide | Geliştiricide | Peşin bedel −%40–60, abonelik | Düşük giriş maliyeti, ürün yol haritasında söz hakkı | En yüksek uzun vadeli değer, en yüksek yatırım riski |

**Ürünleştirme stratejisi notları:**
- **Ön koşul `[VARSAYIM]`:** Sahada, bu firmanın ihtiyaçlarının sektörde genel olduğu görülmeli: onaylı şantiye transferi, proje bazlı sarf, doğrudan şantiyeye teslim, irsaliye fotoğrafı. Firmaya özgü olduğu ortaya çıkarsa ürünleştirme değeri düşer.
- Kurgu, **çoklu firma yapısına (multi-tenant) uygun ve yapılandırılabilir** olmalı. Bu, Faz 1 eforunu yaklaşık +%10–15 artırır `[TAHMİN]`; geliştirici bu artışı müşteriye yansıtmamalı, çünkü yatırım kendisinindir.
- **Sözleşmede bulunması gerekenler:** Müşteri verisinin hiçbir koşulda paylaşılmaması · müşteri adının referans olarak kullanılması için yazılı izin · rakip firmalara satışta sınırlama istenirse bedeli (ör. 12 ay bölgesel münhasırlık karşılığı indirimin azaltılması).
- **AI ile üretilen kod `[VARSAYIM]`:** FSEK'te eser sahipliği insan yaratıcılığına bağlıdır; AI çıktısı ağırlıklı kodun hak durumu tartışmalı olabilir. Sözleşmede "geliştiricinin teslim ettiği kod üzerindeki haklar" açıkça tanımlanmalı ve araçların lisans koşulları kontrol edilmeli. **Hukukçuya danışılmalı.**

---

## 10. Yapay zekâ destekli geliştirmenin etkisi — maliyet ve rayiç ayrı ayrı

| Boyut | Etki | Rakam (beklenen) | Gerekçe |
|---|---|---|---|
| **Maliyet (efor)** | Düşer | Toplam efor **−%18–21**. Kodlama/test eforu −%20–35; analiz, eğitim, pilot ve veri temizliği −%0–10; entegrasyon −%10–20 | `[TAHMİN]` çarpanlar §3. Saha analizi, müşteri toplantıları ve değişim yönetimi AI ile kısalmaz |
| **Maliyet (TL)** | Düşer, daha az oranda | Temel 0,77 → 0,66 M (−%14) · Orta 1,38 → 1,15 M (−%17) · Kapsamlı 2,46 → 2,06 M (−%16) | AI araç maliyeti eklendiği için TL düşüşü efor düşüşünden küçük |
| **Rayiç bedel** | **Değişmez** (bugün) | Temel 1,08 · Orta 1,95 · Kapsamlı 3,47 M (beklenen) | Rayiç, müşterinin algıladığı değer ve piyasa teklifleriyle belirlenir. Müşteri sonucu, sorumluluğu ve sürekliliği satın alır; saati değil |
| **Marj** | Artar | Teklif beklenen değerinde brüt marj ≈ **%33** (AI'sız ≈ %21) | Kazanç fiyat indirimi olarak değil, marj ve hız olarak görünür |
| **Süre** | Kısalır | Orta senaryoda ≈ 9 → 7 geliştirici-ay | Değere ulaşma süresi müşteri için somut bir argümandır |
| **Orta vadede rayiç** | Aşağı yönlü baskı `[VARSAYIM]` | — | Rakip ajanslar da AI kullandıkça tasarrufun bir kısmı fiyata yansıyacak. Kalıcı AI marjına dayalı iş planı kurulmamalı |
| **Risk** | Değişir | QA payı düşürülmedi | AI ile üretilen kodda güvenlik açığı, tutarsızlık ve bakım borcu riski var. Test/QA payı korunmalı; kod incelemesi ve otomatik testler zorunlu |

**Fiyatlama ilkesi:** Saat ya da adam-gün listesi göstererek fiyatlamayın; kapsam bazlı **sabit fiyat ve değişiklik kontrolü** kullanın. Müşteri araçları sorarsa dürüst olun ("modern geliştirme araçları kullanıyoruz, bu sayede daha hızlı teslim ediyoruz"). "AI ile yapıyoruz, o yüzden ucuz" söylemi fiyatı rayiçten koparır ve kalite algısını düşürür.

---

## 11. ROI / değer modeli

### 11.1 Formül

- **Brüt yıllık fayda** = İş gücü tasarrufu + Raporlama süresi kazancı + Stok farkı/kayıp azalması + Fazla/mükerrer alımın önlenmesi + Bağlı nakit azalmasının finansman getirisi
  - İş gücü tasarrufu = kişi sayısı × haftalık tasarruf (saat) × 52 × saatlik işveren maliyeti
  - Raporlama kazancı = aylık tasarruf (saat) × 12 × yönetici saatlik maliyeti
  - Kayıp azalması = yıllık stoklu alım × kayıp/fark oranı × azalma oranı
  - Mükerrer alım önleme = yıllık stoklu alım × mükerrer alım oranı × önleme oranı
  - Nakit getirisi = ortalama stok değeri × stok azalma oranı × yıllık sermaye maliyeti
- **Net yıllık fayda** = Brüt fayda − (yıllık bakım + barındırma [+ hazır üründe abonelik])
- **Başlangıç yatırımı** = Teklif (veya geçiş bedeli) + donanım
- **Geri dönüş süresi (ay)** = Başlangıç yatırımı ÷ (Net yıllık fayda ÷ 12)
- **ROI (N yıl)** = (N × Net yıllık fayda − Yatırım) ÷ Yatırım
- **Başabaş testi:** X ayda geri dönüş için gereken brüt fayda = Yatırım ÷ (X/12) + yıllık işletme gideri
- Para cezası riskinin azalması gibi kalemler (ör. e-irsaliye usulsüzlüğü, A5 M-18) **hesaba katılmaz**; yalnızca nitel argüman olarak kullanılır.

### 11.2 Şablon (sahada doldurulacak — ROI baz veri formu ile eşleşir)

**Saha bağlantısı:** Yıllık stoklu alım, ortalama stok değeri ve personel maliyeti girdileri soru setinde **SAH-P0-10** ile (sahibe) toplanır. Muhasebe görüşmesi yapılırsa **MUH-P0-05** ile çapraz kontrol edilir. Şablon 6-B'de karşılıkları vardır.

| Girdi | Değer | Saha kaynağı / kanıt |
|---|---|---|
| Kayıt, arama ve mutabakat işinde çalışan kişi sayısı | ___ | Rol eşleme + süreç akış formu |
| Kişi başı haftalık tasarruf (saat) | ___ | Süreç akış formu, "süre" sütunu |
| Saatlik işveren maliyeti (TL) | ___ | Sahip/muhasebe beyanı |
| Yönetici rapor hazırlama süresi (saat/ay) | ___ | Sahip |
| Yıllık stoklu malzeme alımı (TL) | ___ | Muhasebe |
| Son sayım farkı / bilinen kayıp ve fire (TL veya %) | ___ | Sayım listesi, fire kayıtları |
| Fazla/mükerrer alım örnekleri (TL/yıl) | ___ | Satın alma, iade kayıtları |
| Ortalama stok değeri (TL) | ___ | Muhasebe stok raporu |

### 11.3 Örnek hesap `[TAHMİN]` — hayali örnek firma, Orta senaryo

**Bu bir hesap örneğidir; firma hakkında bilgi değildir.**

**Örnek girdiler:** 3 kişi × 5 saat/hafta × 300 TL/saat · 10 saat/ay yönetici raporlaması × 750 TL/saat · yıllık stoklu alım 25 M TL · kayıp/fark oranı %2, azalma %30 · mükerrer alım oranı %1,5, önleme %40 · ortalama stok 4 M TL, %10 azalma, sermaye maliyeti %35.

| Fayda kalemi | Yıllık (TL) |
|---|---|
| İş gücü tasarrufu (3 × 5 × 52 × 300) | 234.000 |
| Raporlama kazancı (10 × 12 × 750) | 90.000 |
| Kayıp/fark azalması (25 M × %2 × %30) | 150.000 |
| Mükerrer alım önleme (25 M × %1,5 × %40) | 150.000 |
| Nakit getirisi (4 M × %10 × %35) | 140.000 |
| **Brüt yıllık fayda (baz)** | **764.000** |

**Yatırım:** Orta teklif beklenen 1.725.000 + donanım H1 40.000 = **1.765.000 TL**.

**Yıllık işletme gideri:**
- 1. yıl: bakım yarım (ilk 6 ay garanti, §7.2 TCO ile tutarlı) 150.938 + barındırma 15.000 = **165.938 TL**
- 2. yıldan itibaren: bakım 301.875 + barındırma 15.000 = **316.875 TL**

| Sonuç | Muhafazakâr (fayda ×0,6) | Baz | İyimser (fayda ×1,5) |
|---|---|---|---|
| Brüt fayda | 458.400 | 764.000 | 1.146.000 |
| Net fayda — 1. yıl | 292.463 | 598.063 | 980.063 |
| Net fayda — 2. yıldan itibaren | 141.525 | 447.125 | 829.125 |
| **Geri dönüş süresi** | **≈137 ay** | **≈43 ay** | **≈23 ay** |
| ROI 3 yıl | −%67 | −%15 | +%50 |
| ROI 5 yıl | −%51 | +%35 | +%143 |

**Geri dönüş hesabı:** 1. yıl net fayda yatırımı karşılamazsa geri dönüş = 12 ay + (yatırım − 1. yıl net) ÷ (yıllık net ÷ 12).

**Başabaş:** Orta senaryonun **24 ayda** geri dönmesi için yıllık brüt fayda **≈1,12 M TL**, **36 ayda** geri dönmesi için **≈0,85 M TL** olmalı. Sahada sorulacak asıl soru şudur: "Kayıp, fazla alım ve zaman kaybı yılda bu büyüklükte mi?"

**Karşılaştırma notu:** Aynı fayda hazır bir üründen (ör. 8 kullanıcılı MobilRut, 156 bin/yıl + 90 bin geçiş + 40 bin donanım) **tamamen** elde edilebilseydi, geri dönüş yaklaşık 3 ay olurdu. Yani ROI argümanı tek başına özel yazılımı haklı çıkarmaz. Belirleyici olan, hazır ürünün bu faydayı **gerçekten** sağlayıp sağlayamadığıdır.

---

## 12. Saha sonrası fiyat güncelleme yöntemi

### 12.1 Adımlar

1. **KVA cevaplarını işaretleyin** (Ziyaret Sonu Kontrol Listesi). P0 KVA'ların kapanma oranını hesaplayın.
2. **Senaryoyu yeniden kurun:** Excel'in `Moduller` sayfasında bayrakları güncelleyin, gereken EK/OPS modüllerini ekleyin.
3. **Efor aralığını daraltın:** Cevaplanan her KVA için A4'teki "efor/kapsamı değiştiren KVA cevabı" sütununa göre alt veya üst banda gidin.
4. **Ölçek verisini işleyin:** Lokasyon sayısı → eğitim, sayım desteği, pilot · kalem sayısı ve kodlama durumu → veri aktarımı · kullanıcı sayısı → eğitim ve SaaS TCO'su. Bunlar `ModulDisi` sayfasında güncellenir.
5. **Teklif türünü belirleyin (tek kural, tüm belgelerde aynı):**
   > **TEKLİF KURALI — Teklif yok:** KVA-01, KVA-02, KVA-11, KVA-13, KVA-24 veya karar verici ❌ ise. **Varsayımlı aralık teklif:** bu maddeler 🟡 ise veya diğer P0 KVA'lar ❌ ise, ama P0 KVA kapanması ≥ %80 ise. **Kesin teklif:** tüm P0 KVA'lar ✅ + mali müşavir teyidi.

   **Risk tamponunu buna göre ayarlayın:**
   - Kesin teklif → alt sınır tamponu ×1,10–1,15
   - Varsayımlı aralık teklif → ×1,20 (varsayılan) ve teklif aralığın üst yarısında
   - Yöntem 1'deki %15 / %25 risk payı da aynı oranda daraltılır
6. **Gün ücretleri ve kural sabit kalır:** Teklif alt = AI'lı maliyet × 1,2 × 1,1; teklif üst = rayiç. Teklifin bu aralıkta kaldığını kontrol edin.
7. **TCO'yu gerçek kullanıcı sayısıyla ve sahada konuşulan alternatif ürünle** yeniden hesaplayın. Gerekirse 2–3 ürünün demosunu yapın.
8. **ROI'yi saha verisiyle doldurun.** Başabaş fayda, sahada görülen büyüklükle karşılaştırılır.
9. **Kapsam içi/dışı listesini** (Çıktı 9) güncellenmiş modüllerle eşleyin. Teklife yalnızca eşlenmiş kapsam girer.

### 12.2 KVA → Δ adam-gün → Δ teklif (KDV hariç)

**Katsayılar:** Orta senaryoda teklif birim ücreti = 1.725.000 ÷ 162,2 AG ≈ **10.635 TL/AG**. Buna göre:
- **Modül AG'si** × (1 + PM + QA) → **≈13.300–14.400 TL/AG**
- **Entegrasyon AG'si** (A5 aralığı, QA dahil) × (1 + PM) → **≈11.700–12.200 TL/AG**
- **Modül dışı AG** → **≈10.600 TL/AG**

Yıllık bakım yeni teklif üzerinden %15–20 olarak yeniden hesaplanır.

| KVA / bulgu | Cevap → değişiklik | Tip | Δ AG | **Δ Teklif (TL)** |
|---|---|---|---|---|
| KVA-01(b) | Satış/sevkiyat var → EK-01 | Modül | +12–22 | **+160 bin – +316 bin** |
| KVA-01(b) + 11(c) | Satış + e-irsaliye düzenleme → E2 | Entegrasyon | +15–25 | **+175 bin – +306 bin** (EK-01 ile birlikte toplam **+0,34–0,62 M**) |
| KVA-11(c) | Firma e-irsaliye mükellefi; transferde e-irsaliye → E2 | Entegrasyon | +15–25 | +175 bin – +306 bin |
| KVA-12(b) | Gelen e-irsaliye, entegratör API'li → E1 (Orta'ya eklenirse) | Entegrasyon | +10–20 | +117 bin – +245 bin |
| KVA-13 | **+1 entegrasyon: L2 dosya** | Entegrasyon | +8–15 | **+94 bin – +183 bin** |
| KVA-13 | **+1 entegrasyon: L3 tek yönlü API** | Entegrasyon | +15–30 | **+175 bin – +367 bin** |
| KVA-13 | L4 çift yönlü senkron | Entegrasyon | +25–45 | +292 bin – +550 bin |
| KVA-13 | L0/L1 yeterli → Kapsamlı'dan L2/L3 düşer | Entegrasyon | −8 ile −30 | **−98 bin ile −351 bin** |
| — | Dış sistemlere açık API | Entegrasyon | +5–10 | +58 bin – +122 bin |
| KVA-25(b) | Offline şart → MOD-15 Orta'ya eklenir (Kapsamlı'da gerekmezse aynı tutar düşer) | Modül | ±12–25 | **±160 bin – ±359 bin** |
| KVA-19(c) | Lot/parti/sertifika takibi (kesişen etki) | Modül | +5–10 | +66 bin – +144 bin |
| KVA-10(b) | İki adımlı transfer Temel'de isteniyor | Modül | +4–6 | +53 bin – +86 bin |
| KVA-20(c) / (b) | Demirbaş tekil (Orta'ya) / miktarlı | Modül | +6–10 / +3–5 | +80–144 bin / +40–72 bin |
| KVA-20(a) | Demirbaş kapsam dışı → Kapsamlı'dan MOD-12 düşer | Modül | −6 ile −10 | −80 bin ile −144 bin |
| KVA-22(d) / (a) | Üçlü eşleştirme / talep-sipariş kaydı istenmiyor (MOD-11 düşer) | Modül | +8–15 / −8 ile −14 | +106–215 bin / −115 ile −186 bin |
| KVA-14(a) / (d) | Yalnız miktar (MOD-18 küçülür) / FIFO | Modül | −5 ile −10 / +5–8 | −72 ile −133 bin / +66–115 bin |
| KVA-15(c) | Hiyerarşik maliyet merkezi | Modül | +4–10 | +53 bin – +144 bin |
| KVA-21(c) | Kiralık kalıp/iskele takibi → EK-02 | Modül | +6–12 | +80 bin – +172 bin |
| KVA-03(d) | Taşeron hakediş kesintisi → EK-03 | Modül | +5–10 | +66 bin – +144 bin |
| KVA-26(d) | Dijital kantar → EK-04/X1 | Entegrasyon | +5–15 | +58 bin – +183 bin (kantar yoksa 0) |
| KVA-12 / 30 | OCR (irsaliye fotoğrafından alan okuma) | Modül | +8–15 | +106 bin – +215 bin + 3. taraf servis ücreti + KVKK (A5 M-13) |
| Teknik | Mağazadan indirilen yerel mobil uygulama | Modül | +8–15 | +106 bin – +215 bin + Google Play 25 USD tek sefer (≈1.267 TL), Apple 99 USD/yıl (≈5.019 TL) |
| KVA-06/07 | Tek birim / tedarikçi bazlı dönüşüm katsayısı | Modül | −2 ile −3 / +1–2 | −29 ile −40 bin / +13–29 bin |
| KVA-02(c) | Raf/bölge hiyerarşisi (Orta) | Modül | +3–5 | +40 bin – +72 bin |
| KVA-23(a) | Onay akışı istenmiyor (MOD-08b küçülür) | Modül | −4 ile −7 | −57 bin ile −93 bin |
| KVA-28(c) | Geçmiş hareket aktarımı: modül + veri temizliği | Modül + dışı | +2–4 / +5–7 | +27–57 bin / +53–74 bin |
| KVA-05(b) | İrsaliye birden fazla şantiyeye bölünüyor | Modül | +2–4 | +27 bin – +57 bin |
| KVA-29(b) | Yakıt/makine bazlı dağıtım | Modül | +3–5 | +40 bin – +72 bin |
| KVA-30(b)/(d) | "Belge bekleniyor" akışı / imza + konum + KVKK alanları | Modül | +1–2 / +2–4 | +13–29 bin / +27–57 bin |
| T-05 | Yerel sunucu (bulut yerine) | Modül dışı | +2–4 | +21 bin – +43 bin + sunucu donanımı + bakımda uzaktan destek artışı |
| A5 M-13 | Yurt dışı bulut → standart sözleşme süreci | Modül dışı | +1–2 | +11 bin – +21 bin (hukuki içerik müşteride) |
| KVA-02 | Her +3 lokasyon (eğitim, sayım desteği, pilot) | Modül dışı | +2–3 | +21 bin – +32 bin |
| KVA-24 | Kullanıcı sayısı | — | Eğitim için ≈ +1 AG / 10 kullanıcı | Özel yazılımda lisans maliyeti yok; **SaaS TCO'sunu doğrusal etkiler** (§7.3) |
| A5 X2 | Araç takip entegrasyonu (MVP dışı) | Entegrasyon | +5–10 | +58 bin – +122 bin |

**Kesişim uyarısı:** KVA-01 ile 11, KVA-14 ile 18 ve 03(d), KVA-12 ile OCR birlikte değerlendirilmelidir; aynı işi iki kez saymayın. Lot takibi (KVA-19) birden fazla modülü etkiler ve Temel'e bile eklenir.

---

## 13. Kaynaklar, varsayımlar ve açık konular

**Kullanılan A6 satırları:** Küme 1 (BizimHesap, MobilRut, Paraşüt referans), Küme 2 (Logo GO Wings PDF, Odoo), Küme 3 (KontrolJet, FieldApp, Gölge Şef), Küme 4 (Logo partner eğitim günü), Küme 5a/5b/5c (gün ücretleri, maaş türetimi, proje bantları), Küme 6 (bakım oranları, barındırma, alan adı, mağaza ücretleri), Küme 7 (donanım). URL ve erişim tarihleri (2026-11-30) A6 dosyasındadır.

**Bu çalışmada alınan `[TAHMİN]` kararları:**
- İç maliyet gün ücreti 7.000–10.000 TL
- Rayiç gün ücreti 12.000 TL
- AI çarpanları
- AI araç maliyeti 7.500 TL/ay
- Modül dışı kalemlerin senaryolara dağılımı
- SaaS geçiş bedeli 90 bin, ERP uyarlama bedeli 225 bin TL
- MobilRut'un 10 kullanıcı üstünde doğrusal fiyatlandığı
- FieldApp'in 10 yönetici üstünde 2 Premium paket gerektirdiği
- Barındırma bantları
- ROI örnek girdilerinin tamamı

**Açık konular:**
1. Kaynakların zayıf olduğu noktalar: [KAYNAKLI-ÖZET] olan maaş ve freelance verisi, KDV'si belirtilmemiş SaaS fiyatları, Odoo'daki EUR/USD çelişkisi, Logo WMS'in 2025 listesi olması. Bunlar teklif öncesinde yeniden kontrol edilmeli.
2. Hazır ürünlerin özellik açığı demo yapılmadan fiyatlanamaz.
3. Firmanın bütçe beklentisi bilinmiyor. Ön bant firmanın beklentisinin çok üstünde kalırsa doğru yanıt Model C (Faz 1) veya hazır ürün önerisidir.
4. AI ile üretilen kodun FSEK kapsamındaki hak durumu hukukçuya sorulmalı.
5. TL enflasyonu teklif geçerlilik süresini kısaltır. Teklifler **30 gün geçerli** olmalı; çok yıllık bakım için **TÜFE'ye endeksli** artış maddesi önerilir `[VARSAYIM]`.

