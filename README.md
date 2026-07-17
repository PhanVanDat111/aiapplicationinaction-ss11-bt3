# BÀI 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích lý do thất bại của prompt cũ

Prompt cũ: *"Tìm lỗi và sửa code giúp tôi"*

**Lý do thất bại cốt lõi: AI không có ngữ cảnh nghiệp vụ để phán đoán "đúng" là gì.**

Khi nhận prompt này, AI chỉ nhìn thấy mã nguồn kỹ thuật thuần túy. Từ góc nhìn kỹ thuật, câu lệnh `if (order.getTotalAmount() > 500000)` hoàn toàn đúng cú pháp và đúng logic toán học — không có lỗi compile, không có lỗi runtime. AI tự nhiên sẽ tập trung vào các cải tiến kỹ thuật hiển nhiên hơn như rút gọn code bằng toán tử 3 ngôi, thay vì nghi ngờ một toán tử so sánh đang hoạt động "bình thường".

Cụ thể:
- AI không biết Business Rule là `>= 500,000` (khách hàng phản ánh "đơn tròn 500k vẫn bị thu phí").
- Không có gì trong code gợi ý cho AI rằng toán tử `>` thay vì `>=` là lỗi logic nghiệp vụ.
- AI đọc code như "robot" — chỉ kiểm tra cú pháp và pattern, không thể tự suy diễn ý định của lập trình viên ban đầu.

---

## 2. Prompt nâng cao đã thiết kế

```text
Hãy đóng vai trò là một Senior Java Developer kiêm Business Analyst, chuyên review code nghiệp vụ (Business Logic Review).

Tôi cung cấp cho bạn đoạn mã nguồn hàm kiểm tra điều kiện Freeship của hệ thống TechShop. Hàm này đang bị khiếu nại từ khách hàng.

**QUY TẮC NGHIỆP VỤ CHÍNH THỨC (Business Rule - BR-SHIP-001):**
"Đơn hàng có tổng giá trị ĐẠT HOẶC VƯỢT 500,000 VNĐ (>= 500,000) thì được miễn phí vận chuyển. Đơn dưới 500,000 VNĐ phải trả phí ship."

**MÃ NGUỒN CẦN REVIEW:**
```java
public ShippingInfo calculateShipping(Order order) {
    boolean isFreeShip = false;
    double shippingFee = 30000;

    if (order.getTotalAmount() > 500000) {
        isFreeShip = true;
        shippingFee = 0;
    } else {
        shippingFee = 30000;
    }

    return new ShippingInfo(isFreeShip, shippingFee);
}
```

**Nhiệm vụ của bạn:**
1. Đối chiếu code với Business Rule BR-SHIP-001 ở trên. Chỉ ra lỗi sai cụ thể: So sánh toán tử nào đang sai và tại sao nó vi phạm Business Rule?
2. Refactor toàn bộ hàm để: (a) Sửa lỗi toán tử cho đúng với BR-SHIP-001, (b) Loại bỏ khối else-if thừa, (c) Trích xuất ngưỡng 500,000 và phí ship 30,000 ra hằng số có tên rõ nghĩa, (d) Thêm comment tiếng Việt giải thích Business Rule tại điểm kiểm tra.
3. Trả về TOÀN BỘ hàm đã Refactor trong một code block Java duy nhất.
```

---

## 3. Kết quả Refactor của AI

```java
public class ShippingCalculator {

    /**
     * Ngưỡng giá trị đơn hàng tối thiểu để được miễn phí vận chuyển.
     * Business Rule BR-SHIP-001: Đơn hàng >= 500,000 VNĐ được miễn phí ship.
     */
    private static final double FREE_SHIP_THRESHOLD = 500_000.0;

    /**
     * Phí vận chuyển tiêu chuẩn khi không đủ điều kiện freeship (đơn vị: VNĐ).
     */
    private static final double STANDARD_SHIPPING_FEE = 30_000.0;

    /**
     * Tính toán thông tin vận chuyển dựa trên tổng giá trị đơn hàng.
     *
     * <p>Áp dụng Business Rule BR-SHIP-001: Đơn hàng có tổng giá trị đạt
     * hoặc vượt 500,000 VNĐ sẽ được miễn phí vận chuyển hoàn toàn.</p>
     *
     * @param order Đối tượng đơn hàng cần tính phí vận chuyển
     * @return ShippingInfo chứa trạng thái freeship và số tiền phí vận chuyển
     */
    public ShippingInfo calculateShipping(Order order) {
        // BR-SHIP-001: Đơn hàng >= 500,000 VNĐ được miễn phí vận chuyển
        // LỖI ĐÃ SỬA: Thay > bằng >= để đơn hàng tròn 500,000 VNĐ cũng được freeship
        boolean isFreeShip = order.getTotalAmount() >= FREE_SHIP_THRESHOLD;
        double shippingFee = isFreeShip ? 0.0 : STANDARD_SHIPPING_FEE;

        return new ShippingInfo(isFreeShip, shippingFee);
    }
}
```

> **Tóm tắt lỗi đã sửa:** Toán tử `>` (lớn hơn nghiêm ngặt) trong code cũ làm cho đơn hàng tròn 500,000 VNĐ không thỏa mãn điều kiện (`500000 > 500000 = false`) dẫn đến bị thu phí ship trái với Business Rule. Sau khi sửa thành `>=`, đơn hàng có `totalAmount == 500,000` sẽ nhận kết quả `isFreeShip = true` đúng với yêu cầu nghiệp vụ.
