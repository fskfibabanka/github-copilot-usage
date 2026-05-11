# GitHub Copilot Kullanım Kılavuzu

GitHub Copilot, daha az eforla ve daha hızlı kod yazmanıza yardımcı olan bir yapay zekâ destekli kod asistanıdır. Böylece enerjinizi problem çözmeye ve iş birliğine daha fazla odaklayabilirsiniz. Copilot ile çalışmaya başlamadan önce, onu ne zaman kullanmanız ve ne zaman kullanmamanız gerektiğini anlamak önemlidir.

## Copilot'ın En İyi Yaptığı Şeyler

- Testler ve tekrar eden kodları yazmak
- Hata ayıklamak ve syntax hatalarını düzeltmek
- Kodu açıklamak ve yorum satırları eklemek
- Regular expression (düzenli ifade) oluşturmak

## Copilot'ın Tasarlanmadığı Şeyler

- Kodlama ve teknolojiyle ilgisi olmayan istemlere yanıt vermek
- Sizin uzmanlığınızın ve yeteneklerinizin yerini almak

**Unutmayın, kontrol sizdedir ve Copilot sizin hizmetinizde olan güçlü bir araçtır.**

## Satır İçi Öneriler ve Copilot Chat

Copilot satır içi önerileri (inline suggestions) ve Copilot Chat bazı ortak işlevlere sahip olsa da, bu iki araç farklı durumlarda daha verimli kullanılır.

### Satır İçi Öneriler En İyi Şöyle Çalışır:

- Yazarken kod parçacıklarını, değişken isimlerini ve fonksiyonları tamamlamak
- Tekrarlayan kodları üretmek
- Doğal dilde yazılmış satır içi yorumlardan kod üretmek
- Test odaklı geliştirme (TDD) için testler üretmek

### Copilot Chat Şu Konular İçin Daha Uygundur:

- Kod hakkında doğal dilde sorular sormak
- Büyük kod parçaları üretmek ve ardından bu kodu ihtiyaçlarınıza göre iteratif olarak geliştirmek
- Anahtar kelimeler ve yeteneklerle belirli görevleri yerine getirmek. Copilot Chat, istemlere önemli bağlam sağlamak ve yaygın görevleri hızlıca gerçekleştirmek için tasarlanmış yerleşik anahtar kelimelere ve yeteneklere sahiptir. Farklı Copilot Chat platformlarında farklı türde anahtar kelimeler ve yetenekler bulunabilir.
- Belirli bir persona gibi davranarak görev tamamlamak. Örneğin, Copilot Chat'e kod kalitesi, okunabilirlik ve verimliliğe çok önem veren kıdemli bir C++ geliştiricisi olduğunu söyleyebilir, ardından kodunuzu incelemesini isteyebilirsiniz.

## Düşünülmüş İstemler (Promptlar) Oluşturun

Prompt engineering, yani isteğinizi Copilot'ın kolayca anlayıp yanıt verebileceği şekilde yapılandırmak, Copilot'ın değerli bir yanıt üretme yeteneğinde kritik bir rol oynar. İstemlerinizi hazırlarken aklınızda tutmanız gereken birkaç hızlı ipucu şunlardır:

- Karmaşık görevleri parçalara ayırın.
- Gereksinimleriniz konusunda net ve spesifik olun.
- Girdi verileri, çıktılar ve implementasyonlar gibi konularda örnekler sağlayın.
- İyi yazılım geliştirme pratiklerini takip edin.

## Copilot'ın Çalışmalarını Kontrol Edin

Copilot çok güçlü bir araç olsa da hâlâ hata yapabilen bir sistemdir ve önerdiği kodları her zaman doğrulamanız gerekir. Doğru ve güvenli önerileri kabul ettiğinizden emin olmak için aşağıdaki ipuçlarını kullanın:

- Önerilen kodu uygulamadan önce anlayın. Copilot'ın önerisini tamamen anlamak için Copilot Chat'ten kodu açıklamasını isteyebilirsiniz.
- Copilot'ın önerilerini dikkatlice gözden geçirin. Sadece önerilen kodun işlevselliğini ve güvenliğini değil, aynı zamanda okunabilirliğini ve sürdürülebilirliğini de değerlendirin.
- Copilot'ın çalışmalarını kontrol etmek için otomatik testler ve araçlar kullanın. Linting, code scanning ve IP scanning gibi araçlar sayesinde ek bir güvenlik ve doğruluk kontrol katmanını otomatikleştirebilirsiniz.

> **İpucu**
> İsteğe bağlı olarak, Copilot'ın ürettiği kodun mevcut açık kaynak kodlarla benzerlik taşıyıp taşımadığını da kontrol etmek isteyebilirsiniz. Eğer benzer kod kullanmak istemiyorsanız, herkese açık kodlarla eşleşen önerileri kapatabilirsiniz. Bkz: [bireysel aboneler için GitHub Copilot politikalarını yönetme](link) veya [organizasyonunuzda GitHub Copilot politika ve özelliklerini yönetme](link).

## Copilot'ı Daha Faydalı Çıktılara Yönlendirin

Copilot'ı daha değerli yanıtlar üretmeye yönlendirmek için yapabileceğiniz çeşitli ayarlamalar vardır:

### Copilot'a Faydalı Bağlam Sağlayın:

- Eğer IDE'nizde Copilot kullanıyorsanız, ilgili dosyaları açık tutun ve alakasız dosyaları kapatın.
- Copilot Chat'te belirli bir istek artık faydalı bir bağlam oluşturmuyorsa, o isteği konuşmadan silin. Alternatif olarak, mevcut konuşmanın hiçbir bağlamı faydalı değilse yeni bir konuşma başlatın.
- GitHub üzerinde Copilot Chat kullanıyorsanız, belirli repository'leri, dosyaları, sembolleri ve daha fazlasını bağlam olarak sağlayın. Bkz: [GitHub üzerinde GitHub Copilot'a soru sorma](link).
- IDE'nizde Copilot Chat kullanıyorsanız, Copilot'ı belirli bir göreve veya bağlama odaklamak için anahtar kelimeler kullanın. Bkz: [IDE'nizde GitHub Copilot'a soru sorma](link).

### Farklı Yanıtlar Üretmek İçin İstemlerinizi Yeniden Yazın:

Eğer Copilot faydalı bir yanıt vermiyorsa, isteminizi farklı şekilde ifade etmeyi veya isteğinizi birden fazla küçük isteme bölmeyi deneyin.

### Mevcut En İyi Öneriyi Seçin:

Satır içi önerileri kullanırken Copilot birden fazla öneri sunabilir. Tüm mevcut öneriler arasında hızlıca geçiş yapmak için klavye kısayollarını kullanabilirsiniz. İşletim sisteminiz için varsayılan klavye kısayolları hakkında bilgi için bkz: [Ortamınızda GitHub Copilot yapılandırması](link).

### Gelecekteki Önerileri İyileştirmek İçin Geri Bildirim Sağlayın:

Birçok şekilde geri bildirim verebilirsiniz:

- Satır içi öneriler için Copilot'ın önerisini kabul edin veya reddedin.
- Copilot Chat'teki bireysel yanıtlar için, yanıtın yanındaki beğenme veya beğenmeme ikonlarına tıklayın.
- IDE'deki Copilot Chat için, ortamınıza özel talimatlar adına bkz: [IDE'nizde GitHub Copilot'a soru sorma](link).
- GitHub üzerindeki Copilot Chat için, geri bildirim tartışmasına yorum bırakın.

## IDE'nizde GitHub Copilot'a Soru Sorma

Editörünüzde Copilot Chat'i kullanarak kod önerileri alabilir, kod açıklamaları isteyebilir, unit test oluşturabilir ve kod düzeltmeleri önerebilirsiniz.

### Araç Gezinmesi

- Visual Studio Code
- JetBrains IDE'leri
- Visual Studio
- Eclipse
- Xcode

### Bu Makalede

- Giriş
- Ön Koşullar

Bu rehber, Copilot Chat ve agent'ları kullanarak kodlama görevlerini nasıl otomatikleştirebileceğinizi açıklar. Copilot; görevleri adımlara bölerek, dosyaları okuyup düzenlemek için araçlar kullanarak, komutlar çalıştırarak ve bir şeyler yanlış gittiğinde kendini düzelterek çalışır. Ayrıca yazılım geliştirme hakkında genel sorular ya da projenizdeki kodlarla ilgili özel sorular da sorabilirsiniz. Daha fazla bilgi için "GitHub Copilot Chat Hakkında" bölümüne bakın.

### Ön Koşullar

- GitHub Copilot erişimi
- Visual Studio Code'un en güncel sürümü
- Visual Studio Code içinde GitHub hesabıyla oturum açılmış olması

Kimlik doğrulama sorunları yaşarsanız "GitHub Copilot yaygın sorun giderme" dokümantasyonuna bakabilirsiniz. Eğer Copilot erişiminiz organizasyonunuz aracılığıyla sağlanıyorsa ve organizasyon sahibi sohbet özelliğini kapattıysa Copilot Chat'i kullanamazsınız.

> **Not**
> Eğer mod seçicisinde "Agent" seçeneğini görmüyorsanız, enterprise veya organizasyon yöneticiniz IDE'niz için agent modunu devre dışı bırakmış olabilir.

### Copilot Chat Agent'ları

Copilot Chat'i şu modlarda kullanabilirsiniz:

- **Agent mode**: Copilot'ın belirli bir görevi otonom şekilde tamamlaması için
- **Plan mode**: Tüm gereksinimlerin karşılanmasını sağlamak adına detaylı implementasyon planları oluşturmak için
- **Ask mode**: Kodlama sorularına cevap almak ve kod önerileri almak için

