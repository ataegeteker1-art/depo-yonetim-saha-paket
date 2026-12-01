# A3 — Stok Kontrol Haritası
**Hazırlayan:** A3 (Depo, Stok ve Envanter Kontrol) · **Tarih:** 2026-11-30 · **Saha ziyareti:** 2 Aralık 2026

> Bu belgede firmaya dair **hiçbir doğrulanmış bilgi yoktur.** Her satır, sahada sorulup doğrulanacak bir hipotezdir. Etiketler: `[SEKTÖR-GENEL]` = sektörde yaygın uygulama, bu firma için doğrulanmadı; `[VARSAYIM]` = mantıksal çıkarım, doğrulanması gerekir.
> Kısaltmalar: VT = veritabanı; "kart" = malzeme kartı.

---

## 1. Ana Tablo

| ID | Konu | Neden kritik | Sorulacak soru(lar) | İstenecek kanıt | Veritabanı etkisi | Etiket |
|---|---|---|---|---|---|---|
| STK-01 | Malzeme kartı varlığı ve ana listesi | Kart yoksa ilk iş "malzeme ana verisi oluşturma" olur; veri aktarım eforu ve fiyatı buna bağlı | "Elinizdeki malzemelerin bir listesi var mı? Bana açıp gösterebilir misiniz?" · "Yeni bir malzeme ilk kez geldiğinde nereye, nasıl yazılıyor?" | Malzeme listesi Excel/defter sayfası; muhasebe yazılımındaki stok kartı ekran görüntüsü; toplam kalem sayısı | `Malzeme` varlığının başlangıç verisi; Excel import modülü gerekli mi; kalem sayısı → ölçek | [SEKTÖR-GENEL] |
| STK-02 | Kodlama mantığı | Kod yapısı (anlamlı/sırasal) arama, barkod ve raporlamayı belirler; muhasebe kodu ile eşleşme entegrasyonu belirler | "Malzemelere kod veriyor musunuz? Kodu kim, nasıl veriyor?" · "Muhasebedeki stok kodu ile depodaki isim aynı mı, yoksa ayrı mı takip ediliyor?" | Kodlu bir liste örneği; muhasebe raporu; bir irsaliyede tedarikçi kodu | `Malzeme.kod` benzersizlik kuralı; `Malzeme–DışKod` (muhasebe/tedarikçi kodu) eşleme tablosu gerekebilir | [SEKTÖR-GENEL] |
| STK-03 | Sınıflandırma (grup/alt grup) | Raporlama, yetki ve sayım planı gruplara göre kurulur; dökme/adetli/demirbaş ayrımı farklı akış gerektirir | "Malzemeleri kendi aranızda nasıl gruplarsınız? (ör. kaba yapı, ince işler, elektrik, sarf…)" · "Demirbaş/alet ile sarf malzemeyi ayrı mı tutuyorsunuz?" | Grup/kategori sütunlu Excel; depo raf düzeni fotoğrafı | `MalzemeGrubu` (hiyerarşik mi tek seviye mi); `Malzeme.tip` (sarf/dökme/demirbaş/tekrar kullanılan) | [SEKTÖR-GENEL] |
| STK-04 | Mükerrer kart / farklı isimle kayıt | Aynı malzeme 2–3 adla kayıtlıysa stok bölünür, "var ama yok görünür", gereksiz alım olur | "Aynı malzemenin farklı isimlerle yazıldığı oluyor mu? Örneğin 'Ø12 demir', '12'lik nervürlü' gibi?" · "Listede birbirine benzeyen satırları birlikte bakabilir miyiz?" | Listeden 10–20 satırlık örnek; aynı malzemenin farklı belgelerde nasıl yazıldığı (irsaliye vs defter) | Kart oluşturmada onay/tekilleştirme kuralı; `Malzeme.eş_ad` (alias) alanı; veri temizliği aktarım eforuna eklenir | [SEKTÖR-GENEL] |
| STK-05 | Varyantlar (marka/ebat/kalite/renk) | Demir çapı, çimento sınıfı, seramik seri/renk/kalibre gibi varyantlar ayrı kart mı, özellik mi — VT yapısını değiştirir | "Aynı malzemenin farklı ebat/marka/kalitesi ayrı ayrı mı takip ediliyor, yoksa tek kalem mi?" · "Marka değişince stokta ayrı mı tutulmalı?" | Farklı varyantların geçtiği irsaliyeler; seramik kutusu etiketi fotoğrafı | Varyant = ayrı `Malzeme` kaydı mı, yoksa `Malzeme–Özellik` (nitelik) yapısı mı | [SEKTÖR-GENEL] |
| STK-06 | Ölçü birimleri: alış/stok/kullanım | Birim uyuşmazlığı en sık stok farkı nedenlerindendir; tek birimli tasarım sonradan değiştirmesi pahalıdır | "Bu malzemeyi tedarikçi hangi birimle getiriyor, siz hangi birimle sayıyorsunuz, şantiyeye hangi birimle veriyorsunuz?" (Bölüm 2'deki örneklerle sor) | Aynı malzemeye ait irsaliye + depo kaydı + şantiye çıkış fişi (3'lü) | `Birim`, `Malzeme–Birim` (çoklu birim), `BirimDönüşüm` varlıkları; hareket satırında birim + stok birimi karşılığı | [SEKTÖR-GENEL] |
| STK-07 | Dönüşüm katsayısı sabit mi, değişken mi | Katsayı tedarikçiye/partiye göre değişiyorsa (ör. kutu m²'si, demir boy ağırlığı, kantar tonajı) sabit tablo yetmez | "Bir torba / bir kutu / bir boy kaç kilo-metre-m² ediyor, her tedarikçide aynı mı?" · "Kantardan gelen ton ile irsaliyedeki ton farklı çıkıyor mu?" | Farklı tedarikçilerin irsaliyeleri; kantar fişi; ürün etiketi/teknik föy | `BirimDönüşüm` anahtarı: malzeme bazlı mı, malzeme+tedarikçi mi, hareket satırında manuel katsayı mı | [SEKTÖR-GENEL] |
| STK-08 | Ondalık hassasiyet ve yuvarlama | Ton/m³ gibi birimlerde ondalık gerekir; yuvarlama birikerek fark üretir | "Miktarları küsuratlı yazıyor musunuz? (ör. 2,35 ton, 12,5 metre)" · "Yarım torba, kesik boy gibi kısmi kullanım nasıl yazılıyor?" | Kayıtlarda küsurat örneği | Miktar alanı ondalık basamak sayısı; birim bazında hassasiyet kuralı | [VARSAYIM] |
| STK-09 | Lokasyon yapısı (depo/şantiye/açık alan) | Çoklu lokasyon stoku VT'nin temelidir; lokasyon sayısı fiyat ve lisans karşılaştırmasını etkiler | "Malzeme fiziksel olarak hangi yerlerde duruyor? Hepsini sayabilir miyiz (merkez depo, şantiyeler, açık alan, başka yer)?" · "Her şantiyenin kendi deposu var mı?" | Lokasyon listesi; kroki/fotoğraf; şantiye bazlı ayrı Excel'ler | `Lokasyon` (tip: merkez depo/şantiye/açık alan/araç/taşeron/sanal); stok bakiyesi = malzeme × lokasyon | [SEKTÖR-GENEL] |
| STK-10 | Lokasyon içi raf/bölge | Raf düzeyi takip ek veri girişi ve etiket ister; gerekmiyorsa kapsam dışı bırakılır | "Depoda bir malzemeyi ararken nereye bakacağınızı nasıl biliyorsunuz?" · "Raf/bölge numarası var mı?" | Depo fotoğrafı; raf etiketi | `Lokasyon` hiyerarşisi (depo → bölge → raf) veya tek seviye | [SEKTÖR-GENEL] |
| STK-11 | Araç üstü, taşeron elinde, doğrudan şantiyeye teslim | Bu stoklar genelde "görünmez" kalır; kayıp ve hakediş kesintisi riskinin merkezi | "Taşerona malzeme veriyor musunuz? Verilen malzeme kimin stoğunda görünüyor, işi bitince ne oluyor?" · "Depoya hiç uğramadan şantiyeye gelen malzeme nasıl kaydediliyor?" · "Yolda/araçta bekleyen malzeme oluyor mu?" | Taşerona teslim tutanağı; doğrudan şantiye irsaliyesi; hakediş kesinti belgesi | `Lokasyon.tip = taşeron/araç/transit`; `Taşeron` varlığı; hareket ↔ hakediş ilişkisi; transit (yoldaki stok) durumu | [SEKTÖR-GENEL] |
| STK-12 | Hareket türleri ve belgeleri | Hareket türü listesi VT'deki `HareketTürü` sözlüğünü ve onay akışlarını belirler (bkz. Bölüm 3) | "Bir malzeme depoya girdikten sonra başına neler gelebiliyor? Son bir ayda olan farklı durumları anlatır mısınız?" · "Her birinde bir kâğıt/kayıt oluşuyor mu?" | Her tür için birer belge örneği (giriş, çıkış, transfer, iade, fire) | `StokHareketi` (başlık+satır), `HareketTürü`, `Belge` ilişkisi; tür bazlı zorunlu alan ve onay kuralları | [SEKTÖR-GENEL] |
| STK-13 | Transfer tek adım mı, iki adım mı | İki adımda (gönderildi → teslim alındı) transit stok ve onay gerekir; VT ve ekran sayısını değiştirir | "Bir şantiyeden diğerine malzeme gittiğinde, gönderen mi yazıyor, alan mı, ikisi de mi?" · "Gönderilen ile ulaşan farklı çıkarsa ne yapılıyor?" | Transfer belgesi/fişi; WhatsApp mesajı örneği (anonim) | Transfer = tek hareket mi, `gönderim` + `kabul` iki hareket mi; transit lokasyon; fark kaydı | [SEKTÖR-GENEL] |
| STK-14 | İade (iki yönlü) | Şantiye→depo ve depo→tedarikçi iadeleri farklı belge ve muhasebe etkisi doğurur | "Şantiyeden artan malzeme depoya geri geliyor mu? Nasıl kaydediliyor?" · "Tedarikçiye iade oluyor mu, iade irsaliyesi/faturası kesiliyor mu?" | İade fişi; iade irsaliyesi | `HareketTürü` iade alt tipleri; orijinal harekete referans (iade hangi girişe/çıkışa bağlı) | [SEKTÖR-GENEL] |
| STK-15 | Fire, hurda, kayıp ayrımı | Ayrım yapılmazsa kayıp "fire" içinde kaybolur; ROI'nin ana kalemi kayıp azalmasıdır | "Kırılan, kesimden artan, kaybolan malzeme ayrı ayrı mı yazılıyor? Kim karar veriyor?" · "Geçen ay/yıl ne kadar fire veya kayıp oldu, bir rakam söyleyebilir misiniz?" | Fire/hurda tutanağı; hurda satış belgesi; tahmini kayıp tutarı | Fire/hurda/kayıp ayrı tür + `neden kodu`; onay zorunluluğu; hurdanın satış kaydı (gelir) ilişkisi | [SEKTÖR-GENEL] |
| STK-16 | Zimmet ve emanet/konsinye | Demirbaş/alet zimmeti kişi bazlı takip ister; emanet/konsinye mal firmanın malı değildir ama depoda durur | "El aletleri ve makineler kime verildi, nasıl takip ediliyor?" · "Depoda başkasına ait (tedarikçinin, müşterinin) malzeme duruyor mu?" | Zimmet formu; emanet tutanağı | `Zimmet` (kişi/şantiye ↔ demirbaş); `Stok.sahiplik` (öz mal/emanet/kiralık) alanı | [SEKTÖR-GENEL] |
| STK-17 | Sayım sıklığı ve yöntemi | Sayım yöntemi sayım modülünün kapsamını (tam/döngüsel/kör sayım) belirler; açılış stoku sayımı geçişin ön şartıdır | "En son ne zaman sayım yaptınız? Nasıl yapıldı, kim saydı?" · "Tüm depo mu sayılıyor, yoksa bazı malzemeler mi?" | Son sayım listesi; sayım tutanağı | `Sayım` (başlık), `SayımSatırı` (beklenen/sayılan/fark); sayım sırasında hareket dondurma kuralı | [SEKTÖR-GENEL] |
| STK-18 | Sayım farkı onayı ve kaydı | Farkı kim onaylıyor ve nasıl kayda geçiyor sorusu yetki modelini ve denetim izini belirler | "Sayımda kayıttan az ya da fazla çıkınca ne yapıyorsunuz? Kim karar veriyor?" · "Son sayımda fark ne kadardı?" | Fark tutanağı; düzeltme kaydı; yönetici onayı/imzası | `SayımDüzeltme` hareketi; `OnayAkışı` (eşik tutar/miktar üstü onay); `DenetimİZi` | [SEKTÖR-GENEL] |
| STK-19 | Değerleme: miktar mı, miktar+tutar mı | Tutar takibi fiyat/maliyet alanları, para birimi ve maliyet hesaplaması ekler; kapsamı ciddi büyütür | "Stoğu sadece adet/miktar olarak mı takip ediyorsunuz, yoksa 'depoda kaç liralık mal var' da biliniyor mu?" · "Bu tutarı kim, nereden hesaplıyor?" | Tutar sütunlu stok raporu; muhasebe stok değer raporu | `StokHareketi.birim_fiyat`, `para_birimi`; değerleme yapılacaksa `MaliyetKatmanı` (FIFO) veya hareketli ortalama alanı | [SEKTÖR-GENEL] |
| STK-20 | Maliyet yöntemi ve proje maliyeti | Muhasebe zaten maliyet tutuyorsa yazılım tekrar etmemeli; ama proje/şantiye maliyet raporu isteniyorsa tutar gerekir | "Muhasebe stok maliyetini hangi yöntemle hesaplıyor (biliyorsanız)?" · "Bir şantiyeye ne kadarlık malzeme gittiğini görmek istiyor musunuz?" | Mali müşavir/muhasebe raporu; proje maliyet tablosu | `Proje/MaliyetMerkezi` ilişkisi her çıkış satırında; yöntem yazılımda mı, muhasebede mi kararı | [VARSAYIM] |
| STK-21 | Parti/lot takibi | Lot takibi her harekette ek alan ve lot bazlı bakiye ister; gereksizse büyük yük | "Aynı malzemenin farklı partileri karışırsa sorun olur mu? (ör. seramik renk tonu/kalibre, boya partisi)" · "Bir sorun çıktığında hangi partiden geldiğini bulmanız gerekti mi?" | Lot/parti numaralı etiket; seramik kutusu ton/kalibre etiketi | `Lot` varlığı; stok bakiyesi = malzeme × lokasyon × lot; hareket satırında lot | [SEKTÖR-GENEL] |
| STK-22 | Seri no (demirbaş/makine) | Seri no takibi tekil kayıt (her makine ayrı) gerektirir | "Makine ve aletlerin seri numarası kayıtlı mı? Arıza/kayıpta neyle takip ediyorsunuz?" | Demirbaş listesi; fatura/garanti belgesi | `Demirbaş` (seri no, durum, zimmet); miktarlı stoktan ayrı tekil varlık | [SEKTÖR-GENEL] |
| STK-23 | Son kullanma tarihi (SKT) | Kimyasal, yapıştırıcı, derz dolgu, izolasyon malzemesi, katkılar raf ömrüne sahip olabilir; çimento nemle bozulur | "Tarihi geçen, bozulan malzeme oluyor mu? Hangileri?" · "İlk gelen ilk kullanılır kuralı uygulanıyor mu?" | Ürün etiketinde üretim/SKT; bozulan malzeme örneği/tutanağı | Lot ile birlikte `son_kullanma_tarihi`; SKT uyarısı; FEFO çıkış kuralı (opsiyonel) | [SEKTÖR-GENEL] |
| STK-24 | Sertifika / test raporu | Demir, hazır beton, bazı yapı malzemelerinde test raporu/uygunluk belgesi istenebilir; belge ekleme modülü ve saklama ihtiyacı doğurur | "Demir, beton gibi malzemelerde gelen sertifika, test raporu, numune sonucu nerede saklanıyor?" · "Bir denetimde bu belgeyi kaç dakikada bulabiliyorsunuz?" | Sertifika/test raporu örneği; dosya klasörü fotoğrafı | `Ek/Belge` ↔ `StokHareketi` / `Lot` ilişkisi; dosya saklama hacmi | [SEKTÖR-GENEL] |
| STK-25 | Min stok / kritik seviye / sipariş noktası | Uyarı ve otomatik talep modülü kapsamını belirler; iş akışı stok-dışı (satın alma) tarafa uzanır | "Bir malzemenin bittiğini nasıl fark ediyorsunuz? Hiç iş, malzeme yokluğundan durdu mu?" · "Bazı malzemelerde 'en az şu kadar bulunsun' diye bir miktar var mı?" | Bir stoksuzluk örneği; varsa kritik seviye listesi | `Malzeme–Lokasyon` bazında min/maks/sipariş noktası alanları; uyarı/bildirim; satın alma talebine bağlantı | [SEKTÖR-GENEL] |
| STK-26 | Kayıtsız çıkış ve imzasız teslim | Kontrolsüz çıkış stok farkının ana kaynağıdır; imza/onay gereksinimi mobil ekranı ve onay akışını belirler | "Depo sorumlusu yokken malzeme alınabiliyor mu? O zaman ne oluyor?" · "Malzeme verilirken teslim alan imza atıyor mu, ya da bir yere yazılıyor mu?" | Teslim fişi (imzalı/imzasız); depo giriş-çıkış fiziki kontrolü gözlemi | Çıkışta `teslim_alan` zorunlu; imza/fotoğraf eki; sonradan girilen hareket için `gerçekleşme_tarihi` ≠ `kayıt_tarihi` | [SEKTÖR-GENEL] |
| STK-27 | Görevler ayrılığı | Aynı kişi teslim alıp, kaydedip, sayıyorsa hata/suistimal görünmez; rol-yetki modelini belirler | "Malzemeyi teslim alan, deftere yazan ve sayan kişi aynı mı?" · "Bir kaydı sonradan kim değiştirebiliyor?" | Organizasyon/sorumluluk bilgisi; değiştirilmiş kayıt örneği | `Kullanıcı–Rol–Yetki`; hareket oluşturan ≠ onaylayan kuralı; `DenetimİZi` (kim, ne zaman, neyi değiştirdi) | [SEKTÖR-GENEL] |
| STK-28 | Negatif stok | Kayıtlarda eksi stok çıkıyorsa giriş eksik/geç yazılıyor demektir; yazılımın eksiye izin verip vermeyeceği kritik karar | "Kayıtta olmadığı halde malzeme verildiği oluyor mu? (ör. irsaliye sonra geliyor)" · "Excel'de eksi bakiye gördüğünüz oluyor mu?" | Excel'de eksi bakiye satırı; geç girilen irsaliye örneği | Negatif stok: engelle / uyar / izin ver + sonradan mutabakat kuralı; geriye dönük tarihli giriş yetkisi | [SEKTÖR-GENEL] |
| STK-29 | Geriye dönük düzeltme | Kapanmış dönemde hareket değişirse muhasebe ile tutarsızlık doğar | "Yanlış yazılan bir kayıt nasıl düzeltiliyor — silinip yeniden mi yazılıyor, yoksa ters kayıt mı yapılıyor?" | Düzeltilmiş kayıt örneği | Silme yok, ters kayıt (iptal hareketi) kuralı; dönem kapama/kilit | [VARSAYIM] |
| STK-30 | Satış/sevkiyat çıkışı (Bölüm 1.2 hipotezi) | Firma malzeme satıyorsa müşteri, sevk irsaliyesi ve satış çıkışı ayrı akış olur; kapsam büyür | "Malzemenin bir kısmını dışarıya (müşteriye, başka firmaya) satıyor ya da sevk ediyor musunuz?" · "Bu durumda stoktan nasıl düşülüyor?" | Satış irsaliyesi/faturası; müşteri listesi (anonim) | `Müşteri` varlığı; `HareketTürü = satış çıkışı`; sevk irsaliyesi `Belge` ilişkisi; rezerv/sipariş stoku | [VARSAYIM] |

---

## 2. Birim Dönüşüm Örnek Tablosu (inşaat malzemeleri)

> Tüm satırlar `[SEKTÖR-GENEL]`. Katsayılar bilinçli olarak yazılmamıştır; ürün, ebat ve tedarikçiye göre değişir ve sahadan alınmalıdır.

| Malzeme | Tipik alış birimi | Tipik stok birimi | Tipik kullanım/çıkış birimi | Uyuşmazlık riski | Sorulacak soru |
|---|---|---|---|---|---|
| İnşaat demiri | ton (kantar/irsaliye) | boy veya kg | boy, kesik parça, kg | Teorik ağırlık ile kantar ağırlığı farkı; çap bazında boy ağırlığı farklı; kesim artığı | "Demiri ton alıp şantiyeye boy olarak mı veriyorsunuz? Kesimden artan parçalar nasıl kaydediliyor?" |
| Çimento (torbalı) | ton veya torba | torba | torba | Torba ağırlığı ürüne göre değişebilir; yırtık/nemlenmiş torba | "Çimento faturası ton mu torba mı? Depoda torba mı sayıyorsunuz?" |
| Çimento (dökme) | ton (kantar) | ton | ton (silodan) | Silo içi stok sayılamaz; kantar farkı | "Dökme çimento varsa silodaki miktar nasıl biliniyor?" |
| Kum / agrega / mıcır | m³ veya ton (kantar) | m³ veya ton | kova, kamyon, m³ | Nem ve sıkışmaya bağlı m³↔ton farkı; yığın ölçülemez | "Kum, mıcır kamyonla gelince m³ mü ton mu yazılıyor? Yığından ne kadar kullanıldığını nasıl biliyorsunuz?" |
| Hazır beton | m³ (irsaliye) | (çoğu zaman stoğa girmez) | m³ (döküm) | Siparişle gelen arasında fark; artan/geri dönen beton | "Beton siparişi, gelen irsaliye ve dökülen miktar karşılaştırılıyor mu?" |
| Seramik / fayans | m² | kutu | m² veya kutu | Kutu içi m² ebada göre değişir; parti/ton/kalibre farkı | "Seramiği m² alıp kutu olarak mı sayıyorsunuz? Bir kutu kaç m² — her üründe aynı mı?" |
| Kablo | makara veya metre | metre | metre | Makara üstü yazan ile kalan metre farkı; kesik parça | "Yarım makara kablo depoya dönünce kalan metre nasıl belirleniyor?" |
| Boru (PVC/PPRC/çelik) | boy veya metre | boy | metre veya boy | Boy uzunluğu ürüne göre değişir; kesik parça | "Boruları boy mu metre mi takip ediyorsunuz?" |
| Tuğla / briket / gazbeton | palet veya adet | palet veya adet | adet | Palet içi adet tedarikçiye göre değişir; kırık | "Palet içinde kaç adet olduğu belli mi? Kırıklar nasıl düşülüyor?" |
| Boya | kova/teneke (kg veya litre) | kova | litre/kg, kısmi kova | Açılmış kova; renk/parti | "Açılmış kova depoya dönerse nasıl yazılıyor?" |
| Yalıtım levhası (EPS/XPS/taşyünü) | paket veya m² / m³ | paket | m² veya adet | Paket içi m² kalınlığa göre değişir | "Yalıtım levhası paket mi m² mi alınıyor?" |
| Hırdavat (vida, dübel, çivi) | kutu / kg / paket | adet veya kutu | adet veya avuç | Adet bazında takip pratik değil | "Vida-çivi gibi küçük malzemeleri tek tek mi, kutu olarak mı takip etmek istersiniz?" |
| Kereste / OSB / plywood | m³ veya adet | adet | adet / kesik parça | m³ ↔ adet ebada göre; kalıpta tekrar kullanım | "Kereste m³ mü alınıyor? Kalıptan sökülen tahta geri stoğa giriyor mu?" |
| Yakıt (motorin) | litre | litre | litre (makine/araç başına) | Tank seviyesi ölçümü; kayıtsız dolum | "Yakıt hangi makineye ne kadar verildi, nasıl takip ediliyor?" |

---

## 3. Hareket Türleri Listesi

> Tümü `[SEKTÖR-GENEL]` hipotez. "Onay gerekir mi" sütunu sahada doldurulacaktır.

| # | Hareket türü | Yön | Tipik belge | Onay gerekir mi? (sorulacak) | Stok etkisi |
|---|---|---|---|---|---|
| H01 | Tedarikçiden giriş (merkez depoya) | + | Alış irsaliyesi (kâğıt/e-irsaliye), kantar fişi | "Teslim alan tek başına kaydedebilir mi, kontrol eden biri var mı?" | Depo lokasyonu + |
| H02 | Tedarikçiden doğrudan şantiyeye giriş | + | Alış irsaliyesi (şantiye adresli) | "Şantiyede kim teslim alıyor, kayıt merkeze nasıl ulaşıyor?" | Şantiye lokasyonu + |
| H03 | Kısmi teslimat / eksik-fazla teslim | + (kısmi) | İrsaliye + tutanak | "Eksik gelen mal için kim karar veriyor?" | Gelen miktar kadar +; açık sipariş bakiyesi |
| H04 | Şantiyeye/kullanıma çıkış (sarf) | − | Çıkış/teslim fişi, defter | "Çıkış için talep/izin gerekiyor mu?" | Lokasyon −; proje maliyetine yazılır |
| H05 | Lokasyonlar arası transfer | −/+ | Transfer fişi, sevk irsaliyesi (gerekirse) | "Gönderen ve alan ayrı ayrı onaylıyor mu?" | Kaynak −, hedef + (iki adımlıysa arada transit) |
| H06 | Şantiyeden depoya iade | +/− | İade fişi | "İade kontrol edilip mi kabul ediliyor?" | Şantiye −, depo +; proje maliyetinden düşer |
| H07 | Tedarikçiye iade | − | İade irsaliyesi / iade faturası | "Kim karar veriyor, muhasebe nasıl haberdar oluyor?" | Depo − |
| H08 | Taşerona malzeme teslimi | − (veya taşeron lokasyonuna transfer) | Teslim tutanağı | "Taşerona verilen malzeme hakedişten kesiliyor mu, kim onaylıyor?" | Lokasyon − / taşeron lokasyonu + |
| H09 | Fire | − | Fire tutanağı | "Fireyi kim onaylıyor, bir sınır var mı?" | Lokasyon −; neden kodu |
| H10 | Hurda (ve hurda satışı) | − | Hurda tutanağı, satış belgesi | "Hurda satılıyor mu, geliri nereye yazılıyor?" | Lokasyon − |
| H11 | Kayıp / çalıntı | − | Tutanak (gerekirse olay kaydı) | "Kayıp kim tarafından, nasıl onaylanıyor?" | Lokasyon −; ayrı raporlanmalı |
| H12 | Sayım düzeltmesi (fazla/eksik) | ± | Sayım tutanağı | "Farkı kim onaylıyor?" | Fark kadar ± |
| H13 | Zimmet verme | − (kullanılabilir stoktan) / kişiye + | Zimmet formu | "Zimmet için imza alınıyor mu?" | Depo −; kişi/şantiye zimmeti + |
| H14 | Zimmet iadesi / arıza / kayıp zimmet | +/− | Zimmet iade formu | "Arızalı/kayıp alet nasıl kapatılıyor?" | Kişi −; depo + veya hurda/kayıp |
| H15 | Emanet/konsinye giriş-çıkış | ± (sahiplik ayrı) | Emanet tutanağı | "Başkasına ait malzeme ayrı mı tutuluyor?" | Fiziksel stok ±; öz mal stoğunu etkilemez |
| H16 | Satış / müşteriye sevk (hipotez) | − | Sevk irsaliyesi, satış faturası | "Satış çıkışını kim onaylıyor?" | Lokasyon −; satış geliri (muhasebe) |
| H17 | Açılış stoku | + | Açılış sayım listesi | "Açılış sayımını kim onaylayacak?" | İlk bakiye |
| H18 | İptal / ters kayıt | Orijinalin tersi | Düzeltme notu | "Hatalı kaydı kim iptal edebilir?" | Orijinal etkiyi geri alır |

---

## 4. Kontrol Zaafları Kontrol Listesi

| # | Zaaf | Sahada gözlemle nasıl tespit edilir | Yazılım kontrolü |
|---|---|---|---|
| Z01 | Kayıtsız çıkış | Depo girişi açık/kilitsiz mi; sorumlu yokken kim anahtar sahibi; 15 dk gözlemde yazılmadan alınan malzeme var mı | Çıkış hareketi olmadan stok düşmez; sayımda açıklanamayan eksik raporu; çıkışta zorunlu teslim alan |
| Z02 | İmzasız teslim | Son 10 çıkış fişinde imza var mı; teslim alan adı yazılı mı | Mobilde imza/fotoğraf/ad-soyad zorunlu alanı |
| Z03 | Görevler ayrılığı yok (aynı kişi teslim alır-kaydeder-sayar) | "Bu işi başka kim yapıyor?" sorusu; kayıtlardaki el yazısı/kullanıcı tek tip mi | Rol bazlı yetki; sayım düzeltmesini hareketi giren kişi onaylayamaz |
| Z04 | Negatif stok | Excel'de eksi bakiye satırları; irsaliyenin malzemeden günler sonra işlendiği örnekler | Negatif stok engeli veya uyarı + istisna raporu |
| Z05 | Geç / toplu kayıt | Defterde aynı gün ve aynı mürekkeple çok sayıda kayıt; tarih boşlukları | `kayıt_tarihi` ve `gerçekleşme_tarihi` ayrı; gecikme raporu |
| Z06 | Kayıt silme/üzerine yazma | Defterde karalama, Excel'de satır silme; dosya kimde açık | Silme yasak, ters kayıt; denetim izi (audit log) |
| Z07 | Mükerrer malzeme kartı | Listede benzer isimler; aynı malzeme farklı yerlerde farklı adla | Kart açma yetkisi sınırlı; benzer isim uyarısı |
| Z08 | Birim karmaşası | Aynı malzeme bir belgede ton, diğerinde boy/adet | Malzeme bazlı tanımlı birimler; dönüşüm zorunlu |
| Z09 | Doğrudan şantiye teslimatının kayda girmemesi | Şantiyede irsaliye var ama merkez kayıtta yok (iz testinde kontrol) | Şantiye lokasyonuna mobil mal kabul; e-irsaliye eşleştirme |
| Z10 | Kayıt dışı transfer | Şantiyeler arası telefon/WhatsApp ile malzeme aktarımı; belge yok | İki adımlı transfer (gönder/kabul); transit bekleyen raporu |
| Z11 | Fire/kayıp ayrımı yok | Tüm eksikler "fire" olarak yazılıyor mu | Neden kodu zorunlu; eşik üstü onay |
| Z12 | Sayım farkının sessizce düzeltilmesi | Son sayım tutanağında onay imzası var mı; fark nereye yazıldı | Sayım düzeltmesi onay akışı ve ayrı rapor |
| Z13 | Taşeron elindeki malzemenin izlenmemesi | Taşeron teslim tutanağı var mı; hakedişten kesinti yapılmış mı | Taşeron lokasyonu; hakediş kesinti raporu |
| Z14 | Mal kabulde kontrol yok (sayılmadan/tartılmadan imza) | Mal kabul anını gözlemle: sayılıyor mu, irsaliye ile karşılaştırılıyor mu | Kabulde irsaliye miktarı vs sayılan miktar ayrı alanlar; fark tutanağı |
| Z15 | Açık alan stoklarının sahipsiz olması | Açık alandaki yığınların sorumlusu ve etiketi var mı | Açık alan da bir lokasyon; sorumlu kullanıcı atanır |

---

## 5. Sahada "Hızlı Sayım Sağlaması" Prosedürü (3–5 kalem, ~20–30 dk)

> Amaç denetim değil, kayıt güvenilirliği hakkında örnek veri toplamaktır. İzin alınmadan yapılmaz. Açılış: "Sistemin nasıl çalışması gerektiğini anlamak için birkaç malzemede kayıtla rafı karşılaştırabilir miyiz?"

1. **İzin ve kayıt kaynağı:** Depo sorumlusundan izin al; hangi kaydın "güncel stok" olduğunu sor (Excel, defter, muhasebe yazılımı). Birden fazlaysa hepsini not et.
2. **Kalem seçimi (3–5):** Farklı türlerden seç — 1 adetli/küçük (hırdavat/elektrik), 1 birim dönüşümlü (seramik kutu/m², kablo metre, demir boy/ton), 1 dökme/açık alan (kum, tuğla paleti), mümkünse 1 yüksek değerli, 1 sık hareketli. Kalemi kayda bakmadan önce seç (yönlendirme olmasın).
3. **Kayıttaki miktarı önce al:** Kayıttaki miktarı, birimi ve son kayıt tarihini yaz; ekran/sayfa fotoğrafı çek.
4. **Fiziksel say:** Depo sorumlusuyla birlikte say; birimi kayıttaki birime çevir. Sayılamayan (dökme) kalemde "tahmini" olarak işaretle.
5. **Açık hareketleri sor:** "Bugün/dün giriş veya çıkış olup da henüz yazılmayan var mı?" — varsa farkın açıklanan kısmı olarak ayrıca not et.
6. **Kaydet:** Kalem | kayıt miktarı | fiziksel miktar | birim | fark | fark % | açıklanan fark | açıklanamayan fark | not (Çıktı 4'teki ölçek/ROI formuna).
7. **Yorumlama sınırı:** 3–5 kalemlik örnek firmanın genel stok doğruluğunu temsil etmez; bulgu `[SAHADA-DOĞRULANDI]` (kalem bazında) olarak kaydedilir, genelleme yapılmaz. Fark bulunursa kişiyi suçlayıcı yorum yapılmaz.

---

## 6. Veritabanı Kararını Değiştiren Stok Soruları (A4'e girdi, 15 madde)

| # | Karar noktası (soru) | Cevaba göre VT değişikliği | Bağlı satır |
|---|---|---|---|
| 1 | Bir malzeme birden fazla birimle alınıp/stoklanıp/çıkılıyor mu? | Tek birim alanı ↔ `Malzeme–Birim` + `BirimDönüşüm` tablosu | STK-06 |
| 2 | Dönüşüm katsayısı malzemeye mi, tedarikçiye/partiye mi bağlı? | Dönüşüm anahtarı: malzeme / malzeme+tedarikçi / hareket satırında katsayı | STK-07 |
| 3 | Varyantlar (ebat/marka/renk) ayrı kart mı, özellik mi? | Düz `Malzeme` ↔ `Malzeme–Nitelik` yapısı | STK-05 |
| 4 | Hangi lokasyon tipleri var (depo, şantiye, açık alan, araç, taşeron)? Raf seviyesi gerekli mi? | `Lokasyon` tipi ve hiyerarşi derinliği | STK-09/10/11 |
| 5 | Transfer tek adımlı mı, gönderen-alan onaylı iki adımlı mı? | Tek hareket ↔ iki hareket + transit durum | STK-13 |
| 6 | Bir irsaliye birden fazla lokasyona/şantiyeye bölünebiliyor mu? | Belge ↔ hareket 1:1 ↔ 1:N; lokasyon başlıkta mı satırda mı | STK-12, H01–H02 |
| 7 | Stok yalnız miktar mı, miktar+tutar mı izlenecek? | Fiyat/maliyet alanları ve değerleme mantığı var/yok | STK-19 |
| 8 | Maliyet yöntemi yazılımda mı hesaplanacak (FIFO/ortalama), muhasebede mi kalacak? | `MaliyetKatmanı` tablosu var/yok | STK-20 |
| 9 | Her çıkış bir projeye/maliyet merkezine bağlanmalı mı? | Çıkış satırında zorunlu `Proje` FK | STK-20, H04 |
| 10 | Lot/parti ve SKT takibi gerekli mi, hangi malzemelerde? | Bakiye boyutu malzeme×lokasyon ↔ malzeme×lokasyon×lot; malzeme bazlı "lot takipli" bayrağı | STK-21/23 |
| 11 | Demirbaş/aletler tekil (seri no) mi takip edilecek, zimmet kişiye mi şantiyeye mi? | Ayrı `Demirbaş` + `Zimmet` varlıkları | STK-16/22 |
| 12 | Emanet/kiralık/taşeron malı gibi firmaya ait olmayan stok var mı? | `Stok.sahiplik` boyutu | STK-11/16 |
| 13 | Negatif stoka izin verilecek mi; geriye dönük tarihli kayıt yapılabilecek mi? | Bakiye kısıtı; `gerçekleşme_tarihi` vs `kayıt_tarihi`; dönem kilidi | STK-28/29 |
| 14 | Hangi hareketler onaya tabi, eşik var mı (fire, sayım farkı, iade, transfer)? | `OnayAkışı` varlığı ve hareket durum alanı (taslak/onaylı/iptal) | STK-15/18/27 |
| 15 | Firma dışarıya malzeme satıyor/sevk ediyor mu? | `Müşteri`, satış çıkışı türü, sevk irsaliyesi ilişkisi | STK-30 |

---

### Açık konular (A3 kapsamında)
- Dönüşüm katsayıları, sayım sıklığı, kalem sayısı ve fark oranları tamamen bilinmiyor; yalnızca sahada alınabilir.
- Satış/sevkiyat hipotezi (STK-30) doğrulanırsa hareket türleri, belge ve müşteri varlığı genişler — A1/A4/A5 ile birlikte ele alınmalı.
- Değerleme kararı (STK-19/20) muhasebe yazılımına ve muhasebe tarafının yapısına bağlı; A5 bulgularıyla birleştirilmeli.
