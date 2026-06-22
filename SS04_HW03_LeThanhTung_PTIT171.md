1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt:

"Mã này bị lỗi gì?"

là một prompt quá ngắn và thiếu ngữ cảnh nên AI rất dễ bỏ sót lỗi logic.

Thiếu ca kiểm thử cụ thể

Đoạn code:

for (int j = i; j < arr.length; j++)

vẫn:

Biên dịch thành công.
Không phát sinh Exception.
Không có cảnh báo từ compiler.

Do đó AI có thể chỉ kiểm tra lỗi cú pháp và kết luận:

"Không thấy lỗi."

trong khi lỗi thực sự nằm ở logic xử lý.

Không chỉ rõ kết quả mong đợi

AI không biết:

Hàm phải tìm phần tử trùng lặp đầu tiên.
Trường hợp không có phần tử trùng phải trả về null.

Vì thiếu yêu cầu nghiệp vụ nên AI khó phát hiện sai lệch.

Không có dữ liệu đầu vào để tái hiện lỗi

Ví dụ:

{1, 2, 3, 4}

không có phần tử trùng.

Tuy nhiên:

i = 0
j = 0

arr[0] == arr[0]

luôn đúng.

Hàm lập tức trả về:

1

thay vì:

null

Nếu không có test case này, lỗi rất dễ bị bỏ qua.

Không yêu cầu phân tích hiệu năng

Ngay cả khi AI sửa:

for (int j = i + 1; j < arr.length; j++)

thì thuật toán vẫn có độ phức tạp:

O(N²)

Prompt thô không thúc đẩy AI tìm giải pháp tối ưu hơn.

2. Prompt tối ưu mới thiết kế

Bạn là một Code Auditor chuyên đánh giá chất lượng mã nguồn Java, phát hiện lỗi logic tiềm ẩn và đề xuất giải pháp tối ưu.

Nhiệm vụ:
Phân tích đoạn mã Java dưới đây để tìm lỗi logic, chứng minh lỗi bằng ca kiểm thử thực tế và đề xuất phiên bản tối ưu hơn.

Mã nguồn:

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}

Ca kiểm thử:

int[] arr = {1, 2, 3, 4};

Kết quả mong đợi:

null

Kết quả thực tế:

1

Yêu cầu:

Đóng vai trò Code Auditor.
Giải thích chi tiết tại sao lỗi xảy ra.
Xác định chính xác dòng mã gây lỗi.
Phân tích độ phức tạp hiện tại của thuật toán.
Đề xuất giải pháp tốt hơn sử dụng HashSet.
Giảm độ phức tạp từ O(N²) xuống O(N).
Giữ nguyên mục tiêu nghiệp vụ: tìm phần tử trùng lặp đầu tiên xuất hiện trong quá trình duyệt mảng.
Trả về mã nguồn Java hoàn chỉnh sau khi sửa.
Giải thích ngắn gọn lợi ích của HashSet.

Định dạng đầu ra:

Root Cause
Phân tích lỗi
So sánh độ phức tạp
Mã nguồn Java hoàn chỉnh
Kết luận
3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet
   import java.util.HashSet;
   import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {
            if (seen.contains(num)) {
                return num;
            }

            seen.add(num);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] arr1 = {1, 2, 3, 4};
        int[] arr2 = {1, 2, 3, 2, 5};

        System.out.println(findDuplicate(arr1));
        System.out.println(findDuplicate(arr2));
    }
}
Độ phức tạp
Phiên bản	Time Complexity	Space Complexity
Vòng lặp lồng nhau	O(N²)	O(1)
HashSet	O(N)	O(N)

HashSet cho phép kiểm tra phần tử đã xuất hiện hay chưa với thời gian trung bình O(1), giúp toàn bộ thuật toán giảm từ O(N²) xuống O(N).