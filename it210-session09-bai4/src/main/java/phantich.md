#### Vấn đề

- Form chia 3 bước → dữ liệu không submit 1 lần
- Cần giữ dữ liệu từ B1 → B2 → B3
- Chỉ lưu DB tại bước cuối
- Nguy cơ: user bỏ dở → gây rác dữ liệu (đặc biệt nếu lưu server)

---

## Giải pháp 1: Hidden Input (Client-side)

### Cách hoạt động

- Dữ liệu từ bước trước được nhét vào `<input type="hidden">`
- Mỗi lần submit → gửi lại toàn bộ dữ liệu

### Ưu điểm

- Không tốn RAM server
- Stateless → scale tốt
- Không bị tràn bộ nhớ khi user bỏ dở

### Nhược điểm

- Dữ liệu nằm ở client → có thể bị sửa
- Bắt buộc phải validate lại ở bước cuối

---

## Giải pháp 2: @SessionAttributes (Server-side)

### Cách hoạt động

- Lưu object form vào session
- Tự động giữ dữ liệu qua các request

### Ưu điểm

- Dữ liệu an toàn hơn (không lộ ra client)
- Không bị user chỉnh sửa trực tiếp

### Nhược điểm (BẪY RAM)

- Mỗi user giữ 1 session trong RAM
- User bỏ dở → dữ liệu vẫn nằm trong session
- Nhiều user → dễ gây tràn RAM, giảm hiệu năng

---

## ️ Kết luận

- Hidden Input:
    - Phù hợp khi dữ liệu không nhạy cảm
    - Ưu tiên khi cần scale hệ thống

- Session:
    - Phù hợp khi cần bảo mật cao
    - Phải kiểm soát timeout và xóa session sau khi hoàn tất

## Thực tế:

- Thường dùng Hidden Input + validate lại server
- Hoặc kết hợp thêm kiểm tra để chống sửa dữ liệu

### So sánh 2 giải pháp giữ dữ liệu qua 3 bước

| Tiêu chí | Hidden Input (Client-side) | @SessionAttributes (Server-side) |
|----------|---------------------------|----------------------------------|
| Bảo mật (F12 sửa được không?) | Có thể bị sửa bằng DevTools (F12) → dữ liệu không đáng tin | Không thể sửa trực tiếp vì lưu ở server |
| Độ phức tạp code | Trung bình (phải truyền lại dữ liệu qua từng form) | Đơn giản hơn (Spring tự giữ state) |
| Rủi ro phình bộ nhớ (RAM) | Không tốn RAM server | Cao (mỗi user giữ 1 session, dễ tràn RAM nếu bỏ dở) |

---

### Kết luận lựa chọn

Giải pháp phù hợp nhất trong thực tế: Hidden Input + validate lại ở server.

Lý do:
- Không gây áp lực RAM → hệ thống ổn định khi nhiều user
- Dù dữ liệu có thể bị sửa ở client, vẫn kiểm soát được bằng validate ở bước cuối

Không nên dùng Session làm giải pháp chính vì:
- Nguy cơ tràn RAM khi nhiều user không hoàn tất
- Khó kiểm soát vòng đời dữ liệu

---

### Best Practice

- Dùng Hidden Input để truyền dữ liệu giữa các bước
- Validate toàn bộ dữ liệu ở bước cuối trước khi lưu DB
- Có thể bổ sung kiểm tra để phát hiện dữ liệu bị chỉnh sửa