
<img width="1536" height="2048" alt="WhatsApp Image 2026-12-14 at 14 52 14" src="https://github.com/user-attachments/assets/6233cd65-664f-4174-a173-65dd0be77bdc" />

<img width="941" height="1672" alt="WhatsApp Image 2026-12-14 at 14 52 13" src="https://github.com/user-attachments/assets/caf5b027-ad90-4b6e-87fe-6494d3150b0b" />


# DIY FFB (Force Feedback) Yarış Direksiyonu

**Arduino Leonardo**, **BTS7960 motor sürücüsü** ve **AI Wave Wheel Config** altyapısı kullanılarak geliştirilmiş, yüksek tepkiselliğe sahip, açık kaynaklı ve düşük maliyetli bir **Force Feedback (Kuvvet Geri Bildirimi)** yarış direksiyonu ve pedal seti projesidir.

## Proje Hakkında

Ticari direksiyon setlerine güçlü ve bütçe dostu bir alternatif sunmayı amaçlayan bu proje, simülasyon yarış oyunlarındaki (Assetto Corsa, Euro Truck Simulator 2, iRacing vb.) yol hissiyatını, viraj direncini ve titreşimleri doğrudan direksiyon miline aktarır.

Sistem; optik enkoder ile yüksek hassasiyetli açı ölçümü yaparken, yüksek akım kapasiteli motor sürücüsü ve 12V DC motor ikilisiyle gerçekçi kuvvet geri bildirimi üretir.

## Temel Özellikler

* **Gerçekçi Force Feedback (FFB):** 12V DC motor ve BTS7960 (IBT-2) yüksek akımlı sürücü ile `20 KHz` PWM frekansında sessiz ve akıcı kuvvet tepkisi.

* **Yüksek Hassasiyetli Konum Algılama:** Optik döner enkoder ve zamanlama diski sayesinde yüksek PPR (Pulse Per Revolution) çözünürlüğü.

* **3 Eksenli Pedal Desteği:** 10K döner potansiyometreler ile Gaz (`Y`), Fren (`Z`) ve Debriyaj (`Rx`) eksenleri için özelleştirilebilir doğrusallık ve ölü bölge (deadzone) ayarları.

* **Direksiyon Üzeri Kontrol:** Özelleştirilebilir dijital buton girişleri ve Z-Index merkezleme anahtarı.

* **Tak-Çalıştır HID Desteği:** ATmega32U4 çipli Arduino Leonardo sayesinde bilgisayar tarafından doğrudan standart bir oyun kontrolcüsü (HID) olarak tanınma.

## Sistem Mimarisi

Proje üç ana donanım katmanından oluşur:

1. **Kontrol Katmanı (Arduino Leonardo R3):** Bilgisayardan gelen FFB telemetri verilerini işler, enkoderden gelen açı bilgisini ve pedallardan gelen analog sinyalleri USB üzerinden bilgisayara iletir.

2. **Güç ve Tahrik Katmanı (ATX PSU + BTS7960 + 12V DC Motor):** ATX güç kaynağından alınan 12V enerji, Arduino'dan gelen `PWM +/-` sinyallerine göre BTS7960 sürücüsü üzerinden DC motora aktarılır.

3. **Sensör ve Giriş Katmanı (Enkoder + Potansiyometreler + Butonlar):** Direksiyon açısı optik enkoder (A/B fazları üzerinde `4.7 Ohm` pull-up dirençleri ile) üzerinden okunurken, pedal konumları analog girişlerden okunur.

## Repo Yapısı

```
├── 3D-Models/           # Direksiyon, pedal ve mekanik parçalar için 3B baskı (STL/CAD) dosyaları
├── Electronics/         # Devre şemaları, pin bağlantı diyagramları ve elektronik çizimler
├── Images/              # Proje görselleri, montaj fotoğrafları ve yazılım ekran görüntüleri
├── software/            # Yapılandırma arayüzü, Arduino firmware, XLoader ve WheelCheck araçları
├── INSTALLATION.md      # Adım adım devre kurulumu, yazılım yükleme ve kalibrasyon rehberi
├── Malzemeler.md        # Proje için gerekli tüm donanım, sensör ve bağlantı elemanları listesi
└── README.md            # Proje genel bakış ve dokümantasyonu
```

## Kurulum ve Başlangıç

Donanım montajı, devre bağlantıları, Arduino'ya bellenim (firmware) yükleme ve kalibrasyon adımlarının tamamı için kurulum rehberini inceleyin:

👉 [**Malzeme Listesi (Malzemeler.md)**](./Malzemeler.md)  
👉 [**Kurulum Rehberine Git (INSTALLATION.md)**](./INSTALLATION.md)

## Test ve Doğrulama

Kurulum tamamlandıktan sonra sistemin kuvvet tepkileri ve çözünürlük doğruluğu **WheelCheck** yazılımı üzerinden *Simple Spring*, *Sine Wave* ve *Step Log* testleri ile doğrulanabilir. Detaylı test adımları kurulum rehberinde yer almaktadır.
