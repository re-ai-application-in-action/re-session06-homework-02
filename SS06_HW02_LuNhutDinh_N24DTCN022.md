# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Tầm quan trọng của thứ tự ưu tiên tính toán
Trong nghiệp vụ kế toán và tài chính, việc sai lệch thứ tự phép tính dù chỉ là một hoán vị nhỏ (ví dụ: tính VAT trước khi trừ chiết khấu thay vì trừ chiết khấu xong mới tính VAT) sẽ dẫn đến 2 hậu quả thảm khốc:
1. **Thất thoát tài chính / Bị khách khiếu nại:** Nếu tính sai có lợi cho khách thì công ty lỗ, tính sai có lợi cho công ty thì khách tẩy chay.
2. **Vi phạm pháp luật thuế:** Việc xuất hóa đơn với con số VAT sai lệch so với tổng tiền thực thu có thể khiến doanh nghiệp bị phạt rất nặng khi kiểm toán nhà nước vào cuộc.
Do đó, sử dụng kỹ thuật CoT (bắt AI phân tích thứ tự rõ ràng rồi tính tay trước khi code) là tấm khiên an toàn bắt buộc.

## 2. Nội dung Prompt CoT do tôi thiết kế

```text
Hãy đóng vai trò là một Chuyên gia Tài chính kiêm Senior Java Backend Developer. Tôi cần viết một class Java `OrderCalculator` để tính tổng tiền thanh toán cho giỏ hàng trên ứng dụng SpeedyCart.

Quy tắc tính toán bao gồm 5 yếu tố sau, BẮT BUỘC thực hiện theo đúng trình tự để đảm bảo tính pháp lý về thuế:
1. Tổng tiền gốc = Tổng giá trị các mặt hàng (sau khi trừ Product Discount trực tiếp của từng món).
2. Áp dụng Coupon (Nếu có): Giảm 10% trên Tổng tiền gốc, nhưng tối đa không quá 100,000 VND (Chỉ áp dụng nếu Tổng tiền gốc >= 500,000 VND).
3. Áp dụng Loyalty (Chiết khấu thành viên): Hạng Gold giảm 5%, Platinum giảm 10% (Tính trên số tiền còn lại SAU KHI đã trừ Coupon).
4. Áp dụng Thuế VAT: Cộng thêm 10% VAT (Tính trên số tiền còn lại SAU KHI đã trừ tất cả các khuyến mãi).
5. Áp dụng Phí vận chuyển (Shipping): Mặc định 30,000 VND cho < 10km. Từ km thứ 10 trở đi, cộng thêm 5,000 VND/km. (Ngoại lệ: Nếu tổng tiền ở Bước 3 lớn hơn 1,000,000 VND thì được Freeship). Tổng tiền cuối cùng = Tiền sau VAT + Phí vận chuyển.

Yêu cầu thực hiện tuần tự (Chain-of-thought):
Bước 1: Liệt kê công thức tính toán chi tiết cho từng bước.
Bước 2 (Dry-run): Chạy thử bằng tay với ca kiểm thử sau:
- Mua 2 sản phẩm A: Giá gốc 400k/sp (Đang giảm trực tiếp 10%).
- Mua 1 sản phẩm B: Giá gốc 300k (Không giảm).
- Khách có mã Coupon 10% (tối đa 100k).
- Khách hạng Gold (giảm 5%).
- Khoảng cách giao hàng: 12km.
Bước 3: Dựa trên phân tích, sinh ra mã nguồn Java hoàn chỉnh. Yêu cầu bắt buộc dùng kiểu dữ liệu `BigDecimal` và `RoundingMode.HALF_UP` để chống sai số tiền tệ.
```

## 3. Minh chứng chạy thực tế (Log phản hồi từ AI)

