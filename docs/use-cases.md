# Use Case'ler

Sistem: KKD Tespit Sistemi (UNO Q + Web Dashboard)
Diyagram: [use-case.puml](use-case.puml)

## Vardiya Amiri

**UC-01 İhlal Uyarısını Görüntüle**
UNO Q bir KKD ihlali tespit ettiğinde, ilgili bölgenin vardiya amirine dashboard üzerinden
anlık bildirim gelir. Amir ihlalin bölgesini, zamanını, eksik ekipmanı ve anlık görüntüsünü görür.

**UC-02 İhlali Kapat**
Amir sahada müdahale ettikten sonra ihlali kapatır; ihlal arşive düşer ve silinmez.
Alternatif akış: Model yanılmışsa amir ihlali "yanlış alarm" olarak işaretler. Bu kayıtlar
modelin yeniden eğitiminde kullanılır ve raporlardaki ihlal sayılarına dahil edilmez.

**UC-03 Sistem Durumunu Kontrol Et**
Amir kendi bölgesindeki kameraların ve UNO Q biriminin çalışıp çalışmadığını görür.
Böylece "ihlal yok" ile "sistem görmüyor" durumları birbirinden ayrılır.

## İSG Sorumlusu

**UC-04 KKD Kurallarını Tanımla**
İSG sorumlusu her bölge için zorunlu KKD'leri (baret, yelek, eldiven vb.) belirler.
Tespit birimi ihlal kararını bu kurallara göre verir.

**UC-05 İhlal Raporunu İncele**
İSG sorumlusu dönem ve bölge seçerek ihlal sayılarını ve eğilimleri grafiklerle inceler.

**UC-06 Raporu Dışa Aktar** *(UC-05'i genişletir, <<extend>>)*
İSG sorumlusu incelediği raporu yönetime sunmak için PDF olarak dışa aktarır veya yazdırır.

## Sistem Yöneticisi *(rolün ayrı olup olmayacağı ekiple netleşecek)*

**UC-07 Kameraları Yönet**
Kamera ekler, düzenler, kaldırır ve her kamerayı bir bölgeye bağlar.

**UC-08 Bölgeleri Tanımla**
Fabrikanın çalışma alanlarını (montaj hattı, depo vb.) sistemde tanımlar.

**UC-09 Kullanıcı Hesaplarını Yönet**
Kullanıcılara kişisel hesap açar ve rol atar. İşten ayrılan kişinin hesabı silinmez,
pasife alınır; böylece geçmiş kayıtlarda kimin ne yaptığı korunur.

## Tasarım ilkeleri
- Sistem kişileri değil, güvenlik durumunu izler; çalışan performans takibi yapılmaz.
- Her kullanıcının kişisel hesabı vardır; ortak hesap kullanılmaz.
- Çalışan, arka plandaki (offstage) aktördür ve diyagramda gösterilmez.