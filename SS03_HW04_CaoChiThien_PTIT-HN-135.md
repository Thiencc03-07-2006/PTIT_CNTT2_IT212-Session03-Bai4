# Đáp án: **C**

Phương án **C** là lựa chọn đúng nhất vì nó phản ánh chính xác quy trình **Iterative Prompting (Prompt lặp và tối ưu)** đã học:

> **Đánh giá kết quả → Nhận diện điểm chưa đạt → Bổ sung hướng dẫn cụ thể → Yêu cầu AI cải thiện kết quả**

---

# Phân tích chi tiết phương án C

## Bước 1: Đánh giá kết quả hiện tại (Evaluate)

AI ban đầu sinh ra thuật toán:

```java
for (int i = 2; i < n; i++) {
    if (n % i == 0) {
        return false;
    }
}
```

Thuật toán này:

* Đúng về mặt logic.
* Cho kết quả chính xác.

Tuy nhiên:

* Hiệu năng chưa tốt.
* Duyệt tới `n - 1`.
* Không phù hợp với số lớn.

Đây là bước đầu tiên trong Iterative Prompting:

> Không vội chấp nhận kết quả đầu tiên mà đánh giá chất lượng đầu ra.

---

## Bước 2: Nhận diện vấn đề (Identify Issues)

Người dùng chỉ ra cụ thể:

> "Vòng lặp chạy đến n-1 quá chậm đối với số lớn."

Đây là điểm rất quan trọng.

Thay vì nói:

> "Code chưa tốt."

Người dùng xác định chính xác:

* Thành phần nào chưa tốt.
* Vì sao chưa tốt.
* Tác động của nó.

Ví dụ:

* Độ phức tạp hiện tại: `O(n)`
* Gây chậm với n lớn.

AI nhận được phản hồi rõ ràng nên dễ cải thiện hơn.

---

## Bước 3: Tinh chỉnh Prompt (Refine Prompt)

Người dùng tiếp tục bổ sung yêu cầu:

> "Sửa vòng lặp chỉ chạy đến căn bậc hai của n."

Ví dụ:

```java
for (int i = 2; i <= Math.sqrt(n); i++)
```

Đồng thời giải thích mục tiêu:

> "Giảm độ phức tạp từ O(n) xuống O(√n)."

Đây chính là bản chất của Iterative Prompting:

* Không viết lại từ đầu.
* Không bỏ cuộc.
* Cải tiến dần dựa trên kết quả trước đó.

---

## Quy trình Iterative Prompting được thể hiện trong C

```text
Lần 1
Prompt ban đầu
        ↓
AI sinh code O(n)
        ↓
Đánh giá kết quả
        ↓
Nhận diện điểm yếu
        ↓
Bổ sung yêu cầu cụ thể
        ↓
AI sinh code O(√n)
        ↓
Đánh giá tiếp
        ↓
Tối ưu thêm nếu cần
```

Đây chính là quy trình làm việc thực tế giữa lập trình viên và AI.

---

# Tại sao phương án A sai?

Phương án A:

> "Bỏ cuộc và tự mình viết lại code tối ưu bằng tay."

## Vấn đề

Không sử dụng khả năng tương tác của AI.

Bỏ qua hoàn toàn:

* Đánh giá
* Phản hồi
* Tinh chỉnh

Trong khi AI đã có:

* Ngữ cảnh cuộc trò chuyện
* Mã nguồn hiện tại
* Mục tiêu cần cải tiến

Chỉ cần thêm hướng dẫn là có thể tạo ra phiên bản tốt hơn.

---

## Hệ quả

* Tốn thời gian hơn.
* Không tận dụng được AI.
* Không đúng tinh thần Augmented Workflow.

Đây là:

```text
AI trả kết quả chưa tốt
        ↓
Dừng sử dụng AI
```

chứ không phải:

```text
AI trả kết quả chưa tốt
        ↓
Cải thiện Prompt
        ↓
AI trả kết quả tốt hơn
```

---

# Tại sao phương án B sai?

Phương án B:

> "Mở chat mới và dán lại prompt cũ nhưng đổi từ viết hoa."

## Vấn đề 1: Mất ngữ cảnh

Khi mở phiên chat mới:

AI không còn biết:

* Đoạn code trước đó.
* Điểm yếu đã phát hiện.
* Mục tiêu tối ưu.

Toàn bộ quá trình đánh giá bị mất.

---

## Vấn đề 2: Không cung cấp thông tin mới

Prompt gần như giống hệt:

```text
Prompt cũ
↓
Prompt cũ viết hoa
```

Nhưng không bổ sung:

* Lỗi hiệu năng.
* Độ phức tạp.
* Yêu cầu dùng `Math.sqrt()`.

AI không có dữ liệu mới để cải thiện kết quả.

---

## Vấn đề 3: Mang tính may rủi

Hy vọng:

> "AI tự hiểu và trả lời khác."

không phải là Iterative Prompting.

Iterative Prompting yêu cầu:

* Có phản hồi cụ thể.
* Có chỉ dẫn cụ thể.
* Có mục tiêu cải tiến cụ thể.

---

# So sánh ba phương án

| Tiêu chí                           | A | B          | C |
| ---------------------------------- | - | ---------- | - |
| Đánh giá kết quả đầu ra            | ❌ | ❌          | ✅ |
| Xác định điểm chưa tối ưu          | ❌ | ❌          | ✅ |
| Giữ ngữ cảnh cuộc trò chuyện       | ❌ | ❌          | ✅ |
| Bổ sung yêu cầu mới                | ❌ | ❌          | ✅ |
| Cải thiện dần chất lượng đầu ra    | ❌ | ⚠️ May rủi | ✅ |
| Đúng quy trình Iterative Prompting | ❌ | ❌          | ✅ |

---

# Kết luận

✅ **Đáp án đúng: C**

Vì phương án C thực hiện đầy đủ quy trình **Iterative Prompting**:

1. **Đánh giá (Evaluate)** kết quả AI sinh ra.
2. **Nhận diện lỗi/điểm yếu (Identify Issues)**: thuật toán O(n) quá chậm.
3. **Tinh chỉnh Prompt (Refine Prompt)**: yêu cầu sử dụng `Math.sqrt(n)` để giảm độ phức tạp xuống O(√n).

Đây là cách làm hiệu quả nhất để cộng tác với AI trong phát triển phần mềm, giúp cải thiện chất lượng đầu ra qua nhiều vòng lặp thay vì chấp nhận hoặc từ bỏ kết quả ban đầu.