Mod değiştirmek için sohbet ekranının altındaki agent dropdown menüsünü kullanabilirsiniz.

#### Agent Mode

Belirli bir göreviniz varsa ve Copilot'ın kodunuzu otonom şekilde düzenlemesini istiyorsanız agent mode kullanılır. Bu modda Copilot:

- Hangi dosyaların değiştirileceğine karar verir
- Kod değişiklikleri ve terminal komutları önerir
- Sorunları çözmek için iterasyon yapar
- Görev tamamlanana kadar çalışmaya devam eder

Agent mode şu durumlar için uygundur:

- Görevinizin karmaşık ve çok adımlı olması
- Copilot'ın gerekli adımları kendisinin belirlemesini istemeniz
- MCP server gibi harici uygulamalarla entegrasyon gerekmesi

##### Agent Kullanımı

1. Chat görünümünü açın
2. Alt bölümden "Agent" modunu seçin
3. Prompt gönderin
4. Copilot kod düzenlemeleri yapar, terminal komutları çalıştırabilir
5. Değişiklikleri inceleyin ve iterasyon yapın

Agent mode'da her prompt premium request olarak sayılır ve seçilen modele göre çarpan uygulanır. Ancak agent'ın arka planda yaptığı tool call'lar veya ek işlemler ücretlendirilmez; yalnızca sizin gönderdiğiniz promptlar sayılır.

#### Subagent Kullanımı

Subagent'lar sayesinde görevleri ayrı context window'a sahip izole agent'lara devredebilirsiniz. Bu subagent bağımsız çalışır ve sonucu ana sohbet oturumuna geri döndürür.

Subagent'lar şu durumlarda faydalıdır:

- Araştırma veya analiz gibi karmaşık görevleri devretmek
- Çok fazla bilgi veya doküman işlemek
- Farklı yaklaşımları ayrı context'lerde incelemek

Subagent'lar ana oturumla aynı araçları ve AI modelini kullanır ancak başka subagent oluşturamazlar.

##### Subagent Etkinleştirme

1. Copilot Chat penceresinde tools ikonuna tıklayın
2. runSubagent aracını etkinleştirin

##### Subagent Çağırma Yöntemleri

- Otomatik delegasyon
- Prompt içinde doğrudan çağırma
- #runSubagent tool'unu kullanma

Örneğin:

> "Use the testing subagent to write unit tests for the authentication module."

#### Plan Mode

Plan mode, kod değişikliği yapmadan önce detaylı implementasyon planları oluşturmanızı sağlar. Böylece tüm gereksinimler değerlendirilmiş olur. Plan agent'ı siz onay vermeden kod değiştirmez.

Plan agent'ının amacı:

- Read-only araçlarla kod tabanını analiz etmek
- Görevi yönetilebilir adımlara bölmek
- Belirsiz gereksinimler için açık sorular oluşturmak
- Standart formatta plan hazırlamak

##### Kullanımı

1. Chat görünümünü açın
2. "Plan" modunu seçin
3. Bir görev açıklaması yazın

Örnek:

> "HTML, CSS ve JS dosyalarıyla basit bir to-do web uygulaması oluştur."

Plan üretildikten sonra:

- Planı inceleyebilirsiniz
- Soruları cevaplayabilirsiniz
- Gereksinimleri netleştirmek için iterasyon yapabilirsiniz

Plan tamamlanınca:

- "Start Implementation" → agent mode'a geçip implementasyona başlar
- "Open in Editor" → implementasyon planını Markdown olarak editörde açar

#### Ask Mode

Ask mode, kod tabanınız, yazılım geliştirme ve teknoloji konseptleri hakkında sorular sormak için optimize edilmiştir. Bir şeyin nasıl çalıştığını anlamak, fikir keşfetmek veya kodlama yardımı almak istediğinizde kullanılır.

##### Ask Mode Kullanımı

1. Chat görünümünü açın
2. "Ask" modunu seçin
3. Prompt yazın ve Enter'a basın

## IDE'nizde GitHub Copilot Chat için Prompt Kullanmaya Başlama

Başlayabilmek için aşağıdaki IDE'nizi seçin:

### Visual Studio Code

Copilot Chat'e projeniz hakkında spesifik sorular veya genel yazılım soruları sorabilirsiniz. Ayrıca Copilot Chat'ten kod yazmasını, hataları düzeltmesini, test yazmasını ve kod dokümantasyonu oluşturmasını isteyebilirsiniz.

Aşağıdaki örnek promptların bazıları **chat participant'lar** (`@` ile başlar), **slash command'ler** (`/` ile başlar) veya **chat variable'lar** (`#` ile başlar) kullanır. Prompt içindeki anahtar kelimeler hakkında daha fazla bilgi için [IDE'nizde GitHub Copilot'a soru sorma](link) bölümüne bakın.

#### Genel Yazılım Soruları Sorma

Copilot Chat'e genel yazılım soruları sorabilirsiniz:

```
"Node.js web server framework'leri hakkında bilgi ver"
"Nasıl bir Express uygulaması oluşturabilirim?"
"@terminal npm paketini nasıl güncellerim?"
```

#### Projeniz Hakkında Soru Sorma

Copilot Chat'e projeniz hakkında sorular sorabilirsiniz:

```
"Bu fonksiyon hangi sıralama algoritmasını kullanıyor?"
"@workspace bildirimler nasıl zamanlanıyor?"
"#file:gameReducer.js #file:gameInit.js bu dosyalar birbiriyle nasıl ilişkili?"
```

Copilot'a doğru bağlamı sağlamak için şu stratejileri deneyin:

- İlgili kod satırlarını seçin/highlight edin
- `#selection`, `#file`, `#editor`, `#codebase` veya `#git` gibi chat variable'ları kullanın
- `@workspace` chat participant'ını kullanın

#### Kod Yazma

Copilot'tan sizin için kod yazmasını isteyebilirsiniz:

```
"Listedeki tüm sayıları toplayan bir fonksiyon yaz"
"Bu fonksiyona error handling ekle"
"@workspace newsletter sayfasına benzer form validation ekle"
```

Copilot bir kod bloğu döndürdüğünde, yanıt içerisinde şu seçenekler bulunur:

- Kodu kopyalama
- Cursor konumuna ekleme
- Yeni dosyaya ekleme
- Terminale ekleme

#### GitHub Advanced Security Uyarıları Hakkında Soru Sorma

Organizasyonunuzdaki repository'lerde bulunan GitHub Advanced Security uyarıları hakkında Copilot'a sorular sorabilirsiniz:

```
"Bu alert'i nasıl düzeltirim?"
"Bu pull request'te kaç alert'im var?"
"Bu code scanning alert hangi kod satırını referans alıyor?"
"Bu Dependabot alert'inden hangi kütüphane etkileniyor?"
```

#### Yeni Proje Oluşturma

Yeni bir proje oluşturmak için `/new` slack command'ini kullanın:

```
/new react app with typescript
/new python django web application
/new node.js express server
```

Copilot bir dizin yapısı önerir ve önerilen dosyaları/içerikleri oluşturmak için buton sağlar. Önerilen dosyayı önizlemek için dizin yapısındaki dosya adına tıklayabilirsiniz.

**Jupyter Notebook oluşturma:**

Yeni bir Jupyter notebook oluşturmak için `/newNotebook` komutunu kullanabilirsiniz:

```
/newNotebook retrieve the titanic dataset and use Seaborn to plot the data
```

#### Kodu Düzeltme, İyileştirme ve Refactor Etme

Aktif dosyanız hata içeriyorsa `/fix` slash command'i ile Copilot'tan hatayı düzeltmesini isteyebilirsiniz.

Ayrıca genel iyileştirme/refactor istekleri de yapabilirsiniz:

```
"Bu kodu nasıl iyileştirirdin?"
"Bu kodu C#'a çevir"
"Bu fonksiyona error handling ekle"
```

#### Test Yazma

Aktif dosya veya seçili kod için test yazdırmak amacıyla `/tests` slash command'ini kullanabilirsiniz:

```
/tests
/tests using the Jest framework
/tests ensure the function rejects an empty list
```

> **Not**
> `/tests` komutu mevcut kod için test üretir. Eğer test-driven development (TDD) yaklaşımıyla koddan önce test yazmak istiyorsanız `/tests` komutunu kullanmayın.

#### Visual Studio Code Hakkında Soru Sorma

Visual Studio Code hakkında spesifik sorular sormak için `@vscode` participant'ını kullanabilirsiniz:

```
@vscode tell me how to debug a node.js app
@vscode how do I change my Visual Studio Code colors
@vscode how can I change key bindings
```

#### Komut Satırı Hakkında Soru Sorma

Komut satırıyla ilgili spesifik sorular için `@terminal` participant'ını kullanabilirsiniz:

```
@terminal find the largest file in the src directory
@terminal explain the last command and any errors
```

## Copilot Chat'te Slash Komutları, Participant'lar ve Değişkenler

Copilot Chat içinde `/`, `@` ve `#` ile başlayan yapılar, Copilot'a ek bağlam ve özel davranışlar sağlayan kısa yollardır. Bu yapılar, özellikle Visual Studio Code ve JetBrains IDE'lerindeki Copilot Chat deneyiminde çok güçlüdür.

### Slash Komutları (`/`)

Slash komutları Copilot'a doğrudan görev vermek için kullanılır. Bazı komutlar tüm Copilot Chat sürümlerinde desteklenmez, ancak desteklenen ortamlarda aşağıdaki gibi çalışırlar:

