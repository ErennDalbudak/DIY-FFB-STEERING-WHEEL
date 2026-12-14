DIY FFB (Force Feedback) Yarış Direksiyonu Kurulum Rehberi
Bu proje; Arduino Leonardo, BTS7960 motor sürücüsü ve AI Wave Wheel Config yazılımı kullanılarak kendi Force Feedback (Kuvvet Geri Bildirimi) destekli yarış direksiyonunu ve pedallarını yapmak isteyenler için hazırlanmış adım adım kurulum rehberidir.

1. Gerekli Malzemeler
Kontrol ve Sensörler
Arduino Leonardo R3 (ATmega32U4 çipli olması zorunludur)

Döner Enkoder (Zamanlama diski + optik sensör; eski yazıcılardan sökülebilir)

2x 4.7 Ohm Direnç (Enkoder A ve B faz hatları için pull-up direnci)

3x 10K Döner Potansiyometre (Gaz, fren ve debriyaj pedalları için)

Basmalı Düğmeler (Push Button) (Direksiyon üzerindeki tuşlar ve Z-index sıfırlama için)

Açma/Kapama Anahtarı (Switch)

FFB (Kuvvet Geri Bildirimi) Donanımları
BTS 7960 Motor Sürücüsü (IBT-2)

12V DC Motor

ATX Bilgisayar Güç Kaynağı (12V besleme için)

Bağlantı ve Prototipleme
Breadboard (Devre denemeleri için)

Jumper Kablolar (Erkek-Erkek, Erkek-Dişi)

Kurulum Kabloları (Motor ve güç hattı için kalın kesitli kablolar)

2. Gerekli Yazılımlar
Kurulum ve test aşamaları için ihtiyaç duyulan tüm yazılımlar ve bellenim dosyaları repo içerisindeki yazilimlar/ klasöründe yer almaktadır:

AI Wave 2016 Wheel Config (Direksiyon yapılandırma arayüzü)

FFBWheel Leonardo Firmware (Arduino bellenim dosyası)

XLoader (Bellenim dosyasını Arduino'ya manuel yükleme aracı)

WheelCheck (FFB ve çözünürlük test yazılımı)

3. Arduino Bellenim (Firmware) Yükleme
A. Bağlantı Kontrolü
Arduino Leonardo'yu USB kablosu ile bilgisayara bağlayın.

Windows'ta Aygıt Yöneticisi'ni açın ve Bağlantı Noktaları (COM ve LPT) sekmesini genişletin.

Listede Arduino Leonardo (COMx) görünüyorsa sürücü bağlantısı başarılıdır.

B. Otomatik Yükleme (Önerilen)
AI Wave 2016 Wheel Config programını kurun ve çalıştırın.

Program açıldığında "Yeni yazılım bulundu (New firmware found)" uyarısı çıkarsa Evet'e tıklayın. Yazılım otomatik olarak yüklenecektir.

Eğer yazılım sürümü hala 0.00 görünüyorsa aşağıdaki Manuel Yükleme adımına geçin.

C. XLoader ile Manuel Yükleme
yazilimlar/ klasöründeki XLoader arşivini çıkarın ve uygulamayı çalıştırın.

Hex file: Klasör içerisinde yer alan FFBWheel Leonardo Firmware dosyasını seçin.

Device: Leonardo (ATmega32U4) seçeneğini işaretleyin.

COM Port Ayarı (Bootloader Modu):

Aygıt Yöneticisi'nde Arduino'nun mevcut portunu kontrol edin (Örn: COM8).

Arduino kartı üzerindeki Reset (Sıfırlama) düğmesine basın.

Kart 8 saniyeliğine Bootloader moduna geçecek ve port numarası değişecektir (Örn: COM7).

Hızlıca XLoader'dan bu yeni portu (COM7) seçin ve Upload butonuna tıklayın.

İpucu: 8 saniye dolarsa işlem başarısız olur; Reset düğmesine tekrar basıp daha hızlı şekilde Upload'a tıklayın.

4. Elektronik Kurulum
(Bu bölüme kendi kablolama şemanızı / pin bağlantı tablonuzu ekleyebilirsiniz.)

Enkoder Bağlantıları: Enkoderin A ve B faz çıkışlarını Arduino'nun kesme (interrupt) destekli dijital pinlerine (genellikle D0/D1 veya D2/D3), VCC ve GND uçlarını 5V ve GND hattına bağlayın.

Önemli Uyarı: Enkoderin A ve B faz uçları ile Arduino'nun 5V hattı arasına 4.7 Ohm direnç atılması gerekmektedir. Bu dirençler bağlanmadığı takdirde enkoder okuma yapmayacaktır.

Pedal Potansiyometreleri: 3 adet 10K potansiyometrenin orta uçlarını Arduino'nun Analog girişlerine (A0, A1, A2), kenar uçlarını ise 5V ve GND hatlarına bağlayın.

BTS 7960 Motor Sürücüsü: PWM ve yön (LPWM / RPWM) pinlerini Arduino'nun ilgili PWM çıkışlarına; güç girişlerini (B+, B-) ATX güç kaynağının 12V hattına, motor çıkışlarını (M+, M-) ise 12V DC motora bağlayın.

5. Yazılım Yapılandırması ve Kalibrasyon
AI Wave Wheel Config programını açın.

Z-Index Ayarı (Yazılım Sürümü Kontrolü):

Eğer yazılım sürümü 0.00 görünüyorsa: Z-toggle (Z anahtarı/bağlantısı) devresini ayırın ve direksiyonu sağa-sola çevirin. Sürüm 0.16 olarak güncellenecektir.

Sürüm 0.16 olduğunda Z geçiş anahtarını tekrar bağlayın.

Gelişmiş Ayarlar (Advanced Settings) menüsünü açın ve şu değerleri girin:

Command Mode (Komut Modu): PWM +/-

PWM Frequency (PWM Frekansı): 20 KHz

Encoder PPR: 2150 (Kullandığınız enkoder diskindeki çizgi/delik sayısına göre bu değeri değiştirmeniz gerekir.)

Giriş ve Eksen Ayarları:

Digital Input (Dijital Giriş): Direksiyon üzerindeki butonları atayın.

Analog Input (Analog Giriş): Pedal eksenlerini (Y, Z, Rx) tanımlayın ve doğrusallık (linearity) / ölü bölge (deadzone) kalibrasyonlarını yapın.

6. FFB (Kuvvet Geri Bildirimi) Testi
Kurulumu doğrulamak için WheelCheck yazılımını çalıştırın:

Yay ve Sinüs Testi: Program arayüzünden Simple Spring (Basit Yay) ve Sine Wave (Sinüs Dalgası) seçeneklerini kullanarak motorun tepkilerini kontrol edin.

Çözünürlük ve Otomatik FFB Testi:

Step Log / Resolution Check testini başlatın ve direksiyonu elinizle tutmayın.

Yazılım direksiyonu kendi kendine sağa ve sola döndürerek motor tepkisini ve enkoder okumasını test edecektir.

Test tamamlandığında oluşan log dosyasını Belgeler (Documents) klasöründe açarak kuvvet eğrilerini inceleyebilirsiniz.
