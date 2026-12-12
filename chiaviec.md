# Phân công công việc nhóm — Day26: AI Adoption & Change Management

> Tài liệu phân công cho 4 thành viên nhóm **4CE** thực hiện bài lab **K5 · L3 · Track 1 · Day26 · AI Adoption & Change Management** theo trình tự nối tiếp **1 → 2 → 3 → 4**.

---

## 1. Tóm tắt yêu cầu đề bài

- **Bối cảnh & nhiệm vụ:** Chọn **1 tình huống thật** (1 công cụ AI, 1 nhóm người dùng, 2–4 workflow và 1 triệu chứng quan sát được). Quét 5 vùng để tìm **1–2 nguyên nhân gốc có bằng chứng**, thiết kế workflow mới (**AS-IS → TO-BE**), đặt kiểm soát & lộ trình **30–60–90 ngày**, thiết kế hệ chỉ số 2 cấp và ra quyết định **Tiếp tục / Sửa / Dừng**. *(Không yêu cầu lập trình, API key hay dựng web dashboard).*
- **Hồ sơ bắt buộc trong 1 repo fork chung** (`K5-L3-Track1-DAY26-4CE-AIAdoptionChangeManagement`):
  1. `TEAM.md` *(ở thư mục gốc — bắt buộc)*: Danh sách đủ 4 thành viên (kể cả nhóm trưởng) + mục `INDIVIDUAL` của từng người.
  2. `report/dashboard-v2.md`: **Dashboard Hành Động v2** (Phạm vi, Quét 5 vùng, Khối A: Chẩn đoán–Can thiệp, AS-IS/TO-BE, Kiểm soát & Bàn giao, Lộ trình 30–60–90, Khối B: Chỉ số–Quyết định, Luật quyết định).
  3. `report/decision-memo.md`: **Memo quyết định ngắn** (5 ý, khớp hoàn toàn với Dashboard v2).
  4. `README.md`: Gắn link dẫn tới `report/dashboard-v2.md` và `report/decision-memo.md`.
- **Thang điểm:** 100 điểm (Phạm vi 15đ · Chẩn đoán 25đ · Thiết kế 25đ · Dashboard 25đ · Memo 10đ). Xem chi tiết tại [RUBRIC.md](RUBRIC.md).
- **Quy tắc bắt buộc ([RULES.md](RULES.md)):**
  - **Không bịa số liệu / phỏng vấn / log giả.** Chưa có số thì ghi `Chưa đo` kèm kế hoạch đo.
  - **Ẩn danh toàn bộ dữ liệu** trước khi đưa vào repo (vì repo fork là Public). Không commit thông tin nhạy cảm, tên khách hàng, mã định danh, API key.
  - Nếu có dùng AI hỗ trợ rà soát/gợi ý, ghi ngắn ở cuối `report/decision-memo.md` (dùng làm gì, giữ/sửa gì, kiểm lại thế nào).
- **Hạn nộp:** 23:59 ngày làm lab (UTC+7), nhóm trưởng nộp **1 link fork duy nhất** lên LMS.

---

## 2. Tổng quan phân công theo thứ tự thực hiện (1 → 2 → 3 → 4)

| Thứ tự | Họ và tên | MSSV | Vai trò chính | Phần việc phụ trách | Tiêu chí Rubric | Trọng số | Thời lượng gợi ý |
|---:|---|---|---|---|---|---:|---|
| **1** | **Nguyễn Hoàng Anh** | `2A202603385` | Điều phối · Khóa phạm vi & Chẩn đoán | Khóa phạm vi, triệu chứng, quét 5 vùng, chốt 1–2 nguyên nhân gốc `A1`, `A2` + bằng chứng | `P1`, `P2`, `C1`, `C2` | **32đ** | Phút 0–35 |
| **2** | **Nguyễn Thị Hồng Hạnh** | `2A202603537` | Framework & Thiết kế Workflow | Chọn framework, thiết kế can thiệp, vẽ AS-IS/TO-BE, kiểm soát 3 thời điểm & bàn giao, hoàn thiện Khối A | `C3`, `T1`, `T2` | **26đ** | Phút 35–65 |
| **3** | **Nguyễn Minh Quân** | `2A202603794` | Lộ trình & Đo lường (Khối B) | Lộ trình 30–60–90 ngày, thiết kế hệ chỉ số 2 cấp (`M#`), điền đủ trường đo lại được, nối Khối A ↔ Khối B | `T3`, `D1`, `D2` | **24đ** | Phút 65–95 |
| **4** | **Nguyễn Ngọc Quang** | `2A202603773` | Luật quyết định · Memo · QA & Chốt nộp | Chốt luật Tiếp tục/Sửa/Dừng, viết `decision-memo.md`, phản biện chéo, soát Rubric/Checklist, hoàn thiện `README.md` & `TEAM.md` | `D3`, `M1`, `M2` + QA/Nộp | **18đ + QA** | Phút 95–120 |