- `/tests`: Aktif dosya veya seçili kod için test üretir.
- `/fix`: Aktif kodu düzeltmek veya sorunları gidermek için Copilot'tan yardım ister.
- `/new`: Yeni bir proje veya klasör yapısı scaffold edilmesini ister. Bazı Copilot Chat ortamlarında proje şablonu önerir.
- `/newNotebook`: Jupyter Notebook benzeri bir çalışma alanı oluşturulmasını ister.

Örnekler:

```
/tests
/tests using JUnit 5
/tests ensure null values are handled
/fix
/new spring boot project with PostgreSQL and Redis
/new react app with typescript
/newNotebook create a notebook that loads the Titanic dataset and visualizes survival rates
```

### Chat Participant'ları (`@`)

`@` ile başlayan ifadeler, Copilot'a hangi uzmanlık veya araç bağlamını kullanması gerektiğini söyler. Bu, özellikle büyük projelerde veya IDE içi araçlarla çalışırken seçici bağlam vermek için çok faydalıdır.

- `@workspace`: Tüm proje bağlamını kullanarak soruyu yanıtlamasını ister.
- `@project`: JetBrains IDE'lerde projenin tamamını bağlam olarak kullanmak için kullanılır.
- `@vscode`: VS Code ile ilgili sorular veya ortam konfigürasyonu için kullanılır.
- `@terminal`: Terminal/komut satırı soruları ve komut açıklamaları için kullanılır.

Örnekler:

```
@workspace explain how API key validation works
@workspace where is RabbitMQ retry handling configured
@vscode how do I debug Spring Boot remotely
@terminal how do I kill process on port 8080
```

### Chat Değişkenleri (`#`)

`#` ile başlayan ifadeler, Copilot'a daha spesifik bir bağlam sağlar. Bunlar genellikle belirli dosyaları, seçili kodu, düzenleyiciyi veya mevcut Git durumunu işaret eder.

- `#file:<dosya yolu>`: Belirli bir dosyayı bağlam olarak ekler.
- `#selection`: Seçili kod bloğunu bağlam olarak ekler.
- `#editor`: Şu an açık olan editor içeriğini bağlar.
- `#codebase`: Tüm kod tabanını taramak için kullanılır.
- `#git`: Geçerli değişiklikleri veya Git bağlamını belirtir.

Örnekler:

```
@workspace #file:RabbitMQConfig.java explain retry and DLQ flow
@workspace #selection generate integration tests
@workspace #file:UserService.java #file:UserRepository.java explain the relationship
#file:SecurityConfig.java explain this configuration
#codebase where is JWT validation implemented
#git generate commit message
```

### Birleştirilmiş Kullanım

Slash komutları, participant'lar ve değişkenler birlikte kullanılabilir. Bu, Copilot'a çok daha net bir bağlam sunar ve özellikle büyük projelerde doğru sonuçlar elde etmeyi kolaylaştırır.

Örnekler:

```
@workspace #file:PaymentService.java /tests
@workspace #selection explain the edge cases
@workspace #file:AppConfig.java #codebase explain the bean dependency chain for ApiKeyService
```

> Not: Bu yapıların her zaman aynı şekilde çalışması IDE'nin ve Copilot Chat sürümünün desteklediği özelliklere bağlıdır. Yine de, Copilot’a daha iyi bağlam sağlamak için bu kısa yolları kullanmak iyi bir pratiktir.

### En İyi Kullanım Tavsiyeleri

- `@workspace` ve `#codebase` ile kapsamlı analiz gerekiyorsa proje genelini bağlayın.
- `#file` ve `#selection` ile spesifik kod parçalarını hedefleyin.
- `/tests`, `/fix`, `/new` gibi slash komutlarıyla doğrudan eylemler tetikleyin.
- `@vscode` veya `@terminal` ile ortam ve araç sorularını netleştirin.

### Kısaca Özet

- `/` komutları: Copilot'a ne yapmasını söyleyen kısa yollar.
- `@` katılımcılar: Hangi bağlamın veya aracın kullanılacağını belirtir.
- `#` değişkenleri: Hangi dosya, seçim veya proje bağlamının kullanılacağını belirtir.

### Örnek Pratik Kullanımlar

```
@workspace #file:RabbitMQConfig.java explain retry and DLQ flow
@workspace generate tests for #selection using JUnit 5 and Mockito
@vscode how can I debug this Spring Boot application
@terminal explain why the last command failed
```

### Uygulama İpuçları

- Seçili kodu prompt'un içine almadan önce `#selection` kullanabilirsiniz.
- Eğer bir dosyayı belirli olarak hedefliyorsanız `#file:<path>` kullanın.
- Projenizin tamamı hakkında soru soruyorsanız `@workspace` ya da JetBrains'te `@project` kullanın.

### Doğruluk Notu

Bu rehberdeki komut açıklamaları, GitHub Copilot Chat'in yaygın desteklenen işaretleyicileri ve mantığından türetilmiştir. Bazı gelişmiş komutlar veya değişkenler, Copilot Chat platformu, sürümü veya organizasyon ayarlarına göre farklılık gösterebilir.

### Farklı IDE'lerde Kullanım

Visual Studio Code ve JetBrains IDE'lerinde Copilot Chat benzer amaçlarla kullanılır, ancak bağlam vermek için kullandığınız sözdizimi ve desteklenen kısa yollar biraz farklı olabilir. Aşağıdaki örnekler, her iki ortamdaki en yaygın kullanım senaryolarını daha iyi göstermeyi amaçlar.

#### Visual Studio Code

Visual Studio Code'da Copilot Chat genellikle aşağıdaki kombinasyonlarla daha etkilidir:

- `@workspace` ile tüm repository bağlamına yönelik analiz isteyin.
- `@vscode` ile VS Code ortamına veya ayarlarına dair sorular sorun.
- `@terminal` ile terminal komutları ve hata açıklamaları isteyin.
- `#file`, `#selection`, `#editor`, `#codebase`, `#git` ile bağlamı seçici şekilde daraltın.
- `/tests`, `/fix`, `/new`, `/newNotebook` gibi slash komutlarıyla doğrudan eylem çağırın.

Örnekler:

```
@workspace #file:UserService.java explain dependency chain for the API client
@workspace #selection generate integration tests using JUnit 5 and Mockito
@vscode how can I add a launch configuration for Spring Boot debug
@terminal explain why the last `./mvnw test` command failed
/tests ensure null values are handled
/fix explain root cause first
#editor summarize the current file
#git generate commit message
```

Pratik ipucu:

- Bir fonksiyon veya metot seçildiyse `/tests` komutu genellikle o seçimi hedefleyerek test yazmaya çalışır.
- `#editor` açık olan dosyayı bağlarken, `#file:<path>` belirli bir dosyayı hedefler.
- `@workspace` kullanmak, büyük proje bağlamı gerektiğinde daha güvenilir sonuç verir.

#### JetBrains IDE'leri

JetBrains IDE'lerinde Copilot Chat kullanırken daha fazla `@project` ve seçim odaklı bağlam tercih edilir:

- `@project` ile projenin tamamını bağlam olarak kullanın.
- `#file` ve `#selection` ile belirli dosyaları veya seçili kodu hedefleyin.
- Bazı JetBrains eklentilerinde slash komutlar VS Code kadar geniş olmayabilir; bu yüzden doğrudan sorgu içinde bağlam verin.

Örnekler:

```
@project explain how the database pool is configured
@project #file:PaymentService.kt review transaction handling and error paths
#selection generate unit tests for this Kotlin function
@project #file:build.gradle.kts optimize dependency declarations
#editor summarize the currently open file
```

Pratik ipucu:

- JetBrains'te bir kod bloğu seçip `#selection` kullandığınızda, Copilot seçiminize odaklanır.
- `@project` genellikle `@workspace` yerine kullanılır; her ikisi de proje genelinde analiz yapar.
- Sağ tıkla menü veya editordeki Copilot paneli, kodu seçip bağlamlı sorular sormak için hızlı bir yol sağlar.

#### Farklılıkları Hızlı Karşılaştırma

- Visual Studio Code: daha fazla slash komutu ve araç participant desteği (`@vscode`, `@terminal`).
- JetBrains IDE'leri: `@project` merkezli bağlam ve seçili kod / dosya referansı yoluyla çalışma.
- Her iki ortamda da `#file`, `#selection`, `#editor`, `#codebase`, `#git` bağlamı genel geçerlidir, ancak destek ve davranış IDE eklentisine bağlı olarak değişebilir.

### Not

Bu kısayollar Copilot’ın işini kolaylaştırır, ancak en iyi sonuçlar için isteğinizi açık, net ve bağlamlı yazmaya devam edin.

### JetBrains IDEs

JetBrains IDE'lerinde de Copilot Chat'e proje veya yazılım soruları sorabilir; kod yazdırabilir, hata düzelttirebilir, test yazdırabilir ve dokümantasyon oluşturabilirsiniz.

#### Doğru Bağlam Sağlama

Copilot'a doğru bağlamı vermek için:

- İlgili kod satırlarını seçin
- İlgili dosyayı açın
- Dosyayı reference olarak ekleyin
- `@project` participant'ını kullanın

Örneğin:

```
"Bu fonksiyon hangi sıralama algoritmasını kullanıyor?"
"Bu dosyalar birbiriyle nasıl ilişkili?"
"@project bildirimler nasıl zamanlanıyor?"
```

#### Desteklenen Görevler

JetBrains IDEs'de aşağıdaki görevleri gerçekleştirebilirsiniz:

| Görev | Açıklama |
|-------|----------|
| Kod Yazma | Copilot'tan yeni kod yazmasını isteme |
| Test Oluşturma | Kodunuz için otomatik test yazma |
| Hata Düzeltme | Kod hatalarını bulup düzeltme |
| Refactor | Kodunuzu daha iyi yapısını optimize etme |
| Dokümantasyon | Kod dokümantasyonu oluşturma |

