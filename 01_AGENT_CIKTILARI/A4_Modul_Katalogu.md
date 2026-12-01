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
