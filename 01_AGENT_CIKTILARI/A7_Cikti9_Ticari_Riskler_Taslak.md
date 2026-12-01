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
