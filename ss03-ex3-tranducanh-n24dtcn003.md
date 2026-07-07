# Bài 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## Phân tích lý do prompt thô thất bại

**Prompt thô:** *"Code này có chạy được không?"*

Prompt này thất bại vì những lý do sau:

| Nguyên nhân | Phân tích |
|---|---|
| **Thiếu Role** | Không yêu cầu AI đóng vai trò cụ thể (VD: QA/Tester). AI mặc định ở chế độ hỗ trợ chung chung, chỉ kiểm tra cú pháp cơ bản. |
| **Goal mơ hồ** | "Có chạy được không?" chỉ kiểm tra khả năng biên dịch và chạy, không yêu cầu phân tích sâu các trường hợp biên (edge cases). |
| **Thiếu Context** | Không cung cấp bối cảnh về kiểu dữ liệu đầu vào, hành vi mong đợi, hoặc ràng buộc nghiệp vụ. |
| **Thiếu Constraint** | Không yêu cầu AI tìm lỗi logic, lỗi biên (null, empty list), hoặc vấn đề số học (chia cho 0). |
| **Thiếu Format** | Không quy định định dạng đầu ra (mã sửa lỗi, test case). AI có thể trả lời ngắn gọn mà không kèm code minh họa. |

**Hệ quả:** AI chỉ kiểm tra ở mức cú pháp bề mặt; thấy code viết đúng cú pháp Java, không lỗi biên dịch nên kết luận "chạy được" — bỏ qua hoàn toàn lỗi `NullPointerException` (khi `numbers == null`) và `ArithmeticException` (chia cho 0 khi `numbers.size() == 0`).

---

## Prompt tối ưu mới

```
Bạn hãy đóng vai là một Chuyên gia Kiểm thử (QA/Tester) sắc bén, chuyên phát hiện các lỗi tiềm ẩn và trường hợp biên (edge cases) trong code Java.

Dưới đây là một đoạn mã nguồn Java cần kiểm tra:

```java
public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}
```

Hãy thực hiện các yêu cầu sau:

1. Phân tích tất cả các trường hợp biên (edge cases) có thể làm sập chương trình hoặc gây ra ngoại lệ (exception), kèm giải thích lý do tại sao từng trường hợp là lỗi.

2. Viết lại mã nguồn Java đã sửa lỗi hoàn chỉnh, xử lý đúng tất cả các trường hợp biên đã phát hiện.

3. Viết kèm mã nguồn JUnit test case (JUnit 5) để kiểm thử tất cả các trường hợp biên đó.

Yêu cầu đầu ra: Trình bày kết quả dưới dạng ba khối mã (code block) Markdown riêng biệt: (1) phân tích edge cases, (2) code đã sửa, (3) JUnit test code.
```

Lưu ý: Prompt trên có chứa code block lồng bên trong, cần sử dụng dấu backtick phù hợp. Trong thực tế khi gửi prompt, cần dùng triple backtick với khoảng trắng hoặc ngắt dòng để tránh xung đột.

---

## Phản hồi từ AI sau khi chạy thử prompt tối ưu

### 1. Phân tích các trường hợp biên (Edge Cases)

| Edge Case | Nguyên nhân | Hậu quả |
|---|---|---|
| `numbers == null` | Vòng lặp for-each được gọi trên tham chiếu null | `NullPointerException` |
| `numbers.isEmpty()` (danh sách rỗng) | `numbers.size() == 0` | Chia cho 0 dẫn đến `ArithmeticException` |
| `numbers.size() == 1` | Hoạt động bình thường, không lỗi | Cần kiểm tra kết quả đúng |
| Danh sách chứa số âm | Hoạt động bình thường | Cần kiểm tra kết quả trung bình chính xác |
| Danh sách có tổng vượt quá `Integer.MAX_VALUE` | `sum` là kiểu `int`, có thể bị tràn số (overflow) | Sai kết quả do tràn số nguyên |

### 2. Mã nguồn Java đã sửa lỗi

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {
        if (numbers == null) {
            throw new IllegalArgumentException("Danh sach khong duoc null");
        }
        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sach khong duoc rong");
        }

        long sum = 0; // Dùng long để tránh tràn số khi danh sách lớn

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

### 3. Mã nguồn JUnit Test Case (JUnit 5)

```java
import org.junit.jupiter.api.Test;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void testCalculateAverage_NormalCase() {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(3.0, result, 0.0001);
    }

    @Test
    void testCalculateAverage_NegativeNumbers() {
        List<Integer> numbers = List.of(-2, -1, 0, 1, 2);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(0.0, result, 0.0001);
    }

    @Test
    void testCalculateAverage_SingleElement() {
        List<Integer> numbers = List.of(42);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(42.0, result, 0.0001);
    }

    @Test
    void testCalculateAverage_NullList() {
        assertThrows(IllegalArgumentException.class,
            () -> AverageCalculator.calculateAverage(null));
    }

    @Test
    void testCalculateAverage_EmptyList() {
        List<Integer> numbers = List.of();
        assertThrows(IllegalArgumentException.class,
            () -> AverageCalculator.calculateAverage(numbers));
    }

    @Test
    void testCalculateAverage_LargeSum() {
        List<Integer> numbers = List.of(Integer.MAX_VALUE, Integer.MAX_VALUE);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals((double) Integer.MAX_VALUE, result, 0.0001);
    }
}
```
