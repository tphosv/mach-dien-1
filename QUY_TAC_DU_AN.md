# QUY TẮC LÀM VIỆC DỰ ÁN WEBSITE BÀI GIẢNG MẠCH ĐIỆN 1 (`D:\Mach_Dien_1`)
**Phiên bản Bách khoa toàn thư Liên kết Đa chiều & Chuẩn hóa Tuyệt đối (Zero-Error)**

Tài liệu này quy định bắt buộc toàn bộ quy trình vận hành, kiểm định khoa học, chuẩn hóa quy ước quốc tế và xây dựng mạng lưới liên kết tri thức xuyên suốt giữa các bài giảng chính (`chuong*.html`), trang chủ (`index.html`) và kho Bách khoa Bổ trợ (`bo_tro/*.html`) trong thư mục `D:\Mach_Dien_1`.

---

## 1. Bảo mật Bản quyền & Quy tắc GitHub
- **Tuyệt đối KHÔNG** để tên tác giả tài liệu gốc hay các từ chỉ tài liệu in gốc xuất hiện ở bất kỳ đâu (HTML, `<title>`, meta, footer, nội dung, bài tập, hoặc Git commit message). Mọi bài làm mới phải quét kiểm tra toàn bộ `*.html` (gốc và `bo_tro/`) và xóa sạch nếu phát hiện còn sót.
- **Tuyệt đối KHÔNG** đẩy các thư mục ảnh (`anh bài 1`, `anh bài 2`, ...) hoặc tệp ảnh/PDF (`.png`, `.jpg`, `.jpeg`, `.pdf`, `.webp`, `.bmp`, `.tif`, `.heic`) lên GitHub. Luôn kiểm tra `.gitignore` và `git status -s --untracked-files=all` trước khi `git add`.

---

## 2. Quy trình 4 Bước Nối tiếp Tự động cho Bài mới

### Bước 1: Tự động dò tìm bài tiếp theo & Đồng bộ giao diện
1. Quét toàn bộ thư mục `D:\Mach_Dien_1` để đối chiếu danh sách thư mục ảnh (`anh bài 1`, `anh bài 2`, ...) với các file `chuong*.html` và mục lục trong `index.html`.
2. Tự động chọn thư mục `anh bài X` có số thứ tự nhỏ nhất **chưa** tạo thành HTML (hoặc đang làm dở).
3. Đọc `index.html` và bài `chuong*.html` gần nhất để giữ thống nhất giao diện (`--bg: #f4f7fb`, `--primary: #2563eb`, `--teal: #0d9488`, `--amber: #d97706`, `--red: #dc2626`, `--violet: #7c3aed`), font (`Be Vietnam Pro` & `JetBrains Mono`), thanh điều hướng slide và trình đọc tiếng Việt.

### Bước 2: Kiểm định & Chuẩn hóa Kiến thức Tuyệt đối (Zero-Error)
- Trước và sau khi viết bất kỳ nội dung nào (**cả bài chính lẫn trang bổ trợ `bo_tro/`**), bắt buộc rà soát lại **100% công thức, định lý, định nghĩa, nguyên lý, đơn vị đo và quy ước dấu (`+`/`−`)** theo chuẩn khoa học Việt Nam (**TCVN**) và quốc tế (**IEC / IEEE**).
- Nếu phát hiện sai sót in ấn, thiếu dấu, thiếu điều kiện đầu ($u_C(t_0), i_L(t_0)$), nhầm đại lượng (ví dụ thông số trên đơn vị chiều dài đường dây $R_0, L_0, C_0, G_0$), hoặc định nghĩa chưa chặt chẽ:
  1. **Tự động hiệu đính** cho chính xác tuyệt đối.
  2. Gắn hộp ghi chú **"Lưu ý chuẩn hóa kiến thức"** (`.std-box`) ngay bên cạnh giải thích ngắn gọn lý do chuẩn hóa.

### Bước 3: Biên soạn Bài giảng Trực quan 100% & Bài tập Sáng tạo
Mỗi file `chuongX_baiY.html` bắt buộc có đầy đủ:
1. **Diễn giải dễ hiểu từ bản chất**, phục vụ tự học lâu dài.
2. **Mục "Góc mở rộng & Liên hệ Toán học – Vật lý" (Trực quan hóa 100%)**:
   - Kết nối sâu sắc với Toán học (**Lượng giác**, **Số phức / Số ảo $j$**, **Đại số tuyến tính**, **Vi tích phân**) và **Vật lý – Đời sống**.
   - **Bắt buộc**: Với **MỖI** thẻ liên hệ (`.analogy-card`), phải có riêng một **hình vẽ/sơ đồ đối chiếu SVG hoặc Canvas** đặt ngay bên cạnh hoặc bên dưới (`.analogy-svg`). Tuyệt đối không trình bày chữ suông.
