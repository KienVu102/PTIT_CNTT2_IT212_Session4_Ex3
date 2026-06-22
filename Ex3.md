# BÀI 3: ĐỌC HIỂU & DÒ LỖI QUA PROMPT (PHÁT HIỆN LỖI LOGIC LẶP)
## Họ và tên: Vũ Đình Kiên
## Môn học: AI Application | Lesson 4

---

### 1. Phân tích lý do prompt thô dễ bỏ sót lỗi logic

Prompt thô *"Mã này bị lỗi gì?"* rất dễ khiến AI bỏ sót lỗi logic trong trường hợp này bởi các nguyên nhân sau:
* **Code hoàn toàn đúng cú pháp (Syntactically Correct):** Về mặt kỹ thuật, cú pháp Java của hai vòng lặp lồng nhau, câu lệnh rẽ nhánh và kiểu dữ liệu trả về đều hoàn hảo. Trình biên dịch (Compiler) không hề đưa ra bất kỳ cảnh báo (Warning) hay lỗi hệ thống nào. Do đó, nếu không có mục tiêu kiểm duyệt cụ thể, AI chỉ quét qua bề nổi và kết luận code chạy bình thường.
* **Sự thiếu hụt dữ liệu kiểm thử biên (Lack of Test Cases):** Nếu không được cung cấp một bộ dữ liệu đầu vào chạy thử cụ thể, AI sẽ tự giả định luồng chạy lý tưởng của thuật toán "Brute Force" tìm trùng lặp thông thường ($j = i + 1$). Nó dễ lướt qua chi tiết khởi tạo lỗi `int j = i`, dẫn đến việc không nhận ra biểu thức `arr[i] == arr[j]` thực chất đang tự so sánh một phần tử với chính nó ở ngay lượt chạy đầu tiên của vòng lặp con.

---

### 2. Nội dung Prompt tối ưu mới thiết kế (Áp dụng cấu trúc 5 thành phần)

> "Hãy đóng vai trò là một Chuyên gia Kiểm toán Mã nguồn Senior (Java Code Auditor). Tôi có một hàm tìm phần tử trùng lặp đầu tiên trong một mảng số nguyên gặp lỗi logic nghiêm trọng.
> 
> **Ngữ cảnh và Hiện tượng lỗi:** > Đoạn mã nguồn hiện tại:
> ```java
> public class DuplicateFinder {
>     public static Integer findDuplicate(int[] arr) {
>         for (int i = 0; i < arr.length; i++) {
>             for (int j = i; j < arr.length; j++) {
>                 if (arr[i] == arr[j]) {
>                     return arr[i];
>                 }
>             }
>         }
>         return null;
>     }
> }
> ```
> Khi thực hiện ca kiểm thử đầu vào với mảng không có phần tử trùng: `arr = {1, 2, 3, 4}`, kết quả hàm trả về vẫn là `1` thay vì `null`. 
> 
> **Ràng buộc xử lý (Constraints):** > 1. Hãy phân tích ngắn gọn nguyên nhân tại sao đoạn code trên lại luôn trả về `arr[0]` kể cả khi mảng không có phần tử trùng.
> 2. Hãy tiến hành tối ưu và viết lại lớp `DuplicateFinder` bằng Java. Yêu cầu bắt buộc phải sử dụng cấu trúc dữ liệu `HashSet` để nâng cao hiệu năng hệ thống, giảm độ phức tạp thuật toán từ $O(N^2)$ xuống $O(N)$.
> 
> **Định dạng đầu ra (Format):** Trình bày lời phân tích lỗi kèm khối mã nguồn Java tối ưu hoàn chỉnh trong block markdown."

---

### 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet từ AI

Chào em, dưới đây là phần phân tích chi tiết lỗ hổng logic lặp cùng giải pháp tái cấu trúc mã nguồn tối ưu bằng `HashSet`:

#### Phân tích lỗi logic (Root Cause Analysis):
Lỗi nằm ở biểu thức khởi tạo của vòng lặp bên trong: `int j = i`. 
Khi vòng lặp `i = 0` bắt đầu, vòng lặp `j` cũng được gán bằng `0`. Ngay lập tức, câu lệnh điều kiện kiểm tra `if (arr[0] == arr[0])`, biểu thức này luôn luôn trả về giá trị `true` do một phần tử luôn bằng chính nó. Hệ quả là hàm lập tức nhảy vào lệnh `return arr[0]` và kết thúc chương trình ngay ở lượt duyệt đầu tiên, bỏ qua toàn bộ phần còn lại của mảng.

#### Mã nguồn Java tối ưu với HashSet (Độ phức tạp $O(N)$):

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên xuất hiện trong mảng.
     * Tối ưu hiệu năng từ O(N^2) xuống O(N) nhờ cấu trúc dữ liệu HashSet.
     * * @param arr Mảng số nguyên đầu vào
     * @return Phần tử trùng lặp đầu tiên tìm thấy, hoặc null nếu mảng không có phần tử trùng
     */
    public static Integer findDuplicate(int[] arr) {
        // Kiểm soát lỗi biên: Tránh sập chương trình nếu mảng null hoặc trống
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Khởi tạo một HashSet để lưu trữ các phần tử đã duyệt qua.
        // Hashing giúp tra cứu phần tử với độ phức tạp chỉ là O(1).
        Set<Integer> seenNumbers = new HashSet<>();

        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong Set, nghĩa là ta đã tìm thấy phần tử trùng lặp đầu tiên
            if (seenNumbers.contains(num)) {
                return num;
            }
            // Nếu chưa gặp, thêm phần tử hiện tại vào Set để phục vụ lượt kiểm tra sau
            seenNumbers.add(num);
        }

        // Trả về null nếu đã duyệt hết mảng mà không phát hiện phần tử nào lặp lại
        return null;
    }
}
