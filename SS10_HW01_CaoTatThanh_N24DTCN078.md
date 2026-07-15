Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa
1. Đáp án lựa chọn
Chọn phương án B.

Phương án B là phương án tối ưu nhất:

Khởi tạo workspace trong Antigravity version 1.23+, index toàn bộ thư mục Guai-api.
Sử dụng prompt:
"Act as a System Analyst. Đọc toàn bộ luồng xử lý từ API endpoint /api/v1/checkout,
đi qua các service và filter bảo mật. Hãy tổng hợp logic nghiệp vụ thành một bản đặc tả Use Case
(SRS format) bao gồm: Pre-conditions, Main flow, và Exceptions."
2. Lý do chọn phương án B
Phương án B phù hợp nhất vì bài toán không chỉ yêu cầu giải thích một đoạn code đơn lẻ, mà yêu cầu phân tích toàn bộ luồng nghiệp vụ Checkout Flow trong một dự án có mã nguồn lớn.

2.1. Phù hợp với bản chất của bài toán tài liệu hóa SRS
Checkout Flow thường không nằm trong một file duy nhất. Logic này có thể trải dài qua nhiều tầng:

Controller: tiếp nhận request từ endpoint /api/v1/checkout.
Service: xử lý nghiệp vụ đặt hàng, tính tiền, áp dụng voucher, kiểm tra tồn kho.
Repository: truy vấn database, lưu đơn hàng, cập nhật trạng thái.
JWT Security Filter: xác thực JWT, lấy thông tin người dùng hiện tại.
Exception Handler: xử lý lỗi phát sinh trong quá trình checkout.
Vì vậy, để viết tài liệu SRS chính xác, AI cần nhìn được toàn bộ mối liên kết giữa các file, không chỉ từng đoạn code riêng lẻ.

2.2. Antigravity có lợi thế khi xử lý mã nguồn lớn
Antigravity phù hợp vì có khả năng:

Mở workspace toàn bộ dự án.
Index toàn bộ thư mục Guai-api.
Tìm quan hệ giữa các class, method, API endpoint và dependency.
Theo dõi luồng xử lý từ Controller sang Service, Repository và Security Filter.
Giảm rủi ro bỏ sót logic nằm ở file khác.
Điều này rất quan trọng khi phân tích nghiệp vụ từ mã nguồn lớn, vì AI cần hiểu bức tranh tổng thể của hệ thống.

2.3. Giảm thất thoát ngữ cảnh
Vấn đề lớn nhất khi phân tích dự án nhiều file là context loss. Nếu chỉ copy từng file hoặc hỏi từng đoạn code nhỏ, AI có thể hiểu đúng từng phần nhưng sai khi tổng hợp toàn bộ luồng.

Phương án B giảm context loss vì:

AI có thể đọc toàn bộ workspace.
AI có thể lần theo endpoint /api/v1/checkout.
AI có thể tìm các method liên quan trong service/repository.
AI có thể hiểu JWT Security Filter ảnh hưởng thế nào đến pre-condition của checkout.
AI có thể tổng hợp thành tài liệu SRS có cấu trúc rõ ràng.
2.4. Prompt của phương án B có vai trò và đầu ra rõ ràng
Prompt trong phương án B yêu cầu AI:

Act as a System Analyst.
Điều này giúp AI phân tích theo góc nhìn nghiệp vụ và tài liệu hóa hệ thống, không chỉ giải thích code như một lập trình viên.

Prompt cũng yêu cầu đầu ra rõ ràng theo SRS format:

Pre-conditions.
Main flow.
Exceptions.
Đây là cấu trúc phù hợp với tài liệu đặc tả Use Case trong SRS.

2.5. Phát huy đúng sức mạnh công cụ học trong Session 10
Session 10 tập trung vào việc dùng AI để phân tích dự án thực tế, đặc biệt là mã nguồn lớn và nhiều tầng. Phương án B phát huy đúng tinh thần đó vì:

