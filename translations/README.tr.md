# Telegram Scraper: Telegram üye çekme, üye ekleme, toplu mesaj ve grup bulma

[English](../README.md) · [Русский](../translations/README.ru.md) · **Türkçe** · [Português](../translations/README.pt.md) · [Español](../translations/README.es.md) · [العربية](../translations/README.ar.md) · [فارسی](../translations/README.fa.md) · [हिन्दी](../translations/README.hi.md) · [Bahasa Indonesia](../translations/README.id.md) · [Українська](../translations/README.uk.md) · [Tiếng Việt](../translations/README.vi.md) · [简体中文](../translations/README.zh-CN.md)

**Telegram Scraper** konunuzla ilgili Telegram gruplarını bulur, bir grubun üyelerini dosyaya kaydeder, onları kendi grubunuza ekler, bütün bir listeye tek mesaj gönderir ve biri seçtiğiniz kelimelerden birini yazınca size haber verir. Kendi bilgisayarınızda veya telefonunuzda, kendi Telegram hesabınızla çalışır. Bir kez ödersiniz, abonelik yoktur.

> Bu sayfa programın ne yaptığını gösterir. Program ücretlidir ve bu depoda bulunmaz.

**[Uygulamayı görün](https://telegramscraper.shop/telegram-scraper-app)** · **[Fiyatlar](https://telegramscraper.shop/pricing)** · **[Telegram'dan bize yazın: @AkibHridoy](https://t.me/AkibHridoy)** · **[Türkçe site](https://telegramscraper.shop/tr/)**

[![Bir Telegram grubundan çekilen üyelerin adları ve kullanıcı adları](https://telegramscraper.shop/assets/app/people-wide.webp)](https://telegramscraper.shop/telegram-scraper-app)

*Resimlerdeki kişilerin hiçbiri gerçek değildir.*

## Neler yapar

### Telegram grubundan üye çekme

Grubun bağlantısını yapıştırın, üyelerini alın: ad, @kullanıcıadı ve ID. Dosya CSV, TXT veya JSON olur, uygulamada Excel de vardır. Açık listelerde testlerimizde üyelerin yaklaşık %98'i geldi, grup başına en fazla 10.000 kişi, çünkü Telegram listeyi orada keser. Liste gizliyse, yazan, adı geçen veya gruba katılan kişileri alırsınız.

### Kanaldan üye çekme: yorum yapanlar

Telegram bir kanalın abonelerini yalnızca yöneticilerine gösterir. Alabileceğiniz kişiler, gönderilere yorum yazanlar ve kanala bağlı grubun üyeleridir.

### Telegram üye ekleme: listeden kendi grubunuza

Kişileri tek tek, arada bekleyerek ekler ve her biri için sonucu gösterir: eklendi, ayarları izin vermiyor veya zaten grupta.

[![Telegram üye ekleme: listeden kendi grubunuza](https://telegramscraper.shop/assets/app/adding-wide.webp)](https://telegramscraper.shop/adder)

### Telegram toplu mesaj gönderme

Mesajı bir kez yazın. Kişilere sırayla gider, kimse iki kez almaz ve durdurursanız sonra kaldığı yerden devam eder.

[![Telegram toplu mesaj gönderme](https://telegramscraper.shop/assets/app/message-wide.webp)](https://telegramscraper.shop/sender)

### Konuya göre Telegram grubu bulma

Bir konu yazın. Program Telegram'da farklı yazılışlarla da arar ve her grubun kaç kişi olduğunu gösterir.

[![Konuya göre Telegram grubu bulma](https://telegramscraper.shop/assets/app/find-wide.webp)](https://telegramscraper.shop/ai-telegram-scraper)

### Anahtar kelime bildirimleri

Grupları ve kelimeleri seçin. Biri bu kelimelerden birini yazınca hemen haberiniz olur. Yapay zekâ gerekmez, aylık ücret yoktur.

## İki sürüm

| | Uygulama | Terminal sürümü |
|---|---|---|
| Kullanım | Düğmeler ve resimler | Numaralı menü |
| Sistemler | Windows, Mac, Linux, Android | Windows, Mac, Linux, Android (Termux) |
| Kurulum | Tek dosya | Python 3.8 veya üstü ve bir kurulum betiği |
| Tek gönderiyi birçok gruba atma, katılma isteklerini kontrol etme | Var | Yok |
| Kaynak kodu | Yok | Var, değiştirebileceğiniz Python kodu |

Bunlar iki ayrı üründür. Her biri ayrı satın alınır.

## Fiyatlar

| | Tek seferlik ödeme |
|---|---|
| Terminal sürümü, bütün sistemler, kaynak koduyla | **$80** |
| Uygulama, Linux | **$100** |
| Uygulama, Windows | **$120** |
| Uygulama, Android | **$130** |
| Uygulama, Mac | **$200** |
| Uygulama, dört sistemin hepsi | **$300** |

Uygulamanın bir anahtarı bir bilgisayarda veya telefonda çalışır. Yeni sürümler fiyata dahildir.

## Önce kendi grubunuzda deneyin

Telegram'da [@AkibHridoy](https://t.me/AkibHridoy) hesabına bir grubun bağlantısını gönderin. Karar vermeden önce o grubun üyelerini dosya olarak alırsınız.

## Hiçbir Telegram scraper'ın yapamadıkları

- **Kanal abonelerini göstermek.** Bu listeyi yalnızca kanalın yöneticileri görür.
- **Gizli bir listenin tamamını almak.** Listesi gizli büyük gruplarda genellikle yaklaşık %5'i gelir.
- **Herkesi eklemek.** Birçok kişi ayarlarında buna izin vermez.
- **Hesabınızı güvenceye almak.** Telegram, çok sayıda yabancıyı ekleyen veya onlara yazan hesapları kısıtlar. Yavaş gitmek riski azaltır ama ortadan kaldırmaz.

## Sorular

### Program ücretsiz mi?

Hayır. Terminal sürümü $80, uygulama sisteme göre $100 ile $200 arasındadır. Bir kez ödersiniz.

### Programlama bilmem gerekiyor mu?

Hayır. Uygulamada düğmeler vardır, terminal sürümünde menüye numara yazarsınız. Kurulumda yardım ederiz.

### Telefon numaralarını da verir mi?

Yalnızca Telegram'ın sizin hesabınıza gösterdiği az sayıdaki numarayı. Çoğu kişi numarasını gizler.

### Neye ihtiyacım var?

Bir Telegram hesabına ve my.telegram.org adresinden alınan ücretsiz bir API anahtarına. Nasıl alınacağını gösteririz.

### Yasal mı?

Bu, ülkenize ve listeyle ne yaptığınıza bağlıdır. Adlar ve kullanıcı adları birçok ülkede kişisel veri sayılır.

## Videolar ve karşılaştırma (İngilizce)

- [71 saniyede uygulamanın tamamı](https://telegramscraper.shop/videos/telegram-scraper-app)
- [Bir gruptan üye çekme](https://telegramscraper.shop/videos/how-to-scrape-a-telegram-group)
- [Üyeleri kendi grubunuza ekleme](https://telegramscraper.shop/videos/how-to-add-scraped-members)
- [Toplu mesaj gönderme](https://telegramscraper.shop/videos/how-to-mass-message-on-telegram)
- [Konuya göre grup bulma](https://telegramscraper.shop/videos/how-to-find-telegram-groups)
- [Sekiz Telegram scraper karşılaştırması](https://telegramscraper.shop/blog/best-telegram-scraper-2026)

Bu program Telegram tarafından yapılmamıştır. Nasıl kullandığınızdan siz sorumlusunuz: Telegram'ın kurallarına ve ülkenizin yasalarına uyun.
