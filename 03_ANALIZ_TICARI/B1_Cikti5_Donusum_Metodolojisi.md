# B1 — Bilgiden Yazılım Gereksinimine ve Veritabanı Tasarımına Dönüşüm Metodolojisi

Sarıpekmez İnşaat – Dijital Depo ve Malzeme Yönetimi · Keşif aşaması · Hazırlanma: 30 Kasım 2026

> **Kod açıklaması:** Metindeki A1–A8 kodları çalışma dosyalarına atıftır: A1 = Senaryo haritası (S/M/G/P/K/H), A2 = Saha görüşme paketi (soru ID'leri), A3 = Stok kontrol haritası (STK/H/Z), A4 = Veri modeli, kritik veri alanları (KVA), modül kataloğu (MOD/EK), A5 = Mevzuat ve entegrasyon haritası (M/D), A6 = Piyasa veri tabloları ve rakip matrisi, A7 = Fiyatlandırma modeli, A8 = Kalite denetimi. Ham dosyalar: `01_AGENT_CIKTILARI/`.


---

# Çıktı 5 (Taslak) — Bilgiden Yazılım Gereksinimine ve Veri Modeline Dönüşüm Metodolojisi

**Hazırlayan:** A4 · **Tarih:** 2026-11-30 · **Kullanım zamanı:** Saha ziyareti (2 Aralık 2026) sonrası ilk 48 saat ve 1. hafta
**Bağlı dosyalar:** `A4_Hipotez_Veri_Modeli.md` (V01–V30), `A4_Kritik_Veri_Alanlari.md` (KVA-01–30), `A4_Modul_Katalogu.md` (MOD/EK), MASTER_PROMPT 7.1 / 7.2 / 7.4 şemaları

> Amaç: Sahada duyulan/görülen hiçbir bilginin gereksinime ve veri modeline geçerken kaybolmaması ve her fiyat kaleminin bir bulguya kadar geriye izlenebilmesi. Etiketler: `[SAHADA-DOĞRULANDI]` (belge/gözlemle) · `[BEYAN]` (söylendi, görülmedi) · `[VARSAYIM]` · `[TAHMİN]`.

---

## 1. Dönüşüm Adımları

| # | Adım | Girdi | Çıktı | Kontrol kriteri (geçmeden sonraki adıma geçilmez) | Süre önerisi |
|---|---|---|---|---|---|
| 1 | **Ham not → temiz not** | El yazısı görüşme formları, ses kaydı (izinliyse), fotoğraflar, belge kopyaları, gün sonu özet formu | Soru ID'sine göre dizilmiş dijital notlar; fotoğraf/belge envanteri (dosya adı = belge türü + tarih + sıra, kişisel veri anonim) | Her not bir soru ID'sine veya "plansız bilgi" etiketine bağlı · Her fotoğraf bir belge envanteri satırına bağlı · Kişisel veri (isim, TC, telefon) maskelendi | Ziyaret + 24 saat içinde, 3–5 saat |
| 2 | **Temiz not → doğrulanmış bulgu (7.2)** | Temiz notlar, belgeler, malzeme izi formları, hızlı sayım sonuçları | Bulgu kayıtları: Bulgu ID \| Konu \| İfade \| Kanıt etiketi \| Kaynak \| Soru ID \| Yazılım etkisi \| Açık soru | Her bulgu tek bir iddia içerir · Her bulguda kanıt etiketi var · Aynı konuda iki rolün çelişen ifadesi "Açık soru" olarak işaretli · KVA tablosundaki her P0 madde için en az bir bulgu var (yoksa "Bilinmiyor") | 24–48 saat, 4–6 saat |
| 3 | **Bulgu → as-is süreç haritası** | Bulgular, süreç akış formları, malzeme izi (3/3) | Süreç başına adım tablosu: Adım \| Kim \| Ne yapar \| Belge \| Kâğıt/Excel/Yazılım \| Süre \| Problem \| Bulgu ID (giriş, çıkış, transfer, iade, sayım, + varsa satış) | Her adım ≥1 bulguya bağlı · 3 malzeme izi haritayla çelişmiyor · Problemler A1 K01–K14 / A3 Z01–Z15 kodlarıyla eşlendi | 1. hafta, 1 gün |
| 4 | **As-is → to-be süreç** | As-is haritaları, problemler, yönetici beklentileri, mevzuat gereği (A5) | Hedef süreç tablosu + iş kuralları (Bölüm 3 şablonu); "değişmeyecek olan" listesi | Her to-be adımı bir as-is problemini çözer veya mevzuat/kontrol gereğidir · Her iş kuralında "Oluşan kayıt" dolu · Rol yükü gerçekçi (ör. şantiye şefi için kayıt süresi hedefi yazılı) | 1. hafta, 0,5–1 gün |
| 5 | **To-be → kullanıcı hikâyesi + MoSCoW (7.4)** | To-be, iş kuralları, KVA cevapları | Gereksinim kayıtları: Gereksinim ID \| Kullanıcı hikâyesi \| Kaynak bulgu ID \| MoSCoW \| Modül \| Veri varlıkları \| Kabul kriteri \| Fiyat etkisi | Her gereksinimin kaynak bulgusu var (bulgusuz gereksinim = "Could" veya kapsam dışı) · Her gereksinim tek modüle atanmış (MOD/EK ID) · Kabul kriteri test edilebilir ("…olduğunda … görünür") · Must'lar firmanın "6 ay sonra başarı" kriteriyle tutarlı | 1. hafta, 1 gün |
| 6 | **Gereksinim → veri sözlüğü** | Gereksinimler, belge örnekleri (irsaliye, fiş, Excel sütunları), iş kuralları | Veri sözlüğü (Bölüm 4 şablonu): iş dilinde alan listesi, zorunluluk, örnek değer, kaynak belge | Her alan en az bir gereksinim veya belgeye bağlı · Mevcut Excel sütunlarının her biri ya eşlendi ya "aktarılmayacak" işaretli · Birim/miktar alanlarında ondalık ve birim kuralı yazılı | 1. hafta, 0,5–1 gün |
| 7 | **Veri sözlüğü → kavramsal model (hipotezin teyidi)** | Hipotez model (V01–V30), KVA cevapları, veri sözlüğü | Güncellenmiş varlık-ilişki modeli; her varlık için durum: Doğrulandı / Beyan / Çıkarıldı / Yeni eklendi | Her KVA cevabı modele işlendi (KVA tablosundaki "model etkisi" seçeneği işaretli) · (K) varlıkların her biri dahil/hariç kararlı · Veri sözlüğündeki her alan bir varlığa ait · Çözülemeyen karar "Açık konu" olarak teklif varsayımına taşındı | 1. hafta, 0,5 gün |
| 8 | **Kapsam ve fiyat güncellemesi** | Kavramsal model, MoSCoW listesi, modül kataloğu, A7 fiyat modeli | Senaryo bazlı güncel modül listesi ve efor aralığı; teklif varsayımları listesi; kapsam içi/dışı taslağı | Her Must gereksinim bir modüle, her modül bir senaryoya bağlı · Modül kataloğundaki "değiştiren KVA" sütunu cevaplara göre uygulandı · Kapsam dondurma kontrol listesi (Bölüm 6) geçti | 1. hafta, 0,5–1 gün |

**MoSCoW kılavuzu `[VARSAYIM]`:** Must = olmadan sistem kullanılamaz veya mevzuat/kontrol gereği · Should = belirgin değer, ilk sürüm sonrasına ertelenebilir · Could = istek, bulgusu zayıf · Won't (bu faz) = açıkça kapsam dışı, teklifte yazılır.

---

## 2. İzlenebilirlik Zinciri (7.1 → 7.2 → 7.4 → model → fiyat)

> **[ŞABLON / ÖRNEK — gerçek bulgu değildir.]** Aşağıdaki satırlar yalnızca zincirin nasıl doldurulacağını gösterir; içerik kurgusaldır, Sarıpekmez İnşaat hakkında bilgi içermez.

```
Soru (7.1) ──► Bulgu (7.2) ──► İş kuralı ──► Gereksinim (7.4) ──► Veri varlığı / KVA ──► Modül ──► Fiyat kalemi
DEP-P0-xx      B-xxx           BR-xx         GR-xxx               V11, V05 / KVA-10      MOD-04b    Orta senaryo, +4–6 ag
```

**Örnek bulgu kaydı (7.2):**

| Bulgu ID | Konu | İfade | Kanıt etiketi | Kaynak | İlgili soru ID | Yazılım etkisi | Açık soru var mı |
|---|---|---|---|---|---|---|---|
| B-0XX (ÖRNEK) | Transfer | "Şantiyeler arası malzeme şoförle gönderiliyor; alan şantiye teslim aldığını telefonla bildiriyor, yazılı kayıt yok." | [BEYAN] → transfer fişi istendi, gösterilemedi | Depo rolü, görüşme formu no. X | DEP-P0-xx | İki adımlı transfer + bekleyen transfer listesi ihtiyacı (KVA-10 b) | Evet: şantiye şefi çapraz kontrolü bekleniyor |

**Örnek gereksinim kaydı (7.4):**

| Gereksinim ID | Kullanıcı hikâyesi | Kaynak bulgu ID | Öncelik (MoSCoW) | Modül | Veri varlıkları | Kabul kriteri | Fiyat etkisi |
|---|---|---|---|---|---|---|---|
| GR-0XX (ÖRNEK) | "Şantiye şefi olarak bana gönderilen malzemeyi teslim aldığımı telefondan onaylamak istiyorum; böylece depo ne gönderildiğini ve ne ulaştığını görsün." | B-0XX | Should | MOD-04b | V11 (gönderim + kabul), V05 (transit), V25 | Gönderim kaydı oluşunca malzeme transit lokasyonda görünür; kabul edilince hedef lokasyona geçer; fark girildiğinde fark kaydı oluşur ve depo sorumlusunun listesinde görünür | Orta senaryo; MOD-04b +4–6 adam-gün |

**Zincir kontrolleri:** (1) Bulgusuz gereksinim yok. (2) Gereksinimsiz modül yok. (3) Her P0 KVA bir bulguya ve bir model kararına bağlı. (4) Her fiyat kalemi en az bir Must/Should gereksinime izlenebilir.

---

## 3. İş Kuralı Yakalama Şablonu

| Kural ID | Ne zaman (tetikleyici) | Kim | Ne yapar | Hangi koşulda | Hangi istisnada | Hangi kayıt oluşur | Kaynak bulgu | Etiket | Bağlı KVA / varlık |
|---|---|---|---|---|---|---|---|---|---|
| BR-__ | | | | | | | B-__ | [SAHADA-DOĞRULANDI]/[BEYAN]/[VARSAYIM] | |

**Doldurma örneği — [ŞABLON / ÖRNEK, gerçek kural değildir]:**

| Kural ID | Ne zaman | Kim | Ne yapar | Koşul | İstisna | Oluşan kayıt | Kaynak bulgu | Etiket | Bağlı KVA / varlık |
|---|---|---|---|---|---|---|---|---|---|
| BR-0X (ÖRNEK) | Tedarikçi aracı şantiyeye geldiğinde | Şantiyede yetkili teslim alan | İrsaliyedeki kalemleri sayar/tartar, kabul miktarını girer, irsaliye fotoğrafını ekler | Malzeme siparişle/irsaliyeyle uyumlu | Mesai dışı teslimde bekçi yalnız "teslim alındı + fotoğraf" girer; ertesi gün yetkili kontrol edip onaylar | Hareket başlığı (tür = doğrudan şantiye girişi, durum = onay bekliyor/onaylı) + satırlar (irsaliye miktarı, kabul miktarı) + ek (fotoğraf) | B-__ | [VARSAYIM] | KVA-04, KVA-26, KVA-30 / V11, V12, V26 |

**Yakalama ipuçları (görüşmede):** Her "genelde böyle yaparız" cevabından sonra "Bunun olmadığı son durum neydi?" diye sorarak istisnayı yakala; "Bunu kim kontrol ediyor?" ile onay/rol bilgisini; "Bunun bir kâğıdı var mı?" ile oluşan kaydı tamamla.

---

## 4. Veri Sözlüğü Şablonu (iş dili, alan tipi yok)

| Varlık (V ID) | Alan (iş adı) | Açıklama | Zorunlu mu | Örnek değer (anonim) | Kaynak belge / ekran | Kural / kısıt | Bağlı gereksinim | Kaynak bulgu |
|---|---|---|---|---|---|---|---|---|
| | | | Evet / Hayır / Koşullu | | İrsaliye, çıkış fişi, Excel sütunu… | Tekillik, birim, ondalık, aralık | GR-__ | B-__ |

Kurallar: Her mevcut Excel/defter sütunu ya bir alana eşlenir ya "aktarılmayacak" diye işaretlenir. Kişisel veri içeren alanlar (teslim alan adı, imza, konum, fotoğraf) "KVKK" notuyla işaretlenir (A5 M-11).

---

## 5. Teknik Ön Koşul Soruları

| ID | Soru | Neden (mimari / fiyat etkisi) | Kimden | Kanıt / gözlem | Bağlı KVA / modül |
|---|---|---|---|---|---|
| T-01 | Sistemi kaç kişi kullanacak; rol bazında kaç kişi (depo, şantiye, satın alma, muhasebe, yönetici, bekçi)? | Yetki modeli, eğitim eforu, SaaS kullanıcı başı TCO karşılaştırması | Sahip | Organizasyon listesi (isimsiz, rol + sayı) | KVA-24, MOD-08 |
| T-02 | Aynı anda en fazla kaç kişi kayıt girer; yoğun saat/gün var mı (sabah sevkiyatı, ay sonu)? | Eşzamanlılık, çakışma (aynı stoğa iki çıkış) kuralları, barındırma boyutu | Depo, Şantiye | Gün içi hareket örüntüsü | KVA-17, MOD-02/03 |
| T-03 | Kayıt hangi cihazla girilecek: telefon, tablet, PC? Şirket cihazı mı kişisel mi? Bir telefonu birden fazla kişi kullanıyor mu? | Mobil kapsam, kimlik doğrulama yöntemi, cihaz/donanım bütçesi, KVKK (kişisel cihaz) | Sahip, Şantiye | Sahada kullanılan cihazların gözlemi | MOD-09, MOD-08a |
| T-04 | Depo ve şantiyelerde mobil internet/Wi-Fi var mı, ne sıklıkla kesiliyor? | Offline modül (12–25 ag) gerekip gerekmediği | Şantiye, Saha Teslim | **Sahada sinyal gözlemi** (her lokasyon) | KVA-25, MOD-15 |
| T-05 | Veri nerede tutulsun: Türkiye'de bulut, yurt dışı bulut, kendi sunucunuz? BT/sistem sorumlunuz var mı? | Kurulum/bakım eforu, KVKK md.9 yükümlülüğü (yurt dışı → standart sözleşme + bildirim), yedekleme sorumluluğu | Sahip | Mevcut sunucu/BT altyapısı gözlemi | Modül dışı kurulum; A5 M-13 |
| T-06 | Veri hacmi: kaç malzeme kalemi, kaç lokasyon, günde kaç giriş/çıkış/transfer, ayda kaç irsaliye, fotoğraf alınacaksa günde kaç? | Performans, depolama, Excel import eforu, fiyat ve SaaS paket seçimi | Depo, Muhasebe | Malzeme listesi satır sayısı, bir aylık irsaliye klasörü | KVA-02, KVA-28, MOD-14, MOD-10a |
| T-07 | Geçmiş veri aktarılacak mı: yalnız kartlar ve açılış stoku mu, geçmiş hareketler de mi; kaç yıllık, hangi formatta? | Veri aktarımı ve temizlik eforu (3–15 ag), açılış sayımı planı | Sahip, Muhasebe | Mevcut Excel'ler, muhasebe stok raporu | KVA-28, KVA-09, MOD-14 |
| T-08 | Muhasebe programı adı, sürümü, kurulum şekli (bulut/yerel); muhasebe iç bünyede mi dış müşavirde mi; e-belge entegratörü kim? | Entegrasyon seviyesi (L0–L4, E1/E2) ve lisans ön koşulları | Muhasebe | Program ekran görüntüsü, entegratör adı | KVA-11, KVA-12, KVA-13, MOD-13 |
| T-09 | Sistem kesintisine ne kadar tahammül edilir; yedekleme ve destek saatleri beklentisi (mesai/7×24)? | Bakım-destek sözleşmesi kapsamı ve fiyatı (A7) | Sahip | — | Modül dışı; A7 |
| T-10 | Etiket yazıcı, el terminali, yazıcı mevcut mu; barkodlu ürün geliyor mu? | Donanım bütçesi, MOD-09 kapsamı | Depo | Depo gözlemi, ürün etiketi fotoğrafı | MOD-09 |

---

## 6. Kapsam Dondurma Kriteri — Tekliflendirilebilirlik Kontrol Listesi

**TEKLİF KURALI — Teklif yok: KVA-01, KVA-02, KVA-11, KVA-13, KVA-24 veya karar verici ❌ ise. Varsayımlı aralık teklif: bu maddeler 🟡 ise veya diğer P0 KVA'lar ❌ ise, ama P0 KVA kapanması ≥ %80 ise. Kesin teklif: tüm P0 KVA'lar ✅ + mali müşavir teyidi.**

Aşağıdaki liste bu kuralın uygulanması için kontrol aracıdır; "Zorunlu (🟡 kabul edilir)" maddeleri 🟡 iken varsayımlı aralık teklif verilebilir, varsayım teklif metnine yazılır.

| # | Kontrol | Zorunlu mu | Durum (✅/🟡/❌) |
|---|---|---|---|
| 1 | P0 KVA kapanma oranı (17 kesin + satış varsa KVA-31): kesin teklif için %100, varsayımlı aralık için ≥ %80; KVA-01, 02, 11, 13, 24 ❌ olmamalı (TEKLİF KURALI) | Zorunlu | |
| 2 | Lokasyon sayısı ve tipleri, kullanıcı sayısı ve rolleri biliniyor (T-01, KVA-02) | Zorunlu | |
| 3 | Satış/sevkiyat var mı sorusu kesin cevaplı (KVA-01) | Zorunlu | |
| 4 | Muhasebe programı/sürümü ve hedef entegrasyon seviyesi seçildi; e-irsaliye mükellefiyeti mali müşavirce teyit edildi (KVA-11, KVA-13) | Zorunlu (🟡 kabul edilir) | |
| 5 | Temel akışların (giriş, çıkış, transfer, iade, sayım) to-be süreçleri ve iş kuralları yazıldı, firmadan sözlü/yazılı teyit alındı | Zorunlu | |
| 6 | Her Must gereksinimin kaynak bulgusu ve test edilebilir kabul kriteri var | Zorunlu | |
| 7 | Kavramsal modelde (K) işaretli tüm varlıklar dahil/hariç kararlı | Zorunlu | |
| 8 | Offline ihtiyacı sahada sinyal gözlemiyle kararlaştırıldı (T-04, KVA-25) | Zorunlu (🟡 kabul edilir) | |
| 9 | Geçmiş veri aktarım kapsamı ve veri temizliği sorumluluğu (kimin yapacağı) netleşti (KVA-28, T-07) | Zorunlu | |
| 10 | Karar verici, bütçe beklentisi ve zaman beklentisi biliniyor; "6 ay sonra başarı" kriteri yazılı (9.0 madde 15) | Zorunlu (🟡 kabul edilir; karar verici ❌ ise teklif yok) | |
| 11 | Barındırma tercihi belli (T-05) | Önemli | |
| 12 | Değer takibi kararı verildi (KVA-14) | Önemli (Kapsamlı için zorunlu) | |
| 13 | Kapsam dışı ("Won't") listesi yazıldı ve müşteriyle paylaşılmaya hazır | Önemli | |
| 14 | Açık konuların her biri teklifte varsayım veya opsiyon olarak karşılandı | Önemli | |
| 15 | Modül listesi ↔ senaryo ↔ efor aralığı A7 fiyat modeliyle birebir tutarlı | Önemli | |

**Dondurma sonrası değişiklik kuralı `[VARSAYIM]`:** Dondurulmuş kapsama eklenen her talep 7.4 kaydı olarak açılır, modül kataloğundaki efor aralığıyla fiyatlanır ve ayrı değişiklik talebi olarak onaylanır.


---

# A4 — Hipotez Kavramsal Veri Modeli

**Hazırlayan:** A4 (Yazılım Gereksinim & Veri Mimarisi) · **Tarih:** 2026-11-30 · **Saha ziyareti:** 2 Aralık 2026
**Girdi:** A1_Senaryo_Haritasi (S/M/G/P/K/H), A3_Stok_Kontrol_Haritasi (STK/H/Z), A5_Mevzuat_Entegrasyon_Haritasi (M-/L/E/X)

> **Okuma kuralı:** Bu bir **hipotez** modeldir. Sarıpekmez İnşaat hakkında doğrulanmış hiçbir bilgi içermez; tüm varlıklar `[VARSAYIM]`tır. Alan tipi, SQL şeması, teknoloji seçimi bilinçli olarak yoktur. Varlığın varlığı/şekli sahada sorulacak soruyla netleşir; şekli değiştiren kararlar `A4_Kritik_Veri_Alanlari.md` (KVA) dosyasındadır.
> **Kardinalite gösterimi:** 1-N = bir-çok · N-N = çok-çok (ara varlık gerekir) · (K) = koşullu varlık, saha cevabına göre modele girer/çıkar.

---

## 1. Varlık Tablosu

| ID | Varlık | Açıklama | Temel ilişkiler | Var olup olmadığını / şeklini netleştirecek saha sorusu | Kaynak | KVA | Etiket |
|---|---|---|---|---|---|---|---|
| V01 | **Malzeme** (kart) | Stoklanan/izlenen her kalemin tekil tanımı; tip (sarf/dökme/demirbaş/tekrar kullanılan/hizmet) bayrağı | Malzeme Grubu 1-N Malzeme · Malzeme N-N Birim (V04 üzerinden) · Malzeme 1-N Hareket Satırı · Malzeme N-N Lokasyon (Bakiye V16) | "Malzeme listeniz var mı, açıp gösterir misiniz? Yeni bir malzeme ilk geldiğinde nereye yazılıyor?" | STK-01, STK-03, M05, G11 | 06, 08, 09 | [VARSAYIM] |
| V02 | **Malzeme Grubu** | Sınıflandırma (kaba yapı, elektrik, sarf…); tek seviye mi hiyerarşi mi | Grup 1-N Grup (hiyerarşikse) · Grup 1-N Malzeme | "Malzemeleri kendi aranızda nasıl gruplarsınız? Demirbaş ile sarfı ayrı mı tutuyorsunuz?" | STK-03 | 08 | [VARSAYIM] |
| V03 | **Malzeme Eş-ad / Dış Kod** | Aynı malzemenin alternatif isimleri, muhasebe stok kodu, tedarikçi ürün kodu eşlemesi | Malzeme 1-N Eş-ad · Tedarikçi 1-N Dış Kod | "Muhasebedeki stok kodu ile depodaki isim aynı mı? Aynı malzeme farklı isimlerle yazılıyor mu?" | STK-02, STK-04, K03, M-09, E1 | 09, 13 | [VARSAYIM] |
| V04 | **Birim / Malzeme-Birim Dönüşüm** | Birim sözlüğü (ton, kg, boy, m², torba…) + malzeme bazlı dönüşüm katsayısı; ana stok birimi | Birim N-N Malzeme · Dönüşüm (K) Tedarikçiye bağlı olabilir | "Bu malzemeyi tedarikçi hangi birimle getiriyor, siz hangi birimle sayıyor, şantiyeye hangi birimle veriyorsunuz? Katsayı her tedarikçide aynı mı?" | STK-06, STK-07, STK-08, K04, M01–M03 | 06, 07 | [VARSAYIM] |
| V05 | **Lokasyon** | Stok tutulan her yer; tip: Merkez depo / Şantiye / Açık alan / Araç / Taşeron / Transit (sanal); opsiyonel alt seviye (bölge/raf) | Lokasyon 1-N Lokasyon (hiyerarşi, K) · Proje 1-N Lokasyon (şantiye) · Lokasyon 1-N Hareket (kaynak/hedef) · Kullanıcı N-N Lokasyon (sorumluluk/erişim) | "Malzeme fiziksel olarak hangi yerlerde duruyor, hepsini sayabilir miyiz? Her şantiyenin deposu var mı? Raf/bölge numarası var mı?" | STK-09, STK-10, STK-11, S21, S22, S12, Z15 | 02, 03, 10 | [VARSAYIM] |
| V06 | **Proje / Maliyet Merkezi** | Malzemenin maliyet yazıldığı birim: proje/şantiye; proje dışı merkezler (genel stok, makine parkı, ofis); alt kırılım (blok/kat/iş kalemi) koşullu | Proje 1-N Maliyet Merkezi (hiyerarşi, K) · Maliyet Merkezi 1-N Hareket Satırı · Proje 1-N Lokasyon | "Bir malzemenin hangi şantiyeye mal olduğunu nasıl biliyorsunuz? Blok/kat bazında da lazım mı? Muhasebede proje kodu var mı?" | P01–P05, STK-20, M-09 | 15 | [VARSAYIM] |
| V07 | **Tedarikçi** | Malzeme alınan cari; vergi no, muhasebe cari kodu | Tedarikçi 1-N Belge · Tedarikçi 1-N Sipariş (K) · Tedarikçi 1-N Dış Kod | "Düzenli çalıştığınız tedarikçiler kimler? Muhasebede cari kodları var mı?" | S05–S07, S10, M-07 | 13 | [VARSAYIM] |
| V08 | **Müşteri** (K) | Malzeme satılan/sevk edilen üçüncü kişi | Müşteri 1-N Satış/Sevk Belgesi · Müşteri 1-N Hareket (satış çıkışı) | "Aldığınız malzemenin bir kısmını başkalarına satıyor/sevk ediyor musunuz? Son kestiğiniz sevk irsaliyesini gösterir misiniz?" | H1–H3, M14, STK-30, H16 | 01 | [VARSAYIM] |
| V09 | **Taşeron** (K) | Malzeme teslim edilen alt yüklenici; isteğe bağlı kendi lokasyonu | Taşeron 1-1 Lokasyon (tip=taşeron, K) · Taşeron 1-N Hareket · Proje N-N Taşeron | "Taşeronlara malzeme veriyor musunuz? Verilen malzeme kimin stoğunda görünüyor, fazlası hakedişten kesiliyor mu?" | M12, M13, STK-11, H08, K12, Z13 | 03 | [VARSAYIM] |
| V10 | **Belge** | Harekete dayanak dış/iç belge: alış irsaliyesi, sevk irsaliyesi, fatura, çıkış/teslim fişi, kantar fişi, tutanak; tür + no + tarih + kâğıt/e-belge | Belge N-N Hareket Başlığı (bölünme varsa) · Belge 1-N Ek · Tedarikçi/Müşteri 1-N Belge · Belge 1-N Belge (irsaliye↔fatura eşleşme) | "Son gelen 2–3 irsaliyeyi gösterir misiniz? Kâğıt mı e-irsaliye mi? Bir irsaliye birden fazla şantiyeye bölünüyor mu?" | S10, S17, S19, M-01, M-05, M-06, M-14, K02, K10 | 05, 11, 12 | [VARSAYIM] |
| V11 | **Stok Hareketi — Başlık** | Tek bir işlemin üst kaydı: hareket türü, tarih (gerçekleşme ≠ kayıt), kaynak/hedef lokasyon, belge, durum (taslak/onay bekliyor/onaylı/iptal), kaydeden, teslim alan/eden | Başlık 1-N Satır · Hareket Türü 1-N Başlık · Kullanıcı 1-N Başlık · Başlık 1-N Ek · Başlık 1-1 Başlık (iptal/ters kayıt, iade → orijinal, transfer gönderim → kabul) | "Bir malzeme depoya girdikten sonra başına neler gelebiliyor? Her birinde kâğıt/kayıt oluşuyor mu? Yanlış kayıt nasıl düzeltiliyor?" | STK-12, STK-14, STK-26, STK-29, Z05, Z06, H01–H18 | 10, 17, 18, 23 | [VARSAYIM] |
| V12 | **Stok Hareketi — Satır** | Malzeme, miktar, girilen birim + stok birimi karşılığı, (K) birim fiyat, (K) lot, maliyet merkezi, (K) irsaliye miktarı ≠ kabul miktarı | Malzeme 1-N Satır · Maliyet Merkezi 1-N Satır · Lot 1-N Satır (K) · Satır N-1 Sipariş Satırı (K) | "Teslim alırken sayılan miktar irsaliyeden farklı çıkarsa nereye yazılıyor? Çıkışta hangi şantiyeye/işe yazıldığı belli mi?" | S14, S15, Z14, STK-19, P01 | 04, 05, 14, 15, 26 | [VARSAYIM] |
| V13 | **Hareket Türü** (sözlük) | Giriş, doğrudan şantiye girişi, sarf, transfer, iade (2 yön), fire, hurda, kayıp, sayım düzeltmesi, zimmet, emanet, satış (K), açılış, iptal; tür bazlı zorunlu alan ve onay kuralı | Tür 1-N Başlık · Tür 1-N Onay Kuralı | (STK-12 sorusu) + "Kırılan, kesimden artan, kaybolan ayrı ayrı mı yazılıyor?" | A3 Bölüm 3 (H01–H18), STK-15, S34–S37 | 16, 27 | [VARSAYIM] |
| V14 | **Stok Bakiyesi** | Malzeme × Lokasyon (× Lot) × (Sahiplik) anlık miktar (ve K: değer); hareketlerden türetilir | Malzeme 1-N Bakiye · Lokasyon 1-N Bakiye | "Şu an X malzemesinden kaç tane var sorusunun cevabı nereden geliyor?" (gözlem) · "Excel'de eksi bakiye gördüğünüz oluyor mu?" | STK-09, STK-28, K07, K11 | 17, 19, 21 | [VARSAYIM] |
| V15 | **Malzeme-Lokasyon Parametresi** (K) | Min/maks stok, sipariş noktası | Malzeme N-N Lokasyon | "Bir malzemenin bittiğini nasıl fark ediyorsunuz? 'En az şu kadar bulunsun' dediğiniz kalem var mı?" | STK-25 | — | [VARSAYIM] |
| V16 | **Lot / Parti** (K) | Parti no, SKT, sertifika/test raporu, demir etiket/bağ no (İDİS) | Malzeme 1-N Lot · Lot 1-N Satır · Lot 1-N Ek (sertifika) | "Farklı partiler karışırsa sorun olur mu (seramik tonu, boya)? Demir/beton sertifikaları nerede? İDİS etiketini kim okutuyor?" | STK-21, STK-23, STK-24, S16, S23, M-03 | 19 | [VARSAYIM] |
| V17 | **Sayım** (başlık + satır) | Sayım planı/kapsamı (lokasyon, grup), beklenen/sayılan/fark; onay sonrası düzeltme hareketi üretir; açılış sayımı da bu yapıyla | Lokasyon 1-N Sayım · Sayım 1-N Sayım Satırı · Sayım 1-1 Düzeltme Hareketi | "En son ne zaman sayım yaptınız, kim saydı? Fark çıkınca kim karar veriyor? Son sayım listesini görebilir miyiz?" | STK-17, STK-18, S38, S40, Z12 | 23, 28 | [VARSAYIM] |
| V18 | **Demirbaş** (tekil varlık) | Seri no'lu alet/makine; durum (sağlam/arızalı/tamirde/kayıp/hurda) | Malzeme 1-N Demirbaş (tip=demirbaş) · Demirbaş 1-N Zimmet | "El aletleri ve makinelerin listesi/seri no'ları kayıtlı mı? Arızalı/kayıp alet nasıl kapatılıyor?" | M07, STK-22, K08 | 20 | [VARSAYIM] |
| V19 | **Zimmet** | Demirbaşın (veya miktarlı aletin) kişiye/şantiyeye teslimi ve iadesi | Demirbaş 1-N Zimmet · Personel 1-N Zimmet · Lokasyon 1-N Zimmet | "El aletleri kime zimmetleniyor, imza alınıyor mu? Zimmet formunu görebilir miyiz?" | M07, STK-16, H13, H14 | 20 | [VARSAYIM] |
| V20 | **Kiralık Ekipman / Kira Sözleşmesi** (K) | Kiralık kalıp/iskele/makine: kiralayan, başlangıç–bitiş, parça listesi, iade kontrolü, eksik parça bedeli | Tedarikçi 1-N Kira Sözleşmesi · Sözleşme 1-N Kira Satırı (malzeme/parça) · Sözleşme 1-N Hareket (sahiplik=kiralık) | "Kiralık iskele/kalıp kullanılıyor mu? İadede eksik parça bedeli ödendi mi hiç?" | M08, M09, K09, STK-16, H15 | 21 | [VARSAYIM] |
| V21 | **Satın Alma Talebi** (K) | Şantiyeden gelen ihtiyaç; talep → onay → sipariş bağı | Proje 1-N Talep · Talep 1-N Talep Satırı · Talep Satırı N-1 Sipariş Satırı | "Şantiyede malzeme lazım olunca kime, nasıl haber veriliyor? Son talebi gösterebilir misiniz?" | S01–S04, K06 | 22 | [VARSAYIM] |
| V22 | **Sipariş** (K) | Tedarikçiye verilen sipariş; açık bakiye, kısmi teslim | Tedarikçi 1-N Sipariş · Sipariş 1-N Sipariş Satırı · Sipariş Satırı 1-N Hareket Satırı (kısmi teslim) · Sipariş N-N Belge (fatura) | "Sipariş yazılı mı veriliyor? Bir sipariş birkaç seferde geliyor mu, kalanı kim takip ediyor?" | S06, S07, S09, S13, M-07 | 05, 22 | [VARSAYIM] |
| V23 | **Personel / Teslim Eden-Alan Kişi** | Sistem kullanıcısı olmayabilen kişi (usta, formen, şoför, bekçi, taşeron çalışanı) — kim teslim aldı alanı için | Personel 0-1 Kullanıcı · Personel 1-N Hareket (teslim alan) · Personel 1-N Zimmet | "Malzeme verilirken teslim alan bir yere imza atıyor mu? Teslim alanların hepsi telefon kullanıyor mu?" | S28, STK-26, G02, G06, Z02, M-11 | 24, 30 | [VARSAYIM] |
| V24 | **Kullanıcı / Rol / Yetki** | Sisteme giriş yapan kişi; rol (depo, şantiye, satın alma, muhasebe, yönetici, bekçi-kabul); yetki = işlem × lokasyon/proje kapsamı | Kullanıcı N-N Rol · Rol N-N Yetki · Kullanıcı N-N Lokasyon/Proje (erişim kapsamı) | "Malzemeyi teslim alan, kaydeden, sayan, onaylayan kişiler kim — aynı kişi mi? Kaç kişi kayıt girecek?" | G07, G13, STK-27, Z03, K14 | 23, 24 | [VARSAYIM] |
| V25 | **Onay Akışı** (tanım + onay kaydı) | Hangi hareket türü, hangi eşikte, kimin onayına gider; onay/ret kaydı ve zamanı | Hareket Türü 1-N Onay Kuralı · Onay Kuralı N-1 Rol · Hareket Başlığı 1-N Onay Kaydı · Talep 1-N Onay Kaydı (K) | "Bir alımı / fireyi / sayım farkını kim onaylıyor? Tutara veya miktara göre değişiyor mu?" | S03, S04, STK-18, A3 §6 #14, Z11, Z12 | 23 | [VARSAYIM] |
| V26 | **Ek / Fotoğraf** | İrsaliye fotoğrafı, kantar fişi, tutanak, sertifika, hasar fotoğrafı; KVKK saklama/imha süresi bilgisi | Hareket Başlığı 1-N Ek · Belge 1-N Ek · Lot 1-N Ek · Demirbaş 1-N Ek · Sayım 1-N Ek | "İrsaliyeler sahada nerede saklanıyor? Fotoğraf çekmek sorun mu? İmza/konum kaydı istiyor musunuz?" | G03, G04, G14, S16, S17, STK-24, M-11 | 30 | [VARSAYIM] |
| V27 | **Denetim İzi** | Kim, ne zaman, hangi kaydı oluşturdu/değiştirdi/iptal etti, önceki–sonraki değer | Kullanıcı 1-N İz · (her varlık) 1-N İz | "Bir kaydı sonradan kim değiştirebiliyor? Silinen/karalanan kayıt örneği var mı?" | STK-27, STK-29, Z06, S39 | 18 | [VARSAYIM] |
| V28 | **Araç / İş Makinesi** (K) | Yakıt ve makine sarfının maliyet hedefi; sayaç/saat okuma; araç üstü stok lokasyonu ile bağlantı | Araç 0-1 Lokasyon (tip=araç) · Araç 1-N Hareket Satırı (maliyet hedefi) | "Yakıt nasıl alınıyor, makine bazında takip ediliyor mu? Makine yağı/yedek parça hangi makineye harcandığıyla yazılıyor mu?" | M10, M11, K13, S12, P05 | 29 | [VARSAYIM] |
| V29 | **Dönem / Kilit** (K) | Kapatılmış dönemde geriye dönük kayıt engeli (muhasebe mutabakatı sonrası) | Dönem 1-N Hareket Başlığı (tarih aralığına göre) | "Muhasebe ay sonunda stok/irsaliyeleri kapatıyor mu? Kapanmış aya sonradan kayıt girildiği oluyor mu?" | STK-29, S20 | 18 | [VARSAYIM] |
| V30 | **Entegrasyon Kaydı** (K) | Muhasebeye/entegratöre gönderilen/çekilen kayıt, durum (gönderildi/hata), dış belge kimliği (e-irsaliye UUID vb.) | Hareket Başlığı 1-N Entegrasyon Kaydı · Belge 1-1 Entegrasyon Kaydı | "Muhasebe programı ve sürümü ne? Gelen e-irsaliyeyi kim, nerede onaylıyor? Hangi entegratör?" | M-06, M-10, A5 §3 L2–L4/E1/E2 | 12, 13 | [VARSAYIM] |

**Not — Cari birleştirme:** Tedarikçi (V07), Müşteri (V08), Taşeron (V09) tek bir "Cari" varlığında rol bayrağıyla da modellenebilir. Satış (KVA-01) ve taşeron (KVA-03) cevapları gelmeden karar verilmez `[VARSAYIM]`.

---

## 2. Kavramsal ER Diyagramı (yalnız varlık + ilişki)

```mermaid
erDiagram
    MALZEME_GRUBU ||--o{ MALZEME : siniflar
    MALZEME ||--o{ MALZEME_BIRIM_DONUSUM : "birimleri"
    BIRIM ||--o{ MALZEME_BIRIM_DONUSUM : ""
    MALZEME ||--o{ ES_AD_DIS_KOD : "es-ad/dis kod"
    TEDARIKCI ||--o{ ES_AD_DIS_KOD : ""
    MALZEME ||--o{ STOK_BAKIYESI : ""
    LOKASYON ||--o{ STOK_BAKIYESI : ""
    LOKASYON ||--o{ LOKASYON : "alt seviye (K)"
    PROJE_MALIYET_MERKEZI ||--o{ LOKASYON : "santiye"
    PROJE_MALIYET_MERKEZI ||--o{ PROJE_MALIYET_MERKEZI : "alt kirilim (K)"
    HAREKET_TURU ||--o{ HAREKET_BASLIK : tipler
    HAREKET_BASLIK ||--|{ HAREKET_SATIR : icerir
    LOKASYON ||--o{ HAREKET_BASLIK : "kaynak/hedef"
    BELGE }o--o{ HAREKET_BASLIK : dayanak
    TEDARIKCI ||--o{ BELGE : duzenler
    MUSTERI ||--o{ BELGE : "sevk (K)"
    MALZEME ||--o{ HAREKET_SATIR : ""
    PROJE_MALIYET_MERKEZI ||--o{ HAREKET_SATIR : "maliyet yazilir"
    LOT ||--o{ HAREKET_SATIR : "(K)"
    MALZEME ||--o{ LOT : "(K)"
    TASERON ||--o| LOKASYON : "taseron lokasyonu (K)"
    ARAC_MAKINE ||--o{ HAREKET_SATIR : "maliyet hedefi (K)"
    HAREKET_BASLIK ||--o| HAREKET_BASLIK : "iptal/iade/transfer kabul"
    LOKASYON ||--o{ SAYIM : ""
    SAYIM ||--|{ SAYIM_SATIR : ""
    SAYIM ||--o| HAREKET_BASLIK : "duzeltme uretir"
    MALZEME ||--o{ DEMIRBAS : "tekil kopya"
    DEMIRBAS ||--o{ ZIMMET : ""
    PERSONEL ||--o{ ZIMMET : ""
    PERSONEL ||--o{ HAREKET_BASLIK : "teslim alan/eden"
    TEDARIKCI ||--o{ KIRA_SOZLESMESI : "(K)"
    KIRA_SOZLESMESI ||--o{ HAREKET_BASLIK : "(K)"
    PROJE_MALIYET_MERKEZI ||--o{ SATINALMA_TALEBI : "(K)"
    SATINALMA_TALEBI }o--o{ SIPARIS : "(K)"
    TEDARIKCI ||--o{ SIPARIS : "(K)"
    SIPARIS ||--o{ HAREKET_SATIR : "kismi teslim (K)"
    KULLANICI }o--o{ ROL : ""
    ROL }o--o{ YETKI : ""
    KULLANICI }o--o{ LOKASYON : "erisim kapsami"
    PERSONEL |o--o| KULLANICI : ""
    HAREKET_TURU ||--o{ ONAY_KURALI : ""
    HAREKET_BASLIK ||--o{ ONAY_KAYDI : ""
    KULLANICI ||--o{ ONAY_KAYDI : onaylar
    HAREKET_BASLIK ||--o{ EK_FOTOGRAF : ""
    BELGE ||--o{ EK_FOTOGRAF : ""
    KULLANICI ||--o{ DENETIM_IZI : ""
    HAREKET_BASLIK ||--o{ ENTEGRASYON_KAYDI : "(K)"
```

---

## 3. Modelin dayandığı temel kurallar (hipotez, sahada teyit)

| # | Kural | Gerekçe | Kaynak | Etiket |
|---|---|---|---|---|
| R1 | Bakiye doğrudan düzenlenmez; yalnız hareketlerden türetilir | Denetim izi, sayım farkının izlenebilmesi | STK-29, Z06 | [VARSAYIM] |
| R2 | Kayıt silinmez; düzeltme = iptal/ters kayıt | Muhasebe tutarlılığı | STK-29, H18 | [VARSAYIM] |
| R3 | Her harekette gerçekleşme tarihi ve kayıt tarihi ayrı tutulur | Gecikmeli kayıt gerçeği (S20) | STK-26, Z05 | [VARSAYIM] |
| R4 | Miktar her satırda hem girilen birimde hem ana stok biriminde saklanır | Birim karmaşası (K04) | STK-06 | [VARSAYIM] |
| R5 | Firmaya ait olmayan stok (emanet/kiralık/taşeron malı) öz mal bakiyesine karışmaz | Değer ve kayıp hesabı | STK-16, M13 | [VARSAYIM] |

---

## 4. Açık konular (A4)
- Satış/sevkiyat hipotezi (V08) doğrulanırsa Belge, Hareket Türü ve Müşteri varlıkları genişler; KVA-01 sahada ilk 15 dakikada netleşmeli.
- Değer takibi (KVA-14) kararı V12, V14 ve Proje maliyet modülünün şeklini belirler; muhasebe yapısı (KVA-13) öğrenilmeden kapanmaz.
- Cari birleştirme ve Lokasyon hiyerarşi derinliği saha sonrası kavramsal modelde kesinleşir (Çıktı 5, Adım 7).


---

# A4 — Kritik Veri Alanları (KVA) — A2'ye Girdi

**Hazırlayan:** A4 · **Tarih:** 2026-11-30 · **Saha ziyareti:** 2 Aralık 2026

> **Tanım:** KVA = cevabı veritabanı yapısını (varlık var/yok, ilişki kardinalitesi, bakiye boyutu, durum alanı) değiştiren karar noktası. Tüm satırlar `[VARSAYIM]`tır; firma hakkında bilgi değildir.
> **Birleştirme:** A1, A3 (§6, 15 madde) ve A5'teki örtüşen maddeler tekilleştirildi; kaynak sütununda hepsi listelendi.
> **A2 kuralı (Kapı 2):** Her KVA en az bir soruya bağlanmalı. Son sütunu A2 doldurur. Önerilen sahip rol, sorunun "sahibi"dir; çapraz kontrol rolü A2'nin kararıdır.
> **Öncelik:** P0 = cevapsız kalırsa veri modeli/fiyat kurulamaz · P1 = modeli şekillendirir, saha sonrası telefonla tamamlanabilir.
> Varlık kodları: `A4_Hipotez_Veri_Modeli.md` (V01–V30).

---

## 1. KVA Tablosu

| KVA ID | Karar noktası (soru) | Olası cevaplar → model etkisi | Etkilenen varlık(lar) | Kaynak | Sahip rol | Öncelik | A2 Soru ID |
|---|---|---|---|---|---|---|---|
| **KVA-01** | Firma malzeme **satıyor / müşteriye sevk ediyor** mu; satılan malzeme önce depoya giriyor mu? | (a) Hayır → Müşteri varlığı yok, satış hareket türü yok. (b) Evet, stoktan → Müşteri + satış çıkışı + sevk irsaliyesi belgesi + (K) fiyat listesi; e-irsaliye düzenleme (KVA-11) tetiklenir. (c) Evet, stoksuz aracılık (tedarikçiden doğrudan müşteriye) → stok dışı sipariş/sevk takibi; ayrı ürün tipi, kapsam tartışması | V08, V10, V13, V11 | A1 H1–H3, M14, S35; A3 STK-30, H16; A5 M-02 | Sahip | P0 | SAH-P0-01 (ÇK: MUH-P0-02, SEV-P0-01, SEV-P0-02) |
| **KVA-02** | Hangi **lokasyon tipleri** var, kaç adet; lokasyon içinde raf/bölge takibi gerekli mi? | (a) Tek depo + şantiyeler → düz Lokasyon listesi. (b) + açık alan/konteyner/araç → Lokasyon.tip genişler. (c) Raf/bölge gerekli → Lokasyon hiyerarşisi (depo→bölge→raf) + etiket; bakiye raf bazında. Lokasyon sayısı fiyat ve SaaS karşılaştırmasını da etkiler | V05, V14, V24 | A1 S21, S22, S12; A3 STK-09, STK-10, Z15 | Depo | P0 | DEP-P0-02 (ÇK: SAH-P0-05) |
| **KVA-03** | **Taşerona verilen malzeme** nasıl izlenmeli: sarf mı, taşeron lokasyonuna transfer mi; fazla kullanım hakedişten kesiliyor mu? | (a) Taşerona malzeme verilmiyor → Taşeron varlığı yok. (b) Verilir, sarf sayılır → Taşeron yalnız hareket satırında "teslim alan cari". (c) Verilir, taşeronda stok olarak izlenir → Lokasyon.tip=taşeron + Taşeron varlığı + iade akışı. (d) + hakediş kesintisi → taşeron bazlı çıkış/teorik sarf raporu, kesinti tutarı için değer (KVA-14) zorunlu | V09, V05, V11, V13 | A1 M12, M13, K12; A3 STK-11, H08, Z13 | Şantiye | P0 | SAN-P0-03 |
| **KVA-04** | **Depoya hiç girmeyen** malzeme (hazır beton, doğrudan şantiyeye dökme/demir) nasıl kayda girmeli? | (a) Kayda girmiyor, yalnız fatura → kapsam dışı ya da yalnız belge kaydı. (b) Şantiye lokasyonuna giriş + sonra sarf → iki hareket, şantiye stoku. (c) "Giriş = sarf" tek adımlı doğrudan sarf → ayrı hareket türü, bakiye etkisi yok, maliyet merkezine doğrudan yazılır | V13, V11, V12, V06 | A1 S11, M01, M04; A3 H02, Z09; A5 M-15 | Şantiye | P0 | SAN-P0-01 (ÇK: SAT-P0-03, TES-P0-01) |
| **KVA-05** | Bir **irsaliye (veya sipariş) birden fazla şantiyeye/projeye bölünebiliyor** mu? | (a) Hayır → Belge 1-1 Hareket; lokasyon ve proje başlıkta. (b) Evet → Belge N-N Hareket veya lokasyon/proje satır düzeyinde; maliyet bölme kuralı (miktar/oran) gerekir | V10, V11, V12, V22 | A1 S09; A3 §6 #6, H01–H02 | Satın Alma | P0 | SAT-P0-02 (ÇK: MUH-P0-04) |
| **KVA-06** | Bir malzeme **birden fazla birimle** alınıp/stoklanıp/çıkılıyor mu? | (a) Tek birim → Malzeme üzerinde tek birim alanı. (b) Çoklu → Birim sözlüğü + Malzeme-Birim dönüşüm varlığı + satırda girilen birim ve stok birimi karşılığı (R4); ondalık hassasiyeti birim bazında | V04, V12, V14 | A1 M01–M03, K04; A3 STK-06, STK-08, Z08, §6 #1 | Depo | P0 | DEP-P0-04 (ÇK: TES-P0-02) |
| **KVA-07** | Dönüşüm katsayısı **sabit mi**, tedarikçiye/partiye göre mi değişiyor (kutu m²'si, boy ağırlığı, kantar tonajı)? | (a) Malzeme bazlı sabit → tek tablo. (b) Tedarikçi bazlı → dönüşüm anahtarı malzeme+tedarikçi. (c) Her teslimde farklı → katsayı hareket satırında manuel/fiili tartım alanı. *Not (DEP-P0-08):* dökme yığın fiziksel sayılamıyorsa bakiye/sayım satırında "tahmini ölçüm" bayrağı gerekir | V04, V12, V07 | A1 M01, M03; A3 STK-07, §6 #2 | Depo | P1 | DEP-P0-04 takip dalı (ÇK: TES-P0-02) |
| **KVA-08** | Varyantlar (çap, marka, sınıf, renk/kalibre) **ayrı kart mı, nitelik mi**; grup yapısı tek seviye mi hiyerarşik mi? | (a) Ayrı kart → düz Malzeme, kalem sayısı artar. (b) Nitelik → Malzeme-Nitelik ara yapısı. Grup: tek seviye / hiyerarşik (Grup 1-N Grup) | V01, V02 | A1 M06; A3 STK-03, STK-05, §6 #3 | Depo | P1 | DEP-P1-01 |
| **KVA-09** | Malzeme **kodu** var mı, kim veriyor; muhasebe stok kodu ile aynı mı; **mükerrer kart** ne kadar? | (a) Kod yok → kod üretim kuralı + aktarımda tekilleştirme işi. (b) Muhasebe kodu var → muhasebe kodu ana anahtar ya da Dış Kod eşleme varlığı. (c) Çok eş-ad → Eş-ad varlığı + kart açma yetkisi/onayı | V01, V03, V24 | A1 G11, K03; A3 STK-01, STK-02, STK-04, Z07; A5 M-09 | Muhasebe | P1 | MUH-P1-01 (ÇK: DEP-P1-01, DEP-P0-03) |
| **KVA-10** | **Transfer** tek adımlı mı, gönderen–alan onaylı **iki adımlı** mı; yolda kalan/eksik ulaşan nasıl ele alınıyor? | (a) Tek adım → tek hareket (kaynak −, hedef +). (b) İki adım → gönderim + kabul iki hareket, Transit (sanal) lokasyon, bekleyen transfer listesi, gönderilen–alınan fark kaydı. (c) Şantiyeler arası maliyet aktarımı var → transfer satırında maliyet merkezi değişimi (KVA-15) | V11, V05 (transit), V25, V06 | A1 S24–S26, K01, P04; A3 STK-13, H05, Z10, §6 #5 | Depo | P0 | DEP-P0-05 (ÇK: SAN-P0-06, SEV-P1-01) |
| **KVA-11** | Firma **irsaliye düzenliyor** mu (merkez↔şantiye transfer, satış, tedarikçiye iade); kâğıt mı **e-irsaliye** mi; firma e-irsaliye mükellefi mi (10M TL eşiği, İDİS, ocak/maden)? | (a) Düzenlemiyor → yalnız iç fiş; mevzuat riski not edilir (VUK 230/5). (b) Kâğıt → sevk irsaliyesi numaralı belge çıktısı; Belge.tür = sevk irsaliyesi. (c) e-irsaliye → belge UUID, durum (gönderildi/kabul/red), iptal akışı, Entegrasyon Kaydı (E2) | V10, V11, V30 | A1 H2, S24, S31; A5 M-01, M-02, M-03, M-05, M-08, §3 E2 | Muhasebe | P0 | MUH-P0-02 (ÇK: SAH-P0-02, SEV-P0-03, SAT-P2-01) |
| **KVA-12** | **Gelen e-irsaliye** var mı, hangi entegratörden; mal kabulde mi muhasebede mi onaylanıyor? | (a) Kâğıt geliyor → manuel giriş + fotoğraf. (b) e-irsaliye geliyor, entegratör API'li → gelen belge kuyruğu → mal kabul taslağı; tedarikçi ürün adı ↔ malzeme eşleme (V03); (K) kabul/red yanıtı. (c) API yok → manuel, belge no ile eşleştirme | V10, V03, V30 | A5 M-04, M-06, §3 E1; A1 S10 | Muhasebe | P1 | MUH-P0-04 (ÇK: TES-P0-01) |
| **KVA-13** | Muhasebe **nerede ve hangi programla** yürüyor; hangi **entegrasyon seviyesi** gerçekçi (L0–L4)? | L0/L1 → yalnız dışa/içe aktarım, kod eşleme opsiyonel. L2 → muhasebe programı formatına uygun kod eşleme tabloları (malzeme/cari/proje) zorunlu. L3/L4 → Entegrasyon Kaydı, hata kuyruğu, "ana kaynak hangi sistem" kuralı (kartlar muhasebeden mi gelir) | V03, V07, V06, V30 | A5 M-09, M-10, §2, §3 L0–L4; A1 S19 | Muhasebe | P0 | MUH-P0-01 (ÇK: SAH-P0-02) |
| **KVA-14** | Stok **yalnız miktar** mı, **miktar + değer** mi izlenecek; değer gerekiyorsa yöntem yazılımda mı (ortalama/FIFO) muhasebede mi? | (a) Yalnız miktar → fiyat alanı yok, en basit. (b) Miktar + bilgi amaçlı son alış fiyatı → satırda birim fiyat; değerleme yok. (c) Değerleme (hareketli ortalama) → bakiyede değer. (d) FIFO → Maliyet Katmanı varlığı (en karmaşık). İade/fiyat farkı faturasının değeri etkileyip etkilemediği de bu karara bağlı | V12, V14, V06 | A1 P03, P06; A3 STK-19, STK-20, §6 #7–8; A5 M-08 | Sahip | P0 | SAH-P0-07 (ÇK: MUH-P0-05) |
| **KVA-15** | Her çıkış bir **projeye/maliyet merkezine** bağlanmalı mı; alt kırılım (blok/kat/iş kalemi) ve proje dışı merkezler (makine parkı, ofis) gerekli mi? | (a) Gerekmiyor → lokasyon = şantiye yeterli. (b) Proje zorunlu → satırda zorunlu maliyet merkezi. (c) Hiyerarşi → Proje 1-N Maliyet Merkezi; raporlar ağaç yapısında. (d) Proje kodu muhasebeyle eşleşmeli → Dış Kod eşleme | V06, V12, V05 | A1 P01, P02, P05; A3 STK-20, §6 #9; A5 M-09 | Şantiye | P0 | SAN-P0-02 (ÇK: MUH-P1-01) |
| **KVA-16** | Malzeme **ne zaman "harcandı"** sayılıyor: depodan/şantiyeye çıkışta mı, imalatta mı; küçük sarf toplu mu düşülüyor? | (a) Depodan çıkışta → şantiye stoku tutulmaz, transfer = sarf. (b) Şantiye stoku var, imalatta sarf → şantiye lokasyonu bakiyesi + ayrı sarf hareketi. (c) Hırdavat toplu → "şantiyeye gönder = sarf" kuralı, malzeme tipine göre bayrak | V13, V11, V14, V01 | A1 S27, S28, M05; A3 H04 | Şantiye | P1 | SAN-P0-05 (ÇK: DEP-P0-02) |
| **KVA-17** | **Negatif stoka** izin verilmeli mi (irsaliye sonradan gelince malzeme önce verilebiliyor mu)? | (a) Engelle → giriş gecikirse çıkış yapılamaz; saha pratiğiyle çatışabilir. (b) Uyar + izin ver → istisna raporu, sonradan mutabakat. (c) Yalnız belirli rol/lokasyonda izin → yetki kuralı | V14, V11, V24 | A3 STK-28, Z04, §6 #13; A1 S20 | Depo | P0 | DEP-P0-06 (ÇK: TES-P0-04) |
| **KVA-18** | Hareketler **geriye dönük düzeltilebilir** mi; düzeltme silme mi ters kayıt mı; muhasebe dönemi kapatılıyor mu? | (a) Serbest düzeltme → denetim izi zorunlu, muhasebe uyumsuzluğu riski. (b) Ters kayıt (R2) → iptal hareketi + orijinale referans. (c) Dönem kilidi → Dönem varlığı, kilit sonrası yalnız yetkili. Gecikmeli kayıt için gerçekleşme ≠ kayıt tarihi (R3) | V11, V27, V29 | A3 STK-26, STK-29, Z05, Z06, H18; A1 S04, S20, S39 | Muhasebe | P0 | MUH-P0-03 (ÇK: DEP-P1-03) |
| **KVA-19** | **Lot/parti, SKT, sertifika, demir etiket (İDİS)** takibi gerekli mi, hangi malzemelerde? | (a) Hayır → bakiye = malzeme × lokasyon. (b) Yalnız belge saklama → sertifika Ek olarak harekete bağlanır, lot yok. (c) Lot takibi → Lot varlığı, bakiye = malzeme × lokasyon × lot, malzeme bazlı "lot takipli" bayrağı; SKT uyarısı | V16, V14, V12, V26 | A3 STK-21, STK-23, STK-24, §6 #10; A1 S16, S23; A5 M-03 | Şantiye | P1 | SAN-P1-03 (ÇK: DEP-P2-01) |
| **KVA-20** | **Demirbaş/aletler** tekil (seri no) mi izlenecek; zimmet kişiye mi şantiyeye mi; kapsam içinde mi? | (a) Kapsam dışı → V18–V19 yok. (b) Miktarlı izleme → zimmet = transfer benzeri hareket. (c) Tekil → Demirbaş varlığı + durum + Zimmet (kişi/lokasyon) + Personel | V18, V19, V23 | A1 M07, K08; A3 STK-16, STK-22, H13–H14, §6 #11 | Depo | P1 | DEP-P1-02 (ÇK: SAH-P1-05) |
| **KVA-21** | Firmaya **ait olmayan stok** var mı (kiralık kalıp/iskele, emanet/konsinye, taşeronun kendi malı); kalıp/iskele öz mal mı? | (a) Yok → sahiplik boyutu yok. (b) Var → bakiyede sahiplik boyutu (öz mal/kiralık/emanet) (R5). (c) Kiralık takip isteniyor → Kira Sözleşmesi varlığı, parça listesi, iade kontrolü | V14, V20, V13 | A1 M08, M09, M13, K09; A3 STK-16, H15, §6 #12 | Şantiye | P1 | SAN-P1-01 (ÇK: DEP-P2-02) |
| **KVA-22** | **Talep ve sipariş** yazılı/kayıtlı mı; kısmi teslim ve sipariş–irsaliye–fatura eşleştirmesi isteniyor mu? | (a) Sözlü/WhatsApp, kayıt istenmiyor → V21–V22 yok; ikili irsaliye–fatura eşleşme yeterli. (b) Talep kaydı → Talep + onay. (c) Sipariş + açık bakiye → Sipariş Satırı 1-N Hareket Satırı. (d) Üçlü eşleştirme + tolerans → sipariş/irsaliye/fatura satır bağları | V21, V22, V10, V25 | A1 S01–S07, S13, S14, K06; A5 M-07 | Satın Alma | P1 | SAT-P0-01 (ÇK: SAT-P1-01) |
| **KVA-23** | Hangi hareketler **onaya** tabi (alım, fire, sayım farkı, transfer, iade), eşik var mı; teslim alan/kaydeden/onaylayan **ayrı kişiler** mi? | (a) Onay yok → hareket durumu yalnız aktif/iptal. (b) Tür bazlı onay → durum alanı (taslak/bekliyor/onaylı/red) + Onay Kaydı. (c) Tutar/miktar eşiği → Onay Kuralı + değer (KVA-14) gerekebilir. (d) Görevler ayrılığı → "oluşturan ≠ onaylayan" kuralı | V25, V11, V24 | A1 S03, G07; A3 STK-18, STK-27, Z03, Z11, Z12, §6 #14 | Sahip | P0 | SAH-P0-08 (ÇK: DEP-P0-08, DEP-P1-03) |
| **KVA-24** | **Kaç kişi** sistemi kullanacak, hangi rollerle; teslim alanlar (usta, bekçi, taşeron) kullanıcı mı yoksa yalnız isim mi? | (a) 1–3 kullanıcı, tek rol → basit yetki. (b) Rol bazlı + lokasyon kapsamı → Kullanıcı N-N Lokasyon. (c) Teslim alan kullanıcı değil → Personel varlığı ayrı (V23). Kullanıcı sayısı SaaS TCO karşılaştırmasını belirler | V24, V23, V05 | A1 G02, G06, G07, G13, K14; A3 STK-26, STK-27 | Sahip | P0 | SAH-P0-06 (ÇK: DEP-P1-03) |
| **KVA-25** | Kayıt anında şantiyede **internet** var mı; **offline** kayıt şart mı? | (a) İnternet var → çevrimiçi kayıt. (b) Kesintili → cihazda kuyruklanan taslak + senkron; kayıtlarda istemci kimliği/çakışma alanları, sunucu tarafı tekrar kontrolü. (c) Yok, büroda sonradan giriş → gecikme raporu (R3), offline gerekmez | V11, V27, V26 | A1 G01, G02, G08 | Şantiye | P0 | SAN-P0-04 (ÇK: DEP-P1-05, TES-P1-01 + sinyal gözlemi) |
| **KVA-26** | Mal kabulde **irsaliye miktarı ≠ sayılan/tartılan miktar** olunca ne yapılıyor; ret/karantina ve **kantar fişi** var mı? | (a) Fark tutulmuyor → tek miktar. (b) Fark tutuluyor → satırda irsaliye miktarı + kabul miktarı + fark nedeni. (c) Ret/karantina → durum veya karantina lokasyonu. (d) Kantar → Belge.tür=kantar fişi; dijital kantar varsa X1 entegrasyonu | V12, V10, V05, V26 | A1 S14–S16, M01; A3 STK-07, Z14, H03; A5 M-14, §3 X1 | Saha Teslim | P1 | TES-P0-02 (ÇK: SAT-P1-01, DEP-P0-04) |
| **KVA-27** | **Fire, hurda, kayıp** ayrı mı izlenecek; hurda satışı kaydı (gelir) gerekli mi? | (a) Tek "fire" → tek tür. (b) Ayrı türler + zorunlu neden kodu + onay. (c) Hurda satışı → hurda çıkışı + (K) Müşteri/alıcı ve tutar (KVA-01 ile kesişir) | V13, V11, V25 | A1 S34–S37, S39; A3 STK-15, H09–H11, Z11 | Depo | P1 | DEP-P0-09 (ÇK: MUH-P2-01, SAH-P0-10) |
| **KVA-28** | **Geçmiş veri** aktarılacak mı (kartlar, cari, proje, açık stok, geçmiş hareketler); açılış sayımı yapılabilir mi? | (a) Yalnız açılış sayımı → açılış hareket türü + sayım yapısı. (b) Kart/cari/proje Excel'den → içe aktarım şablonları + tekilleştirme. (c) Geçmiş hareketler de → tarihli açılış hareketleri, eski kod eşleme; veri temizliği eforu büyür | V01, V03, V07, V06, V17, V13 | A1 S18, S40; A3 STK-01; A5 §3 L1 | Sahip | P0 | SAH-P0-09 (ÇK: DEP-P0-03, MUH-P1-01) |
| **KVA-29** | **Yakıt ve makine sarfı** stok kapsamında mı; makine/araç bazında takip isteniyor mu? | (a) Kapsam dışı. (b) Yakıt litre stoku + makine bazlı dağıtım → Araç/Makine varlığı, maliyet hedefi, sayaç/saat alanı. (c) Araç üstü stok → Lokasyon.tip=araç | V28, V05, V12 | A1 M10, M11, K13, S12, P05 | Şantiye | P1 | SAN-P1-02 (ÇK: SAH-P1-05) |
| **KVA-30** | **Belgesiz/eksik belgeli** teslim oluyor mu; teslimde fotoğraf, imza, konum alınmalı mı (KVKK)? | (a) Her zaman belgeli → belge zorunlu alan. (b) Belgesiz olabilir → "belge bekleniyor" durumu + sonradan eşleme. (c) Foto zorunlu → Ek varlığı, saklama/imha süresi. (d) İmza görüntüsü/konum → kişisel veri alanları, aydınlatma; öneri: kullanıcı + zaman damgası yeterli | V10, V26, V23, V11 | A1 G03, G04, G05, G14, S17; A3 STK-26, Z02; A5 M-11 | Saha Teslim | P1 | TES-P0-03 (ÇK: SAH-P2-01) |
| **KVA-31** | **Satış çıkışında tartım/irsaliye kaynağı** nedir: irsaliyeyi kantar yazılımı mı kesiyor, yeni sistem mi; kantar fişi irsaliyeye nasıl bağlanıyor? | (a) Satış yok → madde düşer. (b) Kantar yazılımı irsaliyeyi kesiyor → yeni sistem irsaliye üretmez; kantar fişi/irsaliye no dış belge olarak satış çıkışına bağlanır, tonaj kantardan alınır (EK-04 X1 dosya/DB çekme). (c) Yeni sistem irsaliye kesiyor, kantar ayrı → satış çıkışı = Belge (sevk irsaliyesi) 1-1 Kantar fişi bağı, tonaj manuel veya EK-04 ile; e-irsaliye mükellefiyse E2 düzenleme yeni sistemde. (d) Tartım yok (adet/m³ satış) → kantar bağı yok, miktar irsaliyeden | V10 (Belge/Kantar fişi), V11–V13 (satış çıkışı), V08 (Müşteri), V30 | A1 M01, M14, H2; A3 H16, STK-07; A5 M-14, §3 X1, E2; A8-03 | Sevkiyat | P0-koşullu (yalnız KVA-01 "evet" ise) | SEV-P0-04 (ÇK: SEV-P0-01) |

---

## 2. Özet

| Gösterge | Değer |
|---|---|
| Toplam KVA | 31 |
| P0 | 17 kesin (KVA-01, 02, 03, 04, 05, 06, 10, 11, 13, 14, 15, 17, 18, 23, 24, 25, 28) + 1 koşullu (KVA-31, yalnız satış varsa) |
| P1 | 13 |
| Rol bazında P0 dağılımı | Sahip 5 (01, 14, 23, 24, 28) · Depo 4 (02, 06, 10, 17) · Şantiye 4 (03, 04, 15, 25) · Muhasebe 3 (11, 13, 18) · Satın Alma 1 (05) · Saha Teslim 0 · Sevkiyat 1 koşullu (31; KVA-01 "evet" ise Sevkiyat rolü açılır) |

**Zorunlu madde eşlemesi:** irsaliye bölünmesi → 05 · çoklu birim → 06 (+07) · iki adımlı transfer/transit → 10 · geriye dönük düzeltme → 18 · negatif stok → 17 · lot/seri → 19 (lot), 20 (seri) · değer/miktar → 14 · depoya girmeyen malzeme → 04 · taşeron lokasyonu → 03 · satış/müşteri → 01 (+31 satış tartım/irsaliye kaynağı) · e-irsaliye düzenleme → 11 · muhasebe entegrasyon seviyesi → 13 · offline → 25 · kullanıcı sayısı/rol → 24 · geçmiş veri → 28.

**A2'ye notlar:**
- KVA-01 ilk 15 dakikada sahibe sorulmalı; "evet" cevabı Sevkiyat rolünü ve KVA-11'i P0 yapar.
- KVA-11 ve KVA-13'ün mükellefiyet/program kısmı mali müşavire teyit ettirilmeli (A5 D1, D3).
- Beyan ≠ gerçek: KVA-05, 06, 10, 17, 18 için malzeme izi testinde belgeyle doğrulama önerilir (bir irsaliye + bir transfer + bir düzeltilmiş kayıt).


---

# A4 — Modül Kataloğu — A7'ye Girdi

**Hazırlayan:** A4 · **Tarih:** 2026-11-30 · **Saha ziyareti:** 2 Aralık 2026

> **Kapsam:** Fiyatlandırma için modül listesi, karmaşıklık, efor aralığı ve senaryo yerleşimi. Modül başlıkları A6 rakip matrisiyle birebir aynıdır. Teknoloji yığını ve ekran tasarımı yoktur.
> **Efor varsayımı `[TAHMİN]`:** Deneyimli **tek geliştirici**, **yapay zekâ desteği olmadan**. Modül eforu = modül içi detay analizi + geliştirme + geliştirici testi. Proje yönetimi, QA/UAT, dokümantasyon, kurulum, eğitim, veri aktarımı **modül dışıdır** (Bölüm 4).
> **İstisna:** MOD-13 (Muhasebe/e-irsaliye) A5 §3 seviye tablosunun aralıklarını **aynen** kullanır; A5 bu aralıklara test + dokümantasyon payını (%20–30) dahil ettiği için Bölüm 4'teki yüzdesel QA/dokümantasyon payı MOD-13'e **uygulanmaz**.
> **Karmaşıklık:** D = Düşük · O = Orta · Y = Yüksek. **Yerleşim:** T = Temel · O = Orta · K = Kapsamlı (MASTER_PROMPT A7 Görev 2). Bazı modüller kademelidir (a/b/c alt kapsamları farklı senaryolara girer).
> Firma hakkında hiçbir veri doğrulanmadı; tüm aralıklar saha sonrası güncellenecektir (Çıktı 5, Adım 8).

---

## 1. Ana Modüller (18)

| Modül ID | Modül | Kapsam | Karm. | Efor (adam-gün) `[TAHMİN]` + gerekçe | Bağımlılıklar | Efor/kapsamı değiştiren KVA cevabı | Yerleşim |
|---|---|---|---|---|---|---|---|
| MOD-01 | **Malzeme kartları** | Malzeme, grup, birim/dönüşüm, eş-ad/dış kod kartları + çekirdek ana veri (lokasyon, tedarikçi, proje kartları); arama, pasifleştirme, kart açma yetkisi | O | **8–14** — 6–8 ana veri varlığının listeleme/ekleme/düzenleme ekranları ve doğrulama kuralları; çoklu birim dönüşümü en riskli kısım | Kullanıcı-rol (MOD-08a) | KVA-06/07 tek birim → −2–3; tedarikçi bazlı katsayı +1–2 · KVA-08 nitelik yapısı +2–3 · KVA-02 raf hiyerarşisi +2–3 · KVA-09 kart onayı/eş-ad +1–2 · KVA-19 lot takibi: giriş/çıkış/transfer/sayım genelinde kesişen **+5–10** | T |
| MOD-02 | **Giriş/mal kabul** | Tedarikçiden depoya ve doğrudan şantiyeye giriş; irsaliye başlık+satır, belge no tekillik kontrolü, kabul miktarı, belgesiz giriş durumu | O | **6–10** — hareket çekirdeği (bakiye güncelleme, iptal/ters kayıt) bu modülde kurulur; diğer hareket modülleri bunu yeniden kullanır | MOD-01 | KVA-05 irsaliye bölünmesi +2–4 · KVA-04 doğrudan sarf türü +1–2 · KVA-26 kabul farkı/ret/karantina +1–3 · KVA-30 "belge bekleniyor" akışı +1–2 · KVA-14(b) satırda birim fiyat +1–2 | T |
| MOD-03 | **Çıkış/sarf** | Şantiyeye/kullanıma çıkış, teslim alan kişi, maliyet merkezi; neden kodlu stoktan düşme (fire/hurda/kayıp) | D–O | **4–7** — MOD-02 çekirdeğini kullanır; neden kodu ve teslim alan alanları eklenir | MOD-02 | KVA-15 zorunlu/hiyerarşik maliyet merkezi +1–3 · KVA-16 toplu sarf kuralı +1 · KVA-17 negatif stok kuralı +1–2 · KVA-27 ayrı türler + onay (onay MOD-08b'de) +0–1 · KVA-29 yakıt/makine bazlı dağıtım +3–5 | T |
| MOD-04 | **Transfer** | (a) Tek adımlı lokasyonlar arası transfer + yazdırılabilir sevk irsaliyesi çıktısı (VUK 230/5, A5 M-05). (b) Gönderen–alan iki adımlı transfer, transit lokasyon, bekleyen transfer listesi, fark kaydı | a: D · b: O | **a: 4–6 · b: +4–6** — (b) durum makinesi + transit bakiye + fark akışı | MOD-02, MOD-03; b için MOD-08b | KVA-10 tek adım → yalnız (a) · KVA-15 şantiyeler arası maliyet aktarımı +1–2 · KVA-11 e-irsaliye → MOD-13 (E2) | a: T · b: O |
| MOD-05 | **İade** | Şantiye→depo iadesi, depo/şantiye→tedarikçi iadesi; orijinal harekete referans; iade irsaliyesi çıktısı | D–O | **3–6** — MOD-02/04 çekirdeği üstüne iki yönlü tür + referans | MOD-02, MOD-04 | KVA-14(c/d) iadede değer düzeltmesi +1–2 · KVA-21 kiralık iadesi → EK-02 · KVA-03(c) taşeron iadesi +1 | O |
| MOD-06 | **Sayım** | Sayım planı (lokasyon/grup), sayım listesi, sayılan giriş, fark hesabı, onaylı düzeltme hareketi; açılış sayımı | O | **5–9** — sayım sırasında hareket dondurma/kesim zamanı mantığı ve fark onayı | MOD-02, MOD-08b (onay) | KVA-02 raf bazlı sayım +1–2 · KVA-19 lot bazlı sayım +1–2 · KVA-28 açılış sayımı bu modülle yapılır (dahil) | O |
| MOD-07 | **Raporlama/dashboard** | (a) Temel: lokasyon bazlı stok durumu, hareket listesi, malzeme kartı geçmişi, Excel/CSV dışa aktarım (= A5 L0). (b) Yönetici dashboard'u: şantiye bazlı özet, bekleyen işler, sayım farkları. (c) Gelişmiş: filtrelenebilir/parametrik raporlar, dönem karşılaştırma, fire/kayıp analizi | a: D · b: O · c: O | **a: 5–8 · b: +4–6 · c: +5–10** — (a) A5 L0'ın 2–4 g'ünü içerir | Tüm hareket modülleri | KVA-14 değer raporları → MOD-18 · KVA-15 hiyerarşik kırılım +1–3 · KVA-01 satış raporları → EK-01 | a: T · b: O · c: K |
| MOD-08 | **Kullanıcı-rol-onay** | (a) Kullanıcı, sabit roller, lokasyon/proje bazlı erişim. (b) Yapılandırılabilir yetki, hareket türü bazlı onay akışı, eşikler, görevler ayrılığı | a: D · b: O | **a: 3–5 · b: +6–10** | — | KVA-23 onay istenmiyor → (b) 2–3'e düşer; tutar eşiği +1–2 (KVA-14 gerekir) · KVA-24 çok rol + lokasyon kapsamı üst bant | a: T · b: O |
| MOD-09 | **Mobil/barkod-QR** | Giriş, çıkış, transfer kabul, sayım işlemlerinin telefonda kullanılabilir hâli; barkod/QR etiket üretimi-basımı ve kamera ile okutma | O | **9–15** — mobil uyumlu iş akışları 5–8 + etiket üretimi/okutma 4–7. Mağaza uygulaması (yerel mobil uygulama) istenirse +8–15 ayrıca | MOD-02–06 | KVA-25 offline → MOD-15 · KVA-02 raf etiketi +1 · KVA-24 teslim alan kullanıcı değil → isim/imza alanı +1 · KVA-30 foto → MOD-10a | O |
| MOD-10 | **Belge fotoğrafı/OCR** | (a) Harekete/belgeye fotoğraf ve dosya ekleme, görüntüleme, saklama süresi. (b) OCR: irsaliye fotoğrafından alan çıkarma (belge no, tedarikçi, satırlar) | a: D · b: Y | **a: 2–4 · b: 8–15** — (b) farklı tedarikçi irsaliye formatları, el yazısı, satır–malzeme eşleme belirsiz; 3. taraf servis maliyeti ve KVKK (yurt dışı aktarım, A5 M-13) ayrıca | a: MOD-02; b: MOD-10a, MOD-01 (eş-ad) | KVA-30 foto zorunluluğu (a) kapsamını belirler · KVA-12 gelen e-irsaliye API'li ise (b) büyük ölçüde gereksiz | a: O · b: opsiyonel (K'ya ek) |
| MOD-11 | **Satın alma talebi** | Şantiyeden talep, talep onayı, "depoda var mı" görünürlüğü, talep→sipariş, açık sipariş/kısmi teslim takibi | O | **8–14** — talep + sipariş iki belge akışı, kısmi teslim bakiyesi | MOD-01, MOD-02, MOD-08b | KVA-22(a) → modül düşer · KVA-22(d) üçlü eşleştirme + tolerans **+8–15** (A5 M-07; opsiyonel) · KVA-05 toplu alım bölme +1–2 | K |
| MOD-12 | **Demirbaş/zimmet** | Seri no'lu demirbaş kartı, durum (sağlam/arızalı/tamirde/kayıp), kişiye/şantiyeye zimmet ve iade, zimmet listesi | O | **6–10** — miktarlı stoktan ayrı tekil varlık yaşam döngüsü | MOD-01, MOD-08a | KVA-20(a) → modül düşer · KVA-20(b) miktarlı zimmet → 3–5 | K |
| MOD-13 | **Muhasebe/e-irsaliye entegrasyonu** | Kapsamlı paket: muhasebeye **L2 dosya** veya **L3 tek yönlü API** + **E1 gelen e-irsaliye çekme**. L0 MOD-07a'da, L1 MOD-14'te | Y | **18–50** = L2–L3 (8–30) + E1 (10–20); A5 §3 aralıkları, test+dok dahil | MOD-01 (kod eşleme), MOD-02, MOD-04 | KVA-13 L0/L1 yeterli → modül 0 (yalnız E1 kalabilir) · L4 çift yönlü → L3 yerine 25–45 · KVA-11(c) **E2 e-irsaliye düzenleme/yanıt +15–25** (koşullu) · KVA-12(a/c) → E1 düşer · Dış sistemlere açık API istenirse +5–10 (opsiyonel) | K |
| MOD-14 | **Excel import** | Malzeme, cari, proje, lokasyon kartları ve açılış stokunun şablonla yüklenmesi; doğrulama ve hata raporu (= A5 L1) | D | **3–6** — A5 L1; veri temizliği hariç (Bölüm 4) | MOD-01 | KVA-28(c) geçmiş hareket aktarımı +2–4 · KVA-09 kod eşleme şablonu +1 | T |
| MOD-15 | **Offline** | Şantiyede internet yokken mobil kayıt, cihazda kuyruk, bağlantı gelince senkron, çakışma/tekrar kontrolü | Y | **12–25** — senkron + çakışma çözümü + cihazda ana veri önbelleği; test maliyeti yüksek | MOD-09, MOD-02–06 | KVA-25(a/c) → modül düşer; yalnız mal kabul/çıkış için offline → alt bant | K |
| MOD-16 | **Bildirimler** | (a) Uygulama içi: onay bekleyen, transit bekleyen, belge bekleyen listeleri. (b) E-posta/anlık bildirim, min stok uyarısı | D | **a: 2–3 · b: +2–4** | MOD-08b, MOD-04b | KVA-23 onay yok → (a) küçülür · Min stok (V15) istenmezse (b) alt bant | a: O · b: K |
| MOD-17 | **Audit log** | (a) Hareket oluşturma/iptal izi, silme yasağı, ters kayıt. (b) Alan bazlı değişiklik izi (önce/sonra), log raporu | D | **a: 2–3 · b: +2–3** | MOD-02 | KVA-18(a) serbest düzeltme → (b) zorunlu · KVA-18(c) dönem kilidi +1–2 | a: T · b: O |
| MOD-18 | **Proje/şantiye maliyet** | Hareket satırında değer, hareketli ortalama maliyet, proje/maliyet merkezi bazlı malzeme maliyet raporu, transferde maliyet aktarımı | O–Y | **8–15** — değerleme mantığı + iade/fiyat farkı etkileri + raporlar | MOD-02–05, MOD-07 | KVA-14(a) yalnız miktar → modül 3–5'e iner (miktar bazlı proje raporu) · KVA-14(d) FIFO +5–8 · KVA-15 hiyerarşi +2–4 · KVA-03(d) hakediş kesintisi → EK-03 | K |

---

## 2. Koşullu Ek Modüller (senaryo toplamlarına dahil değil)

| Modül ID | Modül | Tetikleyen KVA | Kapsam | Karm. | Efor `[TAHMİN]` + gerekçe | Bağımlılıklar | Önerilen yerleşim |
|---|---|---|---|---|---|---|---|
| EK-01 | **Satış/sevkiyat** | KVA-01(b), KVA-31 (irsaliyeyi kantar yazılımı keserse irsaliye üretimi düşer, alt bant) | Müşteri kartı, satış çıkışı, sevk irsaliyesi çıktısı, fiyat listesi; (K) müşteri siparişi/rezerv. Cari/tahsilat muhasebede kalır | Y | **12–22** — yeni belge akışı + fiyat + rapor; sipariş/rezerv yoksa alt bant. e-irsaliye düzenleme MOD-13 E2 ile ayrıca | MOD-01, MOD-03, (E2) | Doğrulanırsa Orta'dan itibaren zorunlu |
| EK-02 | **Kiralık ekipman/kalıp-iskele** | KVA-21(c) | Kira sözleşmesi, parça listesi, şantiyede bulunan miktar, iade kontrolü, eksik parça raporu; öz mal kalıp/iskele dönüşlü takibi | O | **6–12** — sahiplik boyutu bakiye mantığına dokunur | MOD-01, MOD-04, MOD-05 | Orta veya Kapsamlı (sahiplik boyutu Temel'de modele konursa sonradan eklemek ucuzlar) |
| EK-03 | **Taşeron malzeme & hakediş kesintisi** | KVA-03(c/d) | Taşeron lokasyonu, taşeron bazlı çıkış/iade raporu, teorik sarf girişi ile karşılaştırma, kesinti tutarı raporu (hakediş hesabı değil) | O | **5–10** — kesinti tutarı için değer (MOD-18) gerekir | MOD-03, MOD-05, MOD-18 | Kapsamlı |
| EK-04 | **Kantar entegrasyonu** | KVA-26(d), KVA-31 (satış çıkışında kantar fişi–irsaliye bağı) | Kantar yazılımından tonaj/plaka/fiş no çekme (A5 X1) | O–Y | **5–15** — dosya izleme alt bant, seri port/veritabanı üst bant (A5 §3). Kantar yoksa 0: fotoğraf + tonaj alanı MOD-02'de | MOD-02 | Kapsamlı'ya opsiyonel |

**Diğer opsiyoneller (toplama dahil değil):** MOD-10b OCR 8–15 · üçlü eşleştirme 8–15 · E2 15–25 · L4 (L3 yerine) +10–15 fark · dış API 5–10 · yerel mobil uygulama +8–15 · araç takip (A5 X2) 5–10, MVP dışı.

---

## 3. Senaryo Yerleşimi ve Modül Toplamları `[TAHMİN]`

| Senaryo | Dahil modül/alt kapsamlar | Bu kademenin eki (adam-gün) | Kümülatif modül toplamı |
|---|---|---|---|
| **Temel** | MOD-01, 02, 03, 04a, 07a, 08a, 14, 17a | 8–14 + 6–10 + 4–7 + 4–6 + 5–8 + 3–5 + 3–6 + 2–3 = **35–59** | **35–59** |
| **Orta** | Temel + MOD-04b, 05, 06, 07b, 08b, 09, 10a, 16a, 17b | 4–6 + 3–6 + 5–9 + 4–6 + 6–10 + 9–15 + 2–4 + 2–3 + 2–3 = **37–62** | **72–121** |
| **Kapsamlı** | Orta + MOD-07c, 11, 12, 13, 15, 16b, 18 | 5–10 + 8–14 + 6–10 + 18–50 + 12–25 + 2–4 + 8–15 = **59–128** | **131–249** |

- Toplamlar yalnız modül eforudur; modül dışı kalemler (Bölüm 4) ve risk payı eklenmeden fiyat hesaplanmaz.
- Kapsamlı'nın genişliği büyük ölçüde MOD-13 (entegrasyon seviyesi) ve MOD-15 (offline) belirsizliğinden gelir; KVA-13 ve KVA-25 sahada netleşince aralık ~%30–40 daralır `[TAHMİN]`.
- KVA-01 "evet" ise EK-01 (12–22) + çoğu durumda E2 (15–25) eklenir: bu tek cevap modül toplamını **27–47 adam-gün** büyütebilir.
- Senaryo tanımları MASTER_PROMPT A7 Görev 2 ile uyumludur; tek sapma: tek adımlı transfer + yazdırılabilir sevk irsaliyesi (MOD-04a) Temel'e alındı, çünkü "çoklu lokasyon stoku" ve VUK 230/5 bunu gerektirir (A5 M-05).

---

## 4. Modül Dışı Kalemler `[TAHMİN]`

| Kalem | Kapsam | Efor | Gerekçe / değiştiren KVA |
|---|---|---|---|
| Saha sonrası analiz ve gereksinim dokümanı | Çıktı 5 Adım 1–7: bulgular, as-is/to-be, kullanıcı hikâyeleri, veri sözlüğü, kavramsal model | 4–8 adam-gün | Bulgu kalitesi ve ek görüşme ihtiyacı |
| Proje yönetimi ve iletişim | Planlama, haftalık durum, değişiklik yönetimi, müşteri toplantıları | Modül toplamının %10–15'i | Karar verici sayısı, müşteri erişilebilirliği |
| Test/QA ve UAT desteği | Senaryo bazlı uçtan uca test, kabul testi hazırlığı ve desteği (geliştirici testi hariç) | Modül toplamının %15–20'si (MOD-13 hariç) | Rol/onay ve offline varsa üst bant |
| Teknik altyapı ve kurulum | Ortamlar, dağıtım, yedekleme, SSL, izleme | 3–6 adam-gün (yerel sunucu tercihinde 5–10) | Barındırma tercihi (teknik ön koşul T-05) |
| Dokümantasyon | Rol bazlı kısa kullanım kılavuzu, yönetici/teknik doküman | 2–5 adam-gün | Rol sayısı (KVA-24) |
| Eğitim | Rol bazlı yerinde/uzaktan eğitim, eğitici materyal | 2–6 adam-gün | Kullanıcı sayısı, lokasyon sayısı, teknoloji yatkınlığı (KVA-24, A1 G02) |
| Veri aktarımı ve temizlik | Mükerrer kart tekilleştirme, kod eşleme (malzeme/cari/proje), Excel düzeltme | 3–15 adam-gün | KVA-09, KVA-28; A5 M-09 kod temizliği (+3–8) bu kalemin içindedir |
| Açılış sayımı desteği | Sayım planı, sayım listeleri, sonuçların yüklenmesi (sayım işgücü müşteriye ait) | 2–6 adam-gün | Lokasyon sayısı (KVA-02) |
| Pilot, paralel çalışma, ilk dönem destek | Tek depo/şantiye pilotu, paralel dönem, ilk 2–4 hafta yoğun destek | 4–10 adam-gün | Lokasyon sayısı, benimseme |
| KVKK/idari destek | Aydınlatma metni girdileri, yurt dışı bulutta standart sözleşme süreci desteği; hukuki içerik müşteri sorumluluğu | 0–2 adam-gün | Barındırma yeri (A5 M-11, M-13) |
| Risk payı | Belirsizlik payı | A7 kararı; öneri %15–25 (saha sonrası düşer) | KVA'ların kapanma oranı |
| Donanım | Etiket yazıcı, el terminali, etiket sarfı | Efor değil; ayrı fiyat kalemi (A6/A7) | MOD-09 kapsamı |

---

## 5. Açık konular
- Mobil kullanımın yerel uygulama mı, mobil uyumlu web mi olacağı bir teknoloji kararıdır, bu aşamada verilmedi; MOD-09 aralığı mobil uyumlu iş akışını varsayar, yerel uygulama ayrı opsiyondur.
- MOD-13'ün alt bandı (L2) muhasebe programının içe aktarım formatına bağlıdır; program/sürüm sahada öğrenilmeden L2/L3 seçimi yapılamaz (A5 D5).
- Lot takibi (KVA-19) birden fazla modülü etkileyen kesişen bir maliyettir; "evet" ise Temel'e bile +5–10 eklenir.

