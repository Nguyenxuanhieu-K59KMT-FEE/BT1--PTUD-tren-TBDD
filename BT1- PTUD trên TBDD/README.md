# Ứng dụng giải phương trình bậc nhất với MIT App Inventor

**Sinh viên:** Nguyễn Xuân Hiếu · **MSSV:** K235480106027 · **Lớp:** K59KMT

## Đề bài

<img src="images/de-bai.png" alt="Đề bài tập về nhà" width="450">

## 1. Hiểu biết về MIT App Inventor

MIT App Inventor là công cụ lập trình ứng dụng di động trực quan, chạy trên trình duyệt, do Viện Công nghệ Massachusetts (MIT) duy trì. Người dùng tạo ứng dụng bằng cách kéo thả, không cần viết mã dạng văn bản.

- **Designer:** thiết kế giao diện bằng các thành phần như Button, TextBox, Label.
- **Blocks:** lập trình xử lý bằng cách ghép các khối lệnh.
- **Kiểm thử và đóng gói:** chạy thử qua AI Companion hoặc máy ảo, xuất file APK để cài lên Android.

Ưu điểm là dễ học, làm sản phẩm nhanh. Hạn chế là khó xây dựng ứng dụng lớn, phức tạp và khả năng tùy biến giao diện không cao.

## 2. Cấu trúc ứng dụng

Tên project: `GiaiPTBacNhat_Hieu2`. Ứng dụng gồm 3 màn hình:

1. **Màn hình chính:** giới thiệu bài toán, có nút vào giải toán và nút xem thông tin tác giả.
2. **GiaiToan:** nhập a, b, bấm **Giải** và xem kết quả.
3. **ThongTin:** hiển thị thông tin tác giả.

## 3. Bài toán

Giải phương trình `ax + b = 0`.

| Điều kiện | Kết quả |
|---|---|
| a hoặc b không phải là số | Vui lòng nhập đủ a và b là số |
| a = 0 và b = 0 | Phương trình có vô số nghiệm |
| a = 0 và b ≠ 0 | Phương trình vô nghiệm |
| a ≠ 0 | x = -b / a |

## 4. Khối lệnh

**Màn hình GiaiToan:** kiểm tra dữ liệu nhập, sau đó xét các trường hợp của a và b.

![Khối lệnh giải toán](images/blocks-giai-toan.png)

**Màn hình ThongTin:** nút **Quay lại** đóng màn hình hiện tại.

![Khối lệnh thông tin](images/blocks-thong-tin.png)

## 5. Kết quả chạy trên điện thoại Android

| Giải toán | Thông tin tác giả |
|---|---|
| <img src="images/app-giai-toan.png" width="300"> | <img src="images/app-thong-tin.png" width="300"> |

**Nhận xét:** với a = 2, b = -5, ứng dụng cho x = 2.5, đúng với kết quả tính tay. Giao diện đơn giản, dễ thao tác, nhưng còn có thể cải thiện màu sắc, bố cục và thêm gợi ý (Hint) cho ô nhập.

## 6. Hướng dẫn tạo ứng dụng

1. Truy cập <https://ai2.appinventor.mit.edu>, đăng nhập và chọn **Start new project**.
2. Ở **Designer**, thêm 3 màn hình và kéo thả các Button, TextBox, Label.
3. Chuyển sang **Blocks**, ghép khối lệnh cho các nút.
4. Chọn **Connect → AI Companion** để chạy thử.
5. Chọn **Build → Android App (.apk)** để đóng gói.

## 7. File APK, mã QR và cài đặt

- **File APK:** là bộ cài ứng dụng. Có thể tải về, chia sẻ, cài lên máy ảo hoặc điện thoại Android.
- **Mã QR:** là liên kết tải APK. Quét bằng điện thoại để tải và cài đặt (liên kết chỉ có hiệu lực trong thời gian ngắn).
- **Cài trên máy ảo:** mở máy ảo, kéo thả file APK vào cửa sổ máy ảo.
- **Cài trên điện thoại:** chép hoặc tải file APK, mở file, cho phép cài từ nguồn không xác định rồi chọn **Cài đặt**.

## 8. Đưa lên GitHub

```bash
git add .
git commit -m "Them ung dung giai phuong trinh bac nhat"
git push
```
