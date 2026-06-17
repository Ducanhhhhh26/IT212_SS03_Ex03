# Bài 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## 1. Prompt thiết kế mới
**Prompt gửi cho AI:**
"Dưới đây là đoạn code Java dùng để tính thuế VAT (10%) cho hóa đơn sản phẩm. Mặc dù đoạn code không có lỗi cú pháp, nhưng nó đang thiếu kiểm tra logic nghiệp vụ ở các trường hợp biên. Cụ thể, nếu giá trị hóa đơn đầu vào (`amount`) là số âm hoặc bằng 0, hàm vẫn thực hiện tính toán và trả về kết quả vô lý (thuế âm hoặc bằng 0). 

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
```

Hãy giải thích ngắn gọn rủi ro của lỗi logic này và viết lại đoạn code Java để chặn trường hợp `amount <= 0` (ví dụ: ném ra ngoại lệ `IllegalArgumentException` kèm câu thông báo lỗi phù hợp)."

---

## 2. Đoạn code Java đã được AI sửa đổi (Kết quả sau khi chạy Prompt)

Dưới đây là đoạn code đã được khắc phục lỗi logic bằng cách thêm điều kiện kiểm tra giá trị đầu vào trước khi tính toán:

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {
        // Kiểm tra chặn lỗi: số tiền hóa đơn không thể nhỏ hơn hoặc bằng 0
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn không hợp lệ: amount phải lớn hơn 0.");
        }
        
        return amount * 0.1;
    }

}
```

### Phân tích:
- **Rủi ro của hàm cũ:** Nếu một hệ thống khác truyền vào số âm (do lỗi hệ thống hoặc người dùng nhập sai), hệ thống thuế sẽ ghi nhận số tiền thuế là âm, dẫn đến sai lệch nghiêm trọng trong sổ sách kế toán và thất thoát doanh thu.
- **Cách khắc phục:** Việc ném ra `IllegalArgumentException` theo nguyên lý *Fail-Fast* sẽ giúp hệ thống ngay lập tức phát hiện và báo lỗi khi có dữ liệu không hợp lệ truyền vào, từ đó chặn đứng các xử lý sai lệch ở phía sau.