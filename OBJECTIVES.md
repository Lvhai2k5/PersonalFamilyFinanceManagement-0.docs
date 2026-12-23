# FinanceManagement — Mục tiêu đề tài

> Các số mục trong ngoặc (ví dụ "mục 3.4") trỏ tới [BUSINESS-REQUIREMENTS.md](BUSINESS-REQUIREMENTS.md).

**Tên đề tài**: Xây dựng ứng dụng hỗ trợ quản lý tài chính cá nhân và gia đình (FinanceManagement).

## 1. Mục tiêu chung
Xây dựng hệ thống gồm Backend (Spring Boot), ứng dụng Mobile (Flutter) và ứng dụng Web (React) giúp các thành viên trong một gia đình cùng ghi nhận, theo dõi và kiểm soát thu chi một cách minh bạch, có phân quyền và có cảnh báo kịp thời, thay cho việc ghi chép rời rạc (sổ tay, tin nhắn, bảng tính).

## 2. Mục tiêu cụ thể

Đề tài đặt ra sáu mục tiêu cụ thể.
- Thứ nhất, về tài khoản và gia đình: người dùng đăng ký bằng tên đăng nhập, mật khẩu và thông tin cá nhân, chỉ tài khoản đang hoạt động mới đăng nhập được, và có thể tự đổi mật khẩu. Người tạo gia đình tự động trở thành chủ hộ, mỗi gia đình luôn có đúng một chủ hộ. Chủ hộ thêm hoặc xóa thành viên, đổi vai trò và cấp quyền cho từng người: quyền đọc để xem danh mục và giao dịch, quyền ghi để tạo giao dịch, quyền chấp thuận để duyệt giao dịch và mở khóa danh mục. Mặc định chỉ chủ hộ có quyền chấp thuận, chủ hộ có thể chia sẻ quyền này cho một thành viên tin cậy.
- Thứ hai, về danh mục tài chính: chủ hộ chia tiền của gia đình thành các danh mục (ví dụ Ăn uống, Học phí), mỗi danh mục có số dư ban đầu và bắt buộc phải đặt đủ ba ngưỡng. Ngưỡng cảnh báo: khi số tiền đã chi của cả danh mục chạm mức này, hệ thống thông báo tới toàn bộ thành viên nhưng không khóa. Ngưỡng khẩn cấp: khi chạm mức này, hệ thống thông báo và tự khóa danh mục; danh mục bị khóa vẫn xem được nhưng không tạo được giao dịch mới, chủ hộ hoặc thành viên có quyền chấp thuận có thể mở khóa, còn việc nâng hay sửa ngưỡng chỉ chủ hộ làm được. Ngưỡng duyệt: xét trên từng giao dịch riêng lẻ để quyết định giao dịch có cần duyệt hay không.
- Thứ ba, về giao dịch thu chi: thành viên có quyền ghi tạo giao dịch thu hoặc chi với số tiền lớn hơn 0 trong danh mục đang hoạt động. Giao dịch có số tiền nhỏ hơn ngưỡng duyệt được tự động duyệt (Approve); từ ngưỡng duyệt trở lên phải đi qua các bước Draft, Pend, Review rồi Approve hoặc Reject. Người duyệt là chủ hộ hoặc thành viên có quyền chấp thuận, kể cả giao dịch do chính mình tạo. Giao dịch bị Reject là kết thúc, muốn gửi lại phải tạo giao dịch mới. Số dư danh mục bằng số dư ban đầu cộng tổng thu trừ tổng chi, chỉ tính các giao dịch đã được duyệt.
- Thứ tư, về nhập giao dịch nhanh: người dùng có thể tạo giao dịch bằng bốn hình thức gồm Manual (nhập tay), OCR (đọc từ ảnh hóa đơn), Voice (đọc từ giọng nói) và ScanAI (quét bằng AI). Với ba hình thức sau, hệ thống tự điền sẵn thông tin vào màn hình xác nhận để người dùng xem lại, chỉnh sửa rồi mới tạo giao dịch; dữ liệu gốc (ảnh, âm thanh) được lưu kèm để đối chiếu. Giao dịch tạo ra vẫn đi theo đúng quy tắc duyệt ở mục tiêu thứ ba.
- Thứ năm, về thông báo và hỗ trợ: hệ thống đẩy thông báo cảnh báo hoặc khẩn cấp tới toàn bộ thành viên gia đình khi chi tiêu chạm ngưỡng. Khi gặp sự cố, người dùng gửi phiếu hỗ trợ, phiếu đi qua các trạng thái nháp, đã gửi, đã xem và đã phản hồi; Admin bắt buộc ghi nội dung phản hồi khi trả lời. Người dùng chỉ xem được phiếu của mình, Admin xem được toàn bộ phiếu.
- Thứ sáu, về quản trị và truy vết: Admin khóa hoặc mở khóa tài khoản vi phạm (tài khoản bị khóa không đăng nhập được) và xử lý phiếu hỗ trợ. Mọi hành động quan trọng như đăng ký, đăng nhập, đăng xuất, tạo, sửa, xóa, duyệt, khóa đều được ghi vào nhật ký hoạt động, cả khi thành công lẫn thất bại, kèm mô tả, địa chỉ IP, thời gian và người thực hiện. Nhật ký chỉ ghi thêm, không sửa hay xóa, và Admin tra cứu được toàn bộ để kiểm tra khi cần.

## 3. Đối tượng sử dụng
Gia đình và nhóm nhỏ cần quản lý chung quỹ chi tiêu (vai trò Owner, Member) và quản trị viên hệ thống (Admin) — xem mục 2.

## 4. Phạm vi
Về phạm vi, đề tài thực hiện các chức năng về tài khoản, gia đình, danh mục và ngưỡng, giao dịch, hỗ trợ và nhật ký trên cả Mobile và Web, cùng Backend cung cấp REST API. Các nghiệp vụ nằm trong tài liệu SRS như đăng nhập Google, quên mật khẩu bằng OTP, báo cáo thống kê và sửa hồ sơ chưa thuộc phạm vi hiện tại.

## 5. Kết quả mong đợi
Sản phẩm chạy được trọn vẹn các luồng của Admin, Owner và Member (mục 4): tạo gia đình → cấu hình danh mục và ngưỡng → nhập/duyệt giao dịch → nhận cảnh báo/khóa danh mục → gửi và xử lý phiếu hỗ trợ, với đầy đủ nhật ký hoạt động.

## 6. Diễn giải mục tiêu theo luồng nghiệp vụ

Đề tài hướng tới việc giúp một gia đình cùng quản lý khoản tiền chung một cách rõ ràng, có người chịu trách nhiệm và có cảnh báo kịp thời, thay cho việc ghi chép rời rạc mỗi người một nơi.

**Bắt đầu từ tài khoản và gia đình.** Mỗi người dùng đăng ký một tài khoản, đăng nhập và có thể đổi mật khẩu khi cần. Người đầu tiên tạo gia đình sẽ trở thành **Owner (chủ hộ)**, có toàn quyền trong gia đình đó. Owner thêm hoặc xóa các thành viên khác với vai trò **Member** và quyết định quyền của từng người: chỉ được xem (Read), được tạo giao dịch (Write), hoặc được duyệt giao dịch (Approval). Mặc định chỉ Owner có quyền duyệt; Owner có thể chia sẻ quyền này cho một Member đáng tin cậy.

**Chia tiền thành các danh mục có ngưỡng kiểm soát.** Owner chia tiền của gia đình thành các danh mục tài chính, ví dụ "Ăn uống" hay "Học phí". Mỗi danh mục có số dư ban đầu và ba ngưỡng bắt buộc phải đặt. Ngưỡng cảnh báo được xét trên số tiền đã chi của cả danh mục: khi chạm mức này, hệ thống gửi thông báo tới toàn bộ thành viên để mọi người biết mà tiết chế. Ngưỡng khẩn cấp cũng xét trên cả danh mục, nhưng khi chạm mức này hệ thống vừa thông báo vừa tự khóa danh mục; danh mục bị khóa vẫn xem được nhưng không tạo được giao dịch mới, Owner hoặc Member có quyền duyệt có thể mở khóa lại, còn việc nâng hay sửa ngưỡng chỉ Owner làm được. Ngưỡng duyệt áp dụng cho từng giao dịch riêng lẻ và quyết định giao dịch đó có cần ai duyệt hay không.

**Ghi nhận và duyệt giao dịch.** Thành viên có quyền Write ghi lại các khoản thu hoặc chi trong danh mục đang hoạt động. Nếu số tiền của giao dịch **nhỏ hơn ngưỡng duyệt**, giao dịch được duyệt tự động và tính vào số dư ngay. Nếu **từ ngưỡng duyệt trở lên**, giao dịch đi qua các bước Nháp, Chờ duyệt, Đang xem xét rồi được người có quyền duyệt chấp nhận hoặc từ chối. Chỉ giao dịch đã được duyệt mới ảnh hưởng đến số dư và số tiền đã chi; giao dịch bị từ chối không được tính, và muốn gửi lại thì tạo giao dịch mới. Người có quyền duyệt cũng được duyệt giao dịch do chính mình tạo.

**Nhập giao dịch nhanh.** Để đỡ phải gõ tay, người dùng có thể tạo giao dịch bằng bốn hình thức: nhập thủ công (Manual), chụp hóa đơn (OCR), nói bằng giọng nói (Voice) hoặc quét bằng AI (ScanAI). Với ba hình thức sau, hệ thống tự điền sẵn thông tin, người dùng chỉ cần xem lại, sửa nếu sai rồi xác nhận mới tạo giao dịch.

**Thông báo và hỗ trợ.** Khi chi tiêu chạm ngưỡng cảnh báo hoặc khẩn cấp, thông báo được đẩy tới toàn bộ thành viên trong gia đình. Khi gặp sự cố hoặc có thắc mắc, người dùng gửi một phiếu hỗ trợ; Admin tiếp nhận, xem xét rồi phản hồi.

**Quản trị và truy vết.** Quản trị viên (Admin) khóa hoặc mở khóa các tài khoản vi phạm và xử lý phiếu hỗ trợ. Mọi hành động quan trọng, từ đăng nhập, tạo giao dịch, duyệt giao dịch đến khóa danh mục, đều được ghi vào nhật ký hoạt động. Nhật ký chỉ ghi thêm, không sửa hay xóa, để khi có tranh cãi có thể tra lại ai đã làm gì và vào lúc nào.

## 7. Sơ đồ cây mục tiêu theo chức năng

![Sơ đồ cây mục tiêu theo chức năng](../Document/images/MucTieu_SoDoCay.png)
