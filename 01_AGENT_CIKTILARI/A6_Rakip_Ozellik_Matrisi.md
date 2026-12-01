# A6 — Rakip Özellik Matrisi

**Erişim tarihi:** 2026-11-30 · **Revizyon:** A8-21 (◐ eklendi) · **Sütunlar:** Görev kartındaki modül başlıkları (A4 modül kataloğu + inşaat için "Proje/şantiye maliyet"). Bu dosya yazılırken A4 kataloğu henüz klasörde yoktu; başlıklar A4 kartındaki modül listesinden alındı.
**Hücre kuralı:** ✔ = ürünün kendi fiyat/ürün sayfasında açıkça var · ◐ = kısmi (özelliğin bir kısmı var; ör. mobil uygulama var ama barkod okuma yok, ya da "proje" etiketi var ama maliyet derinliği bilinmiyor) · ✖ = sayfada açıkça yok veya bu pakete dahil değil denmiş · ? = sayfadan doğrulanamadı (yok demek değildir). Tüm hücreler **[KAYNAKLI]** (kaynak = aşağıdaki URL, 2026-11-30); `?` hücreleri satıcı demosunda veya dokümantasyonunda doğrulanmalı.
**Not:** `?` oranı yüksek; bu bir eksiklik değil, fiyat sayfalarının özellik detayını vermemesinden kaynaklanıyor. Özellikle ERP ürünlerinde (Logo, Mikro) transfer/iade/sayım standart olması muhtemel ama sayfa kanıtı olmadan ✔ yazılmadı.

## Matris

| Ürün (paket) | Malzeme kartları | Giriş/mal kabul | Çıkış/sarf | Transfer | İade | Sayım | Raporlama/dashboard | Kullanıcı-rol-onay | Mobil/barkod-QR | Belge fotoğrafı/OCR | Satın alma talebi | Demirbaş/zimmet | Muhasebe/e-irsaliye entegrasyonu | Excel import | Offline | Bildirimler | Audit log | Proje/şantiye maliyet |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **TÜRKİYE SaaS** | | | | | | | | | | | | | | | | | | |
| Paraşüt (e-Fatura + Ön Muhasebe) | ✔ | ✔ | ✔ | ? | ? | ? | ✔ | ? | ✔ | ? | ? | ? | ✔ | ? | ? | ✔ | ? | ? |
| BizimHesap (Temel Ticaret) | ✔ | ✔ | ✔ | ✔ | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ◐ |
| Logo İşbaşı (e-Dönüşüm + Ön Muhasebe) | ✔ | ✔ | ✔ | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? |
| KolayBi' (Ofis Standart) | ✔ | ✔ | ✔ | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ✔ | ? | ? |
| MobilRut (Depo Programı) | ✔ | ✔ | ✔ | ✔ | ? | ✔ | ✔ | ? | ✔ | ? | ? | ✔ | ✔ | ? | ? | ? | ? | ? |
| Evobulut (stok modülü) | ✔ | ✔ | ✔ | ✔ | ? | ✔ | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ? | ✔ | ✔ | ? |
| **ERP (KOBİ / kurumsal)** | | | | | | | | | | | | | | | | | | |
| Logo GO Wings (ana paket + opsiyonlar) | ✔ | ✔ | ✔ | ? | ? | ? | ✔ | ? | ✔ | ? | ✔ | ✔ | ✔ | ✔ | ? | ? | ? | ? |
| Mikro Jump (ana paket + modüller) | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? |
| Logo Tiger 3 (ana paket + opsiyonlar) | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ✔ | ✔ | ? | ? | ? | ? |
| **İNŞAAT ÖZEL** | | | | | | | | | | | | | | | | | | |
| KontrolJet / santiye.de | ✔ | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ |
| Gölge Şef (Standart Şantiye) | ? | ✔ | ? | ? | ? | ? | ✔ | ✔ | ◐ | ✔ | ? | ✔ | ? | ? | ✔ | ? | ✖ | ✔ |
| FieldApp (Pro/Premium) | ✔ | ✔ | ✔ | ? | ? | ? | ✔ | ✔ | ◐ | ✔ | ✔ | ? | ? | ? | ✔ | ? | ? | ✔ |
| ŞantiyePro (ücretli plan) | ✔ | ✔ | ✔ | ? | ? | ? | ✔ | ✔ | ◐ | ✔ | ✔ | ? | ? | ? | ✔ | ✔ | ? | ✔ |
| Fieldwire (Business Plus) | ? | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ? | ? | ? | ? | ? | ? | ✔ |
| Buildertrend | ? | ? | ? | ? | ? | ? | ? | ? | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ? | ✔ |
| **ULUSLARARASI STOK SaaS** | | | | | | | | | | | | | | | | | | |
| Zoho Inventory (Premium) | ✔ | ? | ? | ✔ | ? | ? | ? | ? | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ? | ? |
| Sortly (Ultra/Premium) | ✔ | ? | ? | ? | ? | ? | ? | ✔ | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ✔ | ? |
| inFlow Inventory (Core) | ✔ | ✔ | ? | ? | ? | ? | ? | ✔ | ✔ | ? | ✔ | ? | ? | ? | ? | ? | ? | ? |

