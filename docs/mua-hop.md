# Phiếu mua: cục chuyển, máy cũ và hộp Android

23/12/2026 · đi kèm [bản kế hoạch](plan.md) · chỉ dùng sau khi đã [tìm ra chỗ hỏng](plan.md#cắm-chưa-lên-tìm-chỗ-hỏng)

Giá lấy từ kết quả tìm kiếm, tôi không mở được trang cửa hàng nào, nên gọi hỏi lại trước khi đi mua.

| Kết quả cắm thử | Mua gì |
|---|---|
| Android Auto hiện rồi rớt, hoặc lúc nhận lúc không | Cáp dữ liệu USB-A sang USB-C, dưới 1 m: [khoảng 50.000–130.000₫](https://cellphones.com.vn/cap-usb-a-to-type-c-ugreen-us284-1m.html) |
| Máy Android đi mượn lên, máy của bạn thì không | Nhà có máy Android thừa thì không mua gì. Không có thì [máy cũ](#máy-cũ-để-hẳn-trong-xe), khoảng 1,3–1,6 triệu |
| Chỉ iPhone lên, điện thoại của bạn [qua được bài thử](#thử-điện-thoại-trước-khi-mua) | Nhà có iPhone thì không mua gì. Không có thì [Carlinkit 4.0](#carlinkit-40-mã-cpc200-cp2a), khoảng 0,8–1,4 triệu |
| Chỉ iPhone lên, điện thoại của bạn không qua bài thử | Nhà có iPhone thì không mua gì. Không có thì [hộp Android](#hộp-android), từ khoảng 2,3 triệu |
| Không máy nào lên | Giá đỡ điện thoại, [khoảng 100.000₫](https://cellphones.com.vn/gia-do-dien-thoai-cho-oto-joyroom-jr-zs142.html), trong lúc nhờ xưởng Peugeot kiểm tra. Đừng mua hộp |
| CarPlay cắm dây lên, mà bạn muốn YouTube hoặc app bất kỳ | [Hộp Android](#hộp-android) |

Đừng mua dồn từng món: tính cả thứ đã mua mà tổng sắp quá 1,5 triệu thì so với giá hộp trước.

## Carlinkit 4.0, mã CPC200-CP2A

Cục nhỏ cắm vào USB, biến CarPlay cắm dây của xe thành Android Auto không dây.

- **Giá:** [990.000₫](https://dntauto.vn/san-pham/new-2in1-carlinkit-4-0-adapter-android-auto-khong-day-carplay-khong-day-cho-man-hinh-nguyen-ban-model-cpc200-cp2a/)
  khoảng tháng 1/2026; nơi khác [từ 840.000₫](https://phukiennoithatoto.com/san-pham/carplay-va-android-auto-khong-day-carlinkit-4-0-cp2a-a919.html),
  không ghi ngày. Hỏi rõ thời hạn bảo hành.
- **Điều kiện:** xe có CarPlay cắm dây; điện thoại Android 11 trở lên và **chạy được Android Auto**. Điều sau phải
  [thử ở nhà trước](#thử-điện-thoại-trước-khi-mua), 0₫. Không đạt thì đừng mua.
- **Mua đúng mã CP2A.** Bản 5.0 và Mini Ultra mới hơn, nhưng
  [không đổi được từ CarPlay sang Android Auto](https://carlinkitcarplay.com/products/carlinkit-mini-ultra-wireless-carplay-android-auto-adapter).
- **Chỉ mua ở chỗ cho trả lại.** Một chủ xe 2008 đời 2016 ở Pháp dùng Carlinkit để có Android Auto, kể là
  [chạy được nhưng hơi trễ](https://www.forum-peugeot.com/Forum/threads/android-auto-sur-2008-de-2016-smeg-carlinkit.136069/) (tháng
  11/2023). Các chủ xe Peugeot khác kể trái ngược nhau: người dùng tốt vài tháng, người phải gửi trả, trong đó có một xe 2008.

**Hỏi hãng trước khi mua:** theo kinh nghiệm trên diễn đàn, xe từ cuối 2020 mà có CarPlay thì màn thường cũng có sẵn phần cứng cho Android
Auto, chỉ chưa bật. Gọi xưởng dịch vụ Peugeot hỏi họ có bật được không, giá bao nhiêu; tôi chưa thấy ai kể đã làm theo đường này. Thợ ngoài cũng
[nhận bật cho xe 2008](https://www.otosaigon.com/threads/kich-hoat-tinh-nang-an-xe-peugeot-2008-3008-va-5008.10032053/), nhưng tôi không thấy
giá, không thấy ai ở Hà Nội, và có xe bật rồi vẫn không chạy. Chỉ trả tiền khi điện thoại hiện lên màn, và hỏi hãng trước về bảo hành.

### Thử điện thoại trước khi mua

Điện thoại bản nội địa Trung Quốc có máy không chạy được Android Auto, cài thêm từ CH Play cũng không cứu được. Bài thử này cho điện thoại tự
chiếu Android Auto lên chính nó, không cần xe. Hơi nhiều bước, nên chỉ làm khi sắp bỏ tiền mua Carlinkit 4.0:

1. Rút hết cáp. Trong Settings, tìm "Android Auto", bấm 10 lần vào dòng Version, đồng ý, rồi bấm nút ba chấm → "Start head unit server".
2. Từ CH Play, cài [Open Headunit](https://github.com/andreknieriem/open-headunit) bản 4.2.1 trở lên. Đồng ý điều khoản, bấm "Để sau", rồi
   bấm "Chế độ độc lập". Lần đầu nó đòi quyền "Hiện trên các ứng dụng khác": bật quyền, quay lại bấm lần nữa.
3. Thử xong thì tắt head unit server ở đúng nút ba chấm đó và gỡ Open Headunit.

| Thấy gì | Nghĩa là gì |
|---|---|
| Màn Android Auto hiện và đứng yên khoảng 2 phút | Đạt: phần mềm điện thoại nhiều khả năng ổn |
| Dòng báo thiếu "vai trò chiếu lên ô tô" | Không đạt. Đừng mua Carlinkit 4.0 |
| Quay vòng, hoặc báo máy chủ ngừng phản hồi | Chưa kết luận được. Tắt server, bật lại, thử thêm hai lần |

## Máy cũ để hẳn trong xe

Chỉ tính đến khi điện thoại của bạn không chạy được Android Auto. Nhà còn máy Android thừa, từ Android 11 trở lên, thì dùng nó trước. Máy để
trong xe lấy mạng từ Wi-Fi do điện thoại chính phát.

| Xe nhận | Máy | Giá người bán đòi | Lưu ý |
|---|---|---|---|
| Máy Android | Samsung Galaxy A13 | [khoảng 1,3–1,6 triệu](https://www.chotot.com/mua-ban-dien-thoai-samsung-galaxy-a13-sdmd2ml2393) | Lên được Android 14. Đừng mua máy Android 10 trở xuống, vì [Android Auto đã ngừng hỗ trợ](https://www.ghacks.net/2026/11/09/google-raises-the-android-auto-minimum-to-android-11-ending-support-for-android-9-and-android-10/) |
| Chỉ iPhone | iPhone SE 2020 | Người bán lẻ [khoảng 1,6–2 triệu](https://www.chotot.com/mua-ban-dien-thoai-apple-iphone-se-ha-noi-sdmd1ml13), cửa hàng từ khoảng 2,5 triệu | [Vẫn được lên iOS mới](https://www.techrepublic.com/article/news-ios-27-compatible-iphones-2026/) |
| Chỉ iPhone | iPhone 8 | Người bán lẻ [khoảng 1,2–1,4 triệu](https://www.chotot.com/mua-ban-dien-thoai-apple-iphone-8-ha-noi-sdmd1ml210), cửa hàng từ khoảng 2,1 triệu | Dừng ở iOS 16, có thể không cài mới được Waze. Mở App Store trên chính máy đó xem trước |

Tôi chưa thấy ai kể đã cắm đúng các máy này vào Peugeot 2008. Chỉ trả tiền cho máy vừa lên được trên chính xe của bạn, hoặc mua ở nơi cho trả
lại.

Với xe chỉ nhận iPhone, mua iPhone cũ ở cửa hàng đã ngang giá hộp rẻ nhất. Mà chuyến nào cũng phải phát Wi-Fi, trời nóng phải mang máy theo,
và không có YouTube, nên hộp có bảo hành tiện hơn.

Mua iPhone cũ thì bắt người bán xoá máy trước mặt: máy phải hiện màn "Hello" và
[không đòi tài khoản của người khác](https://support.apple.com/en-us/104999). Màn bị đội lên là pin phồng, đừng lấy.

## Hộp Android

Mọi hộp dưới đây đều cần xe có CarPlay cắm dây: phải cắm iPhone thấy CarPlay hiện rồi mới mua. Tôi chưa thấy chủ Peugeot 2008 nào tự kể đã
dùng hộp, chỉ thấy người bán nói chạy được.

| Hộp | Giá | Nhận xét |
|---|---|---|
| Carlinkit Tbox S2P đã qua sử dụng | [2,2 triệu](https://voz.vn/t/carlinkit-tbox-s2p-6225-4g-64gb-likenew.1255771/), tin ở Đà Nẵng tháng 6/2026; một người [kể mua 1,7 triệu](https://voz.vn/t/xin-tu-van-android-box-ngon-nhat-2026-trong-tam-gia-10-cu.1231240/) | Rẻ nhất mà vẫn đủ dùng, nhưng hiếm tin bán |
| Tbox S2, [Tbox Plus](https://techcenter.vn/android-box-carlinkit-tbox-plus-qcm6125-ram-4gb.html) hoặc [S2P](https://cartech.vn/android-box-carlinkit-tbox-s2p-ban-ram-4gb/) mới, 4/64 GB | 2,3–3,1 triệu ở trang cũ hoặc không ghi ngày; [3,55–3,79 triệu](https://vn.biggo.com/s/carlinkit/) tháng 10/2026 | Đủ cho bản đồ và YouTube. Android 13, có GPS và khe SIM |
| [Tbox Ambient](https://techcenter.vn/android-box-carlinkit-tbox-ambient-qcm6225-ram-8gb.html) mới, 8/128 GB | 2,8–4 triệu ở trang không ghi ngày; [từ 4,35 triệu](https://vn.biggo.com/s/carlinkit/) tháng 10/2026 | Nhanh hơn. Có người than [lỗi GPS](https://voz.vn/t/hoi-anh-em-su-dung-carlinkit.978048/) |

**Tránh:** Tbox Lite, Lite S và hộp mới dưới 2,2 triệu, vì chạy Android 9–10, phần lớn không có GPS và khe SIM. Giá rẻ bất thường, như
Ambient 2,28 triệu hay Plus 8/128 giá 1,5 triệu, thường là giá của món khác hoặc giá cũ.

Hộp cũng cần mạng: phát Wi-Fi từ điện thoại là 0₫, sim riêng khoảng 30.000–50.000₫ mỗi tháng. Và hộp không tự có cảnh báo camera, bạn vẫn
phải cài AI Maps, Waze, VietDi hoặc Vietmap.

### Kiểm tra trước khi trả tiền

Làm trên chính xe của bạn, hoặc trong hạn đổi trả ghi trên hoá đơn.

1. Cắm vào cổng USB phía trước bên phải: có hình, chạm đúng chỗ, tiếng ra loa xe. Hộp tự khởi động lại giữa chừng là cổng yếu điện, hỏi
   cửa hàng cáp chữ Y (cáp có thêm một đầu lấy điện từ cổng sạc).
2. Đặt hộp đúng chỗ sẽ để trong xe, mở Google Maps lái thử 15 phút: vị trí không nhảy, không trễ.
3. Đỗ xe lại, mở YouTube, rồi gọi thử một cuộc: nghe bằng gì, bấm nút nào.
4. Tắt máy, khoá xe, chờ hộp tắt hẳn mới nổ lại, làm 3 lần: lần nào hộp cũng tự lên, và mất bao lâu.
5. Hỏi thời hạn bảo hành, số ngày đổi trả, và ghi đúng tên máy, bộ nhớ lên hoá đơn.
