# Telegram Scraper: quét thành viên nhóm Telegram, thêm thành viên, gửi tin nhắn hàng loạt và tìm nhóm

[English](../README.md) · [Русский](../translations/README.ru.md) · [Türkçe](../translations/README.tr.md) · [Português](../translations/README.pt.md) · [Español](../translations/README.es.md) · [العربية](../translations/README.ar.md) · [فارسی](../translations/README.fa.md) · [हिन्दी](../translations/README.hi.md) · [Bahasa Indonesia](../translations/README.id.md) · [Українська](../translations/README.uk.md) · **Tiếng Việt** · [简体中文](../translations/README.zh-CN.md)

**Telegram Scraper** tìm các nhóm Telegram theo chủ đề của bạn, lưu thành viên của một nhóm vào tệp, thêm họ vào nhóm của bạn, gửi một tin nhắn cho cả danh sách và báo cho bạn khi có người viết một trong các từ bạn chọn. Chương trình chạy trên máy tính hoặc điện thoại của bạn, bằng tài khoản Telegram của chính bạn. Bạn chỉ trả tiền một lần, không có phí thuê bao.

> Trang này giới thiệu những gì chương trình làm được. Chương trình được bán và không nằm trong kho mã này.

**[Xem ứng dụng](https://telegramscraper.shop/telegram-scraper-app)** · **[Giá](https://telegramscraper.shop/pricing)** · **[Nhắn cho chúng tôi trên Telegram: @AkibHridoy](https://t.me/AkibHridoy)**

[![Danh sách thành viên nhóm Telegram với tên và username](https://telegramscraper.shop/assets/app/people-wide.webp)](https://telegramscraper.shop/telegram-scraper-app)

*Mọi người trong hình đều là nhân vật hư cấu.*

## Chương trình làm được gì

### Quét thành viên nhóm Telegram

Dán liên kết của nhóm và nhận danh sách thành viên: tên, @username và ID, ở dạng CSV, TXT hoặc JSON, trong ứng dụng còn có Excel. Trong các lần thử của chúng tôi, danh sách mở cho khoảng 98% thành viên, tối đa 10.000 người mỗi nhóm, vì Telegram dừng ở đó. Nếu danh sách bị ẩn, bạn nhận được những người đã viết, được nhắc đến hoặc đã tham gia.

### Quét kênh: những người bình luận

Telegram chỉ hiển thị người đăng ký kênh cho quản trị viên của kênh. Bạn có thể lấy những người bình luận dưới bài đăng và thành viên của nhóm liên kết với kênh.

### Thêm thành viên vào nhóm Telegram của bạn

Chương trình thêm từng người một, có khoảng nghỉ ở giữa, và hiện kết quả cho mỗi người: đã thêm, cài đặt của họ không cho phép, hoặc đã có trong nhóm.

[![Thêm thành viên vào nhóm Telegram của bạn](https://telegramscraper.shop/assets/app/adding-wide.webp)](https://telegramscraper.shop/adder)

### Gửi tin nhắn hàng loạt trên Telegram

Viết tin nhắn một lần. Tin được gửi lần lượt cho từng người, không ai nhận hai lần, và nếu bạn dừng lại thì sau đó sẽ tiếp tục từ chỗ đã dừng.

[![Gửi tin nhắn hàng loạt trên Telegram](https://telegramscraper.shop/assets/app/message-wide.webp)](https://telegramscraper.shop/sender)

### Tìm nhóm Telegram theo chủ đề

Nhập một chủ đề. Chương trình tìm trên Telegram bằng cả những cách viết khác và cho biết mỗi nhóm có bao nhiêu người.

[![Tìm nhóm Telegram theo chủ đề](https://telegramscraper.shop/assets/app/find-wide.webp)](https://telegramscraper.shop/ai-telegram-scraper)

### Thông báo theo từ khóa

Chọn nhóm và từ khóa. Khi có người viết một trong các từ đó, bạn biết ngay sau giây lát. Không cần AI và không có phí hằng tháng.

## Hai phiên bản

| | Ứng dụng | Bản terminal |
|---|---|---|
| Cách dùng | Nút bấm và hình ảnh | Menu đánh số |
| Hệ điều hành | Windows, Mac, Linux, Android | Windows, Mac, Linux, Android (Termux) |
| Cài đặt | Một tệp | Python 3.8 trở lên và một script cài đặt |
| Một bài đăng vào nhiều nhóm, kiểm tra yêu cầu tham gia | Có | Không |
| Mã nguồn | Không | Có, bằng Python, bạn có thể sửa |

Đây là hai sản phẩm riêng. Mỗi sản phẩm được mua riêng.

## Giá

| | Trả một lần |
|---|---|
| Bản terminal, mọi hệ điều hành, kèm mã nguồn | **$80** |
| Ứng dụng, Linux | **$100** |
| Ứng dụng, Windows | **$120** |
| Ứng dụng, Android | **$130** |
| Ứng dụng, Mac | **$200** |
| Ứng dụng, cả bốn hệ điều hành | **$300** |

Một khóa của ứng dụng dùng cho một máy tính hoặc một điện thoại. Các phiên bản mới đã bao gồm trong giá.

## Thử với nhóm của bạn trước

Gửi liên kết của một nhóm cho [@AkibHridoy](https://t.me/AkibHridoy) trên Telegram và nhận danh sách thành viên trong một tệp trước khi bạn quyết định.

## Những điều không công cụ quét Telegram nào làm được

- **Hiện người đăng ký của kênh.** Chỉ quản trị viên của kênh thấy danh sách này.
- **Lấy trọn một danh sách bị ẩn.** Ở các nhóm lớn có danh sách ẩn, thường chỉ được khoảng 5%.
- **Thêm tất cả mọi người.** Nhiều người không cho phép điều đó trong cài đặt.
- **Giữ tài khoản của bạn an toàn.** Telegram hạn chế các tài khoản thêm hoặc nhắn tin cho nhiều người lạ. Làm chậm giúp giảm rủi ro nhưng không loại bỏ được.

## Câu hỏi

### Có miễn phí không?

Không. Bản terminal giá $80, ứng dụng từ $100 đến $200 tùy hệ điều hành. Bạn chỉ trả một lần.

### Tôi có cần biết lập trình không?

Không. Ứng dụng có nút bấm, còn ở bản terminal bạn gõ số trong menu. Chúng tôi giúp bạn cài đặt.

### Có lấy được số điện thoại không?

Chỉ một ít số mà Telegram hiển thị cho tài khoản của bạn. Đa số mọi người ẩn số của họ.

### Tôi cần những gì?

Một tài khoản Telegram và một khóa API miễn phí từ my.telegram.org. Chúng tôi chỉ bạn cách lấy.

### Có hợp pháp không?

Điều đó tùy vào quốc gia của bạn và việc bạn làm với danh sách. Ở nhiều nơi, tên và username là dữ liệu cá nhân.

## Video và so sánh (tiếng Anh)

- [Toàn bộ ứng dụng trong 71 giây](https://telegramscraper.shop/videos/telegram-scraper-app)
- [Cách quét thành viên của một nhóm](https://telegramscraper.shop/videos/how-to-scrape-a-telegram-group)
- [Cách thêm họ vào nhóm của bạn](https://telegramscraper.shop/videos/how-to-add-scraped-members)
- [Cách gửi tin nhắn hàng loạt](https://telegramscraper.shop/videos/how-to-mass-message-on-telegram)
- [Cách tìm nhóm theo chủ đề](https://telegramscraper.shop/videos/how-to-find-telegram-groups)
- [So sánh tám công cụ quét Telegram](https://telegramscraper.shop/blog/best-telegram-scraper-2026)

Chương trình này không do Telegram làm ra. Bạn chịu trách nhiệm về cách sử dụng: hãy tuân thủ quy định của Telegram và luật pháp nước bạn.
