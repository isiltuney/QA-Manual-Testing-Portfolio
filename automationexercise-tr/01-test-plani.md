# Test Planı: AutomationExercise

**Proje adı:** AutomationExercise Demo E-Ticaret Sitesi (https://automationexercise.com), test pratiği için hazırlanmış herkese açık bir sitedir. 

**Amaç:** Sitenin kullanıcı kaydı, giriş, ürün arama, sepet ve ödeme akışlarının beklendiği gibi çalıştığını doğrulamak.

## Kapsam

**Kapsam İçi:** 
- Kullanıcı kaydı ve girişi, 
- Sepete ürün ekleme ve sepet işlemleri
- Ödeme (Sahte kart bilgisiyle)
- İletişim formu 


**Kapsam Dışı:** 
- Performans ve güvenlik testleri
- API testleri 
- Test otomasyonu
- Mobil cihazlarda uyumluluk


 **Test Yaklaşımı :**
 Elle yürütülen işlevsel ve arayüz testi. Senaryolar Markdown tabloları olarak yazılır, her hata ayrı bir hata raporu dosyasında kaydedilir.


**Test Ortamı ve Araçlar:** 

| Öğe | Değer |
| --- | ------ |
| İşletim Sistemi | Windows 11 26H2 |
| Cihaz ve Ekran Çözünürlüğü | Lenovo LOQ 1920x1080 |
| Tarayıcı ve Sürümü | Chrome 158.0.8127.108, FireFox 161.0.1 |

## Test Verisi:
- Kayıt için bu teste özel, kurgusal bir e-posta adresi kullanılır.
- Ödeme testlerinde gerçek kart bilgisi kullanılmaz sahte veri girilir.

  ## Hata Önem Dereceleri: ##
  
  | Derece | Anlamı |
  | ------ | ------- |
  | Blocker | Temel akış tamamen çalışmıyor, test devam ediyor|
  | Critical | Ana işlev bozukluk, yan yol yok |
  | Major | İşlev kısmen bozuk, yan yol var |
  | Minor | Küçük işlev veya içerik hatası |
  | Trivial | Görsel veya yazım hatası |
  

**Giriş Kriterleri:** 
 - Site erişilebilir durumda.
 - Test senaryoları yazılmış.
 - Tarayıcılar kurulu ve test verisi hazır.


**Çıkış Kriteri:** 
- Planlanan tüm senaryolar yürütüldü ve sonuçlar kaydedildi.
- Bulunan tüm hatalar raporlandı.
- Test özeti hazırlandı.



**Çıktılar:** Test planı, test senaryoları, hata raporları, test özeti.



**Riskler:** 
- Site herkese açık bir demo sitesi olduğundan site davranışları değişebilir.
- Başka kullanıcılar daha önce aynı e posta adresini kullanmış olabilir.


**Takvim:** 08.12.2026 Başlangıç-09.12.2026 Bitiş





