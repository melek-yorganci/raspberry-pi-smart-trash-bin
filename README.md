# Autonomous Smart Trash Bin (Otonom Akıllı Çöp Kutusu) 🗑️🤖

Bu proje, ev ve ofis kullanımı için tasarlanmış, Raspberry Pi tabanlı, hijyen ve kullanıcı deneyimi odaklı bir akıllı nesne prototipidir. Kullanıcının elini algılayarak kapağını otomatik açar ve doluluk oranını sensörler aracılığıyla takip ederek görsel/işitsel uyarı verir.

## ✨ Features (Özellikler)
- **Contactless Operation:** Mesafe sensörü sayesinde el teması olmadan otomatik kapak kontrolü.
- **Fill-Level Monitoring:** İkinci bir sensör ile çöp doluluk tespiti.
- **Smart Alerts:** Çöp dolduğunda Kırmızı LED ve Buzzer ile uyarı, boşken Yeşil LED bildirimi.
- **Auto-Reset:** Çöp boşaltıldığında sistemin otomatik olarak başlangıç durumuna dönmesi.

## 🛠️ Hardware Components (Kullanılan Parçalar)
- **Control Unit:** Raspberry Pi 3B+
- **Sensors:** 2x HC-SR04 Ultrasonik Mesafe Sensörü
- **Actuator:** SG90 Servo Motor
- **Indicators:** Kırmızı & Yeşil LED, Pasif Buzzer
- **Power:** Güç Adaptörü & Pil Yatağı (Servo için harici güç)
- **Others:** 220 ohm & 1k/2k ohm Dirençler, Jumper Kablolar, Breadboard

## 🔌 Pinout & Wiring (Bağlantı Şeması)
Proje üzerinde kullanılan GPIO yapılandırması aşağıdadır:

| Bileşen | GPIO Pin (BCM) | Fiziksel Pin |
| :--- | :--- | :--- |
| **Servo Motor** | GPIO 13 | 33 |
| **Mesafe Sensörü 1 (Kapak)** | TRIG: 17 / ECHO: 24 | 11 / 18 |
| **Mesafe Sensörü 2 (Doluluk)** | TRIG: 23 / ECHO: 27 | 16 / 13 |
| **Yeşil LED** | GPIO 16 | 36 |
| **Kırmızı LED** | GPIO 22 | 15 |
| **Pasif Buzzer** | GPIO 25 | 22 |

## 🚀 Installation & Usage (Kurulum ve Kullanım)
1. Raspberry Pi üzerinde GPIO kütüphanesinin kurulu olduğundan emin olun.
2. Proje dosyalarını klonlayın:
   `git clone https://github.com/melek-yorganci/smart-trash-bin.git`
3. Kodu çalıştırın:
   `python trash_bin.py`

## 📝 Logic Structure (Kod Mantığı)
- **PWM Control:** Servo motorun kapak açma açısı ve buzzer'ın ses frekansı için PWM (Sinyal Genişlik Modülasyonu) kullanılmıştır.
- **Distance Calculation:** Ses dalgalarının gidiş-dönüş süresi hesaplanarak mesafe ölçümü yapılmış, belirli eşik değerlerine (threshold) göre fonksiyonlar tetiklenmiştir.
- **GPIO Management:** BCM pin modu tercih edilerek esnek bir pin kontrolü sağlanmıştır.



https://github.com/user-attachments/assets/52ffc720-6aa5-4e37-954a-6bcc73cf9e19

