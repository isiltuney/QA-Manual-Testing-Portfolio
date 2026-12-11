# Test Senaryoları: Ürün Arama


## ARAMA-001: Sitede olan bir ürün adıyla aratma 

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------|
|      **Ön Koşul**          | Site erişilebilir.<br>Kullanıcı giriş yapmamış.                 |
|      **Adımlar**           |  1. "https://automationexercise.com/" sitesini açın.<br>2. Üst menüden "Products"a tıklatın.<br>3. Arama tutucusuna sitede olan bir ürün adı yazın.<br>4. Arama butonuna tıklatın.  |
|      **Test Verisi**       | Arama Kelimesi: Blue Top            |
|      **Beklenen Sonuç**    | Arama sonuçları sayfasında "Blue Top" ürünü listelenir. |
|      **Gerçekleşen Sonuç** |                            |
|      **Durum**             |                            |


## ARAMA-002: Sitede olmayan bir ürün/kelimeyi aratma

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------------------|
|      **Ön Koşul**          | Site erişilebilir.<br>Kullanıcı giriş yapmamış.                 |
|      **Adımlar**           | 1. "https://automationexercise.com/" sitesini açın.<br>2. Üst menüden "Products"a tıklatın.<br>3. Arama tutucusuna sitede olmayan bir ürün adı yazın.<br>4. Arama  butonuna tıklayın. |
|      **Test Verisi**       | Arama Kelimesi: random(sitede olmamasına dikkat edin)
|      **Beklenen Sonuç**    | Arama sonuçları sayfasında "Aradığınız ürün bulunamadı" yazısı görülmelidir. |
|      **Gerçekleşen Sonuç** |
|      **Durum**             |


## ARAMA-003: Giriş yapılmış kullanıcıyla aratma

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------|
|      **Ön Koşul**          | Site erişilebilir olmalı.<br>Kullanıcı hesabının ana sayfasında olmalı. |
|      **Adımlar**           | 1. "https://automationexercise.com/" sitesini açın.<br>2. Üst menüden "Signin/Signup" a tıklatın.<br>3. Geçerli kullanıcı adınızı ve şifrenizi girin.<br>4. "Signup" butonuna tıklatın.<br>4.Açılan ana sayfanızda üst menüden "Products"a tıklatın.<br>5. Arama tutucusuna sitede olan bir ürün adı yazın.<br>6. Arama butonuna tıklayın.|
|      **Test Verisi**       | Arama kelimesi: |
|      **Beklenen Sonuç**    | Arama sonuçları sayfasında "" ürünü listelenir.|
|      **Gerçekleşen Sonuç** |
|      **Durum**             |


## ARAMA-004: Arama tutucuyu boş bırakarak aratma

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------|
|      **Ön Koşul**          |
|      **Adımlar**           |
|      **Test Verisi**       |
|      **Beklenen Sonuç**    |
|      **Gerçekleşen Sonuç** |
|      **Durum**             |


## ARAMA-005: Küçük/Büyük harf ile aratmanın aynı sonucu verdiğini doğrulama

|         Alan               |                     Değer                           |
|----------------------------|-----------------------------------------------------|
|      **Ön Koşul**          |
|      **Adımlar**           |
|      **Test Verisi**       |
|      **Beklenen Sonuç**    |
|      **Gerçekleşen Sonuç** |
|      **Durum**             |