3. **Mô phỏng tương tác động (HTML5 Canvas / SVG + JS)**:
   - Ít nhất 1 khung mô phỏng trực tiếp có thanh trượt (`slider`) / nút điều chỉnh thông số ($R, L, C, E, f, \varphi$...) phản hồi theo thời gian thực.
4. **Mục "Bài tập tự luyện & Vận dụng"**:
   - Tối thiểu **3 bài tập tự sáng tạo mới lạ** (gắn thực tế/mở rộng, không trùng bài trong ảnh gốc), có hình SVG minh họa và lời giải chi tiết ẩn/hiện (`toggleSol`).

### Bước 4: Kiểm duyệt & Đẩy lên GitHub
1. Chạy kiểm tra tự động trên toàn bộ `D:\Mach_Dien_1` (gốc + `bo_tro/`):
   - `0` từ khóa bản quyền.
   - `100%` liên kết `.math-ref` và neo `#anchor` hợp lệ.
2. Mở trình duyệt (`Start-Process`) để người dùng kiểm tra trước. **TUYỆT ĐỐI KHÔNG push trước khi người dùng xác nhận `"OK"`.**
3. Khi người dùng gõ `"OK"`:
   - Cập nhật tiêu đề, link và nhãn `"Mở bài"` vào `index.html`.
   - Kiểm tra `.gitignore` và `git status` để chắc chắn không có file ảnh/`anh bài *`.
   - Chạy `git add`, `git commit`, `git push` lên nhánh `main` (`https://github.com/tphosv/mach-dien-1.git`, trên Windows dùng `"C:\Program Files\Git\cmd\git.exe"`).

---

## 3. Mạng lưới Liên kết Thuật ngữ Đa chiều (`chuong*.html` & `bo_tro/*.html`)

### 3.1. Nguyên tắc quét toàn diện đa ngành
- **Không bỏ sót bất kỳ lĩnh vực nào:** Phải quét toàn bộ thuật ngữ chuyên ngành thuộc **Kỹ thuật điện, Điện tử, Vật lý, Toán học, Cơ học, Điều khiển tự động** xuất hiện trong:
  - Tất cả bài giảng chính (`chuong*.html`).
  - **Chính bên trong các trang bổ trợ (`bo_tro/*.html`)** (liên kết chéo đa chiều giữa các trang bổ trợ với nhau; riêng một trang không tự trỏ về chính tên tệp của mình).
- **Tự động sinh trang mới chất lượng cao:** Nếu gặp bất kỳ thuật ngữ chuyên ngành hoặc tiêu chuẩn nào chưa có trang giải thích trong `bo_tro/`, phải tự tạo file HTML mới hoàn chỉnh gồm:
  1. Định nghĩa bản chất từ gốc rễ bằng ngôn ngữ dễ hiểu.
  2. Công thức toán học liên quan, ý nghĩa vật lý & hộp `"Lưu ý chuẩn hóa kiến thức"` (nếu cần).
  3. Ví dụ thực tế trực quan + **Hình vẽ sơ đồ SVG hoặc mô phỏng hoạt hình HTML5 Canvas 60 FPS** (có Play/Pause, Reset, thanh trượt tương tác).
  4. Nút `"← Quay lại bài học"` (`history.back()` kết hợp fallback `../index.html#bo-tro`), bài tập trắc nghiệm nhanh, và cập nhật thẻ mới lên `index.html#bo-tro`.

### 3.2. Danh mục Hệ thống Kho Bách khoa `bo_tro/`

