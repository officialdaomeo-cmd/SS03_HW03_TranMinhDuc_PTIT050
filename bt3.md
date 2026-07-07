# BÀI 3: Thiết kế Prompt

## Dò lỗi logic và tái cấu trúc Business Rules cho Cart Module

### Bối cảnh

Trong module Giỏ hàng của `Guai-api`, đoạn code `CartService.java` xử lý thêm sản phẩm vào giỏ hàng nhưng chưa kiểm tra đầy đủ các ràng buộc nghiệp vụ quan trọng. Đặc biệt, biến `quantity` có thể bị âm hoặc bằng 0, và tổng số lượng sản phẩm trong giỏ có thể vượt quá tồn kho thực tế của sản phẩm.

Vì hệ thống đã được Antigravity index toàn bộ mã nguồn, prompt cần tận dụng khả năng đọc ngữ cảnh repository để AI không chỉ nhận xét đoạn code cục bộ, mà còn truy vết sang `Product`, `ProductRepository`, `CartRepository`, entity tồn kho, exception handler và các API liên quan. Mục tiêu là vừa phát hiện lỗ hổng logic, vừa chuyển hóa thành **Business Rules** theo chuẩn SRS để Dev có căn cứ sửa code.

### Prompt đưa vào Antigravity

```text
Bạn là một Senior System Analyst kiêm Code Reviewer trong dự án Guai-api.
Workspace hiện tại đã được Antigravity index toàn bộ mã nguồn.

Nhiệm vụ của bạn là phân tích logic nghiệp vụ của module Giỏ hàng (Cart), tập trung vào hàm addToCart trong CartService.java.

Đoạn code cần chú ý:

@Service
public class CartService {

    @Autowired
    private CartRepository cartRepository;

    @Autowired
    private ProductRepository productRepository;

    public void addToCart(Long userId, Long productId, int quantity) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));

        CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);
        if (item != null) {
            item.setQuantity(item.getQuantity() + quantity);
        } else {
            item = new CartItem(userId, productId, quantity);
        }
        cartRepository.save(item);
    }
}

Hãy thực hiện đồng thời 2 tác vụ sau:

## Tác vụ 1: Dò lỗi logic trong code hiện tại

Hãy phân tích đoạn code trên trong ngữ cảnh toàn repository và chỉ ra các lỗ hổng logic có thể gây sai nghiệp vụ hoặc lỗi dữ liệu.

Bắt buộc kiểm tra các vấn đề sau:
- quantity có thể bằng 0 hoặc âm nhưng vẫn được thêm vào giỏ.
- quantity mới khi cộng với quantity cũ trong CartItem có thể vượt quá số lượng tồn kho của Product.
- Product có tồn tại nhưng tồn kho bằng 0 vẫn có thể bị thêm vào giỏ.
- userId hoặc productId null có thể gây lỗi hoặc dữ liệu không hợp lệ.
- Không kiểm tra quyền sở hữu giỏ hàng hoặc trạng thái người dùng nếu repository có thông tin liên quan.
- Có nguy cơ race condition khi nhiều request đồng thời thêm cùng một sản phẩm vào giỏ.
- Có thiếu transaction boundary hay locking không nếu thao tác cập nhật quantity cần tính nhất quán.

Với mỗi lỗ hổng, hãy ghi rõ:
- Mô tả lỗi.
- Điều kiện kích hoạt.
- Hậu quả nghiệp vụ.
- File/class/method liên quan làm bằng chứng.
- Mức độ nghiêm trọng: Critical, High, Medium, Low.
- Gợi ý hướng vá.

Không được suy đoán tùy tiện. Nếu không tìm thấy field tồn kho trong Product hoặc không tìm thấy logic kiểm tra inventory trong repository/service khác, hãy ghi rõ "Chưa xác định trong mã nguồn" hoặc "Gap cần bổ sung".

## Tác vụ 2: Xuất Business Rules theo chuẩn SRS

Dựa trên các lỗ hổng logic đã phát hiện, hãy tái cấu trúc thành danh sách Quy tắc nghiệp vụ (Business Rules) cho module Cart để bộ phận Dev có căn cứ thực hiện bản vá.

Mỗi Business Rule phải có định dạng:
- BR ID: CART-BR-xx
- Tên quy tắc
- Mô tả quy tắc
- Điều kiện áp dụng
- Kết quả mong đợi
- Exception/Error message đề xuất
- Priority
- Source/Evidence
- Implementation Note cho Dev

Bắt buộc có ít nhất các Business Rules sau:

1. CART-BR-01 - Số lượng thêm vào giỏ phải là số nguyên dương
   - quantity phải lớn hơn 0.
   - Nếu quantity <= 0, hệ thống phải từ chối request.

2. CART-BR-02 - Sản phẩm phải tồn tại trước khi thêm vào giỏ
   - Nếu productId không tồn tại, hệ thống trả lỗi phù hợp.

3. CART-BR-03 - Không được thêm sản phẩm đã hết hàng
   - Nếu tồn kho bằng 0, hệ thống phải từ chối thêm vào giỏ.

4. CART-BR-04 - Tổng số lượng trong giỏ không được vượt quá tồn kho
   - Nếu người dùng đã có sản phẩm trong giỏ, hệ thống phải tính newQuantity = currentQuantity + requestedQuantity.
   - Nếu newQuantity > inventoryQuantity, hệ thống phải từ chối request.

5. CART-BR-05 - Dữ liệu định danh người dùng và sản phẩm không được null
   - userId và productId phải hợp lệ trước khi truy vấn repository.

6. CART-BR-06 - Cập nhật giỏ hàng phải đảm bảo nhất quán dữ liệu
   - Nếu có nguy cơ concurrent update, hãy đề xuất transaction, optimistic locking hoặc database constraint phù hợp.

## Định dạng đầu ra bắt buộc

Hãy trả về bằng Markdown theo cấu trúc sau:

# Cart Module Logic Review & Business Rules

## 1. Scope
Mô tả phạm vi review.

## 2. Code Evidence
Bảng liệt kê file/class/method đã đọc, vai trò của từng file trong luồng Cart.

## 3. Logic Gaps / Bugs Found
Bảng gồm:
- ID
- Issue
- Trigger
- Business Impact
- Severity
- Evidence
- Suggested Fix

## 4. Business Rules for SRS
Bảng gồm:
- BR ID
- Rule Name
- Description
- Condition
- Expected Behavior
- Exception/Error Response
- Priority
- Source/Evidence
- Implementation Note

## 5. Suggested Patch Direction
Mô tả ngắn hướng sửa code cho CartService, ví dụ:
- Validate quantity > 0 trước khi truy vấn/cập nhật.
- Lấy thông tin tồn kho từ Product.
- Tính newQuantity trước khi save.
- Nếu newQuantity vượt tồn kho thì throw exception.
- Đặt @Transactional cho addToCart nếu cần.
- Cân nhắc optimistic locking nếu inventory/cart update có cạnh tranh đồng thời.

## 6. Open Questions
Liệt kê các điểm cần xác nhận với BA/Dev nếu mã nguồn hiện tại chưa đủ thông tin, ví dụ:
- Field tồn kho trong Product tên chính xác là gì?
- Có cho phép giữ hàng ngay khi thêm vào giỏ không, hay chỉ kiểm tra tồn kho tại checkout?
- Có giới hạn số lượng tối đa mỗi sản phẩm trong giỏ không?
- Có cần kiểm tra trạng thái sản phẩm active/inactive không?

Viết bằng tiếng Việt, rõ ràng, theo phong cách tài liệu SRS và có thể chuyển trực tiếp cho Dev làm căn cứ sửa lỗi.
```

### Kết luận

Prompt trên buộc Antigravity thực hiện cả hai vai trò: kiểm duyệt logic code và tái cấu trúc kết quả thành Business Rules. Nhờ đó, AI không chỉ nói "thiếu kiểm tra tồn kho" một cách chung chung, mà phải chỉ ra điều kiện lỗi, hậu quả nghiệp vụ, bằng chứng trong mã nguồn và quy tắc SRS cụ thể để Dev triển khai bản vá.
