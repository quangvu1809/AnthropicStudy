# CCAR-F (162 câu) – Mẹo chọn nhanh, loại nhanh & lộ trình học thuộc trong 1 ngày

> Dành cho người không đọc được tiếng Anh: chỉ cần **nhìn từ khóa**, không cần hiểu cả câu.
> Số liệu đo trên chính 162 câu của bộ đề này (file `CCARF_162.json` / `CCARF_162.md`).

## 0. Tổng quan bộ đề

| Nhóm | Chủ đề | Số câu |
|---|---|---|
| AR1 | Agentic Architecture & Orchestration | 35 |
| AR2 | Claude Code Configuration & Workflows | 17 |
| AR3 | Prompt Engineering & Structured Output | 34 |
| AR4 | Tool Design & MCP Integration | 38 |
| AR5 | Context Management & Reliability | 38 |
| | **Tổng** | **162** |

- Mỗi câu có 4 đáp án (A, B, C, D), **chỉ có 1 đáp án đúng**. Bộ này không có câu chọn nhiều đáp án.
- Đáp án đúng chia khá đều: A = 47, B = 39, C = 42, D = 34. **Đừng đoán theo chữ cái.**

### Hiệu quả của từng cách chọn

| Cách chọn | Số câu đúng | Tỉ lệ |
|---|---|---|
| Đoán bừa | ~40 | 25% |
| Luôn chọn đáp án dài nhất | 60 | 37% |
| **Loại theo từ khóa + ưu tiên từ khóa tốt + chọn câu dài (mục 1–3)** | **94** | **58%** |
| Mẹo cho 94 câu + học thuộc 68 câu còn lại (mục 5) | 162 | 100% |

---

## 1. 🔴 Nhóm A – Thấy là gạch ngay (0% đúng)

*Tổng* = số đáp án chứa từ đó, *Đúng/Sai* = số lần nó nằm trong đáp án đúng/sai.

| Từ khóa | Nghĩa | Tổng | Đúng | Sai | Tỉ lệ đúng |
|---|---|---|---|---|---|
| **detailed** | chi tiết hơn | 25 | 0 | 25 | 0% |
| **more** | thêm, nhiều hơn | 15 | 0 | 15 | 0% |
| **post-processing** | xử lý hậu kỳ | 11 | 0 | 11 | 0% |
| **ensure** | đảm bảo | 10 | 0 | 10 | 0% |
| **always** | luôn luôn | 9 | 0 | 9 | 0% |
| **second** | thứ hai | 9 | 0 | 9 | 0% |
| **since** | vì, kể từ | 9 | 0 | 9 | 0% |
| **increase** | tăng | 7 | 0 | 7 | 0% |
| **switch** | chuyển, đổi | 7 | 0 | 7 | 0% |
| **max** | tối đa | 6 | 0 | 6 | 0% |
| **reduce** | giảm | 6 | 0 | 6 | 0% |
| **instruction** | chỉ dẫn | 6 | 0 | 6 | 0% |
| **entire** | toàn bộ | 5 | 0 | 5 | 0% |
| **manually** | thủ công | 5 | 0 | 5 | 0% |
| **entirely** | hoàn toàn | 4 | 0 | 4 | 0% |
| **larger** | lớn hơn | 3 | 0 | 3 | 0% |
| **completely** | hoàn toàn | 2 | 0 | 2 | 0% |
| **higher** | cao hơn | 2 | 0 | 2 | 0% |

> Các từ chỉ xuất hiện 2–5 lần (completely, higher, larger…) có ít dữ liệu nên kém tin cậy hơn các từ xuất hiện nhiều (detailed, more…).

## 2. 🟠 Nhóm B – Nghi ngờ, gạch sau nhóm A (6–19% đúng)

| Từ khóa | Nghĩa | Tổng | Đúng | Sai | Tỉ lệ đúng |
|---|---|---|---|---|---|
| **most** | nhất, hầu hết | 16 | 1 | 15 | 6% |
| **full** | đầy đủ | 15 | 1 | 14 | 7% |
| **fresh** | mới (phiên mới) | 14 | 1 | 13 | 7% |
| **all** | tất cả | 78 | 8 | 70 | 10% |
| **instructions** | các chỉ dẫn | 35 | 4 | 31 | 11% |
| **remove** | xóa bỏ | 9 | 1 | 8 | 11% |
| **immediately** | ngay lập tức | 13 | 2 | 11 | 15% |
| **every** | mọi | 11 | 2 | 9 | 18% |
| **retry** | thử lại | 22 | 4 | 18 | 18% |
| **only** | chỉ | 57 | 11 | 46 | 19% |

