# 📦 SAP ABAP – Sipariş Oluşturma Sistemi

## 📋 Proje Özeti

Bu proje, **SAP ABAP** ortamında geliştirilmiş bir **Sipariş Oluşturma ve Takip Sistemi**dir. Kullanıcı, malzeme numarası ve miktar girerek sipariş oluşturur. Her siparişe **otomatik benzersiz numara** atanır (Number Range Object) ve sipariş bilgileri kullanıcı adı, tarih ve saat ile birlikte kaydedilir.

---

## 🎯 Projenin Amacı

Sipariş sürecinin basit ve izlenebilir şekilde yönetilmesi:

> *"Malzeme numarasını gir, miktarı belirle, sipariş oluştur — sistem otomatik takip numarası verir ve tüm siparişleri anlık listeler."*

---

## ⚙️ Teknik Detaylar

| Özellik | Detay |
|---|---|
| **Platform** | SAP ERP (ABAP) |
| **Dil** | ABAP (Object-Oriented) |
| **Mimari** | OOP – `lcl_class` sınıfı ile modüler yapı |
| **Çıktı** | ALV Grid Raporu + Giriş Formu |
| **Veritabanı** | `Z168_SIPARISBLG` tablosu |
| **Numara Üretimi** | SNRO – Number Range Object (`ZKO_EGT_NR`) |

### 📊 Veritabanı Tablosu

#### `Z168_SIPARISBLG` – Sipariş Bilgileri Tablosu

| Alan | Tip | Açıklama |
|---|---|---|
| `VBELN` | CHAR(10) | Satış belgesi (sipariş numarası) |
| `MATNR` | CHAR(18) | Malzeme numarası |
| `LABST` | INT4 | Sipariş miktarı |
| `CNAME` | CHAR(12) | Oluşturan kullanıcı adı |
| `CDATE` | DATS | Oluşturulma tarihi |
| `CTIME` | TIMS | Oluşturulma saati |

#### `Z168_SPRS_ALV_STRUCTURE` – ALV Görüntüleme Yapısı

ALV Field Catalog için kullanılan DDIC structure. `LVC_FIELDCATALOG_MERGE` fonksiyonu ile otomatik fcat oluşturulur.

---

## 🧠 İş Mantığı

1. Kullanıcı ekran üzerinden **Malzeme No** ve **Sipariş Miktarı** girer.
2. **"Sipariş Oluştur"** butonuna basıldığında:
   - Alanların dolu olup olmadığı kontrol edilir (boşsa hata mesajı).
   - `NUMBER_GET_NEXT` fonksiyonu ile **SNRO** üzerinden benzersiz sipariş numarası üretilir.
   - Sipariş bilgileri + `sy-uname` (kullanıcı) + `sy-datum` (tarih) + `sy-uzeit` (saat) kaydedilir.
   - ALV otomatik yenilenir.
3. **"Temizle"** butonuna basıldığında giriş alanları sıfırlanır.
4. ALV'de tüm siparişler listelenir.

### 🔢 Number Range Object (SNRO)

| Özellik | Değer |
|---|---|
| **Object** | `ZKO_EGT_NR` |
| **Range** | `01` |
| **Domain** | `Z_168_VBELN_DO` |
| **Açıklama** | Sipariş No Aralığı |

---

## 🖥️ Ekran Görüntüleri

### Sipariş Oluşturma Ekranı ve ALV Listesi

![Sipariş Ekranı](Resimler/Ekran%20görüntüsü%202026-02-27%20003239.png)

### Sipariş Tablosu – `Z168_SIPARISBLG`

Tablo yapısı (ABAP Dictionary):

![Z168_SIPARISBLG Yapısı](Resimler/Ekran%20görüntüsü%202026-02-27%20003023.png)

Tablo verileri:

![Z168_SIPARISBLG Verileri](Resimler/Ekran%20görüntüsü%202026-02-27%20003032.png)

### ALV Structure – `Z168_SPRS_ALV_STRUCTURE`

![ALV Structure](Resimler/Ekran%20görüntüsü%202026-02-27%20002959.png)

### Number Range Object – `ZKO_EGT_NR`

![Number Range Object](Resimler/Ekran%20görüntüsü%202026-02-27%20003114.png)

---

## 🔑 Öne Çıkan Teknik Özellikler

- **🔢 Otomatik Numara Üretimi (SNRO)**: `NUMBER_GET_NEXT` fonksiyonu ile `ZKO_EGT_NR` Number Range Object üzerinden benzersiz sipariş numarası üretilir.
- **📋 DDIC Structure ile Field Catalog**: `LVC_FIELDCATALOG_MERGE` fonksiyonu kullanılarak ABAP Dictionary structure'dan otomatik fcat oluşturulur — manuel kolon tanımına gerek kalmaz.
- **✅ Validasyon**: Malzeme ve miktar alanları boş bırakılamaz, hata mesajı gösterilir.
- **🕐 Otomatik Loglama**: Her sipariş `sy-uname`, `sy-datum`, `sy-uzeit` ile kim, ne zaman oluşturdu bilgisi kaydedilir.
- **🧹 Temizle Fonksiyonu**: GUI Status üzerinden giriş alanlarını sıfırlama.
- **🏗️ Nesne Yönelimli Mimari (OOP)**: Tüm iş mantığı `lcl_class` sınıfı içinde.

---

## 🛠️ Kullanılan Teknolojiler

`SAP ERP` · `ABAP OOP` · `ALV Grid` · `ABAP Dictionary` · `Number Range (SNRO)` · `Dynpro` · `LVC_FIELDCATALOG_MERGE` · `GUI Status`

---

## 📂 Proje Yapısı

```
Z_168_SIPARISCREAT
├── Z_168_SIPARISCREAT_TOP   → Global veri tanımlamaları, Selection Screen alanları
├── Z_168_SIPARISCREAT_cls   → Sınıf tanımı ve implementasyonu
└── Z_168_SIPARISCREAT_mdl   → Modül havuzu (PBO/PAI)
```

---

## 👨‍💻 Geliştirici

Bu proje, SAP ABAP eğitimi kapsamında geliştirilmiştir.

---

> **#SAP #ABAP #ALV #SiparişYönetimi #OrderManagement #NumberRange #SNRO #OOP #SAPDevelopment #ERPDevelopment**
