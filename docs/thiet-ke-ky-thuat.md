# Thiết kế kỹ thuật app ô tô

23/12/2026 · đi kèm [bản kế hoạch](plan.md) · dành cho người viết app

Chủ xe không cần đọc tệp này. Mỗi quyết định dưới đây đều ghi lý do; chỗ nào đã thử thì dẫn tới
[báo cáo bài thử 1](spikes/01-thu-tren-may-chu.md), chỗ nào chưa thử thì ghi rõ.

## Tổng quan

```mermaid
flowchart LR
  GPS["GPS của hộp"] --> CORE
  ROADS[("roads.bin<br/>đường và camera Hà Nội")] --> CORE
  subgraph G["repo gnavigator"]
    CORE[":core<br/>khớp đường, tốc độ,<br/>camera, tìm đường"]
    MAP[":mapview<br/>vẽ bản đồ"]
    APP[":app<br/>điện thoại và đồng hồ"]
  end
  subgraph B["repo androidbox"]
    HOME["Màn hình chính"]
    DRIVE["Màn dẫn đường"]
    TILE["Ô nổi trên Google Maps"]
    VOICE["Giọng nói"]
    REC["Lưu chuyến, ghi hành trình"]
  end
  CORE --> APP
  MAP --> APP
  CORE --> DRIVE
  MAP --> DRIVE
  CORE --> TILE
  CORE --> VOICE
  CORE --> REC
  HOME --> DRIVE
```

| Thư mục trong `androidbox` | Nội dung |
|---|---|
| `android/car/` | App ô tô: Kotlin, `minSdk` 29, không cần dịch vụ của Google |
| `gnavigator/` | Repo gnavigator, gắn bằng git submodule ở một commit cố định |
| `tools/voice/` | Công cụ dựng gói giọng |
| `docs/` | Kế hoạch, thiết kế, báo cáo bài thử, quyết định, sổ tay |

- `:core` là Kotlin thuần: `safety/`, `route/`, `gmaps/`, `Protocol.kt`, `link/Hud.kt`, `link/Relay.kt`, `ui/Format.kt`.
  `:mapview` gồm `RoadMapView` và `MapPainter`. Cách tách này đã dựng thử được cả hai APK, 77/77 bài kiểm thử vẫn đạt.
- App ô tô không kéo theo thư viện Garmin và không khai báo quyền đọc thông báo.

## Việc phải sửa trong gnavigator trước

Làm ở repo gnavigator, qua nhánh và bài kiểm thử của repo đó, rồi mới nâng submodule ở đây.

1. Tách module. Chỗ duy nhất phải sửa mã: `Navigator.resolveShared` (`Navigator.kt:111`) gán `p.lat`, `p.lon` ra biến trước
   khi kiểm tra null.
2. `HomeActivity.listen()` (`HomeActivity.kt:428-430`) xin vị trí từ `FUSED_PROVIDER` theo kiểu cũ. Trên Android 12 không có
   dịch vụ của Google, yêu cầu này không bật GPS. Dùng `GPS_PROVIDER`, hoặc `LocationRequest` với `QUALITY_HIGH_ACCURACY`.
3. Màu ban đêm chỉ theo cờ hệ thống, mà cờ này không đổi khi màn hình sáng liên tục. Tính giờ mặt trời lặn từ vị trí và giờ
   GPS.
4. Thêm camera đợt 2. `.github/scripts/build-roads.sh` ghi cứng tên một tệp, `data/cameras/2026-04-01.csv` (195 dòng, định vị
   được 168); sửa cho nó đọc mọi tệp trong thư mục. Tệp dự kiến có 276 dòng, trong khi báo chí nói đợt 2 đã chạy ở 238 nút,
   nên đánh dấu các điểm này là "dự kiến".
5. Gắn camera vào đường. `SafetyEngine.updateCamera` chỉ xét hướng (trước mặt, lệch ngang tới 40 m) và khoảng cách. Trong các
   chuyến giả lập, 9–11% camera được báo ở mốc 300 m là camera mà xe không hề đi qua: xe rẽ trước đó, hoặc camera nằm ở
   đường khác, tầng khác. Khi app tự dẫn thì chỉ lấy camera nằm trên tuyến; khi đi cùng Google Maps thì đòi cùng tên đường,
   cùng tầng.
