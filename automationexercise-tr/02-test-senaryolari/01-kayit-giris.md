# Test Senaryoları: Kayıt ve Giriş

**Site:** https://automationexercise.com (test pratiği için hazırlanmış demo site)<br>
**Tarih:** 2026-12-08<br>
**Tarayıcı:** Chrome 158.0.8127.108, FireFox 161.0.1<br>
**İşletim sistemi:** Windows 11 26H2

### KAYIT-001: Geçerli bilgilerle yeni kullanıcı kaydı oluşturma

| Alan | Değer |
|------|-------|
| **Ön koşul** | Site erişilebilir.<br>Kullanılacak e-posta adresi daha önce kayıt edilmemiş. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklatın.<br>3. "New User Signup!" bölümüne ad ve e-posta girin,"Signup" a tıklayın.<br>4. "Enter Account Information" formunda unvan seçin, şifre ve doğum tarihini girin.<br> 5. "Address Information" formunu doldurun.<br>6. "Create Account"a tıklatın.<br>7. "Continue"ya tıklatın.  |
| **Test verisi** | **Veri1(Brave):** <br> Ad: test_user11<br>E-posta:testuserr11@example.com<br>Şifre:Tester.2345<br>Doğum tarihi:11(gün)/12(ay)/2000(yıl)<br>Adres bilgileri:<br>First name: Test<br>Last name:User<br>Company:Techie<br>Adress: Northern Unknow Street <br>Adress 2: Unit 13 <br>Country: Australia <br>State: Queensland <br>City: Brisbane<br>Zipcode: 4000 <br>Mobile Number: 4444 444 444 <br> **Veri2(Firefox):** <br> Ad: test_user123<br>E-posta:testuser123@example.com<br>Şifre:Tester.6789<br>Doğum tarihi:25(gün)/12(ay)/1999(yıl)<br>Adres bilgileri:<br>First name: Mercy <br>Last name: Luvi<br>Company:Techlife<br>Address: West WonderLand Street<br>Adress 2: Wonderland/14 <br>Country: Canada <br>State: Alberta<br>City: Banff<br>Zipcode:  T1L <br>Mobile Number: 5555 555 55 5<br> |
| **Beklenen sonuç** | 3. adımdan sonra "Enter Account Information" formu açılır.<br> 6. adımdan sonra "Account Created!" mesajı görünür. <br>7. adımdan sonra ana sayfa açılır ve üst menüde kullanıcının giriş yapmış olduğu görünür. |
| **Gerçek sonuç** | Kullanıcı giriş yapmış bir şekilde ana sayfasına yönlendirildi.<br><img width="438" height="500" alt="image" src="https://github.com/user-attachments/assets/b61d7fa3-3935-4ef8-9d8a-862974d66b47" /> |
| **Durum** | Başarılı |

### KAYIT-002: Daha önce kayıtlı bir e-postayla kayıt olmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>KAYIT-001'de oluşturulan hesap mevcut. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "New User Signup!" bölümüne ad ve KAYIT-001'de kullanılan e-postayı girin.<br>4. "Signup"a tıklayın. |
| **Test verisi** | Kullanıcı adı: renovation KAYTI-001 'deki e-posta. |
| **Beklenen sonuç** | "Enter Account Information" formuna geçilmez.<br>E-postanın zaten kayıtlı olduğunu belirten bir hata mesajı görünür (mesajın metnini gerçek sonuca yazın). |
| **Gerçek sonuç** | Email Address already exist!<br>     <br><img width="456" height="427,5" alt="image" src="https://github.com/user-attachments/assets/8613c6e2-17e7-4c87-8a75-4bc0381b489f" />|
| **Durum** | Başarılı |