| STT | File HTML trong `bo_tro/` | Chủ đề & Phạm vi | Các `#anchor` chính |
| :---: | :--- | :--- | :--- |
| 1 | `bo_tro_luong_giac.html` | Lượng giác, Vòng tròn quay, Sóng sin, $\omega, T, f$, Góc pha | `#phan-vong-tron`, `#phan-song-sin`, `#phan-goc-pha` |
| 2 | `bo_tro_so_phuc.html` | Số phức, Số ảo $j$ (xoay $90^\circ$), Mặt phẳng phức, Euler, Phasor | `#phan-nhan-j`, `#phan-mat-phang-phuc`, `#phan-euler`, `#phan-phasor` |
| 3 | `bo_tro_dai_so_tuyen_tinh.html` | Tính tuyến tính, Ma trận $[Z]\cdot[I]=[U]$, Hạng, Định thức Cramer | `#phan-tuyen-tinh`, `#phan-ma-tran`, `#phan-dinh-thuc` |
| 4 | `bo_tro_vi_tich_phan.html` | Đạo hàm, Từ thông Faraday, Tích phân, PT Vi phân ODE & Đạo hàm riêng PDE | `#phan-dao-ham`, `#phan-tich-phan`, `#phan-vi-phan` |
| 5 | `quy_chuan_quoc_te.html` | Hệ thống Quy chuẩn Quốc tế & Việt Nam (so sánh ký hiệu & quy ước) | `#iec`, `#ieee`, `#ansi`, `#nema`, `#gost`, `#tcvn`, `#din`, `#en` |
| 6 | `bo_tro_linh_kien_rlc.html` | Phần tử Mạch R, L, C & Tổng trở phức $Z = R + j(X_L - X_C)$ | `#dien-tro`, `#cuon-cam`, `#tu-dien`, `#tong-tro` |
| 7 | `bo_tro_nguon_mach.html` | Nguồn áp, Nguồn dòng, Sức điện động $E$ & Nguồn phụ thuộc (4 loại) | `#nguon-ap`, `#nguon-dong`, `#nguon-phu-thuoc`, `#suc-dien-dong` |
| 8 | `bo_tro_dinh_luat_mach.html` | Định luật Ohm, Kirchhoff (KCL, KVL), Dòng mắt lưới & Điện thế nút | `#ohm`, `#kcl`, `#kvl`, `#mat-luoi`, `#dien-the-nut` |
| 9 | `bo_tro_nang_luong_vat_ly.html` | Công suất $p, P, Q$, Năng lượng $W$, Bảo toàn, Cộng hưởng, Quá độ & Thủy lực | `#cong-suat`, `#nang-luong`, `#bao-toan`, `#cong-huong`, `#qua-do` |

---

## 4. Hệ thống Giải nghĩa & Liên kết Quy chuẩn Quốc tế

Mỗi khi bài giảng hoặc trang bổ trợ nhắc tới (hoặc áp dụng ký hiệu/quy ước của) các tiêu chuẩn kỹ thuật dưới đây, **bắt buộc khớp chính xác chữ hoa** (`case-sensitive` để tránh nhầm từ thông thường) và gắn liên kết trỏ thẳng về `bo_tro/quy_chuan_quoc_te.html`:
- **Châu Âu / Quốc tế:** `IEC` (`#iec`), `EN` (`#en`), `DIN` (`#din`).
- **Mỹ:** `IEEE` (`#ieee`), `ANSI` (`#ansi`), `NEMA` (`#nema`).
- **Nga / Liên Xô cũ:** `GOST`, `ГОСТ` (`#gost`).
- **Việt Nam:** `TCVN` (`#tcvn`).

Trang `bo_tro/quy_chuan_quoc_te.html` phải duy trì **bảng so sánh & sơ đồ trực quan tương tác** đối chiếu ký hiệu điện trở (hình chữ nhật `IEC/GOST/TCVN` vs ziczac `IEEE/ANSI`), nguồn độc lập/phụ thuộc, tụ điện, cuộn cảm, và quy ước mũi tên chiều dòng/áp giữa các trường phái.

---

## 5. Chuẩn Kỹ thuật Gắn Link `.math-ref`, `.origin-ref` &amp; `.fp-sym`
- Thẻ bổ trợ Toán–Lý / Quy chuẩn (`.math-ref`): trỏ sang `bo_tro/bo_tro_*.html` hoặc `bo_tro/quy_chuan_quoc_te.html`.
- Thẻ truy nguyên bài học gốc (`.origin-ref`): trỏ ngược về `chuongX_baiY.html#goc-...` (tooltip: *"Nhấn để quay về bài học gốc giảng giải khái niệm này"*).
- Thẻ ký hiệu Gốc rễ Nhân loại trong công thức (`.fp-sym`): gắn trực tiếp lên từng ký hiệu thành phần ($P, U, I, R, C, L, M, q, \Phi, \cos\varphi$...) để dẫn thẳng về `bo_tro/goc_*.html` (tooltip: *"Truy nguyên Gốc rễ Nhân loại (First Principles)"*).
- Khung chứng minh từng bước dưới công thức quan trọng (`<details class="proof-chain">`):
  - Tiêu đề nút mở: **`🔍 Xem chuỗi chứng minh từ gốc rễ nhân loại`**
  - Cấu trúc 3 tầng rõ ràng: **Tầng 1 (Gốc rễ Nhân loại)** $\rightarrow$ **Tầng 2 (Cầu nối Toán–Lý trung gian)** $\rightarrow$ **Tầng 3 (Công thức ứng dụng trong bài)**.
