## Test Senaryoları : Ödeme

**Site:** https://automationexercise.com (test pratiği için hazırlanmış demo site)<br>
**Tarih:** 2026-16-12<br>
**Tarayıcı:** Chrome 158.0.8127.108, Firefox 161.0.1<br>
**İşletim sistemi:** Windows 11 26H2


## ODEME-001: Kullanıcı hesabındayken ödeme yapma

|           Öge            |          Değer          |
|--------------------------|-------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmış<br>Sepette 1 adet "Blue Top ürünü" var. |
|     **Adımlar**          |1.Ana sayfanızda üst menüden "Cart" butonuna tıklayın.<br>2. Açılan sepetinizde "Proceed To Checkout " butonuna tıklatın.<br>3. Açılan sayfada adress ve sipariş bilgileriniz görünecek kontrol ettikten sonra, sayfanın en altına inip "Place Order" butonuna tıklatın.<br>4.Açılan ödeme sayfasında kart bilgilerinizi girin ve "Pay and Confirm Order" butonuna tıklatın.<br> |
|     **Test Verisi**      | Name on card:Tester,<br> Card Number: 5555-5555-5555-55,<br> CVC: 322,<br> Expiration:12/2028  |
|     **Beklenen Sonuç**   | Sipariş başarılı bir şekilde onaylanır ve fatura görünür. |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |

## ODEME-002: Kullanıcı hesabındayken ödeme formunda kart bilgilerini boş bırakma 

|           Öge            |          Değer          |
|--------------------------|-------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmış<br>Sepette 1 adet "Blue Top ürünü" var. Kullanıcı ödeme sayfasına ulaşmış. |
|     **Adımlar**          | 1. Ödeme sayfasını açın.<br>2. "Name on Card", "Card Number", "CVC", "Expiraiton" alanlarının tamamını boş bırakın.<br>3. "Pay and Confirm Order" butonuna tıklayın.|
|     **Test Verisi**      | - |
|     **Beklenen Sonuç**   | Ödeme işlemi gerçekleştirmemeli. Zorunlu alanların dolurulması gerektiği kullanıcıya bildirilmelidir. |
|     **Gerçekleşen Sonuç**|          |
|     **Durum**            |          |

## ODEME-003: Kullanıcı hesabına giriş  yapmadan ödeme yapmaya çalışma

|           Öge            |          Değer          |
|--------------------------|-------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış<br>Sepette 1 adet "Blue Top ürünü" var. |
|     **Adımlar**          | 1. Ana sayfanın üst menüsünden "Cart" butonuna tıklayın.<br>2. Açılan sepet sayfasında "Proceed To Checkout" butonuna tıklayın.<br>3. Açılan sayfada kullanıcıdan giriş yapması ve kayıt olması istenirse bölümü kontrol edin.<br>4. Kullanıcı hesabına giriş yapmadan checkout işlemine devam etmeyi deneyin.| 
|     **Test Verisi**      | - |
|     **Beklenen Sonuç**   | Kullanıcı ödeme sayfasına yönlendirilmemeli.Register /Login sayfasına yönlendirilmeli ve giriş yapmadan ödeme işlemini gerçekleştirememlidir. |
|     **Gerçekleşen Sonuç**|          |
|     **Durum**            |          |


