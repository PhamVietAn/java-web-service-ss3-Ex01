# Bài tập thực hành 1: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

## Mục tiêu
Ôn lại khái niệm Web Service, sự khác biệt giữa SOAP và REST, so sánh JSON và XML.

---

## Câu hỏi 1: Khái niệm Web Service

### Định nghĩa
**Web Service** là một tập hợp các công nghệ cho phép các ứng dụng khác nhau giao tiếp và trao đổi dữ liệu với nhau thông qua mạng Internet bằng cách sử dụng các giao thức chuẩn như HTTP/HTTPS.

Web Service cung cấp các hàm/dịch vụ có thể được gọi từ xa thông qua mạng, cho phép các hệ thống khác nhau (ngôn ngữ lập trình khác nhau, nền tảng khác nhau) có thể tương tác một cách dễ dàng.

### Ví dụ thực tế

1. **Google Maps API** - Cung cấp dịch vụ bản đồ, định vị, tính toán khoảng cách cho các ứng dụng khác sử dụng
2. **Stripe Payment API** - Cung cấp dịch vụ thanh toán trực tuyến cho các website bán hàng
3. **OpenWeather API** - Cung cấp dữ liệu thời tiết thời gian thực cho các ứng dụng
4. **Facebook Login API** - Cho phép ứng dụng khác sử dụng tính năng đăng nhập Facebook
5. **Twitter Search API** - Cung cấp dịch vụ tìm kiếm tweet từ xa

---

## Câu hỏi 2: Bảng so sánh SOAP và REST

| Tiêu chí | SOAP | REST |
|----------|------|------|
| **Giao thức truyền tải** | HTTP/HTTPS, SMTP, TCP | HTTP/HTTPS |
| **Định dạng dữ liệu chính** | XML | JSON, XML, Text |
| **Trạng thái (stateful/stateless)** | Có thể là stateful hoặc stateless | Stateless |
| **Tính dễ dàng triển khai** | Phức tạp, cần cấu hình nhiều | Đơn giản, dễ sử dụng |
| **Hiệu năng** | Chậm hơn do XML dài và phức tạp | Nhanh hơn do JSON nhẹ |
| **Bảo mật** | Bảo mật cao với WS-Security | Bảo mật cơ bản, cần bổ sung |
| **Caching** | Khó cache được | Dễ cache được |
| **Độc lập với nền tảng** | Độc lập hoàn toàn | Độc lập hoàn toàn |

---

## Câu hỏi 3: Chuyển đổi JSON sang XML

### Dữ liệu JSON:
```json
{
  "sinhvien": {
    "maso": "SV001",
    "hoten": "Nguyễn Văn A",
    "diem": [8.5, 7.0, 9.0]
  }
}
```

### Chuyển đổi sang XML:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<root>
  <sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>
    <diem>
      <item>8.5</item>
      <item>7.0</item>
      <item>9.0</item>
    </diem>
  </sinhvien>
</root>
```

### Giải thích:
- Mỗi key trong JSON trở thành một tag trong XML
- Giá trị của key trở thành nội dung của tag
- Mảng JSON được biểu diễn bằng các phần tử con trong XML
- Cấu trúc lồng nhau được bảo toàn

---

## Câu hỏi 4: Ưu điểm của JSON so với XML

### 1. **Kích thước dữ liệu nhỏ hơn**
   - JSON không cần tag đóng, cú pháp gọn gàng hơn
   - XML phải mở tag, đóng tag làm dữ liệu dài gấp đôi
   - Ví dụ: JSON `{"name": "A"}` vs XML `<name>A</name>` + cặp tag mở đóng

### 2. **Tốc độ truyền tải nhanh hơn**
   - Dữ liệu JSON nhỏ hơn nên truyền tải qua mạng nhanh hơn
   - Tiết kiệm băng thông mạng
   - Thích hợp cho các ứng dụng di động với kết nối 3G/4G

### 3. **Dễ dàng parse/xử lý trong JavaScript**
   - JSON là định dạng bản địa (native) của JavaScript
   - Có thể sử dụng `JSON.parse()` và `JSON.stringify()` trực tiếp
   - Không cần thư viện XML parser phức tạp

### 4. **Cú pháp đơn giản, dễ đọc**
   - JSON sử dụng cú pháp quen thuộc (key-value pairs)
   - Ít phức tạp hơn XML
   - Dễ hiểu ngay cả khi không có kinh nghiệm

### 5. **Hỗ trợ các kiểu dữ liệu phong phú**
   - JSON hỗ trợ: string, number, boolean, null, array, object
   - XML chỉ có text, attribute
   - Dễ dàng biểu diễn các cấu trúc dữ liệu phức tạp

### 6. **Hiệu năng cao hơn**
   - Thời gian xử lý nhanh hơn
   - Đặc biệt hiệu quả khi làm việc với dữ liệu lớn

---

## Kết luận

- **Web Service** là giải pháp quan trọng cho giao tiếp giữa các hệ thống khác nhau
- **REST** ngày nay phổ biến hơn **SOAP** do đơn giản và hiệu quả
- **JSON** được ưa chuộng hơn **XML** do kích thước nhỏ và tốc độ nhanh
