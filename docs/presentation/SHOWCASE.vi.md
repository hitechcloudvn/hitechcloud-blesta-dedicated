<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Máy chủ riêng cho Blesta"></p>

# Showcase: HiTechCloud Máy chủ riêng cho Blesta

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Gói Blesta dùng Máy chủ riêng của HiTechCloud, tự đặt đơn và gia hạn.

Tải về: [PowerPoint](hitechcloud-blesta-dedicated-vi.pptx) · [PDF](hitechcloud-blesta-dedicated-vi.pdf)

## Bán máy chủ vật lý như mọi gói dịch vụ khác

| Trước đây | Với dự án này |
| --- | --- |
| Đơn máy chủ vật lý phải gõ lại bằng tay ở cổng nhà cung cấp | addService tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Giữ mã dịch vụ; nút Pay upstream invoice trả hoá đơn còn mở |
| Muốn tắt bật nguồn phải gửi ticket và chờ kỹ thuật | Tab HiTechCloud hiện dịch vụ kèm nút điều khiển nguồn |

## Module Blesta làm được gì

<img src="images/features-vi.png" alt="Đặt đơn từ addService; Nguồn máy chủ; Gia hạn; Nhập sản phẩm; Tạm ngưng bằng nguồn; Nâng cấp và huỷ">

## Từ hoá đơn đã trả đến máy chủ vật lý

<img src="images/flow-vi.png" alt="Kích hoạt dịch vụ → Gửi đơn → Trả bằng số dư → Bàn giao máy chủ">

## Trong thư mục module có gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| hitechcloud_dedicated.php | Lớp module của nhóm này, dựa trên BaseModule của lõi |
| config.json | Tên, phiên bản, mô tả module cho Blesta |
| views/default/ | Form tài khoản, trang quản lý có nhập sản phẩm, tab thao tác |
| language/en_us/ | Chuỗi giao diện |
| vendor/ (release zip) | hitechcloud-blesta-core và SDK PHP HiTechCloud |

## Cài lên Blesta

1. Giải nén zip phát hành vào components/modules/
2. Cài module, thêm tài khoản với OTE sandbox và token
3. Dùng Import products hoặc tự tạo gói
4. Soát giá rồi kích hoạt gói

```bash
cd /path/to/blesta
unzip hitechcloud-blesta-dedicated-vX.Y.Z.zip \
  -d components/modules/

# Settings > Company > Modules > Available
#   install HiTechCloud Dedicated Server & Colocation
# add account: OTE sandbox, token hbuat_...
# manage page: Import products
```

## Cần kiểm tra trước khi bán

- **Chưa chạy trên Blesta thật.** Chưa có giấy phép Blesta. Lời gọi API đã chạy trên OTE; phần nối Blesta mới kiểm bằng stub. Hãy thử staging trước
- **Yêu cầu.** Blesta 5.x hoặc 6.x, PHP 8.2+, tài khoản HiTechCloud có token cá nhân và đủ số dư
- **Tính tiền từ lúc tạo.** HiTechCloud tính tiền tài khoản của bạn từ lúc tạo dịch vụ. API không cho rút lại yêu cầu huỷ
- **Tắt nguồn không phải huỷ.** Máy tạm ngưng chỉ bị tắt nguồn, vẫn tính tiền vào tài khoản HiTechCloud cho đến khi bạn huỷ

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-blesta-dedicated-vi.pdf)
