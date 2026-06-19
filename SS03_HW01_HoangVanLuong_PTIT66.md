# Đáp án: B

Phương án **B** là lựa chọn tối ưu nhất vì đáp ứng đầy đủ mô hình **5 thành phần cốt lõi của Prompt Engineering** gồm: **Role – Goal – Context – Constraint – Format**. Nhờ đó AI có thể hiểu chính xác yêu cầu và sinh mã nguồn phù hợp ngay từ lần đầu.

---

## 1. Phân tích phương án B theo 5 thành phần cốt lõi

### 1. Role (Vai trò)

> "Hãy đóng vai trò là một Java Developer chuyên nghiệp."

Thành phần này xác định rõ AI sẽ hoạt động như một lập trình viên Java có kinh nghiệm. Điều này giúp AI ưu tiên các nguyên tắc lập trình tốt, cấu trúc OOP rõ ràng và cách triển khai phù hợp với môi trường doanh nghiệp.

---

### 2. Goal (Mục tiêu)

> "Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."

Mục tiêu được mô tả cụ thể, giúp AI biết chính xác cần tạo lớp nào và chức năng nào, tránh sinh thêm các thành phần không được yêu cầu.

---

### 3. Context (Ngữ cảnh)

> "Dự án sử dụng Spring Boot 3.x và Java 17."

Ngữ cảnh cung cấp thông tin về môi trường phát triển. AI sẽ lựa chọn cú pháp, annotation và cách triển khai phù hợp với Java 17 và Spring Boot 3.x thay vì sử dụng các kỹ thuật đã lỗi thời.

---

### 4. Constraint (Ràng buộc)

> "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."

Đây là phần quy định các yêu cầu bắt buộc của nghiệp vụ:

- Kiểm tra email bằng `userRepository.existsByEmail()`.
- Nếu email đã tồn tại thì ném `DuplicateEmailException`.
- Mã hóa mật khẩu bằng `PasswordEncoder`.

Nhờ các ràng buộc cụ thể này, AI khó tạo ra các giải pháp sai lệch so với yêu cầu.

---

### 5. Format (Định dạng đầu ra)

> "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."

Yêu cầu này quy định rõ cách AI phải trình bày kết quả:

- Xuất mã nguồn Java.
- Có chú thích tiếng Việt.
- Giải thích từng bước xử lý.

Điều này giúp kết quả dễ đọc, dễ học tập và dễ đánh giá.

---

## 2. Vì sao phương án B tối ưu nhất?

Phương án B chứa đầy đủ cả 5 thành phần:

| Thành phần | Có  |
| ---------- | --- |
| Role       | Có  |
| Goal       | Có  |
| Context    | Có  |
| Constraint | Có  |
| Format     | Có  |

Khi tất cả thành phần đều được cung cấp, AI sẽ:

- Hiểu đúng vai trò cần đảm nhận.
- Biết chính xác nhiệm vụ phải thực hiện.
- Nắm được môi trường công nghệ.
- Tuân thủ các quy tắc nghiệp vụ bắt buộc.
- Trình bày đúng định dạng mong muốn.

Do đó chất lượng phản hồi sẽ chính xác và đầy đủ hơn so với các phương án còn lại.

---

## 3. Phân tích phương án A

**Prompt A:**

> "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

### Các thành phần có mặt

- Goal: Có.
- Constraint: Có nhưng rất chung chung.

### Các thành phần còn thiếu

- Role: Không có.
- Context: Không có Java 17 và Spring Boot 3.x.
- Format: Không quy định cách trình bày.

### Hệ quả

- AI có thể sử dụng nhiều cách kiểm tra email khác nhau thay vì `existsByEmail()`.
- Không chắc sẽ sử dụng `PasswordEncoder`.
- Không biết cần ném `DuplicateEmailException`.
- Có thể không sinh chú thích hoặc không theo cấu trúc OOP mong muốn.

### Đánh giá

Phương án A chỉ mô tả yêu cầu ở mức tổng quát nên khả năng phải chỉnh sửa kết quả sau khi sinh là khá cao.

---

## 4. Phân tích phương án C

**Prompt C:**

> "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

### Các thành phần có mặt

- Goal: Có.
- Constraint: Có một phần.
- Format: Có.

### Các thành phần còn thiếu

- Role: Không có.
- Context: Không đề cập Java 17 và Spring Boot 3.x.
- Constraint chưa đầy đủ: Không yêu cầu sử dụng `existsByEmail()` và `PasswordEncoder`.

### Hệ quả

- AI có thể kiểm tra email bằng phương thức khác.
- Có thể bỏ qua bước mã hóa mật khẩu.
- Chất lượng mã nguồn phụ thuộc nhiều vào suy đoán của AI.

### Đánh giá

Phương án C tốt hơn A vì có thêm Format và một phần Constraint, nhưng vẫn chưa đủ để đảm bảo kết quả chính xác theo yêu cầu nghiệp vụ.

---

## Kết luận

**Đáp án đúng: B**

Phương án B là lựa chọn tốt nhất vì đáp ứng đầy đủ 5 thành phần cốt lõi của Prompt Engineering:

- Role (Vai trò)
- Goal (Mục tiêu)
- Context (Ngữ cảnh)
- Constraint (Ràng buộc)
- Format (Định dạng đầu ra)

Nhờ đó AI có thể sinh mã nguồn đúng yêu cầu, đúng công nghệ, đúng nghiệp vụ và đúng cách trình bày ngay từ lần đầu tiên.
