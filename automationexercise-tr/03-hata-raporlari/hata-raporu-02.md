# BUG-002: SEPET - Ürün miktarına 0 girildiğinde ürün 0 adetle sepete ekleniyor ve başarı mesajı gösteriliyor

**İlgili test case:** SEPET-010

## Ortam Bilgileri (Environment)
- **Cihaz / İşletim Sistemi:** Lenovo LOQ, Windows 11 26H2, 1920x1080
- **Tarayıcı / Uygulama Sürümü:** Brave 1.100.67 (64 bit)
- **Test Ortamı:** Herkese açık demo site (https://automationexercise.com)
- **Test tarihi:** 19/12/2026

## Ön Koşullar (Preconditions)
- Site erişilebilir.
- Kullanıcı giriş yapmamış.
- Sepet boş.

## Tekrarlama Adımları (Steps to Reproduce)
1. Tarayıcıda https://automationexercise.com adresi açılır.
2. Ana sayfada Blue Top ürünü için "View Product"a tıklanır.
3. "Quantity" kutusundaki değer silinip yerine `0` yazılır.
4. "Add to cart"a tıklanır.
5. Açılan pencerede "View Cart"a tıklanır (ya da üst menüden "Cart"a tıklanır).

## Beklenen Sonuç (Expected Result)
Ürün 0 adetle sepete eklenmemeli ve kullanıcıya geçerli bir miktar girmesi gerektiğini belirten bir uyarı gösterilmelidir. Sepette 0 adetli bir ürün satırı oluşmamalıdır.

## Gerçekleşen Sonuç (Actual Result)
- 4. adımdan sonra "Added! Your product has been added to cart." penceresi gösterildi, herhangi bir uyarı çıkmadı.
- Sepet sayfasında Blue Top satırı **Quantity: 0** ve **Total: Rs. 0** olarak listelendi.
- Sepet sayfasında "Proceed To Checkout" düğmesi kullanılabilir durumda göründü.

## Önem ve Öncelik (Severity / Priority)
- **Önem (Severity):** Major, geçersiz bir satır (0 adet) sepete giriyor ve kullanıcıya yanıltıcı bir başarı mesajı gösteriliyor. Kullanıcı bu sepetle ödemeye devam edebiliyorsa etkisi artar (aşağıdaki nota bak). Ödeme akışı bu satırı engelliyorsa Minor'a düşer.
- **Öncelik (Priority):** Orta

## Ekler (Attachments)
<img width="823" height="505,5" alt="image" src="https://github.com/user-attachments/assets/3b19fbdf-f286-4477-bbd2-f7756c41ff1b" /><br>
<img width="828,5" height="508,5" alt="image" src="https://github.com/user-attachments/assets/74b49e3c-1009-4282-8c18-9f75d34325e3" />


