# SABAH ÖZETİ — 30 Kasım 2026

İş tamamlandı. Tüm fazlar bitti; son kalite kontrolü (Kapı 3) geçti. Saha ziyareti: **2 Aralık 2026 Çarşamba**.

## Ne üretildi, nerede
| Klasör | İçerik |
|---|---|
| `02_SAHA_PAKETI/` | **Yazdırılacak saha paketi.** A1 Yönetici özeti · A2 Ziyaret planı · A3 Soru seti (saha kartı) · A4 Belge listesi · A5 Şablonlar · A6 Ziyaret sonu kontrol · A7 Fiyat sorulursa. **Tek dosyada yazdırmak için: `SAHA_PAKETI_YAZDIR.html`** (tarayıcıda açın → Ctrl+P → A4) |
| `03_ANALIZ_TICARI/` | B1 Dönüşüm metodolojisi + veri modeli · B2 Piyasa/rakip analizi · B3 Fiyatlandırma + ROI · B4 Riskler + mevzuat · B5 Yol haritası · `Fiyat_ROI_Modeli.xlsx` (formüllü) |
| `04_EKLER/` | C1 Kaynaklar (~95 URL) · C2 Doğrulanamayanlar ve tahminler · C3 Açık konular · C4 Denetim özeti · C5 Tam soru seti (md + xlsx) |
| `00_YONETIM/` | DURUM, KARAR_GUNLUGU (19 + 7 karar), A8 denetim raporu, GUC_AYARI_ESKI |

## Kesin olanlar / tahmin olanlar
- **Kaynaklı:** Piyasa fiyatlarının %88'i sayfası açılarak görüldü (30.11.2026). Bunlardan 7 tanesi denetimde yeniden açılıp doğrulandı. e-İrsaliye eşiği (10 M TL hasılat) ve sevk irsaliyesi kuralı da kaynaklı, ancak ikincil kaynaklardan.
- **Tahmin:** Efor, günlük ücret, teklif bandı, bakım oranı, ROI ve takvim süreleri. ROI hayali bir örnek firma üzerinden hesaplandı.
- **Sarıpekmez hakkında doğrulanmış tek bilgi yok.** Tedarik/satış izlenimi de dahil her şey sahada sorulacak.

## Önemli kararlar
1. **Tek teklif kuralı.** Kırmızı 6 maddeden biri eksikse teklif verilmez: satış, muhasebe, e-irsaliye/İDİS, karar verici, lokasyon, kullanıcı. Kontrol listesindeki 22 maddenin en az 18'i cevaplıysa varsayımlı aralık teklifi verilir. Tamamı doğrulanmışsa ve mali müşavir de teyit ettiyse kesin teklif verilir.
2. **Önerilen ticari model: fazlı başlangıç.** Faz 1 Temel kapsamla, 1 depo + 1 şantiyede pilot olarak yürür. Kaynak kod müşteriye teslim edilir; genel çekirdek sizde kalır.
3. **Tek adımlı transfer ve sevk irsaliyesi çıktısı Temel kapsama alındı.** Sevk irsaliyesi mevzuat gereği.
4. **Muhasebe entegrasyonu ilk sürümde yalnız Excel seviyesinde.** API ayrı bir faz olacak.

**Önerilen teklif bandı (KDV hariç):** Temel 0,85–1,10 M · Orta 1,50–1,95 M · Kapsamlı 2,70–3,45 M TL. Yıllık bakım %15–20.

## Ziyaretten önce mutlaka okuyun — 5 nokta
1. **İlk 15 dakikada öğrenin: firma malzeme satıyor mu?** Cevap evetse kapsam ve fiyat en çok burada değişir (+0,34–0,62 M TL).
2. **Muhasebe dışarıdaysa mali müşaviri ziyaret sırasında arayın.** Telefon Kartı saha kartının son sayfasında. Konu e-irsaliye ve İDİS mükellefiyeti. Müteahhitlerin 1 M TL e-irsaliye kuralına girip girmediği doğrulanamadı.
3. **Dürüst bulgu: 3 ve 5 yıllık toplam maliyette hazır ürün her senaryoda daha ucuz.** Özel yazılımın gerekçesi ancak sahada görülecek uyum açıkları olabilir: şantiye, transfer, birim, onay. Fiyat sorulursa yalnız A7 sayfasındaki aralıkları söyleyin, kesin rakam vermeyin.
4. **2 saatlik ziyaret 26 soruya göre planlandı (★2S).** Süre 2 saatse kapanışta ikinci görüşmenin tarihini mutlaka alın.
5. **Tarihleri teyit edin.** Eksik listesi 4 Aralık, belgeler 9 Aralık olarak yer tutucu yazıldı. Sahada "1 hafta içinde kapsam önerisi, belgeler tamamlanınca ~2 hafta içinde teklif" denecek. Ayrılmadan Ziyaret Sonu Kontrolü'nü (A6) doldurun.

## Tamamlanamayan / dikkat
- **Formüllü Excel'ler hiç açılıp hesaplatılmadı.** Ortamda Excel yok. Rakamlar Python ile çapraz kontrol edildi. Dosyayı Excel'de bir kez açıp kaydedin.
- **Word ve PDF üretilmedi.** Gerekli kütüphane yok, kurulum yapılmadı. Yazdırmak için HTML dosyası var.
- **Bazı resmi metinler açılamadı:** GİB tebliğ PDF'i ve KVKK sitesi. Bunlar ikincil kaynaklarla desteklendi; liste C2'de.
- **Şablon 6 (ölçek/ROI formu) tek sayfaya sığmıyor.** Önlü arkalı basın.
- **Güç ayarı:** Uyku ve ekran kapanma zaten "asla" idi. Değişiklik olmadı (`GUC_AYARI_ESKI.txt`).
