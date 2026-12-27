# Telegram Scraper: member scraper, member adder, bulk message sender and group finder

**English** · [Русский](translations/README.ru.md) · [Türkçe](translations/README.tr.md) · [Português](translations/README.pt.md) · [Español](translations/README.es.md) · [العربية](translations/README.ar.md) · [فارسی](translations/README.fa.md) · [हिन्दी](translations/README.hi.md) · [Bahasa Indonesia](translations/README.id.md) · [Українська](translations/README.uk.md) · [Tiếng Việt](translations/README.vi.md) · [简体中文](translations/README.zh-CN.md)

**Telegram Scraper** finds Telegram groups about your subject, saves the members of a group as a file, adds them to your own group, sends one message to a whole list, and tells you when somebody writes one of your words. It runs on your own computer or phone, with your own Telegram account. You pay once. There is no subscription.

It comes in two versions: **an app with buttons** for Windows, Mac, Linux and Android, and **a terminal version** with its complete Python source code.

> This page shows what the program does. The program itself is sold and is not in this repository.

**[See the app](https://telegramscraper.shop/telegram-scraper-app)** · **[Prices](https://telegramscraper.shop/pricing)** · **[Write to us on Telegram: @AkibHridoy](https://t.me/AkibHridoy)**

[![A list of people scraped from a Telegram group, with names and usernames, ready to save as a file](https://telegramscraper.shop/assets/app/people-wide.webp)](https://telegramscraper.shop/telegram-scraper-app)

*Everybody in the pictures is invented.*

## What it does

### Telegram member scraper: the members of a group as a file

Paste the link of a group and get its members: name, @username and ID, as CSV, text or JSON, and in the app also as Excel. Bots and deleted accounts can be left out. You can keep only people with a username, or only those seen lately.

- **Open member list:** in our tests about 98% of the members, up to 10,000 for each group, because Telegram stops there.
- **Hidden member list:** the people who wrote, were mentioned or joined. In small busy groups that was nearly everybody, in big ones often about 5%.

[Results from 35 real groups](https://telegramscraper.shop/scraper) · [How to read a hidden list](https://telegramscraper.shop/blog/how-to-scrape-telegram-members) · [Export to CSV](https://telegramscraper.shop/export-to-csv)

### Telegram channel scraper: the people who comment

Telegram shows the subscribers of a channel only to its admins. What you can get are the people who comment on its posts, and the members of the group that is linked to it.

[More about channels](https://telegramscraper.shop/channel-scraper)

### Telegram member adder: from a list into your own group

It adds one person after the other, with a wait in between, and shows for each one what happened: added, their settings don't allow it, or already in the group. Several accounts can share one list, so nobody is asked twice.

[![People from a list are added to a Telegram group one by one, with the result for each](https://telegramscraper.shop/assets/app/adding-wide.webp)](https://telegramscraper.shop/adder)

[How adding works](https://telegramscraper.shop/adder)

### Telegram bulk message sender: one message to a whole list

Write it once and see it the way they will see it. It goes to one person after the other, nobody gets it twice, and it goes on later where it stopped. The app can also send a photo, a GIF or a video, and keeps a list of people who never want to hear from you again.

[![A message is written for everybody on a list, with a preview](https://telegramscraper.shop/assets/app/message-wide.webp)](https://telegramscraper.shop/sender)

[How messages work](https://telegramscraper.shop/sender)

### Telegram group finder: groups about your subject

Type a subject. It searches Telegram with other spellings and words too, and shows how big each group is. AI can suggest more words if you want it, and everything works without it.

[![Telegram groups about cycling with their size and how much is written there](https://telegramscraper.shop/assets/app/find-wide.webp)](https://telegramscraper.shop/ai-telegram-scraper)

[How finding groups works](https://telegramscraper.shop/ai-telegram-scraper)

### Telegram keyword alerts: know when somebody asks

Choose groups and words. When somebody writes "looking for a used road bike", you know it a moment later. No AI and no monthly bill.

[How alerts work](https://telegramscraper.shop/telegram-keyword-alerts)

## Two versions

| | The app | The terminal version |
|---|---|---|
| How you use it | Buttons and pictures | A menu with numbers |
| Systems | [Windows](https://telegramscraper.shop/telegram-scraper-windows), [Mac](https://telegramscraper.shop/telegram-scraper-mac), [Linux](https://telegramscraper.shop/telegram-scraper-linux), [Android](https://telegramscraper.shop/telegram-scraper-android) | Windows, Mac, Linux, Android (Termux) |
| To install | One file | Python 3.8 or newer, then a setup script |
| Scraping, adding, messages, finding groups, alerts | Yes | Yes |
| One post in many groups, checking who asks to join | Yes | No |
| Source code | No | Yes, Python you can read and change |
| New versions | Included | Included |

They are two separate products. Each is bought on its own.

## Prices

| Version | Price, paid once |
|---|---|
| Terminal version, all systems, with source code | **$80** |
| App for Linux | **$100** |
| App for Windows | **$120** |
| App for Android | **$130** |
| App for Mac | **$200** |
| App for all four systems | **$300** |

One key for the app works on one computer or phone, and you can move it to a new one. [What is included](https://telegramscraper.shop/pricing)

## Try it on your own group first

Send the link of one group to [@AkibHridoy on Telegram](https://t.me/AkibHridoy) and you get its members as a file before you decide. You can also look at [the records of earlier purchases](https://telegramscraper.shop/purchase-evidence), with private details covered, and at the [refund policy](https://telegramscraper.shop/refund-policy).

## Watch it work

- [The whole app in 71 seconds](https://telegramscraper.shop/videos/telegram-scraper-app)
- [How to scrape a Telegram group](https://telegramscraper.shop/videos/how-to-scrape-a-telegram-group)
- [How to add scraped members to your group](https://telegramscraper.shop/videos/how-to-add-scraped-members)
- [How to mass message on Telegram](https://telegramscraper.shop/videos/how-to-mass-message-on-telegram)
- [How to find Telegram groups by subject](https://telegramscraper.shop/videos/how-to-find-telegram-groups)

## What no Telegram scraper can do

Many pages promise these. We would rather tell you before you pay.

- **Show a channel's subscribers.** Telegram gives that list only to the channel's admins.
- **Get every member of a hidden list.** People who never wrote, were never mentioned and whose joining can't be seen any more stay invisible.
- **Add everybody.** People can forbid it in their settings, and many do.
- **Make your account safe.** Telegram limits accounts that add or message many strangers. Going slowly lowers the risk and doesn't remove it. Better not use your main account.

## Questions

### Is this Telegram scraper free?

No. The terminal version costs $80 and the app $100 to $200 by system, each paid once. What you can have before paying is the list of one group of your choice.

### Where is the source code?

Buyers of the terminal version get the complete Python source, as private access on GitHub or as a ZIP file. It isn't in this repository, and the app comes without it.

### Can it scrape hidden members?

A part of them: those who wrote, were mentioned or joined.

### Does it get phone numbers?

Only the few that Telegram shows your account. Most people hide theirs.

### What do I need?

A Telegram account and a free API key from my.telegram.org. [How to get the API ID and hash](https://telegramscraper.shop/blog/how-to-get-telegram-api-id-hash), also when the website says only ERROR.

### Do I have to know Python?

No. The app needs no Python. The terminal version is a menu where you type numbers, and we help you with the setup on Telegram.

### Is Telegram scraping legal?

That depends on your country and on what you do with the list. Names and usernames are personal data in many places. [Read more](https://telegramscraper.shop/blog/is-telegram-scraping-legal)

[All questions and answers](https://telegramscraper.shop/faq)

<details>
<summary><b>For developers: what is inside the terminal version</b></summary>

Python, on Telegram's own client interface (MTProto), so it sees what your account sees. It is not a bot.

```
01  Login Telegram Account        phone number, QR code or Telegram Desktop data
02  Members Scraper               open list, hidden list, preview, export, import
03  Channel Scraper               commenters and the linked discussion group
04  Members Adder                 with a preview, and a report after each run
05  Message Broadcast             written in Markdown, with a preview
06  Proxy Manager                 SOCKS5, SOCKS4 and HTTP, one for each account
07  Manage Sessions & Account Health
08  AI Lead Finder                finds groups from a subject, AI optional
09  Settings                      limits, waits and a check of your setup
10  Live Monitors                 people who join, and keywords
```

- Setup scripts for Windows, macOS, Linux and Termux, and a check that says what is missing.
- Runs can be stopped and go on later.
- Lists merge into one `members.csv`, each person once.
- Telegram's errors are explained in plain words.
- Saved logins are encrypted on your own computer.

</details>

## Guides

- [How to scrape Telegram group members, step by step](https://telegramscraper.shop/blog/how-to-scrape-telegram-members)
- [Best Telegram scrapers of 2026, eight tools compared](https://telegramscraper.shop/blog/best-telegram-scraper-2026)
- [Telegram marketing tools compared, with prices](https://telegramscraper.shop/telegram-marketing-tools)
- [Why Telegram search shows so few groups](https://telegramscraper.shop/blog/why-telegram-search-shows-few-groups)
- [Telethon or Pyrogram](https://telegramscraper.shop/blog/telethon-vs-pyrogram)
- [Telegram's API errors explained](https://telegramscraper.shop/blog/telegram-api-error-reference)
- [When Telegram limits your account](https://telegramscraper.shop/blog/how-to-avoid-telegram-ban)

## Contact

- Website: [telegramscraper.shop](https://telegramscraper.shop/)
- Buying and help: [@AkibHridoy on Telegram](https://t.me/AkibHridoy)
- Made by Nahid Hasan Abir, [github.com/AbirHasan2005](https://github.com/AbirHasan2005)

Not made by Telegram. You are responsible for how you use it: follow Telegram's terms and the law of your country. [Terms](https://telegramscraper.shop/terms) · [Privacy](https://telegramscraper.shop/privacy)
