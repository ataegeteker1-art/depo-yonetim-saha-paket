# A1 — İnşaat Malzeme Yaşam Döngüsü Senaryo Haritası

**Hazırlayan:** A1 (İnşaat Sektörü Operasyon Uzmanı) · **Tarih:** 2026-11-30 · **Saha ziyareti:** 2 Aralık 2026

> **Okuma kuralı:** Bu dosyadaki tüm satırlar inşaat sektöründe sık görülen pratiklerdir `[SEKTÖR-GENEL]`. **Sarıpekmez İnşaat hakkında bilgi değildir**, sahada sorulacak hipotez havuzudur. Firma hakkında hiçbir şey doğrulanmadı (MASTER_PROMPT 1.3–1.4). Tablolardaki "doğrulama sorusu" sütunu A2'ye ham girdidir; soru ID'si, öncelik ve rol eşlemesi A2'nin işidir.
>
> **Kısaltmalar:** MD = merkez depo · ŞD = şantiye deposu/alanı · Ş.Şefi = şantiye şefi · SA = satın alma · Muh. = muhasebe · İrs. = irsaliye

---

## 1. Ana senaryo tablosu: yaşam döngüsü adımları

| ID | Senaryo | Tetikleyici | Muhtemel aktörler | Muhtemel belge | Yazılım etkisi | Sorulacak doğrulama sorusu | Etiket |
|---|---|---|---|---|---|---|---|
| **TALEP** |||||||| 
| S01 | Şantiyeden malzeme talebi (yazılı/sözlü) | İş programı, eksik malzeme | Ş.Şefi, formen, SA | Talep formu, telefon, WhatsApp mesajı, defter | Talep kaydı, talep→sipariş bağlantısı; sözlüyse modül ihtiyacı belirsiz | "Şantiyede bir malzeme lazım olduğunda kime, nasıl haber veriliyor? Son talebi gösterebilir misiniz?" | [SEKTÖR-GENEL] |
| S02 | Talebin önce depodan karşılanması (stok kontrolü) | Talep geldiğinde | Depo sorumlusu, SA | Yok / stok Excel'i | Lokasyon bazlı anlık stok sorgusu; "depoda var mı" kontrolü yoksa mükerrer alım riski | "Talep gelince önce depoda var mı diye bakılıyor mu, nasıl bakılıyor?" | [SEKTÖR-GENEL] |
| S03 | Talep onayı (tutar/kalem bazlı) | Belirli tutarın üstü, kritik kalem | Sahip, proje müdürü | İmzalı form, sözlü onay | Onay akışı, tutar eşikleri, rol-yetki | "Bir alımı kim onaylıyor? Tutara göre değişiyor mu?" | [SEKTÖR-GENEL] |
| S04 | Acil/plansız talep (onay sonradan) | Beton dökümü, arıza, iş durması | Ş.Şefi, formen | Genelde belge yok | "Sonradan onay" istisnası, geriye dönük kayıt | "Acil durumda onay beklemeden alınan malzeme oluyor mu? Sonra nasıl kayda geçiyor?" | [SEKTÖR-GENEL] |
| **SATIN ALMA / SİPARİŞ** |||||||| 
| S05 | Teklif toplama ve tedarikçi seçimi | Talep onayı | SA, sahip | Teklif mektubu, WhatsApp fiyat | Teklif karşılaştırma (kapsam dışı olabilir); tedarikçi kartı | "Kaç tedarikçiden fiyat alınıyor, bu kayıt tutuluyor mu?" | [SEKTÖR-GENEL] |
| S06 | Sipariş verme (yazılı/telefon) | Tedarikçi seçimi | SA, sahip | Sipariş formu, e-posta, telefon | Sipariş kaydı; sipariş–irsaliye–fatura eşleştirme olanağı | "Sipariş yazılı mı veriliyor? Son siparişi gösterebilir misiniz?" | [SEKTÖR-GENEL] |
| S07 | Çerçeve anlaşma / cari hesaptan sürekli alım (hırdavatçı, betoncu) | Dönemsel anlaşma | Sahip, SA, Muh. | Sözleşme, cari ekstre | Sipariş adımı olmadan doğrudan giriş; fiyat listesi alanı | "Siparişsiz, 'git al, hesaba yazsınlar' şeklinde alım yapılan tedarikçi var mı?" | [SEKTÖR-GENEL] |
| S08 | Şantiye personelinin nakit/kartla küçük alımı | Küçük acil ihtiyaç | Formen, şoför | Fiş, fatura, avans formu | Masraf/avans girişi; stoğa girmeyen sarf | "Sahada cepten/avanstan yapılan küçük alımlar nasıl kayda giriyor?" | [SEKTÖR-GENEL] |
| S09 | Bir sipariş birden fazla şantiye için (toplu alım) | Fiyat avantajı | SA | Tek sipariş, tek irsaliye | Sipariş/irsaliye satırının şantiyelere bölünmesi (veri modeli kararı) | "Tek siparişle birden fazla şantiyeye malzeme alınıyor mu? Maliyet nasıl bölünüyor?" | [SEKTÖR-GENEL] |
| **TESLİM** |||||||| 
| S10 | Tedarikçiden merkez depoya teslim | Sipariş | Tedarikçi şoförü, depo sorumlusu | Sevk irsaliyesi (kâğıt/e-irsaliye) | Mal kabul ekranı, irsaliye kaydı | "Merkez depoya gelen malzeme kim tarafından, hangi belgeyle teslim alınıyor?" | [SEKTÖR-GENEL] |
| S11 | Tedarikçiden doğrudan şantiyeye teslim (depoya hiç girmeden) | Dökme/hacimli malzeme, zaman | Ş.Şefi, formen, bekçi | İrsaliye, kantar fişi | "Lokasyon = şantiye" girişi; mobil kayıt ihtiyacı; MD'yi baypas eden akış | "Malzemenin ne kadarı depoya uğramadan doğrudan şantiyeye gidiyor? İrsaliyesi kimde kalıyor?" | [SEKTÖR-GENEL] |
| S12 | Firmanın kendi aracıyla tedarikçiden alma | Küçük alım, nakliye tasarrufu | Firma şoförü | İrsaliye şoförün elinde | Araç üstü stok/yoldaki malzeme durumu; belge el değiştirmesi | "Kendi aracınızla malzeme aldığınız oluyor mu? İrsaliye depoya ne zaman ulaşıyor?" | [SEKTÖR-GENEL] |
| S13 | Kısmi teslimat (sipariş birkaç partide) | Tedarikçi stoku, araç kapasitesi | Tedarikçi, depo | Her parti için ayrı irsaliye | Açık sipariş bakiyesi, sipariş satırına çoklu irsaliye | "Bir sipariş birkaç seferde geliyor mu? Kalanı kim takip ediyor?" | [SEKTÖR-GENEL] |
| S14 | Siparişten farklı malzeme/miktar gelmesi | Tedarikçi hatası | Depo, SA | İrsaliye üzerinde düzeltme, not | Sipariş–irsaliye fark kaydı, ret/eksik işareti | "Siparişten farklı gelen malzemede ne yapılıyor? Örnek var mı?" | [SEKTÖR-GENEL] |
| **MAL KABUL VE KONTROL** |||||||| 
| S15 | Miktar kontrolü (sayma, tartma, ölçme) | Teslim anı | Depo, formen | İrsaliye, kantar fişi | Kabul edilen miktar ≠ irsaliye miktarı alanı | "Teslim alırken miktar nasıl kontrol ediliyor? Tartılıyor/sayılıyor mu?" | [SEKTÖR-GENEL] |
| S16 | Kalite kontrolü ve ret (hasarlı, yanlış sınıf demir, ıslak çimento) | Teslim anı / sonradan fark | Ş.Şefi, teknik ofis | Tutanak, test raporu, sertifika | Ret/karantina durumu, sertifika eki | "Malzeme beğenilmezse ne oluyor, tutanak tutuluyor mu? Demir/beton sertifikaları nerede saklanıyor?" | [SEKTÖR-GENEL] |
| S17 | Kabul eden kişinin irsaliyeyi imzalaması / kaşelemesi | Teslim anı | Depo, bekçi, formen | İmzalı irsaliye nüshası | Teslim alan kullanıcı alanı, fotoğraf eki | "İrsaliyeyi kim imzalıyor? İmzalı nüsha nereye gidiyor?" | [SEKTÖR-GENEL] |
| **KAYIT** |||||||| 
| S18 | Girişin deftere/Excel'e işlenmesi | Mal kabul sonrası | Depo, büro personeli | Defter, Excel | Veri giriş yükü; Excel import ihtiyacı; mevcut alan yapısı | "Gelen malzeme nereye, ne zaman, kim tarafından yazılıyor? Dosyayı görebilir miyiz?" | [SEKTÖR-GENEL] |
| S19 | İrsaliyenin muhasebeye iletilmesi (fatura eşleştirme) | Dönem sonu / fatura geldiğinde | Depo, Muh., mali müşavir | İrsaliye + fatura | Muhasebe ile mutabakat; irsaliye–fatura eşleştirme | "İrsaliyeler muhasebeye nasıl ve ne sıklıkla gidiyor? Faturayla kim eşleştiriyor?" | [SEKTÖR-GENEL] |
| S20 | Kaydın gecikmeli yapılması (biriktirip haftalık giriş) | İş yoğunluğu | Depo, büro | Biriken irsaliyeler | Geriye tarihli kayıt yetkisi; anlık stok güvenilirliği | "Kayıtlar aynı gün mü yapılıyor yoksa biriktirilip mi giriliyor?" | [SEKTÖR-GENEL] |
| **DEPOLAMA** |||||||| 
| S21 | Kapalı depo + açık alan stoğu | Malzeme tipine göre | Depo | Yok | Lokasyon / alt lokasyon (raf/bölge) ihtiyacı | "Malzeme nerelerde duruyor: kapalı depo, açık alan, konteyner? Raf/bölge ayrımı var mı?" | [SEKTÖR-GENEL] |
| S22 | Şantiye konteynerinde geçici depolama | Şantiye açılışı | Ş.Şefi, bekçi | Yok | Şantiye = ayrı stok lokasyonu mu kararı | "Her şantiyede ayrı bir malzeme deposu/konteyner var mı, kim sorumlu?" | [SEKTÖR-GENEL] |
| S23 | Son kullanma tarihli/hassas malzeme (yapıştırıcı, kimyasal, çimento) | Depolama süresi | Depo | Ürün etiketi | Parti/SKT alanı (gerekirse) | "Bozulan, süresi geçen malzeme yaşanıyor mu?" | [SEKTÖR-GENEL] |
| **TRANSFER** |||||||| 
| S24 | Merkez depodan şantiyeye sevk | Şantiye talebi | Depo, şoför, Ş.Şefi | Sevk irsaliyesi, çıkış fişi, defter | Transfer hareketi; tek adım mı (çıkış=giriş) iki adım mı (gönderildi/teslim alındı) | "Depodan şantiyeye malzeme hangi belgeyle çıkıyor? Şantiye teslim aldığını nasıl bildiriyor?" | [SEKTÖR-GENEL] |
| S25 | Şantiyeden şantiyeye transfer | Bir şantiyede fazla, diğerinde eksik | Ş.Şefleri, şoför | Çoğu zaman belge yok | Lokasyonlar arası transfer + proje maliyet aktarımı | "Bir şantiyeden diğerine malzeme götürülüyor mu? Bu nereye yazılıyor?" | [SEKTÖR-GENEL] |
| S26 | Yolda kalan/eksik ulaşan transfer | Kayıp, yanlış yere teslim | Şoför, alıcı | Yok | "Yolda" durumu, gönderilen–alınan fark kaydı | "Gönderilen ile şantiyeye ulaşan miktar hiç tutmadı mı? Ne yapıldı?" | [SEKTÖR-GENEL] |
| **KULLANIM / SARF** |||||||| 
| S27 | Malzemenin işe sarf edilmesi (imalata girmesi) | Günlük imalat | Formen, usta, taşeron | Çoğunlukla belge yok | Sarf noktası tanımı: depodan çıkışta mı, imalatta mı düşülüyor | "Malzeme ne zaman 'harcandı' sayılıyor: depodan çıkınca mı, imalatta mı?" | [SEKTÖR-GENEL] |
| S28 | Depodan şahsa/ekibe çıkış (teslim fişi) | Ekip ihtiyacı | Depo, usta/formen | Çıkış fişi, imza defteri | Teslim alan kişi/ekip alanı, imza/onay | "Depodan malzeme alan kişi bir yere imza atıyor mu? Defteri görebilir miyiz?" | [SEKTÖR-GENEL] |
| S29 | Metraj/teorik sarf ile gerçek sarf karşılaştırması | Hakediş, maliyet kontrolü | Teknik ofis | Metraj cetveli, keşif | Planlanan vs gerçekleşen raporu (ileri faz) | "Kullanılan malzeme projedeki metrajla karşılaştırılıyor mu?" | [SEKTÖR-GENEL] |
| **İADE** |||||||| 
| S30 | Şantiyeden depoya artan malzeme iadesi | İş bitimi, fazla malzeme | Ş.Şefi, şoför, depo | Genelde belge yok | İade hareketi, proje maliyetinden düşme, kullanılmış/yeni ayrımı | "Şantiyede artan malzeme depoya geri geliyor mu? Bu kayda geçiyor mu?" | [SEKTÖR-GENEL] |
| S31 | Depodan tedarikçiye iade (hatalı/fazla) | Kalite sorunu, fazla sipariş | Depo, SA, Muh. | İade irsaliyesi, iade faturası | Tedarikçiye iade hareketi, muhasebeyle bağ | "Tedarikçiye iade yapıldığında hangi belge kesiliyor, kim kesiyor?" | [SEKTÖR-GENEL] |
| S32 | Şantiyeden doğrudan tedarikçiye iade | Şantiyeye gelen hatalı malzeme | Ş.Şefi, tedarikçi | İrsaliye üzerine not, iade irsaliyesi | Şantiye lokasyonundan tedarikçiye çıkış | "Şantiyeye gelen hatalı malzeme oradan doğrudan tedarikçiye mi dönüyor?" | [SEKTÖR-GENEL] |
| S33 | Proje bitiminde kalan malzemenin toplanması | Şantiye kapanışı | Ş.Şefi, depo | Liste/yok | Şantiye kapanış sayımı, kalan stok devri | "Bir şantiye bittiğinde kalan malzemeye ne oluyor, sayılıyor mu?" | [SEKTÖR-GENEL] |
| **FİRE / HURDA / KAYIP** |||||||| 
| S34 | Normal fire (demir kesim artığı, kırık tuğla, çimento dökülmesi) | İmalat | Formen | Yok | Fire hareketi, fire oranı (malzeme bazlı) | "Fire nasıl hesaplanıyor? Bir oran kabul ediliyor mu?" | [SEKTÖR-GENEL] |
| S35 | Hurda satışı (demir artığı, kablo, ambalaj) | Hurda birikmesi | Sahip, Ş.Şefi | Hurda satış fişi/fatura | Hurda çıkışı + gelir kaydı (satış modülü ile kesişir) | "Demir hurdası vb. satılıyor mu? Kim satıyor, kayıt var mı?" | [SEKTÖR-GENEL] |
| S36 | Kayıp/çalıntı | Sayım farkı, fark edilen eksiklik | Depo, bekçi, Ş.Şefi | Tutanak, karakol kaydı | Kayıp hareketi, tutanak eki, onay gerektirir | "Son bir yılda kayıp/çalıntı yaşandı mı? Nasıl fark edildi, ne kaydedildi?" | [SEKTÖR-GENEL] |
| S37 | Hasar (hava koşulu, yanlış depolama) | Yağmur, don, nakliye | Depo, Ş.Şefi | Yok / fotoğraf | Hasar/değer düşüklüğü hareketi | "Hava ya da depolama yüzünden bozulan malzeme oluyor mu?" | [SEKTÖR-GENEL] |
| **STOKTAN DÜŞME / SAYIM** |||||||| 
| S38 | Sayım ve fark düzeltmesi | Dönem sonu, yıl sonu, şüphe | Depo, Muh., sahip | Sayım listesi | Sayım modülü, fark onayı, düzeltme hareketi | "En son ne zaman sayım yapıldı? Kayıt ile sayım tuttu mu? Listeyi görebilir miyiz?" | [SEKTÖR-GENEL] |
| S39 | Stoktan düşme kararı (kim, hangi gerekçeyle) | Fire/kayıp/sayım farkı | Sahip, Muh. | Tutanak | Düşme nedeni kodu, onay yetkisi, denetim izi | "Kayıttan malzeme düşmeye kimin yetkisi var?" | [SEKTÖR-GENEL] |
| S40 | Açılış stoğu (sisteme geçişte) | Yazılıma geçiş | Depo, tüm şantiyeler | Sayım listesi | Başlangıç sayımı, veri aktarımı, paralel dönem | "Yazılıma geçerken tüm lokasyonlarda sayım yapmaya hazır mısınız? Ne kadar sürer?" | [SEKTÖR-GENEL] |

