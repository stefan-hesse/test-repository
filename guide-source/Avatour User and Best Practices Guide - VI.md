# Avatour User and Best Practices Guide

## 1. Dành cho tất cả người dùng Avatour {#for-all-avatour-users}

Nếu bạn là người mới sử dụng Avatour, các tài liệu sau đây sẽ cung cấp những thông tin hữu ích để làm quen với nền tảng này và các tính năng của nó:

1. [Video "Cách thức hoạt động của Avatour"](https://avatour.com/how-it-works)  
Một bản tóm tắt ngắn gọn về các tính năng chính của Avatour và cách nền tảng này hỗ trợ hợp tác từ xa mang lại trải nghiệm đắm chìm.
2. [Câu hỏi thường gặp](https://avatour.com/faqs)  
Các câu trả lời cho những câu hỏi thường gặp.
3. [Thuật ngữ](https://avatour.com/glossary)  
Định nghĩa các thuật ngữ và khái niệm chính của Avatour thường được sử dụng.
4. Trang web  
Hãy đặc biệt xem qua [Các tính năng của Avatour](https://avatour.com/features) cùng với các phần dành riêng cho Các trường hợp sử dụng và Ngành nghề để tìm hiểu cách Avatour có thể hỗ trợ các nhu cầu cụ thể của bạn.

> **Video 360° và 2D:** Avatour được thiết kế dành cho video 360°, nhưng video 2D cũng được hỗ trợ đầy đủ – cả trực tiếp lẫn đã ghi sẵn. Bạn có thể tổ chức các cuộc họp bằng máy ảnh tiêu chuẩn như điện thoại thông minh, tải lên video 2D từ bất kỳ máy ảnh nào và sử dụng các tính năng cộng tác và AI với chúng. Chỉ có một số tính năng dành riêng cho video 360°, chẳng hạn như chỉ báo Góc nhìn (POV), là không áp dụng cho video 2D.

## 2. Các loại người dùng Avatour  {#avatour-user-types}

### 2.1 Người tham gia cuộc họp (Không cần tài khoản)
Người dùng có thể tham gia cuộc họp mà không cần đăng ký tài khoản Avatour. Trường hợp ngoại lệ: Nếu người tổ chức đã chọn tùy chọn "Yêu cầu xác thực" trong cài đặt cuộc họp (xem thêm mục 4.2.1 Cài đặt cho Không gian làm việc và Cuộc họp) — ví dụ: để chỉ cho phép nhân viên nội bộ tham gia thông qua Đăng nhập một lần (SSO) — thì lời mời trên lịch sẽ thông báo rằng người tham gia phải đăng nhập để xác thực.

Người dùng truy cập cuộc họp như sau:

- Nhận liên kết cuộc họp từ người chủ trì.
- Nhập mật khẩu cuộc họp nếu người chủ trì đã bật tính năng này.
- Người tham gia có thể tham gia mà không cần tài khoản Avatour trừ khi cuộc họp bị hạn chế và yêu cầu đăng nhập để xác thực.

#### 2.1.1 Người tham gia 

- Có thể tham gia và tương tác đầy đủ (webcam, micrô, trò chuyện và chức năng Trình bày).
- Tối đa 20 người tham gia tương tác cho mỗi cuộc họp.

#### 2.1.2 Người xem

- Có thể xem cuộc họp và chỉ tham gia qua trò chuyện.
- Không thể chia sẻ video, sử dụng micrô, trình chiếu, phát/tạm dừng Tài nguyên hoặc chụp Ảnh chụp nhanh.
- Tối đa 10 Người xem cho mỗi cuộc họp.
- Cùng với Người tham gia, một cuộc họp có thể chứa tối đa 30 người tham dự.
- Người xem cần có liên kết tham gia cuộc họp dành cho người xem (xem thêm 4.2.1 Cài đặt cho Không gian làm việc và Cuộc họp)

### 2.2 Người dùng đã đăng ký

Người dùng đã đăng ký có tài khoản Avatour. Tài khoản được tạo theo một trong các cách sau:

- **Được quản trị viên mời:** Trong quá trình thiết lập ban đầu, Avatour thiết lập một **tenant chuyên dụng** cho tổ chức và tạo một hoặc nhiều **tài khoản quản trị viên**. Sau đó, quản trị viên có thể **mời người dùng** trong tổ chức và phân công họ vào các **nhóm**, qua đó xác định vai trò của họ trên nền tảng (Khách, Người chủ trì hoặc Quản trị viên). Người dùng được mời sẽ nhận được **liên kết đăng ký** để hoàn tất thiết lập tài khoản và đặt mật khẩu.  
- **Được người chủ trì mời:** Người chủ trì có thể thêm người dùng với tư cách là **người cộng tác biên tập** vào một Không gian làm việc. Việc này sẽ tiêu tốn một **giấy phép người chủ trì** và đảm bảo người dùng có quyền truy cập ở cấp độ người chủ trì.  
- **Tự động cấp quyền thông qua SSO (chỉ dành cho gói Enterprise/Business):** Tài khoản có thể được tạo tự động bởi IdP. Theo mặc định, các tài khoản được cấp quyền qua SSO sẽ được thêm vào **nhóm Khách**, trừ khi được ghi đè thông qua **bản đồ nhóm SAML**. Quản trị viên vẫn có thể mời người dùng và chỉ định tư cách thành viên nhóm trực tiếp ngay cả khi SSO được bật.

**Tóm tắt:**  

Người dùng đã đăng ký và tư cách thành viên nhóm của họ có thể được quản lý theo nhiều cách:

- **Quản lý bởi quản trị viên:** Một quản trị viên trong bảng điều khiển Avatour có thể tạo người dùng và gán họ vào các nhóm, từ đó xác định vai trò của họ trên nền tảng (Khách, Chủ nhà hoặc Quản trị viên).  
- **Cấp quyền SSO:** Đối với khách hàng gói Enterprise hoặc Business đã bật SSO, IdP có thể tự động cấp quyền cho các tài khoản và chỉ định tư cách thành viên nhóm, từ đó xác định vai trò của người dùng trên nền tảng.  
- **Người dùng được Chủ nhà mời:** Chủ nhà có thể mời người dùng khác làm cộng tác viên Biên tập viên cho các Không gian làm việc cụ thể. Việc gán vai trò cộng tác viên Biên tập viên sẽ tiêu tốn một giấy phép Chủ nhà.

**Thực hành tốt nhất được khuyến nghị (Khách hàng Enterprise):**  
Đối với các tổ chức dự kiến có số lượng lớn người dùng cần truy cập vào Avatour, nên **tích hợp Đăng nhập Một Lần (SSO)** và quản lý người dùng cùng tư cách thành viên nhóm từ **IdP**. Cách tiếp cận này giúp tối ưu hóa việc cấp quyền tài khoản, phân công nhóm và quản lý giấy phép, từ đó giảm bớt gánh nặng quản trị và đảm bảo kiểm soát truy cập nhất quán.

#### 2.2.1 Người dùng khách

- Được thêm vào **nhóm Khách**.  
- Có thể **xem Tài sản** trong các Không gian làm việc mà họ đã được thêm vào với tư cách là **người cộng tác ở vai trò Người xem**.  
- Không thể tạo không gian làm việc, tổ chức cuộc họp hoặc tải lên nội dung.  
- Các tài khoản Khách được cấp qua SSO **xác thực thông qua IdP**; không yêu cầu mật khẩu do Avatour quản lý.

---

#### 2.2.2 Người dùng có giấy phép (Truy cập Bảng điều khiển Web)

##### Người dùng Chủ trì (Nhóm: Chủ trì)

- Có thể tạo/quản lý Không gian làm việc, mời cộng tác viên vào không gian làm việc, **tổ chức cuộc họp trực tiếp**, tải lên **Hình ảnh chụp nhanh**.  
- Có quyền truy cập vào **Bảng điều khiển Người tổ chức** và **Avatour 360° Camera App** trên các camera 360° được hỗ trợ.  
- Có thể sử dụng **Avatour Camera Control App** cho iOS và Android để điều khiển Pano X V2 từ xa, hoặc để chụp và tải lên bằng Insta360 (xem mục 5.4).  

##### Người dùng quản trị (Nhóm: Admin)

- Bao gồm tất cả các tính năng của người dùng Host cùng với quyền quản trị tài khoản đầy đủ.

**Các đặc quyền quản trị bổ sung bao gồm:**

**Quản lý tài khoản**  

- Tạo người dùng mới và gán họ vào các nhóm.
- Đặt lại mật khẩu khi được quản lý bởi Avatour (không áp dụng khi SSO được bật). 
- Nâng cấp người dùng Khách lên thành Chủ trì.  
- Vô hiệu hóa người dùng (tài khoản Quản trị viên phải được chuyển đổi thành Chủ trì trước khi xóa).  
- Chuyển tài sản từ một người dùng Chủ trì sang người dùng Chủ trì khác trong quá trình xóa.

**Cài đặt**  

- Cấu hình **cài đặt bảo mật toàn tổ chức** cho tài sản, không gian làm việc và các cuộc họp được tổ chức trên nền tảng (ví dụ: liệu Host có bắt buộc phải có mặt để bắt đầu cuộc họp hay không, liệu khuôn mặt có nên bị làm mờ trên tất cả video được tải lên nền tảng hay không).  
- Bật hoặc tắt **các tính năng AI** hoặc **chức năng ghi hình**.  
- Áp dụng nhận diện thương hiệu của công ty một cách nhất quán trên toàn nền tảng nếu đã cấu hình **tên miền tùy chỉnh**.
  

**Tài sản & Phân tích** 
 
- Xem tất cả Tài sản được tải lên bởi bất kỳ người dùng nào trong tổ chức.  
- Xem xét việc sử dụng nền tảng trong toàn tổ chức.

---

#### 2.2.3 Quyền của người cộng tác trong không gian làm việc

Quyền trong không gian làm việc xác định những việc người dùng có thể thực hiện **trong một không gian làm việc cụ thể**. Các quyền này tách biệt với tư cách thành viên nhóm ở cấp nền tảng (Khách, Người chủ trì, Quản trị viên).

- **Người cộng tác với quyền Chỉnh sửa:** Người dùng có quyền này có thể:
    - Quản lý Tài sản (tải lên, xóa, làm mờ khuôn mặt, tạo bản tóm tắt)  
    - Quản lý cài đặt cuộc họp (bật/tắt tính năng ghi âm, cho phép hoặc loại bỏ người tham gia) 
 - Lên lịch và chủ trì các cuộc họp trực tiếp 
 - Tạo báo cáo dựa trên các mẫu có sẵn 
 - Thêm hoặc xóa người cộng tác khỏi Không gian làm việc  

- **Người cộng tác ở vai trò Người xem:** Người dùng có quyền này chỉ có quyền truy cập đọc đối với Tài sản trong Không gian làm việc. Họ **không thể chỉnh sửa Tài sản, quản lý cuộc họp hoặc quản lý người cộng tác**, nhưng họ **có thể tạo Ghi chú trên Tài sản**. 
  
## 3. Đối với người tham gia cuộc họp từ xa và khách đến thăm không gian làm việc {#for-remote-meeting-participants-and-workspace-visitors}

Avatour cho phép người dùng hợp tác theo hai cách chính:

- **Tham gia cuộc họp Avatour (Hợp tác đồng bộ):**  
  Bạn có thể nhận được **lời mời lịch** để tham gia cuộc họp Avatour. Trong cuộc họp, các thành viên có thể thực hiện **chuyến tham quan địa điểm từ xa trực tiếp** hoặc cùng nhau xem xét các tài sản một cách đồng bộ.

- **Truy cập Không gian làm việc (Hợp tác không đồng bộ):**  
  Bạn cũng có thể được mời với tư cách là **người cộng tác trong Không gian làm việc** để xem xét các tài sản **một cách không đồng bộ** (theo lịch trình của riêng bạn).

### 3.1 Cách tham gia cuộc họp Avatour và truy cập Không gian làm việc Avatour {#how-to-join-an-avatour-meeting-and-visit-an-avatour-workspace}
#### 3.1.1 Bất kỳ thiết bị "màn hình phẳng" nào có trình duyệt web {#any-flat-screen}
Bạn có thể tham gia cuộc họp Avatour từ **bất kỳ máy tính để bàn, máy tính xách tay, điện thoại thông minh hoặc máy tính bảng nào** bằng trình duyệt web.  

##### Tham gia cuộc họp Avatour

> **Lưu ý:** Để tham gia cuộc họp Avatour, bạn cần **cấp quyền sử dụng micrô**. Vui lòng chấp nhận mọi yêu cầu cấp quyền từ trình duyệt của bạn.

1. **Qua lời mời lịch (được khuyến nghị):** 
 - Thông thường, bạn sẽ nhận được một **lời mời lịch** kèm theo **liên kết tham gia trực tiếp** (ví dụ: `https://avatour.live/join?s=xxxxx`).  
    - Nhấp vào liên kết sẽ tự động điền **mã cuộc họp gồm 5 ký tự** và đưa bạn đến cuộc họp.
    - **Yêu cầu xác thực:** Một số cuộc họp chỉ dành cho người dùng đã đăng ký. Trong trường hợp này, lời mời sẽ thông báo rằng bạn cần **đăng nhập để truy cập cuộc họp**.  
    - **Cuộc họp được bảo vệ bằng mật khẩu:** Một số cuộc họp có thể yêu cầu mật khẩu. Trong trường hợp đó, lời mời sẽ bao gồm mật khẩu mà bạn phải nhập để tham gia.

2. **Qua mã cuộc họp:**  
    - Nếu người tổ chức chia sẻ riêng một **mã cuộc họp gồm 5 ký tự**, hãy truy cập [https://avatour.live/join](https://avatour.live/join), nhập **tên** và **mã cuộc họp** của bạn, rồi tham gia cuộc họp.  
    - Nếu cuộc họp được **bảo vệ bằng mật khẩu**, hãy nhập mật khẩu do người chủ trì cung cấp. 
 - Nếu cuộc họp yêu cầu **xác thực**, bạn sẽ cần **đăng nhập bằng tài khoản Avatour của mình** trước khi tham gia.

> **Mẹo 1:** Nếu camera hoặc micrô của bạn không hoạt động, có thể chúng đang được ứng dụng khác sử dụng (ví dụ: Microsoft Teams hoặc Zoom). Hãy đóng tất cả các ứng dụng có thể đang sử dụng camera hoặc micrô của bạn, sau đó thoát khỏi và tham gia lại cuộc họp Avatour.  

> **Mẹo 2:** Nếu bạn vẫn không thể tham gia cuộc họp, hãy thực hiện bài kiểm tra này: [https://avatour.live/test](https://avatour.live/test).  
> Bài kiểm tra này có thể xác định xem **tường lửa hoặc mạng công ty** của bạn có đang chặn truy cập hay không, đồng thời cung cấp thông tin để hướng dẫn các cuộc thảo luận với đội ngũ CNTT của bạn.  

> **Mẹo 3:** Bạn không cần ứng dụng để tham gia cuộc họp Avatour – hãy tham gia trực tiếp qua trình duyệt web. **Avatour Camera Control App** dành cho iOS và Android dành cho người vận hành camera: sử dụng ứng dụng này để điều khiển Pano X V2 từ xa, hoặc để quay và tải lên bằng Insta360 (xem mục 5.4).

##### Truy cập Không gian làm việc Avatour (mà không cần tham gia cuộc họp Avatour)

Bạn có thể truy cập Không gian làm việc theo các cách sau:

- **Không gian làm việc công khai:**  
  Nếu Không gian làm việc là công khai, bạn có thể truy cập liên kết trực tiếp — không cần đăng nhập.

- **Không gian làm việc hạn chế:**  
  Nếu Không gian làm việc bị hạn chế, bạn phải được thêm vào với tư cách là **người cộng tác** có quyền **Biên tập viên** hoặc **Người xem**.

    1. Khi bạn được thêm vào với tư cách cộng tác viên, bạn sẽ nhận được một **thông báo qua email** kèm theo liên kết đến Không gian làm việc.
    2. Nhấp vào liên kết trong email để mở Không gian làm việc. Nếu bạn chưa đăng nhập, hệ thống sẽ yêu cầu bạn **đăng nhập hoặc hoàn tất đăng ký**.
    3. Sau khi đăng nhập, Không gian làm việc sẽ tự động mở ra.

  Ngoài ra, bạn có thể đăng nhập tại [https://avatour.live/login](https://avatour.live/login) và truy cập Không gian làm việc từ **danh sách Không gian làm việc** của mình.

#### 3.1.2 Kính thực tế ảo {#vr-headset}
Bạn có thể tham gia cuộc họp và truy cập Workspace từ nhiều loại kính thực tế ảo tương thích của Meta và Pico. Để thực hiện điều này: 

1. Cài đặt ứng dụng Avatour của chúng tôi từ cửa hàng ứng dụng VR tương ứng: [Cách cài đặt ứng dụng Avatour VR](https://avatour.com/support/which-vr-headsets-can-i-use-with-avatour)
2. Mở ứng dụng của chúng tôi và nhập mã cuộc họp hoặc chọn một Workspace để tham gia cuộc họp. Để biết thêm thông tin về cách sử dụng ứng dụng VR của chúng tôi, hãy xem bài viết trong Cơ sở kiến thức [tại đây](https://avatour.com/support/what-features-are-available-to-vr-guests).

### 3.2 Công cụ hợp tác trong cuộc họp và không gian làm việc {#meeting-tools}

Avatour cho phép hợp tác trong hai bối cảnh chính:

1. **Cuộc họp (đồng bộ):** Hợp tác theo thời gian thực với những người tham gia khác, bao gồm tham quan địa điểm trực tiếp hoặc cùng nhau xem lại các tài sản đã ghi lại.  
2. **Không gian làm việc (không đồng bộ):** Xem lại và tương tác với các tài sản theo lịch trình của riêng bạn, 24/7.

Các **công cụ hợp tác phần lớn tương tự nhau** giữa các cuộc họp và không gian làm việc, với một số khác biệt do bối cảnh đồng bộ so với không đồng bộ.

#### 3.2.1 Bố cục giao diện

Giao diện Avatour được tổ chức xoay quanh ba khu vực chính:

- **Bảng điều khiển bên trái** – Tài nguyên không gian làm việc và các công cụ hỗ trợ  
- **Vùng trung tâm** – Khu vực xem chính dành cho video trực tiếp, tài nguyên và bảng điều khiển không gian làm việc  
- **Bảng bên phải** – Thông tin bối cảnh, chẳng hạn như người tham gia, cuộc họp hoặc trò chuyện  

Hầu hết các tương tác đều được khởi tạo từ **menu dưới cùng**.  
Khi nhấp vào một tùy chọn trong menu, một **bảng bên** sẽ mở ra ở phía trái hoặc phải màn hình, trong khi **khung trung tâm** vẫn là khu vực hiển thị chính.

---
#### 3.2.2 Ví dụ về giao diện cuộc họp

Dưới đây là một ví dụ về giao diện trong cuộc họp Avatour:

![Giao diện người dùng cuộc họp Avatour với Bảng tài nguyên, Khung vẽ trống và Bảng người tham gia](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-assets-blank-participants.png)  
*Cuộc họp Avatour với Bảng tài nguyên (bên trái), Khung vẽ (giữa) và Bảng người tham gia (bên phải)*

---

#### 3.2.3 Ví dụ về giao diện Không gian làm việc

Dưới đây là ví dụ về giao diện Không gian làm việc:

![Không gian làm việc Avatour với Bảng tài nguyên, Bảng vẽ trống và Bảng cuộc họp](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-assets-blank-meetings.png)  
*Không gian làm việc Avatour với Bảng tài nguyên (bên trái), Khung vẽ (giữa) và Bảng điều khiển Cuộc họp (bên phải)*

---

#### 3.2.4 Tổng quan về menu dưới cùng

Menu dưới cùng cung cấp quyền truy cập vào các điều khiển và bảng điều khiển chính của giao diện:

**Menu dưới cùng của cuộc họp**  

![Menu dưới cùng của cuộc họp Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-bottom-menu.png)  
*Menu dưới cùng của cuộc họp Avatour*

- **Tài nguyên** – Xem lại các tệp trong không gian làm việc, bao gồm video đã ghi, hình ảnh, ảnh chụp màn hình và tệp PDF. 
- **Trò chuyện** – Gửi tin nhắn cho tất cả người tham gia cuộc họp.  
- **Camera** – Bật hoặc tắt webcam của bạn.  
- **Micrô** – Tắt tiếng hoặc bật tiếng cho chính bạn.  
- **Trình chiếu** – Trình chiếu tài liệu, màn hình máy tính hoặc hình ảnh từ webcam (xem phần Trình chiếu bên dưới).  
- **Công cụ của người chủ trì** (chỉ dành cho người chủ trì): 
 - **Khóa chế độ xem** – Khóa chế độ xem cho tất cả người tham gia.  
    - **Tắt tiếng tất cả** – Tắt tiếng tất cả người tham gia.  
- **Chuyển sang toàn màn hình** – Chuyển tab cuộc họp sang chế độ toàn màn hình.  
- **Thoát khỏi cuộc họp** – Rời khỏi cuộc họp.  
- **Bắt đầu ghi hình** – Sử dụng nút này để bắt đầu và dừng ghi hình thủ công trong cuộc họp. Ngoài ra, cuộc họp có thể được ghi lại tự động nếu tính năng **tự động bắt đầu ghi** được bật trong cài đặt không gian làm việc. Trong cả hai trường hợp, các bản ghi sẽ được lưu vào tài nguyên của không gian làm việc.
- **Bản đồ** – Mở hoặc đóng bảng điều khiển bản đồ để xem chuyển động của camera đối với các tài nguyên có theo dõi GPS. Nhấp vào một vị trí sẽ chuyển đến điểm chính xác đó trong video. Bản đồ được cập nhật trực tiếp khi video phát. Các ghi chú cũng được hiển thị trên bản đồ.
- **Người tham gia** – Mở hoặc đóng bảng điều khiển người tham gia.  
- **Thông tin cuộc họp** – Xem mã cuộc họp, liên kết cuộc họp và truy cập các hướng dẫn liên quan.  

![Thông tin cuộc họp Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-info-side-pane.png)  
*Bảng điều khiển bên Thông tin cuộc họp Avatour*

- **Cài đặt** – Điều chỉnh cài đặt ngôn ngữ, âm thanh và video. Đối với các cuộc họp video 360° trực tiếp, hãy sử dụng **Hiển thị tốc độ bit** để theo dõi thống kê kết nối.

> Mẹo: Gửi liên kết cuộc họp hoặc thêm vào mục lịch để mời người tham gia.

---

##### Menu Trình chiếu

Tùy chọn **Trình chiếu** trong menu dưới cùng của cuộc họp cho phép bạn chia sẻ nội dung với tất cả người tham gia.

- **Camera** – Chia sẻ camera của thiết bị (máy tính xách tay, điện thoại thông minh, v.v.). Tính năng này cũng có thể được sử dụng trong cuộc họp video 360° trực tiếp để hiển thị một khung hình phụ nhằm phóng to hoặc làm nổi bật các chi tiết cụ thể. Khi chia sẻ camera điện thoại thông minh (camera trước hoặc sau), người tham gia từ xa có thể sử dụng tính năng zoom của điện thoại và bật/tắt đèn pin.
- **Màn hình máy tính** – Chia sẻ màn hình máy tính của bạn với tất cả người tham gia.  
- **Tài nguyên** – Trình chiếu một tài nguyên từ không gian làm việc. Khi chọn một tài nguyên, **Thanh công cụ Tài nguyên** sẽ mở ra, cung cấp các điều khiển phát lại và công cụ cộng tác dành riêng cho tài nguyên đang được trình chiếu.

##### Thanh công cụ Tài nguyên và Live 360° trong cuộc họp

Khi trình chiếu một tài nguyên trong cuộc họp, **Thanh công cụ Tài nguyên** sẽ xuất hiện phía trên khung hình. Dưới đây là các công cụ và mục menu có sẵn khi <u>trình chiếu một tài nguyên trong cuộc họp</u> – được giải thích từ trái sang phải.

![Menu Avatour khi trình chiếu tài sản trong cuộc họp](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting.png) *Menu Avatour khi trình chiếu tài sản trong cuộc họp*

Khi video 360° trực tiếp đang được phát trong cuộc họp, menu này sẽ hiển thị ở phía dưới khung hình.

<img src="https://res.cloudinary.com/Avatour/image/upload/c_fill,g_auto,w_600,h_120/Avatour-screenshot-live360video-menu-meeting_cguwzb.png" alt="Menu Avatour với video 360° trực tiếp trong cuộc họp" style="width:50%; display:block; border:1px solid #DDE5EA; border-radius:6px; margin:20px 0 4px;"> *Menu Avatour với video 360° trực tiếp trong cuộc họp*

Dưới đây là mô tả về tất cả các thành phần hiển thị trong các menu ở trên.

- **Dòng thời gian video / Thanh tiến trình** – Hiển thị tiến trình video kèm theo các ghi chú và chủ đề chính được trích xuất từ âm thanh. Nhấp vào một ghi chú hoặc chủ đề để chuyển đến thời điểm đó và mở ghi chú. Bao gồm các nút điều khiển **Phát / Tạm dừng**.   
- **Ảnh chụp nhanh** – Chụp ảnh 360° hoặc 2D từ tài nguyên hoặc luồng trực tiếp. Trong cuộc họp video 360° trực tiếp, có tùy chọn chụp ảnh nhanh 360° “SuperFreeze”. Đây là ảnh chụp có độ phân giải cao hơn (6k), trong đó luồng phát trực tiếp sẽ được tạm dừng để sử dụng camera trong vài giây nhằm chụp ảnh đó. Người điều khiển camera cũng cần cho phép chụp ảnh SuperFreeze.  
- **Spotlight** – Làm nổi bật một khu vực cụ thể cho tất cả người tham gia trong các phiên trực tiếp.  
- **Hiển thị/Ẩn Góc Nhìn (POV)** – Hiển thị hướng nhìn của từng người tham gia trong video 360°.  
- **Ghi chú** – Tạo ghi chú gắn với các thời điểm và vị trí cụ thể trong tài nguyên hoặc trong quá trình phát trực tiếp video. (Lưu ý: Khi đang phát trực tiếp, một tài sản = ảnh chụp nhanh sẽ tự động được tạo ra để ghi lại ghi chú) 

>**Ghi chú** về bản chất là các cuộc trò chuyện cho phép hợp tác trực tiếp trong tài sản, cung cấp bối cảnh trực quan đầy đủ. Mỗi ghi chú có tác giả và có thể được phân loại (Quan sát, Vấn đề, Hành động, Khuyến nghị), theo dõi theo trạng thái (Chưa giải quyết → Đang xử lý → Đã giải quyết), được phân công cho người chịu trách nhiệm và chia sẻ qua liên kết trực tiếp. Nếu tài sản có dữ liệu định vị GPS, ghi chú cũng sẽ hiển thị tọa độ GPS. Ghi chú cũng có thể được di chuyển đến vị trí khác (kéo biểu tượng ghi chú để thay đổi vị trí) và di chuyển trên dòng thời gian (di chuyển tiến hoặc lùi trên dòng thời gian). Bạn cũng có thể đính kèm tệp vào phần trả lời trong ghi chú. Ghi chú có thể được tạo (1) bằng cách nhấp vào biểu tượng ghi chú trong menu ở cuối màn hình (con trỏ sẽ thay đổi và bạn có thể tạo ghi chú trong tài sản hoặc luồng trực tiếp) và (2) với sự hỗ trợ của AI dựa trên thông tin được nói trong tài sản.

  ![Ghi chú Avatour và Bộ lọc Ghi chú](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-notes-and-filters.png) *Ghi chú Avatour và Bộ lọc Ghi chú*

>**Ghi chú do AI tạo: Lệnh bằng giọng nói** – Những ghi chú này được tạo tự động khi có các lệnh bằng giọng nói rõ ràng như “chèn ghi chú”, “ghi lại ghi chú” hoặc “tạo ghi chú” trong quá trình ghi tài nguyên. Các ghi chú này sau đó sẽ xuất hiện trên dòng thời gian và cần được người dùng **định vị và hoàn thiện**. AI cũng sẽ hỗ trợ việc định vị ghi chú bằng cách cố gắng tìm kiếm các đối tượng được đề cập.

  ![Ghi chú Avatour - Tạo bởi lệnh thoại](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-notes-voice-command-generated.png) *Ghi chú Avatour - Tạo bởi lệnh thoại*

>**Ghi chú do AI tạo: Bằng chứng lời nói ngầm** – Những ghi chú này được tạo tự động khi bản ghi phát hiện các đề cập trong bản âm thanh của video, nghe giống như các vấn đề cần được ghi lại để theo dõi. Ghi chú do AI tạo trước tiên cần được chủ sở hữu ghi chú phê duyệt (xem Bảng điều khiển Không gian làm việc bên dưới). Sau khi được phê duyệt, các ghi chú này tương tự như Ghi chú Lệnh Giọng nói vì chúng xuất hiện trên dòng thời gian và cần được người dùng **định vị và hoàn thiện**. AI cũng sẽ hỗ trợ định vị ghi chú bằng cách cố gắng xác định đối tượngđược đề cập.

- **Bảng ghi chú và tóm tắt** – Mở một bảng bên hiển thị tất cả các ghi chú, chủ đề chính và bản tóm tắt cho tài sản. Nhấp vào một mục sẽ đưa bạn đến thời điểm đó trong video.  

  ![Tóm tắt điều hành tài sản Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-exec-summary.png) *Tóm tắt điều hành Avatour khi trình bày một tài sản trong cuộc họp*

  ![Các chủ đề của Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-topics.png) *Các chủ đề của Avatour khi trình bày một tài sản trong cuộc họp*

  Từ **bảng điều khiển bên**, bạn có thể **in báo cáo tài sản** hoặc **tải xuống dưới dạng tệp TXT hoặc CSV**. Báo cáo có thể bao gồm một số yếu tố mà bạn có thể **chọn trước khi xuất**. 

  ![Menu in báo cáo tài sản Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-print-menus.png)  
    *Menu in / tải xuống báo cáo tài sản Avatour* 

 ![Chọn thành phần báo cáo tài sản Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-element-selection.png)  
    *Menu Chọn Thành phần Báo cáo Tài sản Avatour*

- **Liên kết Chia sẻ** – Chia sẻ liên kết đến một ghi chú hoặc cảnh cụ thể trong tài sản.  
- **Phụ đề (CC)** – Hiển thị bản chép lời trên màn hình trong khi phát video.

##### Thanh công cụ tài sản (Không gian làm việc)

Khi xem xét một tài sản trong không gian làm việc, thanh công cụ có giao diện tương tự nhưng được tối ưu hóa cho việc sử dụng cá nhân:

![Menu Avatour khi trình bày tài nguyên bên ngoài cuộc họp, ví dụ: khi truy cập không gian làm việc](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-workspace.png) *Menu Avatour khi trình bày một tài sản trong không gian làm việc*

- **Dòng thời gian video / Thanh tiến trình** – Hiển thị tiến trình video kèm theo ghi chú và các chủ đề chính được trích xuất từ bản âm thanh. Nhấp vào bất kỳ vị trí nào trên dòng thời gian để di chuyển nhanh qua video. Nhấp vào ghi chú hoặc chủ đề để chuyển đến thời điểm đó và mở ghi chú. Bao gồm các nút điều khiển **Phát / Tạm dừng**.  
- **Ảnh chụp nhanh, Ghi chú, Bảng tóm tắt ghi chú, Liên kết chia sẻ, Phụ đề**  
- Không khả dụng: **Spotlight, POV** (các tính năng này yêu cầu có người tham gia trực tiếp)  
- Các nút điều khiển bổ sung:
    - **Bước 10 giây** – Bỏ qua về phía trước/phía sau 
 - **Tốc độ phát lại** – Điều chỉnh tốc độ (0,5×–2×) 
 - **Cắt video** – Cắt phần đầu hoặc phần cuối của tài liệu


## 4. Dành cho người dùng chủ và quản trị viên - Bảng điều khiển web Avatour {#for-host-and-admin-users-avatour-web-console}

Khi bạn đăng nhập vào Tài khoản người dùng Avatour, bạn sẽ truy cập vào **Bảng điều khiển web**.  

### 4.1 Bảng điều khiển web - Tổng quan về Menu chính {#web-console-overview-main-menu}

Ở phía bên trái, bạn sẽ thấy các mục menu sau:

![Bảng điều khiển web Avatour - Menu chính](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu.png) *Bảng điều khiển web Avatour - Menu chính*

- **Không gian làm việc** – Sắp xếp nội dung của bạn một cách hiệu quả. Mỗi không gian làm việc chứa các mục **Tài sản**, **Người cộng tác**, **Cuộc họp** và **Cài đặt**.  
- **Tài nguyên** – Truy cập và quản lý tất cả tài nguyên của bạn (video, hình ảnh, tệp PDF). Quản trị viên có thể xem tất cả tài nguyên của tài khoản, và các tài nguyên được chia sẻ sẽ hiển thị cho tất cả người dùng.  
- **Hồ sơ** – Quản lý ngôn ngữ, mật khẩu và xác thực hai yếu tố (2FA).  
- **Phân tích** – Theo dõi hoạt động phiên làm việc, mức độ sử dụng không gian làm việc và các chỉ số ROI.  
- **Cài đặt** *(Chỉ dành cho quản trị viên)* – Cấu hình các thiết lập mặc định cho không gian làm việc, cuộc họp và tài nguyên trên toàn tổ chức. Quản trị viên cũng có thể tùy chỉnh thương hiệu (logo, màu sắc, hình nền).  
- **Tài khoản** *(Chỉ dành cho quản trị viên)* – Quản lý người dùng đã đăng ký và camera 360°.  
- **Đăng nhập thiết bị** – Nhập mã hiển thị trên camera 360° của bạn để ghép nối thiết bị với tài khoản. Xem thêm phần 5.3 Tài khoản bên dưới.
- **Hướng dẫn** – Truy cập các hướng dẫn có hướng dẫn chi tiết và Hướng dẫn Sử dụng và Thực hành Tốt nhất này 
- **Đăng xuất** – Đăng xuất khỏi bảng điều khiển.

> Các phần như Hồ sơ, Đăng nhập thiết bị, Hướng dẫn và Đăng xuất đều dễ hiểu và không có các mục con chi tiết.

---

### 4.2 Bảng điều khiển web - Chi tiết theo mục menu (kèm hình ảnh) {#web-console-details-by-menu-item}

#### 4.2.1 Không gian làm việc

Không gian làm việc là các đơn vị tổ chức linh hoạt cho phép bạn quản lý tài sản, cộng tác viên và các cuộc họp tại một nơi. Bạn có thể tạo một không gian làm việc mới bằng nút **Không gian làm việc mới** ở góc trên bên phải.

![Bảng điều khiển web Avatour - Mục menu chính Không gian làm việc](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspaces.png) *Bảng điều khiển web Avatour - Mục menu chính Không gian làm việc*

Nhấp vào biểu tượng chuông để xem tóm tắt hoạt động của không gian làm việc trong 7 ngày qua.

![Bảng điều khiển web Avatour - Hoạt động gần đây trong không gian làm việc](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspace-recent-activities.png) *Hoạt động gần đây trong không gian làm việc*

Bên trong không gian làm việc:

![Không gian làm việc Avatour với Bảng tài sản, Bảng điều khiển và Bảng cuộc họp](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-dashboard.png) *Không gian làm việc với Tài sản (bên trái), Bảng điều khiển không gian làm việc (giữa), Cuộc họp (bên phải)*

Ở giữa, bạn sẽ thấy bảng điều khiển không gian làm việc cung cấp tổng quan về tất cả các ghi chú trong các tài sản được phân bổ cho không gian làm việc đó, kèm theo một số menu thả xuống để lựa chọn theo các thuộc tính khác nhau của ghi chú. Tại đây, bạn cũng có thể chấp nhận hoặc xóa các ghi chú do AI đề xuất. Bạn cũng có thể xuất tất cả các ghi chú từ chế độ xem này.

Trong các menu phía dưới, bạn sẽ tìm thấy:

- **Tài nguyên** – Quản lý các tệp được phân bổ cho không gian làm việc này và thêm các tệp mới.  
- **Người cộng tác** – 
  Kiểm soát quyền truy cập vào không gian làm việc bằng cách 
 - **Người xem** – Có thể xem tài nguyên. Lời mời sẽ tạo một người dùng Khách nếu cần. 
 - **Người chỉnh sửa** – Quyền kiểm soát toàn bộ không gian làm việc, có quyền tương tự như Chủ nhà. Lời mời sẽ nâng cấp người dùng lên Chủ nhà nếu cần.  
> Nhiều người dùng có thể truy cập không gian làm việc cùng lúc mà không cần tổ chức cuộc họp. Các không gian làm việc công khai và cài đặt quyền truy cập cuộc họp cung cấp các phương thức truy cập thay thế.  
- **Báo cáo** – Tạo báo cáo bằng cách sử dụng Mẫu Kiểm tra trên các tài nguyên được chọn trong không gian làm việc. Các phản hồi được tạo bởi AI dựa trên các bản ghi âm trong video đã chọn và có thể chỉnh sửa.  

![Báo cáo không gian làm việc và lựa chọn tài sản của Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-selection-and-workspace-report.png) *Báo cáo không gian làm việc và lựa chọn tài sản*

- **Bản đồ** – Hiển thị vị trí các tài sản được kích hoạt GPS trên bản đồ như đã mô tả ở trên cho các cuộc họp. 
- **Cuộc họp** – Tổ chức các cuộc họp trong không gian làm việc với các tùy chọn sau: 
 - **Bắt đầu cuộc họp** – Bắt đầu một cuộc họp đột xuất. Nút này sẽ hiển thị **Tham gia cuộc họp** khi cuộc họp đang diễn ra.
    - **Sao chép liên kết cuộc họp** – Sao chép liên kết cuộc họp vào khay nhớ tạm nội bộ và thêm vào bất cứ nơi nào cần thiết (ví dụ: trong lời mời trên hệ thống lịch mà bạn chọn hoặc trong email).
    - **Mời qua Lịch bên ngoài** – Sử dụng các hệ thống lịch như Microsoft Teams, Microsoft 365, Outlook, Google hoặc Apple để gửi lời mời.
    - **Thêm** – Tạo lời mời bằng Avatour. Tuy nhiên, các thay đổi đối với mục lịch có thể không được cập nhật chính xác. Tốt hơn là nên mời bằng các tùy chọn trên là **Sao chép liên kết cuộc họp** và **Mời qua lịch bên ngoài**.
- **Cài đặt** – Định cấu hình các thiết lập mặc định cho không gian làm việc và cuộc họp:

![Cài đặt Avatour - Chế độ xem không gian làm việc](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-settings.png) *Cài đặt không gian làm việc*

**Cài đặt không gian làm việc**

- **Mẫu báo cáo** – Chọn Mẫu kiểm tra cho báo cáo do AI tạo. Bạn có thể tải lên các mẫu này trong Tài khoản (xem bên dưới).  
- **Bật thông báo** – Email tóm tắt hàng ngày về các thay đổi trạng thái ghi chú.  

![Thông báo qua email - Ví dụ](https://res.cloudinary.com/avatour/image/upload/c_crop,h_600,w_600,x_170,y_60/avatour-screenshot-email-notification.png) *Ví dụ về Thông báo qua Email*

- **Không gian làm việc công khai** – Bất kỳ ai có liên kết đều có thể xem tài nguyên trực tiếp.

**Cài đặt cuộc họp**
  
* **Yêu cầu xác thực** – Người tham gia phải đăng nhập.  
* **Cho phép truy cập khách** – Cho phép người dùng chưa đăng ký xem tài nguyên. 
* **Tự động bắt đầu ghi âm / Bắt đầu thủ công** – Chọn chế độ ghi âm tự động hoặc bắt đầu thủ công cho cuộc họp. 
* **Yêu cầu người chủ trì** – Người chủ trì phải chấp nhận người tham gia; cuộc họp kết thúc khi người chủ trì rời khỏi.
* **Cho phép truy cập với tư cách người theo dõi** – Tham gia mà không cần mic hoặc camera; giao tiếp qua chat. Khi được bật, liên kết tham gia cuộc họp dành cho người theo dõi sẽ được hiển thị.
* **Cuộc họp được bảo vệ bằng mật khẩu** – Yêu cầu mật khẩu để tham gia.
* **Hiển thị câu hỏi về tiết kiệm chi phí đi lại** – Hỏi người tham gia xem cuộc họp có giúp giảm chi phí đi lại hay không.

> Các cài đặt có thể được kết hợp (ví dụ: không yêu cầu người chủ trì nhưng được bảo vệ bằng mật khẩu).

---

#### 4.2.2 Tài nguyên

Quản lý tất cả video 360°/2D (MP4, MOV và Insta360 INSV), hình ảnh (PNG, JPEG/JPG, HEIC, GIF, BMP, TIFF và Insta360 INSP) và tệp PDF. Tải lên/tải xuống tài nguyên, phân bổ vào không gian làm việc, chia sẻ với người dùng khác, đổi tên, in/tải xuống báo cáo, kích hoạt tính năng làm mờ khuôn mặt và tóm tắt bằng AI. Các tệp Insta360 được ghép tự động trên đám mây và cũng có thể được tải lên trực tiếp từ Avatour Camera Control App (xem mục 5.4.4).

![Bảng điều khiển web Avatour - Mục Tài nguyên trong Menu chính](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets.png) *Mục Tài nguyên trong Menu chính*

Bạn cũng có thể tạo mã HTML để cho phép nhúng công khai một tài nguyên, ví dụ như trên trang web của bạn. Chỉ cần nhấp vào ô chọn "Enable public embed" (Cho phép nhúng công khai) rồi nhấp vào "Save" (Lưu) để lấy mã.

![Bảng điều khiển web Avatour - Mục menu chính: Tài sản](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets-embed-code.png) *Mục menu chính: Tài sản*

#### 4.2.3 Cài đặt

Người dùng quản trị có quyền truy cập vào menu này để quản lý **các cài đặt tập trung cho toàn bộ nền tảng Avatour đối với TẤT CẢ các không gian làm việc. Các thay đổi trong các cài đặt này sẽ được áp dụng kể từ thời điểm thay đổi (ví dụ: đối với các không gian làm việc mới được tạo và không áp dụng cho các không gian làm việc hiện có)**. Mỗi cài đặt có thể được chọn hoặc bỏ chọn để trở thành cài đặt mặc định trên toàn bộ nền tảng. Mỗi cài đặt cũng có thể được khóa, nghĩa là cài đặt mặc định không thể bị thay đổi bởi các người dùng khác trên nền tảng. Chúng tôi cũng cung cấp tên miền tùy chỉnh và thương hiệu tùy chỉnh.

![Bảng điều khiển web Avatour - Mục menu chính "Cài đặt"](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-1-of-2?_v_2026-10-31.png)

![Bảng điều khiển web Avatour - Cài đặt mục menu chính](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-2-of-2.png) *Phần Cài đặt*

#### 4.2.4 Tài khoản

Tại đây, bạn có thể xem chi tiết tài khoản của mình và quản lý các tài khoản người dùng đã đăng ký (Chủ tài khoản, Quản trị viên, Khách), bao gồm quyền truy cập vào không gian làm việc cũng như tải lên các mẫu kiểm tra để tạo báo cáo không gian làm việc (xem ở trên).

![Bảng điều khiển web Avatour - Mục menu chính Tài khoản](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-1-of-3.png) *Tổng quan về tài khoản - Các phần phía trên*

![Avatour Web Console - Mục menu chính Tài khoản](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-2-of-3.png) *Tổng quan về tài khoản - Quản lý quyền truy cập không gian làm việc*

![Bảng điều khiển web Avatour - Mục menu chính Tài khoản](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-3-of-3.png) *Tổng quan về tài khoản - Các phần dưới*

#### 4.2.5 Phân tích

Cung cấp thông tin chi tiết về các cuộc họp, việc sử dụng không gian làm việc và các chỉ số ROI.

![Bảng điều khiển web Avatour - Mục menu chính Phân tích (1 trong 3)](https://res.cloudinary.com/avatour/image/upload/v1794224327/avatour-screenshot-main-menu-analytics-1-of-3.png) *Phân tích - Cuộc họp trực tiếp và mức độ tương tác với không gian làm việc*

![Bảng điều khiển web Avatour - Mục menu chính Phân tích (2 trong 3)](https://res.cloudinary.com/avatour/image/upload/v1794402103/avatour-screenshot-main-menu-analytics-2-of-3.png) *Hoạt động trên không gian làm việc và tài sản đã xem*

![Bảng điều khiển web Avatour - Mục menu chính Phân tích (3 trong 3)](https://res.cloudinary.com/avatour/image/upload/v1794384113/avatour-screenshot-main-menu-analytics-3-of-3.png) *Tiết kiệm và Sử dụng Giấy phép Thiết bị* 

## 5. Tại chỗ - Cách sử dụng bộ công cụ Avatour Turnkey {#onsite-how-to-use-the-avatour-turnkey-kit}

### 5.1 Bắt đầu
Tại đây, bạn sẽ tìm thấy một hướng dẫn trực tuyến rất chi tiết để thực hiện những bước đầu tiên với Bộ sản phẩm trọn gói Avatour: [Hướng dẫn Bắt đầu Nhanh – Bộ Kit Avatour Turnkey 3.1 (Cài đặt Pilot PanoX V2)](https://avatour.com/quickstart-panox-v2)

Và đây là hình ảnh kèm hướng dẫn mà bạn sẽ tìm thấy bên trong nắp hộp của bộ kit 3.1.
![Hình ảnh bên trong nắp hộp bộ Avatour Kit](https://res.cloudinary.com/avatour/image/upload/avatour-turnkey-kit-3.1-inside-lid-picture.png) *Hình ảnh bên trong nắp hộp bộ Avatour Kit* 

Hãy làm theo hướng dẫn để mở hộp, lắp ráp và bật nguồn máy ảnh của bạn.

---

### 5.2 Mẹo hữu ích

#### Pin ngoài – Thời lượng sử dụng lâu hơn và cải thiện khả năng tản nhiệt 

Pin bên trong máy ảnh có thời lượng sử dụng từ 30 đến 45 phút. Sẽ có cảnh báo khi pin sắp cạn. Với pin ngoài, bạn có thể kéo dài thời gian hoạt động và thậm chí làm cho thời lượng sử dụng trở nên vô hạn vì bạn có thể thay pin trong khi máy đang hoạt động.

- **Nếu bộ sản phẩm của bạn bao gồm pin Ulanzi:** Gắn pin vào giữa chân máy và thanh kéo dài, sau đó kết nối pin với máy ảnh qua cổng USB-C.  

- **Nếu bộ sản phẩm của bạn bao gồm thanh pin Telesin:** Gắn máy ảnh trực tiếp lên thanh pin có thể kéo dài của Telesin và kết nối qua cổng USB-C.  

Cách sử dụng pin ngoài:

1. Kéo dài tổng thời lượng pin từ 30–45 phút (chỉ tính pin máy ảnh) lên 2–3 giờ.  
2. Tăng độ ổn định cho thiết lập máy ảnh.  
3. Giúp ngăn ngừa nguy cơ quá nhiệt.  

**Lưu ý quan trọng:** 
> Chúng tôi khuyến nghị luôn sử dụng pin ngoài ngay từ đầu, đặc biệt là trong các cuộc họp trực tiếp. 
> 
> Bạn có thể sử dụng bất kỳ pin ngoài nào, nhưng các giải pháp pin nêu trên tương thích tốt với camera 360°. 
> 
> Bạn cũng có thể kết nối camera 360° trực tiếp với nguồn điện lưới, nhưng điều này sẽ hạn chế tính di động.

#### Các lưu ý về âm thanh cho các cuộc họp trực tiếp và ghi hình

- **Môi trường ồn ào:** 
  Sử dụng tai nghe Shokz đi kèm trong bộ sản phẩm để thu âm thanh rõ ràng. 
 - **Bật/Tắt nguồn:** Nhấn và giữ nút “+” trong 3 giây (đèn LED xanh dương = bật, đèn LED đỏ = tắt).  
    - **Chế độ ghép nối Bluetooth:** Khi tai nghe đang tắt, nhấn và giữ nút “+” trong 5 giây (đèn LED nhấp nháy màu xanh dương/đỏ). 
 - **Âm lượng:** Sử dụng các nút “+” và “-”.  

- **Môi trường yên tĩnh hơn / nhiều người tham gia gần camera:** 
  Sử dụng loa kẹp NoxGear. Chất lượng âm thanh không cao bằng loa hội nghị (ví dụ: Jabra Speak), nhưng dễ dàng kẹp vào áo và thu âm giọng nói xung quanh hiệu quả. 
 - **Bật/Tắt nguồn:** Nhấn và giữ nút Phát/Tạm dừng trong 2 giây.  
    - **Chế độ ghép nối Bluetooth:** Tự động chuyển sang chế độ ghép nối khi bật nguồn (đèn LED nhấp nháy màu xanh dương/đỏ; sáng liên tục màu xanh dương khi đã ghép nối). 
 - **Âm lượng:** Sử dụng các nút “+” và “-”.  

- **Sử dụng thiết bị của riêng bạn:** Nếu bạn muốn sử dụng thiết bị khác (ví dụ: loa hội nghị hoặc tai nghe cá nhân), bạn có thể ghép nối thiết bị đó qua camera: Cài đặt → Bluetooth.

**Lưu ý quan trọng:** 
> Khi thiết bị âm thanh đã kết nối thành công, bạn sẽ nghe thấy thông báo xác nhận và thấy biểu tượng tai nghe âm thanh ở phần trên của màn hình camera.
> 
> Hãy đảm bảo luôn ở trong phạm vi kết nối Bluetooth, nếu không bạn có nguy cơ mất kết nối âm thanh. 

#### Kết nối
**Trước khi bắt đầu:** Đảm bảo kết nối internet qua:

- **WiFi cục bộ** (ưu tiên)
- **Mạng di động** (nếu ở ngoài phạm vi WiFi)

**Băng thông khuyến nghị:** 10 Mbps tải lên/tải xuống để phát trực tiếp 360° đầy đủ (~5 Mbps). Băng thông thấp hơn (1–2 Mbps) chỉ hoạt động khi bạn đứng yên.

##### Kiểm tra tốc độ mạng
- **Kiểm tra tại một vị trí:** Sử dụng bất kỳ công cụ kiểm tra tốc độ nào bạn thường dùng (ví dụ: [Speedtest](https://www.speedtest.net)) để xác minh cả băng thông tải lên và tải xuống.   
- **Kiểm tra khi di chuyển trong khu vực:** Từ camera: Cài đặt → Mạng → Kiểm tra kết nối. Di chuyển khắp không gian để xác nhận phạm vi phủ sóng và băng thông.

##### WiFi cục bộ
- Rất được khuyến nghị để có kết nối ổn định.  
- Nếu bộ phận CNTT yêu cầu danh sách trắng, hãy tìm địa chỉ MAC: Cài đặt → Giới thiệu → Địa chỉ WiFi.

##### Mạng di động
**Tùy chọn A: Điểm phát sóng và SIM do bộ sản phẩm cung cấp**  

- Gắn điểm phát sóng GlocalMe vào thanh pin Telesin (nam châm).  
- Đảm bảo không có nhiễu và duy trì kết nối nếu di chuyển ra xa camera.  
- Khắc phục sự cố:
    - Xác nhận SIM được cài đặt sẵn (không phải Cloud SIM). 
 - Bật 5G trong Trình quản lý thẻ SIM.  
    - Kiểm tra xem APN đã đúng cho khu vực của bạn chưa ([Hướng dẫn thiết lập APN](https://avatour.com/support/how-do-i-change-the-apn-on-my-glocalme-hotspot)).

**Tùy chọn B: Điểm phát sóng cá nhân / SIM**
- Sử dụng điện thoại thông minh của riêng bạn hoặc điểm phát sóng chuyên dụng.  

**Lưu ý quan trọng:**  
> Tắt điểm phát sóng khi đang kết nối với WiFi; chỉ bật khi nằm ngoài phạm vi phủ sóng. Hệ điều hành của camera sẽ tự động chuyển đổi giữa các mạng WiFi dựa trên cường độ tín hiệu và có thể vô tình chuyển sang điểm phát sóng ngay cả khi có WiFi.

> Luôn đặt điểm phát sóng trong tầm nhìn trực tiếp với camera 360°, ví dụ: không đặt điểm phát sóng trong vì cơ thể bạn sẽ cản trở tín hiệu.

> Mạng di động có thể giới hạn băng thông một cách bất ngờ. Hãy kiểm tra với nhà mạng về giới hạn gói dữ liệu, hoặc liên hệ bộ phận hỗ trợ Avatour nếu sử dụng điểm phát sóng và SIM của chúng tôi.
 
> Trong một số trường hợp, mạng 4G / LTE có thể cung cấp tín hiệu tốt hơn so với mạng 5G. Luôn thử cả hai.

##### Các tình huống băng thông thấp
- Quay sẵn video tại địa điểm để phát lại sau ([hướng dẫn quay phim](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).  
- Chia sẻ luồng video từ camera điện thoại thông minh để bổ sung cho các khu vực có băng thông thấp (tốc độ tải lên 0,1–0,3 Mbps).

##### Không có kết nối
- Chỉ có thể sử dụng video đã quay sẵn ([hướng dẫn quay phim](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).

#### Những người tham gia khác tại chỗ – Các phương pháp hay nhất

Khi nhiều người tham gia tham gia một cuộc họp trực tiếp trên Avatour từ cùng một địa điểm với camera 360°, việc quản lý cẩn thận **âm thanh và băng thông** là rất quan trọng:  

- Mỗi điện thoại thông minh, máy tính bảng hoặc máy tính xách tay được kết nối tại chỗ đều tiêu tốn băng thông mạng và có thể ảnh hưởng tiêu cực đến luồng video từ camera 360°.  
- Nhiều micrô và loa trong cùng một không gian có thể gây ra **hiện tượng phản hồi âm thanh**, khiến trải nghiệm cuộc họp trở nên khó chịu cho tất cả người tham gia.

Để giải quyết những thách thức này, hãy tuân thủ các **thực hành tốt nhất** sau:

- **Sử dụng tai nghe có dây hoặc không dây:** Tốt nhất là loại có tính năng khử tiếng ồn để ngăn chặn tiếng vang và phản hồi âm thanh.  
- **Chế độ Tại Chỗ:** Tham gia cuộc họp ở chế độ Tại Chỗ khi bạn có mặt gần camera 360°, vì chế độ này được tối ưu hóa cho việc sử dụng tại chỗ:
    - Tắt tiếng mic và loa của người tham gia theo mặc định.
    - **Không** truyền hình ảnh từ camera của người tham gia.
    - **Không** hiển thị hình ảnh từ camera 360° trên trình duyệt của người tham gia.
    - Tiết kiệm băng thông mạng, đảm bảo camera 360° có băng thông tải lên tối đa cho luồng phát trực tiếp.
    - Hữu ích khi người dùng muốn chia sẻ chi tiết cụ thể; bạn **có thể chia sẻ lại hình ảnh từ camera của mình** để cung cấp góc nhìn cụ thể.
- **Tắt tiếng khi không đang nói:** Ngăn chặn hiện tượng phản hồi âm thanh không mong muốn và các yếu tố gây xao nhãng.
- **Sử dụng mạng riêng nếu có thể:** Kết nối điện thoại thông minh của bạn với mạng khác với mạng của camera để giảm nhiễu.

Tuân thủ các hướng dẫn này sẽ đảm bảo một chuyến tham quan trực tiếp mượt mà, chất lượng cao cho cả người tham gia tại chỗ và từ xa.

### 5.3 Avatour 360° Camera App {#avatour-360-camera-app}

Avatour 360° Camera App chạy trực tiếp trên thiết bị Pano X V2. Bạn cũng có thể điều khiển camera từ điện thoại thông qua Avatour Camera Control App (xem mục 5.4.2), nhưng việc tải lên vẫn diễn ra tại đây, trong Thư viện trên máy ảnh.

Dưới đây là các menu (1) Màn hình chính, (2) Cài đặt và (3) Cài đặt mạng.

![Ứng dụng Avatour 360° Camera App - Ba menu](https://res.cloudinary.com/avatour/image/upload/v1795447938/avatour-screenshot-cam-app-3-menu-screens.png) *Avatour 360° Camera App - 3 menu*

**Chụp nhanh** - Dùng để quay video 360° ngoại tuyến một cách thuận tiện vào thẻ nhớ SD trong máy ảnh 360. - Để biết mô tả chi tiết, hãy xem [Làm thế nào để quay và tải lên video 360 bằng ứng dụng Avatour?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app). Chúng tôi khuyên bạn nên sử dụng thiết bị âm thanh bên ngoài (kết nối qua Bluetooth). Lưu ý: Bạn cũng có thể thay đổi góc quay video từ 360° sang 270°, 180° và video 2D tiêu chuẩn cũng như hình ảnh, ví dụ như để lấy nét hoặc che khuất các khu vực nhạy cảm - chỉ cần thay đổi chế độ ở góc dưới bên phải khi ở màn hình QC (*tuy nhiên, chỉ có thể thực hiện được khi đã chọn độ phân giải 4K trong Cài đặt cho Chế độ Quay Nhanh - xem bên dưới*)

**Họp Trực Tiếp** - Dành cho hội nghị video 360° trực tiếp. Bạn sẽ thấy các không gian làm việc của mình và khi nhấp vào một trong số đó, luồng video trực tiếp từ camera 360° sẽ được khởi động. Trước khi tham gia cuộc họp bằng camera 360°, bạn cần kết nối thiết bị âm thanh qua Bluetooth. Để biết mô tả chi tiết, hãy xem [Cách bắt đầu cuộc họp Live Capture với camera Pilot?](https://avatour.com/support/how-to-start-a-live-capture-meeting-with-your-pilot-camera)

Khi tổ chức cuộc họp Live Capture bằng camera 360°, bạn sẽ có các công cụ họp tương tự như khi tham gia cuộc họp qua trình duyệt. Dưới đây là tổng quan về các màn hình khác nhau mà bạn có thể truy cập trong suốt cuộc họp trực tiếp. Chỉ cần vuốt sang bên để chuyển đổi chế độ xem.

![Avatour 360° Camera App - Ba Menu](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-screens.png) *Avatour 360° Camera App - 5 màn hình trong cuộc họp trực tiếp*

Khi bạn nhấn vào màn hình, bạn sẽ truy cập được một số cài đặt, trong đó hầu hết đã được mô tả ở trên. Dưới đây là một tổng quan khác.

![Avatour 360° Camera App - Cài đặt trong cuộc họp trực tiếp](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-settings-screens.png) *Avatour 360° Camera App - Cài đặt trong cuộc họp trực tiếp*

Tính năng "Tối ưu hóa chuyển động" chủ yếu dành cho người xem sử dụng kính thực tế ảo (VR) nhằm giảm thiểu nguy cơ say chuyển động và hiện tượng rung hình. Chức năng Khóa hướng và thay đổi góc quay video đã được mô tả ở trên.

**Thư viện** - Tại đây, bạn có thể tìm thấy tất cả video và hình ảnh 360° của mình, sẵn sàng để tải lên Bảng điều khiển web Avatour - không cần thực hiện thêm các bước thủ công như ghép ảnh hay chuyển đổi định dạng tệp. Bạn có thể tải lên và xóa tài nguyên theo lô - chạm vào "Chọn" ở đầu màn hình. Trước khi tải lên, bạn có thể chọn một số bước xử lý như "Làm mờ khuôn mặt", tạo "Tóm tắt bằng AI" và tối ưu hóa tín hiệu âm thanh "Nâng cao giọng nói". Bạn thậm chí có thể chọn một không gian làm việc để phân bổ tài nguyên vào đó - tất nhiên, tài nguyên này cũng sẽ có trong phần tài nguyên chung trên Bảng điều khiển Web.

**Cài đặt** - Trong phần Cài đặt, bạn có các tùy chọn sau:

- **Mạng**: Tùy chọn này cho phép bạn thay đổi mạng WiFi mà camera đang kết nối hoặc chạy kiểm tra kết nối mạng để xem thông lượng phát trực tuyến của bạn
- **Âm thanh Bluetooth**: Kết nối bất kỳ thiết bị âm thanh Bluetooth nào tại đây cho các cuộc họp trực tiếp (bắt buộc) và Chụp nhanh (rất được khuyến nghị). Micrô và loa tích hợp của camera không mạnh lắm.
- **Ghi hình Trực tiếp**: Điều chỉnh cài đặt Ghi hình Trực tiếp tùy theo băng thông khả dụng, độ nhạy VR của khách hoặc nếu ống kính bảo vệ của camera đã được lắp đặt:

    - **Tốc độ khung hình mục tiêu (tùy chọn)**: Điều chỉnh tốc độ khung hình cho video Ghi hình Trực tiếp trong khoảng 15 fps, 24 fps và 30 fps. Tốc độ khung hình cao hơn sẽ tạo ra video mượt mà hơn, nhưng sẽ yêu cầu băng thông tải lên lớn hơn. Mặc định: 15 fps
    - **Tốc độ bit mục tiêu**: Cho phép bạn tăng hoặc giảm tốc độ bit phát trực tuyến tối đa cho tính năng Ghi hình trực tiếp. Bạn có thể đặt tốc độ bit mục tiêu trong khoảng từ 1 Mbps đến 10 Mbps. Tốc độ bit cao hơn sẽ mang lại độ phân giải video cao hơn, nhưng sẽ yêu cầu băng thông tải lên lớn hơn. Mặc định: 5 Mbps
    - **Tối ưu hóa chuyển động**: Tính năng này sẽ giảm tốc độ khung hình video, giúp giảm tải cho băng thông tải lên của mạng và tăng tốc độ bit phát trực tuyến. Ngoài ra, tùy chọn này còn giúp giảm chứng say chuyển động cho người tham gia VR. Mặc định: Tắt
    - **Khóa hướng**: Tính năng này sẽ “khóa” góc quay 360° bất kể bạn di chuyển camera 360° như thế nào. Nếu bạn muốn video 360° di chuyển theo chuyển động của camera, ví dụ: bạn muốn "chỉ" vào một vật thể nào đó bằng ống kính phía trước, hãy đặt Khóa hướng thành Không. Khi đó, camera sẽ hoạt động như một camera truyền thống và có thể hữu ích hơn cho các tour hướng dẫn. Mặc định: Có
    - **Hướng ban đầu**: Khi bạn đặt Khóa hướng thành "Không", bạn có thể chọn ống kính nào (trước hoặc sau) sẽ là hướng ban đầu khi bắt đầu phát video trực tiếp. Mặc định: Hướng về người điều khiển vì đây là cách tự nhiên nhất để bắt đầu một cuộc họp trực tiếp (= ống kính sau). Chế độ Quay nhanh thì khác (ống kính trước là Hướng ban đầu theo mặc định - xem bên dưới).

- **Chụp nhanh**: Điều chỉnh cài đặt Chụp nhanh tùy theo tốc độ khung hình video ưa thích, băng thông khả dụng để tải lên video đã ghi và các tùy chọn khác. Các tính năng liên quan đến bản đồ như đã giải thích ở trên (ví dụ: chế độ xem bản đồ, ghi chú trên bản đồ) chỉ khả dụng khi nhận được tín hiệu GPS và cài đặt vị trí trong cài đặt camera gốc được bật (thường là mặc định). Biểu tượng vị trí/GPS ở góc trên bên phải màn hình Quick Capture phải có màu xanh lá cây. Có thể mất một chút thời gian để nhận tín hiệu GPS và thiết lập kết nối.
    - **Độ phân giải**: Tại đây, bạn có thể thay đổi độ phân giải. *(Các độ phân giải 6k đang trong giai đoạn thử nghiệm và cần thực hiện bước ghép ảnh thủ công trong Thư viện trước khi tải lên Bảng điều khiển web Avatour.)*
 - **4k** - Đây là độ phân giải tiêu chuẩn, đảm bảo sự cân bằng tốt giữa chất lượng video và kích thước tệp.
 - **6k @ 30 fps** *(yêu cầu thêm bước ghép ảnh trong Thư viện)*
 - **6k @ 10 fps** *(yêu cầu thêm bước ghép ảnh trong Thư viện)* - Tùy chọn này hữu ích nếu bạn muốn giữ kích thước tệp nhỏ hơn so với chế độ 30 khung hình/giây khi độ mượt mà của chuyển động không quá quan trọng.
 - Đối với các độ phân giải khác, bạn cũng có thể sử dụng ứng dụng camera gốc, kể cả trên PanoX V2; để biết chi tiết, xem [Làm thế nào để quay và tải lên video 360 độ bằng ứng dụng Avatour?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)
    - **Tốc độ khung hình mục tiêu** *(chỉ có sẵn cho độ phân giải 4K)* - Điều chỉnh tốc độ khung hình cho các bản ghi video Quick Capture trong khoảng từ 15 fps, 24 fps đến 30 fps. Tốc độ khung hình cao hơn sẽ tạo ra video mượt mà hơn, nhưng sẽ làm tăng kích thước tệp video và thời gian tải lên. Khuyến nghị: 30 khung hình/giây
    - **Tốc độ bit mục tiêu** *(chỉ có sẵn cho độ phân giải 4K)* Đặt tốc độ bit mục tiêu cho các bản tải lên Quick Capture trong khoảng từ 5 Mbps đến 20 Mbps. Tốc độ bit thấp hơn sẽ tăng tốc độ tải lên, nhưng sẽ làm giảm chất lượng video. Khuyến nghị: 20 Mbps
    - **Khóa hướng**: Tương tự như phần Live Capture ở trên. Hướng ban đầu mặc định luôn là ống kính phía trước đối với Quick Capture.

  > Xem thêm [Công cụ tính kích thước tệp video 360° Avatour](https://avatour.com/support/avatour-360deg-video-file-size-calculator) để biết thêm lời khuyên về các cài đặt trên và kích thước tệp video. Để tránh hết dung lượng lưu trữ, hệ thống sẽ hiển thị cảnh báo để bạn có thể dừng ghi hình và giải phóng dung lượng (ví dụ: bằng cách tải video từ Thư viện lên phần Tài nguyên trên Bảng điều khiển web Avatour).

- **Hướng dẫn**: Mở hướng dẫn ngắn dành cho người vận hành máy quay.

- **Khởi động / Màn hình chính**: Tại đây, bạn có thể thiết lập Avatour làm màn hình chính mặc định khi bật máy quay. (Lưu ý: Vui lòng chỉ chọn Avatour hoặc Launcher2 từ các tùy chọn hiển thị).

![Avatour 360° Camera App - Đăng nhập tài khoản](https://res.cloudinary.com/avatour/image/upload/v1795508708/avatour-screenshot-cam-app-3-startup-screens) *Avatour 360° Camera App - Khởi động / Chọn màn hình chính*

- **Giới thiệu**: Xem số sê-ri thiết bị và phiên bản phần mềm. Tại đây, bạn cũng có thể kiểm tra các bản cập nhật phần mềm. Nếu được yêu cầu cập nhật phần mềm, vui lòng cho phép cập nhật trong phần cài đặt.

**Tài khoản / Đăng nhập** - Dùng để đăng nhập bằng tài khoản chủ hoặc quản trị viên Avatour của bạn. Khi bạn đã đăng xuất, các mục menu "Họp trực tiếp" và "Đăng nhập" sẽ bị mờ đi. Nhấp vào "Đăng nhập" để hiển thị mã gồm 6 chữ số, sau đó truy cập phần "Thiết bị" trong Bảng điều khiển Web trên máy tính xách tay của bạn và nhập mã tại đó (xem thêm phần "Đăng nhập thiết bị" ở mục 4.1). Bạn cũng có thể quét mã vạch bằng điện thoại thông minh, điều này sẽ đưa bạn đến phần "Thiết bị" trên điện thoại thông minh, nơi bạn có thể nhập mã gồm 6 chữ số (yêu cầu bạn phải đã đăng nhập trên điện thoại thông minh).

![Ứng dụng Avatour 360° Camera App - Đăng nhập tài khoản](https://res.cloudinary.com/avatour/image/upload/v1795448535/avatour-screenshot-cam-app-3-login-screens) *Avatour 360° Camera App - Đăng nhập tài khoản*

**Chế độ rảnh tay** - Tại đây, bạn có thể kết nối điện thoại thông minh của mình qua Bluetooth với camera 360° để thực hiện Chụp nhanh và bắt đầu/dừng Cuộc họp trực tiếp từ điện thoại thông minh. Hiện tại, chúng tôi chỉ hỗ trợ trình duyệt Chrome trên điện thoại Android cho trang kết nối (Avatour.live/remote...). Nhập mã PIN ghép nối trên điện thoại thông minh của bạn và nhấp vào "Kết nối". Làm theo hướng dẫn trên điện thoại để ghép nối camera. 

![Avatour 360° Camera App - Đăng nhập tài khoản](https://res.cloudinary.com/avatour/image/upload/v1795452577/avatour-screenshot-cam-app-1-plus-3-handsfree-screens.png) *Ứng dụng Avatour 360° Camera App - Màn hình rảnh tay trên máy ảnh và điện thoại thông minh*

Sau khi ghép nối thành công camera 360° với điện thoại thông minh, bạn sẽ thấy hai màn hình ở trên bên phải trên điện thoại thông minh, cho phép bạn sử dụng Chế độ Chụp Nhanh và bắt đầu/dừng Cuộc họp Trực tiếp từ điện thoại thông minh.

Điều này áp dụng cho các trường hợp như:ví dụ: bạn muốn điều khiển camera 360° từ xa khi camera được gắn trên mũ bảo hiểm. Để biết các tùy chọn gắn khác nhau, hãy tham khảo [Các tùy chọn gắn camera 360° là gì?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)

> **Mẹo:** Bạn cũng có thể sử dụng Avatour Camera Control App trên iOS và Android làm điều khiển từ xa cho Pano X V2 (xem mục 5.4.2).

### 5.4 Avatour Camera Control App (iOS và Android) {#avatour-camera-control-app}
 
Avatour Camera Control App kết nối điện thoại hoặc máy tính bảng của bạn với camera 360°. Các tính năng bạn có thể sử dụng tùy thuộc vào loại camera:
 
|  | Pano X V2 | Insta360 X4, X4 Air, X5, X6 |
| --- | --- | --- |
| Mục đích của ứng dụng | Điều khiển từ xa (không cần dùng tay) | Chụp nhanh và tải lên |
| Chụp nhanh | Bắt đầu và dừng quay video | Ảnh và video |
| Cuộc họp trực tiếp | Bắt đầu và kết thúc cuộc họp trực tiếp | Không khả dụng |
| Tải lên Avatour | Từ **Thư viện** trong Avatour 360° Camera App trên chính máy ảnh (xem mục 5.3) | Từ Avatour Camera Control App (xem mục 5.4.4) |
| Kết nối với điện thoại của bạn | Bluetooth | Sử dụng Bluetooth để tìm camera, sau đó kết nối qua WiFi của camera |

#### 5.4.1 Bắt đầu sử dụng {#camera-control-app-getting-started}
 
**Bạn cần:**
 
- Một tài khoản Avatour
- Một điện thoại hoặc máy tính bảng đã cài đặt ứng dụng Avatour Camera Control App
- Một máy ảnh 360° được hỗ trợ: Pano X V2, hoặc Insta360 X4, X4 Air, X5 hoặc X6
 
**Đăng nhập:**
 
1. Mở ứng dụng và nhập email cùng mật khẩu Avatour của bạn.
2. Nếu yêu cầu xác thực hai yếu tố (2FA), hãy nhập mã 6 chữ số từ ứng dụng xác thực của bạn.
 
**Màn hình chính có ba ô:**
 
- **Camera:** điều khiển Pano X V2 từ xa hoặc kết nối Insta360 để chụp nhanh (Quick Capture). Ô này hiển thị trạng thái kết nối của camera.
- **Thư viện:** xem, đổi tên, tải lên và xóa tệp từ Insta360 hoặc điện thoại của bạn (xem mục 5.4.4).
- **Tài khoản:** xem tên, email, công ty, gói dịch vụ và phiên bản ứng dụng của bạn, hoặc đăng xuất.
 
![Avatour Camera Control App - Màn hình chính, chọn camera, Thư viện và Tài khoản](https://res.cloudinary.com/avatour/image/upload/v1798818759/avatour-screenshot-mobile-app-home-camera-gallery-and-account-screens_cydlnn.png) *Từ trái sang: màn hình chính, màn hình chọn camera, Thư viện và màn hình Tài khoản*

#### 5.4.2 Pano X V2: Điều khiển từ xa để chụp nhanh và tổ chức cuộc họp trực tiếp {#camera-control-app-pano-x-v2}
 
Với Pano X V2, điện thoại của bạn sẽ hoạt động như một điều khiển từ xa cho camera – ví dụ khi camera được gắn trên mũ bảo hiểm hoặc giá đỡ (xem [Các tùy chọn gắn camera 360° là gì?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-Avatour-hardware)). Bạn có thể bắt đầu và dừng ghi video Chụp nhanh, cũng như bắt đầu và kết thúc các cuộc họp trực tiếp. Tính năng chụp ảnh từ ứng dụng sẽ được bổ sung trong phiên bản sau.
 
> **Lưu ý quan trọng:** Các bản ghi của bạn sẽ được lưu trữ trên camera. Hãy tải chúng lên từ mục **Thư viện** trong Avatour 360° Camera App trên chính camera (xem mục 5.3).
 
**Kết nối Pano X V2**

Ứng dụng kết nối với Pano X V2 qua Bluetooth. Bật Bluetooth trên điện thoại của bạn và giữ khoảng cách trong vòng vài mét so với máy ảnh.

1. Bật máy ảnh.
2. Trong ứng dụng, nhấn vào **Camera**, sau đó chọn **Pano X V2**.
3. Nhấn vào **Quét mã QR** và quét mã QR hiển thị trên máy ảnh, hoặc nhập mã PIN 6 chữ số và nhấn vào **Kết nối**.
 
Một thẻ chi tiết sẽ xuất hiện trong chốc lát khi máy ảnh kết nối. Thẻ này hiển thị tên và ID thiết bị, mức pin và thiết bị âm thanh được kết nối. Để xem lại thẻ này, hãy nhấn vào biểu tượng máy ảnh. Để ngắt kết nối, nhấn vào **Ngắt kết nối** trên thẻ thông tin.
 
**Quay phim (Chụp nhanh)**
 
1. Nhấn vào **CHỤP**.
2. Chọn chế độ ống kính: **360**, **270**, **180** hoặc **2D**. Các chế độ góc hẹp hơn cho phép bạn tập trung vào một khu vực cụ thể hoặc loại bỏ các khu vực nhạy cảm khỏi khung hình. Các chế độ này chỉ hoạt động nếu độ phân giải Chụp nhanh trên camera được đặt thành **4k** (xem mục 5.3).
3. Nhấn vào nút ghi hình. Đồng hồ đếm ngược sẽ hiển thị thời gian bạn đã ghi hình. Để tắt hoặc bật tiếng micrô của tai nghe, hãy nhấn vào biểu tượng Bluetooth.
4. Để dừng, nhấn vào nút đó một lần nữa. Thông báo **Tài liệu đã được lưu vào thư viện** xác nhận rằng đoạn ghi hình đã được lưu trong Thư viện trên máy ảnh.
 
![Avatour Camera Control App - Ghép nối Pano X V2 và Chụp nhanh](https://res.cloudinary.com/avatour/image/upload/v1798818779/avatour-screenshot-mobile-app-pano-x-v2-pairing-and-quick-capture_z9ipx0.png) *Từ trái sang: ghép nối Pano X V2, thẻ thông tin sau khi kết nối, chọn chế độ ống kính và quá trình ghi đang diễn ra*
 
**Tổ chức cuộc họp trực tiếp**

Trước khi bắt đầu, hãy đảm bảo rằng:

- máy ảnh đã đăng nhập vào tài khoản Avatour của bạn (xem phần 5.3, Tài khoản / Đăng nhập)
- tai nghe hoặc loa Bluetooth đã được kết nối với máy ảnh (xem phần 5.2, Các lưu ý về âm thanh)
- bạn có mã cuộc họp của không gian làm việc mà bạn muốn phát trực tiếp đến
 
1. Nhấn vào **LIVE**.
2. Nhập mã cuộc họp gồm 5 ký tự của không gian làm việc mà bạn muốn phát trực tiếp đến. Bạn có thể tìm thấy mã này trong liên kết cuộc họp (`https://avatour.live/join?s=xxxxx`) hoặc trong mục **Thông tin cuộc họp** của cuộc họp (xem mục 3.2.4).
3. Nhấn vào **Bắt đầu cuộc họp**. Trong khi cuộc họp đang diễn ra, ứng dụng sẽ hiển thị **Cuộc họp trực tiếp** cùng tên của không gian làm việc.
4. Để kết thúc cuộc họp, nhấn vào **Kết thúc cuộc họp**. Thông báo **Cuộc họp trực tiếp đã kết thúc** xác nhận rằng cuộc họp đã kết thúc.
 
![Avatour Camera Control App - Cuộc họp trực tiếp Pano X V2](https://res.cloudinary.com/Avatour/image/upload/v1798818799/Avatour-screenshot-mobile-app-pano-x-v2-live-meeting_fza7z8.png) *Từ trái sang: trường mã cuộc họp, mã cuộc họp đã được nhập và sẵn sàng bắt đầu, cuộc họp trực tiếp đang diễn ra và cuộc họp đã kết thúc*

> **Lưu ý:** Nếu cuộc họp không thể bắt đầu, ứng dụng sẽ hiển thị thông báo giải thích lý do.

#### 5.4.3 Insta360: Chụp nhanh {#camera-control-app-insta360-quick-capture}
 
Với Insta360, bạn có thể quay ảnh và video 360° bằng ứng dụng, sau đó tải chúng lên Avatour (xem phần 5.4.4). Tính năng họp trực tiếp không khả dụng với máy ảnh Insta360 trong ứng dụng.
 
**Trước khi bắt đầu**
 
> **Cài đặt máy ảnh:** Trong ứng dụng Insta360 hoặc trên máy ảnh, hãy thiết lập chế độ video là 4K, 5.7K, 5.7K+ hoặc cao hơn. Không sử dụng các chế độ lặp lại (loop), vì chúng sẽ chia đoạn ghi hình thành nhiều đoạn nhỏ.
 
- Sạc đầy máy quay và kiểm tra xem thẻ nhớ đã được lắp vào chưa.
- Chúng tôi khuyến nghị sử dụng micro ngoài, đặc biệt nếu bạn muốn dùng tính năng **tóm tắt bằng AI**. Âm thanh rõ ràng sẽ mang lại kết quả tốt hơn (xem mục 6.5).
 
**Kết nối Insta360**

Ứng dụng sẽ tìm thấy Insta360 qua Bluetooth và sau đó kết nối với mạng WiFi riêng của máy quay. Bật Bluetooth và WiFi trên điện thoại của bạn. Trong khi điện thoại của bạn đang kết nối với mạng WiFi của máy quay, nó sẽ không có kết nối internet – ứng dụng sẽ yêu cầu bạn chuyển sang mạng khác khi tải lên (xem mục 5.4.4).
 
1. Bật máy ảnh và giữ nó gần điện thoại của bạn.
2. Trong ứng dụng, nhấn vào **Camera**, sau đó chọn **Insta360**.
3. Chờ trong khi ứng dụng khởi động mạng Wi-Fi của máy ảnh và kết nối với nó. Bạn không cần phải thay đổi bất kỳ cài đặt Wi-Fi nào.
 
Một thẻ thông tin sẽ xuất hiện trong chốc lát khi máy ảnh kết nối. Thẻ này hiển thị thông tin về pin và trạng thái sạc, dung lượng thẻ SD, mẫu máy, số seri và phiên bản firmware – hãy kiểm tra trước khi bắt đầu quay phim hoặc chụp ảnh trong thời gian dài. Để xem lại thẻ này, hãy nhấn vào biểu tượng máy ảnh trên màn hình quay phim. Để ngắt kết nối, nhấn vào **Disconnect** trên thẻ.
 
**Chụp ảnh và quay video**
 
1. Kéo hình xem trước trực tiếp bằng ngón tay để quan sát xung quanh 360°.
2. Chọn **ẢNH** hoặc **VIDEO**.
3. Nhấn vào nút chụp. Đối với video, đồng hồ đếm thời gian sẽ hiển thị thời lượng bạn đã quay.
4. Để dừng quay video, hãy nhấn vào nút đó một lần nữa.
 
Một thông báo xác nhận sẽ xuất hiện sau mỗi lần chụp ảnh.
 
![Avatour Camera Control App - Insta360 Quick Capture](https://res.cloudinary.com/avatour/image/upload/v1798818740/avatour-screenshot-mobile-app-insta360-quick-capture_tgkbkk.png) *Từ trái sang: kết nối với mạng của máy ảnh, thẻ thông tin sau khi kết nối, xem trước trực tiếp và quá trình quay đang diễn ra*
 
> **Lưu ý:** Hiện tại, các bản ghi của Insta360 luôn ở chế độ 360° đầy đủ. Các góc nhìn hẹp hơn (270°, 180° hoặc 2D), như trên Pano X V2, hiện chưa khả dụng cho máy ảnh Insta360.
 
> **Mẹo:** Ứng dụng sẽ cảnh báo khi thẻ SD của máy ảnh đã đầy ít nhất 75%. Hãy tải lên các tệp của bạn và xóa những tệp không còn cần thiết trước khi tiếp tục.

#### 5.4.4 Insta360: Thư viện và Tải lên {#camera-control-app-insta360-gallery-and-upload}
 
Khi máy ảnh Insta360 được kết nối, phần **Thư viện** sẽ hiển thị các tệp trên thẻ SD của máy ảnh. Bạn cũng có thể tải lên ảnh và video từ thư viện trên điện thoại của mình: nhấn vào **Bao gồm ảnh và video từ thiết bị này**, sau đó chọn và tải lên theo cách tương tự.
 
- **Một tệp:** nhấn vào tệp đó, sau đó chọn **Tải lên** hoặc **Xóa**, hoặc nhấn vào biểu tượng bút chì để đổi tên tệp.
- **Nhiều tệp:** nhấn **Chọn**, chọn các tệp, sau đó nhấn vào biểu tượng tải lên hoặc xóa.
- **Làm mới danh sách:** kéo xuống.
 
> **Lưu ý:** Việc đổi tên sẽ thiết lập tiêu đề của tài sản trong Avatour. Tên tệp gốc vẫn giữ nguyên.
 
> **Quan trọng:** **Xóa** sẽ loại bỏ tệp khỏi Insta360 hoặc điện thoại mà bạn đang xem. Hãy đảm bảo tệp đã được tải lên trước.
 
**Sau khi bạn nhấn Tải lên:**
 
1. Chọn các tùy chọn xử lý. Cài đặt của tổ chức bạn sẽ quyết định những tùy chọn nào bạn thấy.
    - **Làm mờ khuôn mặt** sẽ ẩn khuôn mặt.
    - **Nâng cao chất lượng giọng nói** giúp giọng nói trong video rõ ràng hơn.
    - **Tóm tắt bằng AI** tạo bản tóm tắt và các chủ đề chính từ âm thanh trong video.
2. Nhấn **Tiếp theo**, sau đó thêm các tệp vào bất kỳ không gian làm việc nào bạn sở hữu hoặc có quyền chỉnh sửa, hoặc bỏ qua bước này.
3. Nhấn **Tải lên**. Nếu ứng dụng yêu cầu bạn chuyển mạng, hãy kết nối với mạng Wi-Fi có thể truy cập Avatour hoặc sử dụng dữ liệu di động.
4. Ứng dụng sẽ sao chép từng tệp từ camera vào điện thoại của bạn, sau đó tải lên. Hãy giữ ứng dụng mở cho đến khi xuất hiện dấu tích trên từng tệp.
 
![Avatour Camera Control App - Thư viện Insta360 và tải lên](https://res.cloudinary.com/avatour/image/upload/v1798818819/avatour-screenshot-mobile-app-insta360-gallery-and-upload_k9dghf.png) *Từ trái sang: chọn tệp trong Thư viện, các tùy chọn xử lý, thêm tệp vào không gian làm việc và tệp đang được sao chép từ máy ảnh trước khi tải lên*
 
> **Lưu ý:** Sau khi tải lên thành công, bản sao trên điện thoại của bạn sẽ tự động bị xóa. Bản gốc vẫn được lưu trên thẻ SD của Insta360 cho đến khi bạn xóa nó.
 
> **Quan trọng:** Các tệp 360° có thể rất lớn, vì vậy hãy sử dụng kết nối WiFi ổn định. Việc tải lên qua LTE hoặc 5G có thể làm cạn kiệt gói dữ liệu của bạn.
 
> **Lưu ý:** Các tệp Insta360 (.insv và .insp) được ghép nối trên đám mây và xuất ra ở độ phân giải cao nhất. Sau đó, bạn có thể tìm thấy chúng trong mục **Tài sản** trên Bảng điều khiển web (xem phần 4.2.2).

## 6. Lời khuyên về các phương pháp hay nhất {#best-practice-advice}

### 6.1 Những lần sử dụng đầu tiên (không chính thức) và làm quen

Để bắt đầu sử dụng và làm quen với Avatour Web Console và Avatour Turnkey Kit, chúng tôi khuyên bạn nên thực hiện các bước sau:

1. Mang bộ kit về nhà và thử nghiệm cùng gia đình và bạn bè bằng kết nối internet tại nhà.
2. Mang bộ sản phẩm đến văn phòng và kết nối với mạng công ty (có thể phát sinh các vấn đề liên quan đến công ty, ví dụ như tường lửa công ty – nhưng từ bước 1, bạn đã biết rằng Avatour hoạt động tốt và đây là vấn đề mà đội ngũ CNTT của bạn cần giải quyết với sự hỗ trợ từ Avatour).
3. Bắt đầu sử dụng Avatour tại chỗ (ngoài văn phòng) tại địa điểm họp mà những người tham gia từ xa thường phải di chuyển đến. Có thể sẽ phát sinh thêm các vấn đề liên quan đến kết nối. Avatour sẽ hỗ trợ phối hợp cùng đội ngũ CNTT của bạn.
4. Bắt đầu sử dụng với những người tham gia từ xa cả trong và ngoài công ty.

### 6.2 Trước khi tổ chức cuộc họp trực tiếp bằng video 360°

- Chúng tôi khuyến nghị thực hiện một chuyến tham quan video 360° được ghi lại trước bất kỳ chuyến tham quan trực tiếp nào nếu thời gian cho phép, vì ba lý do sau: (1) Có giải pháp dự phòng cho buổi tham quan trực tiếp, (2) có tài liệu để lưu trữ và xem lại sau này (bên cạnh bản ghi lại buổi tham quan trực tiếp) và (3) bắt đầu xây dựng thư viện video 360° của tất cả các địa điểm của quý vị, điều này có thể hữu ích cho nhiều trường hợp sử dụng. 
- Tất cả các thành phần của bộ thiết bị phải được sạc ít nhất 90 phút trước cuộc họp trực tiếp. Chúng tôi khuyến nghị nên để tất cả các thiết bị sạc liên tục khi không sử dụng. Như vậy, tất cả các thiết bị sẽ luôn sẵn sàng, kể cả cho các cuộc họp đột xuất không theo kế hoạch.
- Lắp ráp đầy đủ bộ thiết bị (1. chân đế tripod + 2. pin Ulanzi / gậy kéo dài Telesin + 3. camera 360°).
- Xác nhận đã tạo Workspace để tổ chức cuộc họp trực tiếp và bao gồm tất cả các tài nguyên liên quan.
- Mời tất cả người tham gia vào cuộc họp thông qua Không gian làm việc của bạn. Thao tác này sẽ tạo lời mời trên lịch của tất cả người tham gia và bao gồm liên kết mời tham gia cuộc họp.
- Ghép nối và kết nối tai nghe Bluetooth hoặc loa mà bạn dự định sử dụng cho chuyến tham quan với camera.
- Tất cả người dùng điện thoại thông minh tại hiện trường nên kết nối từ một mạng khác với mạng của camera. Điều này sẽ giảm tải cho băng thông mạng của camera.
- Nếu bạn là người điều khiển camera một mình, hãy mang theo một chiếc điện thoại thông minh phòng trường hợp bạn muốn chia sẻ màn hình điện thoại và hiển thị các chi tiết nhỏ.
- Xác nhận camera 360° có thể kết nối với mạng WiFi cục bộ của bạn.
- Trước khi bắt đầu cuộc họp Avatour, hãy lên kế hoạch lộ trình di chuyển trong cơ sở. Thực hiện một cuộc họp Avatour thử nghiệm với máy quay và kiểm tra xem tất cả các khu vực đều có tốc độ bit trên 1 Mbps. Thông tin này có thể xem trực tiếp trên màn hình máy quay, hoặc đối với người tham gia từ xa, hãy vào phần Cài đặt và kích hoạt tùy chọn “Hiển thị tốc độ bit”.
- Nếu phát hiện một số khu vực có băng thông thấp hoặc không có băng thông, tốt nhất bạn nên chụp ảnh hoặc quay video. Những nội dung này sau đó có thể được trình chiếu trong cuộc họp để người tham gia từ xa xem xét. Bạn có thể tham khảo hướng dẫn ở trên giải thích về tính năng “Quick Capture” để ghi hình ngoại tuyến và tải lên video/hình ảnh.
- Nếu có người tham gia từ xa tham gia cuộc họp mà trước đây chưa từng sử dụng Avatour, hãy cung cấp cho họ một bản tóm tắt ngắn gọn về nền tảng này, các tính năng của nó (video trực tiếp 360 độ, tài nguyên, ảnh chụp nhanh, chú thích, tính năng Spotlight) và các công cụ hỗ trợ cuộc họp.
- Bạn có thể bắt đầu bằng một giải pháp hội nghị video khác (ví dụ: Teams, Zoom, Google Meet), nhưng trước khi chuyển sang Avatour, hãy đóng hoàn toàn ứng dụng hội nghị video kia. Trong một số trường hợp, các ứng dụng khác này sẽ ưu tiên sử dụng micrô/loa/webcam của thiết bị, dẫn đến việc các thiết bị này bị vô hiệu hóa khi sử dụng Avatour. Ngoài ra, KHÔNG nên chạy Avatour VÀ một ứng dụng hội nghị video khác cùng lúc vì điều này sẽ làm giảm băng thông khả dụng.
- Nếu bạn dự định sử dụng camera 360° trong môi trường có nhiệt độ cao, nên sử dụng mô-đun làm mát (chỉ dành cho Pilot Pano). Điều này sẽ giúp giảm nguy cơ camera quá nhiệt và tự động tắt nguồn.

### 6.3 Khi vận hành camera tại hiện trường cho cuộc họp trực tiếp bằng video 360°

- Khi vận hành camera, hãy đảm bảo rằng bạn **đi chậm** và **thường xuyên dừng lại để đặt camera xuống chân máy**. Điều này giúp (1) cải thiện chất lượng video vì bạn tạo ra ít dữ liệu video hơn do không di chuyển máy ảnh một cách không cần thiết và (2) giảm thiểu thời gian gián đoạn video tiềm ẩn khi kết nối mạng của máy ảnh chuyển đổi giữa các điểm truy cập Wi-Fi (AP).
- Giữ camera trước mặt và cao hơn tầm mắt. Điều này giúp tất cả người tham gia từ xa có thể nhìn thấy phần lớn khu vực xung quanh bạn.
- Trong trường hợp cần giữ camera ổn định, hãy sử dụng chân máy và điều chỉnh camera lên độ cao phù hợp, tốt nhất là ngang tầm mắt.
- Luôn kết nối camera với mạng WiFi cục bộ khi có thể. Đối với các khu vực không có kết nối WiFi, hãy sử dụng điểm phát sóng được cung cấp hoặc của riêng bạn. Luôn tắt điểm phát sóng khi không sử dụng trong nhà, vì nếu không, camera 360° có thể kết nối với điểm phát sóng này – điều mà chúng ta không mong muốn trong nhà. Luôn đặt điểm phát sóng trong đường thẳng trực tiếp với camera 360°, ví dụ: không nên để điểm phát sóng trong túi sau quần vì cơ thể bạn sẽ cản trở tín hiệu.
- Khi tốc độ truyền dữ liệu của camera bắt đầu giảm xuống dưới 2 Mbps, hãy đi chậm lại hoặc dừng hẳn cho đến khi tín hiệu ổn định trở lại. Tình trạng này thường xảy ra khi bạn chuyển từ điểm truy cập Wi-Fi này sang điểm truy cập khác. 
- Nếu bạn biết kết nối và chất lượng video sẽ bị gián đoạn khi di chuyển đến một vị trí cụ thể (Ví dụ: di chuyển từ khu vực sản xuất trong nhà sang khu vực ngoài trời), hãy thông báo trước cho những người tham gia từ xa.
- Nếu cần trình chiếu nội dung có chi tiết cao hoặc chữ viết nhỏ, bạn có thể tiến lại rất gần bằng camera 360° và cũng có thể sử dụng điện thoại thông minh của chính mình hoặc của một người tham gia tại hiện trường để tham gia cuộc họp và chia sẻ camera (mặt sau) của điện thoại đó.
- Nếu có thể, chúng tôi khuyến nghị nên có thêm một người tại hiện trường để hỗ trợ việc chia sẻ camera điện thoại thông minh như đã mô tả ở trên, vì điều này thường rất hữu ích và cần thiết.
- Tốt nhất, người dùng điện thoại thông minh tại hiện trường nên tham gia cuộc họp (1) ở chế độ tại hiện trường và (2) trên mạng khác với mạng mà camera đang sử dụng để không chiếm dụng băng thông tải lên quan trọng của camera 360°.
- Tất cả người tham gia tại hiện trường tham gia qua điện thoại thông minh nên được tắt tiếng, trừ khi đang phát biểu.

### 6.4 Khi vận hành camera tại hiện trường để quay nhanh (quay video 360° ngoại tuyến)

- Các lời khuyên không liên quan đến kết nối nêu trên nói chung cũng áp dụng cho việc quay ngoại tuyến (ví dụ: di chuyển chậm rãi).
- Luôn sử dụng tai nghe Bluetooth ngoài.
- Kiểm tra xem GPS có hoạt động không khi cần thiết.
- Dự đoán những gì người xem muốn thấy, ví dụ: các chi tiết, hãy đưa camera 360° lại rất gần và chờ một lúc.
- Đặt camera xuống và hướng vào những thứ bạn muốn làm nổi bật. Nếu bạn đặt Direction Lock thành No, bạn thậm chí có thể hướng camera 360° vào một vật thể nào đó (ví dụ: sử dụng ống kính phía trước).  
- Nếu bạn quay phim để tạo báo cáo do AI tạo ra, hãy xem phần tiếp theo.
- Quay phim bằng Insta360? Sử dụng Avatour Camera Control App để quay và tải lên (xem phần 5.4.3 và 5.4.4).

### 6.5 Cách đạt được kết quả tốt nhất từ báo cáo AI {#ai-best-practice}

Hãy xác định mục tiêu cuối cùng: báo cáo của bạn. Hãy coi quá trình đi kiểm tra của bạn như một lời nhắc gồm âm thanh và video – càng rõ ràng và có cấu trúc tốt, AI càng có thể tạo ra **báo cáo tài sản** (tóm tắt điều hành, tóm tắt theo vị trí, ghi chú, chủ đề, bản ghi âm) và, nếu bạn sử dụng mẫu kiểm tra, **báo cáo không gian làm việc** của bạn càng tốt.

**Trước khi thực hiện quá trình đi kiểm tra**

- Luôn sử dụng thiết bị âm thanh Bluetooth bên ngoài – tín hiệu âm thanh rõ ràng là yếu tố quan trọng đối với quá trình xử lý của AI.
- Lập kế hoạch lộ trình bạn muốn đi.
- Nếu bạn muốn có báo cáo không gian làm việc, hãy tải lên **mẫu kiểm tra** của bạn (trong phần Tài khoản) và chọn nó làm **Mẫu báo cáo** trong cài đặt Không gian làm việc. Hãy làm quen với các phần và câu hỏi trong mẫu đó.

**Trong quá trình đi kiểm tra**

- Nêu thông tin chung (ví dụ: tên địa điểm, diện tích địa điểm, ngày kiểm tra) ngay từ đầu quá trình đi kiểm tra.
- Đặt tên cho từng khu vực tại công trường (ví dụ: phòng, khu vực, tầng) khi bạn bước vào và thông báo khi rời khỏi. Thăm từng khu vực lần lượt. Nếu bạn quay lại một khu vực sau đó, hãy nói rằng bạn đã quay lại khu vực đó – nếu không, AI có thể gán các nhận xét của bạn vào khu vực sai.
- Bình luận về các vật thể khi bạn đang ở đúng khu vực và khi chúng nằm trong tầm nhìn, để các bình luận của bạn được gắn với thời điểm chính xác trên dòng thời gian – và, nếu AI có thể phát hiện vật thể đó, thậm chí tại vị trí chính xác trong video.
- Mô tả các vấn đề và hành động cần thực hiện một cách rõ ràng. Trí tuệ nhân tạo (AI) sẽ phát hiện các đề cập này và tạo ra **Ghi chú do AI tạo ra (Bằng chứng lời nói ngầm)** từ đó.
- Nêu tên đối tượng cụ thể mà bạn đang bình luận khi nó đang hiển thị trên màn hình – AI sẽ sử dụng thông tin này để định vị ghi chú tại đối tượng đó trong video.
- Để đảm bảo ghi chú được tạo tại một điểm cụ thể, hãy sử dụng lệnh thoại (“tạo ghi chú”, “ghi chú” hoặc “chèn ghi chú”) để tạo **Ghi chú bằng lệnh thoại**.
- Nếu bạn sử dụng mẫu kiểm tra, hãy tham khảo các phần và câu hỏi trong mẫu đó và sử dụng cùng thuật ngữ, để AI có thể khớp các nhận xét của bạn với chúng.
- Không thể thực hiện đo lường trực tiếp từ video: hãy đo bằng thiết bị phù hợp và đọc to các giá trị, bao gồm cả đơn vị.
- Nói to và rõ ràng, dừng lại một chút giữa các mục và tránh nói chuyện riêng – mọi lời nói đều được ghi lại trong bản chép lời.

**Sau khi hoàn tất quá trình kiểm tra**

- Khi tải lên từ Thư viện (trên Pano X V2 hoặc trong Avatour Camera Control App), hãy chọn **Tóm tắt bằng AI** và **Nâng cao chất lượng giọng nói**.
- Phê duyệt các Ghi chú do AI tạo ra trong **Bảng điều khiển Workspace**, sau đó sắp xếp vị trí và hoàn thiện chúng cùng với các Ghi chú Lệnh Giọng nói của bạn.
- Kiểm tra các bản tóm tắt và báo cáo không gian làm việc, đồng thời chỉnh sửa nếu cần thiết. Các kết quả do AI tạo ra chỉ là bản nháp để bạn xem xét.

Bạn càng hỗ trợ AI nhiều trong quá trình hướng dẫn, báo cáo cuối cùng của bạn sẽ càng ít cần chỉnh sửa.



