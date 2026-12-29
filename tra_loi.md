# Trả lời S11-N2 — Phần đầu trang nhà thi đấu cầu lông Lông Vũ

## 1. Chiều cao phần đầu trang (`.site-header`) theo từng bề rộng
- **390 px:** `[điền số đo px thực tế, đối chiếu đề: ~168 px]`
- **768 px:** `[điền số đo px thực tế, đối chiếu đề: ~113.6 px]`
- **1024 px:** `[điền số đo px thực tế, đối chiếu đề: ~72 px]`
- **1280 px:** `[điền số đo px thực tế]`

## 2. Bề rộng nhỏ nhất (từ `768 px` kéo dần) mà ba khối nằm gọn một hàng & lý do khác `768 px`
- **Bề rộng nhỏ nhất:** `[điền số đo px thực tế khi kéo trên Responsive ở chế độ thiết bị]`
- **Giải thích vì sao khác `768 px`:** Tại `768 px`, khối `@media (min-width: 768px)` bắt đầu có hiệu lực (`flex-wrap: wrap`, `justify-content: space-between`, `align-items: center`), nhưng tổng bề rộng tối thiểu của tên/thương hiệu, ô tìm kiếm/nút tìm sân và danh sách liên kết (cùng `gap` và `padding`) vẫn vượt quá `768 px` nên một khối bị đẩy xuống dòng. Chỉ khi kéo bề rộng đủ lớn để tổng kích thước các khối flex con nằm vừa trong một hàng thì cả ba khối mới cùng nằm trên một dòng.