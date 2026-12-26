# ẢnhLab AI Studio – Hybrid v2

## Đã có trong gói
- PWA giao diện tiếng Việt, cài lên màn hình chính khi host HTTPS.
- Chỉnh sáng/tương phản/bão hòa, xoay/lật và xuất PNG hoàn toàn trong trình duyệt.
- Kiểm tra WebGPU và nút tải pipeline Qwen Image Edit Turbo qua Diffusers.js preview.
- Chế độ Online gọi một endpoint AI do người dùng cung cấp; có xác nhận trước khi gửi ảnh.

## Giới hạn quan trọng
- Đây chưa phải dịch vụ AI online đã được host. Muốn dùng Online cần có máy chủ AI HTTPS tương thích API.
- Qwen Image 2.1 Turbo GGUF có dung lượng công bố khoảng 9.3 GB. Không khuyến nghị tải mô hình này trên iPhone trước khi kiểm tra Safari/WebGPU và dung lượng trống.
- Diffusers.js đang ở trạng thái preview. Tài liệu hiện khuyến nghị Chrome/Edge; hỗ trợ Safari/iOS phụ thuộc phiên bản và phần cứng.
- Nút AI cục bộ là thử nghiệm tích hợp, không cam kết chạy được trên iPhone. Nếu thất bại, các công cụ chỉnh sửa cơ bản vẫn hoạt động.
- Ảnh trong chế độ Online được gửi tới URL API do bạn nhập. Chỉ dùng máy chủ bạn tin cậy.

## Cài đặt
1. Upload toàn bộ nội dung thư mục này lên hosting HTTPS (GitHub Pages hoặc hosting tĩnh tương tự).
2. Mở URL bằng Safari > Chia sẻ > Thêm vào Màn hình chính.
3. Thử Offline trước. Trong Online, chỉ nhập endpoint khi đã có backend AI thực tế.

## Hợp đồng API Online
POST JSON:
`{"image":"data:image/jpeg;base64,...","prompt":"..."}`

Phản hồi JSON:
`{"image":"data:image/png;base64,..."}`

Máy chủ cần bật CORS cho domain website. Không đặt secret/API key trong HTML công khai.

## Tài liệu
- Diffusers.js: https://huggingface.co/blog/diffusersjs
- Mã nguồn: https://github.com/huggingface/diffusers.js
