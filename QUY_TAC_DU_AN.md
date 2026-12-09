# QUY TẮC LÀM VIỆC DỰ ÁN WEBSITE BÀI GIẢNG MẠCH ĐIỆN 1 (`D:\Mach_Dien_1`)

Tài liệu này lưu toàn bộ quy trình tự động, tiêu chuẩn học thuật, chuẩn thiết kế trực quan và quy tắc gắn liên kết kho **Bổ trợ Toán – Lý (`bo_tro/`)** cho mọi bài giảng tạo mới hoặc nâng cấp trong thư mục `D:\Mach_Dien_1`.

---

## 1. Nguyên tắc Bảo mật Bản quyền & Làm sạch Nội dung
- **Tuyệt đối KHÔNG** để tên tác giả tài liệu gốc hay các từ chỉ tài liệu in gốc xuất hiện ở bất kỳ đâu trong mã nguồn (HTML, tiêu đề `<title>`, thẻ meta, footer, nội dung bài giảng, bài tập, hoặc commit message Git).
- Khi chạy quy trình cho bài mới, phải quét kiểm tra toàn bộ các file `*.html` hiện có (cả gốc và `bo_tro/`); nếu phát hiện còn sót phải xóa sạch ngay.
- **Tuyệt đối KHÔNG** đưa các thư mục ảnh gốc (`anh bài 1`, `anh bài 2`, ...) hay các định dạng ảnh/tài liệu quét (`.png`, `.jpg`, `.jpeg`, `.pdf`, `.webp`, `.bmp`, `.tif`, `.heic`) lên GitHub. Luôn đối chiếu `.gitignore` và kiểm tra `git status` trước khi `git add`.

---

## 2. Quy trình 4 Bước Nối tiếp Tự động cho Bài mới

### Bước 1: Tự động dò tìm bài tiếp theo & Đồng bộ giao diện
1. Quét toàn bộ thư mục `D:\Mach_Dien_1`:
   - Liệt kê các thư mục ảnh hiện có (`anh bài 1`, `anh bài 2`, ..., `anh bài N`).
   - Đối chiếu với các file `chuong*.html` và mục lục trong `index.html`.
   - Tự động chọn thư mục `anh bài X` có số thứ tự nhỏ nhất **chưa** được tạo thành file HTML hoàn chỉnh (hoặc đang làm dở).
2. Đọc `index.html` và bài giảng `chuong*.html` gần nhất để giữ đồng bộ 100% về bố cục, bảng màu (`--bg: #f4f7fb`, `--primary: #2563eb`, `--teal: #0d9488`, `--amber: #d97706`, `--red: #dc2626`, `--violet: #7c3aed`), typography (`Be Vietnam Pro` & `JetBrains Mono`), thanh điều hướng slide và thanh phát audio `speechSynthesis` tiếng Việt.

### Bước 2: Thẩm định & Chuẩn hóa Kiến thức
- Đọc toàn bộ ảnh trang nội dung trong `anh bài X`, đối chiếu chặt chẽ từng công thức, định nghĩa, định lý và quy ước dấu với chuẩn **Lý thuyết mạch điện hiện hành của Việt Nam và quốc tế (IEEE / IEC)**.
- Nếu phát hiện lỗi in ấn, thiếu dấu âm/dương, thiếu điều kiện đầu (ví dụ $u_C(t_0), i_L(t_0)$), sai tham chiếu công thức hoặc ký hiệu lỗi thời:
  1. **Tự động hiệu đính** và trình bày theo công thức/định nghĩa chuẩn xác nhất.
  2. Thêm hộp ghi chú **"Lưu ý chuẩn hóa kiến thức"** (`.std-box`) ngay bên cạnh để giải thích ngắn gọn vì sao viết theo chuẩn mới (giúp người học tự tin đối chiếu tài liệu quốc tế).

### Bước 3: Biên soạn Bài giảng Trực quan 100% & Liên kết Bổ trợ
Mỗi file bài giảng mới (đặt tên nối tiếp theo đúng số chương, số bài, ví dụ `chuong1_bai6.html`) bắt buộc có đủ 4 thành phần:

1. **Diễn giải tự nhiên, dễ hiểu**: Lấy kiến thức đã chuẩn hóa làm nền tảng nhưng trình bày sáng rõ, trực quan phục vụ tự học lâu dài.
2. **Mục "Góc mở rộng & Liên hệ Toán học – Vật lý" (Trực quan hóa 100%)**:
   - Kết nối bản chất hiện tượng mạch điện với 3 trụ cột Toán học (**Lượng giác**, **Số phức / Số ảo $j$**, **Đại số tuyến tính**) cùng **Vi tích phân / Ví dụ Vật lý – Đời sống**.
   - **Nguyên tắc trực quan hóa 100%**: Tuyệt đối KHÔNG viết lý thuyết chữ suông. Với **MỖI** thẻ/ý liên hệ (`.analogy-card`), bắt buộc vẽ một hình minh họa hoặc sơ đồ đối chiếu trực quan ngay bên cạnh hoặc bên dưới bằng **SVG / Canvas** (`.analogy-svg`) thể hiện rõ sự tương ứng (ví dụ: vòng tròn lượng giác chiếu sang sóng sin; trục thực/ảo & vector quay; ma trận nối với mạng nút/mắt lưới; mô hình ngã tư/leo núi/thủy lực...).
3. **Mô phỏng Tương tác Động (HTML5 Canvas / SVG + JavaScript)**:
   - Ít nhất **1 khung mô phỏng tương tác trực tiếp** ngay trong bài, có thanh trượt (`slider`) hoặc nút điều chỉnh thông số (như $R, L, C, E, f, \varphi$...) để quan sát mạch điện, dòng điện, sóng sin hoặc vector biến đổi theo thời gian thực.
4. **Mục "Bài tập tự luyện & Vận dụng" ở cuối bài**:
   - Tự sáng tạo ít nhất **3 bài tập mới lạ** (gắn tư duy mở rộng hoặc tình huống thực tế, không trùng lặp bài tập trong ảnh gốc), có hình vẽ SVG minh họa rõ ràng và nút đóng/mở lời giải chi tiết (`toggleSol`).

### Bước 4: Kiểm duyệt & Đẩy lên GitHub
1. Sau khi tạo/cập nhật file HTML mới, chạy kiểm tra tự động:
   - `0` từ khóa vi phạm bản quyền trên toàn bộ `*.html`.
   - `100%` đường dẫn và `#anchor` sang `bo_tro/` hợp lệ, không lồng thẻ `<a>`.
2. Mở file HTML mới (và trang liên quan nếu cần) lên trình duyệt bằng `Start-Process` để người dùng xem trước. **TUYỆT ĐỐI KHÔNG push lên GitHub trước khi được duyệt.**
3. Chỉ khi người dùng xác nhận **"OK"**:
   - Cập nhật tiêu đề, đường dẫn bài mới và trạng thái **"Mở bài"** vào `index.html`.
   - Kiểm tra `.gitignore` và `git status -s --untracked-files=all` để chắc chắn không lọt ảnh/thư mục `anh bài *`.
   - Chạy `git add`, `git commit`, `git push` lên nhánh `main` (`https://github.com/tphosv/mach-dien-1.git`). *(Lưu ý môi trường Windows: nếu `git` không nằm trong PATH mặc định, gọi `"C:\Program Files\Git\cmd\git.exe"`).*

---

## 3. Quy tắc Gắn Liên kết Kho Bổ trợ Toán – Lý (`bo_tro/`)

Bất cứ khi nào bài giảng nhắc tới khái niệm Toán – Lý nền tảng, **bắt buộc** biến thuật ngữ đó thành liên kết nổi bật trỏ đúng trang và đúng mục chuyên sâu trong thư mục `bo_tro/`.

### 3.1. Danh mục trang Bổ trợ & Neo mục (`#anchor`) hiện có

