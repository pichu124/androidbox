# Bài thử 2: tự bật khi lên xe, và chỉ báo camera xe sắp đi qua

23/12/2026 · phục vụ [bước giọng nói của kế hoạch](../plan.md#nếu-app-có-sẵn-chưa-vừa-ý)

Cả hai phần đều chạy trên máy cloud bằng mã nháp, không giữ lại. Chưa có gì chạy trên điện thoại hay xe thật.

## 1. App tự bật khi điện thoại nối với xe

**Hỏi:** điện thoại nối Bluetooth với xe, app chưa mở, thì app có tự bật, lấy vị trí và phát tiếng được không? Android siết việc chạy nền
qua từng đời, nên phải thử chứ không đoán.

**Cách thử:** máy Android 14 ảo, app nháp nhỏ khai báo cho Android 16 (`targetSdk` 36) như gnavigator. Trước mỗi lần thử, app bị tắt hẳn
khỏi bộ nhớ, rồi máy nhận tín hiệu "đã nối Bluetooth" (`ACL_CONNECTED`) **giả**, gửi bằng quyền quản trị của máy ảo.

| Quyền vị trí | Tối ưu pin cho app | Màn hình | Kết quả |
|---|---|---|---|
| Khi dùng ứng dụng | Còn bật | Sáng | Không bật (`ForegroundServiceStartNotAllowedException`) |
| Luôn cho phép | Còn bật | Sáng | Không bật (cùng lỗi) |
| Khi dùng ứng dụng | Đã tắt | Sáng | Không bật (`SecurityException`) |
| **Luôn cho phép** | **Đã tắt** | Sáng | **Bật sau chưa tới 1 giây**, có vị trí sau 4 giây, xin được quyền phát tiếng |
| **Luôn cho phép** | **Đã tắt** | Tắt | **Bật được**, có vị trí sau 3 giây, phát hết tiếng, vị trí về đều mỗi giây |

- Nhận tín hiệu "đã rời Bluetooth" thì app dừng.
- Người dùng bấm "Buộc dừng" trong Cài đặt thì app không tự bật nữa, cho tới khi mở lại bằng tay.

**Kết luận:** với tín hiệu giả trên Android 14, cần cả hai: vị trí "Luôn cho phép" và tắt tối ưu pin. Cứ cấp cả hai cho chắc.

**Chưa thử:**

- Bluetooth thật. Android có nới tạm khi phát tín hiệu này, nên có thể dễ hơn.
- Android 15, 16 và 17; riêng Android 17 siết thêm việc phát tiếng từ nền.
- Điện thoại ROM Trung Quốc, loại hay chặn app tự chạy.
- Android Auto thật, loa xe, và giọng đọc (máy ảo không có máy đọc).

## 2. Chỉ báo camera xe sắp đi qua

**Hỏi:** hiện app báo cả camera ở đường khác hoặc nằm sau chỗ rẽ. Quy tắc nào bớt báo nhầm mà không sót camera thật?

**Cách thử:** giả lập 280 chuyến ô tô trong nội đô, 119 giờ lái, đi qua 2.007 lượt camera, GPS lệch ngẫu nhiên cỡ 4 m. "Báo nhầm" là báo
rồi mà xe không hề tới gần camera đó trong vòng 35 m. "Biết chỗ rẽ" là biết còn bao nhiêu mét tới chỗ rẽ kế tiếp, thứ gnavigator đang đọc
từ thông báo của Google Maps; ở đây coi như số đó luôn đúng.

| Quy tắc | Báo nhầm, hai đợt chạy | Sót |
|---|---|---|
| Hiện nay: chỉ xét hướng và khoảng cách | 13% và 15% | 2 lượt |
| Đòi xe đang đi trên một đường chạy sát camera, cùng tầng | 9% và 11% | 5 lượt |
| Biết chỗ rẽ: camera nằm sau chỗ sắp rẽ thì chờ | 6% và 8% | 2 lượt |
| **Cả hai, nhưng còn dưới 150 m thì chỉ cần cùng tầng** | **4% và 7%** | 2 lượt |

**Kết luận:** quy tắc cuối bớt được hơn một nửa số lần báo nhầm mà không sót thêm. Đổi lại, số lần báo muộn, khi chỉ còn dưới 100 m, tăng
từ 2% lên 5%. Khi Google Maps không dẫn đường thì không biết chỗ rẽ, chỉ còn mức 9–11%.

Cách đếm khác với [bài thử 1](01-thu-tren-may-chu.md#4-nên-nói-bao-nhiêu-câu) nên con số tuyệt đối cũng khác; chỉ nên so giữa các dòng
trong bảng này.
