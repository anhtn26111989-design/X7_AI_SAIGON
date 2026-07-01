# BrandShot — Công cụ tạo ảnh thương hiệu miễn phí

Ngày: 2026-07-01
Trạng thái: Đã duyệt thiết kế, sẵn sàng lập kế hoạch triển khai.

## 1. Tóm tắt & mục tiêu

BrandShot là một web app **miễn phí, không cần đăng nhập**, cho phép các doanh nghiệp nhỏ (bất động sản, spa, hoặc bất kỳ khách hàng nào khác) chọn 1 mẫu thiết kế (template) có sẵn, điền thông tin (tiêu đề, giá, liên hệ...) và logo/ảnh của họ, rồi ghép ra một ảnh marketing chuyên nghiệp để tải về và đăng lên Facebook/Zalo.

Mục đích kinh doanh: công cụ **lead magnet** — miễn phí hoàn toàn, không thu phí, dùng để thu hút và tạo thiện cảm với khách hàng tiềm năng của chủ sản phẩm.

**Phạm vi MVP:** chỉ xử lý ảnh tĩnh. Video được cân nhắc cho phiên bản sau, không nằm trong phạm vi thiết kế này.

## 2. Người dùng & luồng sử dụng

Không có khái niệm tài khoản/đăng nhập. Bất kỳ ai truy cập web đều dùng được ngay.

Luồng chính (trang công cụ, sau khi vào từ landing page):

1. **Chọn ngành** — Bất động sản / Spa / Khác.
2. **Chọn template** — xem lưới các mẫu thiết kế có sẵn trong ngành đã chọn (thumbnail).
3. **Chọn ảnh nền** — tự upload ảnh của mình, hoặc chọn từ thư viện ảnh mẫu có sẵn.
4. **Điền thông tin** — form các trường text theo template (ví dụ BĐS: tiêu đề, giá, diện tích, địa chỉ, SĐT; Spa: tên dịch vụ, giá, khuyến mãi, SĐT; Khác: slogan, tên, liên hệ) + upload logo riêng.
5. **Xem trước trực tiếp (live preview)** — canvas cập nhật ngay khi gõ/upload. Bố cục **cố định theo template**, người dùng chỉ điền vào ô có sẵn, không kéo-thả tự do vị trí.
6. **Tải ảnh về** — nút "Tải ảnh xuống" xuất file PNG, tỉ lệ vuông 1:1, kích thước 1080×1080px, tải thẳng về máy.

## 3. Kiến trúc kỹ thuật

**Web app tĩnh, hoàn toàn client-side, không backend, không database.**

- **Frontend**: React + Vite.
- **Canvas compositing**: Fabric.js — ghép layer ảnh nền → logo → khung overlay → text lên `<canvas>`, xuất ra ảnh cuối.
- **Hosting**: static hosting miễn phí (Vercel/Cloudflare Pages/Netlify) — deploy là chạy, không cần server để bảo trì.
- **Template assets**: ảnh thư viện mẫu + font đóng gói tĩnh trong bundle hoặc CDN.
- **Không lưu trữ dữ liệu người dùng ở đâu cả**: ảnh nền và logo khách upload chỉ tồn tại trong bộ nhớ trình duyệt (qua `FileReader`/object URL), biến mất khi đóng tab. Không tracking ảnh, không tài khoản, không cơ sở dữ liệu.

Lý do chọn kiến trúc này: công cụ miễn phí ưu tiên chi phí vận hành gần bằng 0, launch nhanh, và "ảnh không rời khỏi máy khách" là một điểm tin cậy/riêng tư được dùng làm nội dung marketing (xem mục 6).

## 4. Hệ thống template

Mỗi template là 1 file JSON tĩnh định nghĩa layout cố định + danh sách field cần điền. Thêm template mới = thêm 1 file JSON + thumbnail, không cần sửa code logic render.

```json
{
  "id": "bds-nha-pho-01",
  "category": "bat-dong-san",
  "name": "Nhà phố hiện đại",
  "thumbnail": "/templates/bds-nha-pho-01/thumb.jpg",
  "canvasRatio": "1:1",
  "fields": [
    { "key": "title", "label": "Tiêu đề", "type": "text", "maxLength": 60, "default": "" },
    { "key": "price", "label": "Giá", "type": "text", "maxLength": 20 },
    { "key": "area", "label": "Diện tích", "type": "text", "maxLength": 20 },
    { "key": "address", "label": "Địa chỉ", "type": "text", "maxLength": 60 },
    { "key": "phone", "label": "Số điện thoại", "type": "text", "maxLength": 20 },
    { "key": "logo", "label": "Logo", "type": "image" },
    { "key": "background", "label": "Ảnh nền", "type": "image", "required": true }
  ],
  "layout": {
    "background": { "x": 0, "y": 0, "width": 1080, "height": 1080 },
    "logo": { "x": 24, "y": 24, "width": 88, "height": 88, "shape": "pill" },
    "overlayBar": { "x": 24, "y": 780, "width": 1032, "height": 276, "style": "card-white-rounded" },
    "title": { "font": "Poppins-Bold", "size": 34 },
    "price": { "font": "Poppins-Bold", "size": 26, "badge": true }
  }
}
```

