# Splunk Enterprise ve Sysmon – SOC Laboratuvarı

[ Türkçe ](README_TR.md) | [ English ](README_EN.md)

## Proje özeti

Bu depo, Splunk Enterprise ve Sysmon kullanılarak yürütülen eğitim/staj laboratuvarını belgeler. Çalışma; alarm yapılandırması, Splunk dahili olaylarının temel incelemesi ve bir Sysmon süreç oluşturma olayının manuel değerlendirilmesini kapsar.

> **Durum:** Eğitim projesidir. Alarm yapılandırılmıştır ancak mevcut kanıtlar alarmın başarıyla tetiklendiğini göstermemektedir. Sysmon araması bir olay döndürmüş, bununla birlikte Splunk arama uyarısı göstermiştir; sonuç doğrulanmalıdır.

## Gösterilen çalışmalar

- `Test_Internal_Alert` adlı gerçek zamanlı alarmın `Per-Result` tetikleme koşulu ve e-posta eylemiyle yapılandırılması.
- Ekran görüntüsünde seçili 60 dakikalık zaman aralığında `index=_internal` araması; 4.805 sonuç görülmesi.
- `EventCode=1` ve Notepad imaj filtresiyle Sysmon süreç oluşturma olayı araması.
- Kanıtların sınırlarını fark etme; alarm mantığını ve olay alanlarını doğrulamadan kesin sonuca varmama.

## Depo yapısı

- `docs/`: proje notları ve orijinal staj raporu.
- `screenshots/`: gönderilen kanıtların, mümkün olduğu ölçüde hesap/host tanımlayıcıları gizlenmiş kopyaları.
- `queries/`: rapor ve ekran görüntülerinde yer alan SPL sorguları ile açıkça şablon olarak işaretlenmiş doğrulama sorguları.

## Kanıtlar ve sınırlılıklar

1. Alarm sayfasında, ekran görüntüsünün alındığı sırada `Test_Internal_Alert` için tetiklenmiş olay bulunmadığı yazmaktadır. Bu, alarmın hedeflenen olayı başarıyla algıladığını kanıtlamaz.
2. `index=_internal` ekran görüntüsü 4.805 sonuç göstermektedir. Bu sayı tek başına tüm veri girişlerinin sağlıklı olduğunu kanıtlamaz ve alarmın tetiklenmeme nedenini açıklamaz.
3. Sysmon ekran görüntüsünde eşleşen bir olay vardır; ancak arama uyarısı da görünmektedir. Uyarı giderilip olayın tam alanları incelenmeden sonuç kesin kabul edilmemelidir.
4. `notepad.exe` süreç oluşturma olayı tek başına zararlı değildir. Sağlıklı değerlendirme için parent process, command line, user, hashes, imza bilgisi, host bağlamı ve çevresindeki olaylar gerekir.

## Tekrar üretim

Sorguları Splunk ve Sysmon verisinin bulunduğu bir laboratuvarda çalıştır. Index, sourcetype, host ve zaman aralığını kendi ortamına göre düzenle; ortama özgü değerleri doğrudan kopyalama.

## Güvenlik ve gizlilik

Bu depo eğitim amaçlı laboratuvarı belgeler; üçüncü taraf hedeflerde test yapıldığına dair bir çalışma içermez. Gerçek kimlik bilgilerini, özel IP adreslerini, kişisel verileri, kurumsal logları veya izinsiz ekran görüntülerini ekleme.

## Laboratuvarı tamamlamak için sonraki adımlar

`docs/NEXT_STEPS.md` içindeki doğrulama listesini uygula. Kontrollü test olayı alarm geçmişinde görülüp eylem doğrulanmadan alarmı operasyonel olarak tamamlanmış gösterme.