---

## 2. Malzeme tipine göre akış farkları

| ID | Malzeme tipi | Akış farkı | Yazılım etkisi | Doğrulama sorusu | Etiket |
|---|---|---|---|---|---|
| M01 | Dökme/tonajlı (kum, agrega, mıcır, dolgu) | Doğrudan şantiyeye, kantar fişiyle; "sayım" yerine tahmin/yığın ölçümü; birim ton ↔ m³ ↔ kamyon | Kantar fişi alanı/eki, birim dönüşümü, tahmini stok kabulü | "Kum/agrega ton mu, m³ mü, kamyon sayısı mı ile alınıyor? Kantar fişi geliyor mu?" | [SEKTÖR-GENEL] |
| M02 | Çimento (torba/dökme silo) | Torba = adet, dökme = ton; nem/bozulma riski | Birim dönüşümü (torba–kg–ton), SKT/parti opsiyonel | "Çimento torbalı mı dökme mi geliyor? Silo var mı?" | [SEKTÖR-GENEL] |
| M03 | İnşaat demiri | Ton ile alınır, boy/çap ile kullanılır; kesim fire; sertifika; doğrudan şantiyeye | Ton ↔ boy ↔ çap dönüşümü, sertifika eki, fire takibi | "Demir hangi birimle alınıyor, hangi birimle takip ediliyor? Teorik ağırlık mı kantar mı esas?" | [SEKTÖR-GENEL] |
| M04 | Hazır beton | Depoya hiç girmez; döküm anında m³ olarak tüketilir; mikser irsaliyesi; pompa ayrı hizmet | "Giriş = sarf" tek adımlı hareket; proje/blok/kat bazlı maliyet; hizmet kalemi ayrımı | "Hazır beton bir yerde kayda giriyor mu, yoksa yalnızca fatura mı? Mikser irsaliyeleri nerede?" | [SEKTÖR-GENEL] |
| M05 | Adetli/sarf (hırdavat, vida, disk, eldiven) | Çok kalem, düşük tutar; sık ve küçük çıkışlar; çoğu zaman tek tek kaydedilmez | Kalem kartı çokluğu, hızlı çıkış (barkod/toplu), "şantiyeye toplu gönder = sarf" kuralı | "Hırdavat gibi küçük malzemeler tek tek takip ediliyor mu, toplu mu?" | [SEKTÖR-GENEL] |
| M06 | Elektrik / tesisat malzemesi | Varyant çok (çap, kesit, marka); kablo metre/makara; çoğu zaman taşeron temin eder | Varyantlı malzeme kartı, metre/makara dönüşümü, taşeron temin ayrımı | "Elektrik/tesisat malzemesini siz mi alıyorsunuz, taşeron mu?" | [SEKTÖR-GENEL] |
| M07 | Demirbaş ve el aletleri (matkap, kırıcı, lazer, jeneratör) | Tüketilmez; kişiye/şantiyeye zimmetlenir; arıza, tamir, kayıp | Zimmet modülü, seri no, durum (sağlam/arızalı/tamirde), zimmet iadesi | "El aletleri kime zimmetleniyor? Kaybolursa ne oluyor? Zimmet formu var mı?" | [SEKTÖR-GENEL] |
| M08 | Kalıp, iskele, dikme (öz mal) | Tekrar kullanılır; şantiyeler arası döner; aşınma/fire; parça (adet/m²) takibi | Dönüşlü stok (lokasyonda bulunan), parça bazlı sayım, hurdaya ayırma | "Kalıp/iskele kendinizin mi? Hangi şantiyede ne kadar olduğu biliniyor mu?" | [SEKTÖR-GENEL] |
| M09 | Kalıp, iskele (kiralık) | Kira süresi ve iadede eksik parça bedeli; firmanın stoku değil ama sorumluluğunda | Emanet/kiralık stok tipi, kira başlangıç–bitiş, iade kontrol listesi | "Kiralık iskele/kalıp kullanılıyor mu? İadede eksik parça bedeli ödendi mi hiç?" | [SEKTÖR-GENEL] |
| M10 | Yakıt (motorin) | Tankerden şantiye tankına veya istasyondan; makine/araç bazında dağıtım | Litre takibi, araç/makine bazlı tüketim, sayaç/saat okuma alanı | "Yakıt nasıl alınıyor (istasyon, tanker, şantiye tankı)? Makine bazında takip ediliyor mu?" | [SEKTÖR-GENEL] |
| M11 | İş makinesi / araç sarfları (yağ, filtre, lastik, yedek parça) | Bakım bazlı tüketim; makineye maliyet yazılır | Maliyet hedefi = makine/araç (proje dışı maliyet merkezi) | "Makine yağı/yedek parça depoda tutuluyor mu? Hangi makineye harcandığı yazılıyor mu?" | [SEKTÖR-GENEL] |
| M12 | Taşerona verilen malzeme (firma alır, taşeron uygular) | Malzeme firmadan, işçilik taşerondan; fazla kullanım/fire hakedişten kesilebilir | Taşeron = lokasyon veya "cari" tipi; taşeron bazlı çıkış raporu; hakediş kesinti girdisi | "Taşeronlara malzeme veriyor musunuz? Fazla kullandığında hakedişinden kesiliyor mu, nasıl hesaplanıyor?" | [SEKTÖR-GENEL] |
| M13 | Taşeronun kendi malzemesi | Firma stoğunda değil ama şantiyede duruyor; karışma riski | Stok dışı tutma kararı veya "üçüncü kişi malzemesi" işareti | "Şantiyede taşeronun kendi malzemesi de duruyor mu? Ayrılıyor mu?" | [SEKTÖR-GENEL] |
| M14 | Müşteriye/üçüncü kişiye satış ve sevkiyat (Bölüm 1.2 hipotezi) | Stoktan müşteriye çıkış; satış irsaliyesi/e-irsaliye; fiyat, cari, tahsilat | Müşteri kartı, satış çıkışı, sevk irsaliyesi, fiyat listesi, muhtemelen e-irsaliye düzenleme → kapsam ve fiyatı ciddi büyütür | "Aldığınız malzemenin bir kısmını başkalarına satıyor/sevk ediyor musunuz? Ciroda payı ne?" | [SEKTÖR-GENEL] |
| M15 | Kendi ürettiği malzeme (ör. ocak, beton santrali, briket — olası) | Üretim girişi; hammadde → mamul | Üretim/reçete modülü (genelde kapsam dışı) | "Kendiniz ürettiğiniz bir malzeme var mı (beton, agrega, briket vb.)?" | [SEKTÖR-GENEL] |

