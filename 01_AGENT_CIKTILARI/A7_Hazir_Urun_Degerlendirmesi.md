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