Kod yazdırma, test oluşturma, hata düzeltme ve refactor işlemleri Visual Studio Code'daki kullanıma oldukça benzerdir.

#### VS Code vs JetBrains IDEs Karşılaştırması

| Özellik | Visual Studio Code | JetBrains IDEs |
|---------|-------------------|-----------------|
| Chat Participants | `@workspace`, `@vscode`, `@terminal` | `@project` |
| Slash Commands | `/new`, `/newNotebook`, `/fix`, `/tests` | Kod seçimi + sağ tıkla menüsü |
| Genel Sorular | ✅ Desteklenmektedir | ✅ Desteklenmektedir |
| Proje Soruları | ✅ `@workspace` ile | ✅ `@project` ile |
| Bağlam Sağlama | Variables (`#file`, `#selection`) | Seçim ve dosya referansları |
| Jupyter Notebook | ✅ `/newNotebook` | Kurulum gerekli olabilir |

Hangi IDE'yi kullanıyor olursanız olun, Copilot Chat'in temel görevleri (kod yazma, test oluşturma, hata düzeltme) aynı şekilde çalışmaktadır.

## Etkili Prompt Yazma İpuçları

Prompt, GitHub Copilot'a yaptığınız bir istek anlamına gelir. Örneğin, Copilot Chat'e sorduğunuz bir soru veya Copilot'tan tamamlamasını istediğiniz bir kod parçacığı. İsteminizdeki bilgilere ek olarak, Copilot geçerli dosyanızdaki kod ve sohbet geçmişi gibi ek bağlamı kullanarak bir yanıt oluşturur.

Copilot'tan daha iyi yanıtlar almak için bu makaledeki ipuçlarını izleyin.

### Genel Başlayın, Sonra Spesifik Olun

Copilot için prompt yazarken, önce Copilot'a hedefe veya senaryoya geniş bir açıklama verin. Ardından özel gereksinimleri listeleyin.

Örneğin:

```
Yazılım Gereksinimi:
Bir sayının asal olup olmadığını bana söyleyen bir JavaScript fonksiyonu yaz

Spesifik Gereksinimler:
- Fonksiyon bir tamsayı almalı ve tamsayı asalsa true döndürmelidir
- Girdi pozitif bir tamsayı değilse hata vermeli
```

### Örnekler Verin

Copilot'ın ne istediğinizi anlamasına yardımcı olmak için örnekler kullanın. Örnek giriş verileri, örnek çıktılar ve örnek implementasyonlar sağlayabilirsiniz.

Örneğin:

```
Yazılım Gereksinimi:
Bir Go fonksiyonu yaz ki tüm tarihleri bir stringle bulup bir dizide döndürsün.
Tarihleri şu formatlarda olabilir:

* 05/02/24
* 05/02/2024
* 5/2/24
* 5/2/2024
* 05-02-24
* 05-02-2024
* 5-2-24
* 5-2-2024

Örnek Kullanım:
findDates("Diş hekimi randevum 11/14/2023 ve kitap kulübü 12-1-23'te")

Beklenen Sonuç: ["11/14/2023", "12-1-23"]
```

> **İpucu**
> Unit testler de örnek olarak hizmet edebilir. Fonksiyonunuzu yazmadan önce, Copilot'tan fonksiyon için unit test yazmasını isteyebilirsiniz. Ardından, Copilot'tan bu testler tarafından açıklanan bir fonksiyon yazmasını isteyebilirsiniz.

### Karmaşık Görevleri Daha Basit Görevlere Ayırın

Copilot'tan karmaşık veya büyük bir görev tamamlamasını istiyorsanız, görevi birden çok basit, küçük göreve ayırın.

Örneğin, Copilot'tan bir kelime arama bulmacası oluşturmasını istekle ilişkili olarak, süreci daha küçük görevlere ayırın ve onları birer birer tamamlamasını isteyin:

1. 10x10 harften oluşan bir grid oluşturan fonksiyon yaz
2. Geçerli kelimeler listesi verilerek bir harfler gridinde tüm kelimeleri bulan fonksiyon yaz
3. Önceki fonksiyonları kullanarak en az 10 kelime içeren 10x10 harfli oluşturan fonksiyon yaz
4. Önceki fonksiyonu güncelle: harfleri grid'i ve gritten 10 rastgele kelimeyi yazdırsın

### Belirsizliktan Kaçının

Belirsiz terimler kullanmaktan kaçının. Örneğin, "bu ne yapıyor" diye sormayın çünkü "bu" geçerli dosya, son Copilot yanıtı veya belirli bir kod bloğu olabilir. Bunun yerine spesifik olun:

**Belirsiz:**
```
"Bu ne yapıyor?"
```

**Spesifik:**
```
"createUser fonksiyonu ne yapıyor?"
"Senin son cevapındaki kod ne yapıyor?"
```

Belirsizlik kütüphaneler için de geçerli olabilir:

- Nadir bir kütüphane kullanıyorsanız, kütüphanenin ne yaptığını açıklayın
- Belirli bir kütüphane kullanmak istiyorsanız, dosyanın üstüne import ifadelerini yazın veya hangi kütüphaneyi kullanmak istediğinizi belirtin

### İlgili Kodu Gösterin

IDE'niz içinde Copilot kullanarak kod yazarken öneriler alıyorsanız, ilgili dosyaları açın ve alakasız dosyaları kapatın. Copilot, talebinizi anlamak için açık dosyaları kullanacaktır.

IDE'nizde Copilot Chat kullanıyorsanız, Copilot'ın referans almasını istediğiniz dosya veya kodu açın/vurgulayın. Copilot Chat'e bağlam sağlamak için de anahtar kelimeler kullanabilirsiniz. Örneğin:

- VS Code'da `@workspace` chat participant'ını ekleyebilirsiniz
- JetBrains IDEs'de `@project` kullanabilirsiniz

Daha fazla bilgi için [GitHub Copilot Chat hızlı referansı](link) bölümüne bakın.

### Deneme Yapın ve Yineleyin

İstediğiniz sonucu alamazsanız, promptunuzu yineleyip yeniden deneyin.

Kod yazarken öneriler almak için Copilot kullanıyorsanız:

- Öneriyi tamamen silebilir ve yeniden başlayabilirsiniz
- Öneriyi tutup değişiklik talebinde bulunabilirsiniz

Copilot Chat kullanıyorsanız:

- Bir sonraki istekte önceki yanıta referans verebilirsiniz
- Veya önceki yanıtı silebilir ve yeniden başlayabilirsiniz

### Geçmişi Alakalı Tutun

Copilot Chat, isteğiniz hakkında bağlam almak için sohbet geçmişini kullanır. Copilot'a yalnızca ilgili geçmişi vermek için:

- Yeni bir görev için yeni bir konuşma başlatmak üzere **thread'ler** kullanın
- Artık alakalı olmayan veya istediğiniz sonucu vermeyen istekleri silin

### İyi Kodlama Uygulamalarını İzleyin

Kod tabanınızda Copilot'tan öneriler veya açıklamalar istediğinizde istediğiniz yanıtları alamıyorsanız, mevcut kodunuzun en iyi uygulamaları takip ettiğinden ve okunması kolay olduğundan emin olun. Örneğin:

- Tutarlı kod stili ve desenler kullanın
- Değişkenler ve fonksiyonlar için açıklayıcı adlar kullanın
- Kodunuzu yorum satırlarıyla belgelendirin
- Kodunuzu modüler, kapsamlandırılmış bileşenlere yapılandırın
- Unit testler ekleyin

Copilot'ı kodunuzun en iyi uygulamaları izlemesine yardımcı olmak için kullanın. Örneğin, Copilot'tan yorum eklemesini veya büyük bir fonksiyonu daha küçük fonksiyonlara ayırmasını isteyebilirsiniz.

### JetBrains IDEs için Kapsamlı Rehber

JetBrains IDE'lerinde Copilot Chat'i kullanarak kod önerileri alabilir, kod açıklamaları isteyebilir, unit test oluşturabilir ve kod düzeltmeleri önerebilirsiniz.

#### Prompt Gönderme

Copilot Chat'i kod önerileri vermesi, kodu açıklaması, unit test oluşturması ve kod düzeltmeleri önerisi için kullanabilirsiniz.

**Adımlar:**

1. Copilot Chat penceresini açmak için JetBrains IDE penceresinin sağ tarafındaki GitHub Copilot Chat ikonuna tıklayın
2. Prompt kutusuna bir istem girin
3. Copilot'ın yanıtını değerlendirin ve gerekirse takip niteliğinde yeni bir istek gönderin

Yanıt çoğu zaman etkileşimli öğeler içerir. Örneğin, yanıt bir kod bloğunu kopyalamak veya eklemek için butonlar içerebilir.

Copilot Chat'in yanıtı oluştururken kullandığı dosyaları görmek için yanıtın altındaki **References** bağlantısına tıklayın.

#### Slash Komutları ve Dosya Referansları

**Slash Komutları:**

Ortak senaryolar için karmaşık promptlar yazmaktan kaçınmak için slash komutları kullanın. Chat prompt kutusunda `/` yazıp bir komut yazın. Tüm mevcut slash komutlarını görmek için prompt kutusunda `/` yazın.

**Dosya Referansları:**

Copilot Chat varsayılan olarak açık dosyaya veya seçili koda referans verecektir. Copilot Chat'in hangi dosyalara referans alacağını belirtmek için:

- Bir dosyayı chat prompt kutusuna sürükleyip bırakın
- Bir dosyaya sağ tıklayın → **GitHub Copilot** → **Reference File in Chat** seçin

