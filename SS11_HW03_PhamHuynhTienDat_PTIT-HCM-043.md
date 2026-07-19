# BÀI TẬP VỀ NHÀ SS11 - BÀI 3
## ĐỌC HIỂU, DÒ LỖ I & TÁI CẤU TRÚC MÃ NGUỒN

* **Họ và tên:** Phạm Huỳnh Tiến Đạt
* **Mã học viên:** PTIT-HCM-043
* **Dự án:** TechShop - Tìm lỗi logic & Refactor mã nguồn

---

## 1. GIẢI THÍCH LÝ DO THẤT BẠI CỦA PROMPT CŨ
Cách tiếp cận "giao phó hoàn toàn cho AI tìm lỗi" bằng prompt thô sơ như *"Tìm lỗi và sửa code giúp tôi"* thất bại vì các lý do sau:

*   **AI không tự hiểu Luật nghiệp vụ (Business Rule):** Lỗi logic sử dụng toán tử lớn hơn (`>`) thay vì lớn hơn hoặc bằng (`>=`) là một lỗi nghiệp vụ tiềm ẩn, không phải lỗi cú pháp (Syntax Error) hay lỗi biên dịch. Đối với AI, biểu thức logic `order.getTotalAmount() > 500000` hoàn toàn hợp lệ về mặt kỹ thuật lập trình và không gây ra bất kỳ lỗi runtime nào.
*   **Thiếu điểm đối chiếu (Ground Truth):** Nếu không cung cấp rõ ràng luật nghiệp vụ ("Đơn hàng từ 500.000 VNĐ trở lên mới được freeship"), AI sẽ không biết rằng mốc 500.000 VNĐ phải được tính cả điểm biên (>=).
*   **AI hiểu sai ý định tối ưu:** Khi không có thông tin nghiệp vụ, AI sẽ tự động hiểu mục tiêu của lập trình viên là làm sạch code (Refactor). Do đó, nó chỉ tập trung vào việc rút gọn cấu trúc câu lệnh rườm rà (ví dụ: chuyển khối if-else thành toán tử 3 ngôi `return order.getTotalAmount() > 500000;`) mà hoàn toàn bỏ qua lỗi logic cốt lõi.

---

## 2. PROMPT NÂNG CAO ĐÃ THIẾT KẾ (CÓ CUNG CẤP BUSINESS RULE)

```markdown
Đóng vai: Senior Java Developer kiêm QA Lead.
Nhiệm vụ: Phát hiện lỗi logic nghiệp vụ và thực hiện tái cấu trúc (Refactor) hàm kiểm tra điều kiện Freeship dưới đây.
Ngữ cảnh: Hệ thống TechShop đang bị khách hàng khiếu nại do đơn hàng trị giá đúng 500.000 VNĐ vẫn bị tính phí ship.
Luật nghiệp vụ (Business Rule): Đơn hàng có tổng số tiền từ 500.000 VNĐ trở lên (lớn hơn hoặc bằng 500.000 VNĐ) sẽ được áp dụng chính sách Freeship.
Ràng buộc:
1. Đối chiếu đoạn code hiện tại với Business Rule để chỉ ra chính xác dòng code bị lỗi logic toán tử và giải thích nguyên nhân gây ra lỗi.
2. Viết lại hàm theo hướng tối ưu nhất: loại bỏ hoàn toàn các khối if-else dư thừa, chỉ trả về một biểu thức boolean trực tiếp (Clean Code).
3. Đảm bảo xử lý thêm trường hợp an toàn (như kiểm tra đối tượng `order` khác `null` để tránh lỗi NullPointerException).
Định dạng:
- Phần 1: Chỉ ra dòng code lỗi và giải thích ngắn gọn nguyên nhân.
- Phần 2: Mã nguồn Java hoàn chỉnh sau khi Refactor đặt trong code block.

Đoạn code lỗi:
public boolean checkFreeshipEligibility(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

---

## 3. KẾT QUẢ REFACTOR CỦA AI DO CHẠY PROMPT NÂNG CAO

### Phần 1: Phân tích và chỉ ra lỗi logic
*   **Dòng code lỗi:** `if (order.getTotalAmount() > 500000)`
*   **Nguyên nhân lỗi:** Đoạn code sử dụng toán tử so sánh lớn hơn (`>`), nghĩa là điều kiện freeship chỉ được thỏa mãn khi giá trị đơn hàng vượt qua 500.000 VNĐ (ví dụ: 500.001 VNĐ). Với đơn hàng có giá trị đúng bằng 500.000 VNĐ, biểu thức này trả về `false`, khiến khách hàng bị tính phí vận chuyển sai so với luật nghiệp vụ đề ra (từ 500.000 VNĐ trở lên, tức `>=`).

### Phần 2: Mã nguồn sau khi Refactor (Clean Code & Safe Coding)

```java
/**
 * Kiểm tra xem đơn hàng có đủ điều kiện áp dụng chính sách miễn phí vận chuyển (Freeship) hay không.
 * Điều kiện: Đơn hàng khác null và có tổng giá trị lớn hơn hoặc bằng 500.000 VNĐ.
 *
 * @param order Đối tượng đơn hàng cần kiểm tra
 * @return true nếu đơn hàng đủ điều kiện freeship, ngược lại trả về false
 */
public boolean checkFreeshipEligibility(Order order) {
    // Kiểm tra null-safe và so sánh điều kiện giá trị đơn hàng lớn hơn hoặc bằng 500.000 VNĐ
    return order != null && order.getTotalAmount() >= 500000;
}
```
