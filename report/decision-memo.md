# Memo Quyết Định — Pilot Trợ lý AI sàng lọc CV kỹ thuật (Nhóm 4CE)

- **Phạm vi:** Công cụ **4CE CV Screening Assistant** · Nhóm người dùng chính: **HR Recruiter** tại **5 SME phần mềm** (~250 CV/tháng/SME) · 3 workflow **`W1`–`W3`** cho 4 vị trí `Dev`, `QA`, `BA`, `PM` · Đơn vị quan sát: **`1 CV–JD`** (loại CV trùng trong 30 ngày, vị trí phi kỹ thuật/CTO–VP; tách riêng sổ ngoại lệ cho CV lỗi định dạng, nghi rò PII và khiếu nại).
- **Đối chiếu chi tiết:** [Dashboard Hành Động v2](dashboard-v2.md).

---

## Quyết định mở đầu

**QUYẾT ĐỊNH: SỬA TRƯỚC KHI CHẠY — CHỈ TIẾP TỤC MỞ PILOT MỨC 0 KHI ĐẠT ĐIỀU KIỆN TIÊN QUYẾT** *(Chưa mở Mức 1 · Chưa mở rộng)*

> **Tính chất kết luận:** Đây là **đề xuất có điều kiện**, **chưa phải kết luận theo dữ liệu đã đo**, vì dự án đang ở mốc chuẩn bị **Ngày 0** và toàn bộ 9 chỉ số **`M1`–`M9` hiện đang ở trạng thái `Chưa đo`**. Nhóm không tuyên bố Pilot đã đạt hiệu quả và chỉ cho phép mở chạy Mức 0 (Ngày 15–44, HR duyệt 100%) sau khi hoàn tất điều kiện tiên quyết Tuần 1–2.

---

## 1. Triệu chứng quan sát được và Nguyên nhân gốc (`W1`–`W3`, `A1`–`A2`)

- **Triệu chứng** *(ghi nhận từ hiện trạng chuẩn bị Pilot trước Ngày 0; số liệu định lượng `Chưa đo`)*: Tại 5 SME phần mềm, dù Trợ lý AI đã sinh bảng điểm sơ bộ và 5 câu hỏi gợi ý từ `W1`, **HR Recruiter** ở bước rà soát **`W2`** vẫn phải mở lại CV gốc đọc từ đầu hoặc chỉnh sửa điểm thủ công nhiều lần trước khi dám chốt *Mời phỏng vấn / Loại*; khi chuyển ca biên sang **`W3`**, **Tech Lead** nghi ngại điểm AI và yêu cầu xem lại hồ sơ gốc, gây làm lại (rework) và cản trở mục tiêu rút thời gian lọc về **≤ 6 phút/CV**.
- **2 nguyên nhân gốc đang xử lý:**
  - **`A1` (Tin cậy & Workflow · `W1`, `W2`):** Điểm AI chưa bảo đảm chuẩn trích dẫn kỹ thuật đồng thuận giữa HR–Tech Lead, đồng thời luồng Mức 0 chạy tách rời ATS làm phát sinh thao tác đối chiếu và nhập tay ngược về ATS.
  - **`A2` (Tin cậy & Workflow · `W1`, `W2`, `W3`):** Thiếu luật phân luồng ca biên/ca rủi ro, thiếu điều kiện bàn giao có hạn phản hồi sang Tech Lead và thiếu lưới kiểm soát 3 thời điểm (đặc biệt cổng chặn PII ở `W1` và đường lui khi AI sai hoặc thiếu căn cứ).

---

## 2. Bằng chứng và Framework đã dùng

- **Bằng chứng đi trước (định tính trước Ngày 0 · định lượng `Chưa đo`):**
  - Hồ sơ phân tích 8 nhóm stakeholder chuẩn bị Pilot 5 SME (Day 25): **Tech Lead** phản ánh lo ngại AI *"không hiểu ngữ cảnh kỹ thuật, chấm điểm cảm tính, thiếu bằng chứng trích dẫn"*; **HR Recruiter / Trưởng phòng HR** lo *"chấm lệch nhiều gây mất thêm thời gian rà soát lại từ đầu"*.
  - Phương án kỹ thuật Mức 0 chốt với **IT/ATS**: dùng xuất file và hàng chờ duyệt độc lập (chưa tích hợp API vào ATS trong 90 ngày Pilot).
  - Yêu cầu giữ cửa của **Legal/DPO** theo Luật AI Điều 9, 11 (nhóm rủi ro cao): ẩn danh PII **≥ 99%** (**0 ca rò rỉ/200 CV**), kiểm thử chống thiên vị **100 cặp CV** (**< 3/100 điểm**) và cơ chế tạm dừng tức thì.
  - *Hạn chế & kế hoạch kiểm chứng:* chưa có số đo vận hành thực tế (`Chưa đo`); toàn bộ baseline sẽ được đo trên **200 CV đầu tiên** (10 ca/tổ hợp 5 SME × 4 vị trí) trong Ngày 1–14 trước khi chạy TO-BE.