#### GitHub Araçları Kullanma

Copilot'ın GitHub'a özgü araçları, Copilot'ın sağlayabileceği bilgi türünü genişletir. Bu araçlara erişmek için sorunuzda `@github` ekleyin.

Örneğin:
```
@github #web Node.js'in son LTS versiyonu nedir?
```

#### Model Context Protocol (MCP) Sunucuları

Copilot Chat'in yeteneklerini MCP kullanarak geniş yelpazedeki araçlar ve hizmetlerle entegre ederek genişletebilirsiniz.

#### AI Modelleri

Copilot'ın chat promptlarına yanıt vermek için kullandığı modeli değiştirebilirsiniz. Farklı modeller sorduğunuz soru türüne bağlı olarak daha iyi performans gösterebilir.

#### Ek Erişim Yolları

**Yerleşik İstekler:**
- Bir dosyada sağ tıklayın → **GitHub Copilot** → seçeneklerden birini seçin

**Satır İçi Chat:**
- Bir kod bloğu üzerinde sağ tıklayın → **GitHub Copilot** → **Copilot: Inline Chat** seçin
- Veya `Ctrl+Shift+I` tuşlarını kullanın

#### Copilot Edits (Düzenlemeler)

Copilot Edits, tek bir Copilot Chat promptundan birden çok dosya üzerinde değişiklikler yapmak için kullanılır. iki moda sahiptir:

**Edit Mode (Düzenleme Modu):**

Copilot'ın birden çok dosyaya kontrollü düzenlemeler yapmasını sağlar. İstediğinizde kullanın:

- Tanımlanmış bir dosya kümesine hızlı, spesifik güncellemeler yapmak istiyorsanız
- LLM isteklerinin sayısı üzerinde tam kontrol istiyorsanız

**Adımlar:**
1. Menü çubuğundan **Copilot** → **Open GitHub Copilot Chat** seçin
2. Chat panelinin üstünde **Copilot Edits**'e tıklayın
3. Çalışma setine ilgili dosyaları ekleyin
4. Bir prompt gönderin
5. Önerileri inceleyin ve her dosya için **Accept** veya **Discard** seçin

**Agent Mode (Agent Modu):**

Copilot'ın spesifik bir görevi bağımsız olarak tamamlamasını sağlar. İstediğinizde kullanın:

- Göreviniz karmaşık, çok adımlı ve hata yönetimi içeriyorsa
- Copilot'ın gerekli adımları belirlemesini istiyorsanız
- Görev MCP sunucusu gibi harici uygulamalarla entegrasyon gerektiriyorsa

**Adımlar:**
1. Menü çubuğundan **Copilot** → **Open GitHub Copilot Chat** seçin
2. Chat panelinin üstünde **Agent** tabına tıklayın
3. Bir prompt gönderin
4. Değişiklikleri inceleyin. Copilot terminal komutları öneridiyse, onayı veya red seçin

### GitHub Copilot Chat Hakkında

GitHub Copilot Chat, GitHub web sitesi ve desteklenen IDE'lerde kodlama ile ilgili sorular sormanızı ve yanıtlar almanızı sağlayan bir sohbet arayüzüdür. Bu sohbet arayüzü, dokümantasyonlara göz atmaya veya çevrimiçi forumlarda arama yapmaya gerek kalmadan kodlama bilgileri ve desteği sağlar. Daha fazla bilgi için [GitHub Copilot Nedir?](link) bölümüne bakın.

GitHub Copilot Chat, sözdizimi, programlama kavramları, test durumları, hata ayıklama ve daha fazlası dahil olmak üzere geniş bir kodlama ile ilgili sorular yelpazesine yanıt verebilir. GitHub Copilot Chat, kodlama dışı sorulara yanıt vermek veya kodlama dışındaki konular hakkında genel bilgi sağlamak için tasarlanmamıştır.

GitHub Copilot Chat'in birincil desteklenen dili İngilizce'dir.

GitHub Copilot Chat, sorunuzu anlamak ve size yanıt sağlamak için doğal dil işleme ve makine öğrenimini birleştirerek çalışır. Bu süreç birkaç adıma ayrılabilir.

#### Giriş İşleme

Kullanıcıdan gelen giriş prompt'u, Copilot Chat sistemi tarafından önceden işlenir, bağlamsal bilgilerle (örneğin, kullanıcının şu anda görüntülediği repository'nin adı ve açık olan dosyalar) birleştirilir ve büyük bir dil modeline gönderilir. Kullanıcı girişi kod parçacıkları veya düz dil şeklinde olabilir.

Büyük dil modeli, prompt'u alır, ek bağlam toplar (örneğin GitHub'da depolanan repository verileri) ve prompt'a dayalı bir yanıt sağlar. Sistem yalnızca kodlama ile ilgili sorulara yanıt vermek üzere tasarlanmıştır.

#### Dil Modeli Analizi

Önceden işlenmiş prompt, Copilot Chat dil modeli aracılığıyla geçirilir; bu, büyük bir metin veri gövdesi üzerinde eğitilmiş bir sinir ağıdır. Dil modeli giriş prompt'unu analiz eder.

#### Yanıt Oluşturma

Dil modeli, giriş prompt'unun analizi ve kendisine sağlanan bağlam temelinde bir yanıt oluşturur. Dil modeli ek bağlam toplayabilir ve prompt'a dayalı bir yanıt sağlayabilir. Bu yanıt, oluşturulan kod, kod önerileri veya mevcut kodun açıklamaları şeklinde olabilir.

#### Çıktı Biçimlendirme

Copilot Chat tarafından oluşturulan yanıt, kullanıcıya biçimlendirilmiş ve sunulmuş olarak gelir. Copilot Chat, oluşturulan yanıta netlik eklemek için sözdizimi vurgulama, girinti ve diğer biçimlendirme özelliklerini kullanabilir. Kullanıcının soru türüne bağlı olarak, modelin yanıt oluştururken kullandığı bağlam bağlantıları, kaynak kod dosyaları veya dokümantasyon gibi bilgiler de sağlanabilir.

GitHub Copilot Chat, sorunuz için en ilgili yanıtı sağlamayı amaçlar. Ancak, her zaman istediğiniz yanıtı sağlamayabilir. Copilot Chat kullanıcıları, sistem tarafından oluşturulan yanıtları gözden geçirmek ve doğrulamakla sorumludur. Ayrıca, ürün geliştirme sürecimizin bir parçası olarak, Copilot Chat'in güvenliğini anlamak ve iyileştirmek için red teaming yapıyoruz. Giriş prompt'ları ve çıkış tamamlamaları içerik filtrelerinden geçirilir. İçerik filtreleme sistemi, zararlı, saldırgan veya konu dışı içerik gibi belirli içerik kategorilerindeki çıktıları algılar ve önler. GitHub Copilot Chat'in performansını iyileştirme hakkında daha fazla bilgi için [GitHub Copilot Chat için Performansı İyileştirme](link) bölümüne bakın.

### GitHub Copilot ile Bring Your Own Key (BYOK) Kullanma

GitHub Copilot Chat ile Bring Your Own Key kullandığınızda, sohbet deneyimini varsayılan Copilot modelinin ötesindeki desteklenen sağlayıcılardan büyük dil modellerine bağlayabilirsiniz. Desteklenen sağlayıcı örnekleri arasında Anthropic, AWS Bedrock, Google AI Studio, Microsoft Foundry, OpenAI, OpenAI uyumlu sağlayıcılar ve xAI bulunur. Seçilen sağlayıcı için API anahtarınızı doğrudan Copilot ayarlarınıza eklersiniz.

BYOK aktif olduğunda:

**Özellik kapsamı:** Seçtiğiniz model GitHub Copilot Chat içinde kullanılır. Agent modunda, BYOK ana konuşmayı güçlendirir, ancak kod uygulama veya diğer araç çağrıları gibi belirli eylemler hala bu görevler için optimize edilmiş GitHub barındırılan modelleri kullanabilir. Bu yerleşik modeller BYOK sağlayıcınızdan geçmez.

**Güvenlik süreçleri:** Hangi sağlayıcı aktif olursa olsun, yanıtlar sonuçlar size gösterilmeden önce GitHub'ın güvenlik sistemlerinden, içerik filtreleme dahil olmak üzere geçer.

**Kalite değerlendirmeleri:** Öneriler, seçtiğiniz sağlayıcının güçlü yönlerine ve eğitim kapsamına bağlı olarak değişebilir.

**Veri işleme:** BYOK kullanırken, prompt'larınız ve yanıtlarınız seçtiğiniz sağlayıcıya iletilir ve sağlayıcının veri saklama ve gizlilik politikalarına tabi olabilir. GitHub bu veriyi güvenlik filtreleme için geçici olarak işler ancak BYOK konuşma içeriğini oturum süresi ötesinde saklamaz.

**Sorumluluklarınız:** Aşağıdakilerden siz sorumlusunuz:

- Sağlayıcı API anahtar güvenliği
- Kullanım maliyetleri veya kotalar
- Çıktı doğrulama
- Seçtiğiniz modelin güvenlik ve kalite gereksinimlerinizi karşılayıp karşılamadığını değerlendirme
- Seçtiğiniz sağlayıcının şartlarına uyum
- Seçtiğiniz modelin geçerli yasalara uyup uymadığını belirleme
- İnsanların etkilediği kararlar almak için kullanmadan önce herhangi bir çıktıyı bir insanın gözden geçirmesini sağlama

**İhracat kısıtlamaları:** Belirli AI modelleri ihracat kontrolüne tabi olabilir. Seçtiğiniz sağlayıcı ve modelin yargı alanınızda kullanım için yetkilendirildiğini doğrulayın.

