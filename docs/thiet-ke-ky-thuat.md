# Thiết kế: thêm giọng nói và tự bật cho gnavigator khi đi ô tô

23/12/2026 · đi kèm [bản kế hoạch](plan.md#nếu-app-có-sẵn-chưa-vừa-ý) · dành cho người viết app

Chủ xe không cần đọc tệp này. Chỉ làm khi chủ xe đã thử app có sẵn mà chưa vừa ý, và đã duyệt.

## Phạm vi

- Làm ngay trong app gnavigator trên điện thoại (`android/app`), không có app mới. Phần tính giới hạn tốc độ và camera đã chạy được,
  hiện chỉ gửi rung sang đồng hồ; việc này thêm đường ra bằng tiếng và cách tự bật.
- Google Maps vẫn ở trên màn xe qua Android Auto. App chỉ nói, không vẽ gì lên màn xe.
- Không làm: màn hình riêng cho ô tô, tự dẫn đường bằng giọng, app cho hộp Android. Thiết kế cho hộp còn ở
  [commit 875395a](https://github.com/pichu124/androidbox/blob/875395acde97eaf01dc5500f805c4da5f5fa072b/docs/thiet-ke-ky-thuat.md).

## Các cách đã cân nhắc

| Cách | Được | Mất | |
|---|---|---|---|
| **Chỉ nói, Google Maps giữ màn xe** | 0₫, không mẹo, máy khởi động lại vẫn chạy | Không có hình riêng | Chọn |
| Lên màn xe qua kênh thử nội bộ của CH Play | Có hình thật; hai người đã làm được trên xe thật ([1](https://github.com/jantursky/AutoScope), [2](https://github.com/chaechan-lim/car-apps)) | 25 USD một lần, che mất Google Maps, mỗi chuyến phải tự mở. Google đã gỡ app thứ nhất vì sai loại. Chưa ai xác nhận trên ROM Trung Quốc; AI Maps mà hiện trong Android Auto của máy này thì cách này cũng nhiều khả năng được | Để sau, nếu vẫn thiếu hình |
| Mua app bán sẵn cùng kiểu, ví dụ [GSpeed](https://icar.vn/san-pham/canh-bao-toc-do-gioi-han-gspeed) | Không phải viết gì; hãng nói chạy song song với Google Maps | 330.000₫ mỗi năm, App Store chấm 2,6 trên 42 lượt, không nói gì về Android Auto | Chủ xe tự chọn nếu không muốn chờ |
| Mẹo cài ngoài: AnyAuto, KingInstaller, Fermata, MyCar | 0₫ | AnyAuto [không hiện trên ROM Trung Quốc](https://github.com/GitMag/AnyAuto/issues/15), mấy cái kia dùng cùng mẹo nên nhiều khả năng cũng vậy; vài cái cần Shizuku, phải bật lại sau mỗi lần khởi động máy | Bỏ |

## Các phần thêm vào

| Tệp | Việc |
|---|---|
| `voice/SpokenAlerts.kt` | Kotlin thuần, không đụng Android. Nhận trạng thái của `SafetyEngine` mỗi giây, trả về câu cần nói, tiếng "ting", hoặc không gì. Kiểm thử bằng chuyến đi phát lại |
| `voice/CarVoice.kt` | Phát câu và tiếng "ting" đúng loại âm thanh, xin và trả quyền phát |
| `car/CarLinkReceiver.kt` | Nhận tín hiệu nối, rời Bluetooth, chỉ của đúng địa chỉ xe đã chọn, bỏ qua đồng hồ và tai nghe |
| `DriveService` | Thêm cờ "đang nối xe", xem mục dưới |
| `MainActivity` | Chọn xe trong danh sách Bluetooth đã ghép, chọn giọng, bật tắt "ting", nút "Nói thử", danh sách quyền còn thiếu |

**Ai được bật, tắt dịch vụ.** Hiện chỉ thông báo của Google Maps tự bật `DriveService`; giờ thêm Bluetooth, nên cờ "đang nối xe" phải được
ưu tiên:

- Nối xe khi dịch vụ đã chạy: vẫn phải đổi `SafetyEngine` sang ô tô và bật giọng. `onStartCommand` hiện bỏ qua lệnh thứ hai.
- Đang nối xe thì `onGuidanceEnded` không được dừng dịch vụ.
- Rời xe quá 60 giây mới dừng, và đặt `autoTried = true` để thông báo Google Maps không bật lại ngay.
- Truyền thẳng `Vehicle.CAR` vào `SafetyEngine`, không gọi `Roads.setVehicle`, vì cài đặt đó dùng chung với lúc đi xe máy.

## Quy tắc nói

| Tình huống | App làm gì |
|---|---|
| Đã có vị trí, và xe lần đầu chạy quá 10 km/h | "Đã bật cảnh báo". Không có câu này thì app chết và đường vắng camera nghe giống hệt nhau |
| Quá từ 5 km/h, kéo dài 2 giây | "Quá tốc độ, tối đa năm mươi", rồi bíp mỗi 15 giây tới khi hết quá, hoặc 5 giây không có vị trí tốt. Chưa chắc đang ở đường nào (`warnAbove` khác `kmh`) thì chỉ nói "Quá tốc độ" |
| Camera còn 300 m, đang quá tốc độ | "Phía trước có camera" |
| Camera còn 300 m, đi đúng tốc độ | Một tiếng "ting", mỗi camera một lần trong 5 phút |
| Giới hạn vừa giảm, có biển trong dữ liệu, đã giữ 3 giây | "Đoạn này tối đa năm mươi" |
| Mất GPS quá 30 giây | "Mất tín hiệu GPS", một lần |
| Ra ngoài khung dữ liệu (kinh độ 105,28–106,03, vĩ độ 20,56–21,39) | "Hết vùng có dữ liệu", một lần |

- Câu dài 1–2 giây, cách nhau ít nhất 3 giây. Tranh nhau thì ưu tiên: camera, quá tốc độ, giới hạn, còn lại.
- Tất cả chỉ khoảng 25 câu cố định. Khi chủ xe chọn giọng trong `MainActivity`, app dùng máy đọc tiếng Việt có sẵn trong điện thoại tạo
  sẵn thành tệp, sau đó chỉ phát tệp, nên không phải chờ máy đọc khởi động
  ([có máy mất 0,7–1,4 giây](https://github.com/osmandapp/OsmAnd/issues/26847)). Chưa có tệp thì chưa cho tự bật.
- Manifest phải khai `android.intent.action.TTS_SERVICE` trong `<queries>` thì app mới thấy máy đọc. Máy chưa có giọng tiếng Việt thì mở
  trang cài máy đọc của Google.
- `SafetyEngine` hiện không cho biết mã camera ra ngoài. Thêm mã này vào phần nội bộ, không đổi gói tin gửi đồng hồ, để một camera không
  "ting" hai lần.

## Cho tiếng ra loa xe

Android Auto chọn tiếng theo nhãn, không theo app. Bảng dưới lấy từ
[bản phân tích Android Auto 17.7](https://github.com/prototux/AARE/blob/main/docs/research/gearhead-notes.md),
[hướng dẫn của Google](https://developer.android.com/training/cars/apps/navigation) và mã của OsmAnd; tôi chưa thử trên xe nào.

Android Auto chỉ mang được tiếng của app khác khi ROM cấp cho nó quyền `MODIFY_AUDIO_ROUTING`. Loa xe nghe được giọng Google Maps là quyền
này đã có, nên chủ xe phải thử điều đó trước.

| Quy tắc | Vì sao |
|---|---|
| Nhãn `USAGE_ASSISTANCE_NAVIGATION_GUIDANCE`, kiểu `CONTENT_TYPE_SPEECH` | Không có nhãn thì tiếng ở lại loa điện thoại |
| Đang có tiếng mang nhãn dẫn đường (`activePlaybackConfigurations`) thì chờ, tối đa 3 giây | Không cắt ngang câu chỉ đường của Google Maps |
| Mỗi câu xin quyền phát một lần, nói xong trả ngay. Bị ngắt giữa câu thì dừng, nhắc lại một lần | Không xin thì xe có thể bỏ câu đó |
| Điện thoại không phát nhạc: xin `AUDIOFOCUS_GAIN_TRANSIENT`. Đang phát nhạc: xin loại `MAY_DUCK`, kèm nút "tạm dừng nhạc khi nói" | Có xe [im cả chuyến](https://github.com/osmandapp/OsmAnd/issues/26847) nếu chỉ xin nhạc nhỏ lại; OsmAnd sửa đúng theo cách này |
| Chèn 0,3–0,5 giây tiếng "ting" hoặc im lặng trước câu | Kết nối không dây có thể nuốt âm đầu |
| Không đăng ký làm app dẫn đường của Android Auto | Android Auto được quyền bắt app dẫn đường im khi app khác dẫn |
| Giữ `targetSdk` 36 | App khai báo Android 17 mà tự bật từ nền thì [bị tắt tiếng, không báo lỗi](https://developer.android.com/about/versions/17/changes/bg-audio) |

App biết mình đang nối Android Auto hay không nhờ [`CarConnection`](https://developer.android.com/training/cars/apps/library/connection-api).
Không nối thì phải ép tiếng ra loa điện thoại (`setPreferredDevice`). Để mặc định thì máy đang nối Bluetooth sẽ đẩy tiếng sang xe, mà xe chỉ
kêu khi đang chọn nguồn Bluetooth, nghe đài là mất.

## Tự bật khi lên xe

Nhận `ACL_CONNECTED` khai báo trong manifest, so địa chỉ với xe đã chọn, gọi `DriveService`. Cần đủ:

1. Quyền "Thiết bị ở gần" (`BLUETOOTH_CONNECT`).
2. Vị trí "Luôn cho phép". Điều này lúc nào cũng cần.
3. Tắt tối ưu pin cho app. [Thử bằng tín hiệu giả trên máy ảo](spikes/02-tu-bat-va-bao-camera.md) thì thiếu là không bật; Bluetooth thật
   có thể không cần.
4. Trên ROM Trung Quốc: "Tự khởi chạy", "Cho phép chạy nền", và khoá app trong màn hình đa nhiệm.

Máy vẫn chặn thì thử `CompanionDeviceManager`, cách chính thức cho app đi kèm một thiết bị Bluetooth; nó thay được điều 3, không thay được
điều 2. Đường lùi cuối: bấm biểu tượng app khi lên xe.

## Sửa trước khi phát hành

1. **Camera xe không đi qua.** `SafetyEngine.updateCamera` chỉ xét hướng và lệch ngang tới 40 m. Đổi thành ba điều kiện, đã
   [đo bằng giả lập](spikes/02-tu-bat-va-bao-camera.md#2-chỉ-báo-camera-xe-sắp-đi-qua), báo nhầm từ 13–15% còn 4–7%, không sót thêm:
   - Gắn sẵn mỗi camera vào **mọi** đường ô tô chạy trong vòng 35 m, vì 176 trên 195 camera nằm ở chỗ hai phố giao nhau. Chỉ báo khi xe đang
     trên một trong các đường ấy và cùng tầng.
   - Còn dưới 150 m thì chỉ cần cùng tầng, vì tên phố hay đổi ngay tại nút.
   - Google Maps đang dẫn mà camera nằm sau chỗ sắp rẽ thì chờ rẽ xong mới xét. Khoảng cách tới chỗ rẽ lấy từ `NavListener`.
2. **Camera đợt 2.** `.github/scripts/build-roads.sh` ghi cứng tên tệp đợt 1; cho nó đọc cả
   `data/cameras/2026-04-01-du-kien-2026-07.csv` (276 dòng). Phải sửa thêm `read_cameras` trong `tools/gnavtools/roadsdb.py`, vì hàm này
   đang bỏ mọi dòng `planned`, và thêm cờ "dự kiến" vào `roads.bin` cùng `RoadData.kt`.
3. **Khoá ký.** Khoá hiện nằm trong cache của GitHub Actions; tạo khoá mới trong GitHub Secrets. Đổi khoá thì phải gỡ app cũ một lần. Đăng
   ký luôn khoá này: từ 2027 Google đòi mọi app cài ngoài CH Play phải đăng ký, có
   [tài khoản miễn phí cho tối đa 50 máy](https://developer.android.com/developer-verification/guides/limited-distribution).
4. **Luật tốc độ.** Bộ Xây dựng đang [sửa Thông tư 38/2024](https://vnexpress.net/de-xuat-tang-giam-toc-do-toi-da-mot-so-tuyen-duong-5146119.html).
   Bản mới ban hành thì sửa `tools/gnavtools/speed_rules.py` rồi tạo lại dữ liệu.

## Cách kiểm

| Kiểm | Đạt khi |
|---|---|
| Phát lại ít nhất 200 chuyến giả lập | Không câu nào đè câu nào; trung bình không quá 2 câu mỗi 10 phút khi đi đúng tốc độ; báo nhầm camera giảm ít nhất một nửa, và sót không quá 1% số camera xe có đi qua |
| Màn xe giả của Google (Desktop Head Unit), gồm lệnh `focus audio off` giả cảnh xe đang mở đài | Nghe được câu nói khi Google Maps ở trước, có nhạc và không có nhạc |
| Máy ảo Android 17 để mặc định. Không dùng `set-enable-hardening enable`, vì lệnh này áp luật của `targetSdk` 37 cho mọi app | Tự bật từ nền vẫn nói được |
| Nối xe khi Google Maps đã bật dịch vụ từ trước, rồi kết thúc dẫn đường | Vẫn nói, vẫn theo giới hạn ô tô, chỉ dừng khi rời xe |
| Xe đỗ, chủ xe bấm "Nói thử" ba lần: không mở gì, phát nhạc từ điện thoại, mở đài FM | Cả ba đều nghe ra loa xe |
| 2–3 chuyến quen, người ngồi cạnh đếm | Đúng từ 9 trên 10 lần báo, không sót camera đã có trong dữ liệu |
