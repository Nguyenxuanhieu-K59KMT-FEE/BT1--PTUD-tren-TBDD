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

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/98616390-f68f-4532-b49e-51a886b00d5b" />

> 📷 **ẢNH 1:** Designer của màn hình GiaiToan
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fb713bc8-784b-4a8c-a5dc-27bef757c10e" />

> 📷 **ẢNH 2:** Khối lệnh Screen1 (hai nút chuyển màn hình)
<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/0fa2bf05-7250-46c6-b0e4-6ecd1a002f28" />

> 📷 **ẢNH 3:** Khối lệnh GiaiToan (nút Giải và nút Quay lại)
<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/f93b92b0-d740-4243-9a4e-e00e6a4e19ba" />

> 📷 **ẢNH 4:** Khối lệnh ThongTin (nút Quay lại)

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
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/163ac90d-d557-49df-9756-ab3e46a40bcd" />

> 📷 **ẢNH 5:** Cửa sổ Build có mã QR

## VI. Cài đặt

**Trên máy ảo:** mở máy ảo Android rồi kéo file APK thả vào cửa sổ máy ảo.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e20fcffa-46b0-4302-881a-3fa793007eb1" />


> 📷 **ẢNH 6:** Ứng dụng chạy trên máy ảo

**Trên điện thoại thật:** quét mã QR hoặc chép APK sang máy, mở file, cho phép cài từ nguồn không xác định, rồi bấm Cài đặt.
<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/ec3e10ce-293e-484e-a3f8-9b01b8e0b0cc" />

> 📷 **ẢNH 7:** Biểu tượng ứng dụng sau khi cài

## VII. Chạy thử và đánh giá
<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/4305118b-acbb-4989-9986-f869352d34c7" />

> 📷 **ẢNH 8:** Màn hình chính
<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/70d8603c-7d8d-4caf-b90d-edfe7f8b208c" />

> 📷 **ẢNH 9:** Giải với a = 2, b = -5 
<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/25282421-6390-4a53-b1e2-862a8872bbc4" />

> 📷 **ẢNH 10:** Màn hình thông tin tác giả 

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
git remote add origin https://github.com/Nguyenxuanhieu-K59KMT-FEE/BT1--PTUD-tren-TBDD
git push -u origin main
```