- **Quy tắc an toàn HTML:**
  - Khớp cụm từ dài trước cụm từ ngắn (`hệ phương trình tuyến tính` trước `tuyến tính`; `nguồn phụ thuộc` trước `nguồn áp`).
  - Các mã quy chuẩn (`IEC`, `IEEE`, `ANSI`, `NEMA`, `GOST`, `TCVN`, `DIN`, `EN`) và viết tắt (`KCL`, `KVL`) khớp **phân biệt hoa/thường**.
  - Tuyệt đối không gắn link bên trong: `<head>`, `<title>`, `<style>`, `<script>`, `<svg>`, `<a>`, `<button>`, `<h1>`–`<h3>`, `<label>`, `<header>`, `<footer>`.

---

## 6. Quy tắc 4: Truy nguyên Gốc rễ Tri thức Nhân loại (First Principles) &amp; Truy ngược Khóa học

Không phụ thuộc thứ tự bài học trong tài liệu in, mọi công thức và định lý phát triển trong khóa học đều phải truy nguyên được qua 3 tầng:

1. **Phân tầng Tri thức (First Principles Architecture):**
   - **Tầng Gốc rễ Nhân loại (`bo_tro/goc_*.html`):** Các định luật bảo toàn vũ trụ (Bảo toàn năng lượng, Bảo toàn điện tích) và khái niệm/định luật vật lý–toán học nguyên thủy ($F$, công cơ học $A=F\cdot s$, công suất $P=A/t$, điện tích $q$, $U=A/q$, $I=dq/dt$, Coulomb, Faraday–Lenz $e=-d\Phi/dt$, Ohm nguyên thủy $I=U/R$, tiên đề lượng giác).
   - **Tầng Trung gian (`bo_tro/bo_tro_*.html`):** Công cụ toán học (Vi tích phân, Số phức Euler, Đại số tuyến tính, Lượng giác) chuyển hóa định luật gốc thành phương trình mạch.
   - **Tầng Ứng dụng (`chuong*.html` + `tu_dien_goc.json`):** Công thức và khái niệm cụ thể trong từng bài giảng (có `id="goc-..."` + `activateHashTarget()`).
2. **Kho "Gốc Rễ Nhân Loại" (`bo_tro/goc_*.html`) &amp; Tệp Danh mục `cay_tri_thuc_goc.json`:**
   - Mỗi trang `bo_tro/goc_*.html` bắt buộc có đủ 3 phần:
     1. *Nguồn gốc lịch sử &amp; bản chất vật lý sơ khai* (nhà khoa học, năm phát minh, thí nghiệm/hiện tượng gốc).
     2. *Sơ đồ Phả hệ Công thức (Formula Genealogy Tree)* bằng SVG chỉ rõ nhánh phát triển từ gốc $\rightarrow$ ngọn.
     3. *Mô phỏng hoạt hình HTML5 Canvas 60 FPS* minh họa hiện tượng vật lý nguyên thủy.
   - Toàn bộ trang gốc, ký hiệu thành phần và nhánh phả hệ được đăng ký vào `D:\Mach_Dien_1\cay_tri_thuc_goc.json` (cùng `tu_dien_goc.json`) để mọi bài sau tự động tra cứu nối link, không tạo trùng lặp.
3. **Liên kết Truy nguyên Xuyên suốt Mọi Công thức:**
   - Dưới các công thức trọng tâm trong `chuong*.html` và `bo_tro/*.html`:
     1. Gắn `.fp-sym` trực tiếp lên ký hiệu thành phần công thức dẫn tới trang `bo_tro/goc_*.html`.
     2. Đặt khung `<details class="proof-chain">` có tiêu đề **`🔍 Xem chuỗi chứng minh từ gốc rễ nhân loại`** giải thích từng bước từ định luật sơ khai đi lên công thức hiện tại.