## 3. 🟢 Nhóm C – Ưu tiên chọn (cao hơn mức 25% của đoán bừa)

| Từ khóa | Nghĩa | Tổng | Đúng | Sai | Tỉ lệ đúng |
|---|---|---|---|---|---|
| **subsequent** | bước tiếp theo | 6 | 5 | 1 | 83% |
| **input** | đầu vào | 8 | 6 | 2 | 75% |
| **structured** | có cấu trúc | 25 | 18 | 7 | 72% |
| **identify** | xác định | 9 | 6 | 3 | 67% |
| **replace** | thay thế | 9 | 6 | 3 | 67% |
| **spawn** | tạo agent con | 10 | 6 | 4 | 60% |
| **criteria** | tiêu chí | 7 | 4 | 3 | 57% |
| **thresholds** | ngưỡng | 7 | 4 | 3 | 57% |
| **include** | bao gồm | 25 | 14 | 11 | 56% |
| **status** | trạng thái | 9 | 5 | 4 | 56% |
| **including** | bao gồm | 11 | 6 | 5 | 55% |
| **metadata** | thông tin kèm theo | 15 | 8 | 7 | 53% |
| **dynamically** | linh hoạt | 8 | 4 | 4 | 50% |
| **verify** | kiểm tra | 10 | 5 | 5 | 50% |
| **confirmation** | xác nhận | 6 | 3 | 3 | 50% |
| **separate** | tách riêng | 23 | 9 | 14 | 39% |

## 4. Quy trình làm 1 câu (khoảng 20 giây)

1. **Bỏ qua đề**, nhìn thẳng vào 4 đáp án.
2. Gạch các đáp án có từ ở **nhóm A**.
3. Nếu còn nhiều hơn 1 đáp án, gạch tiếp các đáp án có từ ở **nhóm B**.
4. Trong các đáp án còn lại, chọn đáp án có từ ở **nhóm C**.
5. Nếu vẫn hòa, chọn đáp án **dài nhất**. Đáp án đúng là dài nhất trong 38% số câu và dài nhì trong 25%.
6. Nếu đã gạch hết cả 4 đáp án, chọn đáp án có **ít từ xấu nhất**, nếu vẫn hòa thì chọn đáp án dài nhất.

### Quy luật chung của đề (giải thích vì sao các từ trên đúng/sai)
- **Dùng cơ chế thay vì dặn bằng lời**: đáp án đúng thường dùng schema, hook hoặc code kiểm tra. Đáp án kiểu "thêm câu dặn vào prompt" thường sai.
- **Giải quyết đúng gốc vấn đề**: đáp án kiểu "tăng token", "đổi model to hơn", "retry thêm", "sửa sau" thường sai.
- **Linh hoạt thay vì cứng nhắc**: đáp án kiểu "quy trình cố định", "áp dụng cho tất cả", "luôn luôn" thường sai.
- **Đưa thông tin có cấu trúc**: lỗi trả về phải kèm loại lỗi, trạng thái và metadata, không chỉ một câu báo lỗi chung chung.

---

## 5. 68 câu mẹo KHÔNG chọn đúng → bắt buộc học thuộc

Mẹo ở mục 4 chọn đúng 94 câu. Các câu dưới đây mẹo chọn sai nên phải học thuộc:

| Nhóm | Mẹo đúng | Phải học thuộc | Số thứ tự câu (trong `CCARF_162.md`) |
|---|---|---|---|
| AR1 | 21/35 | 14 | 3, 4, 10, 41, 43, 49, 50, 54, 55, 56, 103, 106, 109, 129 |
| AR2 | 9/17 | 8 | 87, 102, 104, 138, 148, 153, 154, 162 |
| AR3 | 18/34 | 16 | 18, 22, 24, 28, 61, 82, 83, 100, 121, 128, 134, 136, 142, 149, 151, 161 |
| AR4 | 24/38 | 14 | 2, 8, 15, 46, 67, 70, 74, 97, 98, 110, 116, 132, 141, 152 |
| AR5 | 22/38 | 16 | 6, 16, 27, 35, 40, 48, 58, 76, 78, 79, 81, 108, 131, 135, 143, 147 |

### Cặp câu gần giống nhau (hỏi lại theo cách khác, cùng đáp án → học 1 nhớ 2)
3–11 · 9–62 · 10–127 · 18–61 · 28–134 · 39–130 · 44–64 · 45–111 · 51–139 · 52–140 · 65–93 · 76–79 · 77–99 · 82–83 · 114–116 · 144–160 · 154–159

---

## 6. Lộ trình học thuộc trong 1 ngày (~9 tiếng học)

