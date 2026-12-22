# Test Senaryoları : Ödeme

**Site:** https://automationexercise.com (test pratiği için hazırlanmış demo site)<br>
**Tarih:** 2026-12-16<br>
**Tarayıcı:** Chrome 158.0.8127.108, Firefox 161.0.1<br>
**İşletim sistemi:** Windows 11 26H2


## ODEME-001: Kullanıcı hesabındayken ödeme yapma

|           Öge            |          Değer          |
|--------------------------|-------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmış<br>Sepette 1 adet "Blue Top ürünü" var. |
|     **Adımlar**          |1.Ana sayfanızda üst menüden "Cart" butonuna tıklayın.<br>2. Açılan sepetinizde "Proceed To Checkout " butonuna tıklayın.<br>3. Açılan sayfada adres ve sipariş bilgileriniz görünecek kontrol ettikten sonra, sayfanın en altına inip "Place Order" butonuna tıklayın.<br>4.Açılan ödeme sayfasında kart bilgilerinizi girin ve "Pay and Confirm Order" butonuna tıklayın. |
|     **Test Verisi**      | Name on card:Tester,<br> Card Number: 5555-5555-5555-55,<br> CVC: 322,<br> Expiration:12/2028  |
|     **Beklenen Sonuç**   | Sipariş başarılı bir şekilde onaylanır ve fatura görünür. |
|     **Gerçekleşen Sonuç**| <img width="726" height="525" alt="image" src="https://github.com/user-attachments/assets/6ce0d80b-f5de-433a-abd1-5c311a85f744" />|
|     **Durum**            | Başarılı |

## ODEME-002: Kullanıcı hesabındayken ödeme formunda kart bilgilerini boş bırakma 

|           Öge            |          Değer          |
|--------------------------|-------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmış<br>Sepette 1 adet "Blue Top ürünü" var. Kullanıcı ödeme sayfasına ulaşmış. |
|     **Adımlar**          | 1. Ödeme sayfasını açın.<br>2. "Name on Card", "Card Number", "CVC", "Expiration" alanlarının tamamını boş bırakın.<br>3. "Pay and Confirm Order" butonuna tıklayın.|
|     **Test Verisi**      | - |
|     **Beklenen Sonuç**   | Ödeme işlemi gerçekleştirmemeli. Zorunlu alanların dolurulması gerektiği kullanıcıya bildirilmelidir. |
|     **Gerçekleşen Sonuç**|  <img width="728,5" height="507,5" alt="image" src="https://github.com/user-attachments/assets/93e5c46c-242c-4462-ac2f-ea24da53e66a" />|
|     **Durum**            |  Başarılı  |

## ODEME-003: Kullanıcı hesabına giriş  yapmadan ödeme yapmaya çalışma

|           Öge            |          Değer          |
|--------------------------|-------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış<br>Sepette 1 adet "Blue Top ürünü" var. |
|     **Adımlar**          | 1. Ana sayfanın üst menüsünden "Cart" butonuna tıklayın.<br>2. Açılan sepet sayfasında "Proceed To Checkout" butonuna tıklayın.<br>3. Açılan sayfada kullanıcıdan giriş yapması ve kayıt olması istenirse bölümü kontrol edin.<br>4. Kullanıcı hesabına giriş yapmadan checkout işlemine devam etmeyi deneyin.| 
|     **Test Verisi**      | - |
|     **Beklenen Sonuç**   | Kullanıcı ödeme sayfasına yönlendirilmemeli.Register /Login sayfasına yönlendirilmeli ve giriş yapmadan ödeme işlemini gerçekleştirememelidir. |
|     **Gerçekleşen Sonuç**| <img width="830" height="508" alt="image" src="https://github.com/user-attachments/assets/e5a517b4-c87a-4b50-9ae8-40dda99bde65" />|
|     **Durum**            | Başarılı |


