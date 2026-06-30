1. **Đáp án chọn : B**
2. **Phân tích lý  do chọn** 	

&#x09;Bảo toàn ngữ cảnh liền mạch (End-to-End Context): Logic thanh toán (Checkout Flow) bản chất là một chuỗi xử lý liên tục. Antigravity khi index toàn bộ thư mục sẽ hiểu được mối quan hệ phụ thuộc (dependencies) giữa các tầng: từ lúc JWT Security Filter chặn request -> chuyển qua Controller-> xử lý tại Service -> và tương tác với DB qua Repository. AI không nhìn code theo từng file rời rạc mà nhìn dưới dạng một đồ thị dòng chảy (Data Flow/Control Flow).

&#x20;	Tận dụng năng lực thiết kế hệ thống của AI: Bằng cách sử dụng Kỹ thuật đặt vai (Act as a System Analyst), bạn kích hoạt vùng tri thức về tài liệu hóa phần mềm của LLM. AI sẽ tự động phân loại đâu là Pre-conditions (điều kiện cần ở Filter), đâu là Main flow (luồng chính ở Service), và đâu là Exceptions (các ngoại lệ trả về từ Controller/Repository) đúng chuẩn cấu trúc SRS mà bạn không cần tự chắp vá.

&#x09;Tiết kiệm thời gian và giảm thiểu sai sót do con người (Human Error): Thay vì phải tự đi tìm xem có bao nhiêu file liên quan, việc index toàn bộ thư mục giúp AI tự truy vết (trace) những file khuất mà chính bạn có thể bỏ sót khi tìm kiếm thủ công.



**3. Lý do không chọn các phương án còn lại** 

&#x09;- Phương án A:  Mất tính toàn cục (Context Loss): Khi bạn bôi đen từng đoạn code và yêu cầu giải thích, Copilot chỉ nhìn thấy phần "cục bộ" đó. Nó không thể biết một biến số được xử lý ở Filter sẽ ảnh hưởng thế nào đến logic điều kiện trong Service

&#x09;		Gánh nặng tổng hợp thuộc về con người: AI chỉ làm nhiệm vụ dịch code thành văn bản xuôi. Bạn sẽ là người phải tự ngồi ghép 4-5 đoạn giải thích rời rạc đó lại thành một luồng xử lý hoàn chỉnh. Nếu bạn hiểu sai mối quan hệ giữa các file, tài liệu SRS sẽ sai dây chuyền.

&#x09;- Phương án C: Dù các mô hình Web UI hiện tại có Context Window rất lớn (từ 128k đến vài triệu tokens), các nghiên cứu AI đều chỉ ra rằng khi nhồi nhét quá nhiều code thô (raw code) từ nhiều file vào một prompt, AI có xu hướng chỉ tập trung vào phần đầu và phần cuối của prompt, bỏ qua các logic bẫy lỗi (Exceptions) nằm ở giữa các file.

&#x09;		Khi bạn copy-paste thủ công, các liên kết logic tự nhiên giữa các file (như các câu lệnh import, cấu trúc thư mục gọi hàm) bị biến thành một file text phẳng, tuyến tính. AI sẽ mất nhiều "năng lượng tính toán" (attention) chỉ để đoán xem hàm A ở file 1 đang gọi đến hàm B nào ở file 2, dẫn đến việc đặc tả Use Case dễ bị mơ hồ hoặc sót các nhánh rẽ nguy hiểm

&#x09;		Việc copy toàn bộ mã nguồn core (nhất là phần liên quan đến JWT Security Filter và Checkout) lên các phiên bản Web UI công cộng (chưa được cấu hình bảo mật doanh nghiệp) là một điểm mù chí mạng về an toàn thông tin, có thể làm lộ kiến trúc bảo mật của dự án