> **Lưu ý:** Mọi thành viên đều tự cập nhật phần `INDIVIDUAL` của mình trong `TEAM.md` ngay sau khi xong phần việc.

---

## 3. Chi tiết công việc & bàn giao cho từng thành viên

### Người 1 (Làm đầu tiên): Nguyễn Hoàng Anh — `2A202603385`
- **Tài liệu cần đọc:** [docs/01-de-bai-va-chuan-bi.md](docs/01-de-bai-va-chuan-bi.md), [docs/02-khoa-pham-vi.md](docs/02-khoa-pham-vi.md), [docs/03-chan-doan.md](docs/03-chan-doan.md)
- **Tệp thao tác:** Tạo mới `report/dashboard-v2.md` (viết Phần 1 & Phần 2).
- **Đầu việc cụ thể:**
  1. **Khóa phạm vi (`P1` — 8đ):**
     - Chốt **1 công cụ AI** cụ thể và chức năng liên quan.
     - Chốt **1 nhóm người dùng chính** (phân biệt rõ người dùng, người quyết định, người giữ dữ liệu, người nhận ca chuyển cấp) và mục tiêu công việc.
     - Mô tả **2–4 workflow** (đặt mã `W1`, `W2`…), mỗi workflow ghi đủ 6 trường: *Mã & tên, Điểm bắt đầu, Đầu vào, Các bước chính hiện tại, Đầu ra & điểm kết thúc, Ngoài phạm vi*.
  2. **Mô tả triệu chứng (`P2` — 7đ):**
     - Viết rõ **ai, ở bước nào, việc gì đang xảy ra, dấu hiệu quan sát/đo được, trong phạm vi nào** (không viết giả thuyết như "thiếu kỹ năng" thành triệu chứng).
     - Chốt **đơn vị quan sát** (1 phiếu / 1 hồ sơ / 1 ca…) và quy tắc đưa vào/loại ra.
  3. **Quét 5 vùng (`C1` — 5đ):**
     - Lập bảng đánh giá đủ cả 5 vùng: **Sẵn sàng, Workflow, Con người, Tin cậy, Đo lường**.
     - Mỗi vùng ghi rõ: *Tín hiệu đã thấy*, *Điều chưa biết*, và gắn nhãn `Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu`.
  4. **Chốt nguyên nhân gốc & bằng chứng (`C2` — 12đ):**
     - Chọn **1–2 nguyên nhân gốc** (đặt mã `A1`, `A2`) liên quan trực tiếp đến triệu chứng và có thể can thiệp.
     - Mỗi nguyên nhân phải có **ít nhất 1 bằng chứng kiểm chứng được** (quan sát, phỏng vấn ẩn danh, log, QA…) kèm mô tả phép đo/quan sát, thời điểm/phạm vi, đơn vị/mẫu số (nếu có) và hạn chế.
- **Đầu ra bàn giao cho Người 2:** `report/dashboard-v2.md` đã hoàn thành phần Phạm vi (`W1`–`W4`), Triệu chứng, Quét 5 vùng và bảng Nguyên nhân `A1`, `A2` kèm bằng chứng.

---

### Người 2 (Làm thứ 2): Nguyễn Thị Hồng Hạnh — `2A202603537`
- **Tài liệu cần đọc:** [docs/03-chan-doan.md](docs/03-chan-doan.md) (phần chọn framework), [docs/04-thiet-ke-can-thiep.md](docs/04-thiet-ke-can-thiep.md) (mục 1, 2, 3)
- **Tệp thao tác:** Tiếp tục viết vào `report/dashboard-v2.md` (Phần 3: Framework, Khối A, AS-IS/TO-BE, Kiểm soát & Bàn giao).
- **Đầu việc cụ thể:**
  1. **Chọn Framework phù hợp (`C3` — 8đ):**
     - Dựa trên `A1`, `A2` từ Người 1, chọn **1–2 công cụ phân tích phù hợp nhất** (*Readiness Check / Mollick / ADKAR / Chuỗi kiểm soát tin cậy* — không áp dụng dàn trải).
     - Giải thích rõ: **vì sao chọn** và **kết quả phân tích làm thay đổi thiết kế như thế nào**.
  2. **Thiết kế can thiệp & Workflow AS-IS / TO-BE (`T1` — 10đ):**
     - Nối từng nguyên nhân `A1`, `A2` với can thiệp cụ thể: *thay đổi tại bước nào (`W#`), ai thực hiện (owner), điều kiện hoàn thành*.
     - Lập bảng/sơ đồ so sánh **AS-IS (trước)** và **TO-BE (sau)** trên cùng đơn vị công việc: điểm bắt đầu/kết thúc, từng bước, phân ranh giới **Người làm / AI hỗ trợ / Người phê duyệt**, owner từng bước.
  3. **Kiểm soát 3 thời điểm & Tuyến bàn giao (`T2` — 8đ):**
     - Thiết kế cơ chế kiểm soát ở 3 thời điểm: **Trước khi AI xử lý**, **Khi có đầu ra AI**, **Sau khi dùng đầu ra** (mỗi điểm có owner và dấu hiệu theo dõi).
     - Ghi rõ quy tắc **bàn giao** (điều kiện kích hoạt, người chuyển, người nhận, thông tin tối thiểu, hạn phản hồi, xử lý quá hạn) và **đường lui (fallback)** khi AI sai, thiếu dữ liệu hoặc lỗi.
  4. **Lập bảng Khối A (Chẩn đoán & Can thiệp):** Điền đủ các cột từ `A#`, triệu chứng, vùng, workflow `W#`, bằng chứng, nguyên nhân gốc, framework, can thiệp; để sẵn cột `Chỉ số liên kết (M#)` cho Người 3 điền.