- **Framework đã chọn và tác động đến thiết kế:**
  - **Chuỗi kiểm soát tin cậy** *(chính cho `A2`, hỗ trợ `A1`)*: giúp phát hiện 3 lỗ hổng chặn lỗi → thêm cổng chặn đầu vào/PII trước khi AI chấm (`W1`), quy tắc **"không trích dẫn thì không tính điểm"** (`W1`→`W2`), luật chuyển bắt buộc ca sát ngưỡng ±5 điểm sang `W3`, hạn phản hồi 2 ngày làm việc (`B1`) và đường lui dừng tức thì (`B3/L5`).
  - **Mollick** *(chính cho `A1`)*: chỉ ra bước chấm điểm đang là *"Delegated trên giấy nhưng Just Me trên thực tế"* → đổi cách HR rà soát sang kiểm tra trích dẫn từng tiêu chí và chốt cứng ranh giới **AI chỉ tạo nháp điểm có trích dẫn, quyết định Mời/Loại luôn thuộc về người (Just Me)**.
  - *Không chọn ADKAR* vì vùng Con người đang `Chưa đủ dữ liệu` (giữ giả thuyết "HR chưa quen thao tác" để kiểm lại sau buổi hướng dẫn 30 phút ở Tuần 4) và *không làm lại Readiness Check* vì phạm vi Pilot Mức 0 đã chốt ở Day 25.

---

## 3. Can thiệp chính, Người phụ trách và Điều kiện hoàn thành

| Nguyên nhân | Can thiệp chính trên workflow TO-BE | Owner chính | Điều kiện hoàn thành |
|---|---|---|---|
| **`A1`** (`W1`, `W2`) | (1) Bắt buộc AI chấm từng tiêu chí kèm trích dẫn gốc từ CV; thiếu trích dẫn thì không tính điểm và gắn cờ. (2) HR rà soát theo **mẫu kiểm tra trích dẫn từng tiêu chí**, chỉ đọc phần CV bị gắn cờ; sửa quá ±10 điểm phải ghi lý do. (3) Hỗ trợ bằng **mẫu cập nhật kết quả chuẩn** về ATS. | **Trưởng phòng HR** (mẫu rà soát), **Tech Lead** (đồng ký khung năng lực & quy tắc trích dẫn), **IT/ATS** (mẫu nhập ATS). | Khung năng lực 4 vị trí và quy tắc trích dẫn được HR & Tech Lead ký **trước khi chấm lô 200 CV đầu tiên**; 100% ca trong 200 CV áp dụng mẫu rà soát. |
| **`A2`** (`W1`, `W2`, `W3`) | Ban hành **luật phân luồng 3 nhánh** ở `W2` (tự chốt / bắt buộc chuyển `W3` khi điểm trong ±5 điểm quanh ngưỡng, khó đánh giá kỹ thuật hoặc có khiếu nại / nhóm ngoại lệ thủ công), kèm **kiểm soát 3 thời điểm**, **3 quy tắc bàn giao (`B1`–`B3`, hạn `B1` = 2 ngày làm việc)** và **6 đường lui (`L1`–`L6`)** quay về quy trình thủ công AS-IS. | **Trưởng phòng HR** (luật phân luồng), **Tech Lead** (nhận `W3`), **Legal/DPO** (cổng PII, quyền dừng `B3/L5`), **IT/ATS** (cổng đầu vào). | Luật phân luồng & `B1`–`B3` ban hành **trước khi mở Mức 0 (Ngày 15)**; kiểm thử PII trên 200 CV hoàn tất trước Ngày 30; ghi nhận 100% ca chuyển `W3` trong 30 ngày đầu. |

---

## 4. Quyết định và Căn cứ đo lường (`M1`–`M9`)