Không chỉ yêu cầu AI viết lại hoặc giải thích code.
Không làm việc thủ công từng file.
Tận dụng khả năng index toàn bộ source code.
Chuyển mã nguồn kỹ thuật thành tài liệu nghiệp vụ.
Hỗ trợ người học hiểu được flow thật của hệ thống.
Với tài liệu SRS, điều quan trọng là không chỉ biết code làm gì, mà còn phải mô tả được nghiệp vụ dưới dạng người dùng, điều kiện trước, luồng chính và ngoại lệ.

3. Phân tích lỗ hổng logic và rủi ro của phương án A
Phương án A:

Mở lần lượt từng file code Java trong VSCode.
Bôi đen từng đoạn và dùng Github Copilot Chat yêu cầu:
"Giải thích đoạn code này làm gì để tôi tự tổng hợp lại thành tài liệu SRS."
3.1. Dễ bị mất ngữ cảnh giữa các file
Nhược điểm lớn nhất của phương án A là AI chỉ phân tích từng đoạn code được bôi đen. Nếu người dùng chỉ chọn một phần của Controller hoặc Service, AI sẽ không nắm được toàn bộ luồng checkout.

Ví dụ:

Controller gọi checkoutService.placeOrder().
Service lại gọi inventoryService, paymentService, orderRepository.
JWT Filter xử lý user trước khi request vào Controller.
Nếu chỉ bôi đen từng đoạn riêng lẻ, AI có thể không hiểu quan hệ giữa các thành phần này.

3.2. Phụ thuộc nhiều vào khả năng tổng hợp thủ công của người dùng
Phương án A yêu cầu người dùng tự đọc từng lời giải thích nhỏ rồi tổng hợp thành tài liệu SRS. Điều này tạo ra nhiều rủi ro:

Dễ bỏ sót bước nghiệp vụ.
Dễ hiểu sai thứ tự xử lý.
Dễ nhầm logic chính và logic phụ.
Dễ viết tài liệu không nhất quán giữa các phần.
Nếu người viết chưa hiểu sâu kiến trúc dự án, việc tự tổng hợp có thể dẫn đến tài liệu SRS thiếu chính xác.

3.3. Không tối ưu cho flow nghiệp vụ nhiều tầng
Github Copilot trong VSCode rất hữu ích khi hỗ trợ giải thích hoặc sửa code trong phạm vi file đang mở. Tuy nhiên, bài này cần phân tích flow qua nhiều tầng. Cách bôi đen từng đoạn phù hợp với debug nhỏ, nhưng không tối ưu cho việc dựng tài liệu nghiệp vụ hoàn chỉnh.

3.4. Có nguy cơ tài liệu hóa theo code fragment thay vì use case
Nếu AI chỉ giải thích từng đoạn code, kết quả thường là mô tả kỹ thuật kiểu:

Hàm này gọi repository để lưu order.
Hàm này kiểm tra token.
Hàm này trả về response.
Trong khi tài liệu SRS cần mô tả theo nghiệp vụ:

Người dùng đã đăng nhập.
Hệ thống kiểm tra giỏ hàng.
Hệ thống xác thực tồn kho.
Hệ thống tạo đơn hàng.
Hệ thống xử lý thanh toán.
Hệ thống trả kết quả checkout.
Vì vậy, phương án A dễ tạo ra tài liệu thiên về code, chưa đúng chuẩn đặc tả nghiệp vụ.

4. Phân tích lỗ hổng logic và rủi ro của phương án C
Phương án C:

Copy thủ công nội dung của 5 file code Java liên quan,
dán vào giao diện web ChatGPT/Gemini và yêu cầu:
"Dựa vào các đoạn code Java này, hãy viết cho tôi tài liệu SRS phần thanh toán."
4.1. Rủi ro thất thoát ngữ cảnh rất cao
Phương án C có rủi ro context loss lớn vì người dùng phải tự quyết định 5 file nào là liên quan. Nếu chọn thiếu file, AI sẽ phân tích thiếu.

Ví dụ có thể bỏ sót:

JWT Security Filter.
Global Exception Handler.
DTO request/response.
Repository query.
Payment service.
Inventory service.
Config bảo mật.
Validation annotation trong request class.
Khi thiếu một file quan trọng, AI có thể suy đoán thay vì phân tích chính xác.

4.2. Copy thủ công dễ gây thiếu hoặc sai code
Khi copy code thủ công, có thể phát sinh lỗi:

Copy thiếu import.
Copy thiếu annotation.
Copy thiếu method liên quan.
Copy thiếu class cha hoặc interface.
Dán nhầm phiên bản code cũ.
Vượt giới hạn context của chatbot web.
AI không biết cấu trúc thư mục thật của dự án.
Những lỗi này khiến kết quả tài liệu SRS không còn đáng tin cậy.

4.3. Không thể tự lần theo dependency
Trong giao diện web ChatGPT/Gemini, nếu chỉ dán 5 file, AI không thể tự mở thêm file khác trong dự án. Nếu trong code có lời gọi:

paymentService.processPayment()
inventoryService.reserveStock()
jwtService.extractUserId()
nhưng người dùng không dán các class tương ứng, AI không thể biết logic bên trong các hàm đó.

Điều này làm tài liệu dễ bị mô tả thiếu hoặc mô tả theo giả định.

4.4. Dễ lẫn giữa phân tích thật và suy đoán
Khi thiếu context, AI thường phải suy luận dựa trên tên hàm. Ví dụ thấy hàm validateCheckout() thì có thể đoán rằng hàm này kiểm tra giỏ hàng, tồn kho hoặc voucher. Tuy nhiên, nếu không có code thật, AI không thể xác nhận.

Trong tài liệu SRS, việc suy đoán nghiệp vụ là rất nguy hiểm vì có thể tạo ra yêu cầu sai so với hệ thống thực tế.

4.5. Không phù hợp với yêu cầu phân tích dự án lớn
Phương án C có thể dùng tạm khi dự án nhỏ hoặc chỉ cần phân tích vài file độc lập. Nhưng với Guai-api, logic checkout trải dài qua nhiều tầng, nên copy thủ công không phải chiến lược tối ưu.

5. So sánh tổng quan ba phương án
Tiêu chí	Phương án A: VSCode + Copilot từng đoạn	Phương án B: Antigravity index workspace	Phương án C: Copy 5 file vào ChatGPT/Gemini
Khả năng hiểu toàn bộ dự án	Trung bình thấp	Cao	Trung bình thấp
Nguy cơ context loss	Cao	Thấp hơn	Rất cao
Phù hợp với mã nguồn lớn	Không tối ưu	Rất phù hợp	Không tối ưu
Tự lần theo Controller-Service-Repository	Hạn chế	Tốt	Hạn chế
Tự phân tích JWT Security Filter	Dễ bỏ sót	Có thể phân tích trong workspace	Dễ thiếu file
Phù hợp để viết SRS	Trung bình	Cao	Trung bình thấp
Mức độ thủ công	Cao	Thấp hơn	Cao
Rủi ro AI suy đoán	Trung bình cao	Thấp hơn	Cao
6. Kết luận
Phương án tối ưu nhất là phương án B vì bài toán yêu cầu phân tích một flow nghiệp vụ lớn, không nằm trong một file duy nhất. Antigravity có lợi thế khi index toàn bộ workspace, giúp AI đọc được quan hệ giữa Controller, Service, Repository và JWT Security Filter.

Phương án A phù hợp khi cần giải thích từng đoạn code nhỏ, nhưng dễ mất ngữ cảnh khi tổng hợp thành SRS. Phương án C có thể tiện trong trường hợp nhanh, nhưng rủi ro rất cao vì copy thủ công dễ thiếu file và khiến AI phải suy đoán.

Vì vậy, khi cần viết đặc tả logic Checkout Flow cho tài liệu SRS từ một dự án có mã nguồn lớn, nên chọn phương án B để giảm thất thoát ngữ cảnh và tạo tài liệu nghiệp vụ chính xác hơn.