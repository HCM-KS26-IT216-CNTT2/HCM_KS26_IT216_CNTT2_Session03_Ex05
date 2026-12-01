**4.1. Danh sách yêu cầu do bạn viết. Viết 5 yêu cầu thiết kế, mỗi yêu cầu có ba phần: nội dung yêu cầu, Heuristic hoặc nguyên lý thị giác liên quan, cách kiểm khi nghiệm thu (đo được hoặc nhìn thấy được). Năm yêu cầu gồm: một về đồng hồ giữ ghế (#1), một về hộp kiểm T18 (#5), một về thông báo hết giờ có lối ra (#9), một về bảng giá tách từng dòng, một về tương phản chữ.**

| Nội dung yêu cầu | Heuristic hoặc nguyên lý thị giác liên quan | cách kiểm khi nghiệm thu 
|---|---|---|
| Đồng hồ giữ ghế đếm ngược 5 phút hiện ở góc phải màn hình | #1 Hiển thị trạng thái | Đồng hồ chạy từ 5:00 về 0:00 và báo đỏ khi chạy về 0:00 thể hiện cho việc đã hết giờ giữ chõ |
| Hộp kiểm T18 | #5 Phòng ngừa lỗi | Khi ấn chọn phim có nhãn T18, trường hợp đã tích vào hộp kiểm thì nút thanh toán được mở còn chưa tích thì nút thanh toán sẽ bị khóa (chỉ áp dụng với phim có nhãn T18) |
| Thông báo hết giờ có lối ra | #9 Khắc phục lỗi | Khi đồng hồ chạy về 0:00 sẽ hiện thông báo  đã hết giờ và đơn đã hủy, sau đó hiện thông báo chọn lại ghế khác giúp khách có lối ra khi đã hết thời gian chờ. | 
| Bảng giá tách từng dòng | Phân cấp thị giác ( kích thước line-height ) | Các dòng phí sẽ được tách rõ ràng và có nội dung giúp người dùng biết được mình đang phải trả những loại phí nào, giúp tăng độ tin cậy trong mắt người dùng. | 
| Tương phản chữ | Tương phản WCAG AA | Đo từng cặp bằng công cụ kiểm WCAG và ghi vào bảng đo. |

**4.2. Hợp đồng cố định.**

**Kịch bản 1: Thứ Sáu, phim T18, 2 ghế VIP (1 người lớn, 1 HSSV)**

| Dòng | Số tiền |
|---|---|
| Vé người lớn (1 x 90.000đ) | 90.000đ |
| Vé HSSV (1 x 90.000đ) | 90.000đ |
| Phụ thu ghế VIP (2 x 15.000đ) | 30.000đ |
| Ưu đãi HSSV (20% x 90.000đ) | -18.000đ |
| **TỔNG CỘNG** | **192.000đ** 

**Kịch bản 2: Chủ nhật, phim P, 3 ghế thường, người lớn**

| Dòng | Số tiền |
|---|---|
| Vé người lớn (3 x 110.000đ) | 330.000đ |
| **TỔNG CỘNG: 330.000đ** | 

**2. Nút chính (ghi cả số tiền, nổi bật nhất màn hình)**

| Kịch bản | Nhãn nút | Kiểu dáng | Trạng thái |
|---|---|---|---|
| 1 | Thanh toán 192.000đ | Nền #212121, chữ #FFFFFF, cao 48px | Khóa cho đến khi tích hộp kiểm T18 |
| 2 | Thanh toán 330.000đ | Nền #212121, chữ #FFFFFF, cao 48px | Hoạt động |

Quy tắc: chỉ nút này có nền đen đặc nên nổi bật nhất màn hình.

**3. Khối phương thức thanh toán (chỉ chọn một nhóm)**

| Nhóm | Trạng thái hiển thị |
|---|---|
| Ví điện tử | [ ] Chưa chọn |
| Thẻ nội địa | [x] Đã chọn (có dấu ✓ và chữ "Đã chọn") |
| Thẻ quốc tế | [ ] Chưa chọn |

Quy tắc: nhóm đang chọn có dấu ✓ và chữ "Đã chọn", không chỉ đổi độ đậm của xám.

**4. Ba trạng thái đồng hồ (chỉ vẽ phần đầu màn hình: đồng hồ, thông báo, nút)**

| Trạng thái | Khoảng thời gian | Nhãn trạng thái | Đồng hồ | Thông báo | Nút thanh toán |
|---|---|---|---|---|---|
| A. Còn nhiều thời gian | Từ 05:00 đến 01:00 | Còn nhiều thời gian | Còn lại 04:12 | Ghế được giữ 05:00. Hãy thanh toán trước khi đồng hồ về 00:00. | Thanh toán 192.000đ (hoạt động) |
| B. Sắp hết | Dưới 01:00 và trên 00:00 | Sắp hết giờ | Còn lại 00:45 (viền dày hơn) | Sắp hết giờ giữ ghế! Hãy thanh toán trước khi về 00:00. | Thanh toán 192.000đ (hoạt động) |
| C. Hết giờ | 00:00 | Hết giờ | 00:00, Đã hết giờ | Đã hết thời gian giữ ghế, đơn đã hủy. Chọn lại ghế để tiếp tục đặt vé. | Thanh toán bị khóa, hiện nút "Chọn lại ghế" (cao 48px) |

**5. Các cặp màu để đo tương phản**

| Cặp | Chữ/viền | Nền | Tỷ lệ | Ngưỡng | Kết luận |
|---|---|---|---|---|---|
| Chữ thường | #212121 | #FFFFFF | 16,10:1 | 4,5:1 | Đạt |
| Viền ô nhập / nút | #757575 | #FFFFFF | 4,61:1 | 3:1 | Đạt |
| Chữ nút chính | #FFFFFF | #212121 | 16,10:1 | 4,5:1 | Đạt |


**4.3. Quyết định thiết kế cần bảo vệ.**

```
- Chọn F-Pattern cho bố cục tổng thể vì theo bản thiết kế, khách hàng sẽ lướt qua đồng hồ giữ ghế, sau đó sẽ lướt qua bảng tóm tắt giá và đọc từng dòng thông tin trong bảng tóm tắt giá và cuối cùng ánh mắt sẽ dừng ở phần tổng tiền được bôi đậm với font chữ to.
```

**4.4. Microcopy bằng AI.**
```
# Context: 
- Rạp chiếu phim, màn thanh toán, ghế được giữ 05:00. Hết giờ thì ghế được nhả, đơn bị hủy và khách quay về màn chọn ghế.

# Role: 
- Bạn là chuyên gia UX writing tiếng Việt cho ứng dụng đặt vé.

# Action:
- Viết 3 phương án cho mỗi mục: (1) thông báo giữ ghế, (2) thông báo hết giờ có lối ra, (3) nhãn nút chính kèm số tiền 192.000đ.

# Format: 
- Liệt kê theo mục. Giới hạn: (1) tối đa 90 ký tự, (2) tối đa 110 ký tự, (3) tối đa 32 ký tự.

# Tone: 
- Thân thiện, rõ ràng, không đổ lỗi cho khách.
```
**4.5. Kịch bản kiểm thử.**

**LINK FIGJAM:** https://www.figma.com/board/xICTO0ymtKqRBkUjTCXhZZ/Untitled?node-id=0-1&t=m9ReNapKNV3ySM4F-1
