# A4 — Hipotez Kavramsal Veri Modeli

**Hazırlayan:** A4 (Yazılım Gereksinim & Veri Mimarisi) · **Tarih:** 2026-11-30 · **Saha ziyareti:** 2 Aralık 2026
**Girdi:** A1_Senaryo_Haritasi (S/M/G/P/K/H), A3_Stok_Kontrol_Haritasi (STK/H/Z), A5_Mevzuat_Entegrasyon_Haritasi (M-/L/E/X)

> **Okuma kuralı:** Bu bir **hipotez** modeldir. Sarıpekmez İnşaat hakkında doğrulanmış hiçbir bilgi içermez; tüm varlıklar `[VARSAYIM]`tır. Alan tipi, SQL şeması, teknoloji seçimi bilinçli olarak yoktur. Varlığın varlığı/şekli sahada sorulacak soruyla netleşir; şekli değiştiren kararlar `A4_Kritik_Veri_Alanlari.md` (KVA) dosyasındadır.
> **Kardinalite gösterimi:** 1-N = bir-çok · N-N = çok-çok (ara varlık gerekir) · (K) = koşullu varlık, saha cevabına göre modele girer/çıkar.

---

## 1. Varlık Tablosu

| ID | Varlık | Açıklama | Temel ilişkiler | Var olup olmadığını / şeklini netleştirecek saha sorusu | Kaynak | KVA | Etiket |
|---|---|---|---|---|---|---|---|
| V01 | **Malzeme** (kart) | Stoklanan/izlenen her kalemin tekil tanımı; tip (sarf/dökme/demirbaş/tekrar kullanılan/hizmet) bayrağı | Malzeme Grubu 1-N Malzeme · Malzeme N-N Birim (V04 üzerinden) · Malzeme 1-N Hareket Satırı · Malzeme N-N Lokasyon (Bakiye V16) | "Malzeme listeniz var mı, açıp gösterir misiniz? Yeni bir malzeme ilk geldiğinde nereye yazılıyor?" | STK-01, STK-03, M05, G11 | 06, 08, 09 | [VARSAYIM] |
| V02 | **Malzeme Grubu** | Sınıflandırma (kaba yapı, elektrik, sarf…); tek seviye mi hiyerarşi mi | Grup 1-N Grup (hiyerarşikse) · Grup 1-N Malzeme | "Malzemeleri kendi aranızda nasıl gruplarsınız? Demirbaş ile sarfı ayrı mı tutuyorsunuz?" | STK-03 | 08 | [VARSAYIM] |
| V03 | **Malzeme Eş-ad / Dış Kod** | Aynı malzemenin alternatif isimleri, muhasebe stok kodu, tedarikçi ürün kodu eşlemesi | Malzeme 1-N Eş-ad · Tedarikçi 1-N Dış Kod | "Muhasebedeki stok kodu ile depodaki isim aynı mı? Aynı malzeme farklı isimlerle yazılıyor mu?" | STK-02, STK-04, K03, M-09, E1 | 09, 13 | [VARSAYIM] |
| V04 | **Birim / Malzeme-Birim Dönüşüm** | Birim sözlüğü (ton, kg, boy, m², torba…) + malzeme bazlı dönüşüm katsayısı; ana stok birimi | Birim N-N Malzeme · Dönüşüm (K) Tedarikçiye bağlı olabilir | "Bu malzemeyi tedarikçi hangi birimle getiriyor, siz hangi birimle sayıyor, şantiyeye hangi birimle veriyorsunuz? Katsayı her tedarikçide aynı mı?" | STK-06, STK-07, STK-08, K04, M01–M03 | 06, 07 | [VARSAYIM] |
| V05 | **Lokasyon** | Stok tutulan her yer; tip: Merkez depo / Şantiye / Açık alan / Araç / Taşeron / Transit (sanal); opsiyonel alt seviye (bölge/raf) | Lokasyon 1-N Lokasyon (hiyerarşi, K) · Proje 1-N Lokasyon (şantiye) · Lokasyon 1-N Hareket (kaynak/hedef) · Kullanıcı N-N Lokasyon (sorumluluk/erişim) | "Malzeme fiziksel olarak hangi yerlerde duruyor, hepsini sayabilir miyiz? Her şantiyenin deposu var mı? Raf/bölge numarası var mı?" | STK-09, STK-10, STK-11, S21, S22, S12, Z15 | 02, 03, 10 | [VARSAYIM] |
| V06 | **Proje / Maliyet Merkezi** | Malzemenin maliyet yazıldığı birim: proje/şantiye; proje dışı merkezler (genel stok, makine parkı, ofis); alt kırılım (blok/kat/iş kalemi) koşullu | Proje 1-N Maliyet Merkezi (hiyerarşi, K) · Maliyet Merkezi 1-N Hareket Satırı · Proje 1-N Lokasyon | "Bir malzemenin hangi şantiyeye mal olduğunu nasıl biliyorsunuz? Blok/kat bazında da lazım mı? Muhasebede proje kodu var mı?" | P01–P05, STK-20, M-09 | 15 | [VARSAYIM] |
| V07 | **Tedarikçi** | Malzeme alınan cari; vergi no, muhasebe cari kodu | Tedarikçi 1-N Belge · Tedarikçi 1-N Sipariş (K) · Tedarikçi 1-N Dış Kod | "Düzenli çalıştığınız tedarikçiler kimler? Muhasebede cari kodları var mı?" | S05–S07, S10, M-07 | 13 | [VARSAYIM] |
| V08 | **Müşteri** (K) | Malzeme satılan/sevk edilen üçüncü kişi | Müşteri 1-N Satış/Sevk Belgesi · Müşteri 1-N Hareket (satış çıkışı) | "Aldığınız malzemenin bir kısmını başkalarına satıyor/sevk ediyor musunuz? Son kestiğiniz sevk irsaliyesini gösterir misiniz?" | H1–H3, M14, STK-30, H16 | 01 | [VARSAYIM] |
| V09 | **Taşeron** (K) | Malzeme teslim edilen alt yüklenici; isteğe bağlı kendi lokasyonu | Taşeron 1-1 Lokasyon (tip=taşeron, K) · Taşeron 1-N Hareket · Proje N-N Taşeron | "Taşeronlara malzeme veriyor musunuz? Verilen malzeme kimin stoğunda görünüyor, fazlası hakedişten kesiliyor mu?" | M12, M13, STK-11, H08, K12, Z13 | 03 | [VARSAYIM] |
| V10 | **Belge** | Harekete dayanak dış/iç belge: alış irsaliyesi, sevk irsaliyesi, fatura, çıkış/teslim fişi, kantar fişi, tutanak; tür + no + tarih + kâğıt/e-belge | Belge N-N Hareket Başlığı (bölünme varsa) · Belge 1-N Ek · Tedarikçi/Müşteri 1-N Belge · Belge 1-N Belge (irsaliye↔fatura eşleşme) | "Son gelen 2–3 irsaliyeyi gösterir misiniz? Kâğıt mı e-irsaliye mi? Bir irsaliye birden fazla şantiyeye bölünüyor mu?" | S10, S17, S19, M-01, M-05, M-06, M-14, K02, K10 | 05, 11, 12 | [VARSAYIM] |
| V11 | **Stok Hareketi — Başlık** | Tek bir işlemin üst kaydı: hareket türü, tarih (gerçekleşme ≠ kayıt), kaynak/hedef lokasyon, belge, durum (taslak/onay bekliyor/onaylı/iptal), kaydeden, teslim alan/eden | Başlık 1-N Satır · Hareket Türü 1-N Başlık · Kullanıcı 1-N Başlık · Başlık 1-N Ek · Başlık 1-1 Başlık (iptal/ters kayıt, iade → orijinal, transfer gönderim → kabul) | "Bir malzeme depoya girdikten sonra başına neler gelebiliyor? Her birinde kâğıt/kayıt oluşuyor mu? Yanlış kayıt nasıl düzeltiliyor?" | STK-12, STK-14, STK-26, STK-29, Z05, Z06, H01–H18 | 10, 17, 18, 23 | [VARSAYIM] |
| V12 | **Stok Hareketi — Satır** | Malzeme, miktar, girilen birim + stok birimi karşılığı, (K) birim fiyat, (K) lot, maliyet merkezi, (K) irsaliye miktarı ≠ kabul miktarı | Malzeme 1-N Satır · Maliyet Merkezi 1-N Satır · Lot 1-N Satır (K) · Satır N-1 Sipariş Satırı (K) | "Teslim alırken sayılan miktar irsaliyeden farklı çıkarsa nereye yazılıyor? Çıkışta hangi şantiyeye/işe yazıldığı belli mi?" | S14, S15, Z14, STK-19, P01 | 04, 05, 14, 15, 26 | [VARSAYIM] |
| V13 | **Hareket Türü** (sözlük) | Giriş, doğrudan şantiye girişi, sarf, transfer, iade (2 yön), fire, hurda, kayıp, sayım düzeltmesi, zimmet, emanet, satış (K), açılış, iptal; tür bazlı zorunlu alan ve onay kuralı | Tür 1-N Başlık · Tür 1-N Onay Kuralı | (STK-12 sorusu) + "Kırılan, kesimden artan, kaybolan ayrı ayrı mı yazılıyor?" | A3 Bölüm 3 (H01–H18), STK-15, S34–S37 | 16, 27 | [VARSAYIM] |
| V14 | **Stok Bakiyesi** | Malzeme × Lokasyon (× Lot) × (Sahiplik) anlık miktar (ve K: değer); hareketlerden türetilir | Malzeme 1-N Bakiye · Lokasyon 1-N Bakiye | "Şu an X malzemesinden kaç tane var sorusunun cevabı nereden geliyor?" (gözlem) · "Excel'de eksi bakiye gördüğünüz oluyor mu?" | STK-09, STK-28, K07, K11 | 17, 19, 21 | [VARSAYIM] |
| V15 | **Malzeme-Lokasyon Parametresi** (K) | Min/maks stok, sipariş noktası | Malzeme N-N Lokasyon | "Bir malzemenin bittiğini nasıl fark ediyorsunuz? 'En az şu kadar bulunsun' dediğiniz kalem var mı?" | STK-25 | — | [VARSAYIM] |
| V16 | **Lot / Parti** (K) | Parti no, SKT, sertifika/test raporu, demir etiket/bağ no (İDİS) | Malzeme 1-N Lot · Lot 1-N Satır · Lot 1-N Ek (sertifika) | "Farklı partiler karışırsa sorun olur mu (seramik tonu, boya)? Demir/beton sertifikaları nerede? İDİS etiketini kim okutuyor?" | STK-21, STK-23, STK-24, S16, S23, M-03 | 19 | [VARSAYIM] |
| V17 | **Sayım** (başlık + satır) | Sayım planı/kapsamı (lokasyon, grup), beklenen/sayılan/fark; onay sonrası düzeltme hareketi üretir; açılış sayımı da bu yapıyla | Lokasyon 1-N Sayım · Sayım 1-N Sayım Satırı · Sayım 1-1 Düzeltme Hareketi | "En son ne zaman sayım yaptınız, kim saydı? Fark çıkınca kim karar veriyor? Son sayım listesini görebilir miyiz?" | STK-17, STK-18, S38, S40, Z12 | 23, 28 | [VARSAYIM] |
| V18 | **Demirbaş** (tekil varlık) | Seri no'lu alet/makine; durum (sağlam/arızalı/tamirde/kayıp/hurda) | Malzeme 1-N Demirbaş (tip=demirbaş) · Demirbaş 1-N Zimmet | "El aletleri ve makinelerin listesi/seri no'ları kayıtlı mı? Arızalı/kayıp alet nasıl kapatılıyor?" | M07, STK-22, K08 | 20 | [VARSAYIM] |
| V19 | **Zimmet** | Demirbaşın (veya miktarlı aletin) kişiye/şantiyeye teslimi ve iadesi | Demirbaş 1-N Zimmet · Personel 1-N Zimmet · Lokasyon 1-N Zimmet | "El aletleri kime zimmetleniyor, imza alınıyor mu? Zimmet formunu görebilir miyiz?" | M07, STK-16, H13, H14 | 20 | [VARSAYIM] |
| V20 | **Kiralık Ekipman / Kira Sözleşmesi** (K) | Kiralık kalıp/iskele/makine: kiralayan, başlangıç–bitiş, parça listesi, iade kontrolü, eksik parça bedeli | Tedarikçi 1-N Kira Sözleşmesi · Sözleşme 1-N Kira Satırı (malzeme/parça) · Sözleşme 1-N Hareket (sahiplik=kiralık) | "Kiralık iskele/kalıp kullanılıyor mu? İadede eksik parça bedeli ödendi mi hiç?" | M08, M09, K09, STK-16, H15 | 21 | [VARSAYIM] |
| V21 | **Satın Alma Talebi** (K) | Şantiyeden gelen ihtiyaç; talep → onay → sipariş bağı | Proje 1-N Talep · Talep 1-N Talep Satırı · Talep Satırı N-1 Sipariş Satırı | "Şantiyede malzeme lazım olunca kime, nasıl haber veriliyor? Son talebi gösterebilir misiniz?" | S01–S04, K06 | 22 | [VARSAYIM] |
| V22 | **Sipariş** (K) | Tedarikçiye verilen sipariş; açık bakiye, kısmi teslim | Tedarikçi 1-N Sipariş · Sipariş 1-N Sipariş Satırı · Sipariş Satırı 1-N Hareket Satırı (kısmi teslim) · Sipariş N-N Belge (fatura) | "Sipariş yazılı mı veriliyor? Bir sipariş birkaç seferde geliyor mu, kalanı kim takip ediyor?" | S06, S07, S09, S13, M-07 | 05, 22 | [VARSAYIM] |
| V23 | **Personel / Teslim Eden-Alan Kişi** | Sistem kullanıcısı olmayabilen kişi (usta, formen, şoför, bekçi, taşeron çalışanı) — kim teslim aldı alanı için | Personel 0-1 Kullanıcı · Personel 1-N Hareket (teslim alan) · Personel 1-N Zimmet | "Malzeme verilirken teslim alan bir yere imza atıyor mu? Teslim alanların hepsi telefon kullanıyor mu?" | S28, STK-26, G02, G06, Z02, M-11 | 24, 30 | [VARSAYIM] |
| V24 | **Kullanıcı / Rol / Yetki** | Sisteme giriş yapan kişi; rol (depo, şantiye, satın alma, muhasebe, yönetici, bekçi-kabul); yetki = işlem × lokasyon/proje kapsamı | Kullanıcı N-N Rol · Rol N-N Yetki · Kullanıcı N-N Lokasyon/Proje (erişim kapsamı) | "Malzemeyi teslim alan, kaydeden, sayan, onaylayan kişiler kim — aynı kişi mi? Kaç kişi kayıt girecek?" | G07, G13, STK-27, Z03, K14 | 23, 24 | [VARSAYIM] |
| V25 | **Onay Akışı** (tanım + onay kaydı) | Hangi hareket türü, hangi eşikte, kimin onayına gider; onay/ret kaydı ve zamanı | Hareket Türü 1-N Onay Kuralı · Onay Kuralı N-1 Rol · Hareket Başlığı 1-N Onay Kaydı · Talep 1-N Onay Kaydı (K) | "Bir alımı / fireyi / sayım farkını kim onaylıyor? Tutara veya miktara göre değişiyor mu?" | S03, S04, STK-18, A3 §6 #14, Z11, Z12 | 23 | [VARSAYIM] |
| V26 | **Ek / Fotoğraf** | İrsaliye fotoğrafı, kantar fişi, tutanak, sertifika, hasar fotoğrafı; KVKK saklama/imha süresi bilgisi | Hareket Başlığı 1-N Ek · Belge 1-N Ek · Lot 1-N Ek · Demirbaş 1-N Ek · Sayım 1-N Ek | "İrsaliyeler sahada nerede saklanıyor? Fotoğraf çekmek sorun mu? İmza/konum kaydı istiyor musunuz?" | G03, G04, G14, S16, S17, STK-24, M-11 | 30 | [VARSAYIM] |
| V27 | **Denetim İzi** | Kim, ne zaman, hangi kaydı oluşturdu/değiştirdi/iptal etti, önceki–sonraki değer | Kullanıcı 1-N İz · (her varlık) 1-N İz | "Bir kaydı sonradan kim değiştirebiliyor? Silinen/karalanan kayıt örneği var mı?" | STK-27, STK-29, Z06, S39 | 18 | [VARSAYIM] |
| V28 | **Araç / İş Makinesi** (K) | Yakıt ve makine sarfının maliyet hedefi; sayaç/saat okuma; araç üstü stok lokasyonu ile bağlantı | Araç 0-1 Lokasyon (tip=araç) · Araç 1-N Hareket Satırı (maliyet hedefi) | "Yakıt nasıl alınıyor, makine bazında takip ediliyor mu? Makine yağı/yedek parça hangi makineye harcandığıyla yazılıyor mu?" | M10, M11, K13, S12, P05 | 29 | [VARSAYIM] |
| V29 | **Dönem / Kilit** (K) | Kapatılmış dönemde geriye dönük kayıt engeli (muhasebe mutabakatı sonrası) | Dönem 1-N Hareket Başlığı (tarih aralığına göre) | "Muhasebe ay sonunda stok/irsaliyeleri kapatıyor mu? Kapanmış aya sonradan kayıt girildiği oluyor mu?" | STK-29, S20 | 18 | [VARSAYIM] |
| V30 | **Entegrasyon Kaydı** (K) | Muhasebeye/entegratöre gönderilen/çekilen kayıt, durum (gönderildi/hata), dış belge kimliği (e-irsaliye UUID vb.) | Hareket Başlığı 1-N Entegrasyon Kaydı · Belge 1-1 Entegrasyon Kaydı | "Muhasebe programı ve sürümü ne? Gelen e-irsaliyeyi kim, nerede onaylıyor? Hangi entegratör?" | M-06, M-10, A5 §3 L2–L4/E1/E2 | 12, 13 | [VARSAYIM] |