- 3 nhóm ngành cho MVP: **Bất động sản**, **Spa**, **Khác** — mỗi nhóm là 1 thư mục chứa nhiều template JSON + thumbnail.
- Field `type: "image"` (logo, background) được Fabric.js load thành `fabric.Image` đặt đúng vị trí/kích thước theo `layout`.
- `background` là field bắt buộc (`required: true`); `logo` không bắt buộc.

## 5. Xử lý ảnh & xuất file

- Render toàn bộ layer (ảnh nền → logo → overlay card → text) lên 1 `<canvas>` kích thước thực 1080×1080px (đủ nét cho Facebook/Zalo).
- **Ảnh nền do khách upload**: đọc qua `FileReader` → `fabric.Image.fromURL` (dùng object URL cục bộ, không upload lên đâu) → tự động crop/cover cho vừa khung 1:1 (giữ tỉ lệ, cắt phần dư, tương tự CSS `object-fit: cover`).
- **Ảnh từ thư viện mẫu**: load trực tiếp từ file tĩnh trong bundle/CDN.
- **Logo**: cùng cơ chế FileReader, tự resize vừa khung logo (giữ tỉ lệ, giữ nền trong suốt nếu là PNG).
- **Xuất file**: `canvas.toDataURL('image/png')` hoặc `toBlob` → tạo link tải (`<a download>`) → khách bấm "Tải ảnh xuống" là lưu về máy, không qua server.

## 6. Xử lý lỗi

- **Thiếu field bắt buộc** (ảnh nền): nút "Tải ảnh xuống" bị disable, hiển thị gợi ý field còn thiếu. Field không bắt buộc (ví dụ logo) có thể để trống.
- **File ảnh quá nặng/sai định dạng**: giới hạn client-side (tối đa 10MB, chỉ nhận JPG/PNG/WebP), báo lỗi ngay dưới ô upload, không làm crash canvas.
- **Text quá dài tràn khung**: giới hạn `maxLength` theo field (khai báo trong template JSON) + auto-shrink font nếu vẫn tràn khung cố định.
- **Trình duyệt cũ không hỗ trợ Canvas/FileReader**: hiển thị thông báo yêu cầu dùng trình duyệt mới hơn (Chrome/Edge/Firefox/Safari bản gần đây); không cần polyfill phức tạp.

## 7. Kiểm thử

- **Unit test** cho phần logic thuần: đọc/validate template JSON, tính auto-crop/cover ảnh nền theo tỉ lệ khung, auto-shrink font khi tràn, validate field (bắt buộc, giới hạn ký tự, định dạng file).
- **Checklist thủ công** trước khi ra mắt mỗi template mới: chọn ngành → chọn template → upload ảnh nền → điền đủ/thiếu field → upload logo → tải ảnh xuống → mở file kiểm tra đúng bố cục, không tràn chữ, không méo ảnh.
- **Kiểm tra đa trình duyệt/thiết bị**: Chrome, Edge, Safari (đặc biệt iOS Safari vì khách BĐS/spa hay upload ảnh từ điện thoại).
- Không cần E2E tự động (Playwright/Cypress) cho MVP — app không có backend, không có trạng thái phức tạp, checklist thủ công đủ hiệu quả so với chi phí xây dựng.

## 8. Thiết kế giao diện (UI)

**Hai file mockup dưới đây là nguồn tham chiếu UI chính thức, bắt buộc**, đã được duyệt và phải dùng làm căn cứ khi code lại bằng React (không tự sáng tạo layout/màu sắc khác):

- Giao diện công cụ (app UI): `D:\7X_AI_SAIGON_2\mockups\style-3-playful.html`
- Trang giới thiệu (landing page): `D:\7X_AI_SAIGON_2\mockups\landing-page.html`

Cả hai file đều là HTML/CSS thuần, tự chứa (không cần build), có thể mở trực tiếp bằng trình duyệt để xem chính xác từng chi tiết layout, khoảng cách, màu sắc trước khi chuyển thành component React.

### 8.1 Giao diện công cụ — `mockups/style-3-playful.html`

Phong cách **Playful / Canva-style**, được chọn sau khi so sánh với 2 phương án khác (`style-1-minimal.html` — Minimal/SaaS, `style-2-luxury.html` — Luxury/Sang trọng, cả hai không chọn).

Design tokens (lấy trực tiếp từ file mockup, dùng làm chuẩn khi implement):

