# Android Mirror cho macOS

[English](README.md) · **Tiếng Việt**

Xem và điều khiển điện thoại Android ngay trên máy Mac: màn hình, bàn phím, chuột và âm thanh, qua cáp USB hoặc Wi-Fi nội bộ.

- Mirror **tối đa 4 điện thoại cùng lúc**, mỗi máy một cửa sổ
- Ghép đôi **qua Wi-Fi bằng mã**, hoặc **cắm cáp USB**
- **Không cài gì lên điện thoại**: không root, không tài khoản, không cloud
- Tuỳ chọn: **tắt màn hình điện thoại** khi mirror để tiết kiệm pin
- Giao diện English và Tiếng Việt

| | |
|---|---|
| Phiên bản | 0.1.0 |
| Máy Mac | macOS 14 Sonoma trở lên, chạy được trên **cả** Apple silicon lẫn Intel (app universal) |
| Điện thoại | Android 11 trở lên (đã thử trên Galaxy S25+ / Android 17 và Galaxy A50 / Android 11) |
| Phát triển bởi | Loc Pham Quang |

> Ảnh minh hoạ chụp giao diện tiếng Anh. Trong app, chọn **🌐 › Tiếng Việt** để đổi ngôn ngữ ngay lập tức.

---

## Mục lục