- **Đầu ra bàn giao cho Người 3:** `report/dashboard-v2.md` đã có đủ Framework, bảng Khối A (chờ mã `M#`), AS-IS/TO-BE và Kiểm soát 3 thời điểm + Bàn giao.

---

### Người 3 (Làm thứ 3): Nguyễn Minh Quân — `2A202603794`
- **Tài liệu cần đọc:** [docs/04-thiet-ke-can-thiep.md](docs/04-thiet-ke-can-thiep.md) (mục 4), [docs/05-do-luong-va-dashboard.md](docs/05-do-luong-va-dashboard.md)
- **Tệp thao tác:** Tiếp tục viết vào `report/dashboard-v2.md` (Phần 4: Lộ trình 30–60–90 ngày & Khối B: Đo lường; cập nhật cột `M#` ở Khối A).
- **Đầu việc cụ thể:**
  1. **Lộ trình triển khai 30–60–90 ngày (`T3` — 7đ):**
     - Xây dựng bảng cho 3 chặng: **0–30 ngày**, **31–60 ngày**, **61–90 ngày**.
     - Mỗi mốc ghi đủ 5 thông tin: *Việc phải xong, Người/nhóm phụ trách, Dữ liệu cần xem, Điều kiện qua mốc, Hành động nếu không qua*.
  2. **Thiết kế hai cấp chỉ số & Nối Khối A–B (`D1` — 5đ):**
     - Đặt mã `M1`, `M2`… đảm bảo tối thiểu **1 chỉ số cấp sản phẩm** (chất lượng đầu ra AI) và **1 chỉ số cấp workflow** (vận hành/thời gian/tỷ lệ làm lại/kết quả nghiệp vụ). Không chỉ đếm lượt dùng.
     - Cập nhật ngược mã `M#` vào cột *Chỉ số liên kết* ở **Khối A** để mọi dòng `A#` đều nối tới ít nhất 1 mã `M#`.
  3. **Hoàn thiện Khối B — Đảm bảo khả năng đo lại (`D2` — 12đ):**
     - Mỗi dòng chỉ số `M#` phải có đủ:
       - *Cấp đo & định nghĩa* (phân biệt đầu ra AI thô vs. đầu ra đã qua người kiểm).
       - *Công thức & đơn vị* (rõ tử số/mẫu số, quy tắc loại trừ, trung vị/trung bình).
       - *Baseline* (nếu chưa đo thì ghi `Chưa đo`, người đo, cách lấy mẫu, ngày dự kiến — không điền số 0 giả).
       - *Target & ngưỡng kích hoạt* (chiều tốt/xấu, kỳ đo).
       - *Dữ liệu đo* (nguồn/bảng ghi/cách quan sát, tần suất).
       - *Owner & hành động cụ thể khi xấu* (không chỉ ghi "theo dõi thêm").
- **Đầu ra bàn giao cho Người 4:** `report/dashboard-v2.md` hoàn chỉnh đến hết Lộ trình 30–60–90 và Khối B, mã `A#` ↔ `M#` khớp hoàn toàn.

---