| Token | Giá trị |
| --- | --- |
| Font | `Poppins` (400/500/600/700), qua Google Fonts |
| Màu chữ chính | `#1F2937` |
| Màu chữ phụ (muted) | `#6B7280` |
| Nền trang | `#FFF7F0` |
| Accent hồng | `#FF5C8A` |
| Accent tím | `#8B5CF6` |
| Accent cam | `#FFA53E` |
| Gradient chính | `linear-gradient(90deg, #FF5C8A, #8B5CF6)` |
| Bo góc card | 20–28px |
| Bo góc input/nút | 14–20px, nút chính dạng pill (border-radius 16px trở lên) |
| Shadow card | `0 4px 14px – 0 6px 20px rgba(0,0,0,.06)` |

Cấu trúc màn hình chính (đã mô tả ở mục 2 — Luồng sử dụng):

- Header: logo (gradient text) + tab chuyển ngành (Bất động sản / Spa / Khác, tab active có nền gradient).
- Lưới template: card bo tròn 20px, thumbnail gradient, viền `outline` màu hồng khi được chọn.
- Khu vực editor: chia 2 cột — canvas preview (tỉ lệ 1:1, có sticker logo + overlay-bar bo tròn chứa text) bên trái, panel form (input bo tròn, ô upload dạng dashed border) bên phải, nút "Tải ảnh xuống" full-width dùng gradient chính.

### 8.2 Trang giới thiệu — `mockups/landing-page.html`

Cấu trúc dạng "sales page" tham khảo từ <https://www.phongmenlyai.com/> (đã phân tích: Hero → uy tín → vấn đề khách hàng → giá trị cốt lõi → tính năng → testimonial → CTA → FAQ → footer), nhưng **dùng cùng bộ design tokens Playful ở mục 8.1** (không dùng tông tối-vàng của trang gốc), để đồng bộ hoàn toàn với giao diện công cụ.

Thứ tự section trong file mockup, phải giữ nguyên khi implement:

1. **Header** — sticky, logo (gradient text) + nav link + nút CTA "Dùng miễn phí" (pill, gradient).
2. **Hero** — badge "Miễn phí — Không cần đăng nhập", headline 2 màu (chữ thường + chữ gradient), mô tả ngắn, 2 CTA (primary gradient + ghost outline), khung mockup ảnh xem trước bo góc 28px có shadow lớn.
3. **Thanh trust/số liệu** — 4 số liệu ngắn (100% miễn phí, 0 tài khoản, 3 nhóm ngành, 30 giây), chữ số dùng gradient text.
4. **Vấn đề khách hàng thường gặp** — 3 card pain-point, icon emoji trong khung bo góc gradient nhạt.
5. **Cách hoạt động** — 3 bước, khớp đúng luồng ở mục 2 (chọn mẫu & ảnh nền → điền thông tin & logo → tải ảnh về), mỗi bước có số thứ tự tròn nền gradient.
6. **Giới thiệu 3 nhóm ngành** — card cho Bất động sản / Spa / Ngành khác, thumbnail gradient + mô tả ngắn.
7. **Khối cam kết riêng tư** — "Ảnh của bạn không rời khỏi máy", nhấn mạnh kiến trúc client-side ở mục 3, nền gradient nhạt bo góc lớn.
8. **Testimonial** — 3 card đánh giá, avatar chữ cái đầu (không dùng ảnh thật). **Nội dung hiện tại là minh hoạ cho mockup** (có ghi chú ngay trong trang) — bắt buộc thay bằng đánh giá khách hàng thật trước khi lên production, không được giữ nội dung giả khi triển khai thật.
9. **CTA cuối trang** — khối full-width nền gradient, nút trắng chữ tím.
10. **FAQ** — 5 câu hỏi/trả lời dạng card, xem nội dung đầy đủ trong file mockup.
11. **Footer** — logo + dòng bản quyền ngắn.

Landing page **không có phần bảng giá/gói mua** vì sản phẩm hoàn toàn miễn phí — đây là điểm khác biệt có chủ đích so với trang tham khảo (vốn là trang bán khoá học có pricing/bonus stack).

### 8.3 Tên sản phẩm

Tên tạm dùng xuyên suốt thiết kế và mockup: **BrandShot**.

## 9. Ngoài phạm vi (Out of scope cho MVP)

- Xử lý video.
- Tài khoản người dùng, đăng nhập, lưu lịch sử ảnh đã tạo.
- Thu phí / gói trả phí.
- Cho phép khách tự thiết kế/tuỳ chỉnh bố cục template (kéo-thả tự do).
- Nhiều tỉ lệ xuất ảnh khác nhau (chỉ 1 tỉ lệ vuông 1:1 cho MVP).

## 10. Tài liệu tham khảo đã tạo trong quá trình thiết kế

- `mockups/style-1-minimal.html` — phương án Minimal/Modern SaaS (không chọn).
- `mockups/style-2-luxury.html` — phương án Luxury/Sang trọng (không chọn).
- `mockups/style-3-playful.html` — phương án Playful/Canva-style (**đã chọn**, dùng cho giao diện công cụ).
- `mockups/landing-page.html` — mockup trang giới thiệu, cấu trúc tham khảo từ phongmenlyai.com, màu sắc theo phong cách Playful đã chọn.
