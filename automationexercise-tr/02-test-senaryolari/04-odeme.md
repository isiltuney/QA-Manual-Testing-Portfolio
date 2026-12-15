## Test Senaryoları : Ödeme

**Site:** https://automationexercise.com (test pratiği için hazırlanmış demo site)<br>
**Tarih:** 2026-12-05<br>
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
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmış<br>Sepette 1 adet "Blue Top ürünü" var."Proceed To Checkout" butonuna tıklanmış ve ödeme sayfasına gidilmiş. |
|     **Adımlar**          | 1.Ödeme sayfasındayken "Name on Card", "card Number", "CVC", "Expiration" tutucularının hepsini boş bırakıp, "Pay and Confirm Order" butonuna tıklayın.
|     **Test Verisi**      | - |
|     **Beklenen Sonuç**   | Doldurulmayan her alan için "Lütfen bu alanı doldurun" mesajı verir. |
|     **Gerçekleşen Sonuç**|          |
|     **Durum**            |          |

## ODEME-003: Kullanıcı giriş yapmamışken ödeme yapma

## ODEME-004: Kullanıcı girişi yapmadan ödeme formunda kart bilgilerini boş bırakma 

## ODEME-005: Kullanıcı giriş yapmışken ödeme formunda kart bilgileri tutucularının testi

