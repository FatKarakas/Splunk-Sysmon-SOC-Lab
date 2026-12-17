# Metodoloji

## 1. Alarm yapılandırması

Sağlanan rapora ve ekran görüntüsüne göre `Test_Internal_Alert` isimli alarm Splunk Enterprise üzerinde yapılandırılmıştır. Ekranda alarm türü `Real-time`, tetikleme koşulu `Per-Result`, eylem ise `Send email` olarak görünmektedir. Aynı ekran, yakalama anında tetiklenmiş olay olmadığını belirtir.

## 2. Dahili log incelemesi

`index=_internal` aramasıyla Splunk'ın dahili logları incelenmiştir. Görselde zaman aralığı son 60 dakika ve sonuç sayısı 4.805 olarak görünmektedir. Bu inceleme yalnızca seçilen aralıkta dahili olayların listelendiğini gösterir; tek başına veri alımının bütünüyle sağlıklı olduğunu veya alarmın neden tetiklenmediğini kanıtlamaz.

## 3. Sysmon olayının manuel incelenmesi

Sağlanan sorgu `index=* EventCode=1 Image="*notepad.exe*"` biçimindedir. Ekran görüntüsünde bir eşleşme görünür; aynı zamanda arama uyarısı bulunduğundan sonuçların eksik olabileceği belirtilmiştir. Bu nedenle olay, kesin tehdit tespiti değil, daha ileri inceleme gerektiren örnek süreç oluşturma kaydı olarak ele alınmıştır.

## 4. Değerlendirme ilkesi

Bir süreç oluşturma olayı yalnızca `notepad.exe` çalıştı diye kötü amaçlı kabul edilmez. Parent-child süreç ilişkisi, komut satırı, kullanıcı, hash, dijital imza, dosya yolu, host rolü ve zaman çizelgesi birlikte değerlendirilmelidir. Bu ek alanlar mevcut kanıtlarda doğrulanmadığından raporda gerçek değerleri varmış gibi sunulmamıştır.