BYOK, kuruluşunuzun ihtiyaçlarına en uygun dil modelini seçmesine olanak tanırken GitHub'ın güvenlik altyapısından faydalanmasını sağlar. Model performansı ve güvenlik özelliklerinin sağlayıcıya bağlı olduğunu unutmayın.

### GitHub Copilot Chat Kullanım Senaryoları

GitHub Copilot Chat, çeşitli senaryolarda kodlama yardımı sağlayabilir.

#### Unit Test Durumları Oluşturma

Copilot Chat, editörde açık olan kod veya editörde vurguladığınız kod parçacığı temelinde kod parçacıkları oluşturarak unit test durumları yazmanıza yardımcı olabilir. Bu, tekrarlayan görevlerde daha az zaman harcamanıza yardımcı olabilir. Örneğin, belirli bir fonksiyon için test durumu yazıyorsanız, Copilot Chat fonksiyonun imzası ve gövdesi temelinde olası giriş parametreleri ve beklenen çıkış değerleri önerebilir. Copilot Chat ayrıca kodun bağlamı ve semantiği temelinde fonksiyonun doğru çalıştığından emin olan iddialar önerebilir.

Copilot Chat ayrıca manuel olarak tanımlaması zor olan uç durumlar ve sınır koşulları için test durumları önerebilir. Örneğin, Copilot Chat hata işleme, null değerler veya beklenmeyen giriş türleri için test durumları önerebilir, kodunuzun sağlam ve dayanıklı olduğundan emin olmanıza yardımcı olur. Ancak, oluşturulan test durumlarının tüm olası senaryoları kapsamayabileceğini ve kod kalitesini sağlamak için manuel test ve kod incelemesinin hala gerekli olduğunu unutmamak önemlidir. Unit test durumları oluşturma hakkında daha fazla bilgi için [Kodunuz Hakkında GitHub Copilot Chat Soruları Sorma](link) bölümüne bakın.

#### Kodu Açıklamak ve İyileştirmeler Önermek

Copilot Chat, seçili kodu doğal dil açıklamaları oluşturarak açıklayabilir. Bu, kodun davranışını anlamak veya kodun nasıl çalıştığını anlaması gereken teknik olmayan paydaşlar için yararlı olabilir. Örneğin, kod editöründe bir fonksiyon veya kod bloğu seçerseniz, Copilot Chat kodun ne yaptığını ve genel sistemde nasıl uyduğunu doğal dil açıklaması oluşturabilir. Bu, fonksiyonun giriş ve çıkış parametreleri, bağımlılıkları ve daha büyük uygulamadaki amacı gibi bilgileri içerebilir.

Copilot Chat ayrıca seçili kod için potansiyel iyileştirmeler önerebilir, örneğin hataların ve uç durumların iyileştirilmiş işlenmesi veya kodun daha okunabilir olması için mantıksal akış değişiklikleri.

Açıklamalar ve ilgili dokümantasyon oluşturarak, Copilot Chat seçili kodu anlamanıza yardımcı olabilir, işbirliğini iyileştirir ve daha etkili yazılım geliştirmeye yol açar. Ancak, oluşturulan açıklamaların ve dokümantasyonun her zaman doğru veya tam olmayabileceğini, bu nedenle Copilot Chat'in çıktısını gözden geçirmeniz ve bazen düzeltmeniz gerektiğini unutmamak önemlidir.

#### Kod Düzeltmeleri Önermek

Copilot Chat, kodunuzdaki hatalar için düzeltmeler önerebilir, hata veya sorunun bağlamı temelinde kod parçacıkları ve çözümler önererek. Bu, bir hatanın kök nedenini belirlemede zorlanıyorsanız veya düzeltmenin en iyi yolunda rehberliğe ihtiyacınız varsa yararlı olabilir. Örneğin, kodunuz bir hata mesajı veya uyarı üretirse, Copilot Chat hata mesajı, kodun sözdizimi ve çevreleyen kod temelinde olası düzeltmeler önerebilir.

Copilot Chat sorunu çözebilecek değişkenler, kontrol yapıları veya fonksiyon çağrılarında değişiklikler önerebilir ve kod tabanına dahil edilebilecek kod parçacıkları oluşturabilir. Ancak, önerilen düzeltmelerin her zaman optimal veya tam olmayabileceğini, bu nedenle önerileri gözden geçirmeniz ve test etmeniz gerektiğini unutmamak önemlidir.

#### Kodlama Sorularına Yanıt Vermek

Copilot Chat'ten belirli kodlama sorunları hakkında yardım veya açıklama isteyebilir ve doğal dil formatında veya kod parçacığı formatında yanıtlar alabilirsiniz.

Copilot Chat tarafından oluşturulan yanıt, modelin eğitim veri setini kullanarak sorularınızı yanıtlar.

Bu, programcılar için ortak kodlama görevleri ve zorlukları için rehberlik ve destek sağlayabilen yararlı bir araç olabilir.

### GitHub Copilot Chat için Performansı İyileştirme

Copilot Chat, kod oluşturma, kod analizi ve kod düzeltmeleri gibi geniş bir pratik uygulama yelpazesini destekleyebilir, her biri farklı performans metrikleri ve azaltma stratejileriyle. Copilot Chat'in performansını geliştirmek ve bazı sınırlamalarını ele almak için çeşitli önlemler benimseyebilirsiniz. Copilot Chat'in sınırlamaları hakkında daha fazla bilgi için [GitHub Copilot Chat Sınırlamaları](link) bölümüne bakın.

#### Prompt'larınızı Konuda Tutun

Copilot Chat, yalnızca kodlama ile ilgili sorguları ele almak üzere tasarlanmıştır. Bu nedenle, prompt'u kodlama soruları veya görevleriyle sınırlamak modelin çıktı kalitesini artırabilir.

#### Copilot Chat'i Bir Araç Olarak Kullanın, Değiştirme Olarak Değil

Copilot Chat kod oluşturmak için güçlü bir araç olsa da, insan programlamasının yerine geçmek yerine bir araç olarak kullanmak önemlidir. Copilot Chat tarafından oluşturulan kodu her zaman gözden geçirmeli ve test etmeli, gereksinimlerinizi karşıladığından ve hatalar veya güvenlik endişelerinden arındırılmış olduğundan emin olmalısınız.

#### Güvenli Kodlama ve Kod İncelemesi Uygulamalarını Kullanın

Copilot Chat sözdizimsel olarak doğru kod oluşturabilirken, her zaman güvenli olmayabilir. Sabit kodlanmış şifrelerden kaçınma veya SQL enjeksiyonu güvenlik açıkları gibi güvenli kodlama için en iyi uygulamaları her zaman takip etmeli, ayrıca Copilot Chat'in sınırlamalarını ele almak için kod incelemesi en iyi uygulamalarını takip etmelisiniz.

#### Geri Bildirim Sağlayın

Copilot Chat ile herhangi bir sorun veya sınırlama ile karşılaşırsanız, IDE'nizin Copilot Chat arayüzündeki geri bildirim paylaşma bağlantısı aracılığıyla geri bildirim sağlamanızı öneririz. Bu, geliştiricilerin aracı iyileştirmesine ve herhangi bir endişe veya sınırlamayı ele almasına yardımcı olabilir.

#### Güncel Kalın

Copilot Chat yeni bir teknolojidir ve zamanla evrilebilir. Aracın herhangi bir güncellemesi veya değişikliğiyle, ayrıca ortaya çıkabilecek yeni güvenlik riskleri veya en iyi uygulamalarla güncel kalmalısınız. Otomatik uzantı güncellemeleri Visual Studio Code, Visual Studio ve JetBrains IDE paketinde varsayılan olarak etkindir. GitHub'da GitHub Copilot Chat için her zaman en son ürün deneyimine erişiminiz olacaktır. Otomatik güncellemeler etkinse, IDE'nizi açtığınızda Copilot Chat otomatik olarak en son sürüme güncellenecektir. IDE'nizdeki otomatik güncellemeler hakkında daha fazla bilgi için Visual Studio Code dokümantasyonuna, Visual Studio dokümantasyonuna ve JetBrains IDE'niz için dokümantasyona bakın.

### GitHub Copilot Chat Sınırlamaları

Kod tabanınız ve giriş verileriniz gibi faktörlere bağlı olarak, Copilot Chat kullanırken farklı performans seviyeleri yaşayabilirsiniz. Aşağıdaki bilgiler, Copilot Chat'e uygulandıkları şekilde sistem sınırlamaları ve performans hakkında temel kavramları anlamanıza yardımcı olmak üzere tasarlanmıştır.

#### Sınırlı Kapsam

Copilot Chat büyük bir kod gövdesi üzerinde eğitilmiş olsa da, hala sınırlı bir kapsama sahiptir ve daha karmaşık kod yapıları veya belirsiz programlama dillerini işleyemeyebilir. Her dil için, aldığınız önerilerin kalitesi o dil için eğitim verilerinin hacmine ve çeşitliliğine bağlı olabilir. Örneğin, JavaScript genel repository'lerde iyi temsil edilir ve GitHub Copilot'un en iyi desteklenen dillerinden biridir. Genel repository'lerde daha az temsil edilen diller, Copilot Chat'in yardım sağlaması için daha zor olabilir. Ayrıca, Copilot Chat yalnızca yazılan kodun bağlamı temelinde kod önerebilir, bu nedenle daha büyük tasarım veya mimari sorunları belirleyemeyebilir.

#### Potansiyel Önyargılar

Copilot'un eğitim verileri mevcut kod repository'lerinden çekilir, bu da aracın devam ettirebileceği önyargılar ve hatalar içerebilir. Ayrıca, Copilot Chat belirli programlama dilleri veya kodlama stillerine önyargılı olabilir, bu da suboptimal veya eksik kod önerilerine yol açabilir.