## Hücre dayanakları (önemli ✔/✖ notları)

| Ürün | Dayanak (sayfadaki ifade özeti) | URL |
|---|---|---|
| Paraşüt | "Stok-ürün takibi", e-İrsaliye, Android/iOS uygulama ve barkod okuma; kritik stok uyarısı (kılavuz); ön muhasebe raporları | https://www.parasut.com/on-muhasebe-fiyatlari ; https://www.parasut.com/kullanim-kilavuzu/stok-takibi-yapmak |
| BizimHesap | "Stok ve Depo Takibi": varyant stok, kritik stok uyarısı, depolar arası transfer; e-Belge altında "proje takibi" (◐ proje: yalnız proje etiketi, maliyet derinliği bilinmiyor) | https://www.bizimhesap.com/fiyatlar |
| Logo İşbaşı | Ön Muhasebe paketinde stok takibi; e-Dönüşüm paketinde e-İrsaliye gönderimi | https://www.isbasi.com/fiyatlar |
| KolayBi' | Stok/depo/e-irsaliye yalnız Ofis paketlerinde (tik işaretleri metinden okunamadı — çıkarımsal ✔); kritik stok bildirimi | https://www.kolaybi.com/fiyatlar ; https://kolaybi.com/en/stock-tracking-software |
| MobilRut | Sınırsız depo, depolar arası transfer, mal kabul, sevk, sayım + fark raporu; el terminali/telefon kamerası barkod; Saha Varlık Takibi (SVT, demirbaş benzeri) ayrı ücretli; e-Dönüşüm altında e-irsaliye | https://www.mobilrut.com/fiyatlar/ ; https://www.mobilrut.com/stok-takip-programi/ |
| Evobulut | Sınırsız depo, transfer fişi, EAN-13/Code-128/QR, mobil sayım, depo bazlı raporlar, kritik stok uyarısı, "kim-ne-ne zaman" hareket geçmişi | https://www.evobulut.com/stok-takip-programi |
| Logo GO Wings | Ana paket: Stok (İrsaliye, Sipariş, Maliyetlendirme, Dinamik Birimleme), Duran Varlık, Talep Yönetimi, Tablo/Pivot Rapor; opsiyon: ExcelTrans, Barkod Etiket Basımı, e-İrsaliye | https://cdn.logo.com.tr/files/logocomtr//Uploads/Documents/logo-go-wings-fiyat-listesi.pdf |
| Mikro Jump | Modül listesi: e-İrsaliye, Karar Destek Yönetimi; stok fonksiyonları fiyat sayfasında ayrıca listelenmemiş | https://www.mikro.com.tr/fiyat-listesi |
| Logo Tiger 3 | Opsiyon: Barcode Label Design and Printing, Exceltrans, e-Dispatch (e-irsaliye) | https://cdn.logo.com.tr/files/logocomtr/Uploads/Documents/logo-tiger-3-price-list.pdf |
| KontrolJet | Şantiye modülü açıklamasında "stok"; Hakediş'te "onay zinciri" | https://kontroljet.com/fiyat/ |
| Gölge Şef | Standart: depo ve irsaliye yönetimi, demirbaş/ekipman zimmeti, mobil saha uygulaması, offline veri girişi, günlük iş fotoğrafı, amir onayı, PDF/Excel rapor, hakediş; **audit log yalnızca Kurumsal pakette (Standart için ✖)**; barkod yalnız giriş (login) için (Mobil/barkod ◐: mobil var, barkod okuma yok) | https://golgesef.com/ |
| FieldApp | Stok/Depo, Satın Alma Talepleri, Fiş & İrsaliye Tarama (OCR), Hakediş & Metraj, offline, Android/iOS, roller (Sahip/Yönetici/Teknik Ofis); barkod belirtilmemiş (Mobil/barkod ◐: mobil var, barkod okuma doğrulanamadı) | https://fieldapp.com.tr/ |
| ŞantiyePro | Depo & Envanter (giriş/çıkış, kritik stok uyarısı), Tedarik Listesi (4 aşamalı talep), Gelen Malzeme–irsaliye karşılaştırma, Sözleşme/hakediş, offline, GPS'li fotoğraf; QR yalnız eşleştirme için, barkod okuma yok (Mobil/barkod ◐: mobil var, barkod yok) | https://santiyepro.app/ |
| Fieldwire | Fotoğraf + 360°, formlar; bütçe yalnız Business Plus; malzeme/offline belirtilmemiş | https://www.fieldwire.com/pricing/ |
| Buildertrend | Bills and Purchase Orders, Job Costing Budget, mobil uygulamalar; envanter belirtilmemiş | https://buildertrend.com/pricing/ |
| Zoho Inventory | Barkod üretimi (Premium+), çoklu lokasyon, satın alma ve transfer siparişleri (genel özellik) | https://www.zoho.com/inventory/pricing/ |
| Sortly | QR/barkod etiket, aktivite geçmişi (Premium'da sınırsız), satın alma siparişi (Ultra), rol yetkileri (Premium) | https://www.sortly.com/pricing/ |
| inFlow | Purchasing & Receiving, barkodlama, mobil (Stockroom eklentisi), alan bazlı erişim + PO onayı (üst planlar) | https://www.inflowinventory.com/software-pricing-inflow-2026 |

**Matrise alınmayanlar:** Procore, Odoo, Logo WMS, SAP B1, Business Central — fiyat/teklif modeli kaydedildi ancak bu çalışmada özellik sayfası incelenmedi; hepsi `?` olacağından satır eklenmedi.

## Gözlem (kanıta dayalı, taraflı olmadan)
- **Sayfa kanıtıyla en çok sütunu karşılayan Türkiye ürünleri inşaat-özel mobil uygulamalar** (FieldApp, ŞantiyePro, Gölge Şef): mal kabul, foto/OCR, offline, talep ve şantiye bazlı hakediş var. Mobil/barkod ise yalnızca kısmi (◐): mobil uygulama var, barkod okuma yok ya da doğrulanamadı. **İade, sayım, transfer onayı ve muhasebe/e-irsaliye entegrasyonu** da sayfalarda doğrulanamadı.
- **Depo-odaklı SaaS** (MobilRut, Evobulut) transfer/sayım/barkod tarafında güçlü; **proje/şantiye maliyeti, satın alma talebi, belge OCR ve onay akışı** doğrulanamadı.
- **Ön muhasebe SaaS'ları** e-irsaliye/muhasebe entegrasyonunda güçlü; şantiye operasyonu (onaylı transfer, zimmet, offline, şantiye maliyeti) tarafında kanıt yok.
- Hiçbir ürün sayfası 18 sütunun tamamını kanıtlamıyor. Bu durum "hazır ürün yetersiz" demek değildir; saha ziyaretinde hangi sütunların firma için **zorunlu** olduğu netleştikten sonra 2–3 adayın demo ile doğrulanması gerekir [VARSAYIM].