---

## 7. Tiêu chuẩn Hiển thị Công thức Toán học Hàn lâm (LaTeX / KaTeX)

Mọi bài giảng (`index.html`, `chuong*.html`, `bo_tro/*.html`) bắt buộc sử dụng chuẩn xuất bản khoa học:

1. **Nhúng thư viện KaTeX (font Computer Modern chuẩn LaTeX):**
   - Thẻ `<head>` của mọi trang HTML phải nhúng `katex.min.css`, `katex.min.js`, và `contrib/auto-render.min.js` (bản `0.16.11` trở lên), bật `trust: true` (hỗ trợ `\href` trong công thức) và cấu hình cặp dấu phân cách `$$...$$` (Display Math) và `$...$` (Inline Math), bỏ qua `<script>`, `<style>`, `<code>`, `<svg>`.
2. **Tuyệt đối KHÔNG dùng kiểu chữ lập trình (`monospace` / `<code>`) màu mè cho công thức toán/vật lý:**
   - Mọi công thức, phương trình, phân số, tích phân, tổng xích ma, chỉ số trên/dưới đều phải viết bằng cú pháp LaTeX chuẩn:
     + Phân số dùng tử trên, mẫu dưới thẳng hàng (`\frac{di_k}{dt}`, `\frac{1}{C_k}`) — không viết ngang bằng dấu `/`.
     + Tích phân, tổng xích ma, giới hạn dùng cận trên/dưới chuẩn (`\sum_{k=1}^{n}`, `\int_{t_0}^{t} i_k(\tau)\,d\tau`).
     + Chỉ số dưới/trên chuẩn (`u_{C_k}(t_0)`, `e^{j\varphi}`).
   - Công thức đóng khung (`.formula-box`) dùng nền sáng trang nhã, căn giữa trang trọng với Display Math `$$...$$`; ký hiệu/công thức trong văn bản dùng Inline Math `$...$`.
   - Font `monospace` (`JetBrains Mono`) chỉ được dùng thuần túy cho con số thông số động tức thời của thanh trượt / đồng hồ đo trên Canvas/SVG.
3. **Bảo toàn liên kết Truy nguyên bên trong công thức LaTeX:**
   - Trong biểu thức LaTeX `$$...$$` hoặc `$...$`, dùng lệnh `\href{bo_tro/goc_....html}{ký\_hiệu}` để vừa giữ nguyên font Computer Modern liền mạch của phương trình vừa cho phép bấm trực tiếp vào từng ký hiệu thành phần để quay về trang Gốc rễ Nhân loại (hoặc bọc thẻ `<a class="fp-sym" ...>$...$</a>` đối với ký hiệu đơn lẻ trong dòng văn bản).

---

## 8. Quy tắc Đồng bộ 100% Liên kết Ký hiệu &amp; Thuật ngữ (Không bỏ sót)
- Trong cùng một trang bài giảng (cả `chuong*.html` lẫn `bo_tro/*.html`), bất kỳ ký hiệu vật lý/toán học nào ($\lambda$, $\ell$, $c$, $f$, $u(t)$, $i(t)$, $\omega$, $\varphi$, $j$, $R$, $L$, $C$, $M$, $q$, $\Phi$, $\psi$, $P$, $Q$, $W$, $p$, $E$, $e$, $J$, $G$, $Z$...) hoặc thuật ngữ chuyên ngành đã có trong cây tri thức gốc (`cay_tri_thuc_goc.json`, `tu_dien_goc.json`, `bo_tro/*.html`) thì **MỌI LẦN XUẤT HIỆN** của nó — từ đoạn văn mô tả, bảng tổng hợp, bài tập, lời giải, chú thích hình vẽ (`figcaption` / chú thích text quanh SVG) cho tới **bên trong mọi công thức toán học LaTeX** — đều bắt buộc được gắn liên kết gạch chân tương tác đồng bộ, tuyệt đối không để chỗ có link chỗ không.
- Trong công thức toán học KaTeX (`$$...$$` và `$...$`), sử dụng thống nhất cú pháp `\href{bo_tro/ten_file.html}{\underline{ký\_hiệu}}` (bật `trust: true` trong cấu hình KaTeX) để người học bấm trực tiếp vào từng biến số ngay trong công thức vẫn nhảy về đúng trang diễn giải gốc rễ.
- Nếu gặp ký hiệu toán–lý cốt lõi nào xuất hiện lặp đi lặp lại (như $\lambda$, $c$, $f$, $\ell$, $\omega$, $\varphi$...) chưa được ánh xạ trong `cay_tri_thuc_goc.json`, phải tự động bổ sung vào bảng ánh xạ chuẩn và trỏ tới đúng file/neo `#anchor` tương ứng trong `bo_tro/`.

