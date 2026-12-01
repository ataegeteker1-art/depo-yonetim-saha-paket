# B5 — Saha Ziyareti Sonrası Yol Haritası

Sarıpekmez İnşaat – Dijital Depo ve Malzeme Yönetimi · Keşif aşaması · Hazırlanma: 30 Kasım 2026

> **Kod açıklaması:** Metindeki A1–A8 kodları çalışma dosyalarına atıftır: A1 = Senaryo haritası (S/M/G/P/K/H), A2 = Saha görüşme paketi (soru ID'leri), A3 = Stok kontrol haritası (STK/H/Z), A4 = Veri modeli, kritik veri alanları (KVA), modül kataloğu (MOD/EK), A5 = Mevzuat ve entegrasyon haritası (M/D), A6 = Piyasa veri tabloları ve rakip matrisi, A7 = Fiyatlandırma modeli, A8 = Kalite denetimi. Ham dosyalar: `01_AGENT_CIKTILARI/`.


---

# Çıktı 10 — Saha Ziyareti Sonrası Yol Haritası

**Dayanak:** Çıktı 5 (dönüşüm metodolojisi, 8 adım), Çıktı 8 (fiyat modeli; önerilen ticari model: fazlı teslim + tek seferlik), Çıktı 9 (riskler).
**Not:** Takvim önerisidir `[VARSAYIM]`; firmanın karar süreci ve bütçe beklentisi sahada netleşince güncellenir. Tarihler ziyaret günü (2 Aralık 2026 Çarşamba) baz alınarak verilmiştir.

---

## 1. Ziyaret sonrası ilk 48 saat (2–4 Aralık 2026)

| # | İş | Çıktı | Sorumlu | Karar noktası / kontrol |
|---|---|---|---|---|
| 1.1 | Gün sonu özet formunu aynı gün doldur; fotoğraf/belge dosyalarını adlandır (belge türü + tarih + sıra) | Gün sonu özeti, belge envanteri | Not tutucu | Her fotoğraf bir envanter satırına bağlı mı? |
| 1.2 | Ziyaret sonu kontrol listesindeki (Çıktı 6) ❌ ve 🟡 maddeler için takip mesajı/e-postası hazırla ve gönder | Eksik belge/bilgi talep listesi (kimden, ne, ne zamana) | Görüşmeci | Kırmızı çizgi maddelerinden eksik var mı? Varsa 1 hafta içinde telefon/ikinci kısa ziyaret planla |
| 1.3 | Ham notları soru ID'sine göre temize çek; kişisel verileri maskele | Temiz notlar | Not tutucu | Çıktı 5 Adım 1 kontrol kriteri |
| 1.4 | Bulgu kayıtlarını oluştur (7.2 şeması), her birine kanıt etiketi ver: `[SAHADA-DOĞRULANDI]` / `[BEYAN]` | Bulgu listesi | Analist | Çıktı 5 Adım 2: her P0 kritik veri alanı için en az bir bulgu veya "Bilinmiyor" |
| 1.5 | Teşekkür mesajı + "1 hafta içinde kapsam önerisi; belgeler tamamlandıktan sonra yaklaşık 2 hafta içinde yazılı teklif" taahhüdü (sahada söylenen cümleyle aynı) | Mesaj | Görüşmeci | — |

## 2. Birinci hafta (5–11 Aralık 2026)

| # | İş | Çıktı | Sorumlu | Karar noktası / kontrol |
|---|---|---|---|---|
| 2.1 | As-is süreç haritaları (giriş, çıkış, transfer, iade, sayım; doğrulanırsa satış/sevkiyat) | As-is tabloları | Analist | 3 malzeme izi haritayla çelişmiyor mu? |
| 2.2 | To-be süreç + iş kuralları | Hedef süreç, iş kuralı listesi | Analist | Her to-be adımı bir problemi çözüyor veya mevzuat gereği mi? |
| 2.3 | Gereksinim listesi (kullanıcı hikâyesi + MoSCoW, 7.4 şeması) | Gereksinim kayıtları | Analist | Her Must'ın kaynak bulgusu var mı? |
| 2.4 | Veri sözlüğü + kavramsal modelin teyidi (hipotez modelden sapmalar) | Veri sözlüğü, güncel varlık modeli | Yazılım mimarı | Her kritik veri alanı cevabı modele işlendi mi? |
| 2.5 | **Hazır ürün kontrolü:** Sahada çıkan Must gereksinimlerle en yakın 2–3 hazır ürünün demo/deneme sürümünü karşılaştır | Uyum tablosu (hazır ürün karşılıyor / karşılamıyor) | Analist | **Karar noktası K1:** Hazır ürün Must'ların büyük kısmını karşılıyorsa → firmaya dürüstçe söyle; özel yazılım yerine kurulum/uyarlama/danışmanlık teklifi değerlendir |
| 2.6 | Kapsam dondurma kontrol listesi (Çıktı 5 §6) + **Teklif kuralı** | Kapsam içi / dışı listesi | Proje yöneticisi | **Karar noktası K2 (teklif kuralı):** *Teklif yok* → satış/sevkiyat kapsamı, e-irsaliye/İDİS durumu, muhasebe entegrasyon seviyesi, lokasyon/kullanıcı yapısı veya karar verici bilinmiyorsa. *Varsayımlı aralık teklif* → bunlar yalnız beyan ise veya diğer P0 bilgiler eksikse ama P0'ların ≥%80'i kapandıysa. *Kesin teklif* → tüm P0'lar doğrulandı + mali müşavir teyidi |
| 2.7 | Fiyat güncellemesi (Çıktı 8 §12: kritik veri alanı cevabı → Δ adam-gün → Δ teklif) | Güncel efor ve teklif aralığı | Fiyatlandırma | Risk payı, P0 kapanma oranına göre ayarlandı mı? |
| 2.8 | e-İrsaliye/İDİS mükellefiyetini firmanın mali müşaviriyle teyit et | Teyit notu | Görüşmeci | Entegrasyon modülü kapsama girer mi? |

## 3. Teklif hazırlığı ve sunumu (2. hafta: 14–18 Aralık 2026)

| # | İş | Çıktı | Sorumlu | Karar noktası |
|---|---|---|---|---|
| 3.1 | Teklif dokümanı: amaç, mevcut durum özeti (doğrulanmış bulgulardan), önerilen çözüm, fazlar, kapsam içi/dışı, varsayımlar, takvim, bedel (KDV hariç, ödeme planı), bakım/destek, IP/kaynak kod maddesi, kabul kriterleri | Teklif | Proje yöneticisi | Teklif öncesi netleşecekler listesi (Çıktı 9) kapandı mı? |
| 3.2 | Sunum toplantısı (karar verici + günlük kullanıcı temsilcisi birlikte) | Toplantı notu | Ekip | **Karar noktası K3:** Firma fazlı başlangıcı kabul ediyor mu? Pilot lokasyon seçimi |
| 3.3 | Revizyon ve sözleşme | İmzalı sözleşme | — | Ödeme planı, kabul kriterleri, veri aktarımı sorumluluğu yazılı mı? |

## 4. Önerilen geliştirme fazları `[VARSAYIM]` — saha sonrası güncellenecek

| Faz | Kapsam (Çıktı 8 senaryoları) | Pilot | Tahmini süre `[TAHMİN]` | Çıkış kriteri / karar noktası |
|---|---|---|---|---|
| **Faz 0 — Hazırlık** | Malzeme listesinin temizlenmesi (mükerrer kart birleştirme, birim/dönüşüm tanımı), lokasyon ve kullanıcı listesi, açılış stoku sayım planı | — | 1–2 hafta (firma emeği ağırlıklı) | Temiz malzeme listesi firma tarafından onaylandı |
| **Faz 1 — Temel (MVP)** | Malzeme kartları, giriş/mal kabul, çıkış/sarf (fire/kayıp düşümü dahil), tek adımlı transfer + sevk irsaliyesi çıktısı, çoklu lokasyon stoku, basit raporlar, Excel aktarımı, temel kullanıcı yönetimi | **1 merkez depo + 1 şantiye** | Geliştirme 6–10 hafta + pilot 4 hafta | Pilot sonunda: kayıt dışı hareket oranı, sayım farkı ve kullanıcı geri bildirimi ölçülür. **K4:** Faz 2'ye geçiş kararı |
| **Faz 2 — Orta ekleri** | İki adımlı onaylı transfer, iade ve sayım modülleri, onaylı fire akışı, rol-yetki-onay, mobil + barkod/QR, belge fotoğrafı, yönetici paneli | Tüm lokasyonlara yayılım | 8–12 hafta | Tüm lokasyonlar sistemde; paralel kâğıt kayıt dönemi bitti |
| **Faz 3 — Kapsamlı ekleri** | Muhasebe/e-irsaliye entegrasyonu, satın alma talebi/onay, demirbaş/zimmet, proje maliyet raporları, offline mobil, gelişmiş raporlama; doğrulanırsa satış/sevkiyat, kiralık ekipman, taşeron, kantar | — | 10–16 hafta | Firmanın "6 ay sonra başarı" kriteri ölçülür |

**Geçiş (sisteme geçiş) ilkeleri:**
- Açılış stoku fiziksel sayımla girilir; geçmiş hareketler yalnızca firmanın gerçekten ihtiyaç duyduğu dönem kadar aktarılır (sahada netleşecek).
- Pilot lokasyonda 2–4 hafta paralel çalışma (kâğıt + sistem); sonra kâğıt kayıt kapatılır.
- Eğitim rol bazlı ve kısa (depo/şantiye kullanıcısı ≤1 saat, yönetici ≤1 saat); ilk 2 hafta yerinde/uzaktan destek.

## 5. Karar noktaları özeti

| Kod | Ne zaman | Soru | Olası sonuç |
|---|---|---|---|
| K1 | 1. hafta | Hazır ürün sahada çıkan Must ihtiyaçları karşılıyor mu? | Evet → hazır ürün + uyarlama/danışmanlık önerisi; Hayır → özel yazılım teklifi |
| K2 | 1. hafta | Teklif kuralı (bkz. 2.6) ve kapsam dondurma listesi | Teklif yok → ek bilgi turu, teklif ertelenir · Varsayımlı aralık teklif → varsayımlar teklifte yazılı · Kesin teklif → 3. adıma geç |
| K3 | Teklif sunumu | Fazlı başlangıç ve pilot lokasyon kabul mü? | Evet → Faz 0–1 sözleşmesi |
| K4 | Pilot sonu | Pilot başarı ölçütleri tuttu mu? | Evet → Faz 2; Hayır → düzeltme sprinti |

