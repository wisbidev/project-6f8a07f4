# Software Requirements Specification — aiteam Landing Page

| Field | Detail |
|---|---|
| **Project** | aiteam Landing Page |
| **Version** | 1.1 |
| **Status** | Draft |
| **Owner** | Product Manager |

---

## 1. Overview

One-page static landing page giới thiệu **aiteam** — nền tảng AI tự động build phần mềm thông qua Telegram. Trang web hiện đại, responsive, giàu animation, tập trung truyền tải giá trị sản phẩm, cách hoạt động, lợi ích và kêu gọi hành động join Telegram group.

Mục tiêu chính: chuyển đổi khách truy cập thành người dùng thử nghiệm qua Telegram.

---

## 2. Technology Stack

| Layer | Choice |
|---|---|
| **Framework** | Next.js (React) |
| **Styling** | Tailwind CSS |
| **Animation** | Framer Motion |
| **Deploy** | Static export (GitHub Pages / Vercel) |
| **CI/CD** | GitHub Actions |
| **Package Manager** | npm |

---

## 3. Actors

| Actor | Description |
|---|---|
| **Visitor** | Người dùng ghé thăm landing page, chưa biết đến aiteam |
| **User** | Người dùng đã click CTA và tham gia Telegram group |

Không có authentication, không có form nhập liệu, không có backend.

---

## 4. Functional Requirements

### FR1 — Thiết lập dự án và CI/CD

**Priority:** P1 / Chore

**Description:** Khởi tạo project boilerplate với Next.js + Tailwind CSS, cấu hình build script, deploy script và GitHub Actions workflow.

**Acceptance Criteria:**
- `npm run dev` chạy dev server thành công
- `npm run build` tạo static output thành công
- GitHub Actions CI workflow xanh (pass) trên mỗi push
- Có file `package.json`, `next.config.js`, `tailwind.config.*`, `postcss.config.*`
- Deploy script xuất ra thư mục `out/`

---

### FR2 — Hero Section

**Priority:** P1 / Feature

**Description:** Phần giới thiệu chính, chiếm toàn màn hình (full viewport height), thu hút sự chú ý ngay lập tức.

**Elements:**
- Headline chính: *"AI tự động build phần mềm qua Telegram"* (font lớn, bold)
- Sub-headline: giải thích ngắn gọn giá trị (1-2 dòng)
- CTA button: *"Tham gia Telegram ngay"* → dẫn đến `https://t.me/+lLyonpFHhCY2MGI1`
- Background: animated gradient + particle effect (Framer Motion)
- Floating elements nhẹ (parallax nhẹ khi scroll)

**Acceptance Criteria:**
- Responsive: mobile (stack), tablet/desktop (layout giữ nguyên)
- CTA button nổi bật (màu accent-blue hoặc accent-purple), hover effect
- Link Telegram mở tab mới
- Parallax/floating hoạt động mượt trên desktop

---

### FR3 — How It Works Section

**Priority:** P1 / Feature

**Description:** Mô tả quy trình 3 bước trực quan, giúp visitor hiểu ngay cách aiteam hoạt động.

**3 bước:**
1. **Gửi yêu cầu qua Telegram** — Người dùng nhắn tin mô tả ý tưởng / yêu cầu phần mềm
2. **AI phân tích & lập kế hoạch** — AI tự động phân tích, thiết kế kiến trúc, chia task
3. **AI tự động build & deploy** — AI viết code, kiểm thử, deploy lên môi trường production

**Mỗi bước có:** icon (SVG), tiêu đề, mô tả ngắn, hiệu ứng animation khi scroll vào viewport.

**Acceptance Criteria:**
- 3 bước hiển thị rõ ràng, responsive (mobile: dọc, desktop: ngang)
- Icon có animation nhẹ khi hover
- Có mũi tên hoặc đường kết nối giữa các bước (desktop)
- Sử dụng Framer Motion cho scroll-triggered animation

---

### FR4 — Tính năng nổi bật (Features Grid)

**Priority:** P1 / Feature

**Description:** Grid các tính năng cốt lõi của aiteam. Dạng card, mỗi card có icon, tiêu đề, mô tả ngắn.

**Tối thiểu 5 tính năng:**
| # | Tính năng | Mô tả |
|---|---|---|
| 1 | **Tự động hóa toàn bộ pipeline** | Từ ý tưởng → code → test → deploy, AI làm tất cả |
| 2 | **Hỗ trợ đa ngôn ngữ** | Build web, mobile, backend — bất kỳ stack nào |
| 3 | **Deploy 1-click** | Tự động deploy lên cloud, không cần cấu hình DevOps |
| 4 | **Real-time báo cáo qua Telegram** | Nhận thông báo tiến độ, kết quả ngay trong Telegram |
| 5 | **Chi phí thấp** | Tiết kiệm đến 90% thời gian và chi phí thuê dev |

**Acceptance Criteria:**
- Grid responsive: 1 cột (mobile), 2 cột (tablet), 3 cột (desktop)
- Mỗi card có hover effect (scale nhẹ + shadow elevation + border glow)
- Animation khi scroll vào viewport

---

### FR5 — Use Cases / Lợi ích

**Priority:** P2 / Feature

**Description:** Trình bày các trường hợp sử dụng thực tế với số liệu cụ thể để thuyết phục visitor.