- **Vì sao chưa mở Mức 1 / chưa mở rộng ngay:** Tất cả 4 chỉ số cấp sản phẩm (`M1`–`M4`, đo trên bản nháp AI trước khi HR sửa) và 5 chỉ số cấp workflow (`M5`–`M9`, đo công việc HR & Tech Lead) đều đang **`Chưa đo`**. Theo luật quyết định ở Mục 5 [Dashboard v2](dashboard-v2.md), chỉ được phép tiếp tục/chuyển mức khi đạt **đồng thời** cỡ mẫu và ngưỡng:
  - **Cấp sản phẩm:** `M1` trích dẫn hợp lệ **= 100%**; `M2` khớp nhãn Tech Lead **≥ 90%** (≥ 180/200 CV); `M3` ẩn danh PII **≥ 99%** (≥ 198/200) **và 0 ca lọt**; `M4` chênh lệch điểm theo cặp **< 3/100 điểm** trên đủ 100 cặp.
  - **Cấp workflow:** `M5` tỷ lệ đọc lại toàn bộ CV **giảm so với AS-IS (hoặc giữ 0% nếu baseline = 0%)**; `M6` trung vị thời gian lọc **≤ 6 phút/CV**; `M7` tỷ lệ HR sửa điểm lớn (> ±10đ) **< 15% trên ≥ 500 ca thực** (tối đa 74/500 ca); `M8` phân luồng đúng **= 100%**; `M9` Tech Lead phản hồi đúng hạn 2 ngày làm việc **= 100%** *(nếu `mẫu số = 0` do chưa phát sinh ca thật `W3`, ghi `Chưa đủ dữ liệu` và kiểm tra bàn giao `B1` bằng ca thử riêng)*.
- **Quy tắc ưu tiên khi chỉ số trái chiều:** **Rủi ro & Tuân thủ (`M3`, `M4`, `B3/L5`) > Chất lượng, Làm lại & Kiểm soát (`M1`, `M2`, `M7`, `M8`, `M9`, `L6`) > Tốc độ, Công sức & Độ đủ mẫu (`M5`, `M6`)**. Do đó, nếu tốc độ lọc đạt `M6 ≤ 6 phút/CV` nhưng `M1 < 100%`, `M2 < 90%`, `M7 ≥ 15%` hoặc `M8 < 100%` thì vẫn chọn **Sửa**, không lấy tốc độ để biện minh mở Mức 1. Tại Ngày 44, nếu `M7` chưa đủ 500 ca thực hoặc `M4` chưa hoàn tất (nhưng 0 sự cố PII/`L6`), chỉ gia hạn Mức 0 đến Ngày 60 khi có phê duyệt bằng văn bản của Trưởng phòng HR & Legal/DPO; nếu không được phê duyệt gia hạn, HR quay về xử lý thủ công AS-IS và trình lại Ngày 60.
- **Phạm vi dừng và đường lui an toàn:** Bất kỳ **1 ca rò PII (`M3`)** kích hoạt **Dừng tức thì toàn bộ Pilot (`B3/L5`)** do Legal/DPO quyết định; **lỗi lặp cùng loại trên cùng 1 vị trí** *(tái diễn sau 1 lần hiệu chỉnh hoặc ở ≥ 2 lô liên tiếp)* kích hoạt **Dừng cục bộ vị trí đó (`L6`)** do Trưởng phòng HR & Tech Lead quyết định. Mọi trường hợp dừng đều chuyển ca về **quy trình thủ công AS-IS** để không ách tắc tuyển dụng và chỉ mở lại sau khi sửa và kiểm thử lại đạt ngưỡng.

---

## 5. Việc tiếp theo

