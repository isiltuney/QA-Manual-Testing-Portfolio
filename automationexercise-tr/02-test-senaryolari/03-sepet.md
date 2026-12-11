# Test Senaryoları: Sepet



## SEPET-001: Sepete ürün ekleme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış|
|     **Adımlar**          |1. "https://automationexercise.com/" sitesine gidin.<br>2. Ana sayfada bir ürün seçip "view product"a tıklayın.<br>3. Ürünlerin adedini "Quantity" kutucuğunun yanındaki yukarı&aşağı butonuna tıklayarak seçin.<br>4. "Add to cart" butonuna tıklayın.                        |
|     **Test Verisi**      | Ürün Adı: Blue Top<br>Quantity: 6<br>Ürün Adı: Sleeveless Dress <br>Quantity: 3                    |
|     **Beklenen Sonuç**   | Ürün sepete başarıyla eklenir, "Your product has been added to cart." mesajı görünür. |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |



## SEPET-002: Sepeti ziyaret etme ve onaylama

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı girişi yapmış. |
|     **Adımlar**          |1. "https://automationexercise.com/"  sitesine gidin.<br>2. SEPET-001'in adımlarını tekrarlayın.<br>3. Gelen "Your product has been added to cart." mesajında "View cart" butonuna tıklayın.<br>4. Sepetteyken "Proceed To Checkout" butonuna tıklayın.<br>5. Açılan "Checkout" mesajında "Login" butonuna tıklayın.<br>6. "Login to your account" formunu doldurun.<br>7. Geçerli kullanıcı bilgilerini girin.<br>8. "Login" butonuna tıklayın.<br>9. Açılan ana sayfanızda üst menüden "cart" butonuna tıklayın.<br>10. "Proceed To Checkout" butonuna tıklayın.<br>11. Açılan "Checkout" sayfasında, sayfanın en altına gelip "Place Order" butonuna tıklayın, siparişiniz onaylanmış olacak ve ödeme bilgileri sayfasına yönlendirecek burada bırakın.   |
|     **Test Verisi**      | Kullanıcı e-postası:adminuser@wxwxw.com<br> Kullanıcı şifresi: LQOsF.8692                       |
|     **Beklenen Sonuç**   | Sepet başarıyla onaylanır.                       |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |



## SEPET-03: Menüden "cart" butonu ile sepeti ziyaret etme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.                       |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.2. |
|     **Test Verisi**      |                        |
|     **Beklenen Sonuç**   |                        |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |



## SEPET-004: Sepetten ürün çıkarma 

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.                       |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.2. |
|     **Test Verisi**      |                        |
|     **Beklenen Sonuç**   |                        |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |



## SEPET-005: Sepeti tamamen boşaltma

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.                       |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.2- SEPET-001' in adımlarını tekrarlayın.|
|     **Test Verisi**      |                        |
|     **Beklenen Sonuç**   |                        |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |


