# Kế hoạch làm hộp Android cho ô tô từ gnavigator

23/12/2026 · bản nháp chờ bạn duyệt, chưa bắt đầu viết app

## Tóm tắt

**Làm được, nhưng cách làm tuỳ vào xe của bạn.** gnavigator đã có phần khó nhất: tìm đường, giới hạn tốc độ và camera
phạt nguội ở Hà Nội, chạy không cần mạng. Tôi đã tách thử phần đó sang một app ô tô riêng và dựng được app
([báo cáo thử](spikes/01-thu-tren-may-chu.md)). Còn phải làm màn hình ngang, giọng nói tiếng Việt và phần tự chạy khi nổ
máy. Mọi thứ mới chạy trên máy chủ và máy Android ảo, chưa lên điện thoại, hộp hay xe thật.

**App thì tự làm, còn hộp thì nên mua loại bán sẵn.** Phần đưa hình từ hộp lên màn hình zin là phần mềm riêng của hãng làm
hộp; mua hộp là có luôn. Tự chế bằng Raspberry Pi 5 (một bo mạch máy tính nhỏ) không rẻ hơn khi tính cả vỏ và nguồn, và tới
giờ tôi mới thấy người ta chạy được trên hai chiếc xe.

**Chi phí.** Hai giai đoạn đầu 0₫, làm trên điện thoại bạn đang có. Sau đó tuỳ xe: 0₫ nếu xe đã thay màn hình Android,
khoảng 3,4–5 triệu nếu mua hộp cho màn hình zin có CarPlay cắm dây. Google Maps trên hộp cần mạng: phát Wi-Fi từ điện thoại
thì không tốn thêm, SIM data riêng khoảng 65.000–120.000₫ mỗi tháng.

**Thời gian.** Phần của Claude khoảng một đến hai giờ mỗi giai đoạn. Phần lâu là các chuyến lái thử của bạn: mỗi tuần 2–3
chuyến thì khoảng hai tuần nữa có bản dùng trên điện thoại, sáu đến tám tuần nữa mới lên màn hình xe, vì giai đoạn 1 cần đủ
5 giờ lái thử. Lái hằng ngày thì nhanh hơn.

**Khi xong,** bạn nổ máy, chờ khoảng nửa phút tới một phút, màn hình xe tự hiện app với vài nút to cho những nơi hay đến.
Bấm một nút là Google Maps mở ra dẫn đường, còn app thu thành một ô nhỏ ở góc: biển tốc độ, tốc độ xe, camera phạt nguội
sắp tới. Đó là phần Google Maps còn thiếu ở Việt Nam:
[không báo camera, gần như không có giới hạn tốc độ](https://thanhnien.vn/diem-tru-cua-google-maps-ung-dung-tren-o-to-185260304201330812.htm).

**Bạn cần làm hai việc:** điền [phiếu thông tin xe](#phiếu-thông-tin-xe-khoảng-10-phút) và chốt [4 câu](#bốn-câu-cần-chốt).

### Khi nào không cần dự án này

- Chỉ muốn có cảnh báo camera: hộp [Vietmap BS10 Lite](https://vietmap.vn/vietmap-bs10lite) làm được ngay, khoảng 4,7–5
  triệu, kèm 3 năm Vietmap Live; sau đó [590.000₫ mỗi năm](https://vietmaplive.vietmap.vn/cach-mua.html).
- Chỉ cần Google Maps và nhạc: cứ cắm thẳng điện thoại vào xe. Theo nhiều người dùng trên diễn đàn, cách này
  [mượt hơn dùng hộp](https://voz.vn/t/chon-androibox-hay-dien-thoai-de-su-dung-cho-man-hinh-zin-cua-xe-o-to.975662/).

Dự án này đáng làm khi bạn muốn app của chính mình, sửa được theo ý và không phải trả phí thuê bao.

## Bạn cần làm gì

### Bốn câu cần chốt

Chưa có ý kiến thì nhắn "theo đề xuất".

| # | Câu hỏi | Đề xuất của tôi |
|---|---|---|
| 1 | Mua hộp bán sẵn (A), tự lắp bằng Raspberry Pi (B), hay dùng điện thoại với Android Auto (C)? | Chọn tạm A, có phiếu xe rồi chốt hẳn. Thích tự tay lắp thiết bị thì vẫn nên làm A trước, rồi B |
| 2 | Bấm nơi đến xong thì mở Google Maps, hay để app tự dẫn? | Mở Google Maps, vì nó biết chỗ nào đang tắc. Muốn tránh hẳn [điều khoản của Google](#pháp-lý-an-toàn-riêng-tư) thì để app tự dẫn |
| 3 | Đang đi đúng tốc độ mà tới gần camera thì app làm gì? | Kêu một tiếng "ting" và hiện khoảng cách, không nói. Trong nội đô khoảng 3–4 lần mỗi 10 phút, thấy nhiều thì tắt được |
| 4 | Chi tối đa bao nhiêu cho thiết bị? | 5 triệu, chỉ chi sau khi bạn duyệt ở mốc 2. Riêng xe chỉ có CarPlay không dây có thể cần hộp 7,9–10,5 triệu, khi đó tôi hỏi lại bạn |

### Phiếu thông tin xe (khoảng 10 phút)

Trả lời theo số, ngay trong khung chat, và gửi kèm ảnh ở đó. Đừng tải ảnh lên trang GitHub của dự án này, vì ai cũng xem
được.

1. Hãng, tên xe, năm sản xuất, phiên bản (ví dụ: Toyota Vios 2021 bản G). Xe còn bảo hành tới khi nào?
2. Màn hình còn zin hay đã thay? Nếu đã thay màn hình Android, thử cài
   [bản gnavigator hiện có](https://github.com/pichu124/gnavigator/releases/download/dev/gnavigator.apk): máy dưới Android 10
   sẽ báo không cài được, dù trang Giới thiệu ghi số cao hơn.
3. Cắm điện thoại vào từng cổng USB của xe bằng cáp truyền được dữ liệu: iPhone có hiện CarPlay không, máy Android có hiện
   Android Auto không? Nối không dây được không? Không có iPhone thì mượn, hoặc xem sách hướng dẫn của xe.
4. Cắm đèn USB hoặc dây sạc có đèn báo vào cổng đó, tắt máy, khoá xe rồi nhìn qua kính: đèn tắt hay còn sáng? Nửa tiếng sau
   xem lại lần nữa, trong lúc chờ thì trả lời các câu khác. (Để biết hộp có hút ắc quy khi xe đỗ không.)
5. Có điện thoại hay máy tính bảng Android nào đang để không? Ghi tên máy và phiên bản Android.
6. Bạn hay lái ở đâu: nội đô, các huyện quanh Hà Nội, hay tỉnh khác?
7. Trên xe, bạn đang nghe gọi, nghe nhạc, nghe đài bằng gì? Cái nào nhất định phải giữ?
8. Ảnh màn hình trung tâm và các cổng USB.

## Chọn thiết bị theo xe

- **CarPlay, Android Auto**: tính năng có sẵn của xe, đưa iPhone (CarPlay) hoặc điện thoại Android (Android Auto) lên màn
  hình xe, qua dây hoặc không dây.
- **Hộp Android**: hộp nhỏ cắm vào cổng USB của xe. Nó giả làm một chiếc điện thoại đang chạy CarPlay để đưa hình của mình
  lên màn zin, và nhận lại các cú chạm. Vì vậy phần lớn hộp chỉ dùng được khi xe có CarPlay cắm dây
  ([Carlinkit](https://www.carlinkit.com/ambient), [HTD](https://htd.net.vn/mau-xe-moi-ho-tro-android-box/)).
- **Màn hình Android**: màn hình lắp thay màn zin, tự nó chạy Android nên không cần hộp.

| Màn hình trong xe | Nên dùng | Tiền thiết bị |
|---|---|---|
| 1. Đã thay màn hình Android | Cài thẳng app, miễn là máy chạy Android 10 trở lên; có máy ghi "Android 13" mà [bên trong là Android 9](https://xdaforums.com/t/b200-android-head-unit-ac8257-8-256-gb-mcu-ms1-build-kc1g0103-info-root-firmware-unbrick.4791776/) | 0₫ |
| 2. Màn zin, có CarPlay **cắm dây** | Hộp bán sẵn, đặt app của bạn làm màn hình hiện ra đầu tiên. Đề xuất: Carlinkit Tbox Ambient ([phiếu mua hộp](mua-hop.md)) | 3,4–5 triệu |
| 3. Màn zin, chỉ có CarPlay **không dây** | Thử trước bằng điện thoại Android 12 trở lên với [DroidCar](https://github.com/ezn24/DroidCar), app miễn phí đưa màn hình điện thoại lên xe. Không được thì cần loại hộp riêng, như [HTD D10 Plus](https://htd.net.vn/san-pham/htd-d10-plus/) | 0₫ để thử; hộp 7,9–10,5 triệu |
| 4. Màn zin, chỉ có Android Auto | Hộp ghi rõ nhận Android Auto cắm dây; [dòng Ambient đã chạy như vậy trên một xe Mitsubishi](https://github.com/huypvnurani/didactic-fortnight). Không muốn thêm hộp thì chọn hướng C | 3,4–4 triệu, hoặc 25 USD (khoảng 650.000₫) |
| 5. Chỉ có radio | Máy tính bảng 4G cũ trên giá đỡ, tháo ra khi đỗ ([Galaxy Tab A7 Lite](https://dienthoaivui.com.vn/samsung-galaxy-tab-a7-lite-t225-cu-xuoc-can)), hoặc thay màn hình Android | khoảng 1,6 triệu, hoặc [từ 2,5 triệu](https://carplus.vn/man-hinh-android-oledpro-a3-platinum) |

Xe VinFast: VF 3 [mua thêm được CarPlay và Android Auto chính hãng](https://tuoitre.vn/vinfast-vf-3-chinh-thuc-nang-cap-chinh-hang-bo-sung-tinh-nang-nhieu-nguoi-can-gia-gan-3-trieu-20260423082824297.htm)
từ 2,9 triệu. VF 5 thì tôi chưa thấy hộp nào được chứng minh là chạy.

## Ba hướng làm

| | A. App + hộp bán sẵn (đề xuất) | B. Tự lắp hộp Raspberry Pi 5 | C. Điện thoại + Android Auto |
|---|---|---|---|
| Được | Chắc nhất; giữ màn zin; hộp có sẵn GPS và khe SIM | Tự chọn phần cứng và bản Android; riêng phần nối với CarPlay vẫn dùng thư viện đóng của người khác | Không thêm hộp nào vào xe |
| Mất | Phụ thuộc phần mềm của hãng hộp; mỗi lần nổ máy chờ khoảng nửa phút tới một phút; Google Maps cần mạng | Tự lo nguồn điện, vỏ, chống nóng; chưa chắc chạy trên xe bạn | Phải làm riêng một giao diện theo khuôn của Google; đi đâu cũng phải cắm điện thoại |
| Tiền | 3,4–5 triệu; 0₫ nếu xe đã có màn hình Android | Linh kiện 3,6–5,1 triệu, chưa kể vỏ, nguồn, cáp | 25 USD trả Google một lần: xe chỉ nhận app loại này khi cài từ CH Play, dù chỉ mình bạn dùng |

App làm cho hướng A cũng chạy được trên B, nên chọn A rồi sau này vẫn đổi sang B được.

**Khi đã cắm hộp,** nhạc và CH Play dùng ngay trên hộp; điện thoại vẫn nối CarPlay hoặc Android Auto không dây vào hộp được.
Gọi điện thì ghép Bluetooth điện thoại với hộp, nhưng có người kể nút nghe trên vô lăng
[bị hiểu thành phím Back](https://voz.vn/p/42127486/), nên phải thử cuộc gọi trước khi trả tiền.

## App trông và nói thế nào

| | Đi cùng Google Maps (đề xuất) | App tự dẫn đường |
|---|---|---|
| Nổ máy xong | App hiện trước: 2–4 nút to cho nơi hay đến và ô tìm kiếm, mất mạng vẫn tìm được | Như bên trái |
| Chọn nơi đến xong | Google Maps mở toàn màn hình và chỉ đường bằng giọng của nó; app thu thành ô nhỏ | App chỉ đường |
| App nói gì | Quá tốc độ, camera, giới hạn vừa giảm, mất GPS | Thêm các câu chỉ đường |
| Cần mạng | Có | Không |

![Đi cùng Google Maps: app là ô nhỏ ở góc](img/man-hinh-o-nho.png)

*Đi cùng Google Maps. Nền nhạt là hình thay thế cho Google Maps, ô đen ở góc là app của bạn.*

![App tự dẫn đường](img/man-hinh-de-xuat.png)

*App tự dẫn: còn 300 m thì rẽ phải, ngay đó có camera. Cả hai là hình phác thảo. Dữ liệu bản đồ © OpenStreetMap
contributors.*

| Lúc nào | App làm gì |
|---|---|
| Sắp tới chỗ rẽ (khi app tự dẫn) | "Ba trăm mét nữa, rẽ phải vào phố Đào Tấn"; tới nơi nhắc "Rẽ phải" |
| Giới hạn tốc độ vừa giảm | "Đoạn này tối đa năm mươi" |
| Chạy quá từ 5 km/h | Nói "Quá tốc độ" một lần, sau đó bíp mỗi 15 giây |
| Tới gần camera | Đang quá tốc độ: "Phía trước có camera". Đi đúng tốc độ: một tiếng "ting" |
| Mất GPS | Quá 10 giây: biển tốc độ chuyển xám. Quá 30 giây: nói "Mất tín hiệu GPS" một lần |

- **Nói ít.** Đọc hết mọi thứ thì một chuyến 25 phút trong nội đô có khoảng 33 câu. Theo cách trên thì app tự dẫn nói khoảng
  18 câu, đi cùng Google Maps khoảng 3 câu, chưa tính cảnh báo quá tốc độ và camera (200 chuyến giả lập).
- **Bạn nghe rồi chọn giọng.** Giọng miễn phí tôi thử, chấm bằng máy nhận dạng tiếng nói, đọc câu dài phần lớn đúng nhưng câu
  ngắn như "rẽ trái" hay bị nghe nhầm. Giai đoạn 0 sẽ có ba giọng khác để bạn chọn.
- **Tắt máy rồi đi tiếp.** Tắt máy thì hộp thường mất điện ngay, nên app lưu liên tục nơi đến và quãng đã đi. Nổ máy lại trong 30
  phút thì app tự đi tiếp. Nơi đến chọn thẳng trong Google Maps thì app không biết, phải chọn lại.
- **Khi xe đang chạy,** app khoá ô gõ chữ và danh sách, chỉ còn các nút to.

App sẽ **không** báo chốt cảnh sát, không đụng vào dây điện hay hệ thống điều khiển của xe, không nối đồng hồ Garmin (việc đó
app trên điện thoại vẫn lo).

## Dữ liệu tới đâu

Phần quãng đường mà app biết giới hạn tốc độ, đo trên [các tuyến giả lập](spikes/01-thu-tren-may-chu.md#7-độ-phủ-của-dữ-liệu):

| Trong nội đô | Hồ Gươm → Nội Bài, Hoà Lạc | → Đông Anh, Hoài Đức, Thường Tín, Gia Lâm | → Sơn Tây |
|---:|---:|---:|---:|
| 99% | 99% | 86–93% | 40% |

- Con số này nói app *có* dữ liệu, chưa nói dữ liệu đúng với biển ngoài đường; giai đoạn 0 sẽ kiểm. Chỗ không có dữ liệu thì
  app im lặng. Bạn hay đi xa thì phải bổ sung dữ liệu trước khi làm màn hình.
- Hiện có 168 điểm camera, gần hết nằm trong nội đô, mới là đợt 1. Đợt 2 chạy từ 1/7/2026; gnavigator đã có
  [danh sách dự kiến 276 điểm](https://github.com/pichu124/gnavigator/tree/HEAD/data/cameras) nhưng chưa đưa vào app, giai
  đoạn 0 sẽ thêm. Danh sách không ghi camera nào đo tốc độ, nên app không phân biệt được.
- App ghi lại đường đi, tốc độ và các câu đã báo để tìm chỗ báo sai. Bản ghi chỉ nằm trong máy, có nút tắt và nút xoá.

## Các giai đoạn

```mermaid
flowchart LR
  P0["Giai đoạn 0<br/>Biết xe, thử đồ có sẵn"] --> G1{{"Mốc duyệt 1<br/>hướng, giọng, bố cục"}}
  G1 --> P1["Giai đoạn 1<br/>Bản ô tô trên điện thoại"] --> G2{{"Mốc duyệt 2<br/>tiền mua hộp"}}
  G2 --> P2["Giai đoạn 2<br/>Lên màn hình xe"] --> P3["Giai đoạn 3<br/>Dùng hằng ngày"]
  P2 -.-> P4["Tuỳ chọn<br/>Hộp Raspberry Pi 5"]
```

### Giai đoạn 0: biết xe và thử bằng đồ có sẵn (0₫)

| Bạn | Claude |
|---|---|
| Chốt 4 câu, điền phiếu xe | Tách phần lõi của gnavigator để hai app dùng chung, thêm camera đợt 2 |
| Cài [bản gnavigator hiện có](https://github.com/pichu124/gnavigator/releases/download/dev/gnavigator.apk) (máy đang có bản cũ hơn 23/12 thì phải gỡ ra trước). Trước khi chạy, bấm nút "Xe máy ⇄" để đổi sang ô tô rồi bấm "Cảnh báo tốc độ"; chưa bấm thì biển tốc độ không hiện. Để máy dọc trên giá đỡ, đi 2–3 chuyến quen. Người ngồi cạnh ghi chỗ nào biển tốc độ sai, hoặc bạn ghi lại sau khi đỗ | Sửa ba lỗi có sẵn trong gnavigator: bản đồ có thể đứng yên trên một số máy, màu ban đêm không tự đổi khi màn hình sáng liên tục, và báo cả camera mà xe không đi qua |
| Nghe và chọn giọng | Làm ba giọng mẫu, vẽ hai phương án bố cục |
| Xe chỉ có CarPlay không dây thì thử DroidCar, tôi gửi hướng dẫn từng bước | Tra lại hộp hợp với đúng xe của bạn |

**Mốc duyệt 1.** Bạn chốt hướng A, B hay C, chọn giọng và bố cục. Nếu cứ 10 đoạn đường quen mà hơn 1 đoạn sai giới hạn thì
sửa dữ liệu trước rồi mới làm tiếp.

### Giai đoạn 1: bản ô tô chạy trên điện thoại (0₫)

Để điện thoại nằm ngang, app nói tiếng Việt và hiện ô nhỏ trên Google Maps. Giai đoạn này cũng thử luôn những chỗ dễ hỏng
trước khi tốn tiền: đặt app làm màn hình chính của điện thoại, khởi động lại 5 lần, cố tình làm app lỗi xem nó có tự đứng dậy
không.

Coi là đạt khi:

- Đi hai chuyến tới nơi bạn chưa từng đến, để app tự dẫn, có người ngồi cạnh: chỉ nghe mà rẽ đúng mọi chỗ.
- Từ ghế lái liếc một giây là đọc được mũi tên, khoảng cách và biển tốc độ, cả ban ngày lẫn ban đêm.
- Đi cùng Google Maps và chạy đúng tốc độ: trung bình không quá 2 câu mỗi 10 phút. App báo trái với biển hoặc camera thật
  không quá 1 lần mỗi giờ, tính trên ít nhất 5 giờ lái.
- Tắt mạng thì bản đồ, tìm đường, cảnh báo và giọng nói vẫn đủ.

Dừng ở đây bạn vẫn có một app dùng được trong xe. **Mốc duyệt 2:** bạn duyệt tiền mua hộp.

### Giai đoạn 2: lên màn hình xe (3,4–5 triệu, hoặc 0₫ nếu xe đã có màn hình Android)

1. Xe còn bảo hành thì hỏi hãng bằng văn bản: cắm hộp vào cổng USB có ảnh hưởng bảo hành không?
2. Đi thử hộp theo [phiếu mua hộp](mua-hop.md): hộp nào, giá bao nhiêu, thử gì trước khi trả tiền. Mang theo máy tính xách tay
   để cài app và đặt làm màn hình chính, khoảng nửa giờ; Claude Code trên máy đó làm giúp được.
3. Các lần sau app báo có bản mới thì bạn bấm cập nhật trên hộp. Hộp nào chặn cách này thì lại cài từ máy tính.
4. Tôi chỉnh theo cỡ màn hình thật.

Coi là đạt khi: nổ máy 10 lần, lần nào cũng chờ hộp tắt hẳn rồi mới nổ, app tự lên cả 10 lần mà không phải chạm; ngoài trời
có GPS trong 60 giây kể từ khi app hiện; rút hộp ra là xe về như cũ. Không đạt thì trả hộp.

### Giai đoạn 3: dùng hằng ngày

- Hai tuần đi hằng ngày không phải khởi động lại hay chỉnh tay là đạt.
- Mỗi tháng GitHub tự dựng lại dữ liệu đường. Khi Hà Nội công bố đợt camera mới, bạn nhắn Claude một câu để thêm vào.
- Thử lại trong mùa nóng tháng 5–8/2027, vì thử mùa đông không nói lên điều gì về nhiệt.

### Tuỳ chọn: tự lắp hộp Raspberry Pi 5

Chỉ làm khi giai đoạn 2 đã xong, xe có CarPlay cắm dây và bạn thích tự lắp phần cứng. Nền tảng là
[Pi2Carplay](https://github.com/Fotsbeats/Pi2Carplay), bản thử nghiệm sớm, phần Android nền chỉ cho dùng phi thương mại; mới
có báo cáo chạy trên xe của tác giả và [một chiếc Nissan Note Aura](https://github.com/Fotsbeats/Pi2Carplay/issues/1). Các
bước nằm trong [thiết kế kỹ thuật](thiet-ke-ky-thuat.md#hộp-raspberry-pi-5).

## Pháp lý, an toàn, riêng tư

Đây là kết quả tra cứu, không phải tư vấn pháp lý.

- **Dùng khi lái.** Nhìn bản đồ trên màn hình gắn trong xe
  [không bị coi là vi phạm](https://vovgiaothong.vn/newsaudio/xem-ban-do-qua-man-hinh-o-to-khi-lai-xe-co-bi-xu-phat-d57309.html),
  nhưng chạm vào màn hình khi đang chạy thì
  [có thể bị phạt](https://lsvn.vn/xu-ly-nghiem-hanh-vi-su-dung-dien-thoai-khong-dung-quy-dinh-khi-lai-xe-a181519.html). Vì
  vậy app dựa vào giọng nói.
- **Báo camera cố định và giới hạn tốc độ.** Tôi không tìm thấy điều cấm; một luật sư được
  [Báo Xây dựng](https://xe.baoxaydung.vn/dung-ung-dung-canh-bao-camera-phat-nguoi-co-pham-luat-192260515154315614.htm) dẫn
  lời cũng nói vậy. Báo chốt cảnh sát thì
  [đang bị phạt](https://laodong.vn/phap-luat/xu-phat-75-trieu-dong-nguoi-bao-vi-tri-chot-kiem-soat-cua-canh-sat-giao-thong-1811395.ldo),
  nên app không bao giờ có.
- **Điều khoản của Google Maps** [cấm dùng Google Maps cùng sản phẩm của bên khác để dẫn đường](https://www.google.com/help/terms_maps/),
  trừ tính năng của Google như Android Auto. Câu này viết rộng, nên ô nhỏ nằm trên Google Maps **có thể trái điều khoản**, dù
  app không lấy gì từ Google Maps. App gnavigator trên điện thoại đọc thông báo của Google Maps nên cũng vậy. Muốn tránh hẳn
  thì chọn để app tự dẫn.
- **Riêng tư.** Một [phân tích năm 2026](https://github.com/jpuckett11/The-Machine-in-the-Middle) thấy một hộp hiệu Atoto, cùng
  họ phần mềm với Carlinkit, lưu lại vị trí xe và xếp hàng chờ gửi về hãng; tác giả chưa quan sát được lúc gửi. Trên hộp chỉ
  nên dùng tài khoản Google riêng và SIM chỉ có data, không đăng nhập ngân hàng hay email.
- **Ắc quy và nhiệt.** Hộp lấy điện từ cổng USB, không cắt dây nào. Nếu cổng vẫn có điện sau khi khoá xe (câu 4 của phiếu) thì
  phải rút hộp khi đỗ qua đêm: hộp mà vẫn ăn đủ 5 W như thông số ghi thì khoảng hai ngày là ắc quy yếu. Đặt hộp chỗ khuất
  nắng, vì trong xe đỗ nắng ở Hà Nội [đo được gần 56 °C](https://vietnamnet.vn/do-o-to-duoi-nang-nong-ha-noi-do-trong-xe-hap-thu-nhiet-len-toi-84-do-2144621.html).
- **Đăng kiểm.** Từ 1/7/2026, ngay cả lắp thêm màn hình giải trí cũng
  [không tính là cải tạo xe](https://baoxaydung.vn/tu-1-7-thay-camera-man-hinh-can-xe-khong-con-phai-lam-thu-tuc-cai-tao-192260629115510157.htm),
  miễn là không ảnh hưởng kết cấu an toàn.

Kế hoạch này chỉ để bạn tự dùng. Muốn bán thì là chuyện khác hẳn, cần chứng nhận thiết bị và luật sư.

## Rủi ro và điều chưa biết

| Rủi ro | Cách giảm |
|---|---|
| Hộp không hợp với xe, hoặc hãng hộp chặn đổi màn hình chính | Thử trên chính xe đó trước khi trả tiền, có quyền trả lại bằng văn bản |
| Biển tốc độ sai, đường trên cao lẫn với đường bên dưới | Không chắc thì không nói; app liệt kê các câu đã báo để bạn đánh dấu câu sai sau khi đỗ |
| Báo cả camera xe không đi qua: 9–11% số lần báo trong các chuyến giả lập | Sửa ở giai đoạn 0 bằng cách gắn từng camera vào đúng con đường |
| Danh sách camera nhanh lỗi thời, Hà Nội đang lắp tiếp [hơn 6.200 chiếc](https://nhandan.vn/ha-noi-lap-dat-hon-6200-camera-ai-ho-tro-giai-quyet-cac-diem-nghen-giao-thong-post1004920.html) | Cập nhật theo đợt, luôn hiện ngày của dữ liệu; không cam kết đủ mọi camera |
| Từ 2027 Google siết việc cài app ngoài CH Play | [Cài từ máy tính không bị ảnh hưởng](https://developer.android.com/developer-verification/guides/faq); muốn bấm cập nhật ngay trên hộp thì đăng ký tài khoản miễn phí của Google |

Chưa kiểm chứng được: chưa có gì chạy trên xe, hộp hay điện thoại thật; giọng đọc mới do máy chấm, chưa ai nghe; giá hộp lấy từ
kết quả tìm kiếm, chưa gọi cửa hàng nào; độ sáng, độ nóng và lượng điện hộp ăn khi xe đỗ thì tôi chưa thấy ai đo.

## Tài liệu kèm theo

- [Phiếu mua hộp](mua-hop.md): mang theo khi đi mua.
- [Thiết kế kỹ thuật](thiet-ke-ky-thuat.md): cho người viết app.
- [Báo cáo bài thử 1](spikes/01-thu-tren-may-chu.md): đã thử gì, số đo ra sao.