1. [Tải về](#1-tải-về)
2. [Cài đặt: chọn DMG hoặc PKG](#2-cài-đặt)
3. [Mở lần đầu: cho phép app trong macOS](#3-mở-lần-đầu-cho-phép-app-trong-macos)
4. [Cài công cụ Android (một cú bấm)](#4-cài-công-cụ-android-một-cú-bấm)
5. [Chuẩn bị điện thoại](#5-chuẩn-bị-điện-thoại)
6. [Kết nối điện thoại](#6-kết-nối-điện-thoại)
7. [Mirror và điều khiển](#7-mirror-và-điều-khiển)
8. [Cài đặt (Settings)](#8-cài-đặt-settings)
9. [Xử lý sự cố](#9-xử-lý-sự-cố)
10. [Gỡ cài đặt](#10-gỡ-cài-đặt)
11. [Quyền riêng tư và bảo mật](#11-quyền-riêng-tư-và-bảo-mật)

---

## 1. Tải về

| File | Dùng khi… |
|---|---|
| [`AndroidMirror-0.1.0.dmg`](AndroidMirror-0.1.0.dmg) | bạn quen kiểu cài “kéo vào Applications” |
| [`AndroidMirror-0.1.0.pkg`](AndroidMirror-0.1.0.pkg) | bạn thích trình cài đặt có hướng dẫn từng bước |

Hai file chứa cùng một app. Muốn kiểm tra file tải về không bị lỗi, so mã SHA-256 với [`SHA256SUMS.txt`](SHA256SUMS.txt):

```sh
shasum -a 256 AndroidMirror-0.1.0.dmg AndroidMirror-0.1.0.pkg
```

---

## 2. Cài đặt

### Cách A: DMG (kéo thả)

1. Bấm đúp **AndroidMirror-0.1.0.dmg**, một cửa sổ hiện ra.
2. Kéo **Android Mirror** thả vào thư mục **Applications**.
3. Tháo ổ đĩa “Android Mirror” (thanh bên Finder › ⏏).

![Cửa sổ DMG](images/01-dmg-window.png)

### Cách B: PKG (trình cài đặt)

1. Bấm đúp **AndroidMirror-0.1.0.pkg**.
2. **Introduction**: giới thiệu app. Bấm **Continue**.

   ![Giới thiệu](images/02-pkg-welcome.png)

3. **Read Me**: yêu cầu hệ thống và cách chuẩn bị điện thoại. Bấm **Continue**.

   ![Read Me](images/03-pkg-readme.png)

4. **License**: đọc giấy phép, bấm **Continue** rồi **Agree**.

   ![Giấy phép](images/04-pkg-license.png)
   ![Đồng ý](images/05-pkg-agree.png)

5. **Installation Type**: bấm **Install**. App được cài vào **/Applications**.

   ![Kiểu cài đặt](images/06-pkg-install-type.png)

6. macOS hỏi **Touch ID hoặc mật khẩu**. Đây là bước bình thường của macOS khi cài app cho mọi người dùng trên máy.

   ![Mật khẩu](images/07-pkg-password.png)

7. Trang Summary báo cài thành công thì bấm **Close**.

---

## 3. Mở lần đầu: cho phép app trong macOS

Bản này ký **ad-hoc**, chưa được Apple notarize, nên lần đầu mở macOS sẽ cảnh báo. Bạn chỉ phải làm **một lần**.

1. Mở **Applications › Android Mirror**. macOS báo *“Android Mirror” Not Opened*. Bấm **Done**.

   ![Không mở được](images/08-gatekeeper-blocked.png)

2. Mở **System Settings › Privacy & Security**, kéo xuống mục **Security**, bấm **Open Anyway** cạnh dòng *“Android Mirror” was blocked*.

   ![Open Anyway](images/09-open-anyway.png)

3. Bấm **Open Anyway** lần nữa, rồi xác nhận bằng **Touch ID hoặc mật khẩu**.

   ![Xác nhận](images/10-open-anyway-confirm.png)
   ![Mật khẩu](images/11-open-anyway-password.png)

4. Khi macOS hỏi cho phép Android Mirror **tìm thiết bị trong mạng nội bộ**, bấm **Allow**. Quyền này cần để kết nối điện thoại qua Wi-Fi.

---

## 4. Cài công cụ Android (một cú bấm)

Android Mirror giao tiếp với điện thoại qua **Android Platform Tools (adb)** của Google. Nếu máy Mac chưa có, app sẽ báo và cài giúp bạn. Không cần Terminal hay Homebrew.

1. Lần đầu mở, app hiện màn hình **One more step: Android tools** (*Thêm một bước: công cụ Android*). Màn hình này giải thích công cụ dùng để làm gì và cho biết không cài gì lên điện thoại. Bấm **Install for Me** (*Cài giúp tôi*).

   ![Màn hình cài công cụ](images/12-tools-setup.png)

2. Đọc hộp xác nhận, bấm **Download and Install** (*Tải và cài đặt*).

   ![Xác nhận](images/13-tools-confirm.png)

3. App tải khoảng 16 MB từ **dl.google.com**, kiểm tra file có **chữ ký của Google**, rồi cài vào thư mục riêng của app. Không cần mật khẩu quản trị.

   ![Đang tải](images/14-tools-progress.png)

4. Xong, cửa sổ tự chuyển sang danh sách điện thoại.

   ![Hoàn tất](images/15-tools-done.png)

> Nếu máy đã có adb (Android Studio hoặc Homebrew), app dùng luôn bản đó và bỏ qua bước này.
> Mục **Other ways** (*Cách khác*) có lệnh Homebrew, nút **Choose adb…** và **Check Again**.

---

## 5. Chuẩn bị điện thoại

Mỗi điện thoại chỉ làm một lần. Các bước dưới đây dùng tên menu của Samsung. Hãng khác có tên tương tự.

1. **Bật Tùy chọn nhà phát triển**: **Cài đặt › Thông tin điện thoại › Thông tin phần mềm**, chạm **Số hiệu bản tạo** (*Build number*) **7 lần**. Nhập mã PIN nếu được hỏi.

   <img src="images/20-phone-build-number.png" width="300" alt="Build number">

2. **Bật gỡ lỗi**: **Cài đặt › Tùy chọn nhà phát triển**, bật:
   - **Gỡ lỗi USB** (*USB debugging*) để kết nối bằng cáp
   - **Gỡ lỗi không dây** (*Wireless debugging*) để kết nối qua Wi-Fi (điện thoại và Mac phải cùng một mạng Wi-Fi)

   <img src="images/21-phone-developer-options.png" width="300" alt="Developer options">

> **Samsung:** nếu **Auto Blocker** (*Trình chặn tự động*) đang bật (Cài đặt › Bảo mật và quyền riêng tư), gỡ lỗi USB sẽ bị chặn. Android Mirror không bao giờ tự đổi cài đặt bảo mật của điện thoại. Bạn tự quyết định có tắt hay không.

---

## 6. Kết nối điện thoại

Bấm **+ (Add Phone)** trên thanh công cụ. Có hai cách.

### Cáp USB (dễ nhất)

1. Cắm điện thoại vào Mac.
2. Trên điện thoại, chạm **Cho phép** (*Allow*) ở hộp *Cho phép gỡ lỗi USB?* Có thể tích *Luôn cho phép từ máy tính này*.
3. Danh sách kiểm tra chuyển xanh (**Phone is ready**). Bấm **Done — show my phones**.

![Thêm điện thoại qua USB](images/16-add-phone-usb.png)

### Wi-Fi (không cần cáp)

1. Trên điện thoại: **Tùy chọn nhà phát triển › Gỡ lỗi không dây** (chạm vào chữ, không phải công tắc) **› Ghép nối thiết bị bằng mã ghép nối**.

   <img src="images/22-phone-wireless-debugging.png" width="300" alt="Wireless debugging">

2. Điện thoại hiện **mã 6 số** và **Địa chỉ IP & Cổng**.

   <img src="images/23-phone-pairing-code.png" width="300" alt="Mã ghép đôi">

3. Trong Android Mirror › **Add Phone › Wi-Fi**, mục **Pair a new phone**, gõ đúng **IP & Cổng** và **mã** như trên điện thoại rồi bấm **Pair**. Giữ hộp thoại trên điện thoại mở cho đến khi xong.

   ![Thêm điện thoại qua Wi-Fi](images/17-add-phone-wifi.png)

4. Ghép đôi xong, app tự tìm cổng kết nối và điện thoại hiện trong danh sách. Lần sau chỉ cần bấm **Reconnect**.

> Mẹo: nếu điện thoại đang cắm USB và đã bật Gỡ lỗi không dây, chọn **⋯ › Connect over Wi-Fi Too** trên thẻ điện thoại. Sau đó có thể rút cáp.

---

## 7. Mirror và điều khiển

Bấm **Mirror** trên thẻ điện thoại, màn hình điện thoại mở trong một cửa sổ riêng.

<img src="images/24-mirror-window.png" width="420" alt="Cửa sổ mirror">

| Thao tác | Cách làm |
|---|---|
| Chạm / vuốt | click / kéo bằng chuột hoặc trackpad |
| Cuộn | con lăn chuột hoặc vuốt hai ngón |
| Gõ chữ | bàn phím Mac |
| Quay lại | **⌘B**, chuột phải hoặc **Esc** |
| Màn hình chính | **⌘⇧H** hoặc click chuột giữa |
| Ứng dụng gần đây | **⌘⇧S** |
| Âm lượng | **⌘↑ / ⌘↓** |
| Dán từ Mac | **⌘V** (bật *Clipboard & Unicode typing* trong Settings › Input) |
| Thêm | menu **⋯**: Thông báo, Xoay, Nút nguồn, **Tắt / Bật màn hình điện thoại** |

- Mirror được **tối đa 4 điện thoại** cùng lúc. Bàn phím và chuột điều khiển cửa sổ đang ở phía trước.
- Khi bật **Tắt màn hình điện thoại**, màn hình thật của điện thoại vẫn đen (tiết kiệm pin) trong khi bạn vẫn dùng nó trên Mac. Nếu điện thoại ngủ, click vào cửa sổ để đánh thức. Bấm nút nguồn trên điện thoại thì màn hình điện thoại sáng lại.
- **Xoay** chỉ có tác dụng trong app xoay ngang được (YouTube, Chrome, Thư viện). Màn hình chính Samsung luôn dọc.

---

## 8. Cài đặt (Settings)

Mở **Android Mirror › Settings…** (**⌘,**).

| Tab | Chỉnh được gì |
|---|---|
| **Connection** | dùng adb nào, tự kết nối lại khi rớt Wi-Fi |
| **Video & Audio** | chất lượng (Data Saver / Balanced / High), phát âm thanh điện thoại trên Mac, tắt màn hình điện thoại, giữ máy thức khi cắm sạc |
| **Input** | Clipboard & Unicode typing (cần để gõ tiếng Việt có dấu), phím tắt |
| **Privacy** | cách thu hồi quyền của máy Mac trên điện thoại |
| **Diagnostics** | nhật ký để gửi khi báo lỗi |
| **About** | phiên bản và thông tin tác giả |

![Video & Audio](images/25-settings-video.png)
![Input](images/26-settings-input.png)
![Connection](images/27-settings-connection.png)
![About](images/28-settings-about.png)

Ngôn ngữ (English / Tiếng Việt) nằm ở menu **🌐** của cửa sổ chính và đổi ngay lập tức.

---

## 9. Xử lý sự cố

| Vấn đề | Cách xử lý |
|---|---|
| *“Android Mirror” Not Opened* | Xem [bước 3](#3-mở-lần-đầu-cho-phép-app-trong-macos): **Open Anyway** trong Privacy & Security |
| **“No route to host”** khi ghép đôi hoặc kết nối Wi-Fi | **System Settings › Privacy & Security › Local Network**, bật **Android Mirror**, rồi thoát và mở lại app |
| Ghép đôi báo *connection refused* | Hộp ghép đôi trên điện thoại đã đóng (khoá màn hình hoặc mã hết hạn). Mở lại **Ghép nối bằng mã** và gõ mã mới |
| Không thấy điện thoại khi cắm USB | Mở khoá điện thoại, kiểm tra đã bật **Gỡ lỗi USB**, chạm **Cho phép** trên điện thoại; với Samsung kiểm tra **Auto Blocker** |
| Không gõ được tiếng Việt có dấu | Bật **Settings › Input › Clipboard & Unicode typing** |
| Bấm Xoay không có tác dụng | App trên điện thoại chỉ hỗ trợ chiều dọc (ví dụ màn hình chính Samsung); mở app xoay được |
| Một số app hiện đen | App ngân hàng / có DRM chặn chụp màn hình; đây là cơ chế bảo vệ của Android |
| Lỗi khác | **Settings › Diagnostics › Copy Diagnostics** và gửi kèm khi báo lỗi |

---

## 10. Gỡ cài đặt

1. Thoát Android Mirror, kéo **/Applications/Android Mirror.app** vào Thùng rác.
2. Tuỳ chọn: xoá công cụ Android do app cài: `~/Library/Application Support/Android Mirror`.
3. Trên từng điện thoại: **Tùy chọn nhà phát triển › Thu hồi ủy quyền gỡ lỗi USB**, và **Gỡ lỗi không dây › Thiết bị đã ghép nối › Quên**. Hoặc tắt luôn **Tùy chọn nhà phát triển**.

---

## 11. Quyền riêng tư và bảo mật

- Mọi thứ chỉ nằm trên Mac và mạng nội bộ của bạn. **Không tài khoản, không cloud, không thu thập dữ liệu.**
- Màn hình, âm thanh, clipboard **không bao giờ bị ghi lại hay tải lên**. Clipboard mặc định tắt.
- Lần kết nối internet duy nhất là tải công cụ Android một lần, và chỉ khi bạn bấm **Install for Me**. File lấy từ Google và được kiểm tra chữ ký của Google.
- Chế độ gỡ lỗi cho máy Mac quyền truy cập rộng vào điện thoại. **Chỉ thêm điện thoại của chính bạn** và thu hồi quyền bất cứ lúc nào (xem [Gỡ cài đặt](#10-gỡ-cài-đặt)).
- Android Mirror có kèm **scrcpy-server 5.0.1** (© Genymobile / Romain Vimont, Apache License 2.0).

---

© 2026 Loc Pham Quang. All rights reserved.
