# Laboratuvarı Tamamlama Kontrol Listesi

Bu maddeler henüz yapılmış gibi gösterilmemelidir. Tamamlandıkça kanıt ekleyin.

1. `Test_Internal_Alert` alarmının kullandığı tam SPL sorgusunu kaydedin.
2. Arama zaman aralığını ve alarm zamanlama/real-time ayarlarını gözden geçirin.
3. Kendi laboratuvarınızda zararsız ve kontrollü bir test olayı üretin; olayın arama sonuçlarına girdiğini doğrulayın.
4. Alarm geçmişinde test olayının tetiklendiğini kontrol edin.
5. E-posta eylemi yapılandırılmışsa test bildiriminin gerçekten ulaştığını doğrulayın. Gerçek e-posta adreslerini/başlıklarını paylaşmadan önce gizleyin.
6. Sysmon aramasındaki uyarının tam metnini inceleyin; index, sourcetype, field extraction ve zaman aralığını doğrulayın.
7. Olayın `ParentImage`, `CommandLine`, `User`, `Hashes`, `Image`, `ProcessGuid` gibi alanlarını kontrol edin. Alanlar mevcut değilse bunu açıkça belirtin.
8. Bulguyu zararlı/zararsız diye etiketlemeden önce host bağlamı ve yakın zamanlı olaylarla korelasyon yapın.
9. Yeni ekran görüntülerinde hostname, kullanıcı adı, IP, e-posta ve kurum verilerini maskeleyin.

## Başarı ölçütü

Alarm ancak kontrollü test olayı için tetiklenme geçmişi ve yapılandırılan eylemin doğrulanmış çıktısı elde edildiğinde “test edildi ve çalıştı” olarak raporlanmalıdır.
