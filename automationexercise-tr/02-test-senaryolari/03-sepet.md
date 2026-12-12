# Test Senaryoları: Sepet

**Site:** https://automationexercise.com (test pratiği için hazırlanmış demo site)<br>
**Tarih:** 2026-12-05<br>
**Tarayıcı:** Chrome 158.0.8127.108, Firefox 161.0.1<br>
**İşletim sistemi:** Windows 11 26H2

> Fiyatlar test sırasında sitede görülen değerlerdir ve değişebilir.

---

<br>                                          <br>


## SEPET-001: Sepete ürün ekleme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış<br>Sepet boş. |
|     **Adımlar**          |1. "https://automationexercise.com/" sitesine gidin.<br>2. Ana sayfada "Blue Top" ürününün "View Product" bağlantısına tıklayın.<br>3. Ürünün adedini "Quantity" kutucuğunun yanındaki yukarı oka 2 kez tıklayarak 3 yapın.<br>4. "Add to cart" butonuna tıklayın.                        |
|     **Test Verisi**      | Ürün Adı: Blue Top<br>Quantity: 3 |
|     **Beklenen Sonuç**   | 4. adımdan sonra, "Your product has been added to cart." mesajı görünür. |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |

<br>                                          <br>

## SEPET-002: Sepet içeriğini ve toplam tutarı görüntüleme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.<br>Sepette Blue Top ürünü 3 adet var (Hazırlık: ürün sayfasında miktarı 3 yapıp "Add to cart"a tıklayın.). |
|     **Adımlar**          |1. "https://automationexercise.com/" sitesine gidin.<br>2. Üst menüden "Cart"a tıklayın.<br>3. Sepet tablosundaki ürün adını, birim fiyatı, miktarı ve toplam tutarı kontrol edin.   |
|     **Test Verisi**      |  Ürün: Blue Top<br>Birim fiyat: Rs. 500<br>Miktar: 3          |
|     **Beklenen Sonuç**   | Sepette Blue Top görünür, birim fiyat Rs. 500, miktat 3, toplam Rs. 1500'dir (500 x 3). |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |


<br>                                          <br>


## SEPET-03: Boş sepeti menüden ziyaret etme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.<br>Sepet boş. |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.<br>2. Üst menüden "Cart"a tıklayın. |
|     **Test Verisi**      |      -                  |
|     **Beklenen Sonuç**   | Sepet sayfası hata vermeden açılır, listelenen ürün yoktur ve sepeti boş olduğunu söyleyen bir mesaj görünür. |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |

<br>                                          <br>



## SEPET-004: Sepetten bir ürünü çıkarma

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.<br>Sepette Blue Top(1 adet) ve Sleevess Dress (1 adet) var.|
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.<br>2. Üst menüden "Cart"a tıklayın.<br>3. Blue Top ürünün satırının sonundaki çarpı (X) simgesine tıklayın.|
|     **Test Verisi**      | Çıkarılacak ürün: Blue Top (1 adet)        |
|     **Beklenen Sonuç**   |  Blue Top sepetten kalkar, Sleeveless Dress sepette kalır ve toplam tutar güncellenir.|
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |


<br>                                          <br>



