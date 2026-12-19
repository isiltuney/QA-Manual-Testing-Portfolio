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
| **Test verisi** | Ad: test_user11<br>E-posta:testuserr11@example.com<br>Şifre:Tester.2345<br>Doğum tarihi:11(gün)/12(ay)/2000(yıl)<br>Adres bilgileri:<br>First name: Test<br>Last name:User<br>Company:Techie<br>Adress: Northern Unknow Street <br>Adress 2: Unit 13 <br>Country: Australia <br> State: Queensland <br>City: Brisbane <br>Zipcode: 4000 <br>Mobile Number: 4444 444 444 <br> |
| **Beklenen sonuç** |3. adımdan sonra "Enter Account Information" formu açılır.<br>6. adımdan sonra "Account Created!" mesajı görünür.<br>7. adımdan sonra ana sayfa açılır ve üst menüde kullanıcının giriş yapmış olduğu görünür. |
| **Gerçek sonuç** | |
| **Durum** | |

### KAYIT-002: Daha önce kayıtlı bir e-postayla kayıt olmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>KAYIT-001'de oluşturulan hesap mevcut. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "New User Signup!" bölümüne ad ve KAYIT-001'de kullanılan e-postayı girin.<br>4. "Signup"a tıklayın. |
| **Test verisi** | KAYTI-001 'deki kullanıcı adı ve e-posta. |
| **Beklenen sonuç** | "Enter Account Information" formuna geçilmez.<br>E-postanın zaten kayıtlı olduğunu belirten bir hata mesajı görünür (mesajın metnini gerçek sonuca yazın). |
| **Gerçek sonuç** | |
| **Durum** | |

### KAYIT-003: Zorunlu alan boş bırakılarak hesap oluşturmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>Kullanılacak e-posta adresi sitede daha önce kayıt edilmemiş. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "New User Signup!" bölümüne ad ve yeni bir e-posta girin, "Signup"a tıklayın.<br>4. "Enter Account Information" ve "Address Information" formlarını, test verisindeki alanı boş bırakarak doldurun.<br>5. "Create Account"a tıklayın.<br>6. Her veri satırı için yeni bir e-postayla 1-5. adımları tekrarlayın. |
| **Test verisi** | Veri 1: Şifre boş, diğer alanlar dolu<br>Veri 2: Ad (First name) boş, diğer alanlar dolu<br>Veri 3: Address boş, diğer alanlar dolu<br>Veri 4: Mobile Number boş, diğer alanlar dolu<br>(Formda zorunlu olmayan bir alan çıkarsa o veriyi listeden çıkarın.)<br>E-postalar: testuserr11@example.com
, testuserr112@example.com, ... |
| **Beklenen sonuç** | Her veri için hesap oluşturulmaz.<br>Kullanıcıya boş bırakılan alanı gösteren bir uyarı görünür. |
| **Gerçek sonuç** | |
| **Durum** | |


### KAYIT-004: Geçersiz biçimde e-postayla kaydı başlatmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "New User Signup!" bölümüne ad ve `@` işareti olmayan bir e-posta girin.<br>4. "Signup"a tıklayın. |
| **Test verisi** | Ad: test_user11<br>E-posta: testuserr11.example.com |
| **Beklenen sonuç** | "Enter Account Information" formuna geçilmez.<br>E-posta biçiminin geçersiz olduğunu belirten bir uyarı görünür (tarayıcı ya da site uyarısı, hangisi olduğunu gerçek sonuca yazın). |
| **Gerçek sonuç** | |
| **Durum** | |

### KAYIT-005: Telefon alanına harf girmeyi deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir.<br>Kullanılacak e-posta adresi sitede daha önce kayıt edilmemiş. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "New User Signup!" bölümüne ad ve yeni bir e-posta girin, "Signup"a tıklayın.<br>4. Formları doldurun, "Mobile Number" alanına harf yazın.<br>5. "Create Account"a tıklayın. |
| **Test verisi** | E-posta: testuserr11@example.com<br>Mobile Number: xyzwh |
| **Beklenen sonuç** | Telefon alanı harf girişini kabul etmez ya da hesap oluşturulmaz ve bir uyarı görünür. |
| **Gerçek sonuç** | |
| **Durum** | |