**3 use cases:**
| Use Case | Lợi ích chính | Số liệu minh họa |
|---|---|---|
| **Startup MVP** | Ship sản phẩm trong ngày thay vì tháng | Tiết kiệm 90% thời gian |
| **Prototype nhanh** | Test ý tưởng trước khi đầu tư | Chi phí chỉ từ $5/prototype |
| **Tự động hóa DevOps** | Không cần đội ngũ infra riêng | Giảm 70% chi phí vận hành |

**Mỗi use case gồm:** icon, tiêu đề, mô tả, số liệu nổi bật.

**Acceptance Criteria:**
- 3 use cases hiển thị responsive (dọc trên mobile, ngang trên desktop)
- Số liệu được highlight (font lớn, màu accent)
- Animation scroll-triggered

---

### FR6 — Team Section

**Priority:** P2 / Feature

**Description:** Giới thiệu đội ngũ aiteam, tạo trust với visitor.

**Tối thiểu 3 thành viên mẫu:**
- Avatar (ảnh đại diện hình tròn)
- Tên
- Vai trò (ví dụ: "AI Engineer", "Product Manager", "DevOps Lead")
- Hiệu ứng animation khi hover (scale, border glow)

**Avatar placeholder:**
- Dùng `https://i.pravatar.cc/150?img=N` (với N từ 1–70) cho mock data, hoặc
- Đặt file tĩnh tại `public/avatars/` (ví dụ: `public/avatars/member1.jpg`)

**Acceptance Criteria:**
- Responsive: stack dọc trên mobile, hàng ngang trên desktop
- Avatar placeholder dùng ảnh tĩnh (đường dẫn relative, có thể thay sau)
- Animation hover mượt (scale nhẹ + shadow elevation + border glow)

---

### FR7 — CTA + Footer

**Priority:** P1 / Feature

**Description:** Phần cuối trang — kêu gọi hành động mạnh mẽ + footer với thông tin liên hệ.

**CTA Section:**
- Headline: *"Sẵn sàng để AI build phần mềm cho bạn?"*
- Sub-text ngắn
- CTA button: *"Join Telegram ngay"* → link group
- Background: gradient/animation riêng biệt

**Footer:**
- Copyright: `© 2025 aiteam. All rights reserved.`
- Link đến Telegram group
- (Optional) Link GitHub, email

**Acceptance Criteria:**
- CTA button nổi bật nhất trang (to, màu sáng, glow effect)
- Scroll từ CTA xuống footer mượt
- Footer luôn ở cuối trang, không overlap
- Link Telegram mở tab mới

---

## 5. Non-Functional Requirements

| # | Requirement | Target |
|---|---|---|
| NFR1 | **Performance** | Lighthouse score ≥ 90 desktop, ≥ 75 mobile cho Performance, Accessibility, Best Practices |
| NFR2 | **Responsive** | Hoạt động tốt trên mobile (≥375px), tablet (≥768px), desktop (≥1280px) |
| NFR3 | **SEO** | Meta tags đầy đủ (title, description, OG image) |
| NFR4 | **Accessibility** | WCAG 2.1 AA: keyboard navigable, semantic HTML, ARIA labels |
| NFR5 | **Static export** | Toàn bộ trang export static, không phụ thuộc server runtime |

### NFR3 — SEO chi tiết

**OG Image:**
- Tạo file `public/og-image.png` kích thước 1200×630px
- Nội dung: tên "aiteam" + tagline ngắn + brand colors (dark navy #0F172A, accent-blue #3B82F6)
- Có thể dùng công cụ như Canva, Figma hoặc @vercel/og để generate
- Được tham chiếu qua `<meta property="og:image" content="/og-image.png">` trong `<head>`

---

## 6. Constraints

- Không có backend, không có database, không có authentication
- Tất cả nội dung hardcode trong component (không CMS)
- Deploy qua static export của Next.js
- Link Telegram group: `https://t.me/+lLyonpFHhCY2MGI1`

---

## 7. Font Choice

Font chưa quyết định. Dev sẽ propose font cụ thể qua PR riêng (tham khảo: Tailwind default font family, hoặc Google Fonts như Inter, Outfit, Plus Jakarta Sans).

---

## 8. Design

Design: see attached spec

**Design decisions (đã persist):**
- **Màu sắc:** `#0F172A` (dark navy - primary), `#3B82F6` (accent-blue), `#8B5CF6` (accent-purple), `#F8FAFC` (background), `#1E293B` (text)
- **Bố cục:** 1-page scroll, không internal routing
- **Animation:** Level "Nhiều" — parallax, floating elements, particle background, animated gradient, Framer Motion

---

## 9. Acceptance Criteria (Tổng hợp kiểm thử)

| ID | Test Case | Liên quan |
|---|---|---|
| TC1 | Mở trang trên mobile (375px) — tất cả sections hiển thị đúng, không tràn layout | FR2–FR7 |
| TC2 | Click CTA button → mở tab mới đến Telegram group | FR2, FR7 |
| TC3 | Scroll toàn trang — animation kích hoạt đúng section | FR3, FR4, FR5, FR6 |
| TC4 | `npm run build` → không lỗi, output tại `out/` | FR1 |
| TC5 | Lighthouse desktop ≥ 90, mobile ≥ 75 cho Performance, Accessibility, Best Practices | NFR1 |
| TC6 | Hover từng card/section → effect: scale nhẹ + shadow elevation + border glow | FR4, FR6 |
| TC7 | Kiểm tra meta tags: title, description, og:image hiển thị đúng | NFR3 |
| TC8 | Tab qua các interactive element bằng bàn phím — focus visible, không bị kẹt | NFR4 |