---

## 9. Quy tắc Quản lý Tiến độ Tự động (`TIEN_DO_387_TRANG.md`)
- Duy trì tệp `TIEN_DO_387_TRANG.md` tại thư mục gốc `D:\Mach_Dien_1` để theo dõi mức độ bao phủ toàn bộ 387 trang học phần Mạch điện 1.
- Ngay sau khi hoàn thành mỗi thư mục ảnh bài giảng và được người dùng duyệt **"OK"**, AI bắt buộc tự động cập nhật thêm một dòng vào bảng tiến độ trong `TIEN_DO_387_TRANG.md` gồm đúng 6 cột:
  `[STT] | [Tên thư mục ảnh] | [Tên file HTML] | [Chủ đề chính] | [Số trang tài liệu đã phủ / 387 trang] | [Trạng thái]`

---

## 10. Quy tắc Tích lũy theo Cụm Vấn đề &amp; Tổng Biên tập sau 387 Trang
1. **Giai đoạn làm từng mục (Incremental Cluster Building):**
   - Mỗi thư mục ảnh chụp theo cụm vấn đề xuất ra 1 file HTML độc lập.
   - Trong thẻ `<head>` của mọi file bài giảng HTML, bắt buộc chèn 2 thẻ `<meta>` phân loại ngay sau `<title>`:
     ```html
     <meta name="chu-de-chinh" content="[Tên nhóm kiến thức lớn]" />
     <meta name="cap-do" content="[Cơ bản / Trung bình / Nâng cao]" />
     ```
2. **Giai đoạn Tổng Biên tập (Kích hoạt khi người dùng báo `"Đã hoàn thành 387 trang, hãy hệ thống hóa"`):**
   - AI tự động quét toàn bộ các file HTML đã tạo cùng 2 thẻ `<meta name="chu-de-chinh">` và `<meta name="cap-do">`.
   - Tự nhóm và sắp xếp lại toàn bộ bài học thành các **CHƯƠNG lớn** theo logic sư phạm chuẩn (từ nền tảng khái niệm $\rightarrow$ mạch 1 chiều $\rightarrow$ xoay chiều hình sin $\rightarrow$ phương pháp số phức $\rightarrow$ cộng hưởng $\rightarrow$ mạch 3 pha $\rightarrow$ mạng 2 cửa $\rightarrow$ quá trình quá độ $\rightarrow$ đường dây dài).
   - Đánh số lại toàn bộ bài học cho mạch lạc, cập nhật lại đồng loạt mọi đường dẫn điều hướng (`Bài trước` / `Bài sau` / `Mục lục` / `.origin-ref` trong `tu_dien_goc.json` / `bo_tro/*.html`), kiểm tra `0` lỗi liên kết 404, và dựng lại trang chủ `index.html` hoàn chỉnh.

---

## 11. Chuẩn Thiết kế Giao diện Trang chủ "Luxury Engineering" (`index.html`)
Mọi lần cập nhật tự động cho trang chủ `D:\Mach_Dien_1\index.html` về sau (khi thêm bài mới, cập nhật chỉ số tiến độ / 387 trang, hoặc giai đoạn Tổng Biên tập) bắt buộc giữ nguyên hệ thống thẩm mỹ **Luxury Engineering**:
1. **Bảng màu &amp; Vật liệu Kính mờ (Dark Luxury + Copper/Cyan Precision):**
   - Nền chủ đạo xanh đêm sâu `#090D16` kết hợp lưới tọa độ kỹ thuật (`28px` / `140px`) và hoa văn đường mạch in PCB SVG (`opacity: 0.06`).
   - Màu nhấn: Vàng đồng kỹ thuật (`#F59E0B` / `#D97706`) cho nút hành động chính, nhãn `MODULE XX`, và các thẻ Gốc rễ Nhân loại (`TIER 01`); Xanh tín hiệu (`#38BDF8`) cho sóng dao động, tìm kiếm và liên kết tương tác; Xanh ngọc lục bảo (`#10B981`) cho trạng thái bài đã hoàn thiện.
   - Bề mặt thẻ Glassmorphism: nền bán trong suốt `rgba(15, 23, 42, 0.70)`, `backdrop-filter: blur(12px)`, viền kim loại mảnh `1px solid rgba(148, 163, 184, 0.16)` và hiệu ứng phát sáng nhẹ khi hover.
   - Bộ font chuẩn: `Plus Jakarta Sans` / `Inter` cho tiêu đề và nội dung; `JetBrains Mono` / `Fira Code` cho mã Module, thông số tần số, tiến độ và số liệu kỹ thuật.
