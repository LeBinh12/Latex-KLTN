# Báo cáo Khóa luận Tốt nghiệp (LaTeX)

**Đề tài:** Xây dựng website phản hồi và phản hồi kiến nghị của sinh viên
**Sinh viên thực hiện:** Lê Phước Bình — MSSV 0022410512 — Lớp ĐHCNTT22A
**Giảng viên hướng dẫn:** ThS. Nguyễn Quốc Anh
**Đơn vị:** Trường Đại học Đồng Tháp — Năm học 2025–2026

Kho này chứa mã nguồn LaTeX của báo cáo khóa luận. Biên dịch file chính sẽ cho ra file PDF hoàn chỉnh (bìa, lời cam đoan, mục lục, các chương, kết luận, tài liệu tham khảo).

Bản PDF đã biên dịch sẵn: `BaoCaoKhoaLuan_LePhuocBinh_0022410512.pdf` (giống hệt `Baocaohoahoc.pdf`).

---

## 1. Cấu trúc thư mục

| File / thư mục | Nội dung |
|---|---|
| `Baocaohoahoc.tex` | **File chính** của báo cáo khóa luận (dùng file này để biên dịch) |
| `luanan.tex` | File chính cũ của mẫu luận án gốc (có thêm Chương 4 và Danh mục công trình) — không dùng cho bản nộp |
| `bialuanan.tex`, `biaphu.tex` | Bìa chính và bìa phụ |
| `loicamon.tex` | Lời cam đoan / lời cảm ơn |
| `tuviettat.tex`, `kyhieu.tex` | Danh mục từ viết tắt, danh mục ký hiệu |
| `modau.tex` | Mở đầu |
| `chuong1.tex` | Chương 1 — Cơ sở lý thuyết |
| `chuong2.tex` | Chương 2 — Xây dựng chương trình |
| `evaluation.tex` | Chương 3 — Đánh giá hiệu năng và kiểm thử chịu tải |
| `Ketluan.tex` | Kết luận |
| `Tailieuthamkhao.tex` | Tài liệu tham khảo (dạng `thebibliography`, không cần BibTeX) |
| `figures/media/` | Hình ảnh dùng trong báo cáo (`.png`) |
| `sectsty.sty`, `titledot.sty` | Gói LaTeX cục bộ đi kèm mẫu (phải nằm cùng thư mục với file `.tex`) |
| `chuong3.tex`, `chuong4.tex`, `Congtrinh.tex`, `Phuluc.tex`, `TLTK.bib` | Phần còn lại của mẫu gốc, hiện **không** được đưa vào báo cáo |
| `*.aux, *.log, *.toc, *.lof, *.lot, *.out, *.synctex.gz` | File trung gian do LaTeX sinh ra, có thể xóa an toàn |

---

## 2. Điều kiện để biên dịch

### Phần mềm bắt buộc

