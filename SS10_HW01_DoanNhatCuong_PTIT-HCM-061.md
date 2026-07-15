# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (Dạng Phân tích)

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

## 2. Phân tích chi tiết lý do chọn Phương án B
Phương án B phát huy tối đa sức mạnh của Antigravity (hoặc các AI agentic IDE hiện đại) nhờ khả năng hiểu ngữ cảnh toàn diện ở cấp độ Workspace:
- **Khả năng Indexing và hiểu toàn bộ Repository**: Antigravity index toàn bộ mã nguồn của dự án `Guai-api`, cho phép nó theo dõi luồng dữ liệu (Data Flow) và luồng điều khiển (Control Flow) đi qua nhiều lớp kiến trúc khác nhau (từ Controller, Service, Repository cho tới Filter bảo mật của Spring Security).
- **Tránh thất thoát ngữ cảnh (Context Loss)**: Thay vì đọc từng file rời rạc, AI trong Antigravity có thể liên kết mối quan hệ giữa JWT Security Filter (kiểm tra token) -> Controller (nhận request) -> Service (xử lý nghiệp vụ thanh toán) -> Repository (lưu DB) để đưa ra bức tranh toàn cảnh chính xác.
- **Đóng vai trò nghiệp vụ (Persona)**: Định hình vai trò "System Analyst" giúp đầu ra có cấu trúc chuẩn SRS (Pre-conditions, Main flow, Exceptions) thay vì chỉ giải thích kỹ thuật khô khan của code.

## 3. Phân tích lý do loại trừ các phương án còn lại
- **Phương án A**: 
  - *Nhược điểm*: Copilot Chat mở từng file sẽ bị giới hạn context-window cục bộ trong file đó. Việc phân tích Checkout Flow yêu cầu sự liên chuỗi logic. Nếu bôi đen từng đoạn độc lập, Copilot sẽ không biết mối liên kết giữa Filter bảo mật và Service xử lý nghiệp vụ, dẫn tới việc giải thích bị rời rạc, thiếu sự liền mạch. Người dùng phải tốn rất nhiều công sức tổng hợp thủ công và dễ sai lệch.
- **Phương án C**:
  - *Nhược điểm*: Việc sao chép thủ công (Copy-paste) dễ dẫn đến thiếu sót các file cấu hình phụ thuộc. Hơn nữa, dán 5 file code Java lớn vào ChatGPT/Gemini web có thể làm tràn cửa sổ ngữ cảnh (context window limit) hoặc làm loãng sự chú ý của AI, dẫn đến tình trạng AI bỏ sót hoặc hiểu sai các logic xử lý ngoại lệ ngầm định trong framework (như Spring Security).
