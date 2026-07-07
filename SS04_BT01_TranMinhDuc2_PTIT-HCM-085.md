# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế prompt tối ưu hóa mã nguồn)

## 1. Đáp án lựa chọn
**Đáp án: Phương án B**
> "Hãy đóng vai trò là một Java Senior Developer. Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm). Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11. Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

## 2. Phân tích chi tiết tại sao phương án B tối ưu nhất
Phương án B là một Prompt hoàn chỉnh và tối ưu nhất vì nó chứa đầy đủ 5 thành phần quan trọng của một Prompt tiêu chuẩn để định hướng AI:
1. **Vai trò (Role):** "đóng vai trò là một Java Senior Developer". Việc xác định vai trò giúp AI thiết lập phong cách ngôn ngữ chuyên nghiệp và áp dụng các tiêu chuẩn mã hóa (Clean Code, Design Patterns) của một lập trình viên Java có kinh nghiệm.
2. **Mục tiêu (Task/Objective):** "tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp ... thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)". Đưa ra mục tiêu rất rõ ràng để AI biết chính xác kỹ thuật cần sử dụng.
3. **Ngữ cảnh (Context):** "của class DiscountService trên". AI có thể dựa vào mã nguồn và bối cảnh đã cung cấp ở trước để áp dụng chính xác.
4. **Ràng buộc (Constraints):** "Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11". Việc đưa ra các ràng buộc này giúp ngăn ngừa rủi ro AI tự ý thay đổi (hallucinate) làm vỡ nghiệp vụ hoặc sinh ra code sử dụng thư viện/cú pháp không tương thích.
5. **Định dạng (Format):** "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt". AI sẽ xuất ra đúng định dạng mong muốn, thuận tiện cho việc copy-paste mà không bị rườm rà.

## 3. Phân tích lý do loại trừ các phương án còn lại
- **Phương án A ("Tái cấu trúc code Java trên để nó đẹp hơn."):**
  - **Nhược điểm:** Quá chung chung. Từ "đẹp hơn" là một khái niệm cảm tính. AI có thể sẽ áp dụng các cách khác nhau (như gom nhóm bằng toán tử ba ngôi `? :`, hoặc tạo thêm các class design pattern phức tạp) thay vì áp dụng đúng kỹ thuật `guard clauses` mà bạn thực sự muốn. Hơn nữa, thiếu vắng hoàn toàn các ràng buộc dễ khiến AI thay đổi logic hoặc sinh ra đoạn code không thể chạy trên phiên bản Java hiện tại.
- **Phương án C ("Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."):**
  - **Nhược điểm:** Mặc dù chỉ ra được vấn đề (bỏ bớt if-else) nhưng việc bắt buộc sử dụng **Java Stream API** là sai ngữ cảnh nghiêm trọng. Stream API được thiết kế để xử lý các bộ sưu tập dữ liệu (Collections) hoặc mảng (Arrays) theo chuỗi tuần tự. Trong khi đó, bài toán `DiscountService` chỉ đơn thuần là phân nhánh điều kiện trên các giá trị đơn. Việc ép AI dùng Stream API sẽ dẫn đến một giải pháp gượng ép, cực kỳ phức tạp hoặc thậm chí là sinh ra đoạn code sai logic hoàn toàn, đi ngược lại tiêu chí Clean Code.
