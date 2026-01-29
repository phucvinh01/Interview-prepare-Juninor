# Frontend Interview Notes

## Job Description

- Participate in developing, maintaining, and optimising web applications using **ReactJS / Angular**.
- Collaborate with the **Backend team** to integrate APIs and handle data.
- Take part in **requirement analysis** and propose technical solutions.
- Write **clean, structured, maintainable code** following best practices.
- Test, debug, and improve **application performance**.
- Keep updated, research, and apply **new Frontend technologies**.

## Job Requirements

- Bachelor’s/College degree in **Information Technology** or related fields.
- At least **1 year experience** with ReactJS / Angular.
- Proficient in **HTML5, CSS3, JavaScript / TypeScript**.
- Knowledge of **RESTful APIs** and **JSON**.
- Understanding of **Responsive Design** and **Cross-browser compatibility**.
- Strong logical thinking, problem-solving skills.
- Familiar with **Git**.
- Good teamwork, willingness to learn, proactive mindset.

---

## Interview Q&A

### Responsive Design là gì?

Thiết kế giao diện web có khả năng **thích ứng trên mobile, tablet và desktop**, đảm bảo layout không bị break.

- Sử dụng **Flexbox / Grid**
- **Media Queries**
- Ưu tiên **Mobile-first**

---

### Bạn thường dùng breakpoint nào? Vì sao?

- **Mobile:** 768px
- **Tablet:** 1024px
- **Desktop:** 1280px

Lý do: đây là các breakpoint phổ biến, phù hợp với đa số dự án thực tế.

---

### Mobile-first hay Desktop-first?

**Mobile-first**

- Mobile có nhiều constraint hơn (màn hình nhỏ, hiệu năng thấp)
- Dễ mở rộng lên tablet/desktop
- Hạn chế break UI
- Tối ưu performance cho người dùng mobile

---

### Khi nào dùng Media Queries, khi nào dùng JS trong React?

- **Media Queries:** xử lý layout, style, tách UI khỏi logic
- **JavaScript (React):** khi cần render component theo breakpoint
  - Dùng `window.matchMedia`
  - Custom hook

❌ Không dùng `window.innerWidth` trực tiếp:
- Không reactive khi resize
- Gây lỗi **SSR (NextJS)** vì server không có `window`

---

### Semantic Tags là gì? Tác dụng?

Semantic tags là các thẻ HTML có **ngữ nghĩa rõ ràng**:

- `header`, `footer`, `main`, `section`, `article`, `nav`

**Tác dụng:**
- SEO tốt hơn
- Code dễ đọc, dễ bảo trì
- Tăng **Accessibility** cho screen reader

---

### Sự khác nhau giữa `div` và `span`

- `div`: block-level, dùng để bao layout
- `span`: inline-level, dùng cho nội dung nhỏ

⚠️ `span` không margin/padding được trừ khi chuyển sang `inline-block`

---

### Khi nào dùng `section`, khi nào dùng `article`?

- `section`: chia các khu vực của trang (hero, about, feature)
- `article`: một khối nội dung độc lập (blog post, card, news item)

---

### Hoisting là gì?

Hoisting là cơ chế JS đưa **khai báo biến/hàm** lên đầu scope khi thực thi.

- `var`: hoisted và gán `undefined`
- `let`, `const`: hoisted nhưng nằm trong **TDZ (Temporal Dead Zone)**

---

### Closure là gì?

Closure là khả năng một hàm **ghi nhớ và truy cập biến của scope cha**, ngay cả khi scope cha đã thực thi xong.

---

### Promise khác gì Async/Await?

- `async/await`: cú pháp gọn gàng, dễ đọc hơn Promise
- Promise:
  - Chạy non-blocking
  - Dùng `.then()`, `.catch()`
- Async/Await:
  - Code chạy tuần tự
  - Xử lý lỗi bằng `try/catch`

👉 Ưu tiên dùng `async/await`

---

### Event Bubbling là gì? Xử lý thế nào?

Event bubbling là hiện tượng event **lan từ child lên parent**.

**Giải pháp:**
- `event.stopPropagation()`
- **Event Delegation** để tối ưu performance

---

### Type vs Interface (TypeScript)

- `interface`:
  - Có thể merge nếu trùng tên
  - Dùng `extends`
- `type`:
  - Alias cho kiểu dữ liệu
  - Không merge
  - Dùng `&`

---

### Giới thiệu bản thân

Frontend Developer với gần **2 năm kinh nghiệm**, chủ yếu làm **product**.

- React + Tailwind CSS
- Responsive, đúng design, tối ưu performance
- Phối hợp backend, tích hợp API
- Làm việc theo requirement và timeline

---

### Bug xuất hiện khi đang làm feature mới – xử lý thế nào?

- Báo ngay cho **PM**
- Đánh giá mức độ nghiêm trọng
- Thống nhất ưu tiên với khách hàng
- Đảm bảo deadline và tính minh bạch

---

### Bug chỉ xảy ra trên Mobile Safari – debug thế nào?

1. Tái hiện bằng thiết bị thật + Safari Web Inspector
2. Kiểm tra CSS (WebKit support, prefix)
3. Kiểm tra JS (Date, API không tương thích)
4. Fix + test lại trên Safari, Chrome, Desktop

---

### API chậm (5–6s) – backend không tối ưu thêm

- Hiển thị **Skeleton / Loading**
- Dùng **React Query cache** để show data cũ
- Log response time
- Báo PM đánh giá impact

---

### API trả về data khác design, deadline gấp

- Mapping data tạm thời ở frontend
- Báo PM + backend
- Xác định giải pháp tạm, tránh tech debt

---

### Backend không sửa API lâu dài – code khó maintain

- Tạo **adapter layer** để mapping data
- Tách mapping khỏi component
- Dễ refactor khi API được sửa

---

### `==` vs `===`

- `==`: so sánh có ép kiểu
- `===`: so sánh tuyệt đối (type + value)

```ts
a = 5; b = '5';
a == b  // true
a === b // false
```

`any` bỏ qua type checking tại compile-time, kết quả phụ thuộc runtime value.

---

### Session vs Cookie

**Cookie**:
- Lưu ở client
- ~4KB
- Gửi kèm request
- Dùng cho token, dữ liệu nhẹ

**Session**:
- Lưu ở server
- Client giữ session ID
- Bảo mật cao hơn

---

### DOM thật vs Virtual DOM

**DOM thật**:
- Trực tiếp, chuẩn Web API
- Update nhiều gây tốn chi phí

**Virtual DOM**:
- Giảm thao tác DOM thật
- Dễ quản lý UI theo state
- Có overhead nếu render không kiểm soát

👉 Virtual DOM **tối ưu update**, không thay thế DOM thật.

---

### `var`, `let`, `const`

- `var`: function scope, hoisting nguy hiểm
- `let`: block scope, cho phép reassign
- `const`: block scope, không cho reassign

👉 Best practice:
- Dùng `const` mặc định
- Dùng `let` khi cần thay đổi giá trị