### KAYIT-003: Zorunlu alan boş bırakılarak hesap oluşturmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>Kullanılacak e-posta adresi sitede daha önce kayıt edilmemiş. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "New User Signup!" bölümüne yeni bir ad ve yeni bir e-posta girin, "Signup"a tıklayın.<br>4. "Enter Account Information" ve "Address Information" formlarını, test verisindeki alanı boş bırakarak doldurun.<br>5. "Create Account"a tıklayın.<br>6. Her veri satırı için yeni bir e-postayla 1-5. adımları tekrarlayın. |
| **Test verisi** | Veri 1: Şifre boş, diğer alanlar dolu<br>Veri 2: Ad (First name) boş, diğer alanlar dolu<br>Veri 3: Address boş, diğer alanlar dolu<br>Veri 4: Mobile Number boş, diğer alanlar dolu<br>E-postalar: testuserr111@example.com, testuserr112@example.com,...|
| **Beklenen sonuç** | Her veri için hesap oluşturulmaz.<br>Kullanıcıya boş bırakılan alanı gösteren bir uyarı görünür. |
| **Gerçek sonuç** | 1. Veri için : Password satırı uyarısı: "Lütfen bu alanı doldurun."<br>    <br><img width="451" height="498,5" alt="image" src="https://github.com/user-attachments/assets/2c8551b8-0990-42da-9324-7cdf46ddf329" /><br>     <br>2.Veri için : First name * satırı uyarısı: "Lütfen bu alanı doldurun."<br>      <br><img width="453" height="498,5" alt="image" src="https://github.com/user-attachments/assets/a6b165b0-ad4f-40ce-b817-dcd1d4038f8a" /><br>    <br>3. Veri için : Adress* satırı uyarısı: "Lütfen bu alanı doldurun."<br>    <br><img width="453,5" height="496" alt="image" src="https://github.com/user-attachments/assets/c873db9d-1fc2-4a1c-9721-ae55c25dd013" /><br>   <br>4. Veri için : Mobile Number* satırı uyarısı: "Lütfen bu alanı doldurun."<br>   <br><img width="458,5" height="500,5" alt="image" src="https://github.com/user-attachments/assets/594615af-ef6a-40a5-93cc-38f8cd689dac" />|
| **Durum** | Başarılı |


### KAYIT-004: Geçersiz biçimde e-postayla kaydı başlatmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "New User Signup!" bölümüne ad ve `@` işareti olmayan bir e-posta girin.<br>4. "Signup"a tıklayın. |
| **Test verisi** | Ad: test_user11<br>E-posta: testuserr11.example.com |
| **Beklenen sonuç** | "Enter Account Information" formuna geçilmez.<br>E-posta biçiminin geçersiz olduğunu belirten bir uyarı görünür. |
| **Gerçek sonuç** | Lütfen e-posta adresine bir "@" işareti ekleyin. "testuserr11.example.com" adresinde "@" eksik.<br>   <br><img width="453,5" height="490" alt="image" src="https://github.com/user-attachments/assets/3cd62919-e90e-426c-b12b-5e59d99a70b8" />|
| **Durum** | Başarılı |

### KAYIT-005: Telefon alanına harf girmeyi deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir.<br>Kullanılacak e-posta adresi sitede daha önce kayıt edilmemiş. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "New User Signup!" bölümüne yeni ad ve yeni bir e-posta girin, "Signup"a tıklayın.<br>4. Formları doldurun, "Mobile Number" alanına harf yazın.<br>5. "Create Account"a tıklayın. |
| **Test verisi** |Kullanıcı adı ve Formların verisini siz belirleyin (e-posta ve telefon numarası hariç).<br> E-posta: randomtest2@example.com<br>Mobile Number: xyzwh |
| **Beklenen sonuç** | Telefon alanı harf girişini kabul etmez ya da hesap oluşturulmaz ve bir uyarı görünür. |
| **Gerçek sonuç** |Hesabı oluşturdu.<br> <img width="453,5" height="491" alt="image" src="https://github.com/user-attachments/assets/b4d1c80d-9bc5-4d55-88bb-8fd2fa1ad51b" />|
| **Durum** | Başarısız |