- **Bản phân phối TeX** có `pdflatex`:
  - Windows: [MiKTeX](https://miktex.org/) (bản đã dùng để biên dịch: MiKTeX 25.12, pdfTeX 1.40.28) hoặc TeX Live.
  - Linux / macOS: TeX Live (`texlive-full`) hoặc MacTeX.
- **Trình biên dịch:** `pdflatex`. Không dùng XeLaTeX/LuaLaTeX vì mẫu dùng gói `vietnam` + `inputenc` (chỉ hợp với pdfLaTeX).
- **Perl** (chỉ khi muốn dùng `latexmk`). MiKTeX trên Windows cần cài thêm Strawberry Perl để chạy `latexmk`.

### Gói LaTeX cần có

Nếu dùng MiKTeX, bật *"Install missing packages on-the-fly"* để tự tải gói còn thiếu. Nếu dùng TeX Live bản rút gọn, cần đảm bảo có các gói:

```
vietnam (vntex)  amsmath  amssymb  amsthm  amscd  amsxtra  latexsym  eucal
tikz / pgf  xcolor  graphicx  wrapfig  multicol  multirow  caption  subfigure
array  booktabs  xurl  float  enumitem  titlesec  titletoc  geometry  hyperref
indentfirst  blindtext  scrextend (koma-script)  ulem
algorithm2e  algorithmicx (algpseudocode)
```

Gói hỗ trợ tiếng Việt là **`vntex`** (cung cấp `vietnam.sty`) — đây là gói hay bị thiếu nhất. Trên TeX Live có thể cài bằng:

```bash
tlmgr install vntex
```

Hai gói `sectsty.sty` và `titledot.sty` đã có sẵn trong kho, không cần cài thêm.

### Mã hóa file

Toàn bộ file `.tex` được lưu bằng **UTF-8**. Khi sửa, cần giữ nguyên UTF-8 để tiếng Việt không bị lỗi font.

---

## 3. Hướng dẫn biên dịch

Mở terminal tại thư mục gốc của kho (thư mục chứa `Baocaohoahoc.tex`).

### Cách 1 — Dùng `pdflatex` (chạy 2–3 lần)

```bash
pdflatex -interaction=nonstopmode Baocaohoahoc.tex
pdflatex -interaction=nonstopmode Baocaohoahoc.tex
pdflatex -interaction=nonstopmode Baocaohoahoc.tex
```

Cần chạy nhiều lần để mục lục, danh mục hình, danh mục bảng và các tham chiếu chéo được cập nhật đầy đủ. Báo cáo không dùng BibTeX nên **không** cần chạy `bibtex`.

### Cách 2 — Dùng `latexmk` (tự chạy đủ số lần)

```bash
latexmk -pdf -interaction=nonstopmode Baocaohoahoc.tex
```

Dọn file trung gian:

```bash
latexmk -c
```

### Cách 3 — Dùng trình soạn thảo

- **TeXstudio / TeXworks:** mở `Baocaohoahoc.tex`, chọn trình biên dịch mặc định là **PdfLaTeX**, nhấn *Build & View* (F5).
- **VS Code + LaTeX Workshop:** mở thư mục, chọn recipe `latexmk (pdflatex)` hoặc `pdflatex`, rồi Build.
- **Overleaf:** nén cả thư mục thành `.zip`, tải lên (New Project → Upload Project), đặt *Main document* = `Baocaohoahoc.tex`, *Compiler* = `pdfLaTeX`.

Kết quả: file `Baocaohoahoc.pdf` nằm cùng thư mục. Để nộp, đổi tên thành `BaoCaoKhoaLuan_LePhuocBinh_0022410512.pdf`.

---

## 4. Lỗi thường gặp

| Hiện tượng | Nguyên nhân / cách xử lý |
|---|---|
| `File 'vietnam.sty' not found` | Chưa cài gói `vntex`. Cài qua MiKTeX Console hoặc `tlmgr install vntex`. |
| `File 'sectsty.sty' / 'titledot.sty' not found` | Đang biên dịch ở thư mục khác. Hãy chạy lệnh tại thư mục gốc của kho. |
| `! Undefined control sequence ... \@widowpenalty` tại `Tailieuthamkhao.tex` | Lỗi đã biết trong phần định nghĩa lại `thebibliography`. Chạy với `-interaction=nonstopmode` thì LaTeX vẫn bỏ qua và xuất PDF bình thường. Muốn sửa hẳn thì thay `\@widowpenalty` bằng `\widowpenalty` trong `Tailieuthamkhao.tex`. |
| Mục lục / danh mục hình trống hoặc sai số trang | Chưa chạy đủ số lần. Chạy `pdflatex` thêm 1–2 lần. |
| Tiếng Việt bị lỗi ký tự | File bị lưu sai mã hóa (không phải UTF-8), hoặc đang dùng XeLaTeX/LuaLaTeX thay vì pdfLaTeX. |
| Báo thiếu hình `figures/media/imageXX.png` | Kiểm tra tên file, và đảm bảo đã lấy đủ thư mục `figures/`. |