**Not — Cari birleştirme:** Tedarikçi (V07), Müşteri (V08), Taşeron (V09) tek bir "Cari" varlığında rol bayrağıyla da modellenebilir. Satış (KVA-01) ve taşeron (KVA-03) cevapları gelmeden karar verilmez `[VARSAYIM]`.

---

## 2. Kavramsal ER Diyagramı (yalnız varlık + ilişki)

```mermaid
erDiagram
    MALZEME_GRUBU ||--o{ MALZEME : siniflar
    MALZEME ||--o{ MALZEME_BIRIM_DONUSUM : "birimleri"
    BIRIM ||--o{ MALZEME_BIRIM_DONUSUM : ""
    MALZEME ||--o{ ES_AD_DIS_KOD : "es-ad/dis kod"
    TEDARIKCI ||--o{ ES_AD_DIS_KOD : ""
    MALZEME ||--o{ STOK_BAKIYESI : ""
    LOKASYON ||--o{ STOK_BAKIYESI : ""
    LOKASYON ||--o{ LOKASYON : "alt seviye (K)"
    PROJE_MALIYET_MERKEZI ||--o{ LOKASYON : "santiye"
    PROJE_MALIYET_MERKEZI ||--o{ PROJE_MALIYET_MERKEZI : "alt kirilim (K)"
    HAREKET_TURU ||--o{ HAREKET_BASLIK : tipler
    HAREKET_BASLIK ||--|{ HAREKET_SATIR : icerir
    LOKASYON ||--o{ HAREKET_BASLIK : "kaynak/hedef"
    BELGE }o--o{ HAREKET_BASLIK : dayanak
    TEDARIKCI ||--o{ BELGE : duzenler
    MUSTERI ||--o{ BELGE : "sevk (K)"
    MALZEME ||--o{ HAREKET_SATIR : ""
    PROJE_MALIYET_MERKEZI ||--o{ HAREKET_SATIR : "maliyet yazilir"
    LOT ||--o{ HAREKET_SATIR : "(K)"
    MALZEME ||--o{ LOT : "(K)"
    TASERON ||--o| LOKASYON : "taseron lokasyonu (K)"
    ARAC_MAKINE ||--o{ HAREKET_SATIR : "maliyet hedefi (K)"
    HAREKET_BASLIK ||--o| HAREKET_BASLIK : "iptal/iade/transfer kabul"
    LOKASYON ||--o{ SAYIM : ""
    SAYIM ||--|{ SAYIM_SATIR : ""
    SAYIM ||--o| HAREKET_BASLIK : "duzeltme uretir"
    MALZEME ||--o{ DEMIRBAS : "tekil kopya"
    DEMIRBAS ||--o{ ZIMMET : ""
    PERSONEL ||--o{ ZIMMET : ""
    PERSONEL ||--o{ HAREKET_BASLIK : "teslim alan/eden"
    TEDARIKCI ||--o{ KIRA_SOZLESMESI : "(K)"
    KIRA_SOZLESMESI ||--o{ HAREKET_BASLIK : "(K)"
    PROJE_MALIYET_MERKEZI ||--o{ SATINALMA_TALEBI : "(K)"
    SATINALMA_TALEBI }o--o{ SIPARIS : "(K)"
    TEDARIKCI ||--o{ SIPARIS : "(K)"
    SIPARIS ||--o{ HAREKET_SATIR : "kismi teslim (K)"
    KULLANICI }o--o{ ROL : ""
    ROL }o--o{ YETKI : ""
    KULLANICI }o--o{ LOKASYON : "erisim kapsami"
    PERSONEL |o--o| KULLANICI : ""
    HAREKET_TURU ||--o{ ONAY_KURALI : ""
    HAREKET_BASLIK ||--o{ ONAY_KAYDI : ""
    KULLANICI ||--o{ ONAY_KAYDI : onaylar
    HAREKET_BASLIK ||--o{ EK_FOTOGRAF : ""
    BELGE ||--o{ EK_FOTOGRAF : ""
    KULLANICI ||--o{ DENETIM_IZI : ""
    HAREKET_BASLIK ||--o{ ENTEGRASYON_KAYDI : "(K)"
```

