# Test Senaryoları: Ürün Arama

**Site:** https://automationexercise.com (test pratiği için hazırlanmış demo site)<br>
**Tarih:** 2026-12-05<br>
**Tarayıcı:** Chrome 158.0.8127.108, FireFox 161.0.1<br>
**İşletim sistemi:** Windows 11 26H2


## ARAMA-001: Sitede olan bir ürün adıyla aratma 

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------|
|      **Ön Koşul**          | Site erişilebilir.<br>Kullanıcı giriş yapmamış.                 |
|      **Adımlar**           |  1. "https://automationexercise.com/" sitesini açın.<br>2. Üst menüden "Products"a tıklayın.<br>3. Arama tutucusuna sitede olan bir ürün adı yazın.<br>4. Arama butonuna tıklayın.  |
|      **Test Verisi**       | Arama Kelimesi: Premium Polo T-Shirts           |
|      **Beklenen Sonuç**    | Sadece aramayla eşleşen ürünler görünür, ilgisiz ürünler görünmez. |
|      **Gerçekleşen Sonuç** |                            |
|      **Durum**             |                            |


## ARAMA-002: Sitede olmayan bir ürün/kelimeyi aratma

|         Alan               |                     Değer                                       |
|----------------------------|-----------------------------------------------------------------|
|      **Ön Koşul**          | Site erişilebilir.<br>Kullanıcı giriş yapmamış.                 |
|      **Adımlar**           | 1. "https://automationexercise.com/" sitesini açın.<br>2. Üst menüden "Products"a tıklatın.<br>3. Arama tutucusuna sitede olmayan bir ürün adı yazın.<br>4. Arama  butonuna tıklayın. |
|      **Test Verisi**       | Arama Kelimesi: dddxyz128 |
|      **Beklenen Sonuç**    | Sonuç listesinde hiçbir ürün gösterilmez, sayfa hata vermez. |
|      **Gerçekleşen Sonuç** |   |
|      **Durum**             |   |


## ARAMA-003: Giriş yapılmış kullanıcıyla aratma

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------|
|      **Ön Koşul**          | Site erişilebilir.<br>"KAYIT-001'de oluşturulan hesap mevcut, kullanıcı giriş yapmamış. |
|      **Adımlar**           | 1. "https://automationexercise.com/" sitesini açın.<br>2. Üst menüden "Signup/Login" a tıklayın.<br>3. "Login to your account" formunu sisteme kayıtlı kullanıcı bilgilerinizle doldurun.<br>4. "Login" butonuna tıklayın.<br>5. Açılan ana sayfanızda üst menüden "Products"a tıklayın.<br>6. Arama tutucusuna sitede olan bir ürün adı yazın.<br>7. Arama butonuna tıklayın.|
|      **Test Verisi**       | Kullanıcı e-postası: adminuser@wxwxw.com<br>Kullanıcı şifresi: LQOsF.8692<br>Arama kelimesi: Lace Top For Women |
|      **Beklenen Sonuç**    | Arama sonuçları sayfasında "Lace Top For Women" ürünü listelenir.|
|      **Gerçekleşen Sonuç** |  |
|      **Durum**             |  |


## ARAMA-004: Arama tutucuyu boş bırakarak aratma

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------|
|      **Ön Koşul**          | Site erişilebilir.<br>Kullanıcı giriş yapmamış. |
|      **Adımlar**           | 1. "https://automationexercise.com/" sitesine gidin.<br>2. Ana sayfada üst menüden "Products"a tıklayın.<br>3. Arama tutucusunu boş bırakarak arama butonuna tıklayın.  |
|      **Test Verisi**       | - |
|      **Beklenen Sonuç**    | Sayfa hata vermez, ürün listesi görünür(tüm ürünler ya da listenin önceki hali).|
|      **Gerçekleşen Sonuç** |   |
|      **Durum**             |   |


## ARAMA-005: Küçük/Büyük harf ile aratmanın aynı sonucu verdiğini doğrulama

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------|
|      **Ön Koşul**          | Site erişilebilir.<br>Kullanıcı giriş yapmamış.|
|      **Adımlar**           | 1. "https://automationexercise.com/" sitesine gidin.<br>2. Ana sayfadaki üst menüden "Products"a tıklayın.<br>3. Arama tutucusuna "Frozen Tops For Kids" ürününü küçük&büyük harfle yazın.<br>4. Arama butonuna tıklayın.|
|      **Test Verisi**       | Aratılacak Kelime: FroZEN Tops FOR kids |
|      **Beklenen Sonuç**    | Arama sonuçları sayfasında "Frozen Tops For Kids" ürünü listelenir.|
|      **Gerçekleşen Sonuç** |  |
|      **Durum**             |  |



