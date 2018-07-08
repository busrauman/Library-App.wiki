Welcome to the Library-App wiki!
# Kütüphane Uygulaması
Kütüphane Uygulaması, Spring boot framework'u ortamında geliştirilmiş GPL-3 Lisansına sahip özgür bir kitap kayıt  uygulmasıdır.
# Uygulamanın Çalıştırılması için Gerekli Kurulumlar
Uygulamanın çalıştırılabilmesi için Java 8 ve Maven'ın kurulu olması gerekmektedir.
`$ java -v`
komutu ile java'nın kurulu olup olmadığını kontrol edelim çıktımız aşağıdaki gibiyse java kuruludur. 
> java version "1.8.0_74"
Java(TM) SE Runtime Environment (build 1.8.0_74-b02)
Java HotSpot(TM) 64-Bit Server VM (build 25.74-b02, mixed mode)

Eğer bu komutta hata aldıysanız java'nın kurulumunu gerçekleştirmemiz gerekmektedir. Bunun için ise aşağıdaki komutlar ile java'yı kuralım. (Ubuntu dağıtımı için)

`$ sudo apt-get install openjdk-8-jre`
### Ubuntu için kurulum
`$ sudo apt-get install maven`
Kurulum işleminin eksiksiz şekilde tamamlandığını görmek için 
`$ mvn -version`  komutu ile maven versiyonumuzu kontrol edelim. Çıktımızda mvn komutu bulunamadı diye bir şey yok ise kurulumu tamamlamış oluyoruz.
### Postgresql Kurulumu

İlişkisel veritabanı bağlantısı için Postgresql kullandım. Tabi ki bunu kaynak kodda bir kaç değişiklik yaparak sizler de değiştirip farklı veritabanı sağlayıcılarını kullanabilirsiniz. Localhost ile bağlandığım için Postgresql'i bilgisayarımıza kurulumunu nasıl yapacağımıza bakalım.
Yine ubuntu dağıtımı için aşağıdaki komutu yazarak 9.4 versiyonunun kurulumunu gerçekleştirelim. 

`$ sudo apt-get update` (ilk önce güncellme alalım)

`$ sudo apt-get install postgresql postgresql-contrib` (contrib paket birkaç ek özellikler ve fonksiyonlar içeren pakettir.)

`$ sudo -i -u postgres ` 
komutu ile postgres kullanıcısına geçiş yapalım çünkü kendi kullanıcımızı henüz postgresql'de yetkilendirmedik. Arkasından
`$ psql ` 

komutu ile postgrsql'in komut satırına geçiş yapalım. Burda postgre kullanıcısı için parola değişikliği yapalım bu parola ve kullanıcı ile uygulamamız veritabanı bağlantısını sağlayacaktır. 

`\password `

komutu ile parola değişikliğimizi yapalım.

` \q  ` komutu ile de çıkış yapalım.

```
src/main/resources/application.properties dosyasında veritabanı ayarlarımızı güncelleyelim.
spring.datasource.username=postgres
spring.datasource.password=your_password
```

> Eğer başka bir veritabanı kullanmak isterseniz kaynak kod içersinde anadizinde bulunan **pom.xml**  dosyasına kullanmak istediğiniz veritabanı driver bağımlılığını ekleyip ardından **src/main/resources** dizininde bulunan **application.properties** dosyasında **spring.datasource.url** değişkenini kullandığınız driver ile güncelleyip parola ve kullanıcı adını, farklı ise, değiştirip kullanabilirsiniz.

# Projenin Çalıştırılması
İki şekilde projemizi çalışır hale getirebilir. 
1. Uygulamamızı .jar dosyası üzerinden 
2. Maven ile spring boot uygulamasını çalıştırarak 
İlk olarak uygulamamızdan jar dosyasını elde edebilmek için terminalden proje dizinimize gidelim.

`mvn install`

komutu ile projede kullanılan bağımlılıklar yerel depomuza yükler. ./target dizini altında jar dosyasını oluşturur. Oluşan jar dosyası ile aşağıdaki komutla projemizi çalışır hale getirebiliriz.

`java -jar ./target/<your_jar_file>` (hala proje dizindeyiz.)

2. yöntem de ise yine projemizin ana dizininde 

`mvn spring-boot:run` 

komutu ile projeyi çalıştırabiliriz.
Tarayıcımızdan **localhost:8080/library** şeklinde uygulamayı kullanmaya başlayabilirsiniz.
```
Kullanıcı Mail adresi = admin@email.com
Kullanıcı Parolası = 1
```

***
Projemiz varsayılan olarak 8080 portuyla çalışamaya başlayacaktır. Bu port kullanılmıyor ise sıkıntı olmayacaktır.
src/main/resources dizini altında application.properties dosyasında server.port=<port_num> değerini atayabilirsiniz.







