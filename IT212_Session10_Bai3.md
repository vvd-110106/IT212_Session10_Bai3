# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## Mục tiêu

Thiết kế Prompt để yêu cầu Antigravity phân tích đoạn mã nguồn CartService.java đã được index, phát hiện lỗ hổng logic và tự động sinh danh sách Business Rules theo chuẩn SRS nhằm hỗ trợ đội phát triển vá lỗi.

---

## Lần chạy 1

### Prompt gửi cho AI

```text
Bạn là Senior System Analyst (SA) với nhiều năm kinh nghiệm trong việc phân tích mã nguồn Java và xây dựng tài liệu Software Requirements Specification (SRS).

Hệ thống Antigravity đã index toàn bộ source code của dự án Guai-api, bao gồm CartService.java cùng các Repository, Entity và Inventory liên quan.

## Vai trò (Role)

Bạn đóng vai trò là System Analyst chịu trách nhiệm rà soát nghiệp vụ của module Cart.

## Mục tiêu (Objective)

Hãy phân tích đoạn mã nguồn CartService.java và thực hiện đồng thời hai nhiệm vụ sau:

1. Phát hiện tất cả các lỗ hổng logic đang tồn tại trong phương thức addToCart().
2. Sinh danh sách Business Rules theo chuẩn SRS để đội phát triển sử dụng làm căn cứ sửa lỗi.

## Ngữ cảnh (Context)

Module Cart cho phép người dùng thêm sản phẩm vào giỏ hàng.

Hiện tại phương thức addToCart() chỉ:

- Kiểm tra sản phẩm có tồn tại.
- Kiểm tra CartItem đã tồn tại hay chưa.
- Nếu tồn tại thì cộng thêm số lượng.
- Nếu chưa tồn tại thì tạo mới.
- Lưu dữ liệu vào CartRepository.

Hệ thống quản lý tồn kho (Inventory) nhưng đoạn code hiện tại chưa thể hiện đầy đủ việc kiểm tra dữ liệu đầu vào.

## Ràng buộc (Constraints)

Khi phân tích, bắt buộc kiểm tra và chỉ ra các lỗ hổng sau nếu có:

- quantity nhỏ hơn hoặc bằng 0.
- quantity là số âm.
- quantity vượt quá số lượng tồn kho.
- Tổng số lượng sau khi cộng vào giỏ vượt quá tồn kho.
- Product đã hết hàng.
- Người dùng thêm sản phẩm không tồn tại.
- Thiếu kiểm tra dữ liệu đầu vào.
- Các trường hợp có thể gây lỗi hoặc mất tính toàn vẹn dữ liệu.

Sau khi phân tích, hãy sinh danh sách Business Rules theo chuẩn SRS.

Mỗi Business Rule phải bao gồm:

- Rule ID
- Rule Name
- Description
- Condition
- System Action

## Định dạng (Output Format)

Kết quả gồm hai phần:

Phần 1:
Danh sách các lỗ hổng logic được phát hiện.

Phần 2:
Danh sách Business Rules theo chuẩn SRS ở dạng bảng Markdown.

Không sửa trực tiếp mã nguồn.
Chỉ tập trung phân tích nghiệp vụ và xây dựng tài liệu.
```

### AI Response (Phản hồi của AI)

```text
# Phân tích lỗ hổng logic

Sau khi phân tích CartService.java, hệ thống phát hiện các lỗ hổng sau:

1. Không kiểm tra quantity nhỏ hơn hoặc bằng 0.
Người dùng có thể truyền giá trị 0 hoặc số âm, dẫn đến dữ liệu giỏ hàng không hợp lệ.

2. Không kiểm tra quantity vượt quá tồn kho.
Người dùng có thể thêm số lượng lớn hơn số lượng sản phẩm hiện có.

3. Không kiểm tra tổng số lượng sau khi cộng.
Nếu sản phẩm đã tồn tại trong giỏ hàng, việc cộng thêm quantity có thể làm tổng số lượng vượt quá Inventory.

4. Không kiểm tra sản phẩm đã hết hàng.
Hệ thống vẫn cho phép thêm sản phẩm có tồn kho bằng 0.

5. Thiếu kiểm tra dữ liệu đầu vào.
Không kiểm tra quantity có hợp lệ trước khi xử lý.

6. Không có xử lý ngoại lệ cho trường hợp vượt quá tồn kho.
Điều này có thể làm dữ liệu giỏ hàng không phản ánh đúng trạng thái hàng hóa thực tế.

---

# Business Rules (SRS)

| Rule ID | Rule Name | Description | Condition | System Action |
|----------|-----------|-------------|-----------|---------------|
| BR-01 | Validate Quantity | Số lượng sản phẩm phải lớn hơn 0. | quantity <= 0 | Từ chối yêu cầu và trả về thông báo lỗi. |
| BR-02 | Check Product Exists | Chỉ cho phép thêm sản phẩm tồn tại. | Không tìm thấy Product | Trả về lỗi "Product not found". |
| BR-03 | Check Inventory | Không cho phép thêm số lượng vượt quá tồn kho. | quantity > inventory | Từ chối yêu cầu và thông báo số lượng tồn kho hiện tại. |
| BR-04 | Validate Total Quantity | Tổng số lượng trong giỏ hàng không được vượt quá tồn kho. | currentQuantity + quantity > inventory | Không cập nhật CartItem và trả về thông báo lỗi. |
| BR-05 | Product Out Of Stock | Không cho phép thêm sản phẩm đã hết hàng. | inventory = 0 | Từ chối thêm vào giỏ hàng. |
| BR-06 | Save Cart Item | Chỉ lưu CartItem khi tất cả điều kiện hợp lệ. | Tất cả điều kiện đều đúng | Lưu dữ liệu vào CartRepository. |
| BR-07 | Data Integrity | Dữ liệu giỏ hàng phải luôn đồng bộ với số lượng tồn kho. | Có thay đổi Inventory | Kiểm tra lại dữ liệu trước khi lưu. |
| BR-08 | Exception Handling | Các lỗi nghiệp vụ phải được xử lý rõ ràng và trả về mã lỗi phù hợp. | Xảy ra lỗi nghiệp vụ | Trả về HTTP Status Code và thông báo lỗi tương ứng. |
```

---

## Kết luận

Prompt đã yêu cầu AI thực hiện đồng thời hai nhiệm vụ:

- Phân tích và phát hiện các lỗ hổng logic trong phương thức `addToCart()`.
- Sinh danh sách **Business Rules** theo chuẩn SRS để làm cơ sở cho đội phát triển triển khai bản vá.

Các Business Rules được xây dựng đã bổ sung đầy đủ các quy tắc kiểm tra dữ liệu đầu vào, kiểm tra tồn kho, xử lý ngoại lệ và đảm bảo tính toàn vẹn dữ liệu của hệ thống.