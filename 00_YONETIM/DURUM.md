# DURUM — Sarıpekmez Depo Yönetimi Keşif Çalışması

Son güncelleme: 2026-11-30 (TAMAMLANDI)
Ana talimat: `MASTER_PROMPT.md` (proje kökü)
Saha ziyareti: 2 Aralık 2026 Çarşamba

## Bağlam özeti (10 satır)
1. Müşteri adayı: Sarıpekmez İnşaat, Eskişehir. Tek ön görüşme yapıldı.
2. Depo ve malzeme hareketleri büyük ölçüde manuel takip ediliyor (beyan, doğrulanmadı).
3. Değerlendirilen çözüm: firmaya özel depo/malzeme yönetim yazılımı.
4. Bu çalışma = gereksinim keşfi + ileride verilecek ticari teklifin hazırlığı.
5. Hipotez (doğrulanmadı): firmanın önemli işi hammadde/malzeme tedariki olabilir → satış/sevkiyat modülü gerekebilir.
6. Bilinmeyen: büyüklük, çalışan, depo/şantiye sayısı, kalem sayısı, hacim, yazılımlar, organizasyon, bütçe, karar verici.
7. Varsayım yasağı: firma hakkında doğrulanmamış hiçbir şey gerçek gibi yazılmaz; her iddia etiketlenir.
8. Öncelik: P0 Saha Paketi > P1 fiyat sorulursa sayfası > P2 analiz/ticari paket.
9. 1 orkestratör + 8 agent; Faz 1'de A1/A3/A5/A6 paralel, Faz 2'de A4→A2, A7; Faz 3 A8 denetim.
10. Çıktılar Markdown; klasörler 00–04.

## Faz durumu
| Faz | Durum | Not |
|---|---|---|
| Faz 0 – Hazırlık | ✅ Tamamlandı | Klasörler, brifing, DURUM, KARAR_GUNLUGU |
| Faz 1 – A1, A3, A5, A6 (paralel) | ✅ Tamamlandı | A1 A3 A5 A6 hepsi diskte |
| Kapı 1 | ✅ Geçti | Ana tablolar etiketli; A6 [KAYNAKLI] %88 (>%80); çeşitlilik hedefleri tuttu (SaaS 7, inşaat 5, özel gel. 13 kaynak) |
| Faz 2 – A4 → A2, A7 | ✅ Tamamlandı | A4 (30→31 KVA, 17 P0 + 1 koşullu), A2 (revizyon sonrası 73 soru: P0 42, P1 22, P2 9), A7 (md×4 + xlsx), A0 Çıktı 10 taslağı |
| Kapı 2 | ✅ Geçti | KVA→soru %100; 23 başlık karşılandı (20 ve 22 yalnız P1); rol başı P0 max 10; senaryolar A4 ile birebir (A8 teyit edecek) |
| Faz 3 – A8 denetim + saha provası | ✅ | 25 bulgu: Kritik 4, Önemli 11, Küçük 10; Kapı 3 geçmedi → revizyon |
| Faz 4 – Revizyon | ✅ Tur 1 tamam | A2, A4, A6, A7, A0 tüm bulguları işledi | En fazla 2 tur |
| Faz 5 – Konsolidasyon (Paket A, B, C) | ✅ | 02_SAHA_PAKETI A1–A7 + SAHA_PAKETI_YAZDIR.html; 03_ANALIZ_TICARI B1–B5 + xlsx; 04_EKLER C1–C3, C5 (md+xlsx); C4 ✅ |
| Faz 6 – Son kontrol + SABAH_OZETI | ✅ | Kapı 3 GEÇTİ; 24/25 kapandı, 1 kısmen (xlsx önbellek); F1–F3 küçük bulgular orkestratörce kapatıldı; SABAH_OZETI yazıldı |

## Bağımlılıklar
- A4 ← A1, A3, A5
- A2 ← A1, A3, A4, A5
- A7 ← A6, A4 (modül kataloğu)
- A8 ← tümü

## Açık sorunlar
- Yok. Bekleyen tek kullanıcı aksiyonu: xlsx dosyalarını Excel ile bir kez açıp kaydetmek; takip tarihlerini teyit etmek.

## Ön ayarlar
- `.claude/settings.json` oluşturuldu (izinler).
- Güç ayarı: AC uyku/ekran zaten 0 idi; bkz. `GUC_AYARI_ESKI.txt`.