| Chủ đề nền tảng | Đường dẫn trang Bổ trợ | Các `#anchor` chuyên sâu | Từ khóa tiêu biểu cần tự động gắn link |
| :--- | :--- | :--- | :--- |
| **1. Lượng giác & Sóng sin** | `bo_tro/bo_tro_luong_giac.html` | `#phan-vong-tron`<br>`#phan-song-sin`<br>`#phan-goc-pha` | `vòng tròn lượng giác`, `lượng giác`, `sóng sin`, `hình sin`, `tần số góc`, `chu kỳ`, `góc lệch pha`, `góc pha`, `lệch pha` |
| **2. Số phức, Số ảo $j$ & Phasor** | `bo_tro/bo_tro_so_phuc.html` | `#phan-nhan-j`<br>`#phan-mat-phang-phuc`<br>`#phan-euler`<br>`#phan-phasor` | `số ảo j`, `số ảo`, `số phức`, `mặt phẳng phức`, `công thức Euler`, `vector quay`, `vectơ quay`, `phasor`, `vector`, `vectơ` |
| **3. Đại số tuyến tính & Ma trận** | `bo_tro/bo_tro_dai_so_tuyen_tinh.html` | `#phan-tuyen-tinh`<br>`#phan-ma-tran`<br>`#phan-dinh-thuc` | `hệ phương trình tuyến tính`, `đại số tuyến tính`, `độc lập tuyến tính`, `mạch tuyến tính`, `tuyến tính`, `ma trận tổng trở`, `hạng ma trận`, `ma trận`, `định thức` |
| **4. Đạo hàm, Tích phân & Vi phân** | `bo_tro/bo_tro_vi_tich_phan.html` | `#phan-dao-ham`<br>`#phan-tich-phan`<br>`#phan-vi-phan` | `đạo hàm`, `từ thông`, `tích phân`, `vi tích phân`, `phương trình vi phân`, `phương trình vi-tích phân`, `đạo hàm riêng`, `vi phân` |

### 3.2. Chuẩn HTML & CSS cho liên kết thuật ngữ (`.math-ref`)
- Thẻ liên kết mẫu trong bài giảng `chuong*.html`:
  ```html
  <a href="bo_tro/bo_tro_so_phuc.html#phan-nhan-j"
     class="math-ref"
     data-tip="Nhấn để xem bài giảng &amp; mô phỏng trực quan"
     title="Nhấn để xem bài giảng &amp; mô phỏng trực quan">số ảo j</a>
  ```
- Quy tắc CSS thống nhất:
  - Gạch chân nét đứt `1.5px dashed var(--violet, #7c3aed)`, chữ màu `var(--primary-dark, #1d4ed8)`.
  - Khi rê chuột (`:hover`): đổi màu nổi bật + nền tím nhạt + hiển thị tooltip CSS `content: attr(data-tip)` phía trên từ khóa.
  - Trên nền tối (`.formula-box a.math-ref`), dùng màu sáng (`#7dd3fc`, khi hover chuyển `#fde68a`).
- Quy tắc an toàn khi gắn link tự động:
  - Luôn ưu tiên khớp cụm từ dài trước cụm từ ngắn (ví dụ khớp `"hệ phương trình tuyến tính"` trước `"tuyến tính"`).
  - **KHÔNG** bọc liên kết bên trong: `<head>`, `<title>`, `<style>`, `<script>`, `<svg>`, `<a>` (tránh lồng thẻ), `<button>` (tránh hỏng nút quiz/điều khiển), `<h1>`–`<h3>`, `<label>`, `<header>`, `<footer>`.

### 3.3. Quy tắc mở rộng kho Bổ trợ cho khái niệm mới
- Nếu trong bài giảng mới xuất hiện khái niệm Toán – Lý chuyên sâu **chưa có** trong 4 trang trên (ví dụ: *Biến đổi Laplace, Chuỗi Fourier, Phân tích đồ thị cây – ma trận cắt cơ bản, Nam châm & Điện từ trường, Hàm truyền đạt / Đáp ứng tần số Bode*...):
  1. **Tự động tạo thêm file mới** trong `bo_tro/` (ví dụ `bo_tro/bo_tro_laplace.html`) giữ đúng giao diện, thanh điều hướng tab giữa các bài bổ trợ, nút **"← Quay lại bài học"**, và bắt buộc có **mô phỏng hoạt hình HTML5 Canvas 60 FPS** (Play/Pause, Reset, thanh trượt tham số) + bài tập kiểm tra nhanh.
  2. Cập nhật thẻ mới vào mục `#bo-tro` trên `index.html` và cập nhật bảng danh mục trong file `QUY_TAC_DU_AN.md` này.
  3. Gắn liên kết `.math-ref` từ các bài giảng `chuong*.html` trỏ về trang bổ trợ mới vừa tạo.