```text
Tuyệt vời, bài toán liên quan đến tài chính cần một sự tỉ mỉ tối đa. Dưới đây là luồng suy luận (Chain-of-thought) và mã nguồn của tôi:

### BƯỚC 1: Phân tích công thức và trình tự
- `Step 1 (Base Amount)`: Sum(Item.Price * (1 - Item.DiscountRate) * Quantity)
- `Step 2 (After Coupon)`: Nếu Base >= 500k -> Coupon_Discount = Min(Base * 10%, 100k). Amount_After_Coupon = Base - Coupon_Discount.
- `Step 3 (After Loyalty)`: Amount_After_Loyalty = Amount_After_Coupon * (1 - Loyalty_Rate).
- `Step 4 (Add VAT)`: Amount_After_VAT = Amount_After_Loyalty * 1.1.
- `Step 5 (Add Shipping)`: Nếu Amount_After_Loyalty > 1,000,000 -> Ship = 0. Ngược lại: Ship = 30k + Max(0, Distance - 10) * 5k. 
- `Final Total` = Amount_After_VAT + Ship.

### BƯỚC 2: Dry-run (Tính tay ca kiểm thử)
1. **Tính tiền gốc (Step 1):**
   - Sản phẩm A: 400,000 * (1 - 0.1) = 360,000 / sp. Tổng A = 360,000 * 2 = 720,000.
   - Sản phẩm B: 300,000 * 1 = 300,000.
   - Tổng tiền gốc (Base) = 720,000 + 300,000 = 1,020,000 VND.
2. **Tính Coupon (Step 2):**
   - Base = 1,020,000 >= 500,000 (Đủ điều kiện). Mức giảm = 1,020,000 * 10% = 102,000. Nhưng giới hạn Max là 100,000. Nên Coupon_Discount = 100,000.
   - Tiền sau Coupon = 1,020,000 - 100,000 = 920,000 VND.
3. **Tính Loyalty (Step 3):**
   - Khách hạng Gold (giảm 5%). Loyalty_Discount = 920,000 * 5% = 46,000.
   - Tiền sau Loyalty = 920,000 - 46,000 = 874,000 VND.
4. **Tính VAT (Step 4):**
   - Tiền VAT = 874,000 * 10% = 87,400.
   - Tiền sau VAT = 874,000 + 87,400 = 961,400 VND.
5. **Tính Shipping (Step 5):**
   - Kiểm tra Freeship: 874,000 < 1,000,000 (Không được Freeship).
   - Distance = 12km. Ship = 30,000 + (12 - 10)*5,000 = 30,000 + 10,000 = 40,000 VND.
6. **Tổng tiền cuối cùng (Final Total):**
   - Final Total = 961,400 + 40,000 = **1,001,400 VND**.

### BƯỚC 3: Mã nguồn Java OrderCalculator

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class OrderCalculator {

    private static final BigDecimal HUNDRED = new BigDecimal("100");
    private static final BigDecimal COUPON_LIMIT = new BigDecimal("100000");
    private static final BigDecimal COUPON_THRESHOLD = new BigDecimal("500000");
    private static final BigDecimal FREESHIP_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIP_FEE = new BigDecimal("30000");
    private static final BigDecimal EXTRA_SHIP_FEE_PER_KM = new BigDecimal("5000");
    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");

    public BigDecimal calculateTotal(Order order) {
        // 1. Tính tổng gốc (sau Product Discount)
        BigDecimal baseAmount = BigDecimal.ZERO;
        for (OrderItem item : order.getItems()) {
            BigDecimal discountMultiplier = BigDecimal.ONE.subtract(item.getDiscountRate());
            BigDecimal itemTotal = item.getPrice().multiply(discountMultiplier).multiply(new BigDecimal(item.getQuantity()));
            baseAmount = baseAmount.add(itemTotal);
        }

        // 2. Tính Coupon
        BigDecimal amountAfterCoupon = baseAmount;
        if (order.hasCoupon() && baseAmount.compareTo(COUPON_THRESHOLD) >= 0) {
            BigDecimal potentialDiscount = baseAmount.multiply(new BigDecimal("0.10"));
            BigDecimal actualDiscount = potentialDiscount.min(COUPON_LIMIT);
            amountAfterCoupon = baseAmount.subtract(actualDiscount);
        }

        // 3. Tính Loyalty
        BigDecimal loyaltyRate = getLoyaltyRate(order.getCustomerTier());
        BigDecimal loyaltyDiscount = amountAfterCoupon.multiply(loyaltyRate);
        BigDecimal amountAfterLoyalty = amountAfterCoupon.subtract(loyaltyDiscount);

        // 4. Tính VAT
        BigDecimal vatAmount = amountAfterLoyalty.multiply(VAT_RATE);
        BigDecimal amountAfterVat = amountAfterLoyalty.add(vatAmount);

        // 5. Tính Shipping
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (amountAfterLoyalty.compareTo(FREESHIP_THRESHOLD) <= 0) { // Không được Freeship
            shippingFee = BASE_SHIP_FEE;
            if (order.getDistanceKm() > 10) {
                BigDecimal extraDistance = new BigDecimal(order.getDistanceKm() - 10);
                shippingFee = shippingFee.add(extraDistance.multiply(EXTRA_SHIP_FEE_PER_KM));
            }
        }

        // Tổng cuối cùng
        BigDecimal finalTotal = amountAfterVat.add(shippingFee);
        
        // Làm tròn 0 chữ số thập phân, theo quy tắc kế toán chuẩn
        return finalTotal.setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal getLoyaltyRate(String tier) {
        if ("Gold".equalsIgnoreCase(tier)) return new BigDecimal("0.05");
        if ("Platinum".equalsIgnoreCase(tier)) return new BigDecimal("0.10");
        return BigDecimal.ZERO;
    }
}
```
```
