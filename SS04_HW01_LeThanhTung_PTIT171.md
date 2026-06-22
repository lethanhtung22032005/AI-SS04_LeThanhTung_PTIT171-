Đáp án: B

Phương án B là prompt tối ưu nhất vì nó chứa đầy đủ 5 thành phần quan trọng của một prompt chất lượng: Vai trò (Role), Mục tiêu (Task), Ngữ cảnh (Context), Ràng buộc (Constraints), Định dạng đầu ra (Output Format).

Phân tích theo 5 thành phần Prompt
1. Vai trò (Role)

Phương án B:

"Hãy đóng vai trò là một Java Senior Developer"

Điều này giúp AI hiểu cần suy nghĩ như một lập trình viên Java có kinh nghiệm, từ đó ưu tiên:

Clean Code
Refactoring đúng chuẩn
Khả năng bảo trì mã nguồn
Giảm rủi ro làm sai nghiệp vụ

✅ Có Role rõ ràng.

2. Mục tiêu (Task)

Phương án B:

"tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)"

Mục tiêu rất cụ thể:

Không chỉ "làm đẹp code"
Không chỉ "giảm if-else"
Mà phải chuyển sang guard clauses

AI biết chính xác kỹ thuật cần áp dụng.

✅ Có Task rõ ràng.

3. Ngữ cảnh (Context)

Phương án B:

"logic rẽ nhánh lồng nhau phức tạp của class DiscountService"

AI được cung cấp bối cảnh:

Đây là bài refactor
Đối tượng là DiscountService
Vấn đề là nested if-else

Nhờ đó AI hiểu lý do cần thay đổi.

✅ Có Context.

4. Ràng buộc (Constraints)

Phương án B:

Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu

Không thay đổi kiểu dữ liệu đầu vào/đầu ra

Sử dụng Java 11

Đây là phần cực kỳ quan trọng.

Nếu không có ràng buộc này AI có thể:

Thay đổi thuật toán
Thay đổi signature method
Viết theo phiên bản Java khác
Gây lỗi nghiệp vụ

Ràng buộc giúp đảm bảo:

Refactor nhưng không làm thay đổi kết quả tính toán.
Chỉ cải thiện cấu trúc code.

✅ Có Constraints đầy đủ.

5. Định dạng đầu ra (Output Format)

Phương án B:

"Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Điều này giúp AI:

Xuất đúng code hoàn chỉnh
Có giải thích đi kèm
Dễ kiểm tra và sử dụng

✅ Có Output Format rõ ràng.

Vì sao B là lựa chọn tối ưu nhất?

B đáp ứng đầy đủ:

Thành phần	Có
Role	✅
Task	✅
Context	✅
Constraints	✅
Output Format	✅

Đây là mẫu prompt có tính chuyên nghiệp cao, giảm tối đa khả năng AI hiểu sai yêu cầu.

Loại trừ phương án A

Prompt:

"Tái cấu trúc code Java trên để nó đẹp hơn."

Nhược điểm
Thiếu mục tiêu cụ thể

AI không biết:

Làm đẹp bằng cách nào?
Guard Clauses?
Design Pattern?
Switch Expression?
Tách method?

Có thể tạo ra nhiều kết quả khác nhau.

Không có ràng buộc

AI có thể:

Thay đổi nghiệp vụ
Đổi kiểu dữ liệu
Tách class
Thêm framework

Dẫn tới nguy cơ sai logic.

Không có định dạng đầu ra

AI có thể:

Chỉ mô tả bằng văn bản
Chỉ đưa đoạn code một phần

Khó sử dụng trực tiếp.

Kết luận

❌ Quá mơ hồ, chất lượng kết quả không ổn định.

Loại trừ phương án C

Prompt:

"Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

Nhược điểm 1: Stream API không phù hợp

Đây là logic điều kiện:

if (...) {
...
}

Trong khi Stream API chủ yếu dùng cho:

List
Collection
Xử lý dữ liệu dạng luồng

Ví dụ:

list.stream()

Không phù hợp để thay thế toàn bộ logic rẽ nhánh đơn giản.

Nhược điểm 2: Tối ưu sai hướng

Mục tiêu đề bài:

Chuyển sang Guard Clauses

Nhưng prompt C lại yêu cầu:

Stream API

AI sẽ tập trung vào Stream thay vì Guard Clauses.

=> Không đáp ứng yêu cầu thực sự.

Nhược điểm 3: Nguy cơ giảm khả năng đọc hiểu

Prompt yêu cầu:

"viết ngắn gọn nhất có thể"

Ngắn hơn không đồng nghĩa tốt hơn.

Có thể xuất hiện code:

return condition ? value1 :
condition2 ? value2 :
condition3 ? value3 : 0;

hoặc các biểu thức phức tạp khó bảo trì.

Đi ngược tinh thần Clean Code.

Nhược điểm 4: Không có ràng buộc bảo toàn nghiệp vụ

Prompt không nói:

Giữ nguyên logic
Giữ nguyên đầu vào/đầu ra

AI có thể tối ưu quá mức và làm thay đổi kết quả.

Kết luận

❌ Sai kỹ thuật cần áp dụng, có nguy cơ làm code khó đọc và thay đổi nghiệp vụ.

Kết luận cuối cùng

Đáp án đúng: B

Vì đây là phương án duy nhất cung cấp đầy đủ 5 thành phần của một prompt hiệu quả (Role, Task, Context, Constraints, Output Format), đồng thời chỉ rõ yêu cầu refactor sang Guard Clauses, giữ nguyên nghiệp vụ, sử dụng Java 11 và xuất kết quả theo định dạng mong muốn. Điều này giúp AI tạo ra kết quả chính xác, ổn định và phù hợp với mục tiêu Clean Code nhất.