#### Güvenlik Riskleri

Copilot Chat yazılan kodun bağlamı temelinde kod oluşturur, bu da dikkatli kullanılmazsa hassas bilgileri veya güvenlik açıklarını ortaya çıkarabilir. Güvenlik duyarlı uygulamalar için Copilot Chat kullanarak kod oluştururken dikkatli olmalı ve oluşturulan kodu her zaman kapsamlı bir şekilde gözden geçirmeli ve test etmelisiniz.

#### Genel Kodla Eşleşmeler

Copilot Chat yeni kod oluşturabilir, bunu olasılıksal bir şekilde yapar. Eğitim setindeki kodla eşleşme olasılığı düşük olsa da, bir Copilot Chat önerisi eğitim setindeki kodla eşleşen bazı kod parçacıkları içerebilir.

Copilot Chat, GitHub repository'lerinde genel kodla eşleşmeleri engelleyen filtreler kullanır, ancak bağımsız olarak ortaya çıkarmadığınız materyali kullanan herhangi bir kod yazdığınızda aldığınız önlemlerle aynı önlemleri almalısınız, uygunluğunu sağlamak için önlemler dahil. Bunlar arasında titiz test, IP taraması ve güvenlik güvenlik açıkları için kontrol bulunur. IDE'nizin veya editörünüzün oluşturulan kodu gözden geçirmeden önce otomatik olarak derlemediğinden veya çalıştırmadığından emin olun.

#### Yanlış Kod

Copilot Chat'in sınırlamalarından biri, geçerli görünen ancak aslında semantik veya sözdizimsel olarak doğru olmayabilecek veya geliştiricinin niyetini doğru yansıtmayabilecek kod oluşturmasıdır. Yanlış kod riskini azaltmak için, özellikle kritik veya hassas uygulamalarla uğraşırken oluşturulan kodu dikkatle gözden geçirmeli ve test etmelisiniz. Ayrıca, oluşturulan kodun en iyi uygulamalara ve tasarım desenlerine uyduğundan ve kod tabanının genel mimarisi ve stiline uyduğundan emin olmalısınız.

#### Kodlama Dışı Konulara Yanlış Yanıtlar

Copilot Chat, kodlama dışı soruları yanıt vermek üzere tasarlanmamıştır ve bu nedenle bu bağlamlarda yanıtları her zaman doğru veya yardımcı olmayabilir. Bir kullanıcı Copilot Chat'e kodlama dışı bir soru sorarsa, alakasız veya anlamsız bir yanıt oluşturabilir veya basitçe yararlı bir yanıt sağlayamayacağını belirtebilir.

# Agent Yetenekleri Hakkında

Yetenekler (Skills), Copilot'un özel görevleri gerçekleştirmesini sağlar.

### Bu Özelliği Kimler Kullanabilir?

Copilot cloud agent, GitHub Copilot Pro, GitHub Copilot Pro+, GitHub Copilot Business ve GitHub Copilot Enterprise planları ile kullanılabilir. Agent, GitHub'da depolanan tüm repository'lerde kullanılabilir; yönetilen kullanıcı hesapları tarafından sahip olunan ve açıkça devre dışı bırakılan repository'ler hariç.

GitHub Copilot CLI, tüm Copilot planları ile kullanılabilir. Copilot'u bir kuruluştan alıyorsanız, kuruluşun ayarlarında Copilot CLI politikası etkinleştirilmelidir.

> **Not**
> Agent yetenekleri, Copilot cloud agent, GitHub Copilot CLI ve Visual Studio Code'daki agent mode ile çalışır.

### Agent Yetenekleri Nedir?

Agent yetenekleri, Copilot'un özel görevlerdeki performansını iyileştirmek için ilgili olduğunda yükleyebileceği talimatlar, scriptler ve kaynaklar içeren dosya klasörleridir. Agent Skills (Agent Yetenekleri) belirtimi, çeşitli farklı yapay zeka sistemleri tarafından kullanılan açık bir standarttır.

Copilot'a belirli, tekrarlanabilir bir şekilde görevleri gerçekleştirmesini öğretmek için kendi yeteneklerinizi oluşturabilirsiniz; veya çevrimiçi olarak paylaşılan yetenekleri kullanabilirsiniz (örneğin, anthropics/skills repository'si veya GitHub'ın topluluk tarafından oluşturulan github/awesome-copilot koleksiyonu).

Ayrıca GitHub CLI'da `gh skill` komutunu kullanarak GitHub repository'lerinden yetenekleri keşfedebilir ve yükleyebilirsiniz. Daha fazla bilgi için [GitHub Copilot için Agent Yetenekleri Ekleme](link) bölümüne bakın.

Copilot şunları destekler:

- **Proje yetenekleri**, repository'nizde depolanan (.github/skills, .claude/skills veya .agents/skills)
- **Kişisel yetenekler**, ana dizininizde depolanan ve projeler arasında paylaşılan (~/.copilot/skills veya ~/.agents/skills)
- Kuruluş düzeyinde ve kurumsal düzey yetenekler için destek yakında gelecek

## GitHub Copilot için Agent Yetenekleri Ekleme

Copilot'un gelen özel görevlerde davranışını ve yeteneklerini değiştirebilirsiniz.

> **Not**
> Agent yetenekleri, Copilot cloud agent, GitHub Copilot CLI ve Visual Studio Code'daki agent mode ile çalışır.

Agent yetenekleri, Copilot'un özel görevlerdeki performansını iyileştirmek için ilgili olduğunda yükleyebileceği talimatlar, scriptler ve kaynaklar içeren dosya klasörleridir. Daha fazla bilgi için [Agent Yetenekleri Hakkında](link) bölümüne bakın.

### Yetenek Oluşturma ve Ekleme

Bir agent yeteneği oluşturmak için bir SKILL.md dosyası yazarsınız ve isteğe bağlı olarak, SKILL.md talimatlarında referans verdiğiniz ek Markdown dosyaları veya scriptler gibi diğer kaynaklar da yazabilirsiniz.

Henüz yapmadıysanız, aşağıdaki konumlardan birinde bir yetenekler dizini oluşturun. Bu, yeteneğinizi ve gelecekte oluşturmak isteyebileceğiniz diğerlerini bulacağınız yerdir.

**Proje yetenekleri** için, tek bir repository'ye özgü olarak, repository'nizde bir `.github/skills`, `.claude/skills` veya `.agents/skills` dizini oluşturun.

**Kişisel yetenekler** için, projeler arasında paylaşılan, yerel ana dizininizde bir `~/.copilot/skills` veya `~/.agents/skills` dizini oluşturun.

Yetenekler dizini içinde, yeni yeteneğiniz için bir alt dizin oluşturun. Her yeteneğin kendi dizini olmalıdır (örneğin, `.github/skills/webapp-testing`).

Yetenek alt dizini adları küçük harfli olmalı ve boşluklar için kısa çizgiler kullanmalıdır.

Yetenek alt dizininizde, yeteneğinizin talimatlarını içeren bir SKILL.md dosyası oluşturun.

> **Önemli**
> Yetenek dosyalarının adı SKILL.md olmalıdır.

SKILL.md dosyaları YAML ön metinli Markdown dosyalarıdır. En basit formunda şunları içerirler:

**YAML ön metni:**
- `name` (required): Yetenek için benzersiz bir tanımlayıcı. Bu küçük harfli olmalı, boşluklar için kısa çizgiler kullanmalıdır. Genellikle bu, yeteneğin dizin adıyla eşleşir.
- `description` (required): Yeteneğin ne yaptığı ve Copilot'un ne zaman kullanması gerektiğinin açıklaması.
- `license` (optional): Bu yeteneğe uygulanan lisans açıklaması.

**Markdown gövdesi**, Copilot'un takip etmesi gereken talimatlar, örnekler ve yönergeler içerir.

İsteğe bağlı olarak, yeteneğinizin dizinine scriptler, örnekler veya diğer kaynaklar ekleyin.