---

## 3. Şantiye gerçekleri

| ID | Durum | Yazılım etkisi | Sorulacak soru | Etiket |
|---|---|---|---|---|
| G01 | Şantiyede internet zayıf/yok | Offline mobil kayıt + senkron (maliyet artırır) veya kaydı sonradan büroda girme | "Şantiyelerde telefon interneti çekiyor mu? Wi-Fi var mı?" (sahada sinyal gözlemi) | [SEKTÖR-GENEL] |
| G02 | Kullanıcıların teknoloji yatkınlığı düşük | Çok sade mobil ekran, az alan, fotoğraf ağırlıklı giriş; eğitim yükü | "Malzemeyi kaydedecek kişiler akıllı telefon/WhatsApp kullanıyor mu?" | [SEKTÖR-GENEL] |
| G03 | İrsaliyesiz veya eksik belgeli teslimat | "Belgesiz giriş" durumu, sonradan belge eşleme, fotoğraf eki | "İrsaliyesiz gelen malzeme oluyor mu? Ne yapılıyor?" | [SEKTÖR-GENEL] |
| G04 | İrsaliyenin kaybolması/şoförde kalması | Fotoğrafla anlık belge kaydı | "Kaybolan irsaliye yüzünden fatura eşleştirmede sorun yaşandı mı?" | [SEKTÖR-GENEL] |
| G05 | Gece/hafta sonu teslimat (beton, büyük sevkiyat) | Yetkili olmayan kişinin kabulü; sonradan onay akışı | "Mesai dışında malzeme geliyor mu? Kim teslim alıyor?" | [SEKTÖR-GENEL] |
| G06 | Bekçinin/güvenliğin mal kabulü | Basit "teslim alındı + foto" rolü, ertesi gün yetkili kontrolü | "Bekçi malzeme teslim alıyor mu? Neyi kontrol ediyor?" | [SEKTÖR-GENEL] |
| G07 | Bir kişinin birden çok rol üstlenmesi (alan, kaydeden, onaylayan aynı) | Görevler ayrılığı kurulamayabilir; yetki tasarımı sadeleşir ama kontrol zayıflar | "Malzemeyi teslim alan ile kaydeden aynı kişi mi?" | [SEKTÖR-GENEL] |
| G08 | Şantiye şefinin yoğunluğu, kayda zaman ayırmaması | Kayıt süresi < 30 sn hedefi; toplu/sesli/foto giriş | "Şantiye şefi günde kaç dakikayı kayda ayırabilir?" | [SEKTÖR-GENEL] |
| G09 | WhatsApp'ın resmi olmayan kayıt kanalı olması | Mevcut alışkanlığın yerine geçecek akış; geçmiş verinin dağınıklığı | "Malzeme konuşmaları WhatsApp gruplarında mı dönüyor?" | [SEKTÖR-GENEL] |
| G10 | Sezonluk çalışma (kışın yavaşlama) | Devreye alma zamanlaması, kullanıcı sayısı dalgalanması | "Kışın şantiye sayısı/iş hacmi değişiyor mu?" | [SEKTÖR-GENEL] |
| G11 | Malzeme etiketsiz, aynı malzemeye farklı isimler | Malzeme kartı standardizasyonu, eş-ad (alias) | "Aynı malzemeye farklı kişiler farklı isim veriyor mu?" (Excel'de gözlem) | [SEKTÖR-GENEL] |
| G12 | Açık alanda korumasız stok (çalınmaya açık) | Sık sayım, kayıp hareketi | "Açık alanda gece duran malzeme var mı? Güvenlik nasıl?" | [SEKTÖR-GENEL] |
| G13 | Personel/taşeron sirkülasyonu yüksek | Kullanıcı aç/kapa kolaylığı, zimmet devri | "Şantiye personeli ne sıklıkla değişiyor?" | [SEKTÖR-GENEL] |
| G14 | Kâğıt belgenin sahada hasar görmesi (çamur, yağmur) | Teslimde fotoğraf zorunluluğu | "İrsaliyeler sahada nerede saklanıyor?" (gözlem) | [SEKTÖR-GENEL] |

---

## 4. Proje/şantiye bazında maliyet izleme

| ID | Konu | Olası durum | Yazılım etkisi | Sorulacak soru | Etiket |
|---|---|---|---|---|---|
| P01 | Maliyetin hangi projeye yazıldığı | Alım anında / çıkışta / ay sonunda paylaştırma | Her harekette proje (maliyet merkezi) alanı zorunlu mu | "Bir malzemenin hangi şantiyeye mal olduğunu nasıl biliyorsunuz?" | [SEKTÖR-GENEL] |
| P02 | Proje içi alt kırılım (blok, kat, iş kalemi) | Bazı firmalar blok/iş kalemi bazlı izler | Hiyerarşik maliyet merkezi (kapsamı büyütür) | "Maliyet yalnız şantiye bazında mı, blok/kat/iş kalemi bazında da mı lazım?" | [SEKTÖR-GENEL] |
| P03 | Merkez depo stoğu proje dışı (genel stok) | Depodaki malzeme henüz kimseye maliyet değil | Transferde maliyet aktarımı; değerleme yöntemi (ortalama/FIFO) | "Depodaki malzeme şantiyeye gidince mi maliyet oluyor?" | [SEKTÖR-GENEL] |
| P04 | Şantiyeler arası transferde maliyet aktarımı | Genelde yapılmaz, ilk şantiyede kalır | Transfer = maliyet virmanı kuralı | "A şantiyesinden B'ye giden malzemenin maliyeti B'ye aktarılıyor mu?" | [SEKTÖR-GENEL] |
| P05 | Genel giderler (ofis, makine parkı, araç) | Projeye dağıtılmayan maliyetler | Proje dışı maliyet merkezleri | "Projeye yazılmayan malzeme/yakıt nereye yazılıyor?" | [SEKTÖR-GENEL] |
| P06 | Yönetici raporu beklentisi | Şantiye bazlı malzeme harcaması, bütçe vs gerçekleşen | Rapor seti, fiyat (değer) bilgisi tutulup tutulmayacağı | "Şantiye bazında malzeme harcamasını şu an nasıl görüyorsunuz? Ne görmek istersiniz?" | [SEKTÖR-GENEL] |

---

## 5. Sık problem kalıpları

| ID | Problem | Belirti | Sahada nasıl tespit edilir | Yazılım karşılığı | Etiket |
|---|---|---|---|---|---|
| K01 | Kayıt dışı transfer | Şantiye stokları tutmuyor, "o orada mıydı?" | Bir malzemenin 2 şantiyedeki kaydını sor; transfer belgesi iste | İki adımlı transfer (gönder/teslim al), bekleyen transfer listesi | [SEKTÖR-GENEL] |
| K02 | Mükerrer kayıt (aynı irsaliye iki kez) | Stok şişkin, fatura eşleşmiyor | Excel'de aynı irsaliye no'yu ara | İrsaliye no + tedarikçi tekillik kontrolü | [SEKTÖR-GENEL] |
| K03 | Mükerrer malzeme kartı (farklı isim, aynı ürün) | "Ø12 demir", "12'lik demir", "nervürlü 12" | Malzeme listesini sırala, benzer isimlere bak | Malzeme kartı standardı, eş-ad eşleme, kart açma yetkisi | [SEKTÖR-GENEL] |
| K04 | Birim karmaşası | Ton alınmış, adet/boy çıkılmış; stok negatif ya da absürt | Bir demir veya çimento kaleminin giriş–çıkış birimlerini karşılaştır | Malzeme bazlı birim dönüşüm tablosu, ana stok birimi | [SEKTÖR-GENEL] |
| K05 | Kayıtsız çıkış | Sayımda eksik, kimse almamış | Depo çıkış defterinde imzasız/boş günleri say | Çıkışta teslim alan kişi zorunlu, mobil hızlı çıkış | [SEKTÖR-GENEL] |
| K06 | Mükerrer/gereksiz alım | Depoda varken yeniden sipariş | Son alımlardan biri için "o gün depoda var mıydı?" | Talep anında lokasyon stoğu görünürlüğü | [SEKTÖR-GENEL] |
| K07 | Fiziksel ≠ kayıtlı stok (sayım farkı) | Yıl sonu sürprizleri | 3–5 kalemi yerinde say, kayıtla karşılaştır | Sayım modülü, fark raporu, düzeltme onayı | [SEKTÖR-GENEL] |
| K08 | Kayıp alet/demirbaş | "Kimde olduğu bilinmiyor" | Zimmet listesi iste, rastgele 2 aleti sor | Zimmet + seri no + periyodik zimmet teyidi | [SEKTÖR-GENEL] |
| K09 | Kiralık ekipman iade cezası | Kira bitiminde eksik parça faturası | Son kira iade tutanağı/faturası | Kiralık stok, parça bazlı çıkış–dönüş | [SEKTÖR-GENEL] |
| K10 | İrsaliye–fatura uyuşmazlığı | Miktar/fiyat farkı, eksik teslim faturalanmış | Bir faturayı ilgili irsaliyeyle karşılaştır | Kabul miktarı kaydı, irsaliye–fatura eşleştirme raporu | [SEKTÖR-GENEL] |
| K11 | Gecikmeli kayıt → güvenilmeyen stok | Kimse sisteme değil, telefona güveniyor | "Şu an X'ten kaç tane var?" sorusunun cevabının nereden geldiğini gözle | Anlık mobil kayıt, kayıt gecikmesi raporu | [SEKTÖR-GENEL] |
| K12 | Taşeronun fazla malzeme kullanımı fark edilmiyor | Hakedişte kesinti yapılamıyor | Bir taşerona verilen malzeme listesi + metrajı iste | Taşeron bazlı çıkış raporu, teorik sarf karşılaştırması | [SEKTÖR-GENEL] |
| K13 | Yakıt suiistimali | Makine başı tüketim orantısız | Yakıt defteri + makine saat/km kaydı iste | Araç/makine bazlı yakıt hareketi ve oran raporu | [SEKTÖR-GENEL] |
| K14 | Kişiye bağımlı bilgi (tek kişi biliyor) | O kişi yokken kimse stok bilmiyor | "X izinliyken ne oluyor?" | Merkezi kayıt, rol bazlı erişim | [SEKTÖR-GENEL] |

---

## 6. "Tedarik/satış ağırlıklı firma" hipotezini en erken ayırt eden sorular (A2'ye girdi)

Ziyaretin ilk 10–15 dakikasında, firma sahibine sorulmalı. Cevap, kapsamı (satış/sevkiyat, müşteri cari, e-irsaliye düzenleme) ve fiyatı doğrudan değiştirir.

| # | Soru | Neden | Cevaba göre dal | Kanıt | Etiket |
|---|---|---|---|---|---|
| H1 | "Aldığınız malzemenin ne kadarını kendi şantiyelerinizde kullanıyorsunuz, ne kadarını başka firmalara/kişilere satıyor veya sevk ediyorsunuz? Kabaca yüzde?" | Sistemin iç tüketim mi yoksa ticaret (satış) mi sistemi olacağını belirler | Satış payı ≈ 0 → satış modülü kapsam dışı. Anlamlı pay → müşteri kartı, satış çıkışı, fiyat listesi, cari, sevkiyat soruları açılır (Profil C) | — | [SEKTÖR-GENEL] |
| H2 | "Müşteriye malzeme gönderirken irsaliyeyi siz mi kesiyorsunuz? Son kestiğiniz bir sevk irsaliyesini/e-irsaliyeyi gösterebilir misiniz?" | Beyanı belgeyle doğrular; e-irsaliye düzenleme entegrasyonu ihtiyacını gösterir | Firma irsaliye kesiyorsa → satış/sevkiyat süreci gerçek; e-irsaliye mükellefiyeti ve muhasebe yazılımı sorusuna geç (A5) | Kesilen sevk irsaliyesi örneği | [SEKTÖR-GENEL] |
| H3 | "Satılan malzeme önce sizin deponuza giriyor mu, yoksa tedarikçiden doğrudan müşteriye mi gidiyor (aracılık)?" | Stoklu ticaret mi, stoksuz aracılık mı; depo yazılımının satışı ne kadar kapsayacağını belirler | Depoya giriyor → stok + satış çıkışı. Doğrudan müşteriye → stok dışı, sipariş/sevk/fatura takibi (farklı ürün tipi, kapsam tartışması) | İrsaliyede teslim adresi | [SEKTÖR-GENEL] |

---

## Ek: Kapsama özeti (Kapı 1 kontrolü için)

| Kontrol | Durum |
|---|---|
| Yaşam döngüsü adımlarının tamamı (talep → stoktan düşme) | S01–S40 |
| Malzeme tipleri (A1 görev kartı, 7 tip) | M01–M15 (dökme, beton, adetli, demirbaş, kalıp/iskele öz mal + kiralık, yakıt, makine sarfı, taşeron, satış + ek olarak üretim) |
| Şantiye gerçekleri | G01–G14 |
| Proje maliyet izleme | P01–P06 |
| Problem kalıpları | K01–K14 |
| Satış hipotezi ayırt edici sorular | H1–H3 |
| Firma hakkında kesin ifade | Yok. Tüm satırlar [SEKTÖR-GENEL] |
