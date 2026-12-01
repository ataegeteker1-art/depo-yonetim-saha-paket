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
