# Test Senaryoları: Sepet


## SEPET-001: Sepete ürün ekleme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış|
|     **Adımlar**          |1. "https://automationexercise.com/" sitesine gidin.<br>2. Ana sayfada bir ürün seçip "view product"a tıklayın.<br>3. Ürünün adedini "Quantity" kutucuğunun yanındaki yukarı&aşağı butonuna tıklayarak seçin.<br>4. "Add to cart" butonuna tıklayın.                        |
|     **Test Verisi**      | Ürün Adı: Blue Top<br>Quantity: 3                    |
|     **Beklenen Sonuç**   | Ürün sepete başarıyla eklenir, "Your product has been added to cart." mesajı görünür. |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |


## SEPET-002: Sepeti ziyaret etme ve onaylama

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış. |
|     **Adımlar**          |1. "https://automationexercise.com/"  sitesine gidin.<br>2. Üst menüden "Cart" butonuna tıklayın.<br>3. Sepetteyken "Proceed To Checkout" butonuna tıklayın.<br>4. Açılan "Checkout" mesajında "Login" butonuna tıklayın.<br>5. "Login to your account" formunu doldurun.<br>6. Geçerli kullanıcı bilgilerini girin.<br>7. "Login" butonuna tıklayın.      |
|     **Test Verisi**      | Kullanıcı e-postası:adminuser@wxwxw.com<br> Kullanıcı şifresi:                       |
|     **Beklenen Sonuç**   | Sepet başarıyla onaylanır.                       |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |


## SEPET-003: Sepetten ürün çıkarma

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.                       |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.|
|     **Test Verisi**      |                        |
|     **Beklenen Sonuç**   |                        |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |
