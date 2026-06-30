# Session 10 - Bài 1: Phân tích và lựa chọn chiến lược tài liệu hóa

## Đáp án được chọn

Em chọn **phương án B**:

> Khởi tạo workspace trong Antigravity version 1.23 trở lên, index toàn bộ thư mục Guai-api và yêu cầu AI đóng vai System Analyst để đọc toàn bộ luồng xử lý từ endpoint `/api/v1/checkout`, đi qua service, repository và filter bảo mật, sau đó tổng hợp thành đặc tả Use Case theo định dạng SRS.

## Lý do chọn phương án B

- Phương án B phù hợp nhất với mục tiêu của Session 10 vì Antigravity phát huy sức mạnh khi làm việc trên toàn bộ workspace, không chỉ trên một đoạn code rời rạc.
- Luồng thanh toán không nằm trong một file duy nhất mà trải qua nhiều lớp như Controller, Service, Repository và JWT Security Filter. Việc index toàn bộ dự án giúp AI lần theo quan hệ giữa các file, class, method và dependency.
- Prompt của phương án B có vai trò rõ ràng là **System Analyst**, nên đầu ra không chỉ là giải thích code mà được chuyển hóa thành tài liệu nghiệp vụ theo chuẩn SRS.
- Prompt xác định rõ phạm vi cần phân tích là endpoint `/api/v1/checkout`, giúp AI tập trung vào luồng thanh toán thay vì phân tích lan man toàn bộ hệ thống.
- Prompt yêu cầu định dạng đầu ra gồm Pre-conditions, Main flow và Exceptions. Đây là cấu trúc phù hợp để đưa trực tiếp vào tài liệu SRS.
- Antigravity có khả năng đọc ngữ cảnh xuyên file nên giảm rủi ro bỏ sót logic ẩn, ví dụ xác thực JWT ở filter, kiểm tra quyền người dùng, kiểm tra giỏ hàng, tồn kho, tạo đơn hàng hoặc cập nhật trạng thái thanh toán.
- Cách làm này tiết kiệm thời gian tổng hợp thủ công vì AI vừa đọc code, vừa nối các điểm nghiệp vụ thành một luồng hoàn chỉnh.

## Phân tích phương án A bị loại

- Phương án A chỉ bôi đen từng đoạn code trong VSCode rồi hỏi Copilot Chat, nên AI chỉ nhìn thấy phần code đang được chọn tại thời điểm đó.
- Khi phân tích từng file riêng lẻ, ngữ cảnh nghiệp vụ dễ bị đứt đoạn. Ví dụ Controller chỉ gọi Service, nhưng điều kiện kiểm tra tồn kho lại nằm ở Service, còn xác thực người dùng nằm ở JWT Filter.
- Người làm bài phải tự tổng hợp lại toàn bộ luồng từ nhiều câu trả lời nhỏ. Quá trình tổng hợp thủ công này dễ gây thiếu bước, lặp ý hoặc hiểu sai thứ tự xử lý.
- Copilot có thể giải thích tốt một đoạn code, nhưng không tối ưu bằng Antigravity khi nhiệm vụ yêu cầu truy vết luồng nghiệp vụ xuyên nhiều file.
- Rủi ro context loss cao vì mỗi lần hỏi chỉ có một phần code, AI không chắc chắn được quan hệ giữa các class nếu không có toàn bộ workspace.
- Đầu ra của phương án A thường giống giải thích kỹ thuật hơn là đặc tả SRS. Vì vậy vẫn cần nhiều công sức để chuyển đổi thành Pre-conditions, Main flow và Exceptions.

## Phân tích phương án C bị loại

- Phương án C yêu cầu copy thủ công nội dung 5 file Java rồi dán vào ChatGPT hoặc Gemini. Cách này có thể vượt giới hạn ngữ cảnh nếu file dài hoặc có nhiều dependency liên quan.
- Khi copy thủ công, người dùng có thể bỏ sót import, annotation, config bảo mật, DTO, exception handler hoặc repository query. Những phần tưởng như phụ lại có thể ảnh hưởng trực tiếp đến logic nghiệp vụ.
- AI web không có khả năng tự truy vết sang các file chưa được dán. Nếu thiếu Security Filter hoặc class liên quan, tài liệu SRS sinh ra có thể sai hoặc thiếu điều kiện xác thực.
- Việc dán nhiều file dài dễ làm AI tập trung vào phần code gần cuối hoặc phần nổi bật hơn, dẫn tới thất thoát ngữ cảnh ở các đoạn đầu.
- Rủi ro hallucination cao hơn vì AI có thể tự suy đoán các bước thanh toán chưa chắc tồn tại trong code thật.
- Cách làm này khó lặp lại và khó kiểm chứng. Nếu sau này code thay đổi, người dùng phải copy lại toàn bộ thủ công.

## Kết luận

Phương án B là tối ưu nhất vì đúng với bản chất công việc: phân tích một luồng nghiệp vụ phức tạp nằm rải rác trong dự án lớn. Antigravity giúp giữ ngữ cảnh toàn cục, truy vết xuyên file và chuyển hóa code thành đặc tả SRS có cấu trúc rõ ràng. Hai phương án còn lại đều có rủi ro lớn về thất thoát ngữ cảnh, thiếu liên kết giữa các lớp và làm tăng khả năng sinh tài liệu không phản ánh đúng hệ thống thật.
