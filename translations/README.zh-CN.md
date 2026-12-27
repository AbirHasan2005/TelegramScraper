# Telegram Scraper：Telegram（电报）群成员采集、拉人进群、群发消息和找群工具

[English](../README.md) · [Русский](../translations/README.ru.md) · [Türkçe](../translations/README.tr.md) · [Português](../translations/README.pt.md) · [Español](../translations/README.es.md) · [العربية](../translations/README.ar.md) · [فارسی](../translations/README.fa.md) · [हिन्दी](../translations/README.hi.md) · [Bahasa Indonesia](../translations/README.id.md) · [Українська](../translations/README.uk.md) · [Tiếng Việt](../translations/README.vi.md) · **简体中文**

**Telegram Scraper** 按主题查找 Telegram 群组，把群成员保存成文件，把他们加进您自己的群，向整个名单发送一条消息，并在有人写出您设定的词时通知您。它在您自己的电脑或手机上运行，使用您自己的 Telegram 账号。只需付款一次，无需订阅。

> 本页面展示程序的功能。程序是付费产品，不在这个仓库里。

**[查看应用](https://telegramscraper.shop/telegram-scraper-app)** · **[价格](https://telegramscraper.shop/pricing)** · **[在 Telegram 上联系我们: @AkibHridoy](https://t.me/AkibHridoy)**

[![从 Telegram 群组采集的成员名单，包含姓名和用户名](https://telegramscraper.shop/assets/app/people-wide.webp)](https://telegramscraper.shop/telegram-scraper-app)

*图片中的人物均为虚构。*

## 功能

### Telegram 群成员采集

粘贴群链接，即可得到群成员：姓名、@username 和 ID，保存为 CSV、TXT 或 JSON，应用版还支持 Excel。在我们的测试中，公开名单可以得到约 98% 的成员，每个群最多 10,000 人，因为 Telegram 最多只显示这么多。如果名单被隐藏，您得到的是发过言、被提到过或加入过的人。

### 频道采集：发表评论的人

Telegram 只向频道管理员显示订阅者。可以得到的是在帖子下评论的人，以及频道关联群组的成员。

### 拉人进群：把成员加进您的 Telegram 群

程序逐个添加，中间有等待时间，并显示每个人的结果：已添加、对方的设置不允许，或已经在群里。

[![拉人进群：把成员加进您的 Telegram 群](https://telegramscraper.shop/assets/app/adding-wide.webp)](https://telegramscraper.shop/adder)

### Telegram 群发消息

消息只需写一次。它会逐个发送，没有人会收到两次；中途停止后，可以从停下的地方继续。

[![Telegram 群发消息](https://telegramscraper.shop/assets/app/message-wide.webp)](https://telegramscraper.shop/sender)

### 按主题查找 Telegram 群组

输入一个主题。程序还会用其他写法在 Telegram 里搜索，并显示每个群有多少人。

[![按主题查找 Telegram 群组](https://telegramscraper.shop/assets/app/find-wide.webp)](https://telegramscraper.shop/ai-telegram-scraper)

### 关键词提醒

选择群组和关键词。有人写出其中一个词时，您很快就会知道。不需要 AI，也没有月费。

## 两个版本

| | 应用版 | 终端版 |
|---|---|---|
| 使用方式 | 按钮和图片 | 数字菜单 |
| 系统 | Windows, Mac, Linux, Android | Windows, Mac, Linux, Android (Termux) |
| 安装 | 一个文件 | Python 3.8 或更新版本，加一个安装脚本 |
| 一条内容发到多个群、审核入群申请 | 有 | 没有 |
| 源代码 | 没有 | 有，Python 代码，可以修改 |

这是两个独立的产品，需要分别购买。

## 价格

| | 一次性付款 |
|---|---|
| 终端版，所有系统，含源代码 | **$80** |
| 应用版，Linux | **$100** |
| 应用版，Windows | **$120** |
| 应用版，Android | **$130** |
| 应用版，Mac | **$200** |
| 应用版，全部四个系统 | **$300** |

应用版的一个密钥用于一台电脑或一部手机。新版本已包含在价格内。

## 先用您自己的群试一试

在 Telegram 上把一个群的链接发给 [@AkibHridoy](https://t.me/AkibHridoy)，在决定购买之前，您会收到包含该群成员的文件。

## 任何 Telegram 采集工具都做不到的事

- **显示频道的订阅者。** 只有频道管理员能看到这份名单。
- **得到完整的隐藏名单。** 在名单隐藏的大群里，通常只能得到约 5%。
- **添加所有人。** 很多人在设置里不允许这样做。
- **保证您的账号安全。** Telegram 会限制大量添加陌生人或给陌生人发消息的账号。放慢速度可以降低风险，但不能消除风险。

## 常见问题

### 是免费的吗？

不是。终端版 $80，应用版按系统 $100 到 $200，都只付一次。

### 需要会编程吗？

不需要。应用版有按钮，终端版只需在菜单里输入数字。我们会帮助您安装。

### 能得到电话号码吗？

只有 Telegram 向您的账号显示的少数号码。大多数人都隐藏了号码。

### 我需要准备什么？

一个 Telegram 账号，以及从 my.telegram.org 免费获取的 API 密钥。我们会告诉您怎么获取。

### 合法吗？

这取决于您所在的国家以及您如何使用名单。在很多地方，姓名和用户名属于个人数据。

## 视频和对比（英文）

- [71 秒看完整个应用](https://telegramscraper.shop/videos/telegram-scraper-app)
- [如何采集群成员](https://telegramscraper.shop/videos/how-to-scrape-a-telegram-group)
- [如何把他们加进您的群](https://telegramscraper.shop/videos/how-to-add-scraped-members)
- [如何群发消息](https://telegramscraper.shop/videos/how-to-mass-message-on-telegram)
- [如何按主题找群](https://telegramscraper.shop/videos/how-to-find-telegram-groups)
- [八款 Telegram 采集工具对比](https://telegramscraper.shop/blog/best-telegram-scraper-2026)

本程序并非由 Telegram 开发。使用方式由您自己负责：请遵守 Telegram 的规定和您所在国家的法律。
