# Bài thử 1: những gì đã thử trên máy chủ

23/12/2026 · gnavigator tại commit [`a2a766b`](https://github.com/pichu124/gnavigator/commit/a2a766bd810642926c6806b3c51122f79a72f48a) (app 0.3.0)

Các phép thử này chạy trên máy cloud để kiểm tra giả định trước khi lập [kế hoạch](../plan.md); mục 8 chạy trên máy Android
ảo. Chưa có gì chạy trên điện thoại, hộp hay xe thật. Mã thử là mã nháp, không giữ lại; số đo ghi ở đây để đối chiếu về sau.

## 1. Lõi gnavigator có dùng lại được không

Được. Lõi gồm 1.972 dòng Kotlin không đụng tới Android (`safety/`, `route/`, `gmaps/`, `Protocol.kt`, `link/Hud.kt`,
`link/Relay.kt`, `ui/Format.kt`). Biên dịch riêng ngoài Android, **77/77 bài kiểm thử đạt**, gồm cả các bài chạy trên
dữ liệu Hà Nội thật (`roads.bin` 16 MB của bản phát hành `dev`).

Số đo với loại xe ô tô:

| Phép đo | Kết quả |
|---|---|
| 60 cặp điểm ngẫu nhiên | 60/60 có tuyến, dài gấp 1,53 lần đường chim bay, chậm nhất 1,2 giây |
| Giả lập xe đi đúng tuyến | 0 lần đòi tính lại tuyến nhầm |
| 3.000 vị trí GPS giả có nhiễu, đường bất kỳ | 2.716 đúng biển, 178 không rõ, 99 ra biển thấp hơn, 7 ra biển cao hơn |
| 3.000 vị trí ở chỗ có đường song song | 1.906 đúng, 182 không rõ, 850 thấp hơn, 62 cao hơn |

"Đúng" là đúng so với dữ liệu, không phải so với biển thật ngoài đường.

Tệp `roads.bin` 16 MB phủ khung kinh độ 105,28–106,03 và vĩ độ 20,56–21,39, tức Hà Nội và một phần các tỉnh giáp ranh. Khi
nạp, nó chiếm khoảng 57 MB bộ nhớ (49 MB đường, 8 MB đồ thị tìm đường; đo trên máy chủ). Phép vẽ bản đồ lấy cố định vĩ độ
21, nên dùng được cho miền Bắc với sai số tỉ lệ khoảng 1%, còn vào tới TP.HCM thì lệch khoảng 5% và phải sửa.

## 2. Hai app dùng chung một lõi

Đã thử trên bản sao: tách gnavigator thành `:core` (Kotlin thuần), `:mapview` (`RoadMapView`, `MapPainter`) và `:app`;
app ô tô nằm ở repo riêng, kéo hai module kia qua thư mục con như git submodule.

- Phải sửa đúng một chỗ trong mã gnavigator: `Navigator.resolveShared` cần gán `p.lat`, `p.lon` ra biến trước khi
  kiểm tra null, vì Kotlin không ép kiểu ngầm qua ranh giới module.
- Cả hai APK dựng được; 77/77 bài kiểm thử vẫn đạt.
- APK ô tô thử nặng 12,4 MB (đã kèm dữ liệu đường), không còn mã Garmin, không khai báo quyền đọc thông báo.

## 3. Giao diện hiện tại trên màn hình xe

Vẽ bằng Robolectric ở sáu cỡ. App chạy được cả sáu, bộ nhớ khoảng 141–143 MB, nhưng chưa dùng được khi lái: bản đồ luôn
lấy bề ngang 480 m, nên màn càng rộng và thấp thì càng thấy ít đường phía trước.

| Màn hình | Cỡ quy đổi (dp) | Đường thấy được phía trước |
|---|---|---|
| 1280×720, 160 dpi | 1280×720 | khoảng 139 m |
| 1280×720, 240 dpi | 853×480 | khoảng 117 m |
| 1024×600, 160 dpi | 1024×600 | khoảng 135 m |
| 800×480, 160 dpi | 800×480 | khoảng 124 m |
| 1920×720, 240 dpi | 1280×480 | khoảng 78 m |
| 1600×600, 240 dpi | 1067×400 | khoảng 69 m |
| Điện thoại dựng dọc, để so | | khoảng 550 m |

![Màn dẫn đường hiện tại của gnavigator ở cỡ 1280×720](../img/man-hinh-hien-tai.png)

Ở 40 km/h, 139 m là 12 giây; 69 m là 6 giây. Dải đen phía trên chiếm hết bề ngang mà phần lớn để trống, chữ tên đường
trên bản đồ chỉ 12,5 dp.

## 4. Nên nói bao nhiêu câu

Giả lập 200 chuyến ô tô ngẫu nhiên trong nội đô, trung bình 7,7 km và 25 phút, 9,7 lượt rẽ mỗi chuyến.

| Cách nói | Số câu mỗi chuyến | Câu đè lên nhau | Nói chưa xong đã tới chỗ rẽ |
|---|---|---|---|
| Đọc hết: mỗi lượt rẽ hai lần (300 m, 50 m), mỗi lần đổi biển, mỗi camera | 33 (nhiều nhất 59) | 9% | không đo |
| Bộ quy tắc đề xuất trong kế hoạch | 18 (nhiều nhất 34) | 0% | 0% |
| Bộ quy tắc đề xuất, chạy nhanh gấp ba (trung bình 55 km/h) | 17 | 1% | 0% |

43% lượt rẽ cách lượt trước dưới 300 m và 19% dưới 100 m, nên câu "300 mét nữa" cứng nhắc sẽ giẫm lên câu trước.
Trong 18 câu, chỉ khoảng 3 câu là giới hạn giảm; phần còn lại là lượt rẽ. Số câu này chưa tính cảnh báo quá tốc độ và camera.

Chạy lại với 565 chuyến khác thì riêng loại câu giới hạn giảm trung bình là 1,0 câu mỗi 10 phút, nhưng 28% số chuyến có lúc
vượt 2 câu trong một khoảng 10 phút. Vì vậy tiêu chí ở giai đoạn 1 tính theo trung bình.

**Camera báo nhầm.** Giả lập 80 chuyến, 31 giờ lái: 728 lần báo camera ở mốc 300 m, trong đó 65 lần (9%) xe không hề đi qua
camera đó, tức khoảng 2 lần mỗi giờ. Một lần giả lập độc lập trên 189 chuyến ra 11%. Lý do: lõi chỉ xét hướng và khoảng cách,
nên báo cả camera nằm sau chỗ rẽ hoặc trên đường khác.

## 5. Giọng tiếng Việt miễn phí, không cần mạng

Thử giọng Piper `vi_VN-vais1000-medium` (dữ liệu CC BY 4.0) bằng sherpa-onnx 1.13.8. Bản 2.0.4 không đọc được giọng này.

- Một câu dài 2,2 giây tạo mất khoảng 0,26 giây trên một nhân máy chủ. Chưa đo trên hộp.
- Dữ liệu Hà Nội có 22.369 tên đường, bỏ ngõ, ngách, hẻm còn 4.859. Tạo sẵn cả 4.859 tên tốn khoảng 12 MB (Opus 24 kbps).
- Phiên cloud không nghe được bằng tai, nên cho một bộ nhận dạng tiếng nói chép lại: trong 150 tên ngẫu nhiên, 74 tên
  chép đúng hoàn toàn, 83 tên đúng nếu bỏ qua dấu thanh. Một phần lỗi là của bộ nhận dạng.
- Câu lệnh ngắn bị chép sai nhiều: "rẽ trái" thành "dễ cháy", "quay đầu" thành "vui", "đi thẳng" thành "ghi thẳng". Câu
  dài phần lớn đúng. "camera" phải viết thành "ca mê ra".

Kết luận: chưa đủ tốt cho câu lệnh cốt lõi; cần giọng khác và cần người nghe thử. Bản giọng đã thử có gốc chỉ dành cho nghiên
cứu nên không được phát hành cùng app.

## 6. Lỗi có sẵn trong gnavigator nên sửa trước

Đọc mã mà thấy, chưa thử trên máy thật:

- `HomeActivity.listen()` xin vị trí từ nguồn `FUSED_PROVIDER` theo kiểu cũ. Trên Android 12 không có dịch vụ của Google,
  yêu cầu này không bật GPS, nên bản đồ ở màn chính có thể đứng yên. `DriveService` xin đúng cách nên không bị.
- Màu ban đêm lấy theo cờ của hệ thống. Cờ này không đổi khi màn hình cứ sáng liên tục, đúng tình huống trên xe.
- Mũi tên của Google Maps được nhận bằng mã băm ảnh 144×144 của đúng một điện thoại. Máy khác mật độ màn hình sẽ ra "?".

## 7. Độ phủ của dữ liệu

Đọc `roads.bin` của bản phát hành `dev`, chỉ tính đường ô tô đi được. "Nội đô" là ô kinh độ 105,74–105,92, vĩ độ 20,95–21,10
mà gnavigator đang dùng để áp mức mặc định của luật.

| Khu vực, loại đường | Tổng chiều dài | Chưa có giới hạn | Mức mặc định của luật | Theo biển (thẻ trong OpenStreetMap) |
|---|---:|---:|---:|---:|
| Nội đô, đường chính | 1.395 km | 1% | 37% | 61% |
| Nội đô, đường nhỏ | 4.122 km | 0% | 89% | 10% |
| Ngoài nội đô, đường chính | 8.089 km | 78% | 0% | 22% |
| Ngoài nội đô, đường nhỏ | 37.140 km | 99% | 0% | 1% |

Theo các chuyến giả lập, vì xe đi đường chính nhiều hơn:

| Chuyến đi | Quãng đường | Chưa có | Mặc định | Theo biển | Camera trên đường |
|---|---:|---:|---:|---:|---:|
| 60 chuyến ngẫu nhiên trong nội đô, trung bình | 7,6 km | 1% | 22% | 78% | 9 |
| Hồ Gươm → Nội Bài | 27,3 km | 1% | 4% | 96% | 15 |
| Hồ Gươm → Hoà Lạc | 40,2 km | 1% | 2% | 97% | 18 |
| Hồ Gươm → Đông Anh | 17,3 km | 7% | 3% | 90% | 5 |
| Hồ Gươm → Gia Lâm | 13,7 km | 14% | 14% | 72% | 10 |
| Hồ Gươm → Hoài Đức | 17,5 km | 9% | 9% | 82% | 12 |
| Hồ Gươm → Hà Đông | 11,6 km | 0% | 10% | 90% | 11 |
| Hồ Gươm → Thường Tín | 22,4 km | 13% | 17% | 70% | 5 |
| Hồ Gươm → Ecopark | 16,6 km | 16% | 56% | 28% | 3 |
| Hồ Gươm → Sơn Tây | 40,5 km | 60% | 4% | 36% | 12 |

- Trong nội đô, xe gặp trung bình 3,6 điểm camera mỗi 10 phút.
- 168 camera có vị trí: 166 trong nội đô, 2 ở ngoài, không cái nào được đánh dấu là đo tốc độ. Nguồn là đợt công bố tháng
  4/2026 (195 điểm, định vị được 168). Đợt 2 có 276 điểm dự kiến nhưng chưa nằm trong tệp.
- "Theo biển" nghĩa là có người đã ghi biển vào OpenStreetMap; chưa đối chiếu với biển thật.

## 8. Thử vai trò màn hình chính trên máy Android ảo

Máy ảo Android 13 bản gốc của Google (không có CH Play, không có phần mềm của hãng hộp), màn hình 1280×720, chạy hoàn toàn bằng
phần mềm nên rất chậm. Một app nháp nhỏ đóng vai app ô tô: màn hình chính, dịch vụ đọc GPS, ô nổi, ghi chuyến đi xuống đĩa.
App chỉ có quyền vị trí "khi dùng ứng dụng", trừ dòng lỗi hai lần liên tiếp thì có thêm "luôn cho phép".

| Thử | Kết quả |
|---|---|
| Đặt app thường làm màn hình chính bằng một lệnh adb | Được, không cần root. Lần gọi đầu báo "Failed to set default home", gọi lại thì được |
| Mở app khác lên trên | GPS vẫn về mỗi giây |
| Ô nổi trên app khác | Hiện đúng trên app Máy ảnh. Trên trang Cài đặt thì Android tự ẩn |
| Màn hình chính và phần dẫn đường chung một tiến trình, làm lỗi một lần | **App mất luôn vai trò màn hình chính**: hỏi lại hệ thống thì chỉ còn hộp chọn app. Dịch vụ dẫn đường được gọi lại rồi cũng bị hệ thống dừng |
| Màn hình chính ở tiến trình riêng, làm lỗi phần dẫn đường một lần | Vai trò còn nguyên, dịch vụ tự chạy lại, GPS có lại sau khoảng 8 giây (tính từ số lần báo vị trí) |
| Như trên, lỗi thêm lần nữa sau 70 giây | **Android hiện hộp thoại "app keeps stopping" che màn hình, phần dẫn đường đứng im.** Hộp thoại đóng rồi thì hệ thống hẹn 30 phút sau mới gọi lại dịch vụ (nhật ký ghi 1.800.000 ms) |
| Thêm hai thứ: app tự thoát êm khi lỗi, màn hình chính canh và gọi lại dịch vụ; làm lỗi 4 lần, cách nhau khoảng 20 giây | Không có hộp thoại, vai trò còn nguyên, lần nào GPS cũng có lại sau 5–6 giây |
| Tắt ngang máy ảo lúc đang chạy, như hộp mất điện, rồi bật lại và không chạm gì | App tự hiện, đọc lại được chuyến dở (chỉ mất lần ghi cuối, khoảng một giây), 17 giây sau có GPS. Máy ảo quá chậm nên Android tự khởi động lại thêm hai lần rồi mới ổn định; cả hai lần lên tới màn hình chính app đều tự hiện |

Hai kết quả in đậm khớp với mã nguồn Android 13: hệ thống xoá lựa chọn màn hình chính khi tiến trình chứa nó bị lỗi
(`AppErrors.java`), và hoãn gọi lại dịch vụ `BOUND_SERVICE_CRASH_RESTART_DURATION`, 30 phút, từ lần lỗi thứ hai trong vòng hai
phút (`ActiveServices.java`).

Chưa thử được ở đây: Google Maps thật, tiếng nói, phần mềm riêng của hãng hộp, và điện của xe.