### Người 4 (Người cuối): Nguyễn Ngọc Quang — `2A202603773`
- **Tài liệu cần đọc:** [docs/05-do-luong-va-dashboard.md](docs/05-do-luong-va-dashboard.md) (phần Chốt mốc quyết định), [docs/06-memo-va-nop-bai.md](docs/06-memo-va-nop-bai.md), [RUBRIC.md](RUBRIC.md), [SUBMISSION.md](SUBMISSION.md)
- **Tệp thao tác:** Hoàn thiện phần cuối `report/dashboard-v2.md`, tạo `report/decision-memo.md`, cập nhật `README.md` và rà soát `TEAM.md`.
- **Đầu việc cụ thể:**
  1. **Chốt Luật quyết định trong Dashboard (`D3` — 8đ):**
     - Viết rõ 3 nhánh **Dừng / Sửa / Tiếp tục** theo thứ tự ưu tiên rủi ro → chất lượng → mở rộng.
     - Mỗi nhánh ghi đủ: *Chỉ số `M#` hoặc sự cố kích hoạt, Kỳ đo/thời điểm kích hoạt, Hành động cụ thể, Người thực hiện, Mốc kiểm tra lại*.
     - Nêu rõ **quy tắc ưu tiên** khi chỉ số trái chiều (ví dụ: tốc độ tăng nhưng lỗi QA tăng thì ưu tiên ngưỡng chất lượng/rủi ro).
  2. **Viết `report/decision-memo.md` (`M1` — 6đ, `M2` — 4đ):**
     - Mở đầu bằng quyết định rõ ràng (**Tiếp tục / Sửa / Dừng**) và nêu rõ là kết luận theo dữ liệu đã đo hay đề xuất có điều kiện.
     - Viết đủ 5 ý khớp hoàn toàn với Dashboard v2:
       1. Triệu chứng & nguyên nhân (`W#`, `A#`).
       2. Bằng chứng & framework đã dùng.
       3. Can thiệp chính & người phụ trách.
       4. Quyết định & căn cứ (dẫn mã `M#`, so với ngưỡng; nếu chưa đo thì nêu điều kiện & giới hạn).
       5. **Việc tiếp theo (`M2`):** Ai làm gì, hạn khi nào, kiểm lại bằng gì, khi nào đổi quyết định.
     - Thêm ghi chú ngắn ở cuối memo về việc sử dụng AI (nếu nhóm có dùng) theo [RULES.md](RULES.md).
  3. **Phản biện chéo & Chốt hồ sơ nộp bài:**
     - Chọn ngẫu nhiên 1 dòng `A#` → lần sang `M#` → đối chiếu `decision-memo.md`, kiểm tra 4 câu hỏi phản biện trong [docs/06-memo-va-nop-bai.md](docs/06-memo-va-nop-bai.md).
     - Rà soát toàn bộ [Checklist tự kiểm trong RUBRIC.md](RUBRIC.md), đảm bảo không có dữ liệu nhạy cảm chưa ẩn danh.
     - Gắn link tới `report/dashboard-v2.md` và `report/decision-memo.md` trong `README.md`.
     - Kiểm tra `TEAM.md` đã có đủ 4 thành viên và phần `INDIVIDUAL` của từng người, không còn dòng mẫu.
     - Xác nhận repo sẵn sàng để nhóm trưởng nộp **1 link fork duy nhất** lên LMS trước **23:59 (UTC+7)**.

---

## 4. Quy trình phối hợp & Checklist bàn giao chung

1. **Thống nhất nhanh (5 phút đầu):** Cả 4 người cùng chốt nhanh 1 tình huống thật (công cụ AI + nhóm người dùng + vấn đề đang gặp) để Người 1 bắt tay viết ngay.
2. **Làm nối tiếp, tránh xung đột file:**
   - Người trước xong → `commit` & `push` lên nhánh chính (hoặc báo trên nhóm chat) → Người sau `pull` về làm tiếp.
   - Trong lúc chờ đến lượt, Người 2/3/4 đọc trước phần tài liệu `docs/` tương ứng và chuẩn bị sẵn cấu trúc bảng nháp.
3. **Cập nhật `TEAM.md`:** Sau khi hoàn thành phần việc của mình, mỗi người tự điền đầy đủ mục `### HoVaTen-MSSV` trong `TEAM.md` (*Công việc đã làm, Minh chứng, Điều đã học*).
4. **Trước khi nộp bài (cả nhóm cùng kiểm):**
   - [ ] Lần được mạch logic không đứt đoạn: Triệu chứng → Bằng chứng → Nguyên nhân (`A#`) → Can thiệp → Chỉ số (`M#`) → Luật quyết định → Memo.
   - [ ] Phạm vi, đơn vị, mẫu số, mã `W#`/`A#`/`M#` và quyết định giữa `dashboard-v2.md` và `decision-memo.md` khớp 100%.
   - [ ] Số chưa đo được đánh dấu rõ `Chưa đo` + kế hoạch đo; không có số bịa.
   - [ ] `TEAM.md` nằm ở thư mục gốc, đủ cả 4 người, không còn dòng điền mẫu.
   - [ ] Đã gắn link 2 file báo cáo vào `README.md` và kiểm tra mở được trên GitHub.
