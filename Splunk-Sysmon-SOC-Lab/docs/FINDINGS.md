# Bulgular ve Kanıt Değerlendirmesi

| ID | Gözlem | Kanıt | Değerlendirme |
|---|---|---|---|
| F-01 | `Test_Internal_Alert` yapılandırılmış; ekran görüntüsünde tetiklenmiş olay yok. | `screenshots/01-test-internal-alert.jpg` | Alarmın yapılandırıldığı görülüyor; başarılı tespit ve bildirim doğrulanmış değil. |
| F-02 | `index=_internal` araması 60 dakikalık aralıkta 4.805 sonuç gösteriyor. | `screenshots/02-index-internal.jpg` | Dahili logların listelendiğini gösterir. Tek başına kuyrukların, tüm input'ların veya alarm sorgusunun sağlığını kanıtlamaz. |
| F-03 | Sysmon `EventCode=1` araması Notepad ile eşleşen bir sonuç gösteriyor. | `screenshots/03-sysmon-eventcode1-notepad.jpg` | Ekranda arama uyarısı vardır; sonuç doğrulanmalı. Notepad çalışması tek başına zararlı davranış değildir. |

## Sonuç

Mevcut materyal, Splunk'ta alarm yapılandırma ve log arama adımlarının denendiğini, ayrıca Sysmon süreç oluşturma olayının incelendiğini destekler. Ancak alarmın gerçek bir test olayında tetiklendiği, e-posta gönderdiği veya Sysmon olayının kötü amaçlı olduğu mevcut kanıtlarla doğrulanamaz.

## Kanıt eksikleri

- Alarmın dayandığı tam SPL arama ifadesi ve zaman penceresi.
- Alarm tetikleme geçmişinde kontrollü test olayı.
- E-posta eyleminin başarılı olduğuna dair kanıt.
- Sysmon arama uyarısının tam metni ve giderildiğini gösteren tekrar araması.
- Olayın tam alanları (parent image, command line, user, hashes, signature, process path) ve bağlamsal korelasyon.
