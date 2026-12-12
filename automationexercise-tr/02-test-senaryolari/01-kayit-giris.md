# Test Senaryoları: Kayıt ve Giriş

**Site:** https://automationexercise.com (test pratiği için hazırlanmış demo site)<br>
**Tarih:** 2026-12-05<br>
**Tarayıcı:** Chrome 158.0.8127.108, FireFox 161.0.1<br>
**İşletim sistemi:** Windows 11 26H2

### KAYIT-001: Geçerli bilgilerle yeni kullanıcı kaydı oluşturma

| Alan | Değer |
|------|-------|
| **Ön koşul** | Site erişilebilir.<br>Kullanılacak e-posta adresi daha önce kayıt edilmemiş. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklatın.<br>3. "New User Signup!" bölümüne ad ve e-posta girin,"Signup" a tıklayın.<br>4. "Enter Account Information" formunda unvan seçin, şifre ve doğum tarihini girin.<br> 5. "Address Information" formunu doldurun.<br>6. "Create Account"a tıklatın.<br>7. "Continue"ya tıklatın.  |
| **Test verisi** | Ad: admin user<br>E-posta:randomuser@111.com<br>Şifre:random123<br>Doğum tarihi:11/12/2000<br>Adres bilgileri: kurgusal|
| **Beklenen sonuç** |3. adımdan sonra "Enter Account Information" formu açılır.<br>6. adımdan sonra "Account Created!" mesajı görünür.<br>7. adımdan sonra ana sayfa açılır ve üst menüde kullanıcının giriş yapmış olduğu görünür. |
| **Gerçek sonuç** | |
| **Durum** | |