Daha fazla bilgi için ["Yeteneğin komut dosyası çalıştırmasını etkinleştirme"](#yetenegin-komut-dosyasi-calistirilmasini-etkinlestirme) bölümüne bakın.

### Örnek SKILL.md Dosyası

Proje yeteneği için bu dosya, repository'nizin `.github/skills/github-actions-failure-debugging` dizininde bulunurdu.

Kişisel yetenek için bu dosya, `~/.copilot/skills/github-actions-failure-debugging` dizininde bulunurdu.

```yaml
---
name: github-actions-failure-debugging
description: GitHub Actions workflow'larının hatasını ayıklamaya yönelik rehber. GitHub Actions workflow'larının hatasını ayıklaması istendiğinde bunu kullanın.
---

Pull request'te başarısız olan GitHub Actions workflow'larının hatasını ayıklamak için aşağıdaki süreci izleyin ve GitHub MCP Server'dan sağlanan araçları kullanın:

1. Pull request için son workflow çalıştırmalarını ve durumlarını aramak için `list_workflow_runs` aracını kullanın
2. Başarısız işler için günlüklerin AI özetini almak üzere `summarize_job_log_failures` aracını kullanın, böylece binlerce satırlık günlükleri konteks pencerenizi doldurma riski olmadan anlayabilirsiniz
3. Daha fazla bilgiye ihtiyacınız varsa, tam ve ayrıntılı başarısızlık günlüklerini almak için `get_job_logs` veya `get_workflow_run_logs` aracını kullanın
4. Hatayı kendi ortamınızda yeniden oluşturmayı deneyin
5. Başarısız derlemesini düzeltin. Hatayı kendiniz yeniden oluşturabilirdiyseniz, değişikliklerinizi işlemeden önce düzeltildiğinden emin olun
```

### Yeteneğin Komut Dosyası Çalıştırılmasını Etkinleştirme

Bir yetenek çağrıldığında, Copilot otomatik olarak yeteneğin dizinindeki tüm dosyaları keşfeder ve bunları yeteneğin talimatlarının yanında kullanılabilir hale getirir. Bu, yeteneğin dizinine scriptler veya diğer kaynaklar dahil edebileceğiniz ve bunları SKILL.md talimatlarında referans verebileceğiniz anlamına gelir.

Script çalıştıran bir yetenek oluşturmak için:

1. **Scripti yeteneğin dizinine ekleyin.** Örneğin, SVG resimlerini PNG'ye dönüştürmek için bir yetenek aşağıdaki yapıya sahip olabilir:

```
.github/skills/image-convert/
├── SKILL.md
└── convert-svg-to-png.sh
```

2. **İsteğe bağlı olarak yeteneğin gereken araçlarını önceden onaylayın.** SKILL.md ön metninizde, Copilot'un her seferinde onay istemeden kullanabileceği araçları listelemek için `allowed-tools` alanını kullanabilirsiniz. Bir araç `allowed-tools` alanında listelenmezse, Copilot kullanmadan önce sizden izin ister.

```yaml
---
name: image-convert
description: SVG resimlerini PNG formatına dönüştürür. SVG dosyalarını dönüştürmesi istendiğinde kullanın.
allowed-tools: shell
---
```

> **Uyarı**
> Shell veya bash araçlarını yalnızca bu yeteneği ve referans verdiği scriptleri gözden geçirdiyseniz ve kaynağına tam olarak güveniyorsanız önceden onaylayın. Shell veya bash'i allowed-tools'ta önceden onaylamak, terminal komutlarını çalıştırma için onay adımını kaldırır ve saldırgan kontrollü yeteneklerin veya prompt injection'ların ortamınızda rasgele komutları yürütmesine izin verebilir. Şüpheniz varsa, shell ve bash'i allowed-tools'tan çıkarın, böylece Copilot terminal komutlarını çalıştırmadan önce açık onayınızı istemesi gerekir.

3. **SKILL.md'nin Markdown gövdesinde Copilot'a scripti nasıl kullanacağını söyleyen talimatlar yazın.** SVG'yi PNG'ye dönüştürmesi istendiğinde, bu yeteneğin temel dizininden `convert-svg-to-png.sh` scriptini çalıştırın, giriş SVG dosyası yolunu ilk argüman olarak geçirin.

### Başka Biri Tarafından Oluşturulan Yeteneği Ekleme

Kendi yeteneklerinizi oluşturmaya ek olarak, diğer kişiler tarafından oluşturulan yetenekleri de ekleyebilirsiniz.

> **İpucu**
> Ayrıca GitHub CLI'da `gh skill` komutunu kullanarak agent yeteneklerini arayabilir, yükleyebilir, güncelleyebilir ve yayınlayabilirsiniz. Daha fazla bilgi için [GitHub Copilot için Agent Yetenekleri Ekleme](link) bölümüne bakın.

1. Yetenek dizinini indirin (yani, SKILL.md dosyası ve isteğe bağlı olarak diğer dosyalar ve alt dizinler içeren bir dizin).

   Örneğin, Awesome GitHub Copilot repository'sinden bir yetenek indirin: https://awesome-copilot.github.com/skills/

2. Bir .zip dosyası indirdiyseniz, bunu açın.

3. Yetenek dizinini gerekli konuma taşıyın:

   - **Proje yetenekleri** için, tek bir repository'ye özgü: repository'nizde `.github/skills`, `.claude/skills` veya `.agents/skills`
   - **Kişisel yetenekler** için, projeler arasında paylaşılan: yerel ana dizininizde `~/.copilot/skills` veya `~/.agents/skills`

### GitHub CLI ile Yetenekleri Yönetme

> **Not**
> `gh skill` genel önizlemededir ve değişikliğe tabi olabilir. Kullanmak için GitHub CLI'yı sürüm 2.90.0 veya üzeri olarak güncelleyin.

GitHub CLI'da `gh skill` komutunu kullanarak GitHub repository'lerinden agent yeteneklerini keşfedebilir, yükleyebilir, güncelleyebilir ve yayınlayabilirsiniz.

`gh skill` alt komutlarının tam listesi için `gh skill --help` komutunu çalıştırın veya GitHub CLI manuel sayfasının `gh skill` bölümüne bakın.

#### Yetenekleri Yükleme

Yetenekleri arayabilir, önizlemesini görebilir ve GitHub repository'lerinden yükleyebilirsiniz.

> **Uyarı**
> Yetenekler GitHub tarafından doğrulanmaz ve prompt injection'ları, gizli talimatları veya kötü amaçlı scriptleri içerebilir. Yüklenmeden önce her zaman `gh skill preview` komutunu kullanarak yeteneğin içeriğini inceleyin.

**Konuya göre yetenekleri arayın:**

```bash
gh skill search TOPIC
```

**Yüklenmeden önce yeteneği incelemek için önizlemesini yapın.** Bu, yeteneğin SKILL.md ve dosya ağacını terminal'de hiçbir şey yüklemeden görüntüler:

```bash
gh skill preview OWNER/REPOSITORY SKILL
```

**Yetenek yükleyin.** Tamamen etkileşimli bir akış için `gh skill install` komutunu hiç argüman olmadan çalıştırabilir veya yeteneklerini etkileşimli olarak incelemek için bir repository belirtebilirsiniz:

```bash
gh skill install OWNER/REPOSITORY
```

Belirli bir yeteneği doğrudan yüklemek için:

```bash
gh skill install OWNER/REPOSITORY SKILL
```

Örneğin, github/awesome-copilot repository'sinden bir yetenek yüklemek için:

```bash
gh skill install github/awesome-copilot documentation-writer
```

Belirli bir sürümü @TAG veya @SHA kullanarak yükleyebilirsiniz:

```bash
gh skill install github/awesome-copilot documentation-writer@v1.2.0
```

Yeteneği belirli bir sürüme kilitlemek (veya commit SHA'ya) böylece güncellemelerden atlanacak şekilde, `--pin` komutunu kullanın:

```bash
gh skill install github/awesome-copilot documentation-writer --pin v1.2.0
```

> **Not**
> @VERSION sözdizimi ve --pin bayrağı birbirini dışlar. Birini veya diğerini kullanın, ikisini birden değil.

Belirli bir agent host için yetenek yüklemek için `--agent` bayrağını kullanın. Kurulum kapsamını kontrol etmek için `--scope` kullanın:

```bash
gh skill install github/awesome-copilot documentation-writer --agent claude-code --scope user
```

Yetenekler otomatik olarak agent host'unuz için doğru dizine yüklenir. Varsayılan olarak, yetenekler Copilot için proje kapsamında yüklenir.

#### Yetenekleri Güncelleme

`gh skill` ile bir yetenek yüklediğinizde, provenance meta verileri yeteneğin SKILL.md ön metininde yazılır; kaynak repository, ref ve ağaç SHA dahil. `gh skill update` komutu, upstream değişiklikleri kontrol etmek için bu meta verileri kullanır.

**Etkileşimli olarak güncellemeleri kontrol edin:**

```bash
gh skill update
```

**Belirli bir yeteneği güncelleyin:**

```bash
gh skill update SKILL
```

**Tüm yüklenmiş yetenekleri sorulmadan güncelleyin:**

```bash
gh skill update --all
```

Sabitlenmiş yetenekler güncellemeler sırasında atlanır. Sabitlenmiş bir yeteneği güncellemek için, yeni `--pin` değeri ile yeniden yükleyin.

#### Yetenekleri Yayınlama

Yetenekler repository'sini yönetiyorsanız, GitHub CLI kullanarak yeteneklerinizi doğrulayabilir ve yayınlayabilirsiniz.

Yayınlamadan önce yeteneklerinizi Agent Skills belirtimi'ne karşı doğrulamak ve tag koruması, gizli tarama ve kod taraması gibi uzak ayarları kontrol etmek için `--dry-run` kullanın:

```bash
gh skill publish --dry-run
```

Yetenek dosyalarındaki meta veri sorunlarını otomatik olarak düzeltmek için `--fix` kullanın. Bu, yeteneklerinizi yayınlamaz:

```bash
gh skill publish --fix
```

Yeteneklerinizi doğrulayın ve yayınlayın:

```bash
gh skill publish
```

### Copilot, Agent Yeteneklerini Nasıl Kullanır?

Görevleri gerçekleştirirken, Copilot yetenek yeteneğinin açıklamasına ve prompt'unuza dayalı olarak yeteneklerinizi ne zaman kullanacağına karar verecektir.

Copilot bir yetenek kullanmayı seçtiğinde, SKILL.md dosyası agent'ın bağlamına enjekte edilecek, agent'a talimatlarınıza erişim verecektir. Daha sonra bu talimatları takip edebilir ve yetenek dizinine dahil etmiş olabileceğiniz scriptleri veya örnekleri kullanabilir.

### Yetenekler ve Özel Talimatlar Arasındaki Fark

Repository'nizde Copilot'a nasıl çalışacağını ve belirli görevleri nasıl gerçekleştireceğini öğretmek için yetenekleri ve özel talimatları da kullanabilirsiniz.

Neredeyse her görev için ilgili basit talimatlar (örneğin, repository'nizin kodlama standartları hakkında bilgiler) için özel talimatları kullanmanızı, Copilot'un yalnızca ilgili olduğunda erişmesi gereken daha detaylı talimatlar için yetenekleri kullanmanızı önerilir.