---

## 3. Modelin dayandığı temel kurallar (hipotez, sahada teyit)

| # | Kural | Gerekçe | Kaynak | Etiket |
|---|---|---|---|---|
| R1 | Bakiye doğrudan düzenlenmez; yalnız hareketlerden türetilir | Denetim izi, sayım farkının izlenebilmesi | STK-29, Z06 | [VARSAYIM] |
| R2 | Kayıt silinmez; düzeltme = iptal/ters kayıt | Muhasebe tutarlılığı | STK-29, H18 | [VARSAYIM] |
| R3 | Her harekette gerçekleşme tarihi ve kayıt tarihi ayrı tutulur | Gecikmeli kayıt gerçeği (S20) | STK-26, Z05 | [VARSAYIM] |
| R4 | Miktar her satırda hem girilen birimde hem ana stok biriminde saklanır | Birim karmaşası (K04) | STK-06 | [VARSAYIM] |
| R5 | Firmaya ait olmayan stok (emanet/kiralık/taşeron malı) öz mal bakiyesine karışmaz | Değer ve kayıp hesabı | STK-16, M13 | [VARSAYIM] |

---

## 4. Açık konular (A4)
- Satış/sevkiyat hipotezi (V08) doğrulanırsa Belge, Hareket Türü ve Müşteri varlıkları genişler; KVA-01 sahada ilk 15 dakikada netleşmeli.
- Değer takibi (KVA-14) kararı V12, V14 ve Proje maliyet modülünün şeklini belirler; muhasebe yapısı (KVA-13) öğrenilmeden kapanmaz.
- Cari birleştirme ve Lokasyon hiyerarşi derinliği saha sonrası kavramsal modelde kesinleşir (Çıktı 5, Adım 7).
