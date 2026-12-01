# C5 — Tam Soru Seti (analiz versiyonu, 7.1 şeması)

> Sahada kullanılacak sade versiyon: `02_SAHA_PAKETI/A3_Soru_Seti_Saha_Karti.md`. Bu dosya izlenebilirlik (soru → konu başlığı → veri varlığı → kritik veri alanı) için tutulur.

# Çıktı 2 — Rol Bazlı, Tekrarsız, Dinamik Soru Seti

**Saha ziyareti:** 2 Aralık 2026 Çarşamba · **Hazırlanma:** 30 Kasım 2026 · **Yazdırma:** A4 yatay önerilir

> **Okuma kuralı:** Firma hakkında hiçbir bilgi doğrulanmış değildir. Sorulardaki örnekler (demir, beton, taşeron vb.) yalnızca konuşmayı açmak içindir; firmada böyle olduğu anlamına gelmez.
> **Kişisel veri:** Not formlarına isim yazılmaz; kişiler **K1, K2…** koduyla tutulur (rol eşleme tablosu Ziyaret Planı'nda). Belge fotoğraflarında isim, TC no, telefon, imza ve plaka kapatılır ya da sonradan maskelenir.

**İşaretler**

| İşaret | Anlamı |
|---|---|
| **P0** | Cevapsız kalırsa tasarım/fiyat yapılamaz — ziyaret bitmeden mutlaka |
| **P1** | Tasarımı şekillendirir — süre varsa ziyarette, yoksa telefonla |
| **P2** | Zaman kalırsa |
| **2S** | 2 saatlik kısa ziyarette de sorulacak soru (26 soru; satış anlamlıysa değişim kuralı EK-D'de) |
| **[ÇK → X]** | Bilinçli çapraz kontrol: X sorusunun aynısını başka rolden doğrulamak için sorulur (yeni bilgi toplamaz) |
| **Koşullu** | Yalnız belirtilen koşulda sorulur |
| Doğrulama durumu | **D** = Doğrulandı (belge/gözlem) · **B** = Beyan (söylendi, görülmedi) · **?** = Bilinmiyor |
| V-ID | Hipotez veri modelindeki varlık kodu (V01 Malzeme … V30 Entegrasyon Kaydı — liste en sonda) |

**Toplam:** 73 soru · P0 42 · P1 22 · P2 9 · ÇK işaretli 5 (+ her sorunun "Çapraz kontrol" sütununda doğrulama rolü)

**Bu dosya analiz versiyonudur** (tam şema + izlenebilirlik ekleri). Sahada elde kullanılacak kısa versiyon: `A2_Cikti2_Saha_Karti.md`.

**Kural — "Bana gösterin":** Her P0 cevabından sonra "Bunun bir örneğini görebilir miyim?" diye sor. Görülürse **D**, görülmezse **B** yaz ve belgeyi Belge Listesi'ne ekle.

---

## 1. SAHİP / GENEL MÜDÜR (SAH)

> **Sıra:** Numara sırası soru sırasıdır. İlk 4 soru (satış ayrımı, e-belge, başarı kriteri, karar/bütçe) ilk 15 dakikada sorulur — sonraki tüm oturumların kapsamını belirler. SAH-P0-02 yalnız muhasebe kişisi bugün sahada değilse sorulur.

| Soru ID | Rol | Öncelik | Soru | Neden soruyoruz | Etkilenen alan | İstenecek kanıt | Takip dalları | Çapraz kontrol | Cevap / Not | Doğrulama durumu |
|---|---|---|---|---|---|---|---|---|---|---|
| SAH-P0-01 | Sahip | P0 · 2S | Aldığınız malzemenin ne kadarını kendi şantiyelerinizde kullanıyorsunuz, ne kadarını başka firmalara ya da kişilere satıyor veya gönderiyorsunuz? Kabaca yüzde olarak söyleyebilir misiniz? Satılan malzeme önce sizin deponuza mı giriyor, yoksa tedarikçiden doğrudan müşteriye mi gidiyor? | Sistemin yalnız iç tüketim mi, satış/sevkiyat da mı olacağını belirler; kapsamı ve fiyatı en çok değiştiren soru. | Gereksinim · Veri modeli (V08, V10, V13) · Fiyat | Son kesilen bir satış/sevk irsaliyesi veya satış faturası (tutarlar kapatılabilir) | Eğer satış ≈ %0 → satış modülü kapsam dışı; Sevkiyat tablosundan yalnız SEV-P0-03 sorulur.<br>Eğer anlamlı pay, stoktan satış → SEV-P0-01/02/04 açılır ve 2S olur (SAT-P0-02/03 telefona kalır); MUH-P0-02'de e-irsaliye düzenleme kesin P0.<br>Eğer stoksuz aracılık (tedarikçiden doğrudan müşteriye) → "Bu akış da sistemde olsun ister misiniz?"; ayrı kapsam olarak not et.<br>Eğer kendi ürettiği malzeme var (ocak, beton santrali, briket) → "Ocak/maden ruhsatı var mı?" (e-irsaliye eşikten bağımsız olabilir); üretim takibi ayrı kapsam notu. | MUH-P0-02 · SEV-P0-01 | | |
| SAH-P0-02 | Sahip | P0 | **[ÇK → MUH-P0-01/02]** Faturalarınızı ve irsaliyelerinizi elektronik mi kesiyorsunuz, kâğıt mı? Muhasebenizi kim yürütüyor — içeride biri mi, mali müşavir mi? | e-irsaliye mükellefiyeti ve muhasebenin yeri entegrasyon kapsamını baştan belirler (erken eleme; ayrıntı muhasebe oturumunda). | Gereksinim · Fiyat · Risk (V10, V30) | — (ayrıntı ve belge MUH-P0-01/02'de) | Eğer "e-irsaliye kullanıyoruz" → MUH-P0-02'de entegratör adı ve kesilen e-irsaliye örneği iste.<br>Eğer "mali müşavir bilir" → mali müşavirle telefonla görüşme izni iste (Ziyaret Sonu Kontrol aksiyonu).<br>Eğer muhasebe dışarıda → sahip oturumu sonunda mali müşaviri 10 dk hoparlörle ara (Mali Müşavir Telefon Kartı).<br>Eğer muhasebe kişisi bugün sahada → bu soruyu atla. | MUH-P0-01 · MUH-P0-02 | | |
| SAH-P0-03 | Sahip | P0 · 2S | Bu işi neden şimdi düşünüyorsunuz? Son dönemde malzemeyle ilgili sizi en çok rahatsız eden bir olayı anlatır mısınız? Bu proje 6 ay sonra neyi değiştirmiş olursa "başarılı oldu" dersiniz? | Gerçek sorunu, önceliği ve başarı/kabul kriterini netleştirir; ilk sürümün kapsamı buna göre seçilir. | Gereksinim · Fiyat (değer) · ROI | Anlatılan olayın belgesi (tutanak, fatura, mesaj) varsa | Eğer "kayıp/çalınma" → SAH-P0-10 ve DEP-P0-08'e ağırlık ver.<br>Eğer "nerede ne var bilmiyorum" → DEP-P0-02, DEP-P0-05, SAH-P1-04.<br>Eğer "evrak/muhasebe yükü" → MUH-P0-04, MUH-P1-02.<br>Eğer kriter ölçülebilir değil → "Bunu bir sayıyla nasıl görürüz?"<br>Her durumda kısa: "Daha önce bir program/yöntem denediniz mi?" → SAH-P1-01. | — | | |
| SAH-P0-04 | Sahip | P0 · 2S | Bu kararı kim verecek, başka kimlerin görüşü ya da onayı gerekiyor? Bütçe için aklınızda bir çerçeve var mı — aylık ödenen hazır bir program mı, bir kerelik bir proje mi size daha uygun gelir? Ne zaman kullanmaya başlamak istersiniz? | Teklifin muhatabını, ticari modelini ve takvimini belirler. | Fiyat · Risk | — | Eğer karar verici başka biri (ortak, yönetim) → o kişiyle takip görüşmesi iste.<br>Eğer rakam verirse → aynen not et, yorum yapma.<br>Eğer rakam vermezse → zorlama; "Kapsama göre değişir, ziyaret sonrası seçenekli çerçeve getireceğiz" de (Fiyat Sorulursa sayfası).<br>Eğer tarih çok yakın (< 2 ay) → pilot (tek depo/şantiye) ile başlama notu. | — | | |
| SAH-P0-05 | Sahip | P0 · 2S | Şu an kaç aktif şantiyeniz, kaç depo ya da malzeme alanınız var? Önümüzdeki bir-iki yılda bu sayı artar mı; kışın değişir mi? | Lokasyon sayısı mimariyi, kullanıcı sayısını ve hazır yazılımla maliyet karşılaştırmasını belirler. | Fiyat · Veri modeli (V05, V06) | Şantiye/proje listesi (isim yerine kod olabilir) | Eğer tek depo + 1–2 şantiye → transfer soruları kısa tutulur.<br>Eğer 3+ şantiye veya şehir dışı şantiye → DEP-P0-05 ve SAN-P0-04 ağırlıklı.<br>Eğer mevsimsel dalgalanma → devreye alma zamanı notu. | DEP-P0-02 | | |
| SAH-P0-06 | Sahip | P0 · 2S | Bu sistemi kimler kullanacak? Rol bazında kaç kişi olur — depo, şantiye, satın alma, muhasebe, yönetici, bekçi? Şu an malzeme kaydı ve takibiyle kaç kişi, haftada kabaca kaç saat uğraşıyor? | Kullanıcı sayısı yetki modelini, eğitim eforunu ve hazır yazılımın kullanıcı başı maliyetini belirler; bugünkü iş gücü ROI baz verisidir. | Veri modeli (V23, V24) · Fiyat · ROI | İsimsiz rol listesi (rol + kişi sayısı) | Eğer 1–3 kişi her şeyi yapıyor → basit yetki; DEP-P1-03 kısa.<br>Eğer usta/bekçi de teslim alıyor → "Sisteme giriş yapmalı mı, yoksa sadece adları mı yazılsın?"<br>Eğer taşeron personeli de kullanacak → kullanıcı sayısına ayrı ekle. | DEP-P1-03 | | |
| SAH-P0-07 | Sahip | P0 · 2S | Stoğu sadece adet/miktar olarak mı görmek istersiniz, yoksa "depoda kaç liralık mal var, hangi şantiyeye ne kadarlık malzeme gitti" bilgisini de görmek ister misiniz? | Tutar takibi fiyat/maliyet alanları ve değerleme mantığı ekler; kapsamı ciddi büyütür. | Veri modeli (V12, V14, V06) · Fiyat | Şu an kullanılan tutarlı rapor varsa örneği | Eğer yalnız miktar → değer alanları kapsam dışı.<br>Eğer "şantiye maliyetini görmek isterim" → "Son alış fiyatıyla yaklaşık tutar yeter mi, yoksa muhasebeyle birebir mi tutmalı?"<br>Eğer muhasebeyle birebir → MUH-P0-05; geniş kapsam notu. | MUH-P0-05 | | |
| SAH-P0-08 | Sahip | P0 · 2S | Bir malzeme alımını, fireyi, kaybı ya da sayım farkını kim onaylıyor? Tutara göre değişiyor mu? Sizin bilginiz olmadan hangi işlem yapılmamalı? | Onay akışları kayıt durumlarını (taslak/onaylı) ve yetki modelini belirler. | Veri modeli (V25, V11, V24) · Gereksinim | İmzalı bir onay/tutanak örneği | Eğer onay yok/sözlü → "Olmasını ister misiniz, hangi işlemlerde?"<br>Eğer tutar eşiği var → eşiği ve işlemleri yaz (değer takibi gerekir → SAH-P0-07).<br>Eğer teslim alan, yazan, onaylayan aynı kişi → kontrol zaafı olarak not et (yorum yapma). | DEP-P0-08 · DEP-P1-03 | | |
| SAH-P0-09 | Sahip | P0 · 2S | Yeni sisteme geçerken eski kayıtlardan neyi taşımak istersiniz — malzeme listesi, tedarikçiler, şantiyeler, geçmiş hareketler? Başlangıçta tüm depo ve şantiyelerde bir sayım yapmak mümkün mü; kim yapar, kaç gün sürer? Bir süre eski yöntemle paralel gidilebilir mi? | Veri aktarım/temizlik eforu ve açılış sayımı planı fiyatı ve takvimi değiştirir. | Veri modeli (V01, V03, V07, V17) · Fiyat · Risk | Aktarılacak dosyaların listesi/örneği | Eğer yalnız açılış sayımı → aktarım eforu düşük.<br>Eğer geçmiş hareketler de → kaç yıllık, hangi formatta; temizliği kim yapacak?<br>Eğer sayım yapılamaz → "Lokasyon lokasyon kademeli olur mu?" (pilot).<br>Eğer geçmiş yalnız defter/WhatsApp'ta → aktarım yerine açılış sayımı öner. | DEP-P0-03 · MUH-P1-01 | | |
| SAH-P0-10 | Sahip | P0 · 2S | Geçen yıl kayıp, çalınma, fire, bozulma ya da gereksiz/mükerrer alım yüzünden kabaca ne kadar kaybettiğinizi düşünüyorsunuz? Bir tutar veya oran söyleyebilir misiniz? Son sayımda kayıtla gerçek arasında fark ne kadardı? Kabaca geçen yıl malzemeye toplam ne kadar harcadınız? Depoda ve şantiyelerde ortalama kaç liralık malzeme durur? Depo/büro personelinin aylık maliyeti kabaca ne? | Değer ve geri dönüş hesabının ana girdisi; beklentiyi gerçekçi kılar. | ROI · Fiyat (değer) | Sayım tutanağı, kayıp tutanağı veya muhasebe düzeltme kaydı | Eğer rakam verirse → **B** olarak yaz, DEP-P0-08 ile karşılaştır.<br>Eğer "bilmiyorum" → bilinmemesi de bulgu; sayısal sağlama (3–5 kalem) önem kazanır.<br>Eğer kiralık iskele/kalıp iade cezası anılırsa → SAN-P1-01.<br>Muhasebe varsa yıllık alım ve ortalama stok tutarını MUH-P0-05'te teyit et. | DEP-P0-08 · DEP-P0-09 · MUH-P0-05 | | |
| SAH-P1-01 | Sahip | P1 | Daha önce bu iş için bir program, hazır yazılım, Excel düzeni ya da başka bir yöntem denendi mi? Neden bırakıldı? | Tekrarlanmaması gereken hataları ve benimseme riskini gösterir. | Risk · Gereksinim | Eski dosya/ekran (varsa) | Eğer "kullanılmadı/zor geldi" → kim, neden zorlandı (SAH-P1-03).<br>Eğer "pahalıydı" → bütçe ipucu.<br>Eğer "ihtiyaca uymadı" → hangi akış eksikti? | DEP-P1-06 | | |
| SAH-P1-02 | Sahip | P1 | Verilerin nerede tutulmasını istersiniz — kendi sunucunuzda, Türkiye'de bir bulutta, fark etmez mi? Bilgisayar/sistem işlerinize bakan biri var mı? Sistem bir saat çalışmasa ne olur; destek beklentiniz nedir (mesai içi, 7/24)? Yazılımın kodu sizde mi kalmalı? | Barındırma, kişisel veri yükümlülüğü, bakım-destek ve fikri mülkiyet teklif kalemlerini belirler. | Fiyat · Risk | Mevcut sunucu/BT altyapısı gözlemi | Eğer yurt dışı bulut kabul → yurt dışı aktarım belgeleri teklifte ayrı kalem.<br>Eğer kendi sunucu → kurulum/yedekleme sorumluluğu kimde?<br>Eğer kod sahipliği önemli → ticari model notu. | — | | |
| SAH-P1-03 | Sahip | P1 | Bu sistemi en çok kim benimser, kim zorlanır sizce? Eğitime kimler, ne kadar zaman ayırabilir? Sahada telefonla kayıt girmek ekibinize uygun mu? | Benimseme riski, eğitim eforu ve ekran sadeliği kararı. | Risk · Gereksinim · Fiyat (eğitim) | — | Eğer belirli bir rol "zorlanır" → o rol için fotoğraf ağırlıklı, az alanlı giriş notu.<br>Eğer kimse zaman ayıramaz → kayıt yükü kimde kalacak?<br>"Saha personeli ne sıklıkla değişiyor?" (kullanıcı aç/kapa, zimmet devri) | DEP-P1-06 · TES-P1-01 | | |
| SAH-P1-04 | Sahip | P1 | Her sabah ya da hafta sonunda önünüzde hangi 3 bilgi olsa işiniz kolaylaşır? Bu bilgiyi şu an nasıl alıyorsunuz, ne kadar sürüyor? | Rapor/gösterge kapsamı ve rapor hazırlama süresi (ROI). | Gereksinim · ROI | Şu an kullanılan rapor/Excel | Eğer şantiye bazlı maliyet → SAH-P0-07 ile tutarlı mı?<br>Eğer "stoksuz kalmamak" → DEP-P1-04.<br>Eğer "telefonla sorarım" → kişiye bağımlılık notu. | MUH-P1-02 | | |
| SAH-P1-05 | Sahip | P1 | Malzemenin dışında şunların da bu sistemde olmasını ister misiniz: el aletleri/makine zimmeti, kalıp-iskele takibi, yakıt, satın alma talebi ve onayı? Hangisi ilk sürümde şart, hangisi bekleyebilir? | Kapsam sınırını ve fazlamayı (ilk sürüm → genişleme) belirler. | Gereksinim · Fiyat | — | Zimmet → DEP-P1-02 · Kalıp/iskele → SAN-P1-01 · Yakıt → SAN-P1-02 · Talep/onay → SAT-P0-01.<br>Eğer "hepsi şart" → 1-2-3 diye sıralat. | DEP-P1-02 · SAN-P1-01 · SAN-P1-02 | | |
| SAH-P2-01 | Sahip | P2 | Şirketin kişisel verilerle ilgili bir aydınlatma metni ya da sorumlusu var mı? Teslimde fotoğraf çekilmesi, kimin teslim aldığının yazılması uygun mu; konum kaydı ister misiniz, hangi amaçla? | Fotoğraf, imza, konum kişisel veridir; kapsamı ve aydınlatma yükümlülüğünü etkiler. | Risk · Veri modeli (V26, V23) | Aydınlatma metni (varsa) | Eğer konum isteniyor → "yalnız kayıt anında, sürekli takip değil" önerisini not et.<br>Eğer ıslak imza görüntüsü isteniyor → "Kullanıcı girişi + saat kaydı yeterli mi?" | TES-P0-03 | | |

---

## 2. DEPO SORUMLUSU / AMBAR (DEP)

> Bu oturum mümkünse **depoda, ayakta, belgelerin başında** yapılır. DEP-P0-01 ile malzeme izi testi (a) ve (b) başlar; DEP-P0-02 ile gözlem turu birleşir.

| Soru ID | Rol | Öncelik | Soru | Neden soruyoruz | Etkilenen alan | İstenecek kanıt | Takip dalları | Çapraz kontrol | Cevap / Not | Doğrulama durumu |
|---|---|---|---|---|---|---|---|---|---|---|
| DEP-P0-01 | Depo | P0 · 2S | Dün ya da bu hafta depoya gelen bir malzemeyi ve depodan çıkan bir malzemeyi baştan sona anlatır mısınız? Kim getirdi, kim teslim aldı, nereye yazıldı, kâğıdı şimdi nerede? Birlikte o kayda bakabilir miyiz? | Gerçek akışı beyandan değil kayıttan görmek; malzeme izi (a) ve (b)'nin başlangıcı. | Süreç · Veri modeli (V10, V11, V12) | İrsaliye + defter/Excel satırı + çıkış fişi (fotoğraf) | Eğer kayıt henüz yok → "Genelde kaç gün sonra yazılıyor?" (DEP-P0-07).<br>Eğer birden fazla kayıt yeri (defter + Excel + program) → hangisi "doğru" kabul ediliyor?<br>Eğer belge başka kişide → izi o kişiye kadar takip et (Malzeme İzi Formu). | TES-P0-01 | | |
| DEP-P0-02 | Depo | P0 · 2S | Malzeme fiziksel olarak hangi yerlerde duruyor — kapalı depo, açık alan, konteyner, araç, şantiyeler, taşeronun yanı? Kısa bir tur atabilir miyiz? Bir malzemeyi ararken nereye bakacağınızı nasıl biliyorsunuz; raf/bölge numarası var mı? | Lokasyon tipleri ve raf takibi ihtiyacı stok bakiyesinin yapısını belirler. | Veri modeli (V05, V14) · Fiyat | Gözlem + fotoğraf; lokasyon listesi | Eğer raf/bölge var ve kullanılıyor → raf bazlı takip isteniyor mu? (etiket: DEP-P1-05).<br>Eğer "ben bilirim" → kişiye bağımlılık notu; raf takibi düşük öncelik.<br>Eğer açık alanda sorumlusuz yığın → sorumlu kim? (Gözlem formu). | SAH-P0-05 | | |
| DEP-P0-03 | Depo | P0 · 2S | Stoğu şu an nerede tutuyorsunuz — defter, Excel, program? Açıp gösterebilir misiniz? Toplam kaç farklı malzeme kalemi var? Şimdi size "X'ten kaç tane var?" diye sorsam cevabı nereden, kaç dakikada bulursunuz? | Mevcut kayıt yapısı, kalem sayısı (ölçek) ve arama süresi (ROI). | Veri modeli (V01, V14) · Fiyat · ROI | Stok dosyasının ekran fotoğrafı/kopyası; satır sayısı | Eğer Excel → sütun başlıklarının fotoğrafı; şantiye başına ayrı dosya mı?; kopya iste.<br>Eğer defter → son 2 sayfanın fotoğrafı.<br>Eğer muhasebe programı → MUH-P1-01 ile karşılaştır.<br>Kalem sayısını bilmiyorsa → dosyanın satır sayısından say, [TAHMİN] yaz.<br>Arama süresini saatle ölç.<br>Eğer şantiye başına ayrı Excel → kaç dosya, sütunlar aynı mı, kim ve ne sıklıkla birleştiriyor, ayda kaç saat sürüyor?<br>Eğer kayıt WhatsApp fotoğrafı/mesajı → hangi gruplar, kim yazıyor, geçmişte bir malzemeyi oradan nasıl buluyorsunuz? (izinle anonim ekran) | MUH-P1-01 | | |
| DEP-P0-04 | Depo | P0 · 2S | Şu üç malzemeyi düşünelim: demir, çimento ve seramik ya da kablo. Tedarikçi bunu hangi birimle getiriyor, siz hangi birimle sayıyorsunuz, şantiyeye hangi birimle veriyorsunuz? Bir torba, bir kutu, bir boy kaç kilo/m²/metre ediyor; her tedarikçide aynı mı? | Çoklu birim ve dönüşüm katsayısı kararı veri modelini temelden değiştirir. | Veri modeli (V04, V12, V07) | Aynı malzemeye ait irsaliye + depo kaydı + çıkış fişi (3'lü) | Eğer tek birim → basit birim alanı.<br>Eğer alış ≠ stok ≠ çıkış birimi → dönüşüm tablosu; katsayı listesi iste.<br>Eğer katsayı tedarikçiye/partiye göre değişiyor (kantar, kutu m²'si) → hangi malzemelerde, örnek belge.<br>"Yarım torba, kesik boy nasıl yazılıyor?" → DEP-P2-03. | TES-P0-02 | | |
| DEP-P0-05 | Depo | P0 · 2S | Depodan şantiyeye ya da bir şantiyeden diğerine malzeme gittiğinde bunu gönderen mi yazıyor, alan mı, ikisi birden mi? Hangi belgeyle gidiyor? Gönderilen ile ulaşan tutmadığı oldu mu, o zaman ne yapıldı? Ayda kabaca kaç transfer olur? Son bir transferi gösterebilir misiniz? | Transferin tek adımlı mı, gönder/teslim al iki adımlı mı olacağı ve "yoldaki stok" kararı. | Veri modeli (V11, V05, V25) · Süreç · Risk (mevzuat) | Transfer fişi / sevk irsaliyesi / mesaj (isimler kapalı) | Eğer belge yok/telefonla → iki adımlı transfer adayı; işyerleri arası sevk irsaliyesi konusunu sessizce not et (denetim tonu yok).<br>Eğer sevk irsaliyesi kesiliyor → kim kesiyor, kâğıt mı e-irsaliye mi (MUH-P0-02).<br>Eğer şantiyeler arası maliyet aktarımı var → SAN-P0-02.<br>Eğer ayda 20+ transfer → gönderilen ile ulaşan arasında kaç gün geçiyor? | SAN-P0-06 · SEV-P1-01 | | |
| DEP-P0-06 | Depo | P0 · 2S | Kayıtta görünmediği halde malzeme verdiğiniz oluyor mu — örneğin irsaliye sonradan geliyor? Siz yokken depodan malzeme alınabiliyor mu; o zaman kim, nasıl yazıyor? Kayıtta eksiye düşen malzeme gördünüz mü? | Eksi stoka izin kuralını ve kayıtsız çıkış kontrolünü belirler. | Veri modeli (V14, V11, V24) · Risk | Excel'de eksi bakiye satırı; geç girilmiş irsaliye; depo erişim gözlemi (anahtar kimde) | Eğer sık oluyor → "uyar ama izin ver + sonradan eşleştir" adayı; kim izinli olmalı?<br>Eğer hiç olmuyor → engelleme adayı; teyit için Excel'de eksi bakiye ara.<br>Eğer depo herkese açık → kontrol zaafı notu (yorum yapma). | TES-P0-04 | | |
| DEP-P0-07 | Depo | P0 · 2S | Normal bir günde depoda kaç giriş, kaç çıkış ya da transfer oluyor? En yoğun gün/saat ne zaman? Bir girişi ya da çıkışı yazmak kaç dakika sürüyor; gün içinde toplam kaç saatiniz kayıt ve evrakla geçiyor? Kayıtlar aynı gün mü giriliyor, biriktirilip mi? | Hareket hacmi (ölçek, eşzamanlı kullanım) ve manuel kayıt süresi (ROI) baz verisi. | Fiyat · ROI · Veri modeli (V11) | Son 1 haftanın defter/Excel satır sayısı (kayıttan say) | Eğer beyan ile kayıttaki sayı çok farklı → kayıttaki sayıyı esas al, farkı not et.<br>Eğer biriktirilip giriliyor → gecikme (gün) not et; gerçekleşme tarihi ≠ kayıt tarihi ihtiyacı.<br>Eğer sabah toplu çıkış → aynı anda kaç kişi kayıt girer? | SAT-P0-03 | | |
| DEP-P0-08 | Depo | P0 · 2S | En son ne zaman sayım yaptınız? Nasıl yapıldı, kim saydı? Kayıtla tuttu mu, fark ne kadardı? Farkı kim onayladı, nereye yazıldı? Sayım listesini görebilir miyiz? | Sayım modülü kapsamı, fark onay akışı ve sayım farkı (ROI). | Veri modeli (V17, V25) · ROI | Son sayım listesi/tutanağı | Eğer hiç sayım yok → açılış sayımı ihtiyacı yüksek (SAH-P0-09); sayısal sağlama önem kazanır.<br>Eğer fark "kayda düzeltildi" → kim, onaylı mı?<br>Eğer fark oranı biliniyor → kalem/tutar bazında yaz.<br>Tüm depo mu, bazı kalemler mi sayılıyor?<br>Eğer dökme stok (kum, agrega, mıcır) varsa → yığın nasıl ölçülüyor: göz kararı, alış−satış farkı, hacim ölçümü? Nem/savrulma firesi düşülüyor mu?<br>Sayım yoksa → iz (c) için son iade ya da kayıp olayını izle. | SAH-P0-08 · SAH-P0-10 | | |
| DEP-P0-09 | Depo | P0 | Şantiyeden artan malzeme geri geldiğinde, bir şey kırıldığında, kaybolduğunda ya da hurdaya ayrıldığında ne yazıyorsunuz? Fire, hurda ve kayıp ayrı ayrı mı tutuluyor? Hurda satılıyor mu? Geçen yıl bu yüzden ne kadar malzeme düştüğünü söyleyebilir misiniz? Bazı malzemelerde kabul edilen bir fire oranı var mı? | İade ve fire/hurda/kayıp kayıt türleri, neden kodları ve kayıp tutarı (ROI). | Veri modeli (V13, V11, V25) · ROI | İade fişi, fire/kayıp tutanağı, hurda satış belgesi | Eğer hepsi tek "fire" → ayrı tür + neden kodu istenir mi?<br>Eğer iade kayda girmiyor → şantiye maliyeti şişiyor notu; iade akışı gereksinimi.<br>Eğer hurda satılıyor → kim satıyor, gelir nereye (MUH-P2-01).<br>Tedarikçiye iade varsa → SAT-P2-01. | SAH-P0-10 · MUH-P2-01 | | |
| DEP-P1-01 | Depo | P1 | Malzemelere kod veriyor musunuz, kim veriyor? Aynı malzemenin farklı isimlerle yazıldığı oluyor mu — "12'lik demir", "nervürlü 12" gibi? Farklı ebat ya da marka ayrı kalem mi tutuluyor? Malzemeleri kendi aranızda nasıl gruplarsınız? | Kodlama kuralı, varyant yapısı ve mükerrer kart temizliği eforu. | Veri modeli (V01, V02, V03) · Fiyat (aktarım) | Listeden 10–20 satırlık örnek (benzer isimler) | Eğer kod yok → kod üretim kuralı + aktarımda tekilleştirme işi.<br>Eğer çok eş-ad → kart açma yetkisi kimde olmalı?<br>Eğer her varyant ayrı kart → kalem sayısını yeniden teyit et. | MUH-P1-01 | | |
| DEP-P1-02 | Depo | P1 | El aletleri ve makineler (matkap, kırıcı, jeneratör, lazer) kime veriliyor, nasıl takip ediliyor? Seri numarası kayıtlı mı? Arızalanan ya da kaybolan alette ne oluyor? Zimmet formu var mı? Kabaca kaç adet? | Demirbaş/zimmet takibinin kapsamda olup olmadığı ve tekil takip ihtiyacı. | Veri modeli (V18, V19, V23) · Fiyat | Zimmet formu, demirbaş listesi | Eğer takip yok ve istenmiyor → kapsam dışı.<br>Eğer kişiye zimmet → kişi sayısı (isimsiz).<br>Eğer şantiyeye zimmet → transfer benzeri hareket yeterli. | SAH-P1-05 | | |
| DEP-P1-03 | Depo | P1 | Malzemeyi teslim alan, deftere yazan ve sayan kişi aynı mı? Yanlış yazılan bir kaydı nasıl düzeltiyorsunuz — silip yeniden mi, üstünü çizip mi? Bir kaydı sonradan kimler değiştirebiliyor? | Görevler ayrılığı, düzeltme kuralı (ters kayıt) ve değişiklik geçmişi ihtiyacı. | Veri modeli (V24, V27, V11) · Risk | Düzeltilmiş kayıt örneği (karalama, silinmiş satır) | Eğer aynı kişi → kontrol zaafı notu; onay kuralı sahiple konuşulur.<br>Eğer silme/üzerine yazma → ters kayıt + değişiklik geçmişi gereksinimi. | SAH-P0-08 · MUH-P0-03 | | |
| DEP-P1-04 | Depo | P1 | Bir malzemenin bittiğini nasıl fark ediyorsunuz? Malzeme olmadığı için iş durduğu oldu mu, en son ne zaman? Bazı malzemelerde "en az şu kadar bulunsun" diye bir miktar var mı? | Kritik seviye uyarısı ihtiyacı; stoksuzluğun maliyeti (ROI). | Gereksinim · Veri modeli (V15) · ROI | Stoksuzluk örneği | Eğer iş durması yaşandı → yılda kaç kez, kaç saat (**B**).<br>Eğer en az miktar listesi var → kopya iste. | SAH-P1-04 | | |
| DEP-P1-05 | Depo | P1 | Depoda hangi cihazlar var — bilgisayar, yazıcı, etiket yazıcı, el terminali? Gelen ürünlerin üzerinde barkod oluyor mu? Kendi telefonunuzla kayıt girmek size uygun mu? | Mobil/barkod kapsamı ve donanım bütçesi. | Gereksinim · Fiyat (donanım) | Cihaz ve ürün etiketi gözlemi/fotoğrafı | Eğer barkodlu ürün çok → barkod okutma değerli; hangi gruplarda?<br>Eğer barkod yok → etiket basma ihtiyacı ve etiket yazıcı maliyeti notu.<br>Kişisel telefon istemiyorsa → şirket cihazı ihtiyacı. | SAN-P0-04 | | |
| DEP-P1-06 | Depo | P1 | Yeni bir sistemde sizin için en önemli şey ne olur? Neyi kesinlikle istemezsiniz? Bugün işinizi en çok zorlaştıran şey ne? | Kullanıcı benimsemesi ve gerçek sorun noktaları; ekran sadeliği kararı. | Risk · Gereksinim | — | Eğer "çift iş olmasın" → eski kaydın ne zaman bırakılacağı netleşmeli (SAH-P0-09).<br>Eğer denetlenme kaygısı → güvence dili (Ziyaret Planı, dil önerileri). | SAH-P1-03 | | |
| DEP-P2-01 | Depo | P2 | Tarihi geçen, nemlenen ya da bozulan malzeme oluyor mu, hangileri? Seramikte ton/kalibre, boyada parti karışması sorun çıkarıyor mu? | Parti/son kullanma tarihi takibinin gerekip gerekmediği. | Veri modeli (V16) | Ürün etiketi fotoğrafı | Eğer evet → hangi malzemelerde; parti takibi yalnız o gruplar için. | SAN-P1-03 | | |
| DEP-P2-02 | Depo | P2 | Depoda size ait olmayan malzeme duruyor mu — tedarikçinin emaneti, müşterinin malı, kiralık ekipman? Ayrı mı tutuluyor? | Stokta sahiplik boyutunun gerekip gerekmediği. | Veri modeli (V14, V20) | Emanet tutanağı / gözlem | Eğer var → sahiplik alanı; miktarı/sıklığı. | SAN-P1-01 | | |
| DEP-P2-03 | Depo | P2 | Miktarları küsuratlı yazıyor musunuz — 2,35 ton, 12,5 metre gibi? Açılmış kova, yarım makara kablo depoya dönünce nasıl yazılıyor? | Ondalık hassasiyet ve kısmi iade kuralı. | Veri modeli (V12, V04) | Kayıtta küsurat örneği | Eğer küsurat yok ama birim ton/m³ → yuvarlama farkı riski notu. | — | | |

---

## 3. SATIN ALMA (SAT)

| Soru ID | Rol | Öncelik | Soru | Neden soruyoruz | Etkilenen alan | İstenecek kanıt | Takip dalları | Çapraz kontrol | Cevap / Not | Doğrulama durumu |
|---|---|---|---|---|---|---|---|---|---|---|
| SAT-P0-01 | Satın Alma | P0 | Şantiyeden bir malzeme ihtiyacı geldiğinden malzeme gelene kadar neler oluyor? Son yaptığınız bir alımı baştan sona anlatır mısınız? Talep ve sipariş yazılı mı, telefonla mı, WhatsApp'tan mı? Bir sipariş birkaç seferde geldiğinde kalanı kim takip ediyor? | Talep/sipariş kaydının ve sipariş–irsaliye–fatura eşleştirmesinin kapsama girip girmeyeceği. | Süreç · Veri modeli (V21, V22, V10) · Fiyat | Son talep ve sipariş (form, e-posta, mesaj ekran görüntüsü — isimler kapalı) | Eğer sözlü/WhatsApp ve kayıt istenmiyor → satın alma modülü kapsam dışı; irsaliye–fatura eşleştirmesi yeterli.<br>Eğer yazılı talep/onay var → talep modülü adayı; onaylayan kim (SAH-P0-08)?<br>Eğer kısmi teslim sık → açık sipariş bakiyesi takibi.<br>Siparişsiz alım → SAT-P1-02. | SAN-P1-04 | | |
| SAT-P0-02 | Satın Alma | P0 · 2S | Tek bir siparişle ya da tek irsaliyeyle birden fazla şantiyeye malzeme alındığı oluyor mu? O zaman irsaliye kimde kalıyor, maliyet şantiyelere nasıl bölünüyor? | Bir belgenin birden fazla şantiye/projeye bölünmesi belge–hareket ilişkisini değiştirir. | Veri modeli (V10, V11, V12, V22) | Bölünmüş bir irsaliye/fatura örneği | Eğer hayır → belge başına tek lokasyon/proje.<br>Eğer evet → bölme miktarla mı oranla mı; kim yapıyor; ne sıklıkla?<br>Eğer önce depoya alınıp sonra dağıtılıyor → transfer akışı (DEP-P0-05). | MUH-P0-04 | | |
| SAT-P0-03 | Satın Alma | P0 · 2S | Kaç düzenli tedarikçiniz var? Ayda kabaca kaç irsaliye geliyor; bunların ne kadarı depoya, ne kadarı doğrudan şantiyeye teslim ediliyor? Bir aylık irsaliye klasörüne bakabilir miyiz? | Belge hacmi ve doğrudan şantiye teslim oranı ölçeği ve şantiyede mobil mal kabul ihtiyacını belirler. | Fiyat · Veri modeli (V07, V10) | Bir aylık irsaliye klasörü (yalnız sayım için; içerik fotoğrafı gerekmez) | Eğer doğrudan şantiye oranı yüksek → SAN-P0-01 ve şantiyede mobil kayıt öncelikli.<br>Eğer klasör yok → irsaliyeler nerede duruyor? (gözlem). | DEP-P0-07 · SAN-P0-01 | | |
| SAT-P0-04 | Satın Alma | P0 | Talep gelince önce depoda ya da başka bir şantiyede var mı diye bakılıyor mu, nasıl? Depoda varken yeniden ya da fazla alındığı oldu mu? Aklınıza gelen son örnek ve kabaca tutarı? | Mükerrer/gereksiz alım ROI kalemidir; lokasyon bazlı stok görünürlüğü gereksinimi. | ROI · Gereksinim | Örnek alımın belgesi | Eğer "telefonla sorarım" → kişiye bağımlı bilgi notu.<br>Eğer örnek var → yılda kaç kez, tutar (**B**). | SAH-P0-10 | | |
| SAT-P1-01 | Satın Alma | P1 | Siparişten farklı malzeme ya da miktar geldiğinde ne yapılıyor? Kim karar veriyor, tedarikçiye nasıl bildiriliyor? Son örnek? | Mal kabulde fark/ret kaydı ve sipariş bakiyesi kuralları. | Veri modeli (V12, V22) · Süreç | Fark tutanağı / düzeltilmiş irsaliye | Eğer kabul edilip sonra konuşuluyor → kabul miktarı ≠ irsaliye miktarı (TES-P0-02).<br>Eğer iade ediliyor → SAT-P2-01. | TES-P0-02 | | |
| SAT-P1-02 | Satın Alma | P1 | Siparişsiz, "git al, hesaba yazsınlar" şeklinde çalıştığınız tedarikçi var mı? Sahada cepten ya da avansla yapılan küçük alımlar nasıl kayda giriyor? | Siparişsiz giriş ve stoğa girmeyen sarf akışları. | Süreç · Veri modeli (V13) | Cari ekstre / fiş örneği | Eğer yaygın → sipariş adımı isteğe bağlı olmalı.<br>Eğer küçük alımlar kayda girmiyor → kapsam içi mi? | SAN-P1-04 | | |
| SAT-P2-01 | Satın Alma | P2 | Tedarikçiye malzeme iade edildiğinde hangi belge kesiliyor (iade irsaliyesi, iade faturası), kim kesiyor? Fiyat farkı faturası geliyor mu? Şantiyeye gelen hatalı malzeme oradan doğrudan tedarikçiye mi dönüyor? | Tedarikçiye iade hareketi ve muhasebe bağlantısı. | Veri modeli (V13, V10) | İade irsaliyesi / faturası | Eğer iade irsaliyesi kesilmiyor → mali müşavir teyit listesine ekle (yorum yok). | MUH-P0-02 | | |

---

## 4. MUHASEBE (MUH)

> Muhasebe dışarıdaysa (mali müşavir): MUH-P0-01/02'nin "kim, hangi program" kısmını sahibe/ofis personeline sor. Sahibin izniyle **ziyaret sırasında mali müşaviri 10 dk hoparlörle arayın** (tercihen sahip oturumunun sonunda) ve bölüm 8'deki **Mali Müşavir Telefon Kartı**nı kullanın. Ulaşılamazsa 48 saat içinde randevu alın.

| Soru ID | Rol | Öncelik | Soru | Neden soruyoruz | Etkilenen alan | İstenecek kanıt | Takip dalları | Çapraz kontrol | Cevap / Not | Doğrulama durumu |
|---|---|---|---|---|---|---|---|---|---|---|
| MUH-P0-01 | Muhasebe | P0 · 2S | Muhasebe şirket içinde mi yürüyor, mali müşavirde mi? Hangi programı, hangi sürümü kullanıyorsunuz; bulutta mı, bu bilgisayarda/sunucuda mı? Stok kartı ve stok hareketi bu programda tutuluyor mu? Programdan Excel'e alıp verebiliyor musunuz? Ekranını kısaca gösterebilir misiniz? | Gerçekçi entegrasyon seviyesini (Excel → dosya → API) ve lisans ön koşullarını belirler. | Gereksinim · Fiyat · Veri modeli (V30, V03) | Program ekran görüntüsü (sürüm/"hakkında" ekranı), örnek stok raporu, Excel dışa aktarım örneği | Eğer dış müşavir + masaüstü program → Excel/dosya seviyesi gerçekçi; müşavirle görüşme izni.<br>Eğer iç bünye + kurumsal paket → API mümkün mü, lisansı kimde, test şirketi var mı?<br>Eğer stok programda tutulmuyor → yeni sistem stok için tek kaynak olur.<br>Excel içe/dışa aktarım varsa → örnek dosya iste.<br>Eğer programın stok/depo modülü var ama kullanılmıyor ya da yalnız muhasebede kullanılıyorsa → neden? (şantiyeden erişim yok / ek lisans pahalı / karmaşık / birim-transfer akışına uymuyor) · Hangi kullanıcı sayısında lisans ek ücreti doğuyor? | SAH-P0-02 | | |
| MUH-P0-02 | Muhasebe | P0 · 2S | e-İrsaliye mükellefi misiniz? Merkezden şantiyeye, şantiyeler arasında, satışta ve tedarikçiye iadede irsaliye kesiyor musunuz — kâğıt mı, e-irsaliye mi, kim kesiyor? Hangi entegratörü/portalı kullanıyorsunuz? Demir alımlarında İDİS kaydını kim yapıyor? Son kestiğiniz bir irsaliyeyi gösterebilir misiniz? | Yazılımın irsaliye üretmesi/e-irsaliye göndermesi gerekip gerekmediğini belirler; kapsamı en çok büyüten kalemlerden. | Gereksinim · Veri modeli (V10, V11, V30) · Fiyat · Risk | Son kesilen sevk irsaliyesi / e-irsaliye görüntüsü; entegratör adı | Eğer e-irsaliye mükellefi → transfer/çıkışta e-irsaliye üretimi gerekir mi; entegratörün bağlantı imkânı var mı? (geniş kapsam notu).<br>Eğer kâğıt → yazdırılabilir sevk irsaliyesi yeterli.<br>Eğer irsaliye kesilmiyor → mevzuat notu olarak kaydet (denetim tonu yok); mali müşavire teyit.<br>Eğer "emin değilim" (özellikle İDİS kaynaklı mükellefiyet) → mali müşavir teyidi aksiyonu. | SAH-P0-02 · SEV-P0-03 · SAT-P2-01 | | |
| MUH-P0-03 | Muhasebe | P0 · 2S | Yanlış girilmiş bir kayıt nasıl düzeltiliyor — silinip mi, ters kayıtla mı? Ay ya da dönem kapatılıyor mu? Kapandıktan sonra depodan bir düzeltme gelirse ne yapıyorsunuz? | Geriye dönük düzeltme kuralı, dönem kilidi ve gecikmeli kayıt yönetimi. | Veri modeli (V11, V27, V29) · Risk | Düzeltme kaydı örneği | Eğer dönem kilidi var → kilit sonrası yalnız yetkili düzeltme.<br>Eğer serbest düzeltme → değişiklik geçmişi zorunlu.<br>Depo kayıtları geç geliyorsa → kaç gün? (DEP-P0-07). | DEP-P1-03 | | |
| MUH-P0-04 | Muhasebe | P0 | Tedarikçi irsaliyeleri ve faturaları size nasıl ulaşıyor — kâğıt, e-irsaliye, e-fatura, entegratör ekranı? Gelen e-irsaliyeyi kim, nerede onaylıyor? Fatura ile irsaliyeyi kim, nasıl eşleştiriyor; geçen ay tutmayan oldu mu? Bu iş ayda kaç saatinizi alıyor? | Gelen belgelerin otomatik çekilebilirliği, eşleştirme ihtiyacı ve evrak süresi (ROI). | Gereksinim · Veri modeli (V10, V03, V30) · ROI | Bir fatura + ilgili irsaliye (tutarlar kapatılabilir); entegratör ekranı fotoğrafı | Eğer gelen e-irsaliye var + entegratör bağlantısı mümkün → mal kabul taslağının otomatik oluşması opsiyonu.<br>Eğer kâğıt → fotoğraf + belge no ile eşleştirme.<br>Eğer sık uyuşmazlık → örnek ve sıklık (ROI).<br>Eğer gelen irsaliyeyi muhasebe onaylıyor → mal kabulle bağı kim kuruyor? | SAT-P0-02 · TES-P0-01 | | |
| MUH-P0-05 | Muhasebe | P0 | **[ÇK → SAH-P0-07, SAH-P0-10]** Stoğun tutar olarak takibi muhasebede nasıl yapılıyor — stok değer raporu alıyor musunuz, maliyet yöntemi nedir (ortalama/FIFO, biliyorsanız)? Şantiye bazında malzeme maliyeti çıkarılıyor mu? Geçen yılki toplam malzeme alımı ve ortalama stok tutarı kabaca nedir? | Değer takibinin yazılımda mı muhasebede mi kalacağı; mükerrer iş önlenir. | Veri modeli (V12, V14, V06) · Fiyat | Stok değer raporu / proje maliyet raporu örneği | Eğer muhasebe zaten değerleme yapıyor → yazılımda miktar + bilgi amaçlı fiyat önerisi.<br>Eğer şantiye maliyeti hiç çıkmıyor ve sahip istiyor → yazılımda değer tutulmalı.<br>Sahiple çelişki varsa → "Açık soru" işaretle. | SAH-P0-07 · SAH-P0-10 | | |
| MUH-P1-01 | Muhasebe | P1 | Muhasebede malzeme stok kartları ve kodları var mı; kodu kim veriyor? Depodaki isimlerle aynı mı? Şantiye/proje ve tedarikçi kodları tanımlı mı; bunları aynen kullanabilir miyiz? | Kod eşleme, veri aktarımı ve entegrasyonun ön koşulu. | Veri modeli (V01, V03, V06, V07) · Fiyat (aktarım) | Stok kartı listesi / proje kodu listesi dışa aktarımı | Eğer muhasebe kodu var ve temiz → ana kod olarak kullanılır.<br>Eğer depo ile muhasebe isimleri farklı → eşleme tablosu + temizlik eforu.<br>Proje kodu yoksa → SAN-P0-02 ile maliyet merkezi yapısı. | DEP-P1-01 · SAN-P0-02 | | |
| MUH-P1-02 | Muhasebe | P1 | Ay sonunda şantiye bazında malzeme maliyetini ya da stok durumunu çıkarmak kaç saatinizi alıyor? Bu rapor kimin için hazırlanıyor, neyi gösteriyor? | Rapor hazırlama süresi ROI baz verisi; rapor kapsamı. | ROI · Gereksinim | Son raporun örneği (tutarlar kapatılabilir) | Eğer rapor hiç yok → ihtiyacı SAH-P1-04 ile teyit et.<br>Eğer saatler sürüyor → hangi adım zaman alıyor? | SAH-P1-04 | | |
| MUH-P2-01 | Muhasebe | P2 | Hurda satışı, tedarikçiden fiyat farkı ya da iade faturası geldiğinde muhasebede nasıl işleniyor? Bu stok miktarını mı etkiliyor, sadece tutarı mı? | Hurda satış kaydı ve iade/fiyat farkının miktarı mı değeri mi etkilediği. | Veri modeli (V13, V12) | İlgili fatura örneği | Eğer yalnız tutar → yazılımda miktar etkisi yok. | DEP-P0-09 | | |

---

## 5. ŞANTİYE ŞEFİ / TEKNİK OFİS (SAN)

> Şantiye şefi ziyarette yoksa: SAN-P0-01..05 sahibe ya da depoya sorulur (cevap **B** olarak işaretlenir) ve şantiye şefiyle telefon randevusu alınır.

| Soru ID | Rol | Öncelik | Soru | Neden soruyoruz | Etkilenen alan | İstenecek kanıt | Takip dalları | Çapraz kontrol | Cevap / Not | Doğrulama durumu |
|---|---|---|---|---|---|---|---|---|---|---|
| SAN-P0-01 | Şantiye | P0 · 2S | Şantiyenize malzeme nasıl geliyor — depodan mı, tedarikçiden doğrudan mı? Depoya hiç uğramayan malzemeler (hazır beton, demir, kum, agrega) geldiğinde nereye, nasıl yazılıyor? Beton mikser irsaliyeleri şu an nerede? Diğer şantiyelerde de aynı mı, farklı olan hangisi? | Depoya girmeyen malzemenin kayıt şekli (şantiye girişi mi, doğrudan sarf mı) kayıt türlerini belirler. | Veri modeli (V13, V11, V06) · Süreç | Mikser irsaliyesi, doğrudan şantiye irsaliyesi, kantar fişi | Eğer kayda girmiyor, yalnız fatura → "Kayda girmesini ister misiniz?"; kapsam kararı.<br>Eğer şantiyede ayrı stok → SAN-P0-05.<br>Eğer "gelen = harcanan" mantığı → doğrudan sarf kaydı.<br>"Sipariş edilen, gelen ve dökülen beton m³ karşılaştırılıyor mu?" | SAT-P0-03 · TES-P0-01 | | |
| SAN-P0-02 | Şantiye | P0 · 2S | Bir malzemenin hangi şantiyeye, hangi projeye mal olduğunu şu an nasıl biliyorsunuz? Blok, kat ya da iş kalemi kırılımı lazım mı? Projeye yazılmayan malzeme ya da yakıt (makine parkı, ofis) nereye yazılıyor? Bir şantiyeden diğerine giden malzemenin maliyeti aktarılıyor mu? Depodaki malzeme şantiyeye çıkınca mı maliyet oluyor? | Her çıkışın bir proje/maliyet merkezine bağlanma kuralı ve kırılım derinliği. | Veri modeli (V06, V12, V05) · Gereksinim | Proje/maliyet raporu, proje kodu listesi | Eğer yalnız şantiye bazında → lokasyon = proje yeterli.<br>Eğer blok/kat/iş kalemi → kademeli maliyet merkezi (kapsam artar).<br>Eğer muhasebede proje kodu var → MUH-P1-01 ile aynı kodlar. | MUH-P1-01 · DEP-P0-05 | | |
| SAN-P0-03 | Şantiye | P0 · 2S | Taşeronlara malzeme veriyor musunuz? Verilen malzeme kimin üstünde görünüyor; iş bitince artan ne oluyor? Fazla kullanım ya da fire hakedişten kesiliyor mu, nasıl hesaplanıyor? Bir örnek gösterebilir misiniz? Elektrik/tesisat malzemesini siz mi alıyorsunuz, taşeron mu? | Taşeronun ayrı stok yeri mi yoksa yalnız "teslim alan" mı olacağı ve hakediş kesinti raporu ihtiyacı. | Veri modeli (V09, V05, V11, V13) · Fiyat | Taşerona teslim tutanağı, hakediş kesinti belgesi (tutarlar kapatılabilir) | Eğer verilmiyor → taşeron takibi yok.<br>Eğer verilip harcanmış sayılıyor → teslim alan cari alanı yeterli.<br>Eğer taşeronda stok olarak izleniyor/iade ediliyor → taşeron lokasyonu + iade akışı.<br>Eğer hakedişten kesiliyor → taşeron bazlı çıkış raporu + tutar (SAH-P0-07). | — | | |
| SAN-P0-04 | Şantiye | P0 · 2S | Şantiyede telefon interneti çekiyor mu, ne sıklıkla kesiliyor? Wi-Fi var mı? Malzemeyi kaydedecek kişiler hangi telefonu kullanıyor — şirketin mi, kendisinin mi? Siz günde malzeme kaydına kaç dakika ayırabilirsiniz? Diğer şantiyelerde de aynı mı, farklı olan hangisi? | Çevrimdışı çalışma ihtiyacı, cihaz bütçesi ve şantiyede kabul edilebilir kayıt yükü. | Gereksinim · Fiyat · ROI | Sahada sinyal gözlemi (çubuk sayısı / hız testi), cihaz gözlemi | Eğer kesintisiz → çevrimiçi kayıt yeterli.<br>Eğer kesintili → çevrimdışı kayıt + eşitleme (maliyet artar); hangi şantiyelerde?<br>Eğer kayıt büroda sonradan girilecek → gecikme kabul ediliyor mu?<br>Kişisel telefon → kişisel veri ve cihaz politikası notu. | DEP-P1-05 · TES-P1-01 | | |
| SAN-P0-05 | Şantiye | P0 | Şantiyede malzeme ne zaman "harcandı" sayılıyor — şantiyeye gelince mi, imalatta kullanılınca mı? Şantiyede ayrı bir depo/konteyner var mı, sorumlusu kim? Hırdavat gibi küçük malzemeler tek tek mi takip ediliyor, toplu mu? Diğer şantiyelerde de aynı mı, farklı olan hangisi? | Şantiye stoğu tutulup tutulmayacağı ve sarf anı kuralı. | Veri modeli (V13, V11, V14, V01) | Şantiye konteyneri gözlemi, şantiye çıkış defteri | Eğer "gelince harcandı" → şantiye stoğu yok, transfer = sarf.<br>Eğer şantiyede stok tutuluyor → şantiye lokasyonu + ayrı sarf kaydı.<br>Küçük sarf toplu → malzeme tipine göre "gönder = harca" kuralı. | DEP-P0-02 | | |
| SAN-P0-06 | Şantiye | P0 | **[ÇK → DEP-P0-05]** En son bir şantiyeden diğerine ya da depodan şantiyenize malzeme geldiğinde ne oldu? Teslim aldığınızı nasıl bildirdiniz, bir yere yazıldı mı? | Transfer akışını alan taraftan doğrulamak. | Süreç · Veri modeli (V11, V05) | Teslim fişi / mesaj | Eğer depo ile anlatım farklı → "Açık soru" işaretle; transfer belgesi iste. | DEP-P0-05 | | |
| SAN-P1-01 | Şantiye | P1 | Kalıp, iskele, dikme kendinizin mi, kiralık mı? Hangi şantiyede ne kadar olduğu biliniyor mu? Kiralıkta iadede eksik parça bedeli ödediğiniz oldu mu? Şantiyede taşeronun kendi malzemesi de duruyor mu? | Firmaya ait olmayan stok (sahiplik) ve dönüşlü ekipman takibi ihtiyacı. | Veri modeli (V14, V20, V13) · ROI | Kira sözleşmesi / iade tutanağı, eksik parça faturası | Eğer öz mal ve şantiyeler arası dönüyor → lokasyon bazlı adet/m² takibi.<br>Kiralık + iade cezası → kiralık ekipman takibi (ROI kalemi).<br>Taşeron malı → stok dışı işaret. | DEP-P2-02 · SAH-P1-05 | | |
| SAN-P1-02 | Şantiye | P1 | Yakıt nasıl alınıyor — istasyon, tanker, şantiye tankı? Hangi makineye ne kadar verildiği takip ediliyor mu? Makine yağı, yedek parça depoda tutuluyor mu? | Yakıt/makine sarfının kapsamda olup olmadığı ve araç/makine takibi. | Veri modeli (V28, V05, V12) · Fiyat | Yakıt defteri / fişi | Eğer kapsam dışı isteniyor → not et.<br>Eğer makine bazlı takip → makine sayısı, sayaç/saat okuma.<br>Araç üstü stok → lokasyon tipi "araç". | SAH-P1-05 | | |
| SAN-P1-03 | Şantiye | P1 | Demir, beton gibi malzemelerin sertifika ve test raporları nerede saklanıyor; bir denetimde kaç dakikada bulunuyor? Demir bağ etiketleri şantiyede okutuluyor ya da saklanıyor mu? Parti karışması sorun çıkarıyor mu? | Parti/sertifika/demir etiketi takibi ve belge eki ihtiyacı. | Veri modeli (V16, V26, V14) | Sertifika/test raporu örneği, demir etiketi fotoğrafı | Eğer yalnız saklama → belge eki yeterli, parti takibi yok.<br>Eğer parti bazlı takip gerekiyor → hangi malzemelerde?<br>Etiket okutma/saklama sahada → etiket/bağ no alanı. | MUH-P0-02 · DEP-P2-01 | | |
| SAN-P1-04 | Şantiye | P1 | Acil durumda onay beklemeden alınan malzeme oluyor mu — beton dökümü, arıza gibi? Sonra nasıl kayda geçiyor? Şantiyede ihtiyaç kime, nasıl iletiliyor? | "Sonradan onay" istisnası, geriye tarihli kayıt ve talep kanalı. | Süreç · Veri modeli (V25, V21) | Örnek mesaj / fiş | Eğer sık → "sonradan onay" durumu; geriye tarihli kayıt yetkisi.<br>Talep WhatsApp'tan → SAN-P1-05. | SAT-P0-01 | | |
| SAN-P1-05 | Şantiye | P1 · Koşullu (ana kayıt/talep kanalı WhatsApp ise) | Malzeme konuşmaları WhatsApp gruplarında mı dönüyor? İsimleri kapatarak bir örnek görebilir miyiz? | Resmî olmayan kayıt kanalı; alışkanlık ve geçmiş verinin dağınıklığı. | Süreç · Risk | Anonim ekran görüntüsü (yalnız izinle) | Eğer ana kanal → hızlı/fotoğraflı giriş tasarımı. | — | | |
| SAN-P2-01 | Şantiye | P2 | Kullanılan malzeme projedeki metrajla karşılaştırılıyor mu? Bir şantiye bittiğinde kalan malzemeye ne oluyor, sayılıyor mu? | Planlanan–gerçekleşen raporu (ileri faz) ve şantiye kapanış sayımı. | Gereksinim (ileri faz) | Metraj / kapanış listesi | Eğer isteniyor → ileri faz notu. | — | | |

---

## 6. SAHA TESLİM (formen, malzemeyi teslim alan, bekçi) (TES)

| Soru ID | Rol | Öncelik | Soru | Neden soruyoruz | Etkilenen alan | İstenecek kanıt | Takip dalları | Çapraz kontrol | Cevap / Not | Doğrulama durumu |
|---|---|---|---|---|---|---|---|---|---|---|
| TES-P0-01 | Saha Teslim | P0 | En son teslim aldığınız malzemeyi anlatır mısınız: araç geldi, ne kontrol ettiniz, irsaliyeye ne yaptınız (imza, kaşe), irsaliye sonra nereye gitti? O irsaliye şimdi nerede? | Mal kabulün gerçek adımları ve belgenin el değiştirmesi; malzeme izi (a). | Süreç · Veri modeli (V10, V23) | İmzalı irsaliye nüshası (fotoğraf) | Eğer irsaliye kayboluyor/geç ulaşıyor → teslimde fotoğraf ihtiyacı.<br>Eğer kontrol yapılmadan imzalanıyor → kontrol zaafı notu (yorum yok).<br>Belgeyi kime verdi → izi takip et. | DEP-P0-01 · MUH-P0-04 | | |
| TES-P0-02 | Saha Teslim | P0 | İrsaliyedeki miktarla saydığınız ya da tarttığınız tutmadığında ne yapıyorsunuz? Kum, demir gibi malzemelerde kantar fişi geliyor mu; kendi kantarınız var mı, fiş kâğıt mı, bilgisayardan mı çıkıyor? Beğenilmeyen malzeme geri gönderiliyor mu? | Kabul miktarı ≠ irsaliye miktarı kaydı, ret/karantina ve kantar entegrasyonu ihtiyacı. | Veri modeli (V12, V10, V26) · Fiyat (kantar entegrasyonu) | Kantar fişi, fark/ret tutanağı | Eğer fark yazılmıyor → tek miktar mı, iki miktar mı istenir (sahiple teyit).<br>Eğer kendi kantarı + dijital çıktı → marka/yazılım adı (entegrasyon opsiyonu).<br>Eğer yalnız kâğıt kantar fişi → fotoğraf + tonaj alanı.<br>Ret oluyorsa → ret/karantina durumu. | DEP-P0-04 · SAT-P1-01 | | |
| TES-P0-03 | Saha Teslim | P0 | İrsaliyesiz ya da eksik belgeyle gelen malzeme oluyor mu? Gece, hafta sonu, mesai dışında gelen malzemeyi kim teslim alıyor; sonra ne oluyor? Teslim sırasında fotoğraf çekiliyor mu? | Belgesiz giriş durumu, sonradan belge eşleme ve bekçi/yetkisiz kabul akışı. | Veri modeli (V10, V26, V23, V11) · Süreç | Örnek olay / belgesiz giriş kaydı | Eğer oluyor → "belge bekleniyor" durumu + sonradan eşleme.<br>Eğer bekçi teslim alıyor → basit "teslim alındı + fotoğraf" rolü, ertesi gün yetkili onayı.<br>Fotoğraf → saklama süresi/kişisel veri notu (SAH-P2-01). | SAH-P2-01 | | |
| TES-P0-04 | Saha Teslim | P0 | **[ÇK → DEP-P0-06]** Depodan ya da şantiye konteynerinden malzeme alırken bir yere imza atıyor musunuz, adınız yazılıyor mu? Sorumlu yokken malzeme alındığı oluyor mu? | Kayıtsız çıkış ve imzasız teslimi alan taraftan doğrulamak. | Risk · Veri modeli (V23, V11) | Çıkış defteri / fiş gözlemi | Eğer depo ile farklı anlatım → "Açık soru". | DEP-P0-06 | | |
| TES-P1-01 | Saha Teslim | P1 | Telefonla fotoğraf çekip WhatsApp'tan göndermek sizin için kolay mı? Malzemeyi teslim alırken telefondan birkaç dokunuşla kayıt girmeniz mümkün olur mu; sizi ne zorlar? | Teknoloji yatkınlığı; mobil ekran sadeliği ve eğitim ihtiyacı. | Gereksinim · Risk | — | Eğer zorlanır → fotoğraf ağırlıklı giriş, kaydı başka biri tamamlar. | SAH-P1-03 | | |
| TES-P2-01 | Saha Teslim | P2 | Açık alanda gece duran malzeme var mı? Güvenlik nasıl sağlanıyor; hiç eksik fark ettiniz mi? | Açık alan stok riski ve kayıp kayıtları. | Risk · ROI | Gözlem | Eğer kayıp yaşandı → DEP-P0-09 ile karşılaştır. | DEP-P0-09 | | |

---

## 7. SEVKİYAT / ŞOFÖR (SEV)

> **Koşul:** SEV-P0-01, 02 ve 04 yalnız SAH-P0-01'de satış/sevkiyat "var" ise sorulur; satış anlamlıysa bu üçü 2 saatlik versiyona girer, yerlerine SAT-P0-02/03 telefona kalır. SEV-P0-03 her durumda (firma kendi aracıyla taşıyorsa) sorulur.

| Soru ID | Rol | Öncelik | Soru | Neden soruyoruz | Etkilenen alan | İstenecek kanıt | Takip dalları | Çapraz kontrol | Cevap / Not | Doğrulama durumu |
|---|---|---|---|---|---|---|---|---|---|---|
| SEV-P0-01 | Sevkiyat | P0 · Koşullu · 2S (satış varsa) | Müşteriye malzeme gönderilirken süreç nasıl işliyor: sipariş kimden, nasıl geliyor; malzeme nereden yükleniyor; hangi belge kesiliyor; teslimde ne imzalatılıyor? Son sevkiyatı belgeleriyle anlatır mısınız? | Satış/sevk akışının adımları, müşteri ve sevk belgesi ihtiyacı. | Süreç · Veri modeli (V08, V10, V13) · Fiyat | Satış sevk irsaliyesi, teslim belgesi | Eğer stoktan → satış çıkışı kaydı + müşteri kartı.<br>Eğer tedarikçiden doğrudan → stok dışı sevk takibi (ayrı kapsam).<br>Eğer e-irsaliye kesiliyor → MUH-P0-02 ile birleştir.<br>Kantarla tartılıyorsa → SEV-P0-04. | SAH-P0-01 · MUH-P0-02 | | |
| SEV-P0-02 | Sevkiyat | P0 · Koşullu · 2S (satış varsa) | Ayda kaç sevkiyat yapılıyor, kaç düzenli müşteri var? Fiyatı kim belirliyor, satış faturası nereden kesiliyor? Müşteri bazında ne gönderildiğini şu an nasıl görüyorsunuz? | Satış tarafının ölçeği; fiyat/cari bilgisinin yazılımda mı muhasebede mi kalacağı. | Fiyat · Veri modeli (V08) | Sevkiyat listesi/defteri (müşteri adları kapatılabilir) | Eğer fatura muhasebeden kesiliyor → yazılımda yalnız sevk miktarı.<br>Eğer müşteri bazlı rapor isteniyor → müşteri kartı + rapor.<br>"Sipariş ayırıp (rezerv) sonra sevk ettiğiniz oluyor mu? Bir sipariş kaç seferde gidiyor? Ayda kaç irsaliye kesiyorsunuz?" | MUH-P0-01 | | |
| SEV-P0-03 | Sevkiyat | P0 | Kendi aracınızla depodan şantiyeye ya da tedarikçiden malzeme taşırken yanınızda hangi belge oluyor? Tedarikçiden aldığınız irsaliye depoya/büroya ne zaman, nasıl ulaşıyor? | İşyerleri arası taşımada belge pratiği ve belgenin geç ulaşması (araç üstü stok). | Süreç · Risk (mevzuat) · Veri modeli (V10, V05) | Araçta taşınan belge örneği | Eğer belge yok → mevzuat notu (yorum yok), MUH-P0-02 ile teyit.<br>Eğer irsaliye günlerce araçta kalıyor → kayıt gecikmesi; teslimde fotoğraf. | MUH-P0-02 · DEP-P0-05 | | |
| SEV-P0-04 | Sevkiyat | P0 · Koşullu · 2S (satış varsa) | Müşteriye giden malzeme nerede tartılıyor ya da ölçülüyor? Kantar fişiyle irsaliye aynı programdan mı çıkıyor; programın adı ne? Müşteri tonaja itiraz ettiğinde ya da malzeme geri geldiğinde ne yapılıyor? | Satış çıkışında tartımın ve irsaliyenin kaynağı (kantar yazılımı mı, yeni sistem mi) satış, kantar ve e-irsaliye kapsamını belirler. | Gereksinim · Veri modeli (V10, V12, V26, V30) · Fiyat | Satış kantar fişi + aynı sevkin irsaliyesi (müşteri adı, plaka kapatılır) | Eğer kantar yazılımı irsaliyeyi kendisi kesiyor → yeni sistem irsaliye kesmez; kantar çıktısını almak (dosya/veritabanı) opsiyonu.<br>Eğer kantar fişi ayrı, irsaliye elle/muhasebede → satış çıkışında tonaj alanı + irsaliye üretimi yeni sistemde (MUH-P0-02 ile).<br>Eğer tonaj itirazı/iade sık → müşteriden iade ve fark kaydı akışı. | TES-P0-02 · MUH-P0-02 | | |
| SEV-P1-01 | Sevkiyat | P1 | **[ÇK → DEP-P0-05]** Götürdüğünüz malzemenin bir kısmı yolda kaldı, yanlış yere bırakıldı ya da eksik ulaştı mı? O zaman ne yapıldı? | Yoldaki stok / fark kaydını taşıyan taraftan doğrulama. | Süreç · Veri modeli (V05) | — | Eğer oldu → iki adımlı transfer gerekçesi güçlenir. | DEP-P0-05 | | |
| SEV-P2-01 | Sevkiyat | P2 | Araçlarda takip cihazı var mı? Sevkiyatın hangi araçla, ne zaman yapıldığını eşleştirmek ister misiniz? | Araç takip entegrasyonu (ileri faz, düşük öncelik). | Gereksinim (ileri faz) · Risk (konum verisi) | — | Eğer var ve isteniyor → sağlayıcı adı; ileri faz notu. | — | | |

---

## 8. MALİ MÜŞAVİR TELEFON KARTI (muhasebe dışarıdaysa; ~10 dk, sahibin izniyle hoparlörle)

> Açılış: "Merhaba, [firma] için malzeme takip sistemi hazırlıyoruz; [sahip] Bey/Hanım'ın izniyle birkaç kısa teknik soru sormak istiyoruz. Tutar ya da ayrıntılı firma bilgisi istemiyoruz; yalnızca program, e-belge durumu ve cironun eşiğin üstünde mi altında mı olduğunu öğrenmek istiyoruz."

| # | Soru | Cevap | Bağlı soru |
|---|---|---|---|
| ① | Firmanın muhasebesi hangi programda, hangi sürümde? Stok modülü kullanılıyor mu? | | MUH-P0-01 |
| ② | Firma e-Fatura / e-İrsaliye mükellefi mi, hangi tarihten beri? Entegratör kim? | | MUH-P0-02 |
| ③ | 2025 brüt satış hasılatı 10 milyon TL e-irsaliye eşiğini aştı mı? | ☐ Evet ☐ Hayır ☐ Söylemedi | MUH-P0-02 |
| ④ | Firma İDİS (inşaat demiri izleme sistemi) kapsamında mı; 1 milyon TL e-irsaliye kuralı firmaya uygulanıyor mu? | | MUH-P0-02 |
| ⑤ | Ay/dönem kapanıyor mu; kapanıştan sonra bir düzeltme nasıl yapılıyor? | | MUH-P0-03 |
| ⑥ | Programdan stok kartı, cari ve proje kodu Excel'e alınıp içeri verilebiliyor mu? Örnek dosya paylaşabilir misiniz? | | MUH-P0-01, MUH-P1-01 |

Ulaşılamazsa: randevu tarihi ______ (en geç 48 saat) → Ziyaret Sonu Kontrol aksiyon tablosuna yazılır.

---

## EK-A. İzlenebilirlik Matrisi: Soru – Konu Başlığı (1–23) – Veri Varlığı

**Konu başlıkları:** 1 Mevcut süreçler · 2 Giriş-çıkış · 3 İrsaliye/fatura/belgeler · 4 Lokasyonlar arası hareket · 5 Tanımlama/kodlama · 6 Ölçü birimleri · 7 Sayım/fark/kayıp/fire/iade · 8 Kullanıcı/yetki/onay · 9 Excel/fiziksel kayıt/yazılımlar · 10 Muhasebe-satın alma ilişkisi · 11 İstisnalar/günlük problemler · 12 VT alanları/ilişkiler/kurallar · 13 Raporlama/beklenti/gelecek · 14 Mobil/internet/barkod/entegrasyon · 15 Karar verici/bütçe/zaman/başarı · 16 Ölçek · 17 ROI baz verisi · 18 Değişim yönetimi · 19 Geçmiş veri/geçiş · 20 Demirbaş/alet/kalıp-iskele · 21 e-İrsaliye/e-Fatura/muhasebe entegrasyonu · 22 Önceden denenmiş yöntemler · 23 Veri sahipliği/gizlilik/barındırma/destek

| Soru ID | Konu no | Veri varlığı (V-ID) | KVA |
|---|---|---|---|
| SAH-P0-01 | 1, 2, 12, 13 | V08, V10, V13 | KVA-01 |
| SAH-P0-02 | 3, 10, 21 | V10, V30 | KVA-11 (eleme), KVA-13 (eleme) |
| SAH-P0-03 | 11, 13, 15, 17 | — | — |
| SAH-P0-04 | 15 | — | — |
| SAH-P0-05 | 4, 16 | V05, V06 | KVA-02 (ÇK) |
| SAH-P0-06 | 8, 16, 17, 18 | V23, V24 | KVA-24 |
| SAH-P0-07 | 12, 13 | V12, V14, V06 | KVA-14 |
| SAH-P0-08 | 8, 12 | V25, V11, V24 | KVA-23 |
| SAH-P0-09 | 9, 19 | V01, V03, V07, V17 | KVA-28 |
| SAH-P0-10 | 7, 17 | V17, V14 | — |
| SAH-P1-01 | 9, 18, 22 | — | — |
| SAH-P1-02 | 23 | — | — |
| SAH-P1-03 | 14, 18 | V24 | — |
| SAH-P1-04 | 13, 17 | — | — |
| SAH-P1-05 | 13, 20 | V18, V19, V20, V21, V28 | KVA-20 (ÇK) |
| SAH-P2-01 | 23 | V26, V23 | KVA-30 (ÇK) |
| DEP-P0-01 | 1, 2, 3, 9 | V10, V11, V12 | — |
| DEP-P0-02 | 4, 16 | V05, V14 | KVA-02 |
| DEP-P0-03 | 5, 9, 16, 17 | V01, V14 | — |
| DEP-P0-04 | 6, 12 | V04, V12, V07 | KVA-06, KVA-07 |
| DEP-P0-05 | 4, 3, 12, 16 | V11, V05, V25 | KVA-10 |
| DEP-P0-06 | 7, 11, 12 | V14, V11, V24 | KVA-17 |
| DEP-P0-07 | 1, 16, 17 | V11 | — |
| DEP-P0-08 | 7, 8, 17 | V17, V25 | KVA-23 (ÇK) |
| DEP-P0-09 | 7, 17 | V13, V11, V25 | KVA-27 |
| DEP-P1-01 | 5, 19 | V01, V02, V03 | KVA-08, KVA-09 (ÇK) |
| DEP-P1-02 | 20 | V18, V19, V23 | KVA-20 |
| DEP-P1-03 | 8, 12 | V24, V27, V11 | KVA-23 (ÇK), KVA-18 (ÇK) |
| DEP-P1-04 | 11, 13, 17 | V15 | — |
| DEP-P1-05 | 14 | — | — |
| DEP-P1-06 | 18 | — | — |
| DEP-P2-01 | 7, 12 | V16 | KVA-19 (ÇK) |
| DEP-P2-02 | 12, 20 | V14, V20 | KVA-21 (ÇK) |
| DEP-P2-03 | 6 | V12, V04 | — |
| SAT-P0-01 | 1, 10 | V21, V22, V10 | KVA-22 |
| SAT-P0-02 | 3, 12 | V10, V11, V12, V22 | KVA-05 |
| SAT-P0-03 | 3, 16 | V07, V10 | KVA-04 (ÇK) |
| SAT-P0-04 | 10, 17 | V14 | — |
| SAT-P1-01 | 11, 3 | V12, V22 | KVA-26 (ÇK), KVA-22 (ÇK) |
| SAT-P1-02 | 2, 11 | V13 | — |
| SAT-P2-01 | 3, 7 | V13, V10 | — |
| MUH-P0-01 | 9, 10, 21 | V30, V03 | KVA-13 |
| MUH-P0-02 | 3, 21 | V10, V11, V30 | KVA-11 |
| MUH-P0-03 | 12, 10 | V11, V27, V29 | KVA-18 |
| MUH-P0-04 | 3, 10, 17, 21 | V10, V03, V30 | KVA-12 |
| MUH-P0-05 | 10, 12 | V12, V14, V06 | KVA-14 (ÇK) |
| MUH-P1-01 | 5, 10, 19 | V01, V03, V06, V07 | KVA-09, KVA-15 (ÇK) |
| MUH-P1-02 | 13, 17 | — | — |
| MUH-P2-01 | 7, 10 | V13, V12 | KVA-27 (ÇK) |
| SAN-P0-01 | 2, 3, 4 | V13, V11, V06 | KVA-04 |
| SAN-P0-02 | 12, 13 | V06, V12, V05 | KVA-15 |
| SAN-P0-03 | 4, 10, 12 | V09, V05, V11, V13 | KVA-03 |
| SAN-P0-04 | 14, 17 | V11, V27 | KVA-25 |
| SAN-P0-05 | 2, 4, 7, 12 | V13, V11, V14, V01 | KVA-16 |
| SAN-P0-06 | 4 | V11, V05 | KVA-10 (ÇK) |
| SAN-P1-01 | 20, 12 | V14, V20, V13 | KVA-21 |
| SAN-P1-02 | 2, 20 | V28, V05, V12 | KVA-29 |
| SAN-P1-03 | 3, 12 | V16, V26, V14 | KVA-19 |
| SAN-P1-04 | 11, 8 | V25, V21 | — |
| SAN-P2-01 | 13, 7 | — | — |
| SAN-P1-05 | 9, 1 | — | — |
| TES-P0-01 | 1, 2, 3 | V10, V23 | — |
| TES-P0-02 | 6, 11, 14 | V12, V10, V26 | KVA-26 |
| TES-P0-03 | 11, 3 | V10, V26, V23, V11 | KVA-30 |
| TES-P0-04 | 7, 11 | V23, V11 | KVA-17 (ÇK) |
| TES-P1-01 | 14, 18 | — | — |
| TES-P2-01 | 7, 11 | — | — |
| SEV-P0-01 | 2, 3 | V08, V10, V13 | KVA-01 (ayrıntı) |
| SEV-P0-02 | 16, 10 | V08 | KVA-01 (ölçek) |
| SEV-P0-03 | 3, 4 | V10, V05 | KVA-11 (ÇK) |
| SEV-P0-04 | 3, 6, 14, 21 | V10, V12, V26, V30 | KVA-31 |
| SEV-P1-01 | 4 | V05 | KVA-10 (ÇK) |
| SEV-P2-01 | 14 | — | — |

---

## EK-B. Kritik Veri Alanı (KVA) → Soru Eşlemesi

**Bağlanma oranı: 31/31 (%100).** P0 KVA'ların (17) tamamı en az bir P0 soruya bağlı; KVA-31 (koşullu P0, veri modeli listesine eklenecek) SEV-P0-04'e bağlı.

| KVA | Karar noktası (kısa) | KVA önceliği | Sahip soru | Çapraz kontrol | Malzeme izinde belgeyle doğrulama |
|---|---|---|---|---|---|
| KVA-01 | Satış/müşteriye sevk var mı; depodan mı, doğrudan mı | P0 | SAH-P0-01 | MUH-P0-02, SEV-P0-01, SEV-P0-02 | İz (d) koşullu |
| KVA-02 | Lokasyon tipleri/sayısı, raf/bölge | P0 | DEP-P0-02 | SAH-P0-05 | Gözlem turu |
| KVA-03 | Taşerona verilen malzeme | P0 | SAN-P0-03 | — | — |
| KVA-04 | Depoya girmeyen malzeme | P0 | SAN-P0-01 | SAT-P0-03, TES-P0-01 | İz (a) doğrudan şantiye ise |
| KVA-05 | İrsaliye/sipariş birden fazla şantiyeye bölünür mü | P0 | SAT-P0-02 | MUH-P0-04 | İz (a) |
| KVA-06 | Çoklu birim | P0 | DEP-P0-04 | TES-P0-02 | İz (a) + (b) |
| KVA-07 | Dönüşüm katsayısı sabit mi | P1 | DEP-P0-04 (takip dalı) | TES-P0-02 | İz (a) |
| KVA-08 | Varyant ayrı kart mı / grup yapısı | P1 | DEP-P1-01 | — | — |
| KVA-09 | Malzeme kodu, muhasebe kodu, mükerrer kart | P1 | MUH-P1-01 | DEP-P1-01, DEP-P0-03 | — |
| KVA-10 | Transfer tek/iki adım, yoldaki stok | P0 | DEP-P0-05 | SAN-P0-06, SEV-P1-01 | İz (b) |
| KVA-11 | Firma irsaliye düzenliyor mu; e-irsaliye mükellefiyeti (eşik, İDİS) | P0 | MUH-P0-02 | SAH-P0-02, SEV-P0-03, SAT-P2-01 | İz (b) |
| KVA-12 | Gelen e-irsaliye, entegratör, onay yeri | P1 | MUH-P0-04 | TES-P0-01 | İz (a) |
| KVA-13 | Muhasebe yeri/programı, entegrasyon seviyesi | P0 | MUH-P0-01 | SAH-P0-02 | — |
| KVA-14 | Yalnız miktar mı, miktar + değer mi | P0 | SAH-P0-07 | MUH-P0-05 | — |
| KVA-15 | Proje/maliyet merkezi zorunluluğu, kırılım | P0 | SAN-P0-02 | MUH-P1-01 | İz (b) |
| KVA-16 | Malzeme ne zaman "harcandı" sayılır | P1 | SAN-P0-05 | DEP-P0-02 | İz (b) |
| KVA-17 | Eksi stoka izin | P0 | DEP-P0-06 | TES-P0-04 | İz (c) |
| KVA-18 | Geriye dönük düzeltme, dönem kilidi | P0 | MUH-P0-03 | DEP-P1-03 | İz (c) (düzeltilmiş kayıt) |
| KVA-19 | Parti/SKT/sertifika/İDİS etiketi | P1 | SAN-P1-03 | DEP-P2-01 | — |
| KVA-20 | Demirbaş tekil takip, zimmet, kapsam | P1 | DEP-P1-02 | SAH-P1-05 | — |
| KVA-21 | Firmaya ait olmayan stok (kiralık/emanet) | P1 | SAN-P1-01 | DEP-P2-02 | — |
| KVA-22 | Talep ve sipariş kaydı, kısmi teslim, eşleştirme | P1 | SAT-P0-01 | SAT-P1-01 | İz (a) |
| KVA-23 | Onaya tabi işlemler, eşik, görevler ayrılığı | P0 | SAH-P0-08 | DEP-P0-08, DEP-P1-03 | İz (c) |
| KVA-24 | Kullanıcı sayısı ve roller | P0 | SAH-P0-06 | DEP-P1-03 | — |
| KVA-25 | Şantiyede internet, çevrimdışı ihtiyacı | P0 | SAN-P0-04 | DEP-P1-05, TES-P1-01 + sinyal gözlemi | Gözlem |
| KVA-26 | Kabul miktarı ≠ irsaliye; ret; kantar fişi | P1 | TES-P0-02 | SAT-P1-01, DEP-P0-04 | İz (a) |
| KVA-27 | Fire/hurda/kayıp ayrımı, hurda satışı | P1 | DEP-P0-09 | MUH-P2-01, SAH-P0-10 | İz (c) |
| KVA-28 | Geçmiş veri aktarımı, açılış sayımı | P0 | SAH-P0-09 | DEP-P0-03, MUH-P1-01 | — |
| KVA-29 | Yakıt/makine sarfı kapsamı | P1 | SAN-P1-02 | SAH-P1-05 | — |
| KVA-30 | Belgesiz teslim; fotoğraf/imza/konum | P1 | TES-P0-03 | SAH-P2-01 | İz (a) |
| KVA-31 | Satış çıkışında tartım/irsaliye kaynağı (kantar yazılımı mı, yeni sistem mi) | P0 (koşullu: satış varsa) | SEV-P0-04 | TES-P0-02, MUH-P0-02 | İz (d) |

---

## EK-C. 23 Konu Başlığının Karşılanması

**Durum: 23/23 karşılandı.** 21 başlık en az bir P0 soruyla; 20 ve 22 yalnız P1 ile karşılanır (22, 2 saatlik versiyonda SAH-P0-03'ün takip dalı olarak tek cümleyle sorulur).

| # | Konu başlığı | Karşılayan sorular (ana → destek) |
|---|---|---|
| 1 | Mevcut iş süreçleri ve gerçek akışlar | DEP-P0-01, SAT-P0-01, TES-P0-01, DEP-P0-07 · SAH-P0-01, SAN-P1-05 |
| 2 | Malzeme giriş-çıkış | DEP-P0-01, SAN-P0-01, TES-P0-01, SAN-P0-05 · SAT-P1-02, SEV-P0-01, SAN-P1-02 |
| 3 | İrsaliye, fatura, diğer belgeler | MUH-P0-02, MUH-P0-04, TES-P0-01, SAT-P0-02, SAT-P0-03 · SAN-P0-01, SEV-P0-03, SEV-P0-04, SAN-P1-03, SAT-P2-01 |
| 4 | Lokasyonlar arası hareketler | DEP-P0-05, DEP-P0-02, SAN-P0-06, SAN-P0-03 · SEV-P0-03, SEV-P1-01 |
| 5 | Malzeme tanımlama, kodlama, sınıflandırma | DEP-P0-03 · DEP-P1-01, MUH-P1-01 |
| 6 | Ölçü birimleri ve miktar takibi | DEP-P0-04, TES-P0-02, SEV-P0-04, DEP-P0-08 (dökme dalı) · DEP-P2-03 |
| 7 | Sayım, fark, kayıp, fire, iade | DEP-P0-08, DEP-P0-09, SAH-P0-10, DEP-P0-06 · TES-P0-04, MUH-P2-01, SAT-P2-01, DEP-P2-01 |
| 8 | Kullanıcılar, görevler, yetkiler, onay | SAH-P0-06, SAH-P0-08, DEP-P0-08 · DEP-P1-03, SAN-P1-04 |
| 9 | Excel, fiziksel kayıtlar, yazılımlar | DEP-P0-03, MUH-P0-01, DEP-P0-01 · SAH-P1-01, SAN-P1-05 |
| 10 | Muhasebe, satın alma ve diğer birimler | MUH-P0-04, SAT-P0-01, SAN-P0-03, MUH-P0-03, MUH-P0-05 · MUH-P1-01 |
| 11 | İstisnai durumlar, günlük problemler | TES-P0-03, DEP-P0-06, TES-P0-02, SAH-P0-03 · SAT-P1-01, SAT-P1-02, SAN-P1-04, DEP-P1-04 |
| 12 | VT'yi doğrudan etkileyen alanlar/kurallar | SAT-P0-02, DEP-P0-04, DEP-P0-05, DEP-P0-06, MUH-P0-03, SAN-P0-02, SAN-P0-05, SAH-P0-07 · DEP-P1-03, SAN-P1-03 |
| 13 | Raporlama, yönetici beklentileri, gelecek | SAH-P0-03, SAH-P0-07, SAN-P0-02 · SAH-P1-04, SAH-P1-05, MUH-P1-02, SAN-P2-01 |
| 14 | Mobil, internet, barkod, entegrasyon | SAN-P0-04, TES-P0-02, SEV-P0-04 · DEP-P1-05, TES-P1-01, SEV-P2-01 |
| 15 | Karar verici, bütçe, zaman, başarı kriteri | SAH-P0-04, SAH-P0-03 |
| 16 | Ölçek (kalem, hacim, kullanıcı, lokasyon) | SAH-P0-05, SAH-P0-06, DEP-P0-03, DEP-P0-07, SAT-P0-03, DEP-P0-02 · SEV-P0-02 |
| 17 | ROI baz verisi | SAH-P0-10 (yıllık alım, ortalama stok, personel maliyeti dahil), SAH-P0-06, DEP-P0-03, DEP-P0-07, DEP-P0-08, DEP-P0-09, SAT-P0-04, MUH-P0-04, SAN-P0-04 · MUH-P1-02, DEP-P1-04, SAH-P1-04 |
| 18 | Değişim yönetimi, kullanıcı benimsemesi | SAH-P0-06 · SAH-P1-03, DEP-P1-06, TES-P1-01, SAH-P1-01 |
| 19 | Geçmiş veri aktarımı, geçiş | SAH-P0-09 · MUH-P1-01, DEP-P1-01 |
| 20 | Demirbaş/alet/kalıp-iskele kapsamı | SAH-P1-05, DEP-P1-02, SAN-P1-01 · DEP-P2-02 |
| 21 | e-İrsaliye/e-Fatura, muhasebe entegrasyonu | MUH-P0-01, MUH-P0-02, MUH-P0-04, SAH-P0-02 |
| 22 | Önceden denenmiş/bırakılmış yöntemler | SAH-P1-01 (+ SAH-P0-03 takip dalı) |
| 23 | Veri sahipliği, gizlilik, barındırma, destek | SAH-P1-02, SAH-P2-01 · TES-P0-03 (fotoğraf) |

> Not (P0 kuralı): 20 ve 22 numaralı başlıklar yalnız P1 sorularla karşılanır; bunların cevabı tasarımı değil kapsam opsiyonlarını belirler. Ziyarette sorulamazsa teklifte "opsiyon / varsayım" olarak yazılır, kırmızı çizgi değildir.

---

## EK-D. Rol Başına Soru Sayıları ve Tahmini Süre

Süre varsayımı: P0 ≈ 3 dk, P1 ≈ 2 dk, P2 ≈ 1,5 dk (yalnız soru-cevap; tur, malzeme izi ve sayım hariç). Bir kişi birden fazla rol üstlenirse ÇK soruları düşer, süre kısalır.

| Rol | P0 | P1 | P2 | Toplam | ÇK işaretli | Tahmini süre (tümü) | Yalnız P0 | 2 saatlik versiyonda (2S) |
|---|---|---|---|---|---|---|---|---|
| Sahip (SAH) | 10 | 5 | 1 | 16 | 1 | ~42 dk | ~30 dk | 9 soru, 27 dk |
| Depo (DEP) | 9 | 6 | 3 | 18 | 0 | ~44 dk | ~27 dk | 8 soru, 24 dk (+ tur/iz 15 dk) |
| Satın Alma (SAT) | 4 | 2 | 1 | 7 | 0 | ~18 dk | ~12 dk | 2 soru, 6 dk |
| Muhasebe (MUH) | 5 | 2 | 1 | 8 | 1 | ~21 dk | ~15 dk | 3 soru, 9 dk |
| Şantiye (SAN) | 6 | 5 | 1 | 12 | 1 | ~30 dk | ~18 dk | 4 soru, 12 dk |
| Saha Teslim (TES) | 4 | 1 | 1 | 6 | 1 | ~16 dk | ~12 dk | — |
| Sevkiyat (SEV) | 4 | 1 | 1 | 6 | 1 | ~16 dk | ~12 dk | — (satış varsa 3 soru, 9 dk) |
| **Toplam** | **42** | **22** | **9** | **73** | **5** | **~3 sa 7 dk** | **~2 sa 6 dk** | **26 soru, 78 dk** |

Ek süreler: gözlem turu 15–30 dk · malzeme izi 3 hareket 30–45 dk · sayısal sağlama 3–5 kalem 15–30 dk.

**2 saatlik versiyon hesabı:** 26 soru × 3 dk = 78 dk + tur/iz (a)+(b) 15 dk (DEP-P0-01/02/05 ile birleşik) + açılış/rol eşleme 10 dk + kontrol ve kapanış 17 dk = **120 dk**. Sayısal sağlama ve iz (c) 2 saatlik versiyonda yapılmaz; takip görüşmesine kalır.

**2S listesi (26):** SAH-P0-01, 03, 04, 05, 06, 07, 08, 09, 10 · DEP-P0-01…08 · SAT-P0-02, 03 · MUH-P0-01, 02, 03 · SAN-P0-01…04. 17 P0 kritik veri alanının tamamı bu 26 soruyla kapsanır.

**2 saatte telefona / takip görüşmesine kalanlar:** SAT-P0-01, SAT-P0-04, MUH-P0-04, MUH-P0-05 (ÇK), SAN-P0-05, SAN-P0-06 (ÇK), TES-P0-01…04, DEP-P0-09, SEV-P0-03 ve tüm P1/P2'ler. Bunlardan P0 olanların taşıdığı kritik veri alanları P1 önceliklidir (talep/sipariş, gelen e-irsaliye, sarf anı, kabul farkı, fire türleri).

**Kurallar**
- **Satış kuralı:** SAH-P0-01'de satış anlamlı ise SEV-P0-01, 02 ve 04 2S olur; yerlerine SAT-P0-02 ve SAT-P0-03 telefona kalır (toplam yine 26 soru).
- **Muhasebe kuralı:** Muhasebe kişisi sahadaysa SAH-P0-02 atlanır. Muhasebe dışarıdaysa SAH-P0-02 sorulur ve MUH-P0-01/02/03'ün yerine sahip oturumu sonunda 10 dk mali müşavir araması yapılır (bölüm 8 kartı).
- **Tek kişi rotası** (bir kişi her şeyi yapıyorsa): SAH → DEP → (SAT + SAN + TES soruları aynı kişiye, 15 dk) → mali müşavir telefonu. ÇK soruları düşer.

---

## EK-E. Veri Varlığı Kodları (hipotez model)

V01 Malzeme · V02 Malzeme Grubu · V03 Eş-ad/Dış Kod · V04 Birim/Dönüşüm · V05 Lokasyon · V06 Proje/Maliyet Merkezi · V07 Tedarikçi · V08 Müşteri · V09 Taşeron · V10 Belge · V11 Stok Hareketi (başlık) · V12 Stok Hareketi (satır) · V13 Hareket Türü · V14 Stok Bakiyesi · V15 Malzeme-Lokasyon Parametresi (min/maks) · V16 Lot/Parti · V17 Sayım · V18 Demirbaş · V19 Zimmet · V20 Kiralık Ekipman · V21 Satın Alma Talebi · V22 Sipariş · V23 Personel/Teslim Alan · V24 Kullanıcı/Rol/Yetki · V25 Onay Akışı · V26 Ek/Fotoğraf · V27 Denetim İzi · V28 Araç/İş Makinesi · V29 Dönem/Kilit · V30 Entegrasyon Kaydı