2. **Navbar &amp; Logo vector:**
   - Logo vector kết hợp cuộn cảm và sóng sin (`#F59E0B` $\rightarrow$ `#38BDF8`), tiêu đề **`MẠCH ĐIỆN 1`** | *Hệ thống Học liệu Mô phỏng &amp; Chuẩn hóa Kỹ thuật*, không bôi nền xanh quanh khối thương hiệu góc trái.
   - Menu bên phải dẫn tới từng Chương và giữ nút viền vàng đồng nổi bật **`Cây Tri Thức Gốc (Toán – Lý)`** (`#bo-tro`).
3. **Hero Section &amp; Máy hiện sóng Kỹ thuật số (`#heroScopeCanvas`):**
   - Cột trái: Nhãn chuẩn `CHUẨN HÓA THEO IEC 60050 • IEEE • TCVN`, tiêu đề chuyển sắc ánh kim + vàng đồng, 2 nút hành động (`.btn-copper` &amp; `.btn-glass`).
   - Cột phải: Khung máy hiện sóng Canvas 60 FPS chạy thực tế với nút chuyển chế độ **`3-Phase AC` / `Phasor Vector` / `RUN-HOLD`**, kèm 3 thẻ thông số thực tế cập nhật đồng bộ theo `TIEN_DO_387_TRANG.md` (`Chuyên đề đã xuất bản`, `Trang đã phủ / 387`, `Kho Toán–Lý & Mô phỏng`).
4. **Khu vực Mục lục &amp; Kho Tri thức:**
   - Thanh lọc kiểu bảng điều khiển `.console-search` (`FIND:`) lọc tức thì theo tên bài, công thức hoặc mã module.
   - Lưới thẻ `.chapters-grid` đánh mã `MODULE 01`, `MODULE 02`... bảo toàn 100% đường dẫn tới bài giảng và 14 trang `bo_tro/*.html`.

---

## 12. Quy tắc Kiến trúc Đa môn học &amp; Dùng chung Tri thức Gốc
1. **Định vị hệ thống:** Dự án không chỉ giới hạn ở môn Mạch điện 1 mà là **Cổng Học liệu Tương tác Đa ngành** (Kỹ thuật Điện, Vật lý Lượng tử, Toán học, Hóa học...). Giao diện giữ vững phong cách **Luxury Engineering** (Dark Navy `#090D16`, Vàng đồng kỹ thuật `#F59E0B`, Xanh tín hiệu `#38BDF8`) làm chuẩn nhận diện chung cho mọi bộ môn.
2. **Cấu trúc mở rộng:** Mỗi bộ môn / học phần mới trong tương lai hoạt động như một **Phân hệ độc lập** (ví dụ: `mach_dien_1/`, `vat_ly_luong_tu/`, `toan_ky_thuat/`, `hoa_hoc_dai_cuong/`...) nhưng đều đăng ký trạng thái trên khu vực **Hệ sinh thái các Bộ môn** và kết nối trực tiếp về trang cổng chính `index.html`.
3. **Dùng chung Cây Tri Thức Gốc (`bo_tro/*.html` &amp; `cay_tri_thuc_goc.json`):** Tất cả các phân hệ môn học đều trỏ liên kết giải thích ký hiệu, định lý và hiện tượng nền tảng về cùng một kho tri thức gốc rễ chung (Toán học sơ cấp, Giải tích, Số phức, Đại số tuyến tính, Vật lý nguyên tử &amp; trường điện từ, Quy chuẩn quốc tế `IEC / IEEE / IUPAC / TCVN`), tạo thành mạng lưới tri thức liên thông giữa các ngành khoa học &amp; kỹ thuật.