### GIRIS-001: Geçerli bilgilerle giriş yapma

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>KAYIT-001'de oluşturulan hesap mevcut.<br>Kullanıcı giriş yapmamış. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne e-posta ve şifreyi girin.<br>4. "Login"e tıklayın. |
| **Test verisi** | E-posta: testuserr11@example.com<br>Şifre: [KAYIT-001'de belirlenen test şifresi] |
| **Beklenen sonuç** | Ana sayfa açılır.<br>Üst menüde kullanıcının giriş yapmış olduğu görünür. |
| **Gerçek sonuç** | Kullanıcı ana sayfasına yönlendirildi.<br>     <br><img width="463,5" height="497,5" alt="image" src="https://github.com/user-attachments/assets/f48588e5-6954-45a5-8656-f3ece13eb43f" />|
| **Durum** | Başarılı |

### GIRIS-002: Hatalı şifreyle giriş yapmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>KAYIT-001'de oluşturulan hesap mevcut.<br>Kullanıcı giriş yapmamış. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne doğru e-postayı ve yanlış şifreyi girin.<br>4. "Login"e tıklayın. |
| **Test verisi** | E-posta:testuserr11@example.com <br>Şifre: yanliss_sifre_789 |
| **Beklenen sonuç** | Giriş yapılmaz.<br>Bilgilerin hatalı olduğunu belirten bir mesaj görünür. |
| **Gerçek sonuç** | Your email or password is incorrect!<br>   <br><img width="462,5" height="497,5" alt="image" src="https://github.com/user-attachments/assets/348d3f9b-73d1-4bd8-b9d2-426cd8fa7ba4" />|
| **Durum** | Başarılı |

### GIRIS-003: Kayıtlı olmayan e-postayla giriş yapmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>Kullanılacak e-posta adresi sitede kayıtlı değil. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne kayıtlı olmayan bir e-posta ve herhangi bir şifre girin.<br>4. "Login"e tıklayın. |
| **Test verisi** | E-posta: kayitsiz.test1@example.com<br>Şifre: herhangi bir şifre |
| **Beklenen sonuç** | Giriş yapılmaz.<br>GIRIS-002'deki ile aynı türde, hesabın var olup olmadığını açık etmeyen genel bir hata mesajı görünür. |
| **Gerçek sonuç** | Your email or password is incorrect!<br>     <br><img width="466" height="498,5" alt="image" src="https://github.com/user-attachments/assets/23d1b887-406a-4e56-990e-9f16fd3c48c4" />|
| **Durum** | Başarılı  |

### GIRIS-004: Boş alanlarla giriş yapmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir.<br>Kullanıcı giriş yapmamış. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne test verisindeki değerleri girin.<br>4. "Login"e tıklayın.<br>5. Her veri satırı için 3-4. adımları tekrarlayın. |
| **Test verisi** | Veri 1: E-posta boş, şifre dolu<br>Veri 2: E-posta dolu, şifre boş<br>Veri 3: E-posta ve şifre boş(Dolu alanlar KAYIT-001 deki bilgilerle doldurulacak) |
| **Beklenen sonuç** | Her veri için giriş yapılmaz.<br>Boş alanı gösteren bir uyarı görünür (tarayıcı ya da site uyarısı, hangisi olduğunu gerçek sonuca yazın). |
| **Gerçek sonuç** | 1. Veri için: Email Address satırı uyarısı: "Lütfen bu alanı doldurun."<br>  <br><img width="463,5" height="493,5" alt="image" src="https://github.com/user-attachments/assets/35e0e84c-a975-41ba-bc4c-d22cd10647aa" /><br>2. Veri için: Password satırı uyarısı: "Lütfen bu alanı doldurun."<br>   <br><img width="465" height="498" alt="image" src="https://github.com/user-attachments/assets/cdcebb2c-9cb3-430c-8cf0-3571f7e6e891" /><br>3. Veri için :<br> <img width="461" height="461" alt="image" src="https://github.com/user-attachments/assets/6cd0c294-7bb6-4a36-a008-94a38d29f9ca" />|
| **Durum** | Başarılı |

### GIRIS-005: Geçersiz biçimde e-postayla giriş yapmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir.<br>Kullanıcı giriş yapmamış. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne `@` işareti olmayan bir e-posta ve herhangi bir şifre girin.<br>4. "Login"e tıklayın. |
| **Test verisi** | E-posta: random0.example.com<br>Şifre: herhangi-bir-sifre |
| **Beklenen sonuç** | Giriş yapılmaz.<br>E-posta biçiminin geçersiz olduğunu belirten bir uyarı görünür. |
| **Gerçek sonuç** | Lütfen e-posta adresinde bir "@" işareti ekleyin."random0.example.com" adresinde "@" eksik.<br>    <br><img width="463" height="505" alt="image" src="https://github.com/user-attachments/assets/bae067b0-9c33-4e6d-aead-9e378ded978d" />|
| **Durum** | Başarılı |

### GIRIS-006: Çıkış yapma

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir.<br>KAYIT-001'de oluşturulan hesapla giriş yapılmış. |
| **Adımlar** | 1. Üst menüden "Logout"a tıklayın. |
| **Test verisi** | - |
| **Beklenen sonuç** | Kullanıcı giriş sayfasına yönlendirilir.<br>Üst menüde "Signup / Login" yeniden görünür. |
| **Gerçek sonuç** | https://github.com/user-attachments/assets/496e3201-4fd8-4300-ab19-819bd8b8b7d6 |
| **Durum** | Başarılı |