**Nguyên tắc:** không cố dịch cả câu. Mỗi câu chỉ nhớ một cặp: **2–3 từ khóa của đề → 1 từ khóa của đáp án đúng**. Ví dụ câu 1: *"trace the error… 200+ files"* → *"dynamically"*. Đọc bản tiếng Việt (dòng `>` trong file MD) để hiểu ý, sau đó chỉ nhớ từ khóa tiếng Anh.

| Giờ | Việc cần làm | Mục tiêu |
|---|---|---|
| **07:30–08:00** | Đọc mục 1–4 của file này. Thuộc lòng nhóm A (18 từ) và 5 từ đầu của nhóm C (subsequent, input, structured, identify, replace). | Thuộc bảng từ khóa |
| **08:00–09:30** | **Vòng 1 – 94 câu mẹo đúng**: lướt nhanh câu 1→162 trong `CCARF_162.md`, bỏ qua các câu ở mục 5. Với mỗi câu, áp mẹo rồi nhìn đáp án ✅ để thấy mẹo đúng. Mỗi câu khoảng 1 phút. | Tin vào mẹo, quen mặt đề |
| 09:30–09:45 | Nghỉ | |
| **09:45–11:15** | **Vòng 2 – học thuộc AR1 + AR2 (22 câu)** ở mục 5. Mỗi câu đọc đề tiếng Việt, ghi vào giấy hoặc flashcard: *từ khóa đề → từ khóa đáp án đúng + chữ cái*. Mỗi câu khoảng 4 phút. | 22 thẻ nhớ |
| 11:15–12:00 | Tự kiểm tra 22 câu vừa học: che đáp án, đọc từ khóa đề, nói ra đáp án. Đánh dấu ❌ các câu sai. | |
| 12:00–13:00 | Nghỉ trưa (ngủ 15–20 phút giúp nhớ lâu hơn) | |
| **13:00–14:15** | **Vòng 2 – học thuộc AR3 (16 câu)**. Học theo cặp câu gần giống: 18–61, 28–134, 82–83. | 16 thẻ |
| **14:15–15:30** | **Vòng 2 – học thuộc AR4 (14 câu)**, cặp 114–116. | 14 thẻ |
| 15:30–15:45 | Nghỉ | |
| **15:45–17:00** | **Vòng 2 – học thuộc AR5 (16 câu)**, cặp 76–79. | 16 thẻ, đủ 68 câu |
| **17:00–18:00** | **Vòng 3 – ôn lại toàn bộ 68 thẻ**: che đáp án và tự trả lời. Câu sai thì cho vào xấp "khó". | |
| 18:00–19:30 | Nghỉ, ăn tối | |
| **19:30–20:30** | **Vòng 4 – làm cả 162 câu** theo thứ tự trong `CCARF_162.md`, che đáp án. Câu thuộc mục 5 thì trả lời theo trí nhớ, các câu còn lại dùng mẹo. Ghi lại số câu sai. | Đạt ≥ 85% |
| **20:30–21:30** | Học lại xấp "khó" và các câu sai ở vòng 4. Áp dụng lặp lại ngắt quãng: sai thì xem lại sau 10 phút, rồi sau 30 phút. | |
| **21:30–22:00** | Lướt lại một lần các thẻ "khó" rồi **đi ngủ**. Ngủ giúp củng cố trí nhớ. | |
| **Sáng hôm thi** | 30 phút: ôn bảng nhóm A/C và xấp thẻ "khó". | |

### Mẹo học nhanh
- **Học theo nhóm chủ đề** (AR1→AR5) chứ không theo thứ tự 1→162: các câu cùng chủ đề có đáp án theo cùng một kiểu tư duy, nên dễ nhớ hơn.
- **Nhớ hình dạng đáp án**: đáp án đúng thường dài, có từ *structured / include / metadata*, không có từ tuyệt đối.
- **Học thành tiếng**: đọc to "đề có X → chọn Y" giúp nhớ nhanh hơn chỉ đọc thầm.
- **Học cặp câu gần giống cùng lúc**: 17 cặp, học 1 nhớ 2.
- Trong `CCARF_162.json`, trường `meo` của mỗi câu đã có sẵn `tu_khoa_de` (từ khóa đề) và `tu_khoa_chon` (từ chỉ có trong đáp án đúng). Có thể dùng làm thẻ nhớ.

> ⚠️ Các tỉ lệ trên đo trên bộ 162 câu này. Đề thi thật có thể có câu mới, khi đó mẹo chỉ giúp tăng xác suất chọn đúng, không đảm bảo đúng.