### GIRIS-001: Geçerli bilgilerle giriş yapma

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>KAYIT-001'de oluşturulan hesap mevcut.<br>Kullanıcı giriş yapmamış. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne e-posta ve şifreyi girin.<br>4. "Login"e tıklayın. |
| **Test verisi** | E-posta: testuserr11@example.com<br>Şifre: [KAYIT-001'de belirlenen test şifresi] |
| **Beklenen sonuç** | Ana sayfa açılır.<br>Üst menüde kullanıcının giriş yapmış olduğu görünür. |
| **Gerçek sonuç** | |
| **Durum** | |

### GIRIS-002: Hatalı şifreyle giriş yapmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>KAYIT-001'de oluşturulan hesap mevcut.<br>Kullanıcı giriş yapmamış. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne doğru e-postayı ve yanlış şifreyi girin.<br>4. "Login"e tıklayın. |
| **Test verisi** | E-posta:testuserr11@example.com <br>Şifre: yanliss_sifre_789 |
| **Beklenen sonuç** | Giriş yapılmaz.<br>Bilgilerin hatalı olduğunu belirten bir mesaj görünür. |
| **Gerçek sonuç** | |
| **Durum** | |

### GIRIS-003: Kayıtlı olmayan e-postayla giriş yapmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Yüksek |
| **Ön koşul** | Site erişilebilir.<br>Kullanılacak e-posta adresi sitede kayıtlı değil. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne kayıtlı olmayan bir e-posta ve herhangi bir şifre girin.<br>4. "Login"e tıklayın. |
| **Test verisi** | E-posta: kayitsiz.test1@example.com<br>Şifre: herhangi bir şifre |
| **Beklenen sonuç** | Giriş yapılmaz.<br>GIRIS-002'deki ile aynı türde, hesabın var olup olmadığını açık etmeyen genel bir hata mesajı görünür. |
| **Gerçek sonuç** | |
| **Durum** | |

### GIRIS-004: Boş alanlarla giriş yapmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir.<br>Kullanıcı giriş yapmamış. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne test verisindeki değerleri girin.<br>4. "Login"e tıklayın.<br>5. Her veri satırı için 3-4. adımları tekrarlayın. |
| **Test verisi** | Veri 1: E-posta boş, şifre dolu<br>Veri 2: E-posta dolu, şifre boş<br>Veri 3: E-posta ve şifre boş(Dolu alanlar KAYIT-001 deki bilgilerle doldurulacak) |
| **Beklenen sonuç** | Her veri için giriş yapılmaz.<br>Boş alanı gösteren bir uyarı görünür (tarayıcı ya da site uyarısı, hangisi olduğunu gerçek sonuca yazın). |
| **Gerçek sonuç** | |
| **Durum** | |

### GIRIS-005: Geçersiz biçimde e-postayla giriş yapmayı deneme

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir.<br>Kullanıcı giriş yapmamış. |
| **Adımlar** | 1. Tarayıcıda https://automationexercise.com adresini açın.<br>2. Üst menüden "Signup / Login"e tıklayın.<br>3. "Login to your account" bölümüne `@` işareti olmayan bir e-posta ve herhangi bir şifre girin.<br>4. "Login"e tıklayın. |
| **Test verisi** | E-posta: isil.test.example.com<br>Şifre: herhangi-bir-sifre |
| **Beklenen sonuç** | Giriş yapılmaz.<br>E-posta biçiminin geçersiz olduğunu belirten bir uyarı görünür. |
| **Gerçek sonuç** | |
| **Durum** | |

### GIRIS-006: Çıkış yapma

| Alan | Değer |
|------|-------|
| **Öncelik** | Orta |
| **Ön koşul** | Site erişilebilir.<br>KAYIT-001'de oluşturulan hesapla giriş yapılmış. |
| **Adımlar** | 1. Üst menüden "Logout"a tıklayın. |
| **Test verisi** | - |
| **Beklenen sonuç** | Kullanıcı giriş sayfasına yönlendirilir.<br>Üst menüde "Signup / Login" yeniden görünür. |
| **Gerçek sonuç** | |
| **Durum** | |




