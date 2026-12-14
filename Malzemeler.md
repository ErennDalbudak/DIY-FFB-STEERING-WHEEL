# Malzeme Listesi (BOM - Bill of Materials)

Bu dosya, **DIY FFB Yarış Direksiyonu** projesinin mekanik şasisi, aktarım organları ve elektronik altyapısı için gerekli olan tüm bileşenlerin listesini ve örnek tedarik bağlantılarını içerir.

---

## 1. Elektronik ve Güç Bileşenleri

| Malzeme Adı | Adet | Açıklama / Kullanım Alanı | Tedarik Bağlantısı |
| :--- | :---: | :--- | :--- |
| **Arduino Leonardo R3 (Klon)** | 1 | Ana kontrolcü (ATmega32U4 çipli olması zorunludur) | [Robolink Market](https://www.robolinkmarket.com/arduino-leonardo-r3-klon) |
| **BTS7960B 43A Motor Sürücü Kartı** | 1 | Çift motoru sürmek için yüksek akımlı H-Bridge sürücü | [Robolink Market](https://www.robolinkmarket.com/bts7960b-43a-motor-surucu-karti) |
| **RS775 DC Motor 12V 15000Rpm** | 2 | FFB (Kuvvet Geri Bildirimi) tahrik motorları | [Robolink Market](https://www.robolinkmarket.com/rs775-dc-motor-12v-15000rpm) |
| **Döner Enkoder (Optik Sensör + Disk)** | 1 | Direksiyon açı ölçümü (Eski yazıcılardan sökülebilir) | *Yerel / Hurda Parça* |
| **4.7 Ohm Direnç** | 2 | Enkoder A ve B faz hatları için 5V pull-up direnci | [Robolink Market]([https://www.robolinkmarket.com/rs775-dc-motor-12v-15000rpm](https://www.robolinkmarket.com/1-4w-4k7-direnc-paketi-10-adet) |
| **10K Döner Potansiyometre** | 3 | Gaz, fren ve debriyaj pedalları eksen okuma | [Robolink Market](https://www.robolinkmarket.com/10k-potansiyometre) |
| **Basmalı Düğme & Açma/Kapama Anahtarı** | - | Direksiyon butonları ve sistem güç kontrolü | [Robolink Market]([https://www.robolinkmarket.com/10k-potansiyometre](https://www.robolinkmarket.com/ic-133a-yuvarlak-isiksiz-anahtar-on-off-2p) |
| **ATX Bilgisayar Güç Kaynağı** | 1 | Motor sürücü ve DC motorlar için 12V güç kaynağı |  [Robolink Market]([https://www.robolinkmarket.com/10k-potansiyometre](https://www.robolinkmarket.com/12v-10a-metal-kasa-adaptor) |

---

## 2. Aktarım Organları ve Mekanik Parçalar

| Malzeme Adı | Adet | Açıklama / Kullanım Alanı | Tedarik Bağlantısı |
| :--- | :---: | :--- | :--- |
| **10mm Krom Kaplı İndüksiyonlu Mil (300mm)** | 1 | Ana direksiyon mili | [Robolink Market](https://www.robolinkmarket.com/10mm-krom-kapli-induksiyonlu-mil-300mm) |
| **KP 000 Yataklı Rulman (Delik Çapı: 10mm)** | 2 | 10mm ana direksiyon milini yataklamak için | [Robolink Market](https://www.robolinkmarket.com/kp000-rulman-10mm) |
| **60 Diş GT2 6mm Kasnak (8mm Şaft Çapı)** | 2 | Ana mil üzerindeki büyük tork aktarım kasnakları | [Robolink Market](https://www.robolinkmarket.com/60-dis-gt2-6mm-kasnak-8mm-saft-capi) |
| **3D Yazıcı Extruder 16 Dişli Kasnak (5mm)** | 2 | RS775 motor millerine takılan tahrik kasnakları | [Robolink Market](https://www.robolinkmarket.com/3d-yazici-extruder-16-disli-kasnak-5mm) |
| **GT2 Kapalı Kayış (200mm)** | 2 | Motor ve ana mil kasnakları arası güç aktarımı | [Robolink Market](https://www.robolinkmarket.com/gt2-kapali-kayis-200mm) |
| **3D Printer Esnek Kaplin (6x10mm Coupler)** | 2 | Mil ve enkoder/bağlantı eksen eşleşmesi | [Robolink Market](https://www.robolinkmarket.com/3d-printer-esnek-kaplin-6x10mm-coupler) |

---

## 3. Şasi ve Bağlantı Elemanları

| Malzeme Adı | Adet | Açıklama / Kullanım Alanı | Tedarik Bağlantısı |
| :--- | :---: | :--- | :--- |
| **20x20 V Slot Sigma Profil - Kanal 6 (1 Metre)** | 2 | Ana kasa ve motor montaj şasisi | [Robolink Market](https://www.robolinkmarket.com/20x20-v-slot-sigma-profil-kanal-6-1-metre) |
| **20x20 Kanal 6 Gizli Köşe Bağlantı** | 20 | Sigma profillerin 90 derece rijit birleştirilmesi | [Robolink Market](https://www.robolinkmarket.com/20x20-kanal-6-gizli-kose-baglanti) |
| **M5/20 Tırtıllı Kanal Somun** | 40 | Sigma profil kanallarına parça sabitleme | [Robolink Market](https://www.robolinkmarket.com/m5-20-tirtilli-kanal-somun) |
| **M5x12 İmbus Vida, Somun ve Pul Seti (10'lu)** | 3 | Toplam 30 adet vida/pul seti; genel kasa montajı | [Robolink Market](https://www.robolinkmarket.com/m5x12-imbus-vida-somun-ve-pul-seti-10lu-paket) |

---

## Montaj Notları
* **Kasnak İşleme:** `60 Diş GT2 Kasnak` standart olarak `8mm` iç çapa sahiptir. `10mm` indüksiyonlu mile geçebilmesi için kasnak iç deliğinin torna veya matkap yardımıyla **10mm'ye genişletilmesi** gerekmektedir.
* **Çift Motor Kurulumu:** Listede yer alan **2 adet RS775 motor**, tek bir **BTS7960B (43A)** sürücü çıkışına paralel bağlanarak yüksek torklu çift motorlu FFB sistemi oluşturulur.
