# Detaylı Use Case'ler

## UC-01 İhlal Uyarısını Görüntüle

**Birincil aktör:** Vardiya Amiri

**Paydaşlar ve çıkarları:**
- Vardiya Amiri: İhlallerden zamanında ve gereksiz uyarılarla boğulmadan haberdar olmak.
- Çalışan: Tehlikeden hızla uzaklaştırılmak; mümkünse amir gelmeden kendi hatasını düzeltebilmek.
- İSG Sorumlusu: Tüm ihlallerin (kendiliğinden düzeltilenler dahil) eksiksiz kaydedilmesi.

**Ön koşullar:**
- Bölge için KKD kuralları ve tolerans süresi tanımlanmıştır (UC-04).
- Bölgedeki kamera ve UNO Q birimi çalışır durumdadır.

**Başarı garantisi:**
- İhlal, zamanı, bölgesi, eksik KKD'si ve anlık görüntüsüyle birlikte kaydedilmiştir.
- Vardiya Amiri ihlalden haberdar olmuştur.

**Ana başarı senaryosu:**
1. Sistem, kameranın görüş alanında kural gereği zorunlu bir KKD'yi takmamış bir çalışan tespit eder.
2. Sistem, sahadaki yerel uyarıyı (ışık/bip) devreye alarak çalışanı uyarır.
3. Sistem, ihlalin bölgenin tolerans süresi (varsayılan 10 sn) boyunca devam ettiğini doğrular.
4. Sistem, ihlali "Açık" durumunda kaydeder ve bölgenin vardiya amirine dashboard'da sesli ve görsel bildirim gönderir.
5. Vardiya Amiri bildirimi açar.
6. Sistem ihlalin ayrıntılarını gösterir: bölge, zaman, eksik KKD, anlık görüntü.
7. Vardiya Amiri sahaya müdahale etmek üzere ayrılır. (Devamı: UC-02 İhlali Kapat)

**Uzantılar:**
- **3a.** Çalışan tolerans süresi dolmadan KKD'sini takar:
  1. Sistem yerel uyarıyı kapatır.
  2. Sistem ihlali "Yerel Uyarıyla Düzeltildi" durumunda kaydeder; amire sesli bildirim gönderilmez.
  3. Kayıt dashboard'da sessiz olarak listelenir ve raporlara dahil edilir. Use case sona erer.
- **4a.** Vardiya Amirinin dashboard'u o anda kapalıdır:
  1. İhlal "Açık" olarak kayıtlı kalır.
  2. Amir dashboard'u açtığında açık ihlalleri liste halinde görür.
- **\*a.** Herhangi bir anda UNO Q ile dashboard arasındaki bağlantı koparsa:
  1. UNO Q tespite ve yerel uyarılara devam eder, ihlalleri kendi üzerinde biriktirir.
  2. Bağlantı geri geldiğinde biriken ihlaller dashboard'a gönderilir.
  3. Bağlantı koptuğu sürece ilgili birim UC-03'te "bağlantı yok" olarak görünür.

**Özel gereksinimler:**
- Bildirim, tolerans süresi dolduktan sonra en geç birkaç saniye içinde dashboard'a ulaşmalıdır.
- Bildirim sesli olmalı, dashboard'a bakılmadığında da fark edilebilmelidir.

**Açık noktalar:** Yerel uyarı donanımı (LED/buzzer) ekiple netleşecek.

---

## UC-02 İhlali Kapat

**Birincil aktör:** Vardiya Amiri

**Paydaşlar ve çıkarları:**
- Vardiya Amiri: İhlali sahada hızlıca, az adımla kapatabilmek.
- Çalışan: Ancak gerçekten güvende olduğunda ihlalin kapatılması.
- İSG Sorumlusu: Her ihlalin kimin tarafından, ne zaman ve nasıl kapatıldığının izlenebilir olması; ekipman eksikliklerinden haberdar olmak.

**Ön koşullar:**
- İhlal "Açık" durumdadır (UC-01).
- Vardiya Amiri sisteme kendi kişisel hesabıyla giriş yapmıştır.

**Başarı garantisi:**
- İhlalin durumu güncellenmiştir ve kayıt silinmemiştir.
- Kapatan kullanıcı, kapatma zamanı, kontrol listesi cevapları ve varsa not kaydedilmiştir.

**Ana başarı senaryosu:**
1. Vardiya Amiri sahada çalışana müdahale eder.
2. Vardiya Amiri dashboard'da açık ihlali seçer.
3. Sistem ihlalin ayrıntılarını gösterir.
4. Vardiya Amiri ihlali kapatmak istediğini belirtir.
5. Sistem güvenlik kontrol listesini gösterir:
   - Çalışanın eksik KKD'si tamamlandı.
   - Çalışan kurala ilişkin bilgilendirildi.
   - Bölgede başka bir risk gözlenmedi.
6. Vardiya Amiri tüm maddeleri işaretler ve isteğe bağlı olarak not ekler.
7. Sistem, tüm maddeler işaretlendiği için kapatmayı onaylar.
8. Sistem ihlali "Kapatıldı" durumuna alır; kapatan kullanıcıyı, zamanı ve cevapları kaydeder.

**Uzantılar:**
- **4a.** Model yanılmıştır (çalışan aslında KKD'sini takmıştır):
  1. Vardiya Amiri ihlali "Yanlış Alarm" olarak işaretler; kontrol listesi istenmez.
  2. Vardiya Amiri isteğe bağlı olarak not ekler.
  3. Sistem ihlali "Yanlış Alarm" durumuna alır; kayıt raporlardaki ihlal sayılarına dahil edilmez ve modelin yeniden eğitimi için işaretlenir.
- **6a.** Eksik KKD temin edilemiyor (örneğin depoda ekipman yok):
  1. Vardiya Amiri ilk madde yerine "Çalışan bölgeden çıkarıldı" seçeneğini işaretler.
  2. Sistem açıklama notunu zorunlu tutar; Vardiya Amiri notu yazar.
  3. Sistem ihlali "Kapatıldı" durumuna alır ve İSG Sorumlusuna ekipman eksikliği bildirimi gönderir.
- **6b.** Vardiya Amiri tüm maddeleri işaretlemeden kapatmaya çalışır:
  1. Sistem "Kapat" işlemine izin vermez ve eksik maddeleri gösterir.

**Özel gereksinimler:**
- Vardiya Amiri yalnızca kendi bölgesinin/vardiyasının ihlallerini görür ve kapatır.
- Kapatılan ihlaller silinemez ve sonradan değiştirilemez (denetim izi).
- Kontrol listesi bir mobil cihazdan da rahatça işaretlenebilecek kadar sade olmalıdır.

**Gelecek çalışma:** Kontrol listesi maddelerinin İSG Sorumlusu tarafından bölge bazında tanımlanabilmesi.