## SEPET-005: Sepeti tamamen boşaltma

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.<br>Sepette yalnızca Sleeveless Dress(1 adet) ürünü var.                       |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.<br>2. Sleeveless Dress  satırındaki çarpı (X) simgesine tıklayın.<br>3.Çıkan mesajdaki "here" bağlantısına tıklayın.<br>4.Açılan sayfanın adres çubuğundaki URL' yi not edin.             |
|     **Test Verisi**      | -                       |
|     **Beklenen Sonuç**   | 2. adımdan sonra sepetin boş olduğunu söyleyen mesaj görünür.<br>3. adımdan sonra kullanıcı bir ürün sayfasına yönlendirilir (URL 'yi gerçek sonuca yaz). |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |


<br>                                          <br>


## SEPET-006: Aynı ürünü iki kez sepete ekleme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.<br>Sepet boş. |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.<br>2."Add to cart"a tıklayın, açılan pencerede "Continue Shopping"e tıklayın.<br>2. Aynı ürün için tekrar "Add to cart"a tıklayın.<br>3. "View Cart"a tıklayın. |
|     **Test Verisi**      |  Ürün: Blue Top, 2 kez eklenir.  |
|     **Beklenen Sonuç**   | Sepettek Blue Top tek satırda görünür ve miktar 2'dir (ya da toplam 2 adet olacak şekilde gösterilir).<br>Toplam tutar Rs. 1000'dir.                       |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |

<br>                                          <br>



## SEPET-007: İki farklı ürünü ekleme ve toplamı kontrol etme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.<br>Sepet boş. |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.<br>2. Ana sayfada Blue Top için "Add to cart"a, sonra "Continue Shopping"e tıklayın.<br>3.Sleeveless Dress için "Add to cart" a tıklayın.<br>4. "View Cart" a tıklayın.<br>5. Her satırın tutarını ve genel toplamı kontrol edin. |
|     **Test Verisi**      | Blue Top (Rs. 500, 1 adet), Sleeveless Dress (Rs. 1000, 1 adet)  |
|     **Beklenen Sonuç**   | Sepette iki ürün ayrı satırlarda görünür.<br>Her satırın tutarı doğrudur.<br>Genel toplam Rs. 1500' dür.  |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |

<br>                                          <br>



## SEPET-008: Giriş yapmamış kullanıcı ödeme sayfasına geçemez

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.<br>Sepette Blue Top (1 adet) var. |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.<br>2. Üst menüden "Cart"a tıklayın.<br>3. "Proceed To Checkout"a tıklayın. |
|     **Test Verisi**      | -                     |
|     **Beklenen Sonuç**   | Ödeme sayfası açılmaz.<br>Kullanıcıdan giriş yapması ya da kayıt olması istenir (Register / Login account to proceed on checkout.).                       |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |

<br>                                          <br>


## SEPET-009: Giriş yapmış kullanıcı ödeme sayfasına geçer

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>KAYIT-001'de oluşturulan test hesabı mevcut ve kullanıcı giriş yapmış.<br>Sepette Blue Top (1 adet) var.|
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.<br>2. Üst menüden "Cart"a tıklayın.<br>3. "Proceed To Checkout"a tıklayın.                 |
|     **Test Verisi**      |  Hesap: [KAYIT-001'de oluşturulan test hesabı]                      |
|     **Beklenen Sonuç**   |  Checkout sayfası açılır.<br>Teslimat ve fatura adresi ile sipariş özeti (ürün, miktar, toplam) görünür.<br>Sipariş özetindeki tutar sepet ile aynıdır. |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |

<br>                                          <br>


## SEPET-010: Ürün miktarına 0 (sıfır) girme

|         Öge              |       Değer            |
|--------------------------|------------------------|
|     **Ön Koşul**         | Site erişilebilir.<br>Kullanıcı giriş yapmamış.<br>Sepet boş. |
|     **Adımlar**          | 1. "https://automationexercise.com/" sitesine gidin.<br>1. Ana sayfada Blue Top için "View Product"a tıklayın.<br>3. "Quantity" kutusundaki değeri silin, yerine 0 yazın.<br>4. "Add to cart"a tıklayın.>br>5. Üst menüden "Cart"a tıklayın.       |
|     **Test Verisi**      |  Miktar: 0 (sıfır)                      |
|     **Beklenen Sonuç**   |  Ürün 0 (sıfır) adetle sepete eklenmez (uyarı verilir ya da adet en az 1 olur).<br>Sepette adedi 0 (sıfır) olarak görünecek bir ürün satırı oluşmaz.                      |
|     **Gerçekleşen Sonuç**|                        |
|     **Durum**            |                        |