| Bước & Việc cụ thể | Người thực hiện | Hạn hoàn thành | Cách kiểm lại (bằng chứng / chỉ số) | Điều kiện đổi quyết định |
|---|---|---|---|---|
| **1. Chốt nền tảng & pháp lý:** Cấp quyền đọc tối thiểu ATS, ký khung năng lực 4 vị trí, quy tắc trích dẫn, mẫu nhập ATS và quy tắc `B1`–`B3`. | **IT/ATS**, **Trưởng phòng HR**, **Tech Lead** | **Ngày 7** *(Tuần 1)* | Biên bản cấp quyền ATS và khung năng lực 4 vị trí có chữ ký HR & Tech Lead. | Thiếu quyền đọc hoặc chưa ký khung → **Hoãn mở Mức 0**, giữ AS-IS. |
| **2. Đo baseline AS-IS & kiểm thử cổng PII:** Chấm độc lập 200 CV chuẩn (AS-IS) cho `M1`, `M2`, `M5`, `M6`, `M7` tham chiếu và đối chiếu `M8`; kiểm thử cổng PII (`M3`), chạy nền 100 cặp (`M4`) và chốt lịch sử `M9` 30 ngày trước Ngày 0 *(thiếu lịch sử thì ghi mốc tham chiếu từ Ngày 15)*. | **Trưởng phòng HR**, **Tech Lead**, **Legal/DPO**, **IT/ATS** | **Ngày 14** *(trước khi mở Mức 0)* | Bảng baseline 200 CV (`M1`–`M3`, `M5`–`M8`), biên bản nền 100 cặp (`M4`), chốt mốc `M9`, nhật ký cổng PII không có ca lọt. | Nếu `M3 < 99%` hoặc có ca lọt PII → **Chặn mở Mức 0**, IT sửa bộ lọc và kiểm lại đủ 200 CV. |
| **3. Mở Mức 0 (HR duyệt 100%) & hướng dẫn 30 phút:** Chạy TO-BE thực tế (Ngày 15–44), đo lại bộ 200 CV theo TO-BE, hướng dẫn HR phân luồng ở Tuần 4 và soát giữa đợt. | **HR Recruiter**, **Trưởng phòng HR**, **Tech Lead** | **Ngày 30** *(kiểm tra giữa đợt)* | Báo cáo `M1`–`M3` trên 200 CV, nhật ký `W2`–`W3` (`M5`, `M6`, `M8`, `M9`), sổ ngoại lệ. | Có ca lọt PII → **Dừng tức thì (`B3/L5`)**. Trượt `M1`/`M2`/`M8`/`M9` → **Sửa** trong Mức 0, chưa xét Mức 1. |
| **4. Hoàn tất kiểm thử chống thiên vị & chốt Mức 0:** Chạy đủ 100 cặp CV (`M4`), tổng hợp dữ liệu Ngày 15–44 (kiểm tra đủ ≥ 500 ca thực cho `M7`). | **Legal/DPO** (`M4`), **Trưởng phòng HR** (chốt Mức 0) | **Ngày 44** | Biên bản 100 cặp `M4`, bảng tổng hợp `M1`–`M9` kỳ Ngày 15–44 và sổ lỗi mở. | Đạt đủ `M1`–`M9` & đủ mẫu → **Đề xuất thử Mức 1** (HR vẫn chốt Mời/Loại). Thiếu mẫu hoặc trượt ngưỡng → **Giữ Mức 0 / Sửa**, không giảm mức duyệt. |
| **5. Đánh giá sau Mức 0 & chốt mở rộng Pilot:** Báo cáo riêng dữ liệu Ngày 45–60 (Ngày 60) và Ngày 61–90 kèm 200 CV QA mới (Ngày 90) cho Giám đốc SME. | **Trưởng phòng HR**, **Tech Lead**, **Legal/DPO** → **Giám đốc SME** quyết định | **Ngày 60** & **Ngày 90** | Bảng đối chiếu `M1`–`M9` theo từng SME/vị trí, số giờ tiết kiệm, chi phí và danh sách lỗi đã đóng. | Ngày 60 trượt sau 1 vòng sửa → **Dừng cục bộ / quay về AS-IS**. Ngày 90 đạt đủ `M1`–`M9`, 0 sự cố mở và đủ ngân sách/nhân sự → **Tiếp tục mở rộng sau Pilot**. |

---

## Ghi chú sử dụng AI (theo [RULES.md](../RULES.md))

- **Mục đích sử dụng:** Nhóm sử dụng công cụ AI hỗ trợ (Antigravity / Gemini, Claude Code) để rà soát độ đầy đủ theo `RUBRIC.md`, cấu trúc bảng Dashboard v2 (`Khối A`, `Khối B`, lộ trình 30–60–90, luật quyết định), phác thảo bản nháp memo và kiểm tra chéo tính nhất quán giữa các mã `W#`/`A#`/`M#`/`B#`/`L#`.
- **Những gì đã giữ / sửa:** Giữ cấu trúc bảng và khung đối chiếu; tự chỉnh sửa toàn bộ nội dung bám sát tình huống thực tế của nhóm 4CE (5 SME phần mềm, 4 vị trí `Dev/QA/BA/PM`, hồ sơ stakeholder Day 25), bỏ mọi số liệu giả định không có căn cứ và ghi rõ `Chưa đo` cho toàn bộ `M1`–`M9`.
- **Cách kiểm lại:** Thành viên phụ trách QA (Nguyễn Ngọc Quang) đối chiếu từng dòng `A1`/`A2` → `M1`–`M9` → Luật quyết định → Memo trên 4 câu hỏi phản biện chéo (`docs/06-memo-va-nop-bai.md`) và toàn bộ checklist `RUBRIC.md` / `RULES.md` để bảo đảm không có dữ liệu nhạy cảm chưa ẩn danh và khớp 100% đơn vị, mẫu số, ngưỡng và chủ sở hữu.
