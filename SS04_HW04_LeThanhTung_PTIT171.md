Đáp án: B

Phương án B là lựa chọn tối ưu nhất vì nó áp dụng đúng tinh thần của Iterative Prompting: dựa trên kết quả AI đã sinh ra ở lượt trước, chỉ ra chính xác vấn đề và đưa ra các yêu cầu kỹ thuật cụ thể để AI cải thiện lời giải.

Vì sao phương án B là tốt nhất?
1. Chỉ rõ vấn đề hiện tại

Prompt B nêu rõ:

"Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50"

AI biết chính xác nguyên nhân cần khắc phục:

Không phải lỗi cú pháp.
Không phải lỗi logic.
Mà là lỗi hiệu năng do thuật toán.
2. Chỉ định rõ thuật toán cần sử dụng

Prompt B yêu cầu:

"sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization)"

AI không phải suy đoán giữa:

DP
Iterative Loop
Matrix Exponentiation
Fast Doubling
Parallel Processing

=> Kết quả sinh ra ổn định hơn.

3. Đưa ra mục tiêu hiệu năng cụ thể

Prompt B quy định:

Độ phức tạp thời gian O(N)

và

Độ phức tạp không gian O(1) hoặc O(N)

Đây là các ràng buộc định lượng rõ ràng.

AI có thể tự kiểm tra xem lời giải có đạt yêu cầu hay không.

4. Giữ nguyên ràng buộc kỹ thuật

Prompt B còn ghi:

Giữ nguyên kiểu trả về long

Điều này ngăn AI:

Đổi sang BigInteger
Đổi sang int
Đổi sang double

=> Giảm nguy cơ làm thay đổi giao diện hàm.

5. Thể hiện đúng kỹ thuật Iterative Prompting

Quy trình:

Lượt 1:

fib(n - 1) + fib(n - 2)

↓

Nhận thấy hiệu năng kém

↓

Lượt 2:

Yêu cầu AI tối ưu bằng DP

↓

Nhận phiên bản tốt hơn

Đây chính là Prompt lặp (Iterative Prompting).

Đánh giá theo các tiêu chí
Tiêu chí	A	B	C
Nêu rõ vấn đề hiệu năng	❌	✅	❌
Chỉ định thuật toán	❌	✅	❌
Có ràng buộc độ phức tạp	❌	✅	❌
Giữ nguyên kiểu dữ liệu	❌	✅	❌
Phù hợp Iterative Prompting	⚠️	✅	❌
Loại trừ phương án A

Prompt:

"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

Nhược điểm 1: Quá mơ hồ

AI không biết:

Chậm vì sao?
Muốn tối ưu tới mức nào?
Mục tiêu độ phức tạp là gì?
Nhược điểm 2: Không chỉ định kỹ thuật

AI có thể chọn:

Vòng lặp thường
DP
Matrix Exponentiation
Fast Doubling

Hoặc thậm chí chỉ tối ưu nhỏ mà vẫn chưa đạt yêu cầu.

Nhược điểm 3: Không có ràng buộc

AI có thể:

Đổi kiểu dữ liệu
Đổi giao diện hàm
Thay đổi cách sử dụng

=> Kết quả thiếu ổn định.

Kết luận

❌ Prompt quá chung chung.

Loại trừ phương án C

Prompt:

"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

Nhược điểm 1: Giải quyết sai nguyên nhân

Nguyên nhân thực sự là:

Đệ quy lặp lại cùng bài toán con rất nhiều lần

Ví dụ:

fib(50)
├─ fib(49)
├─ fib(48)

rồi:

fib(48)

lại bị tính nhiều lần.

Song song hóa không loại bỏ việc tính lặp.

Nhược điểm 2: Stream API không phù hợp

Java Stream được thiết kế cho:

Collection Processing
Functional Operations

Không phải công cụ tối ưu Fibonacci đệ quy.

Nhược điểm 3: Có thể còn tệ hơn

Việc tạo:

parallelStream()

gây:

Chi phí tạo task
Chi phí đồng bộ
Overhead thread

Trong nhiều trường hợp còn chậm hơn.

Nhược điểm 4: Không đạt yêu cầu đề bài

Đề bài yêu cầu:

Dynamic Programming

Trong khi phương án C yêu cầu:

Java Stream API

=> Sai hướng hoàn toàn.

Kết luận

❌ Tập trung vào công nghệ không liên quan thay vì tối ưu thuật toán.

Kết luận cuối cùng

✅ Đáp án đúng: B

Vì phương án B:

Chỉ rõ nguyên nhân hiệu năng kém.
Chỉ định chính xác kỹ thuật cần dùng (Dynamic Programming).
Đưa ra ràng buộc về độ phức tạp thời gian và bộ nhớ.
Giữ nguyên kiểu trả về long.
Thể hiện đúng quy trình Iterative Prompting: nhận kết quả ban đầu → phân 
tích điểm yếu → yêu cầu AI cải thiện bằng tiêu chí kỹ thuật cụ thể.