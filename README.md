# Ứng dụng giải phương trình bậc nhất (MIT App Inventor)

- **Họ tên:** Nguyễn Xuân Hiếu
- **MSSV:** K235480106027
- **Lớp:** K59KMT

## I. Em hiểu gì về MIT App Inventor?

MIT App Inventor là nền tảng làm ứng dụng di động ngay trên trình duyệt. Thay vì gõ code, em kéo thả thành phần để dựng giao diện rồi ghép các khối lệnh để ứng dụng hoạt động.

Công cụ có hai khu vực chính: **Designer** (sắp xếp nút, nhãn, ô nhập) và **Blocks** (viết logic). Làm xong có thể chạy thử bằng AI Companion hoặc đóng gói thành file APK.

Theo em, công cụ này hợp với người mới học vì trực quan và ra sản phẩm nhanh, nhưng chưa phù hợp với ứng dụng lớn hoặc cần giao diện tùy biến sâu.

## II. Ứng dụng của em

Bài toán: giải phương trình **ax + b = 0**, với a và b do người dùng nhập.

Ứng dụng gồm 3 màn hình:

- **Screen1:** giới thiệu bài toán, có nút vào giải toán và nút xem thông tin tác giả.
- **GiaiToan:** nhập a, b, bấm Giải để xem kết quả, có nút Quay lại.
- **ThongTin:** thông tin người làm, có nút Quay lại.

Cách xử lý:

| Trường hợp | Ứng dụng trả lời |
|---|---|
| Ô nhập trống hoặc không phải số | Yêu cầu nhập lại |
| a khác 0 | x = -b / a |
| a = 0, b khác 0 | Phương trình vô nghiệm |
| a = 0, b = 0 | Phương trình có vô số nghiệm |

## III. Giao diện và khối lệnh

> 📷 **CHÈN ẢNH 1:** Designer của màn hình GiaiToan

> 📷 **CHÈN ẢNH 2:** Khối lệnh Screen1 (hai nút chuyển màn hình)

> 📷 **CHÈN ẢNH 3:** Khối lệnh GiaiToan (nút Giải và nút Quay lại)

> 📷 **CHÈN ẢNH 4:** Khối lệnh ThongTin (nút Quay lại)

## IV. Cách làm ra ứng dụng

1. Vào https://ai2.appinventor.mit.edu, đăng nhập và tạo project mới.
2. Thêm hai màn hình `GiaiToan`, `ThongTin` bằng nút **Add Screen**.
3. Kéo Label, TextBox, Button vào từng màn hình và đặt tên dễ nhớ (`txtA`, `txtB`, `btnGiaiPT`, `lblKetQua`).
4. Mở **Blocks**, ghép lệnh chuyển màn hình, giải phương trình và đóng màn hình.
5. Chọn **Connect → AI Companion** để thử trên điện thoại.
6. Chọn **Build → Android App (.apk)** để xuất file cài đặt.

Muốn mở lại dự án của em: **Projects → Import project (.aia)**.

## V. File APK và mã QR dùng làm gì?

APK là bộ cài của ứng dụng trên Android, có thể lưu lại và gửi cho người khác. Mã QR là đường dẫn tải APK đó, quét bằng điện thoại là tải được mà không cần cáp. Mã chỉ dùng được trong thời gian ngắn (khoảng 2 giờ).

> 📷 **CHÈN ẢNH 5:** Cửa sổ Build có mã QR

## VI. Cài đặt

**Trên máy ảo:** mở máy ảo Android rồi kéo file APK thả vào cửa sổ máy ảo.

> 📷 **CHÈN ẢNH 6:** Ứng dụng chạy trên máy ảo

**Trên điện thoại thật:** quét mã QR hoặc chép APK sang máy, mở file, cho phép cài từ nguồn không xác định, rồi bấm Cài đặt.

> 📷 **CHÈN ẢNH 7:** Biểu tượng ứng dụng sau khi cài

## VII. Chạy thử và đánh giá

> 📷 **CHÈN ẢNH 8:** Màn hình chính

> 📷 **CHÈN ẢNH 9:** Giải với a = 2, b = -5 (ảnh bạn đã có)

> 📷 **CHÈN ẢNH 10:** Màn hình thông tin tác giả (ảnh bạn đã có)

| a | b | Mong đợi | Thực tế |
|---|---|---|---|
| 2 | -5 | x = 2.5 | x = 2.5 (đúng) |
| 0 | 7 | Vô nghiệm | |
| 0 | 0 | Vô số nghiệm | |
| abc | 1 | Yêu cầu nhập lại | |

**Nhận xét:** phép thử a = 2, b = -5 cho kết quả đúng. Giao diện gọn, dễ thao tác, tiếng Việt hiển thị rõ. Em muốn cải thiện thêm màu sắc, gợi ý trong ô nhập và nút xóa dữ liệu.

## VIII. Đưa bài lên GitHub

```bash
git init
git add .
git commit -m "Nop bai MIT App Inventor"
git branch -M main
git remote add origin https://github.com/Nguyenxuanhieu-K59KMT-FEE/TEN-REPO.git
git push -u origin main
```