6. Khoá ký debug đang nằm trong cache của GitHub Actions (`android.yml:28-31`). Theo
   [tài liệu của GitHub](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching), cache bị xoá
   sau 7 ngày không dùng, và với repo công khai thì ai mở pull request cũng đọc được. Tạo khoá mới, để trong GitHub Secrets,
   coi khoá cũ như đã lộ. Đổi khoá thì app gnavigator đang cài phải gỡ ra một lần.
7. Phát hành `roads.bin` theo số cố định. Hiện chỉ có bản `dev`, bị xoá và tạo lại mỗi lần đẩy mã.

Lỗi thứ ba trong báo cáo (mũi tên của Google Maps chỉ nhận trên một dòng điện thoại) thuộc phần đọc thông báo, app ô tô
không dùng.

## Tiến trình, khởi động, quyền

| Thành phần | Tiến trình | Việc |
|---|---|---|
| `HomeActivity` | `:home` | Lớp mỏng đóng vai màn hình chính: nút cho nơi hay đến, Google Maps, tự dẫn đường, màn hình gốc của hãng, Cài đặt. Không vẽ bản đồ, không nạp `roads.bin` |
| `DriveActivity` | chính | Bản đồ, tìm địa điểm, dẫn đường |
| `DriveService` | chính | Dịch vụ nền loại `location`: GPS → `:core` → giọng nói, ô nổi, lưu chuyến, ghi hành trình |

Vì sao tách và vì sao phải tự canh, theo
[kết quả thử trên Android 13 ảo](spikes/01-thu-tren-may-chu.md#8-thử-vai-trò-màn-hình-chính-trên-máy-android-ảo):

- Android xoá lựa chọn màn hình chính khi chính tiến trình chứa nó bị lỗi. Nếu để chung, bản đồ lỗi một lần là app mất vai
  trò đó, lần nổ máy sau hộp không tự vào app nữa.
- Lỗi lần hai trong vòng hai phút thì Android hiện hộp thoại che màn hình, rồi hẹn 30 phút sau mới gọi lại dịch vụ. Tránh bằng
  hai việc, đã thử chạy được:
  - Lớp `Application` đặt `Thread.setDefaultUncaughtExceptionHandler`: ghi nhật ký rồi tự kết thúc tiến trình.
  - `HomeActivity` nối với `DriveService` bằng `bindService`; gặp `onServiceDisconnected` thì gọi `startForegroundService` lại.
- Lỗi ba lần trong năm phút thì mở ở chế độ an toàn: không nối lại chuyến, không vẽ bản đồ, chỉ còn biển tốc độ và camera.
  Phần này chưa thử. Lỗi trong thư viện C++ và app bị treo (ANR) không đi qua bộ bắt lỗi ở trên, cũng chưa thử.
- Android tự mở màn hình chính sau khi khởi động, nên không cần bắt `BOOT_COMPLETED`; dịch vụ được gọi lúc app đang hiện nên
  được dùng GPS. Đã thử: tắt ngang máy ảo rồi bật lại, app tự hiện, 17 giây sau có GPS. Phát tiếng thì chưa thử. Có hộp [chặn thông báo khởi động](https://github.com/kakaki/auto-launcher/blob/main/docs/ottocast.md)
  gửi tới app ngoài danh sách của hãng, thêm một lý do để đi đường này.
- Đặt làm màn hình chính: thử `RoleManager.createRequestRoleIntent(ROLE_HOME)` trên màn hình trước; không được thì dùng
  `adb shell cmd package set-home-activity <gói>/.HomeActivity`; báo lỗi thì gọi lại, trên máy ảo lần đầu cũng không được. Sau
  khi đặt phải đợi khoảng hai phút rồi mới ngắt điện.
- Đặt xong màn hình chính thì tắt gỡ lỗi (ADB) trên hộp: có người dùng thấy
  [bật ADB làm mất CarPlay](https://xdaforums.com/t/ab-launcher-lightweight-split-screen-launcher-for-android-car-head-units-ai-boxes-beta-looking-for-testers.4792605/).
- Không tắt gói hệ thống nào của hộp: [có người làm vậy và hộp không lên nữa](https://github.com/teab0www/carlinkit-tbox-ultra2-recovery).
  Không dùng chế độ khoá ứng dụng (lock task), vì nó chặn Google Maps mở lên.
- Quyền cần: vị trí chính xác, hiển thị trên ứng dụng khác, thông báo, cài ứng dụng (để tự cập nhật), mạng. Trên Android 13,
  quyền vị trí "khi dùng ứng dụng" là đủ, kể cả khi app khác ở trên. Từ Android 14 hệ thống siết hơn, có thể phải xin "Luôn
  cho phép"; thử ở giai đoạn 1. Khai báo `<queries>` cho `com.google.android.apps.maps`.
- `configChanges` gồm cả `density`, `uiMode`, `keyboard`, `navigation`: hộp thoả thuận độ phân giải với xe lúc nối, thiếu các
  mục này thì màn hình bị dựng lại giữa chừng.
- GPS của hộp kém thì phương án dự phòng là GPS rời, USB hoặc Bluetooth. Chưa thử trên hộp nào.
- Màn hình Android lắp sẵn trong xe thường ngủ chứ không khởi động lại, và có máy tắt hẳn app ngoài. Loại này phải thử tự
  chạy riêng, có thể phải thêm app vào danh sách cho phép của máy.

### Lưu và nối lại chuyến

- Lưu nơi đến, chế độ, vị trí trên tuyến, giờ GPS. Ghi ra tệp tạm, `fsync`, rồi đổi tên; mỗi 5 giây và mỗi khi qua một chỗ rẽ.
  Thử tắt ngang máy ảo: tệp còn nguyên, chỉ mất lần ghi cuối.
- Mở lên thấy chuyến dở: dưới 30 phút thì tự đi tiếp, quá 30 phút thì hiện một nút hỏi. So bằng giờ GPS, vì đồng hồ của hộp
  có thể sai sau khi mất điện.
- Đi cùng Google Maps: chỉ nối lại được nơi đến đã chọn trong app. Nơi đến chọn thẳng trong Google Maps thì app không biết.
- Hiện vị trí lần trước ngay khi mở, tô xám cho tới khi có GPS. Bắt GPS từ đầu mất khoảng 24–30 giây ở chỗ thoáng.

## Màn hình

- Màn dẫn đường: bên trái là chỉ dẫn, biển tốc độ, tốc độ, giờ tới nơi; bên phải là bản đồ, không hiện tên ngõ.
- Bản đồ luôn thấy ít nhất 350 m **và** ít nhất 20 giây đường phía trước, lấy mốc xa hơn. Chỉ dùng 20 giây thì ở 18 km/h còn
  100 m, ít hơn bản hiện nay.
- Chữ chính từ 32 dp, chữ phụ từ 24 dp, nút từ 76 dp, theo
  [hướng dẫn của Google cho màn hình ô tô](https://developers.google.com/cars/design/automotive-os/apps/media/guidelines-custom-screens).
  Tên đường trên bản đồ khoảng 20 dp.
- Sáu cỡ phải đúng: 1280×720 (160 và 240 dpi), 1024×600, 800×480, 1920×720 (240 dpi), 1600×600 (240 dpi, chỉ cao 400 dp). Có
  hộp chiếm một dải bên trái khoảng 104 px, nên vẽ theo vùng còn lại, không theo cỡ màn hình. Màn thấp thì ẩn dòng "Sau đó".
- Khi xe đang chạy: khoá ô gõ chữ và danh sách.
- Có nút tăng giảm cỡ giao diện, vì hộp có thể báo mật độ sai.

## Đi cùng Google Maps

- Giao nơi đến bằng `google.navigation:q=<vĩ độ>,<kinh độ>&mode=d` với `setPackage`
  ([tài liệu](https://developer.android.com/guide/components/google-maps-intents)). Không có lệnh công khai nào để dừng Google
  Maps, nên người lái tự thoát.
- Ô nổi: `TYPE_APPLICATION_OVERLAY`, không nhận phím, kéo được, nhớ vị trí theo cỡ màn hình, chạm vào thì về app. Hiện khi app
  không ở trên cùng. Trang Cài đặt của Android ẩn mọi ô nổi, đó là chuyện bình thường.
- Hộp dùng bản Android rút gọn (`ro.config.low_ram`) không cho bật quyền này; kiểm khi mua.
- Không đọc thông báo của Google Maps: Google Maps đã tự nói tiếng Việt, và [điều khoản](plan.md#pháp-lý-an-toàn-riêng-tư) là
  vùng xám.
- Thử thêm khi có máy thật: bấm Home lúc đang dẫn đường, Google Maps
  [tự thu thành ô nhỏ](https://www.droid-life.com/2017/08/28/picture-in-picture-google-maps/) nằm trên màn hình của app. Nếu
  hộp giữ được cách này thì không cần ô nổi.

## Giọng nói

### Quy tắc

| Tình huống | Câu nói | Lúc nào |
|---|---|---|
| Báo trước chỗ rẽ | "Ba trăm mét nữa, rẽ phải vào phố Đào Tấn" | Khi còn 300 m hoặc còn 20 giây, mốc nào đến trước. Bỏ nếu câu "tới nơi" sẽ tới trong 8 giây |
| Tới chỗ rẽ | "Rẽ phải" | Khi còn 50 m hoặc còn 6 giây, mốc nào đến trước |
| Hai chỗ rẽ cách nhau dưới 150 m | "Rẽ phải, rồi rẽ trái ngay" | Gộp vào câu tới nơi của chỗ thứ nhất |
| Vòng xuyến, quay đầu | "Ra ở lối thứ hai", "Quay đầu" | Như chỗ rẽ |
| Lệch tuyến, tới nơi | "Đang tìm đường khác", "Đã tới nơi" | Nói một lần |
| Giới hạn giảm | "Đoạn này tối đa năm mươi" | Chỉ khi giảm, độ tin cậy 2 (theo biển), và giới hạn mới đã giữ 3 giây |
| Quá tốc độ | "Quá tốc độ", sau đó bíp mỗi 15 giây | Vượt từ 5 km/h trong 2 giây. Độ tin cậy 1 (mức mặc định của luật): biển màu xám, chỉ bíp |
| Camera | "Phía trước có camera" | Còn 300 m và đang quá tốc độ. Đi đúng tốc độ: một tiếng "ting" |
| Mất GPS | "Mất tín hiệu GPS" | Quá 10 giây thì biển và tốc độ chuyển xám; quá 30 giây thì nói một lần |
| Ra khỏi vùng dữ liệu | "Hết vùng có dữ liệu" | Nói một lần, rồi im |

Mô phỏng 200 chuyến với ba quy tắc rẽ và quy tắc giới hạn giảm: 18 câu mỗi chuyến, không câu nào đè. Chưa mô phỏng các dòng
còn lại.

- Hàng đợi: rẽ trước, rồi camera, quá tốc độ, giới hạn. Câu chờ quá 4 giây thì bỏ.
- Phát với `USAGE_ASSISTANCE_NAVIGATION_GUIDANCE` và xin `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK`: nhạc trên hộp tự nhỏ lại.
  Android [không làm nhỏ giọng dẫn đường của app khác](https://developer.android.com/media/optimize/audio-focus), nên phải tự
  chờ: `AudioManager.AudioPlaybackCallback` cho app thường biết khi nào có app khác đang phát loại tiếng này.
- Hộp Carlinkit nguyên bản [gộp tiếng dẫn đường chung với tiếng nhạc](https://github.com/suburbazine/TboxCockpitLauncher/blob/HEAD/native/stinger_alt_audio/README.md),
  nên khi xe đang ở nguồn FM có thể không nghe thấy app. Phần mềm không sửa được, phải kiểm khi mua.

### Gói giọng

- Khoảng 60 câu cốt lõi và 4.859 tên đường tạo sẵn, Opus 24 kbps, khoảng 12 MB, nằm trong APK. Tên chưa có trong gói, hoặc ngõ,
  ngách, hẻm, thì chỉ đọc hướng rẽ.
- Gói giọng dựng từ đúng tệp `roads.bin` sẽ đi kèm, trong cùng một lần dựng.
- Người nhà đọc 60 câu thì tên đường vẫn là giọng máy, một câu sẽ có hai giọng. Vì vậy chỉ dùng cách này khi không giọng máy
  nào đọc được câu ngắn.
- Giấy phép phải cho đăng công khai. Bản giọng Piper tôi đã thử có gốc chỉ dành cho nghiên cứu, không được phát hành. Dùng
  [bản mới dựng từ giọng gốc mở](https://huggingface.co/rhasspy/piper-voices/blob/main/vi/vi_VN/vais1000/medium/MODEL_CARD),
  ghi nguồn VAIS-1000 (CC BY 4.0). Ứng viên khác: [VieNeu-TTS v3 Turbo](https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo)
  (Apache-2.0, có giọng Bắc, Trung, Nam), dựng trên máy tính.
- Viết "ca mê ra", không viết "camera", thì giọng mới đọc đúng.
- Mẫu gửi chủ xe: ba giọng, mỗi giọng 10 câu và 20 tên đường.

## Dữ liệu

- `roads.bin` không nằm trong mã nguồn gnavigator. Lấy từ một bản phát hành có số cố định (việc 7 ở trên), không lấy bản
  `dev`. App chỉ đọc đúng phiên bản định dạng 2, nên dữ liệu và submodule phải nâng cùng nhau.
- Vùng hiện nay: kinh độ 105,28–106,03, vĩ độ 20,56–21,39. Mức mặc định của luật chỉ áp trong ô nội đô 105,74–105,92 /
  20,95–21,10; ngoài ô đó, 78% chiều dài đường chính chưa có giới hạn, và app để trống chứ không đoán.
- Nạp chiếm khoảng 57 MB bộ nhớ. Thêm các tỉnh giáp Hà Nội là đổi vùng rồi dựng lại; cả nước thì phải chia theo vùng. Phép vẽ
  bản đồ lấy cố định vĩ độ 21, vào tới TP.HCM thì lệch khoảng 5%.
- Hằng tháng: đặt lịch cho GitHub Actions dựng lại dữ liệu đường (gnavigator hiện chỉ dựng khi có mã mới). Đợt camera mới thì
  thêm một tệp CSV vào `data/cameras/`, sau khi đã làm việc 4 ở trên.
- App luôn hiện ngày của dữ liệu đường và ngày của danh sách camera.

## Ghi hành trình và đo tiêu chí

- Ghi: giờ, vị trí, tốc độ, độ chính xác GPS, đường đang khớp, giới hạn và độ tin cậy, câu đã phát. Không ghi tiếng, không ghi
  hình. Chỉ lưu trong vùng riêng của app, tự xoá sau 30 ngày, có nút tắt và nút xoá.
- Đỗ xe rồi, app liệt kê các câu vừa phát để người lái đánh dấu câu nào sai. Bản ghi tự nó không biết biển thật ngoài đường ghi
  gì, nên "báo sai" chỉ đếm được theo cách này.
- Xuất tệp bằng tay khi cần soi. Repo này công khai: không bao giờ đưa bản ghi hành trình, địa chỉ hay khoá vào đây.
- Danh sách [20 tuyến có sẵn của gnavigator](https://github.com/pichu124/gnavigator/blob/HEAD/docs/spikes/07-free-data.md) dùng
  để đối chiếu biển tốc độ khi tiện đường.

## Dựng, ký, cập nhật

- GitHub Actions dựng APK, chạy kiểm thử, chụp màn hình sáu cỡ mỗi lần đẩy mã, và phát hành có số (`car-<n>`).
- Một khoá ký duy nhất, để trong GitHub Secrets, có bản sao ngoài GitHub do chủ xe giữ. Khác khoá thì Android từ chối cập
  nhật, phải gỡ app rồi đặt lại màn hình chính từ đầu.
- Cập nhật trên hộp: khi xe đỗ và có mạng, app xem bản phát hành mới, tải APK và mở trình cài đặt của Android; chủ xe bấm một
  lần. Hộp chặn cách này thì cài bằng adb từ máy tính; hộp Carlinkit tắt gỡ lỗi không dây sau mỗi lần khởi động nên lần nào
  cũng phải bật lại.
- Từ 2027 Google đòi xác minh người phát triển với app ngoài cửa hàng trên máy có chứng nhận. Cài bằng adb
  [không bị ảnh hưởng](https://developer.android.com/developer-verification/guides/faq); muốn giữ cách bấm cập nhật thì đăng ký
  tài khoản miễn phí cho tối đa 50 thiết bị.

## Kiểm thử

| Tầng | Nội dung |
|---|---|
| Máy chủ, mỗi lần đẩy mã | 77 bài sẵn có của lõi; quy tắc giọng nói trên tuyến giả lập (số câu, câu đè, câu trễ); camera báo nhầm trên tuyến giả lập; lưu và nối chuyến; ảnh màn hình sáu cỡ |
| Máy Android ảo, trước mỗi bản phát hành | Đặt làm màn hình chính, khởi động lại, ngắt điện đột ngột, làm lỗi từng tiến trình, mở app khác lên trên |
| Điện thoại, giai đoạn 1 | Như trên với Google Maps thật; đo pin, nhiệt, số câu mỗi 10 phút |
| Hộp trong xe, giai đoạn 2 | [Danh sách kiểm tra khi mua](mua-hop.md#kiểm-tra-trước-khi-trả-tiền), 10 lần nổ máy, đường trên cao, hầm, ngõ hẹp |

## Hộp Raspberry Pi 5

Tuỳ chọn, sau giai đoạn 2, chỉ cho xe có CarPlay cắm dây. Nền tảng: [Pi2Carplay](https://github.com/Fotsbeats/Pi2Carplay) (Android
16, tệp có đuôi `-bootfix`), cần bo từ 2 GB, khuyên dùng 4 GB. Mã của tác giả theo GPL-2.0, nhưng phần giao tiếp CarPlay là thư
viện đóng và phần Android nền chỉ cho dùng phi thương mại.

1. Cài lần đầu trên bàn, nguồn 5 V tối thiểu 3 A. Dùng tài khoản Google phụ, vì có thư viện đóng.
2. Cắm cổng USB-C của Pi vào cổng CarPlay của xe đang đỗ; cổng này cấp luôn điện nên phải đủ 5 V/3 A. Không có hình thì thử ba
   cách sửa trong [báo cáo của chủ xe Nissan Note Aura](https://github.com/Fotsbeats/Pi2Carplay/issues/1). **Dừng nếu sau hai buổi
   vẫn không có hình.**
3. Lắp GPS USB, cài app ô tô, lái thử.
4. Làm nguồn và vỏ sau cùng: có cầu chì, chống cắm ngược, chịu được xung điện của xe, tắt hẳn khi đỗ. Pi 5 đã tắt máy vẫn
   [ăn 1–1,4 W](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/power-supplies.adoc)
   nếu không chỉnh, đủ làm yếu ắc quy sau khoảng một tuần. Đặt chỗ khuất nắng: Pi 5 chịu tối đa 70 °C.

## Giấy phép

- Dữ liệu đường: OpenStreetMap, ODbL. Tự dùng thì không ràng buộc; đăng APK công khai thì phải ghi nguồn, kèm giấy phép và cách
  dựng dữ liệu, như bản phát hành của gnavigator đang làm.
- Phông chữ, giọng đọc, thư viện: ghi trong màn "Giới thiệu" của app.

## Quy tắc cho các phiên làm việc sau

- Chưa duyệt [bản kế hoạch](plan.md) thì chưa viết app.
- Mở phiên thì chọn cả hai repo `androidbox` và `gnavigator`; việc thuộc lõi sửa ở gnavigator trước.
- Mỗi giai đoạn có kế hoạch riêng trong `docs/superpowers/plans/`, kết quả thử ghi vào `docs/spikes/`, quyết định ghi vào
  `docs/decisions.md`.
- Số đo phải ghi rõ đo trên máy chủ, máy ảo, điện thoại hay hộp thật.
