# BUG-001: KAYIT - "Mobile Number" alanına harf girildiğinde uyarı verilmiyor ve hesap oluşturuluyor

**İlgili test case:** KAYIT-005

## Ortam Bilgileri (Environment)
- **Cihaz / İşletim Sistemi:** Lenovo LOQ, Windows 11 26H2, 1920x1080
- **Tarayıcı / Uygulama Sürümü:** Brave 1.100.62 [bunu doğrula, aşağıdaki nota bak]
- **Test Ortamı:** Herkese açık demo site (https://automationexercise.com)
- **Test tarihi:** 19/12/2026

## Ön Koşullar (Preconditions)
- Site erişilebilir.
- Kullanılacak e-posta adresi sitede daha önce kayıt edilmemiş.

## Tekrarlama Adımları (Steps to Reproduce)
1. Tarayıcıda https://automationexercise.com adresi açılır.
2. Üst menüden "Signup / Login"e tıklanır.
3. "New User Signup!" bölümüne bir ad ve daha önce kullanılmamış bir e-posta (`testuserr11@example.com`) girilip "Signup"a tıklanır.
4. "Enter Account Information" ve "Address Information" formları doldurulur.
5. "Mobile Number" alanına harf yazılır (`xyzwh`).
6. "Create Account"a tıklanır.

## Beklenen Sonuç (Expected Result)
"Mobile Number" alanı harf girişini kabul etmemeli ya da hesap oluşturulmamalı ve kullanıcıya geçersiz telefon numarasını belirten bir uyarı gösterilmelidir.

## Gerçekleşen Sonuç (Actual Result)
Herhangi bir uyarı görünmedi. Hesap oluşturuldu ve "ACCOUNT CREATED!" sayfası ("Congratulations! Your new account has been successfully created!") gösterildi. Harflerden oluşan telefon numarası kabul edildi.

## Önem ve Öncelik (Severity / Priority)
- **Önem (Severity):** Minor, veri doğrulama eksikliği. Uygulama çökmüyor, ana akış çalışıyor, ama geçersiz veri kaydediliyor.
- **Öncelik (Priority):** Orta (önerilen), geçersiz telefon bilgisi sipariş ve iletişim süreçlerini ileride etkileyebilir.

## Ekler (Attachments)
- `screenshots/bug-001-1-form.png`: "Mobile Number" alanına harflerin yazılı olduğu form
- `screenshots/bug-001-2-hesap-olusturuldu.png`: "ACCOUNT CREATED!" sayfası
