# B4 — Proje Riskleri, Kapsam Sınırları ve Teklif Öncesi Netleştirilecekler

Sarıpekmez İnşaat – Dijital Depo ve Malzeme Yönetimi · Keşif aşaması · Hazırlanma: 30 Kasım 2026

> **Kod açıklaması:** Metindeki A1–A8 kodları çalışma dosyalarına atıftır: A1 = Senaryo haritası (S/M/G/P/K/H), A2 = Saha görüşme paketi (soru ID'leri), A3 = Stok kontrol haritası (STK/H/Z), A4 = Veri modeli, kritik veri alanları (KVA), modül kataloğu (MOD/EK), A5 = Mevzuat ve entegrasyon haritası (M/D), A6 = Piyasa veri tabloları ve rakip matrisi, A7 = Fiyatlandırma modeli, A8 = Kalite denetimi. Ham dosyalar: `01_AGENT_CIKTILARI/`.


---

# A7 — Çıktı 9 (Taslak): Proje Riskleri, Kapsam Sınırları ve Teklif Öncesi Netleştirilecekler

**Hazırlayan:** A7 · **Tarih:** 2026-11-30 · **Durum:** Saha öncesi taslak. Firma hakkında hiçbir bilgi doğrulanmadı; riskler **olası** risklerdir `[VARSAYIM]`.
**Bağlantılar:** Fiyat etkileri → `A7_Cikti8_Fiyatlandirma_Modeli.md` §12 · KVA'lar → `A4_Kritik_Veri_Alanlari.md` · mevzuat → `A5_Mevzuat_Entegrasyon_Haritasi.md`

**Ölçek:**
- Olasılık / Etki: Y = Yüksek · O = Orta · D = Düşük
- Sorumlu: **G** = Geliştirici ekip · **M** = Müşteri · **G+M** = Ortak

---

## 1. Risk tablosu

| # | Kategori | Risk | Olasılık | Etki | Önleme / azaltma | Sorumlu |
|---|---|---|---|---|---|---|
| R01 | Kapsam kayması | Saha sonrası "bunu da ekleyelim" talepleri (satış, demirbaş, hakediş) sabit fiyatı aşındırır | Y | Y | Kapsam içi/dışı listesi sözleşme eki olur. Değişiklik talebi formu + Çıktı 8 §12 birim fiyatları (modül AG ≈ 13.300–14.400 TL). Fazlı teslim (Model C) | G+M |
| R02 | Kapsam kayması | KVA-01 "satış var" cevabı geç ortaya çıkar; EK-01 + E2 toplam **+0,34–0,62 M TL** | O | Y | KVA-01 ilk 15 dakikada sorulur. Cevap belirsizse teklifte opsiyonel kalem olarak ayrı fiyatlanır | G |
| R03 | Ticari | Ön bant firmanın bütçe beklentisinin çok üstünde kalır; görüşme kopar | Y | Y | Fazlı başlangıç (Faz 1: 0,85–1,10 M). Kurulum + abonelik (Model B). Dürüstçe hazır ürün önerisi; ilişki korunur | G |
| R04 | Ticari | TCO'da hazır ürün açıkça ucuz; müşteri fiyata odaklanır | Y | O | Değer argümanını sahada toplanan kanıta bağlayın (özellik açığı, kayıp tutarı). Gerekirse 2–3 ürün demosuyla açığı gösterin. Ürünleştirme modeli (Model D) | G |
| R05 | Ticari | Tahsilat riski: aşamalı ödemede gecikme, abonelikte erken çıkış | O | O | %30 peşin, kilometre taşına bağlı ödeme. Abonelikte 36 ay taahhüt + erken çıkış bedeli. Kaynak kodun teslimi son ödemeye bağlanır | G |
| R06 | Ticari | TL enflasyonu teklifi ve çok yıllık bakımı eritir | Y | O | Teklif geçerliliği 30 gün. Bakımda yıllık TÜFE endeksi. Uzun projede faz bazlı fiyat güncellemesi | G |
| R07 | Teknik | Mobil + offline senkron (MOD-15) beklenenden zor; çakışma ve veri kaybı | O | Y | Offline yalnız KVA-25 "şart" ise; kapsam mal kabul + çıkışla sınırlanır. Erken prototip, saha testi | G |
| R08 | Teknik | AI ile üretilen kodda güvenlik açığı, tutarsızlık, bakım borcu | O | Y | QA payı düşürülmedi (%15–20). Kod incelemesi, otomatik test, bağımlılık taraması. Mimari kararlar insan kontrolünde | G |
| R09 | Teknik | Performans/ölçek: kalem sayısı ve hareket hacmi bilinmiyor | D | O | Ölçek verisi P0 olarak sahada toplanır. Sayım ve raporlar gerçek hacimle test edilir | G |
| R10 | Entegrasyon | Muhasebe programının API'si yok, lisanslı (ör. Logo Objects) veya dokümantasyonu zayıf → L3 yapılamaz ya da pahalanır | Y | Y | Varsayılan L0 + L1. L2/L3 program ve sürüm görüldükten sonra opsiyonel faz. "API erişimi ve lisans müşteri sorumluluğundadır" maddesi (A5 §2) | G+M |
| R11 | Entegrasyon | Gelen e-irsaliye API'si entegratöre özgü; ücretli veya kapalı (D6) | O | O | E1 yalnız entegratör ve API teyidinden sonra. Kontör/API ücreti müşteriye ait | G+M |
| R12 | Entegrasyon | Malzeme/cari/proje kodları muhasebeyle tutarsız (M-09); eşleme yapılamaz | Y | O | Veri temizliği ayrı kalem (+3–8 AG). Eşleme tablosu müşteri onayıyla dondurulur | G+M |
| R13 | Veri kalitesi | Mükerrer malzeme kartı, birim karmaşası, eksik geçmiş kayıt → açılış stoku güvenilmez | Y | Y | Açılış sayımı zorunlu (sayım işgücü müşteride). Geçmiş hareket aktarımı varsayılan olarak kapsam dışı. Kart açma yetkisi | M (veri) / G (araç) |
| R14 | Veri kalitesi | Kayıtların gecikmeli girilmesi (büroda sonradan) stok doğruluğunu bozar | O | O | Gerçekleşme ≠ kayıt tarihi alanı ve gecikme raporu (A4 R3). Mobil kayıt. Sorumluluk ataması | M |
| R15 | Benimseme | Depo/şantiye çalışanları sistemi denetim aracı olarak görür, kullanmaz; kâğıt ve WhatsApp sürer | Y | Y | Pilot (1 depo + 1 şantiye), basit ekranlar, rol bazlı eğitim. Yönetim desteği ve "kayıtsız çıkış yok" kuralı müşteride. Paralel dönem sınırlı tutulur | M (kural) / G (kullanılabilirlik) |
| R16 | Benimseme | Teknoloji yatkınlığı düşük, telefon/cihaz yok | O | O | Kendi telefonla QR (H0), gerekirse H1/H2 donanım. Kısa ve görsel kılavuz | G+M |
| R17 | Operasyonel | Şantiyede internet yok veya zayıf | O | O | KVA-25 sahada ölçülür. Offline veya "büroda sonradan giriş" kuralı | G |
| R18 | Operasyonel | Tek kilit kişiye bağımlılık (müşteride depo sorumlusu, geliştiricide tek geliştirici) | O | Y | Müşteride yedek kullanıcı. Geliştiricide dokümantasyon, kod deposu, ikinci kişi bilgisi; gerekirse kaynak kod emaneti | G+M |
| R19 | Bakım sürdürülebilirliği | Küçük ekip bakımı sürdüremez (kapasite, ekipten ayrılma, şirketin kapanması) → müşteri sahipsiz kalır | O | Y | IP-2 (kaynak kod teslimi) veya IP-3 (emanet). Standart, yaygın teknoloji. Teknik doküman. Bakım SLA'sı gerçekçi (iş saati, yanıt süresi) | G |
| R20 | Bakım sürdürülebilirliği | Bakım ücreti düşük tutulur, destek talebi yüksek çıkar → zarar | O | O | Bakım kapsamı yazılı (hata, güvenlik, yedek). Yeni geliştirme değişiklik talebidir. Yıllık destek saati üst sınırı | G |
| R21 | Mevzuat | Transferde sevk irsaliyesi düzenlenmiyor (VUK 230/5, A5 M-05); yazılım bu pratiği görünür kılar | O | O | MOD-04a sevk irsaliyesi çıktısı. Durum müşteriye "mevzuat riski" olarak ölçülü dille not edilir; denetim tonu kullanılmaz | G (bilgi) / M (uygulama) |
| R22 | Mevzuat / İDİS | Firma İDİS kapsamında (yapı müteahhidi) ve 1 M TL e-irsaliye kuralına giriyor olabilir (D3, doğrulanamadı) → E2 kapsama girer (+0,18–0,31 M) | O | Y | Mali müşavir teyidi teklif öncesi. Demir için etiket/parti/sertifika alanları veri modelinde. İDİS'le doğrudan entegrasyon önerilmez | M (teyit) / G (kapsam) |
| R23 | Mevzuat / KVKK | Fotoğraf, imza, konum kişisel veri; yurt dışı bulutta md.9 standart sözleşme + 5 iş günü bildirim (A5 M-11, M-13) | O | O | Türkiye'de barındırma (varsayılan). Konum yalnız işlem anında; biyometrik veri yok. Aydınlatma metni müşteri sorumluluğu (teklifte yazılı) | G+M |
| R24 | Ticari / hukuki | AI ile üretilen kodun hak durumu ve 3. taraf lisansları belirsiz | D | O | Sözleşmede teslim edilen kod üzerindeki haklar açıkça tanımlanır. Açık kaynak lisans kontrolü. Hukukçu görüşü | G |
| R25 | Ticari | Ürünleştirme hedefi müşteri çıkarıyla çatışır (verinin veya süreç bilgisinin rakibe gitmesi kaygısı) | O | O | Veri ve firmaya özgü kurallar müşteride; ticari sır maddesi. Referans kullanımı yazılı izne bağlı | G |

**En kritik 5 risk (saha önceliği):** R01, R03, R10, R13, R15. → Sahada bütçe tepkisini, muhasebe programı ve sürümünü, mevcut veri durumunu ve kullanıcıların tutumunu mutlaka gözlemleyin.

---

## 2. Kapsam içi / kapsam dışı taslağı (Orta senaryo bazında; saha sonrası güncellenir)

### Kapsam İÇİ (teklif bedeline dahil)
- Çıktı 8 §2'deki senaryo modülleri (seçilen senaryoya göre)
- Saha sonrası analiz ve gereksinim dokümanı (kapsam dondurma)
- Excel şablonla kart ve açılış stoku aktarımı (L1); en fazla **N satır / 1 tur düzeltme** (N sahada belirlenir)
- Excel/CSV rapor dışa aktarımı (L0)
- Açılış sayımı **desteği**: plan, listeler, yükleme
- Rol bazlı eğitim: **en fazla X oturum**, Y lokasyon
- Kısa kullanım kılavuzu
- Pilot: 1 depo + 1 şantiye, paralel dönemde **2–4 hafta** yoğun destek
- Türkiye'de barındırma kurulumu, SSL, yedekleme
- 6 ay hata garantisi
- Kaynak kod teslimi (IP-2 seçilirse)

### Kapsam DIŞI (ayrı fiyatlanır veya müşteri sorumluluğundadır)
- **Satış/sevkiyat** (EK-01), **e-irsaliye düzenleme** (E2), **gelen e-irsaliye** (E1; Kapsamlı hariç), **muhasebe L2/L3/L4** (Kapsamlı hariç), kantar, araç takip, OCR, yerel mobil uygulama, dış API
- Kiralık ekipman takibi (EK-02), taşeron hakediş kesintisi (EK-03), FIFO değerleme, hakediş hesabı, bordro/puantaj
- Geçmiş hareketlerin aktarımı; kapsamlı veri temizliği (tekilleştirme belirli sınırın üstünde)
- **Müşteri sorumluluğundadır:**
  - Sayım işgücü
  - Malzeme kodlarının son onayı
  - Muhasebe programı API lisansı (ör. Logo Objects), entegratör API ve kontör ücretleri
  - KVKK aydınlatma metni ve VERBİS güncellemesi
  - Mali müşavir görüşleri
  - İnternet altyapısı
- Donanım (etiket yazıcı, el terminali, telefon) ve sarf malzemesi
- Bakım sözleşmesi dışındaki yeni geliştirmeler (değişiklik talebi)
- Muhasebe kaydı, vergi beyanı ve mevzuata uygunluk danışmanlığı

---

## 3. Teklif öncesi netleşecekler listesi

> **TEKLİF KURALI — Teklif yok:** KVA-01, KVA-02, KVA-11, KVA-13, KVA-24 veya karar verici ❌ ise. **Varsayımlı aralık teklif:** bu maddeler 🟡 ise veya diğer P0 KVA'lar ❌ ise, ama P0 KVA kapanması ≥ %80 ise. **Kesin teklif:** tüm P0 KVA'lar ✅ + mali müşavir teyidi.

Son sütundaki "teklif verilebilir mi" değerlendirmeleri bu kurala göre yazılmıştır.

| # | Konu | Neden kritik | Nereden / kimden | Teklif verilebilir mi (yoksa)? |
|---|---|---|---|---|
| N01 | **Karar verici** ve onay süreci (sahip, ortak, mali müşavir etkisi) | Teklifin muhatabı ve sunum biçimi | Sahip | ❌ → **Teklif yok** · 🟡 → varsayımlı aralık |
| N02 | **Bütçe beklentisi** (rakam ya da en azından tepki) ve peşin/aylık tercihi | Senaryo ve ticari model seçimi | Sahip, kapanışta | Evet (kural dışı); eksikse risk yüksek, seçenekli teklif |
| N03 | **Takvim:** istenen başlangıç ve canlıya geçiş, yoğun sezon kısıtları | Faz planı, kaynak | Sahip | Evet |
| N04 | **Kapsam:** P0 KVA'lar (özellikle 01, 02, 10, 11, 13, 14, 23, 24, 25, 28) | Efor ±%30–40 | Saha | KVA-01/02/11/13 ❌ → **Teklif yok** · 🟡 veya diğer P0 ❌ ama kapanma ≥ %80 → varsayımlı aralık · tümü ✅ + mali müşavir teyidi → kesin |
| N05 | Ölçek: lokasyon (KVA-02), kullanıcı (KVA-24), kalem sayısı, günlük hareket | Modül dışı efor, TCO | Saha | KVA-02/24 ❌ → **Teklif yok** · kalem sayısı / hareket eksik → varsayımlı aralık |
| N06 | **IP / kaynak kodu** tercihi (IP-1…IP-4) ve ürünleştirme niyeti (geliştirici iç kararı) | Fiyat ±%15–60 | Sahip + iç karar | Evet (varsayılan IP-2) |
| N07 | **Bakım beklentisi:** yanıt süresi, çalışma saatleri, hafta sonu, yerinde destek | Bakım oranı %15 mi %25+ mı (A6 K6) | Sahip | Evet (varsayılan iş saati) |
| N08 | **Veri aktarımı sorumluluğu:** kim temizler, kim onaylar, geçmiş hareket aktarılacak mı | Veri eforu 3–15 AG | Sahip + depo + muhasebe | Evet (sınırla) |
| N09 | **Kabul kriterleri:** hangi senaryolar çalışınca "teslim edildi" sayılır; UAT süresi | Son ödeme, anlaşmazlık önleme | Ortak | Evet (taslak) |
| N10 | **Ödeme planı:** kilometre taşları, avans, gecikme | Nakit akışı | Ortak | Evet |
| N11 | Muhasebe programı + sürümü + nerede kurulu (iç/dış müşavir) + API lisansı | Entegrasyon seviyesi | Muhasebe / mali müşavir | Kapsamlı için hayır |
| N12 | e-irsaliye/e-fatura mükellefiyeti, entegratör, İDİS durumu | E1/E2 kapsamı | Mali müşavir (A5 D1, D3) | Kapsamlı için hayır |
| N13 | Barındırma tercihi (Türkiye bulutu / yerel sunucu / yurt dışı) ve KVKK sorumlusu | Altyapı eforu, idari kalem | Sahip / BT | Evet (varsayılan TR bulut) |
| N14 | Daha önce denenip bırakılan yazılım ve bırakılma nedeni | Benimseme riski, beklenti | Sahip + kullanıcılar | Evet |
| N15 | Başarı kriteri ("6 ay sonra ne değişmiş olursa başarılı?") ve ROI baz verisi | Değer argümanı, kabul | Sahip | Evet |
| N16 | Hazır ürün değerlendirmesi: daha önce bakılan ürün var mı, demo istenir mi | TCO karşılaştırmasının dürüstlüğü | Sahip | Evet |


---

# A5 — Mevzuat, Muhasebe & Entegrasyon Haritası

Hazırlayan: A5 | Tarih: 2026-11-30 | Tüm URL'lerin erişim tarihi: **2026-11-30**
Kapsam notu: Sarıpekmez İnşaat hakkında hiçbir bilgi doğrulanmış değildir. Aşağıdaki "güncel durum" sütunları **mevzuat/piyasa** durumudur; firmaya uygulanıp uygulanmadığı sahada sorulacaktır. Bu belge hukuki/mali görüş değildir; kritik noktalar firmanın mali müşaviriyle teyit edilmelidir.

Etiketler: `[KAYNAKLI]` (URL Bölüm 4'te, numara ile) · `[KAYNAKLI-İKİNCİL]` (entegratör/blog kaynağı; resmi metin açılamadı) · `[SEKTÖR-GENEL]` · `[VARSAYIM]` · `[TAHMİN]`

---

## 1. Ana Tablo

| ID | Konu | Güncel durum (etiketli) | Sahada sorulacak | Kapsam/fiyat etkisi |
|---|---|---|---|---|
| M-01 | e-İrsaliye genel eşik | e-İrsaliye'nin dayanağı **509 Sıra No.lu VUK Genel Tebliği (güncel şekli)** ve 487 S.N. Tebliğ `[KAYNAKLI]` [K1]. e-Fatura'ya kayıtlı olup brüt satış hasılatı **10 milyon TL ve üzeri** olanlar kapsamda; **2025 hasılatı** eşiği aşanlar için son geçiş tarihi **1 Temmuz 2026**; eşik her yıl yeniden uygulanır (2026 hasılatı için → 1 Temmuz 2027) `[KAYNAKLI-İKİNCİL]` [K2][K3][K4][K5]. Erteleme bilgisi bulunamadı; bir kaynak "erteleme yok" diyor `[KAYNAKLI-İKİNCİL]` [K3]. | "Tedarikçilerden gelen irsaliyeler kâğıt mı, e-irsaliye mi? Siz e-irsaliye kesiyor musunuz? Hangi entegratör/portal?" — **son gelen 2–3 irsaliyeyi göster** | e-irsaliye mükellefiyse: transfer ve çıkışlarda yazılımın e-irsaliye üretmesi/entegratöre göndermesi gerekebilir → **Kapsamlı senaryo, +15–25 adam-gün** `[TAHMİN]`. Değilse kâğıt irsaliye çıktısı/fotoğrafı yeterli. |
| M-02 | Sektörel e-irsaliye zorunluluğu (ciro aranmaksızın) | Akaryakıt (EPDK), maden (Maden Kanunu kapsamı), şeker, **demir-çelik GTİP 72/73 üretim-ithalat-ihracat** (basit usul hariç), gübre, hal kayıt sistemi `[KAYNAKLI-İKİNCİL]` [K3][K4][K5]. Çimento/hazır beton/agrega için ayrı sektörel zorunluluk **bulunamadı**. | Firma maden/ocak (kum-çakıl-agrega) işletiyor mu? Demir ithal/ihraç ediyor mu? (Bölüm 1.2 "tedarik" hipoteziyle bağlantılı) | Ocak işletmesi veya demir ticareti varsa e-irsaliye eşikten bağımsız zorunlu olabilir → entegrasyon kapsam içine girer. |
| M-03 | **İDİS (İnşaat Demiri İzleme Sistemi)** | İDİS Uygulama Genel Tebliği (RG 16.03.2023/32134): kapsamda üretici, ithalatçı, toptancı, bayi, tüccar **ve 4708 s. Kanun kapsamındaki yapı müteahhitleri**; müteahhitlerin 1.1.2024'ten önce İDİS'e geçmesi zorunlu; alış/teslim bilgileri sisteme girilir, kullanım etiket okutularak kaydedilir `[KAYNAKLI]` [K6][K7]. İDİS mükelleflerinden brüt satış hasılatı 2024+ dönemde **1 milyon TL ve üzeri olanların e-irsaliye (ve e-fatura) zorunluluğu** bildiriliyor `[KAYNAKLI-İKİNCİL]` [K3][K4][K8]. Müteahhitlerin bu 1 milyon TL e-irsaliye kuralına girip girmediği **doğrulanamadı**. | "Demir alımlarında İDİS'e giriş/etiket okutma kim yapıyor? Demir satışı/devri yapıyor musunuz?" → mali müşavire e-irsaliye mükellefiyetini teyit ettir. | Demir için **etiket/bağ no, parti, sertifika** alanları veri modeline girmeli (A3 izlenebilirlik). İDİS ile doğrudan entegrasyon **önerilmez** (kamu sistemi, API bilgisi yok) — yalnızca alan tutma `[VARSAYIM]`. |
| M-04 | e-Fatura / e-Arşiv | Genel e-fatura eşiği: brüt satış hasılatı **3 milyon TL** (2025 hasılatı → 1 Temmuz 2026 geçiş) `[KAYNAKLI-İKİNCİL]` [K9][K10]. **Gayrimenkul/motorlu taşıt alım-satım, kiralama, inşa, imal** ile uğraşanlar için **500 bin TL** `[KAYNAKLI-İKİNCİL]` [K9]. 1 Ocak 2026'dan itibaren bilanço esasına göre defter tutanlar tutar sınırı olmaksızın e-Arşiv/e-Fatura düzenler; basit usul/işletme esasında vergiler dahil 3.000 TL'ye kadar kâğıt fatura 31.12.2026'ya kadar `[KAYNAKLI-İKİNCİL]` [K9][K2]. Son değişiklik tebliği olarak 573 S.N. (RG 12.11.2024) doğrulandı `[KAYNAKLI]` [K11]; 2025–2026 tarihli yeni değişiklik tebliği **resmi kaynaktan doğrulanamadı**. | "Faturalarınız e-fatura mı? Gelen alış faturaları nereye düşüyor (entegratör, muhasebe programı, mali müşavir)?" | Faturalar zaten elektronik ise üçlü eşleştirme (M-07) için fatura verisi **otomatik çekilebilir** (UBL-TR XML) → veri girişi azalır. İnşaat firmasının pratikte e-fatura mükellefi olması kuvvetle muhtemel `[VARSAYIM]`. |
| M-05 | Şantiyeler/depolar arası transferde irsaliye | **VUK 230/5**: Malın bir mükellefin birden çok işyeri veya şubesi arasında taşınmasında gönderen sevk irsaliyesi düzenler `[KAYNAKLI]` [K12][K13]. GİB özelgesi (B.07.1.GİB.4.34.19.02-019.01-117): **şirket merkezinden şantiyelere ve şantiyelerden merkeze taşınan inşaat malzemeleri için sevk irsaliyesi düzenlenmesi gerekir** `[KAYNAKLI]` [K14]. e-irsaliye mükellefi ise kendi depo/şubelerine sevkte **kendine e-irsaliye** düzenlenir (özelge 64597866-105[230]-E.22294, 22.10.2018) `[KAYNAKLI]` [K13]. Mal satıcının kendi aracıyla taşınması da VUK 230 kapsamında sevk irsaliyesi gerektirir `[KAYNAKLI]` [K12]. Ücretli taşıyıcı ise taşıma irsaliyesi düzenler `[KAYNAKLI]` [K12]. | "Merkez depodan şantiyeye kendi aracınızla mal götürürken irsaliye kesiyor musunuz? Kâğıt mı, e-irsaliye mi? Şantiye → şantiye transferinde?" — **bir transfer belgesi göster** | Transfer modülü **irsaliye üretmeli** (en az yazdırılabilir sevk irsaliyesi; e-irsaliye mükellefiyse entegratöre gönderim). Uygulanmıyorsa → müşteriye **mevzuat riski** olarak not edilir (satış argümanı, ama denetim tonu kullanılmamalı). |
| M-06 | Gelen e-irsaliyelerin otomatik çekilmesi | e-irsaliye UBL-TR **DespatchAdvice** XML formatındadır; yanıtı **ReceiptAdvice** (İrsaliye Yanıtı) `[KAYNAKLI]` [K15][K16]. Düzenleme/alma yalnızca **GİB portal, özel entegratör veya doğrudan entegrasyon** ile yapılır `[KAYNAKLI-İKİNCİL]` [K17]. Gelen belgeyi listeleme/çekme API'leri **entegratöre özgüdür**, standart bir uç nokta yok `[SEKTÖR-GENEL]`. GİB portalı (manuel) için API yoktur `[VARSAYIM]`. | "Hangi entegratörü kullanıyorsunuz (Logo, Mikro/Paraşüt, Uyumsoft, İzibiz, Sovos, BirFatura, Luca vb.)? Gelen e-irsaliyeyi kim, nerede onaylıyor (mal kabulde mi, muhasebede mi)?" | Entegratör API'si varsa: gelen irsaliye → mal kabul taslağı otomatik oluşur, **+10–20 adam-gün** `[TAHMİN]` + entegratör API/kontör ücreti (müşteri tarafı). Mal kabulde **kabul/kısmi kabul/red** yanıtı (ReceiptAdvice) üretmek ayrı iş, +5–10 adam-gün `[TAHMİN]`. |
| M-07 | Üçlü eşleştirme (sipariş–irsaliye–fatura) | Ön muhasebe ürünlerinde stok düşümü irsaliyeye, borç faturaya bağlanır (ör. Paraşüt'te irsaliyeli faturada stok irsaliye ile çıkar) `[KAYNAKLI]` [K18]. Üçlü eşleştirme KOBİ'de çoğunlukla manuel yapılır `[SEKTÖR-GENEL]`. | "Fatura gelince irsaliye ile kim, nasıl karşılaştırıyor? Sipariş yazılı mı? Son ayda miktar/fiyat farkı yaşandı mı — örnek göster." | Sipariş modülü yoksa **ikili eşleştirme** (irsaliye–fatura) yeterli olabilir. Tam üçlü eşleştirme + tolerans kuralları **+8–15 adam-gün** `[TAHMİN]`; satın alma modülüne bağımlı. |
| M-08 | Fiyat farkı, kısmi teslim, iade faturası | Fiyat farkı/iade belgeleri muhasebede ayrı fatura türleri olarak işlenir `[SEKTÖR-GENEL]`. Tedarikçiye iade fiziksel çıkış olduğundan **sevk irsaliyesi** gerektirir (VUK 230 genel kuralı) `[VARSAYIM]` (özel kaynakla teyit edilmedi). | "Tedarikçiye mal iadesi nasıl belgeleniyor (iade faturası + irsaliye)? Fiyat farkı faturası geliyor mu? Kısmi teslimde sipariş nasıl kapanıyor?" | İade/fiyat farkı **stok miktarını mı, yalnız değeri mi** etkiliyor kararı veri modelini değiştirir (A4). Değer takibi yoksa yalnız miktar iadesi yeterli. |
| M-09 | Maliyet merkezi / proje maliyeti | Muhasebe programlarında masraf/proje merkezi kavramı yaygındır `[SEKTÖR-GENEL]`. | "Malzeme hangi şantiye/projeye maliyet yazılıyor; muhasebede proje kodu var mı? Aynı kodları kullanabilir miyiz?" | Proje kodu muhasebeyle **aynı olmalı** (eşleme tablosu) → entegrasyonun ön koşulu. Kodlar tutarsızsa veri temizliği işi **+3–8 adam-gün** `[TAHMİN]`. |
| M-10 | Muhasebe nerede yürütülüyor | Bilinmiyor. | "Muhasebe iç bünyede mi, dış mali müşavirde mi? Program adı ve sürümü? Bulut mu, yerel sunucu mu? Lisansı kim yönetiyor?" — **ekran görüntüsü/rapor örneği iste** | Dış müşavir + masaüstü program → API pratikte zor; **Excel/dosya seviyesi** gerçekçi. İç bünye + Tiger/Netsis/Mikro → API mümkün (Bölüm 2–3). |
| M-11 | KVKK: kullanıcı, fotoğraf, imza, konum | Kullanıcı hesabı, işlem logu, teslim alan kişinin adı/imzası, belge/malzeme fotoğrafı (yüz/plaka içerebilir) ve cihaz konumu **kişisel veridir** `[SEKTÖR-GENEL]`. Çalışan konum takibi için meşru amaç, ölçülülük ve önceden aydınlatma gerekir; işçi-işveren ilişkisinde açık rızanın geçerliliği tartışmalıdır `[KAYNAKLI-İKİNCİL]` [K19]. **Biyometrik veri** (parmak izi vb.) ile mesai takibi Kurul tarafından sorunlu görülmektedir `[KAYNAKLI-İKİNCİL]` [K19]. | "Teslimde imza alınıyor mu? Fotoğraf çekmek sorun mu? Konum kaydı istiyor musunuz (hangi amaçla)? Şirketin KVKK aydınlatma metni/sorumlusu var mı?" | **Islak imza görüntüsü yerine** "kim teslim aldı + zaman damgası + kullanıcı girişi" yeterli olabilir. Konum: yalnız **işlem anında** (sürekli takip değil) önerilir `[VARSAYIM]`. Biyometrik imza/parmak izi kapsam dışı. Rol bazlı erişim, log, saklama/imha süresi alanları gerekir (+2–4 adam-gün `[TAHMİN]`). |
| M-12 | VERBİS | İstisna: **yıllık çalışan sayısı 50'den az VE yıllık mali bilanço toplamı 100 milyon TL'den az** olanlar (2018/87, 2023/1154 ve 2025/1572 ile değişik); ana faaliyeti özel nitelikli veri işleme olanlar için ek koşul; bilanço esasında defter tutmayanlarda yalnız çalışan sayısı esas (2025/2393, 25.12.2025) `[KAYNAKLI-İKİNCİL]` [K20][K21]. | (Yalnız sahibe, kısa) "VERBİS kaydınız var mı?" | Yazılım kapsamını doğrudan değiştirmez; yeni bir işleme amacı (fotoğraf/konum) eklenirse firmanın envanter/aydınlatma güncellemesi gerekir → **müşteri sorumluluğu**, teklifte belirtilir. |
| M-13 | Yurt dışı aktarım / bulut barındırma | KVKK md.9, **7499 s. Kanun** ile değişti (RG 12.03.2024, yürürlük **1.6.2024**). Sıra: yeterlilik kararı → uygun güvenceler (standart sözleşme, BCR, taahhütname) → arızi istisnalar. Standart sözleşme metinleri (Kurul 04.06.2024, 2024/959; 4 tip); imzadan itibaren **5 iş günü içinde Kurum'a bildirim** zorunlu; Yönetmelik 10.07.2024; Rehber 02.01.2025 `[KAYNAKLI-İKİNCİL]` [K22][K23][K24]. Türkiye'nin yeterlilik kararı verdiği ülke **bulunamadı/doğrulanamadı**. | "Verinin nerede tutulmasını istersiniz: kendi sunucunuz, Türkiye'de bulut, yurt dışı bulut (AWS/Azure/Google)? Bilgi işlem/sistem sorumlunuz var mı?" | **Türkiye'de barındırma** → md.9 yükümlülüğü yok, en basit. Yurt dışı bulut (yazılım firması = veri işleyen) → standart sözleşme (Tip 2) imza + 5 iş günü bildirim; **teklife hukuki/idari kalem olarak** eklenir. Yerel sunucu → kurulum/bakım/yedekleme eforu ve uzaktan destek artar. Mobil push/e-posta servisleri de aktarım sayılabilir `[VARSAYIM]`. |
| M-14 | Kantar / tartı fişi | Dökme malzemede (agrega, kum, demir) kantar fişi yaygın teslim belgesidir `[SEKTÖR-GENEL]`. Kantar yazılımı + e-irsaliye entegrasyonuna dair genel bir standart **bulunamadı** — ürüne özgü `[KAYNAKLI-İKİNCİL]` (arama sonucu yok). | "Kendi kantarınız var mı? Kantar yazılımı/marka? Fiş dijital mi (PDF/Excel/veritabanı) yoksa yalnız kâğıt mı? Tedarikçi kantar fişi ile irsaliye tonajı farkı oluyor mu?" | Kendi kantarı + dijital çıktı → **dosya/veritabanı entegrasyonu 5–15 adam-gün** `[TAHMİN]`. Yoksa kantar fişi yalnız **fotoğraf + tonaj alanı** olarak girilir (efor ~0). Tonaj farkı raporu ROI kalemi. |
| M-15 | Hazır beton irsaliyesi | Hazır beton depoya girmeden şantiyeye doğrudan teslim edilir `[SEKTÖR-GENEL]`; tedarikçi irsaliyesi (çoğunlukla e-irsaliye, büyük santraller 10M TL eşiğini aşar `[VARSAYIM]`) ile m³ ve sınıf (C25/C30 vb.) gelir. | "Beton irsaliyeleri kime geliyor, şantiyede kim imzalıyor? m³ farkı/geri dönen beton nasıl kaydediliyor?" | Stoka girmeyen **doğrudan sarf** hareket tipi gerekli (A3/A4). Gelen e-irsaliye çekimi (M-06) varsa beton otomatik gelir. |
| M-16 | Araç takip (GPS) | Filo takip sağlayıcılarının çoğu REST API/rapor dışa aktarımı sunar `[SEKTÖR-GENEL]` (ürün bazında doğrulanmadı). Konum verisi KVKK hassasiyeti taşır (M-11). | "Araçlarda takip cihazı var mı, sağlayıcı kim? Transfer sevkiyatlarının araç–irsaliye eşlemesi isteniyor mu?" | Düşük öncelik (P2). Salt okuma (sevkiyat zamanı/güzergâh doğrulama) **5–10 adam-gün** `[TAHMİN]`. MVP dışı önerilir. |
| M-17 | Banka / ödeme | Stok kapsamını etkilemez `[VARSAYIM]`. | Sorulmaz (zaman kalırsa). | Kapsam dışı. |
| M-18 | e-irsaliye usulsüzlük cezası | 2026 için belge başına 17.000 TL, belge türü başına yıllık üst sınır 17.000.000 TL (VUK 353) `[KAYNAKLI-İKİNCİL]` [K4] (tek kaynak). | Sorulmaz; teklif/sunumda risk argümanı olarak kullanılabilir (ölçülü dille). | Satış/değer argümanı; kapsam etkisi yok. |

---

## 2. Muhasebe / ERP Yazılımları

| Yazılım | Üretici | Stok modülü | Entegrasyon yolu (API / dosya / Excel) | Kaynak URL | Not |
|---|---|---|---|---|---|
| Logo Tiger 3 / Tiger Enterprise 3 | Logo Yazılım | Var `[SEKTÖR-GENEL]` | **API**: Logo REST Service (Logo Objects altyapısı; **Logo Objects lisansı gerekir**); JSON, token. Ayrıca Logo Objects (COM), Excel/XML aktarım `[KAYNAKLI]` | [K25] [K26] | REST Service uyumluluk listesinde Tiger 3 ve Tiger Enterprise 3 var. Lisans maliyeti müşteriye ait. |
| Logo Go 3 / Go Wings | Logo Yazılım | Var `[SEKTÖR-GENEL]` | REST Service resmi uyumluluk listesinde Go 3 açıkça yok; Logo App içinden REST çalıştırma ifadesi var → **doğrulanamadı**. Excel/XML aktarım `[KAYNAKLI]` | [K25] | Go Plus uyumsuz listede. Sahada sürüm sorulmalı. |
| Logo İşbaşı | Logo Yazılım (bulut ön muhasebe) | Var (stok takibi) `[KAYNAKLI]` | Resmi kamuya açık API dokümanı **bulunamadı**; 3. taraf entegratörler (e-ticaret) bağlanıyor → erişim başvuru ile `[KAYNAKLI-İKİNCİL]` | [K27] [K28] | Küçük işletme ürünü; irsaliye/depo derinliği sınırlı olabilir `[VARSAYIM]`. |
| Logo Netsis 3 (Standard/Enterprise) | Logo Yazılım (Netsis, Logo bünyesinde) | Var `[SEKTÖR-GENEL]` | **NetOpenX** (COM) ve NetOpenX REST yardım dokümanı mevcut; Netsis 3 için güncel REST kapsamı **doğrulanamadı** `[KAYNAKLI]` | [K29] [K30] | Kurumsal/yerel kurulum ağırlıklı. |
| Mikro Run / Jump / Fly | Mikro Yazılım (Mikro Grup) | Var `[SEKTÖR-GENEL]` | Resmi API dokümanı **bulunamadı**; 3. taraf entegratörler stok/sipariş/fatura aktarımı yapıyor → API/servis erişimi mevcut ama başvuruya bağlı `[KAYNAKLI-İKİNCİL]`. Excel aktarım `[SEKTÖR-GENEL]` | [K31] [K32] | Run: küçük, Jump: orta, Fly: büyük işletme `[KAYNAKLI-İKİNCİL]` [K32]. |
| Paraşüt | Paraşüt (2019'dan beri Mikro/Zirve – Mikro Grup bünyesinde) | Var (stok, depo, irsaliye; stok düşümü irsaliyeye bağlı) | **API v4** (REST, OAuth2 Authorization Code); devhub.parasut.com; erişim **başvuru ile**; stok/irsaliye uç noktaları bu çalışmada doğrulanamadı `[KAYNAKLI]` | [K33] [K18] [K34] | e-irsaliye için Paraşüt veya Mikro üzerinden e-fatura kullanımı koşulu `[KAYNAKLI-İKİNCİL]`. |
| Bizim Hesap | BizimHesap | Var (ürün listesi) `[KAYNAKLI]` | **API**: kamuya açık entegrasyon dokümanı (fatura/sipariş ekleme, ürün listesi); API anahtarı; stok hareketi uç noktası doğrulanamadı `[KAYNAKLI]` | [K35] | Hafif ön muhasebe. |
| Luca | TÜRMOB / Luca | Var `[SEKTÖR-GENEL]` | API/entegrasyon erişimi **başvuru ile**; bir entegratör için Luca'nın yıllık **1.000 TL + KDV** entegrasyon ücreti alındığı bildiriliyor (tarih belirsiz, referans) `[KAYNAKLI-İKİNCİL]` | [K36] [K37] | **Mali müşavirlerde çok yaygın** `[SEKTÖR-GENEL]` → dış müşavir senaryosunda olası hedef. |
| Zirve | Zirve Bilgisayar (Mikro Grup ile aynı yatırımcı grubu) | Var `[SEKTÖR-GENEL]` | Resmi API dokümanı bulunamadı; 3. taraf satış/fatura aktarımı var `[KAYNAKLI-İKİNCİL]`. Excel aktarım `[SEKTÖR-GENEL]` | [K38] | Mali müşavir yazılımı olarak yaygın `[SEKTÖR-GENEL]`. |
| ETA (ETA:SQL / ETA:V8) | ETA Bilgisayar | Var `[SEKTÖR-GENEL]` | Resmi API bulunamadı; e-ticaret entegratörü **veritabanında saklı yordam (SQL)** ile bağlanıyor `[KAYNAKLI-İKİNCİL]` | [K39] | Doğrudan DB entegrasyonu = kırılgan, sürüm bağımlı. |
| Nebim (V3) | Nebim | Var (perakende/hazır giyim odaklı) `[SEKTÖR-GENEL]` | Bu çalışmada araştırılmadı/doğrulanamadı | — | İnşaat firmasında olasılığı düşük `[VARSAYIM]`. |

**Genel çıkarım:** Türkiye'de KOBİ muhasebe yazılımlarının çoğunda API erişimi **başvuru/lisans koşuluna** bağlı ve uç nokta kapsamı (özellikle stok hareketi, irsaliye) ürüne göre değişiyor `[KAYNAKLI-İKİNCİL]`. Bu nedenle teklifte entegrasyon **ayrı, opsiyonel kalem** olarak ve "erişim/lisans müşteri sorumluluğundadır" koşuluyla yer almalı `[VARSAYIM]`.

---

## 3. Entegrasyon Seviyeleri

| Seviye | Ne yapılır | Tahmini efor (adam-gün) `[TAHMİN]` + mantık | Ön koşul |
|---|---|---|---|
| L0 – Rapor/Excel dışa aktarım | Sistemden stok, hareket, şantiye maliyet raporlarını Excel/CSV olarak indirme; muhasebeci elle işler | **2–4** — genel rapor altyapısına ek; 3–5 standart rapor şablonu | Yok |
| L1 – Excel içe aktarım (tek seferlik/periyodik) | Muhasebeden malzeme kartları, cari (tedarikçi), proje kodları ve açılış stokunun Excel şablonla yüklenmesi | **3–6** — şablon + doğrulama + hata raporu; veri temizliği hariç | Muhasebeden dışa aktarım yapılabilmesi; kod tutarlılığı (M-09) |
| L2 – Dosya entegrasyonu | Muhasebe programının **kendi içe aktarım formatında** (XML/Excel şablon) periyodik dosya üretimi (ör. stok fişleri, irsaliyeler); muhasebeci programına içe alır | **8–15** — format çözümleme, eşleme tablosu (malzeme/cari/proje kodları), mükerrer kontrol, test turu | Hedef program/sürüm bilinmeli; örnek içe aktarım dosyası; kod eşlemesi |
| L3 – Tek yönlü API | Hareketlerin (giriş/çıkış/transfer) API ile muhasebe programına otomatik yazılması | **15–30** — kimlik doğrulama, hata/yeniden deneme kuyruğu, eşleme, log, test ortamı; ürün dokümantasyonu zayıfsa üst bant | API lisansı (ör. Logo Objects), test şirketi/veritabanı, müşteri BT erişimi, ürünün ilgili uç noktayı sunması |
| L4 – Çift yönlü senkron | Kartların (malzeme, cari, proje) muhasebeden çekilmesi + hareketlerin geri yazılması; çakışma kuralları | **25–45** — L3 + master veri senkronu, çakışma çözümü, iki sistemde tek kaynak kuralı | L3 ön koşulları + "hangi veri hangi sistemde ana kaynak" kararı |
| E1 – Gelen e-irsaliye çekme | Entegratör API'sinden gelen e-irsaliyeleri (UBL-TR XML) çekip mal kabul taslağı oluşturma | **10–20** — XML ayrıştırma, tedarikçi/malzeme eşleme (en zor kısım: tedarikçi ürün adı ≠ firma malzeme kodu), görüntüleme | Entegratörün API sunması + müşteri API kullanıcı/ücreti |
| E2 – e-İrsaliye düzenleme / yanıt | Transfer/çıkışta e-irsaliye oluşturup entegratöre gönderme; gelen irsaliyeye kabul/red yanıtı (ReceiptAdvice) | **15–25** (yanıt dahil) — UBL-TR üretimi, numaralama, iptal/hata akışları, GİB test ortamı | Firmanın e-irsaliye mükellefi olması; entegratör sözleşmesi; kontör maliyeti müşteriye |
| X1 – Kantar | Kantar yazılımından tonaj/plaka/fiş no çekme (dosya veya DB) | **5–15** — dosya izleme basit, seri port/DB bağlantısı karmaşık | Kantar yazılımının dijital çıktısı |
| X2 – Araç takip | GPS sağlayıcı API'sinden sevkiyat zaman/güzergâh okuma | **5–10** — salt okuma | Sağlayıcı API'si + KVKK aydınlatma |

Efor mantığı (genel): Aralıklar, tek bir orta deneyimli geliştiricinin yapay zekâ destekli çalışmadığı varsayımıyla ve test + dokümantasyon payı (%20–30) dahil verilmiştir; alt bant iyi dokümante API ve temiz kod eşlemesi, üst bant zayıf dokümantasyon ve veri temizliği gerektiren durumdur `[TAHMİN]`. Günlük ücret ve fiyat A7'ye aittir.

**Önerilen yaklaşım** `[VARSAYIM]`: MVP'de **L0 + L1** (zorunlu, düşük risk); muhasebe programı ve sürümü sahada netleşince **L2 veya L3** opsiyonel faz; e-irsaliye (E1/E2) yalnız firmanın mükellefiyeti ve entegratörü doğrulanırsa.

---

## 4. Kaynak Listesi (erişim tarihi: 2026-11-30)

| No | Kaynak | URL |
|---|---|---|
| K1 | GİB e-Belge – e-İrsaliye mevzuat sayfası (509 S.N. güncel şekli, 487 S.N.) | https://ebelge.gib.gov.tr/eirsaliyemevzuat.html |
| K2 | Sovos – 2026 E-Dönüşüm Takvimi (5.5.2026) | https://sovos.com/tr/blog/kdv/sirketler-icin-2026-e-donusum-takvimi-ve-zorunluluklar/ |
| K3 | BirFatura – Kimlere e-irsaliye zorunluluğu (güncelleme 16.10.2026) | https://birfatura.com/kimlere-e-irsaliye-zorunlulugu-getirildi/ |
| K4 | MDP Group – Kimler e-irsaliye mükellefidir (güncelleme 18.09.2026) | https://mdpgroup.com/blog/kimler-e-irsaliye-mukellefidir/ |
| K5 | MAP – e-İrsaliye Zorunluluğu 2026 (güncelleme 27.10.2026) | https://www.map.com.tr/tr/e-irsaliye-zorunlulugu-2026-tedarik-zinciri-rehberi/ |
| K6 | Alomaliye – İDİS Uygulama Genel Tebliği (RG 16.03.2023/32134) | https://www.alomaliye.com/2023/03/16/insaat-demiri-izleme-sistemi-uygulama-genel-tebligi/ |
| K7 | Alomaliye – Demir-çelik sektöründe dikkat edilecek hususlar (30.01.2024) | https://www.alomaliye.com/2024/01/30/demir-celik-sektorunde-dikkat-edilmesi-gereken-hususlar/ |
| K8 | TÜRMOB RG arşivi – İDİS tebliği PDF | https://www.turmob.org.tr/arsiv/mbs/resmigazete/32134-32134-1.pdf |
| K9 | Paraşüt – e-Fatura geçiş zorunluluğu şartları (güncelleme 30.07.2026) | https://www.parasut.com/blog/e-fatura-gecis-zorunlulugu-sartlari |
| K10 | Sovos – 2025'te e-Arşiv ve e-Fatura zorunluluğu | https://sovos.com/tr/blog/kdv/2025te-e-arsiv-ve-e-fatura-zorunlulugu-nasil-degisti/ |
| K11 | TÜRMOB RG arşivi – 573 S.N. VUK Genel Tebliği (RG 12.11.2024/32720) | https://turmob.org.tr/arsiv/mbs/resmigazete/32720-1.pdf |
| K12 | GİB özelge (VUK 230/1-5 genel kural, kendi aracıyla taşıma) | https://gib.gov.tr/node/90168/pdf |
| K13 | MuhasebeNews – Depo/şube arası transferde e-irsaliye (15.10.2025; özelge 22.10.2018) | https://www.muhasebenews.com/?p=164753 |
| K14 | Lexpera – GİB özelgesi B.07.1.GİB.4.34.19.02-019.01-117 (merkez↔şantiye sevk irsaliyesi) | https://www.lexpera.com.tr/mevzuat/ozelgeler/b-07-1-gib-4-34-19-02-019-01-117-sayili-ozelge-1 |
| K15 | Logo – e-İrsaliye Uygulaması dokümanı | https://docs.logo.com.tr/download/attachments/50679918/E-irsaliye_Uygulamasi.pdf?api=v2 |
| K16 | Alomaliye – e-İrsaliye uygulama kılavuzu (taslak, 2018) | https://www.alomaliye.com/wp-content/uploads/2018/08/e-irsaliye-uygulama-kilavuzu-taslak.pdf |
| K17 | Ziraat Bankası Z-Dönüşüm – e-İrsaliye | https://www.ziraatbank.com.tr/z-donusum/e-donusum/e-irsaliye |
| K18 | Paraşüt Kılavuz – İrsaliyeler ile gelen değişiklikler | https://www.parasut.com/kullanim-kilavuzu/irsaliyeler-ile-gelen-degisiklikler-hakkinda |
| K19 | Hukuki Haber – İşyerinde kamera ve konum takibi | https://www.hukukihaber.net/isyerinde-kamera-ve-konum-takibi-kvkkya-aykiri-mi-kurul-kararlari-ne-diyor |
| K20 | Alomaliye – 2025/1572 sayılı Kurul kararının uygulama esasları (13.01.2026) | https://www.alomaliye.com/2026/01/13/kisisel-verileri-koruma-kurulunun-2025-1572-sayili-kararinin-uygulama-esaslari/ |
| K21 | KVKK – Kamuoyu Duyurusu (VERBİS) | https://kvkk.gov.tr/Icerik/8388/KAMUOYU-DUYURUSU |
| K22 | KVKK – Standart Sözleşmeler ve BCR dokümanları duyurusu | https://www.kvkk.gov.tr/Icerik/7938/Standart-Sozlesmeler-ve-Baglayici-Sirket-Kurallarina-Iliskin-Dokumanlar-Hakkinda-Kamuoyu-Duyurusu |
| K23 | KVKK – Standart Sözleşme Bildirim Modülü duyurusu | https://www.kvkk.gov.tr/Icerik/8043/Standart-Sozlesme-Bildirim-Modulu-Hakkinda-Kamuoyu-Duyurusu |
| K24 | KVKK – Yurt dışına aktarımda standart sözleşmelerde dikkat edilecek hususlar | https://www.kvkk.gov.tr/Icerik/8170/Yurt-Disina-Kisisel-Veri-Aktariminda-Kullanilacak-Standart-Sozlesmelerde-Dikkat-Edilmesi-Gereken-Hususlara-Iliskin-Kamuoyu-Duyurusu |
| K25 | Logo Docs – Logo REST Services | https://docs.logo.com.tr/public/wua/windows-platform-dependent-customization-tool/logo-rest-services |
| K26 | Logo Docs – REST v2.0 beta, Malzeme (items) | https://docs.logo.com.tr/public/jua/entegrasyon-arayuezleri/j-platform-rest/j-platform-rest-v2-0-beta/malzeme-items |
| K27 | Logo – Logo İşbaşı ürün sayfası | https://www.logo.com.tr/product/logo-isbasi |
| K28 | Zunapro – Logo entegrasyonu (3. taraf) | https://www.zunapro.com/turkey/tr/entegrasyon/logo |
| K29 | Logo Docs – NetOpenX REST yardım sayfası (PDF) | https://docs.logo.com.tr/public/nua/files/2326566/2326635/1/1466578022207/NetOpenXRestHelpPage.pdf |
| K30 | Logo – Netsis 3 Enterprise ürün sayfası | https://logo.com.tr/en/product/logo-netsis-3-enterprise |
| K31 | Zunapro – Mikro entegrasyonu (3. taraf) | https://www.zunapro.com/turkey/tr/entegrasyon/mikro |
| K32 | Kobitime – Mikro Yazılım | https://kobitime.com/mikro-yazilim/ |
| K33 | Paraşüt DevHub (API v4, OAuth2) | https://devhub.parasut.com/ |
| K34 | Webrazzi – Paraşüt'ün Mikro ve Zirve tarafından satın alınması (2019) | https://webrazzi.com/en/2019/05/29/parasut-got-acquired-by-mikro-and-zirve-funded-by-turkven-and-earlybird-speculation/ |
| K35 | Bizim Hesap API dokümanı | https://apidocs.bizimhesap.com/ |
| K36 | Faturaport – Luca entegrasyonu eklendi | https://faturaport.com/blog/e-donusum/faturaport-a-luca-entegrasyonu-eklendi |
| K37 | Zunapro – Luca entegrasyonu | https://www.zunapro.com/turkey/tr/entegrasyon/luca |
| K38 | Zunapro – Zirve entegrasyonu | https://www.zunapro.com/turkey/tr/entegrasyon/zirve |
| K39 | Ticimax – ETA entegrasyon prosedür dokümanı | https://static.ticimax.com/dokumanlar/ticimaxetaprosedurdokuman.pdf |

Not: K6, K9, K12–K14, K19–K24, K36–K39'un bir kısmı arama motoru özeti üzerinden değerlendirildi; KVKK sayfaları (kvkk.gov.tr) doğrudan açılmaya çalışıldığında **sertifika hatası** verdi. faturaport.com sayfaları 403 döndü.

---

## 5. Doğrulanamayanlar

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

