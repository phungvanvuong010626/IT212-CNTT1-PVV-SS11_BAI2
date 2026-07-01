Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

1. Phân tích lỗ hổng của prompt thô sơ

Prompt cũ:

"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

Lỗ hổng:

Không chỉ định vai trò của AI nên kết quả dễ mang tính chung chung.
Không nêu mục tiêu cụ thể (chỉ giải thích hay vừa giải thích vừa sinh Javadoc).
Thiếu ngữ cảnh nghiệp vụ nên AI không hiểu ý nghĩa của các biến.
Không có ràng buộc về việc ánh xạ các biến (b=1 là Silver, b=2 là Gold, c là voucher freeship).
Không quy định định dạng đầu ra, dẫn đến AI có thể chỉ giải thích mà không thêm Javadoc hoặc comment đầy đủ.
Dễ khiến AI diễn giải sai logic nghiệp vụ hoặc tạo comment không phù hợp với dự án. 2. Prompt tối ưu
Đóng vai Senior Java Developer kiêm Software Architect có nhiều kinh nghiệm bảo trì hệ thống Enterprise.

Nhiệm vụ:
Phân tích đoạn mã Java dưới đây, giải thích chính xác logic nghiệp vụ và bổ sung tài liệu giúp đội phát triển dễ bảo trì.

Ngữ cảnh:
Đây là hàm tính toán chiết khấu trong hệ thống thương mại điện tử TechShop. Mã nguồn được bàn giao từ lập trình viên cũ, không có comment, tên biến rất khó hiểu.

Ràng buộc:

- Sử dụng Java 17.
- Không thay đổi logic xử lý của chương trình.
- Ánh xạ ý nghĩa các biến:
  - b = 1 → Khách hàng Silver
  - b = 2 → Khách hàng Gold
  - c → Voucher miễn phí vận chuyển (Free Shipping Voucher)
- Đổi tên các biến sang tên có ý nghĩa.
- Sinh Javadoc chuẩn cho class và phương thức.
- Thêm comment inline cho các đoạn xử lý phức tạp.
- Giải thích ngắn gọn ý nghĩa của thuật toán trước khi sinh code.

Định dạng đầu ra:

1. Giải thích chức năng của hàm.
2. Bảng ánh xạ tên biến cũ → tên biến mới.
3. Mã nguồn Java hoàn chỉnh có Javadoc và comment inline.
4. Không thay đổi kết quả xử lý của chương trình.

Đoạn mã cần xử lý:

```java
public double cD(double a, int b, boolean c){
    double d = a;
    if(b == 1){
        d *= 0.95;
    }else if(b == 2){
        d *= 0.90;
    }
    if(c){
        d -= 30000;
    }
    return d;
}
```

3. Kết quả AI sinh ra
   /\*\*

- Lớp tính toán chiết khấu cho đơn hàng.
-
- <p>Quy tắc nghiệp vụ:
- <ul>
-     <li>Khách hàng Silver được giảm 5%.</li>
-     <li>Khách hàng Gold được giảm 10%.</li>
-     <li>Nếu có voucher miễn phí vận chuyển thì giảm thêm 30.000 VNĐ.</li>
- </ul>
   */
  public class DiscountCalculator {

      /**
       * Tính số tiền sau khi áp dụng các chương trình ưu đãi.
       *
       * @param orderAmount Giá trị đơn hàng ban đầu.
       * @param customerLevel
       *        1 = Silver
       *        2 = Gold
       * @param hasFreeShippingVoucher
       *        true nếu khách hàng có voucher miễn phí vận chuyển.
       * @return Số tiền cuối cùng sau khi áp dụng giảm giá.
       */
      public double calculateDiscount(double orderAmount,
                                      int customerLevel,
                                      boolean hasFreeShippingVoucher) {

          double finalAmount = orderAmount;

          // Giảm giá theo hạng thành viên
          if (customerLevel == 1) {
              finalAmount *= 0.95;
          } else if (customerLevel == 2) {
              finalAmount *= 0.90;
          }

          // Áp dụng voucher miễn phí vận chuyển
          if (hasFreeShippingVoucher) {
              finalAmount -= 30000;
          }

          return finalAmount;
      }

  }
