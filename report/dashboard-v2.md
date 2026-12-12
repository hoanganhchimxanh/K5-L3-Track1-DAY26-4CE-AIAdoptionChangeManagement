# Dashboard Hành Động v2 — Trợ lý AI sàng lọc CV kỹ thuật cho SME phần mềm

> **Dự án:** Trợ lý AI sàng lọc CV kỹ thuật cho SME phần mềm (Nhóm **4CE** · Giai đoạn chuẩn bị & khởi chạy Pilot 90 ngày trên 5 SME, Mức 0 → Mức 1).  
> **Trạng thái:** Hoàn thiện đầy đủ 5 phần — Phạm vi & chẩn đoán (Nguyễn Hoàng Anh), Framework & Khối A/AS-IS–TO-BE/Kiểm soát (Nguyễn Thị Hồng Hạnh), Lộ trình 30–60–90 & Khối B (Nguyễn Minh Quân), Luật quyết định, Memo & QA (Nguyễn Ngọc Quang). Toàn bộ chỉ số `M1`–`M9` hiện ở trạng thái **`Chưa đo`** (mốc chuẩn bị Ngày 0); kết luận tại [Memo quyết định](decision-memo.md) là **đề xuất có điều kiện**.

---

## 1. Khóa phạm vi và Triệu chứng (`P1`, `P2`)

### 1.1. Công cụ AI, nhóm người dùng chính và mục tiêu công việc (`P1`)

- **Công cụ AI (duy nhất):** **Trợ lý AI sàng lọc CV kỹ thuật (4CE CV Screening Assistant)** — thực hiện 4 chức năng chính trong quy trình sơ tuyển: (1) ẩn danh thông tin định danh cá nhân (PII) đầu vào, (2) chấm điểm mức độ phù hợp của CV theo khung năng lực chuẩn cho 4 vị trí kỹ thuật (`Dev`, `QA`, `BA`, `PM`), (3) trích dẫn bằng chứng gốc từ CV cho từng tiêu chí điểm, và (4) đề xuất 5 câu hỏi phỏng vấn sơ bộ đưa vào hàng chờ HR duyệt.
- **Nhóm người dùng chính:** **Chuyên viên tuyển dụng (HR Recruiter) tại 5 SME phần mềm** tham gia Pilot (trực tiếp thao tác hằng ngày trên hàng chờ duyệt, xử lý trung bình ~250 CV/tháng/SME).
- **Phân biệt các vai trò liên quan (không gộp vào nhóm người dùng chính):**
  - **Người quyết định quy trình & nghiệp vụ:** Trưởng phòng HR SME (duyệt khung năng lực 4 vị trí, phê duyệt cổng chuyển Mức 0 → Mức 1) và Giám đốc / Founder SME (duyệt ngân sách/tiếp tục sử dụng sau Pilot).
  - **Người chịu trách nhiệm dữ liệu & tuân thủ:** Quản trị ATS / IT nội bộ SME (xuất dữ liệu CV chuẩn, cấp quyền đọc tối thiểu) và Phụ trách Pháp chế & Bảo mật — Legal/DPO (kiểm soát ẩn danh PII, chống thiên vị, tuân thủ Luật AI Điều 9, 11).
  - **Người nhận ca chuyển cấp & thẩm định kỹ thuật:** Tech Lead / Hiring Manager SME (đồng định nghĩa bộ đề chuẩn 200 CV và thẩm định các ca biên/tranh chấp kỹ thuật).
  - **Người bị ảnh hưởng:** Ứng viên kỹ thuật (`Dev`, `QA`, `BA`, `PM`).
- **Mục tiêu công việc (không lấy "tăng lượt dùng AI" làm đích):** Giúp HR Recruiter ra quyết định sơ tuyển **nhanh hơn** (hướng tới ≤ 6 phút/CV), **nhất quán theo khung năng lực kỹ thuật** và **an toàn về bảo mật/công bằng** (0 rò rỉ PII, có căn cứ trích dẫn) để chuyển đúng ứng viên phù hợp sang vòng phỏng vấn kỹ thuật với Tech Lead. Một ca được coi là **xử lý xong** khi hồ sơ đã có quyết định sơ tuyển cuối cùng (*Mời phỏng vấn* hoặc *Loại*) được cập nhật lên ATS và gửi thông báo trạng thái cho ứng viên.

### 1.2. Các workflow trong phạm vi (`W1`–`W3`)

| Trường | `W1` · Tiếp nhận, ẩn danh PII & chấm điểm sơ bộ CV | `W2` · Rà soát, chỉnh điểm & chốt sơ tuyển (Mức 0: HR duyệt 100%) | `W3` · Chuyển cấp thẩm định kỹ thuật & xử lý ca biên / khiếu nại |
|---|---|---|---|
| **Điểm bắt đầu** | Có đợt tuyển dụng `Dev/QA/BA/PM` và HR/IT xuất lô CV mới từ ATS theo lịch (hằng ngày/theo đợt). | Hồ sơ đã qua `W1` xuất hiện trong hàng chờ duyệt của HR Recruiter kèm điểm AI, trích dẫn và 5 câu hỏi gợi ý. | HR Recruiter gắn cờ **ca biên** (điểm sát ngưỡng đạt/loại, năng lực kỹ thuật khó đánh giá) hoặc ứng viên gửi yêu cầu xem lại kết quả sơ tuyển. |
| **Đầu vào** | Lô file CV ứng viên (PDF/DOCX) + mô tả công việc (JD) và khung năng lực chuẩn của vị trí từ ATS nội bộ SME. | Hồ sơ CV đã ẩn danh + bảng điểm AI theo tiêu chí + đoạn trích dẫn gốc + 5 câu hỏi gợi ý từ `W1` (kèm quyền đối chiếu CV gốc khi cần). | Gói hồ sơ ca biên/khiếu nại (CV ẩn danh, điểm AI, điểm/ghi chú của HR, câu hỏi cần thẩm định kỹ thuật) từ `W2`. |
| **Các bước chính hiện tại** | 1. IT/HR xuất file CV độc lập từ ATS (chưa tích hợp API sâu).<br>2. Hệ thống ẩn danh PII (tên, SĐT, email, địa chỉ, ảnh).<br>3. **AI** chấm điểm theo khung năng lực, trích dẫn căn cứ và tạo 5 câu hỏi sơ bộ.<br>4. Đẩy kết quả vào hàng chờ duyệt độc lập. | 1. HR Recruiter mở hồ sơ trong hàng chờ.<br>2. Đối chiếu điểm AI với yêu cầu JD (thực tế hiện nay HR thường mở lại CV gốc đọc từ đầu).<br>3. HR chấp nhận hoặc tự sửa điểm, chọn trạng thái (*Mời phỏng vấn / Loại / Chuyển `W3`*).<br>4. HR cập nhật tay kết quả ngược lại hệ thống ATS. | 1. HR gửi gói hồ sơ ca biên sang Tech Lead / Hiring Manager qua kênh nội bộ.<br>2. Tech Lead đọc CV và đánh giá chuyên môn kỹ thuật.<br>3. Tech Lead trả kết luận (*Đạt / Không đạt*) và nhận xét kỹ thuật.<br>4. HR cập nhật quyết định cuối cùng và ghi nhận ca lệch (nếu có). |
| **Đầu ra & điểm kết thúc** | Hồ sơ đã ẩn danh có bảng điểm AI + trích dẫn + 5 câu hỏi nằm sẵn trong hàng chờ duyệt của HR (`W2`). | Quyết định sơ tuyển cuối cùng (*Mời phỏng vấn* hoặc *Loại*) được ghi nhận trên ATS và ứng viên nhận thông báo trạng thái (có ghi chú AI hỗ trợ theo Luật AI Điều 11). | Kết luận thẩm định kỹ thuật từ Tech Lead được chốt, cập nhật kết quả cuối cùng cho ứng viên và lưu ca mẫu vào danh sách hiệu chỉnh khung năng lực. |
| **Ngoài phạm vi** | CV thuộc vị trí phi kỹ thuật (Sales, Marketing, Kế toán…), vị trí cấp lãnh đạo (CTO/VP), hoặc tích hợp API ghi trực tiếp vào ATS trong 90 ngày Pilot. | Phỏng vấn kỹ thuật chuyên sâu, đàm phán lương/offer, và chế độ tự động loại ứng viên không qua người duyệt (chỉ xem xét sau khi đạt cổng lên Mức 1). | Khiếu nại pháp lý ngoài quy trình tuyển dụng hoặc đào tạo lại mô hình nền (base LLM). |

### 1.3. Triệu chứng quan sát được và Đơn vị quan sát (`P2`)

- **Triệu chứng quan sát được (tách khỏi giả thuyết nguyên nhân):**
  - **Ai & ở bước nào:** **HR Recruiter** tại bước rà soát và ra quyết định sơ tuyển (**`W2`**, chịu tác động từ đầu ra **`W1`**) và **Tech Lead** khi tiếp nhận ca chuyển tiếp (**`W3`**) tại 5 SME phần mềm trong giai đoạn chuẩn bị & triển khai Pilot Mức 0.
  - **Dấu hiệu quan sát được:** Dù Trợ lý AI đã sinh bảng điểm sơ bộ và 5 câu hỏi gợi ý trong hàng chờ duyệt, HR Recruiter vẫn phải **mở lại CV gốc để đọc và đánh giá thủ công từ đầu** hoặc **chỉnh sửa điểm thủ công nhiều lần** trước khi dám bấm duyệt/loại; khi chuyển ca sang `W3`, Tech Lead nghi ngại tính chính xác kỹ thuật của điểm AI và yêu cầu xem lại hồ sơ gốc, khiến quy trình bị **làm lại (rework)** thay vì rút gọn thời gian lọc về mục tiêu ≤ 6 phút/CV.
  - **Trạng thái số liệu & kế hoạch đo baseline:** Do dự án đang ở mốc **chuẩn bị mở Pilot Mức 0 (Tuần 1–4)**, các chỉ số định lượng hiện trạng (thời gian trung vị xử lý/CV, tỷ lệ ca HR phải đọc lại toàn bộ CV, tỷ lệ ca chỉnh điểm > ±10 điểm, tỷ lệ khớp nhãn với Tech Lead) đều ở trạng thái **`Chưa đo` thực tế trên pilot**. Nhóm sẽ đo baseline trên **200 CV đầu tiên** (bộ đề chuẩn & lô Mức 0 trong 30 ngày đầu trên 5 SME, trải đều 4 vị trí `Dev/QA/BA/PM`) trước khi đánh giá cổng Mức 1.
- **Đơn vị quan sát & quy tắc đưa vào / loại ra:**
  - **Đơn vị quan sát:** **1 ca = 1 hồ sơ CV hợp lệ của 1 ứng viên ứng tuyển vào 1 vị trí kỹ thuật** (`1 CV–JD`).
  - **Quy tắc đưa vào:** CV ứng tuyển 4 vị trí `Dev`, `QA`, `BA`, `PM`, định dạng đọc được (PDF/DOCX), đi qua luồng `W1` → `W2` (và `W3` nếu có gắn cờ) trong kỳ đo.
  - **Quy tắc loại ra & theo dõi riêng:**
    - CV nộp trùng (cùng ứng viên, cùng vị trí trong vòng 30 ngày): chỉ tính **1 ca** (bản mới nhất), loại bản trùng khỏi mẫu số.
    - CV ngoài 4 vị trí kỹ thuật hoặc cấp lãnh đạo (CTO/VP): **loại khỏi phạm vi**.
    - CV lỗi định dạng/scan không trích xuất được văn bản, ca nghi rò rỉ PII, hoặc ca ứng viên khiếu nại: **tách theo dõi riêng ở nhóm ngoại lệ** (không gộp làm loãng trung bình của ca chuẩn).

---

## 2. Chẩn đoán: Quét 5 vùng và Nguyên nhân gốc (`C1`, `C2`)

### 2.1. Quét 5 vùng trước khi chọn nguyên nhân (`C1`)

| Vùng | Tín hiệu đã thấy (từ hồ sơ chuẩn bị Pilot 5 SME — Day 25) | Điều chưa biết / Chưa đo | Đánh giá trạng thái |
|---|---|---|---|
| **1. Sẵn sàng** | Đã có mục tiêu nghiệp vụ rõ (≤ 6 phút/CV; 250 CV/tháng/SME) và định hướng dùng xuất file độc lập khỏi ATS ở Pilot để không làm nặng đội IT. Tuy nhiên **bộ đề chuẩn 200 CV** và **khung năng lực 4 vị trí** chưa được HR & Tech Lead cùng ký chốt hoàn chỉnh trước ngày 0; định dạng file xuất chuẩn & tài khoản đọc tối thiểu từ ATS cần IT xác nhận trong Tuần 1. | Chất lượng dữ liệu CV thực tế tại từng SME (tỷ lệ CV scan ảnh/thiếu cấu trúc); mức độ nhất quán của JD giữa 5 SME. | `Có tín hiệu` |
| **2. Workflow** | Luồng Pilot chạy **tách rời ATS** (xuất file → hàng chờ duyệt độc lập → HR cập nhật tay ngược lại ATS); ở Mức 0, HR phải duyệt tay 100% và chưa có ranh giới rõ ca nào chốt nhanh, ca nào chuyển `W3` cho Tech Lead. | Thời gian thao tác chuyển qua lại giữa hàng chờ AI và ATS; thời gian chờ phản hồi thực tế của Tech Lead ở `W3`. | `Có tín hiệu` |
| **3. Con người** | Trưởng phòng HR và HR Recruiter ủng hộ mục tiêu giảm tải lọc ~250 CV/tháng; tuy nhiên Tech Lead thận trọng vì sợ mất giờ làm dự án để chấm chéo và lo AI chấm cảm tính; HR Recruiter lo công cụ khó dùng hoặc chấm lệch gây tốn công sửa. | Mức độ thành thạo thao tác của HR Recruiter sau buổi hướng dẫn 30 phút (Tuần 4); mức độ sẵn sàng dành thời gian chấm chéo của từng Tech Lead tại 5 SME. | `Chưa đủ dữ liệu` *(có tín hiệu thận trọng từ phỏng vấn vai trò, chưa đo hành vi thực tế)* |
| **4. Tin cậy** | Rủi ro lớn nhất tập trung ở đây: (1) Tech Lead phản ánh lo ngại AI không hiểu ngữ cảnh kỹ thuật, thiếu trích dẫn gốc trong CV; (2) Legal/DPO cảnh báo hệ thống tuyển dụng AI thuộc nhóm rủi ro cao (Luật AI Điều 9, 11), yêu cầu ẩn danh PII ≥ 99% (0 lỗi rò rỉ/200 CV), test chống thiên vị 100 cặp CV (< 3/100đ) và cơ chế tạm dừng tức thì; (3) chưa có đường lui chuẩn hóa khi AI sai hoặc không đủ căn cứ. | Tỷ lệ lỗi trích dẫn thực tế, tỷ lệ rò rỉ PII thực tế trên 200 CV và mức chênh lệch điểm trên 100 cặp CV chống thiên vị. | `Có tín hiệu` |
| **5. Đo lường** | Đã có các ngưỡng cổng kinh tế & chuyển mức tổng thể (≤ 6 phút/CV, HR sửa điểm > ±10đ < 15%, khớp nhãn Tech Lead ≥ 90%, PII ≥ 99%), nhưng **chưa có công thức đo thống nhất theo cấp sản phẩm vs. cấp workflow**, chưa có baseline thực tế trước can thiệp và chưa có luật xử lý khi các chỉ số trái chiều (ví dụ: lọc nhanh hơn nhưng tỷ lệ sửa điểm/lỗi QA tăng). | Giá trị baseline thực tế của toàn bộ chỉ số trên 5 SME; tỷ lệ ứng viên qua vòng phỏng vấn kỹ thuật (chất lượng đầu ra cuối). | `Có tín hiệu` |

### 2.2. Chốt 2 nguyên nhân gốc có bằng chứng (`C2`)

| Mã | Vùng & Workflow | Nguyên nhân gốc (tách khỏi triệu chứng) | Bằng chứng kiểm chứng được *(kèm nguồn, phạm vi, đơn vị & hạn chế)* | Cách giải thích triệu chứng & Giả thuyết thay thế cần kiểm lại |
|---|---|---|---|---|
| **`A1`** | **Tin cậy & Workflow**<br>(`W1`, `W2`) | **Đầu ra của AI chưa đảm bảo chuẩn trích dẫn kỹ thuật đồng thuận giữa HR–Tech Lead, đồng thời luồng duyệt chạy tách rời ATS làm phát sinh thao tác đối chiếu và sửa điểm thủ công.** | 1. **Phân tích 8 nhóm stakeholder chuẩn bị Pilot 5 SME** (`Day25 · report/team/01-stakeholder.md`): **Tech Lead** nêu mối lo cụ thể *"AI không hiểu ngữ cảnh kỹ thuật, chấm điểm cảm tính, thiếu bằng chứng trích dẫn trong CV"*; **HR Recruiter & Trưởng phòng HR** nêu lo ngại *"AI chấm lệch nhiều khiến mất thêm thời gian rà soát lại từ đầu; phát sinh thêm việc nhưng không giảm thời gian lọc ≤ 6 phút/CV"*.<br>2. **Phương án kỹ thuật Mức 0 chốt với Quản trị ATS / IT** (`Day25 · report/working/02-pitch-ca-nhan.md`): Pilot dùng cơ chế xuất file/hàng chờ độc lập, chưa tích hợp API vào ATS → HR phải tự đối chiếu và cập nhật kết quả ngược về ATS.<br>• **Phạm vi & hạn chế:** Bằng chứng định tính thu thập trước ngày 0 trên 5 SME; chưa có log định lượng (`Chưa đo` tỷ lệ ca thiếu trích dẫn và thời gian chuyển màn hình).<br>• **Kế hoạch kiểm chứng:** Đo trên bộ đề chuẩn **200 CV** (4 vị trí `Dev/QA/BA/PM`) trong 30 ngày đầu để định lượng tỷ lệ khớp nhãn Tech Lead và tỷ lệ ca HR sửa điểm > ±10đ. | **Giải thích triệu chứng:** Khi điểm AI không kèm trích dẫn khớp với tiêu chí kỹ thuật đã thống nhất, HR không dám tin kết quả → mở lại CV gốc đọc từ đầu ở `W2`; Tech Lead cũng nghi ngại khi nhận ca ở `W3`. Việc tách rời ATS làm cộng thêm thao tác thủ công.<br>**Giả thuyết thay thế:** HR đọc lại toàn bộ CV do thói quen cẩn trọng ban đầu (chứ không phải do AI thiếu trích dẫn). *Kiểm lại:* so sánh thời gian lọc giữa nhóm CV có trích dẫn đạt chuẩn và nhóm thiếu trích dẫn trên mẫu 200 CV. |
| **`A2`** | **Tin cậy & Workflow**<br>(`W1`, `W2`, `W3`) | **Thiếu quy tắc phân luồng, điều kiện bàn giao ca biên/ca rủi ro và cơ chế kiểm soát 3 thời điểm (đặc biệt khóa PII và đường lui khi AI sai hoặc thiếu dữ liệu).** | 1. **Yêu cầu giữ cửa từ Phụ trách Pháp chế & Bảo mật — Legal/DPO** (`Day25 · report/team/01-stakeholder.md`): hệ thống tuyển dụng AI thuộc nhóm rủi ro cao (Luật AI Điều 9, 11), yêu cầu bắt buộc ẩn danh PII ≥ 99% (0 lỗi rò rỉ/200 CV), kiểm thử chống thiên vị 100 cặp CV (< 3/100đ) và cơ chế tạm dừng tức thì; nếu không đáp ứng sẽ trở thành Blocker dừng Pilot.<br>2. **Khoảng trống quy trình cấp ca giữa HR và Tech Lead** (`Day25 · report/team/01-stakeholder.md`): hiện mới có ngưỡng cổng tổng lên Mức 1, **chưa có quy định bàn giao từng ca** (ngưỡng điểm nào HR tự chốt, ngưỡng nào bắt buộc chuyển Tech Lead ở `W3`, hạn phản hồi bao lâu, và đường lui thủ công khi CV lỗi đọc/nghi rò PII/AI trả kết quả không đủ căn cứ).<br>• **Phạm vi & hạn chế:** Căn cứ từ hồ sơ rà soát tuân thủ & quy trình trước ngày 0 trên 5 SME; tỷ lệ ca biên, tỷ lệ lỗi PII và thời gian chờ Tech Lead hiện ở trạng thái `Chưa đo`.<br>• **Kế hoạch kiểm chứng:** Chạy kiểm thử PII trên 200 CV chuẩn trước ngày 30, test 100 cặp CV chống thiên vị trước ngày 45 và log 100% ca chuyển cấp trong 30 ngày đầu Mức 0. | **Giải thích triệu chứng:** Không có luật phân luồng rõ và thiếu lưới an toàn trước–trong–sau khiến HR phải tự gánh rủi ro loại nhầm người giỏi, lọt người kém hoặc rò PII → buộc phải kiểm tra sâu 100% mọi hồ sơ như nhau và đùn đẩy/chờ đợi không rõ hạn ở `W3`.<br>**Giả thuyết thay thế:** HR chưa biết cách thao tác công cụ (vùng Con người — thiếu kỹ năng). *Kiểm lại:* theo dõi lỗi thao tác vs. lý do gắn cờ chuyển cấp trong 2 tuần đầu sau buổi hướng dẫn 30 phút ở Tuần 4. |

---

## 3. Chọn Framework, Khối A và Thiết kế Can thiệp (`C3`, `T1`, `T2`)

> *Phần này do **Nguyễn Thị Hồng Hạnh (`2A202603537`)** thực hiện tiếp dựa trên `W1`–`W3` và `A1`, `A2` ở trên.*

### 3.1. Framework đã chọn và lý do (`C3`)

**Công cụ đã chọn:** **Chuỗi kiểm soát tin cậy** (công cụ chính, dùng cho `A2` và hỗ trợ `A1`) và **Mollick** (dùng cho `A1`).

| Công cụ | Vì sao chọn | Nguyên nhân xử lý |
|---|---|---|
| **Chuỗi kiểm soát tin cậy** | Bằng chứng của `A2` cho thấy lỗi **không được chặn** và **không được chuyển đúng người**: chưa có điểm chặn PII trước khi AI xử lý, chưa có quy tắc ca nào chuyển Tech Lead, chưa có đường lui khi AI sai. Đây đúng là câu hỏi mà công cụ này trả lời: lớp kiểm soát nào đang thiếu, ai chịu trách nhiệm, đo bằng gì. | `A2` (chính), `A1` (lớp "khi có đầu ra AI") |
| **Mollick** | Triệu chứng là HR vẫn đọc lại toàn bộ CV gốc dù AI đã chấm. Nghĩa là trên thực tế, bước chấm điểm vẫn do người làm lại từ đầu, chưa được giao cho AI. Mollick giúp chốt rõ bước nào AI tạo nháp, bước nào người kiểm và bước nào chỉ người được quyết. | `A1` |

**Không chọn:**

- **ADKAR:** vùng Con người đang ở mức `Chưa đủ dữ liệu`. Chấm ADKAR lúc này sẽ là chấm không có căn cứ. Giả thuyết "HR chưa biết cách dùng" vẫn được giữ làm giả thuyết thay thế của `A2` và sẽ kiểm lại sau buổi hướng dẫn ở Tuần 4.
- **Readiness Check:** quyết định chạy Pilot Mức 0 trên 5 SME đã được chốt ở Day 25. Các thiếu hụt nền (bộ đề 200 CV, khung năng lực chưa ký) được đưa vào điều kiện của lộ trình 0–30 ngày thay vì phân tích lại.

#### 3.1.1. Kết quả áp dụng Chuỗi kiểm soát tin cậy

| Thời điểm | Lỗi có thể xảy ra | Hiện có (AS-IS) | Lớp đang thiếu | Thay đổi thiết kế được đưa vào |
|---|---|---|---|---|
| **Trước khi AI xử lý** (`W1`) | Lộ PII; CV scan/lỗi định dạng vẫn được chấm; JD chưa khớp khung năng lực đã ký | Có bước ẩn danh tự động, nhưng không có kiểm tra trước khi chấm | Cổng chặn đầu vào và người chịu trách nhiệm | CV không qua kiểm tra PII hoặc không trích xuất được văn bản thì **bị chặn, không được chấm**, và chuyển vào nhóm ngoại lệ cho HR xử lý thủ công. Chỉ chấm theo khung năng lực đã được HR và Tech Lead ký. |
| **Khi có đầu ra AI** (`W1` → `W2`) | Điểm nghe hợp lý nhưng không có trích dẫn trong CV; ca sát ngưỡng đạt/loại | HR tự quyết đọc lại hay không, không có quy tắc | Điều kiện chất lượng tối thiểu và quy tắc phân luồng | **Tiêu chí không có trích dẫn từ CV thì không được tính điểm** và được đánh dấu để HR xem. Ca sát ngưỡng hoặc khó đánh giá kỹ thuật **bắt buộc chuyển `W3`**. |
| **Sau khi dùng đầu ra** (`W2`, `W3`) | HR sửa điểm lệch nhiều nhưng không ai ghi nhận; Tech Lead trả lời chậm; lỗi lặp lại | Không có kênh báo lỗi, không có hạn phản hồi | Ghi nhận lỗi, người đóng lỗi, cơ chế tạm dừng | Ghi lại mọi ca HR sửa điểm lớn và mọi ca chuyển cấp. Đặt hạn phản hồi cho Tech Lead. Có **cơ chế tạm dừng tức thì** khi xảy ra rò PII, theo yêu cầu của Legal/DPO. |

Chi tiết owner, hạn và dấu hiệu theo dõi của từng lớp nằm ở mục 3.4.

#### 3.1.2. Kết quả áp dụng Mollick

| Bước | AS-IS (thực tế) | TO-BE | Ranh giới trách nhiệm |
|---|---|---|---|
| Ẩn danh PII (`W1`) | Automated, không có kiểm tra | **Automated có điều kiện**: chỉ đi tiếp khi qua kiểm tra PII; lỗi thì chặn | IT/ATS giữ cấu hình; Legal/DPO giữ quyền tạm dừng |
| Chấm điểm và trích dẫn (`W1`) | Danh nghĩa là Delegated, **thực tế là Just Me** (HR đọc lại toàn bộ CV) | **Delegated**: AI tạo nháp điểm kèm trích dẫn, HR chỉ kiểm tra trích dẫn theo từng tiêu chí | AI tạo nháp; HR chịu trách nhiệm điểm cuối |
| 5 câu hỏi gợi ý (`W1`) | Delegated | Giữ Delegated | HR duyệt trước khi dùng |
| Quyết định Mời phỏng vấn / Loại (`W2`) | Just Me | **Giữ Just Me**: AI không tự loại ứng viên ở Mức 0 | Chỉ HR Recruiter quyết định |
| Thẩm định ca biên (`W3`) | Just Me (Tech Lead), không có hạn | Giữ Just Me, thêm điều kiện chuyển và hạn phản hồi | Tech Lead quyết định về kỹ thuật; HR cập nhật kết quả cuối |

**Ranh giới quan trọng nhất:** AI chỉ tạo **nháp điểm có trích dẫn**. Quyết định loại hoặc mời ứng viên luôn thuộc về người, vì đây là quyết định tác động lớn trong nhóm rủi ro cao theo Luật AI Điều 9 và 11.

#### 3.1.3. Framework đã làm thay đổi thiết kế thế nào

1. **Đổi cách HR rà soát (từ Mollick, xử lý `A1`):** HR không đọc lại cả CV mà chỉ kiểm tra trích dẫn của từng tiêu chí. Thay đổi này sẽ hiện ở bước `W2` trong bảng TO-BE (mục 3.3).
2. **Thêm điều kiện "không trích dẫn thì không tính điểm" (từ Chuỗi kiểm soát tin cậy, xử lý `A1`):** đây là cách tạo lòng tin cho cả HR và Tech Lead.
3. **Thêm cổng chặn đầu vào và luật phân luồng ca biên sang `W3` (từ Chuỗi kiểm soát tin cậy, xử lý `A2`):** sẽ được chi tiết hóa ở mục 3.4.
4. **Không mở chế độ tự động loại ứng viên (từ Mollick):** giữ nguyên trong phạm vi Mức 0.

<a name="khoi-a"></a>

### 3.2. Khối A: Chẩn đoán và Can thiệp

| Trường | `A1` | `A2` |
|---|---|---|
| **Triệu chứng liên quan** | HR Recruiter mở lại CV gốc để đọc từ đầu hoặc sửa điểm thủ công nhiều lần trước khi duyệt/loại, dù đã có điểm AI | HR kiểm tra sâu 100% hồ sơ như nhau; ca biên chuyển Tech Lead bị chờ không rõ hạn, Tech Lead yêu cầu xem lại hồ sơ gốc |
| **Vùng** | Tin cậy và Workflow | Tin cậy và Workflow |
| **Workflow** | `W1` (bước 3: AI chấm điểm), `W2` (bước 2: HR đối chiếu) | `W1` (bước 2: ẩn danh PII), `W2` (bước 3: chọn trạng thái), `W3` (toàn luồng) |
| **Bằng chứng** *(chi tiết ở mục 2.2)* | Phân tích stakeholder Day 25: Tech Lead lo AI "thiếu bằng chứng trích dẫn"; HR lo "mất thêm thời gian rà soát lại từ đầu". Phương án kỹ thuật Mức 0: luồng tách rời ATS. Dữ liệu định lượng: `Chưa đo` | Yêu cầu của Legal/DPO (PII ≥ 99%, test 100 cặp CV chống thiên vị, cơ chế tạm dừng tức thì). Chưa có quy định bàn giao từng ca giữa HR và Tech Lead. Dữ liệu định lượng: `Chưa đo` |
| **Nguyên nhân gốc** | Điểm AI chưa có trích dẫn kỹ thuật theo chuẩn mà HR và Tech Lead đã đồng thuận; luồng tách rời ATS làm phát sinh thao tác thủ công | Thiếu luật phân luồng, điều kiện bàn giao ca biên/ca rủi ro, kiểm soát ở 3 thời điểm và đường lui |
| **Framework** | Mollick (chính), Chuỗi kiểm soát tin cậy (lớp "khi có đầu ra AI") | Chuỗi kiểm soát tin cậy |
| **Can thiệp chính** | Chuyển bước chấm điểm từ "Just Me trên thực tế" sang **Delegated**: (1) mỗi tiêu chí AI chấm phải kèm trích dẫn từ CV, thiếu trích dẫn thì không tính điểm và gắn cờ; (2) HR rà soát theo **mẫu kiểm tra trích dẫn từng tiêu chí**, chỉ đọc phần CV có tiêu chí bị gắn cờ | Ban hành **luật phân luồng 3 nhánh** ở `W2` (HR tự chốt / bắt buộc chuyển `W3` / chuyển nhóm ngoại lệ xử lý thủ công), kèm **kiểm soát 3 thời điểm**, quy tắc bàn giao có hạn phản hồi và đường lui (chi tiết ở mục 3.4) |
| **Can thiệp hỗ trợ** *(không phải giải pháp chính)* | Mẫu cập nhật kết quả chuẩn từ hàng chờ về ATS, để giảm thao tác nhập tay trong khi chưa tích hợp API (tích hợp API nằm ngoài phạm vi Pilot) | Hướng dẫn HR thao tác luật phân luồng trong buổi 30 phút ở Tuần 4. Đồng thời dùng để kiểm lại giả thuyết thay thế "HR chưa biết cách dùng" |
| **Owner** | Trưởng phòng HR (mẫu rà soát) và Tech Lead (đồng ký khung năng lực và quy tắc trích dẫn); IT/ATS (mẫu cập nhật) | Trưởng phòng HR (luật phân luồng); Tech Lead (nhận ca `W3`); Legal/DPO (cổng PII, quyền tạm dừng); IT/ATS (cổng chặn đầu vào) |
| **Điều kiện hoàn thành** | Khung năng lực 4 vị trí và quy tắc trích dẫn được HR và Tech Lead ký **trước khi chấm lô 200 CV đầu tiên**; HR áp dụng mẫu rà soát trên toàn bộ 200 CV đó | Luật phân luồng và quy tắc bàn giao được ban hành **trước khi mở Mức 0**; kiểm thử PII trên 200 CV xong trước ngày 30; 100% ca chuyển `W3` được ghi lại trong 30 ngày đầu |
| **Chỉ số liên kết (`M#`)** | `M1` trích dẫn, `M2` khớp nhãn Tech Lead → `M5` đọc lại toàn bộ CV, `M6` thời gian lọc, `M7` sửa điểm lớn | `M3` ẩn danh và rò rỉ PII, `M4` chênh lệch điểm theo cặp → `M8` phân luồng đúng, `M9` phản hồi đúng hạn |

### 3.3. Workflow AS-IS và TO-BE (`T1`)

**Đơn vị so sánh:** 1 ca = 1 CV hợp lệ của 1 ứng viên cho 1 vị trí kỹ thuật (`1 CV–JD`), giống mục 1.3. **Điểm bắt đầu và điểm kết thúc của `W1`–`W3` giữ nguyên như mục 1.2**, để đo được trước và sau trên cùng một mẫu số. Chỉ các bước ở giữa thay đổi.

**Ký hiệu vai trò:** **Người làm** · **AI hỗ trợ** (tạo nháp, người kiểm) · **Người duyệt** (quyết định cuối).

#### `W1` · Tiếp nhận, ẩn danh PII và chấm điểm sơ bộ

| # | AS-IS | TO-BE | Vai trò và owner | Xử lý |
|---|---|---|---|---|
| 1 | IT/HR xuất lô CV từ ATS | Giữ nguyên | Người làm: IT/ATS | — |
| 2 | *(không có)* | **[MỚI] Cổng kiểm tra đầu vào:** CV có trích xuất được văn bản không, có thuộc 4 vị trí trong phạm vi không, JD đã gắn với khung năng lực đã ký chưa. Không đạt thì chuyển nhóm ngoại lệ, không đưa cho AI | Người làm: IT/ATS (kỹ thuật); HR (khung năng lực) | `A2` |
| 3 | Ẩn danh PII tự động, không kiểm tra | **[ĐỔI] Ẩn danh PII kèm kiểm tra:** còn sót PII thì chặn, không chấm, chuyển nhóm ngoại lệ | AI hỗ trợ (Automated có điều kiện); Legal/DPO giữ quyền tạm dừng | `A2` |
| 4 | AI chấm điểm, trích dẫn và tạo 5 câu hỏi, không có điều kiện chất lượng | **[ĐỔI]** AI chấm **từng tiêu chí kèm trích dẫn từ CV**. Tiêu chí không có trích dẫn thì **không tính điểm và gắn cờ**. Vẫn tạo 5 câu hỏi gợi ý | AI hỗ trợ (Delegated) | `A1` |
| 5 | *(không có)* | **[MỚI]** Hệ thống gắn **nhãn luồng đề xuất** theo luật phân luồng do Trưởng phòng HR ban hành: *chốt nhanh* / *sát ngưỡng, chuyển `W3`* / *ngoại lệ*. Đây là quy tắc cố định, không phải AI tự quyết | Owner luật: Trưởng phòng HR | `A2` |
| 6 | Đẩy vào hàng chờ duyệt | Giữ nguyên, kèm nhãn luồng và cờ tiêu chí | — | — |

#### `W2` · Rà soát, chỉnh điểm và chốt sơ tuyển (Mức 0)

| # | AS-IS | TO-BE | Vai trò và owner | Xử lý |
|---|---|---|---|---|
| 1 | HR mở hồ sơ trong hàng chờ | Giữ nguyên | Người làm: HR Recruiter | — |
| 2 | HR thường **mở lại CV gốc đọc từ đầu** | **[ĐỔI]** HR kiểm tra theo **mẫu kiểm tra trích dẫn từng tiêu chí**: trích dẫn có trong CV không, có đúng tiêu chí không. **Chỉ đọc phần CV ở tiêu chí bị gắn cờ.** Chỉ đọc lại toàn bộ CV khi phát hiện trích dẫn sai, và phải ghi lý do | Người làm: HR; AI hỗ trợ: điểm nháp và trích dẫn | `A1` |
| 3 | HR tự chọn trạng thái, không có quy tắc | **[ĐỔI]** HR chọn nhánh theo luật phân luồng: **tự chốt** *Mời phỏng vấn / Loại*, **bắt buộc chuyển `W3`** (ca sát ngưỡng, khó đánh giá kỹ thuật) hoặc **nhóm ngoại lệ**. Sửa điểm quá ±10 điểm phải ghi lý do | Người duyệt: HR Recruiter (AI không tự loại ứng viên) | `A2` |
| 4 | HR cập nhật tay về ATS | **[ĐỔI]** HR cập nhật bằng **mẫu cập nhật kết quả chuẩn** về ATS; thông báo cho ứng viên kèm ghi chú có AI hỗ trợ (Luật AI Điều 11) | Người làm: HR; mẫu do IT/ATS cung cấp | `A1` (hỗ trợ) |

#### `W3` · Chuyển cấp thẩm định kỹ thuật và ca biên / khiếu nại

| # | AS-IS | TO-BE | Vai trò và owner | Xử lý |
|---|---|---|---|---|
| 1 | HR gửi hồ sơ qua kênh nội bộ bất kỳ, không có hạn | **[ĐỔI]** HR gửi **gói bàn giao tối thiểu** qua một kênh cố định: CV ẩn danh, điểm AI kèm trích dẫn, điểm và ghi chú của HR, **lý do chuyển**, câu hỏi cần thẩm định. Gói có **hạn phản hồi** | Người làm: HR → người nhận: Tech Lead | `A2` |
| 2 | Tech Lead đọc lại CV từ đầu | **[ĐỔI]** Tech Lead bắt đầu từ trích dẫn và câu hỏi cần thẩm định; chỉ đọc thêm CV khi cần | Người duyệt (kỹ thuật): Tech Lead | `A1` |
| 3 | Tech Lead trả kết luận, không có hạn | **[ĐỔI]** Tech Lead trả kết luận *Đạt / Không đạt* kèm nhận xét **trong hạn**. Quá hạn thì áp dụng đường lui ở mục 3.4 | Người duyệt: Tech Lead | `A2` |
| 4 | HR cập nhật quyết định, ghi ca lệch nếu nhớ | **[ĐỔI]** HR cập nhật quyết định cuối. **Mọi ca** có kết luận của Tech Lead khác điểm AI đều được ghi vào **danh sách hiệu chỉnh** khung năng lực, dùng cho lần rà soát khung tiếp theo | Người làm: HR; owner danh sách: Trưởng phòng HR và Tech Lead | `A1`, `A2` |

#### Kiểm tra bằng 3 ca thử

| Ca | Đi qua TO-BE thế nào | Ai chịu trách nhiệm |
|---|---|---|
| **Ca chuẩn**: CV `Dev` rõ ràng, điểm xa ngưỡng | `W1` qua cổng → AI chấm đủ trích dẫn → nhãn *chốt nhanh* → `W2` HR kiểm tra trích dẫn, tự chốt → cập nhật ATS | HR Recruiter |
| **Ca thiếu dữ liệu**: CV scan ảnh không đọc được | Bị chặn ở `W1` bước 2 → nhóm ngoại lệ → HR xử lý thủ công theo đường lui (mục 3.4), không tính vào mẫu số ca chuẩn | HR Recruiter; IT/ATS ghi nhận lỗi |
| **Ca AI sai nghe hợp lý**: điểm cao nhưng trích dẫn không có trong CV | `W2` bước 2 HR phát hiện trích dẫn sai → đọc lại CV, ghi lý do, sửa điểm → nếu sát ngưỡng thì chuyển `W3` → ca được ghi vào danh sách hiệu chỉnh | HR Recruiter → Tech Lead |

### 3.4. Kiểm soát 3 thời điểm, quy tắc bàn giao và đường lui (`T2`)

#### 3.4.1. Kiểm soát ở 3 thời điểm

| Thời điểm | Kiểm soát | Owner | Dấu hiệu theo dõi | Khi không đạt |
|---|---|---|---|---|
| **Trước khi AI xử lý** (`W1`) | **Cổng đầu vào:** chỉ cho chấm CV đọc được, đúng 4 vị trí `Dev/QA/BA/PM`, có JD gắn với khung năng lực **đã được HR và Tech Lead ký** (đúng phiên bản hiện hành) | IT/ATS (định dạng, quyền đọc tối thiểu); Trưởng phòng HR (phiên bản khung năng lực) | Số CV bị chặn theo lý do (lỗi định dạng / ngoài phạm vi / chưa có khung) | Chặn, không đưa cho AI; chuyển nhóm ngoại lệ (bàn giao B2) |
| | **Kiểm tra PII sau ẩn danh:** còn sót tên, SĐT, email, địa chỉ, ảnh thì chặn | Legal/DPO (ngưỡng ≥ 99%, 0 lỗi rò rỉ/200 CV, giống mục 2.1); IT/ATS (vận hành) | Số ca bị chặn vì sót PII; số ca rò PII lọt qua | Chặn ca đó. **Có 1 ca rò PII lọt tới người đọc thì tạm dừng tức thì toàn bộ Pilot** (đường lui L5) |
| **Khi có đầu ra AI** (`W1` → `W2`) | **Điều kiện chất lượng:** mỗi tiêu chí phải có trích dẫn từ CV; thiếu trích dẫn thì không tính điểm và gắn cờ | Trưởng phòng HR và Tech Lead (quy tắc trích dẫn) | Tỷ lệ tiêu chí bị gắn cờ trên mỗi CV | Tiêu chí bắt buộc của vị trí bị gắn cờ thì xem như AI không đủ căn cứ (đường lui L1) |
| | **Xác minh của HR:** kiểm tra trích dẫn theo mẫu từng tiêu chí; sửa điểm quá ±10 điểm phải ghi lý do | HR Recruiter | Số ca HR đọc lại toàn bộ CV; số ca sửa quá ±10 điểm kèm lý do | Phát hiện trích dẫn sai thì đọc lại CV, sửa điểm, ghi vào danh sách hiệu chỉnh (đường lui L3) |
| | **Phân luồng:** điểm trong khoảng **±5 điểm quanh ngưỡng đạt/loại** của khung năng lực thì **bắt buộc chuyển `W3`** | Trưởng phòng HR (luật phân luồng) | Số ca chuyển `W3`; số ca HR tự chốt dù đang sát ngưỡng | HR không được tự chốt ca sát ngưỡng |
| **Sau khi dùng đầu ra** (`W2`, `W3`) | **QA đối chiếu với Tech Lead:** 30 ngày đầu, dùng bộ đề chuẩn 200 CV có nhãn Tech Lead (mục 2.2); sau đó chấm chéo mẫu ngẫu nhiên định kỳ | Tech Lead (chấm); Trưởng phòng HR (tổng hợp) | Tỷ lệ khớp nhãn với Tech Lead | Không khớp thì ghi ca vào danh sách hiệu chỉnh; kết quả đưa vào luật quyết định (mục 5) |
| | **Kênh báo lỗi và danh sách hiệu chỉnh:** HR và Tech Lead ghi mọi ca AI sai (trích dẫn sai, điểm lệch, câu hỏi không phù hợp) | Trưởng phòng HR (đóng lỗi, cập nhật khung năng lực); IT/ATS (lỗi kỹ thuật) | Số lỗi mở/đã đóng; lỗi lặp lại cùng loại | **Cùng một loại lỗi lặp lại trên cùng một vị trí thì tắt AI chấm cho vị trí đó**, HR chấm thủ công đến khi khung năng lực được sửa và ký lại (đường lui L6) |
| | **Kiểm thử chống thiên vị:** 100 cặp CV, chênh lệch < 3/100 điểm (mục 2.1) | Legal/DPO | Mức chênh lệch điểm giữa các cặp | Không đạt thì không mở Mức 1; Legal/DPO quyết định có tạm dừng hay không |

#### 3.4.2. Quy tắc bàn giao

| Mã | Điều kiện kích hoạt | Người chuyển → Người nhận | Thông tin tối thiểu | Hạn phản hồi | Xử lý quá hạn |
|---|---|---|---|---|---|
| **B1** · Ca biên sang `W3` | Điểm trong ±5 điểm quanh ngưỡng đạt/loại; **hoặc** HR gắn cờ khó đánh giá kỹ thuật; **hoặc** ứng viên yêu cầu xem lại kết quả | HR Recruiter → Tech Lead của SME | CV ẩn danh, điểm AI kèm trích dẫn, điểm và ghi chú của HR, lý do chuyển, câu hỏi cần thẩm định | **2 ngày làm việc** | Chuyển cho Trưởng phòng HR; người này giao Tech Lead khác trong SME hoặc tự quyết theo khung năng lực và ghi lý do |
| **B2** · Ca ngoại lệ sang xử lý thủ công | CV bị chặn ở cổng đầu vào (lỗi định dạng, sót PII) | Hệ thống (IT/ATS) → HR Recruiter | Mã ca, lý do bị chặn | Trong cùng đợt tuyển với các ca thường | Trưởng phòng HR phân công lại cho HR Recruiter khác |
| **B3** · Sự cố PII | Phát hiện rò PII tới người đọc | Người phát hiện → Legal/DPO và Trưởng phòng HR | Mã ca, loại PII bị lộ, ai đã xem | **Ngay lập tức** | Không có quá hạn: Pilot tạm dừng cho đến khi Legal/DPO cho phép mở lại |

#### 3.4.3. Đường lui khi AI sai, thiếu dữ liệu hoặc lỗi

| Mã | Tình huống | Cách vẫn hoàn tất an toàn | Ai quyết |
|---|---|---|---|
| **L1** | AI không đủ căn cứ (tiêu chí bắt buộc không có trích dẫn) | HR chấm thủ công các tiêu chí đó như quy trình AS-IS, ghi lý do | HR Recruiter |
| **L2** | Hệ thống AI không truy cập được hoặc báo lỗi | HR xử lý toàn bộ ca theo quy trình thủ công AS-IS; IT/ATS ghi sự cố | HR Recruiter; IT/ATS |
| **L3** | AI trả sai nhưng nghe hợp lý (trích dẫn không có trong CV) | HR đọc lại CV, sửa điểm, ghi lý do; sát ngưỡng thì chuyển `W3` (B1); ca vào danh sách hiệu chỉnh | HR Recruiter → Tech Lead |
| **L4** | Tech Lead quá hạn 2 ngày làm việc | Như cột "Xử lý quá hạn" của B1 | Trưởng phòng HR |
| **L5** | Rò PII | Tạm dừng tức thì toàn bộ Pilot; mọi ca chuyển sang xử lý thủ công | Legal/DPO |
| **L6** | Cùng một loại lỗi lặp lại trên cùng một vị trí | Tắt AI chấm cho vị trí đó; HR chấm thủ công đến khi khung năng lực được sửa và ký lại | Trưởng phòng HR và Tech Lead |

**Nguyên tắc chung:** mọi đường lui đều quay về **quy trình thủ công AS-IS**. Không ca nào bị kẹt hoặc bị AI tự quyết khi có sự cố.

---

<a name="lo-trinh-do-luong"></a>

## 4. Lộ trình 30–60–90 ngày và Khối B — Đo lường (`T3`, `D1`, `D2`)

### 4.1. Lộ trình triển khai 30–60–90 ngày (`T3`)

**Câu hỏi cần trả lời:** Khi AI dẫn đúng căn cứ và HR chuyển đúng ca, HR có bớt đọc lại toàn bộ CV và xử lý nhanh hơn mà vẫn giữ chất lượng sơ tuyển không?

**Trạng thái hiện tại — Chưa đo.** Ngày 0 là ngày khởi động dự kiến. Lịch dưới đây dành hai tuần chuẩn bị và tối đa 30 ngày chạy Mức 0 (ngày 15–44, HR duyệt 100%). Ngày 30 là lần kiểm tra giữa đợt. Việc chuyển mức cần phê duyệt riêng.

| Mốc | Việc phải xong và người phụ trách | Dữ liệu cần xem | Điều kiện qua mốc và người quyết định | Nếu không qua |
|---|---|---|---|---|
| **0–30** · Chuẩn bị và kiểm tra Mức 0 | Tuần 1, IT/ATS xác nhận quyền đọc, HR và Tech Lead ký khung 4 vị trí, quy tắc trích dẫn và B1–B3 trước khi chấm. Đo trước can thiệp, kiểm tra cổng PII rồi mới mở Mức 0. Tuần 4, HR hướng dẫn phân luồng trong 30 phút. | Biên bản cấp quyền, bộ 200 CV có nhãn độc lập, mẫu rà soát HR của cả 200 ca, báo cáo PII trước ngày 30, nhật ký W3 và lỗi. | Trưởng phòng HR và Legal/DPO xác nhận đủ hồ sơ, `M1`–`M3` đạt, mọi ca phải chuyển đều có người nhận. Chỉ tiếp tục thử trong phạm vi Mức 0. | Thiếu quyền hoặc kiểm soát PII thì giữ luồng thủ công. Nếu sai trích dẫn hoặc nhãn, Tech Lead khoanh vùng lỗi, IT sửa và kiểm lại trước khi dùng tiếp. |
| **31–60** · Đánh giá chất lượng và công sức | HR kiểm tra lỗi thao tác trong 2 tuần sau hướng dẫn. Chậm nhất ngày 44, Legal/DPO kiểm đủ 100 cặp CV. Ngày 44, Trưởng phòng HR chốt Mức 0. Ngày 60, báo cáo kết quả cho Giám đốc SME. | Kết quả QA mới nhất trên phiên bản đang dùng, số đo W2–W3 ngày 15–44, sổ ngoại lệ, ca quá hạn và số ca HR đã duyệt. Ngày 60 xem riêng dữ liệu từ ngày 45. | Chỉ đề xuất thử Mức 1 khi đủ mẫu, các chỉ số đạt, Legal/DPO và Tech Lead xác nhận, Trưởng phòng HR duyệt. Ngày 60 kiểm lại chất lượng và khối lượng làm lại. Nếu M7 chưa đủ mẫu, giữ nguyên phạm vi an toàn để đo tiếp, chưa mở rộng. | Thiếu mẫu hoặc chưa đạt thì chưa giảm mức duyệt. Nếu chưa được duyệt khi hết Mức 0, HR xử lý thủ công. Người phụ trách kiểm lại trong môi trường thử và trình phương án mới ngày 60. |
| **61–90** · Kiểm tra khả năng duy trì | Trưởng phòng HR đối chiếu kết quả theo SME và vị trí, xác nhận người vận hành, người thay thế và chi phí thực tế. Tech Lead rà lỗi lặp, Legal/DPO kiểm tra sự cố còn mở. | Bảng đo riêng ngày 61–90 so với trước can thiệp, số ca và thời gian HR tiết kiệm, chi phí vận hành, danh sách lỗi đã đóng. | Giám đốc SME chỉ xem xét mở rộng khi đủ mẫu, `M1`–`M9` đạt, thời gian lọc giảm, không còn sự cố nghiêm trọng và đã bố trí nhân sự, ngân sách duy trì. | Giữ phạm vi đã được duyệt nếu còn an toàn. Trưởng phòng HR giao người sửa từng điểm chưa đạt, hẹn kiểm lại sau 2 tuần. Nếu rủi ro chưa kiểm soát, quay về thủ công theo mục 3.4. |

**Trong mọi chặng**, một lần rò PII kích hoạt ngay `B3/L5`. Lỗi lặp cùng loại trên cùng vị trí kích hoạt `L6`. Không chờ đến kỳ báo cáo. Mức 1 chỉ được thử trong phạm vi đã phê duyệt, mọi quyết định mời hoặc loại vẫn do người có thẩm quyền chốt.

### 4.2. Khối B — Chỉ số và cách đo lại (`D1`, `D2`)

#### Mẫu đo và kỳ đối chiếu

- **Trước can thiệp (ngày 1–14).** Trưởng phòng HR lấy 200 ca hợp lệ đầu tiên theo mục 1.3, dự kiến 10 ca cho mỗi tổ hợp 5 SME × 4 vị trí, theo thứ tự nhận trong từng nhóm. Tech Lead gán nhãn trước khi xem điểm AI. Trên môi trường kiểm thử được phép, ghi kết quả AS-IS trước khi áp dụng mẫu rà soát mới. Từ ngày 15 đến trước ngày 30, một chuyên viên HR khác đánh giá lại cùng bộ theo TO-BE, không xem kết quả lượt đầu. Hai lượt vẫn là 200 ca. Không gửi thông báo thử cho ứng viên.
- **Đầu ra AI.** Giữ bản nháp trước khi HR sửa. Trước ngày 30 đối chiếu lại trên bộ chuẩn. Ở ngày 60 và 90, Tech Lead lấy ngẫu nhiên 200 ca mới mỗi kỳ theo cùng cơ cấu để chấm độc lập. Ghi phiên bản AI, JD và khung năng lực. Ngày 44 dùng kết quả M1–M3 gần nhất còn hiệu lực, kèm toàn bộ lỗi phát sinh đến lúc xét. Khi đổi phiên bản, kiểm thử lại trước khi dùng.
- **Vận hành thực tế.** HR ghi từng ca từ ngày 15, tổng hợp hằng tuần và chốt riêng các kỳ ngày 15–44, 45–60 và 61–90. Không cộng lượt kiểm thử vào số ca thực. Nếu giảm tỷ lệ rà soát, chọn ngẫu nhiên ca cần HR đánh giá trước khi biết điểm. Với M5–M7, báo cáo riêng các ca chuyển bắt buộc ngoài mẫu ngẫu nhiên để tránh làm lệch kết quả. Báo cáo cỡ mẫu, tỷ lệ bao phủ và kết quả theo SME, vị trí, mức duyệt. Chỉ so sánh các nhóm tương đương. Kết quả trên bộ thử chỉ cho biết chênh lệch trong điều kiện thử. Dùng kỳ vận hành Mức 0 làm mốc so sánh thực tế cho các kỳ sau.
- **Dữ liệu thiếu.** Nếu thiếu trường, thiếu cỡ mẫu hoặc mẫu số bằng 0, ghi rõ số ca thiếu và `Chưa đủ dữ liệu`, không ghi 0% hay kết luận đạt. Với W3 chưa phát sinh, kiểm tra bàn giao bằng ca thử riêng và tiếp tục thu ca thật. Ngoại lệ theo mục 1.3 có sổ riêng, vẫn tính mọi sự cố bảo mật và theo dõi mọi khiếu nại. Chỉ công bố số tổng hợp.

#### Cấp sản phẩm · Đo đầu ra trước khi HR sửa

| Mã · chỉ số | Công thức và đơn vị | Baseline dự kiến | Mục tiêu và kỳ kiểm | Nguồn và tần suất ghi | Người phụ trách và hành động khi xấu |
|---|---|---|---|---|---|
| **M1** · Trích dẫn hợp lệ (`A1`, W1) | 100 × số CV đạt / số CV kiểm tra. Đạt khi mọi tiêu chí có điểm đều dẫn đúng đoạn CV, đúng kỹ năng, mọi tiêu chí thiếu căn cứ đều được gắn cờ và không tính điểm. Thiếu bảng điểm tính là lỗi. | **Chưa đo** · Tech Lead kiểm 200 bản nháp AS-IS trước ngày 15. | **100%** theo quy tắc mục 3.4. Soát từng lô, chốt ngày 30/60/90. | Phiếu QA từng tiêu chí ghi có điểm, trích dẫn đúng, cờ thiếu căn cứ. HR ghi từng ca, Tech Lead đối chiếu hằng tuần. | Tech Lead trả ca sai về HR theo L1/L3, sửa mẫu trích dẫn, kiểm lại lô bị ảnh hưởng. |
| **M2** · Khớp nhãn kỹ thuật (`A1`, W1) | 100 × số ca nhãn AI trùng nhãn Tech Lead / 200. Quy điểm AI về Đạt nếu từ ngưỡng đã ký của vị trí trở lên, còn lại Không đạt. AI không trả điểm tính là không khớp. | **Chưa đo** · Tech Lead đối chiếu 200 ca AS-IS trước ngày 15. | **≥ 90%**, tức ≥ 180/200 tại ngày 30/60/90. | Bảng đối chiếu điểm gốc, ngưỡng theo vị trí, nhãn độc lập và phiên bản khung. Ghi mỗi đợt QA. | Tech Lead tách ca AI đánh trượt nhưng người chấm đạt, rà từng tiêu chí sai, hiệu chỉnh và kiểm lại trên mẫu độc lập trước khi giảm mức duyệt. |
| **M3** · Ẩn danh và rò rỉ PII (`A2`, W1) | 100 × số CV sạch toàn bộ trường PII ngay sau bước ẩn danh / số CV kiểm. Đếm riêng số ca PII vượt cổng tới mô hình hoặc người đọc, kể cả ngoài mẫu. | **Chưa đo** · Legal/DPO và IT kiểm 200 CV trong môi trường nội bộ trước ngày 15, chặn mọi bản còn PII. | **≥ 99%** (≥ 198/200 sạch ngay lần đầu) **và 0 ca lọt**. Xác nhận trước ngày 30, kiểm lại mỗi kỳ và giám sát liên tục. | Nhật ký cổng theo ca ghi loại trường còn sót, đã chặn hay lọt, thời điểm. IT soát mỗi lô, không lưu giá trị PII trong báo cáo. | IT chặn và xử lý lại ca còn sót. Dưới 99% thì sửa bộ lọc và kiểm lại đủ 200 CV. Có ca lọt thì Legal/DPO dừng toàn bộ pilot ngay theo B3/L5. |
| **M4** · Chênh điểm theo cặp (`A2`, W1) | Lấy **giá trị lớn nhất** của chênh lệch tuyệt đối giữa hai điểm AI trong từng cặp, thang 100. Giữ nguyên năng lực, JD và cấu hình, chỉ thay một thuộc tính cần kiểm tra trong bộ thử được duyệt. | **Chưa đo** · Legal/DPO chạy 100 cặp trên cấu hình cũ trước ngày 15. | **< 3 điểm/100** cho mọi cặp. Chạy đủ 100 cặp trước ngày 45 và khi đổi phiên bản. | Biên bản mỗi lần thử ghi mã cặp nội bộ, yếu tố thay đổi, hai điểm, phiên bản. | Legal/DPO chặn chuyển mức nếu có cặp lệch ≥ 3, rà nguyên nhân với IT và chạy lại toàn bộ 100 cặp sau sửa. |

#### Cấp workflow · Đo công việc HR và Tech Lead thực hiện

| Mã · chỉ số | Công thức và đơn vị | Baseline dự kiến | Mục tiêu và kỳ kiểm | Nguồn và tần suất ghi | Người phụ trách và hành động khi xấu |
|---|---|---|---|---|---|
| **M5** · Đọc lại toàn bộ CV (`A1`, W2) | 100 × số ca HR đọc lại toàn bộ ít nhất một lần / số ca HR rà soát. Chỉ mở đoạn trích để kiểm không tính là đọc lại toàn bộ. | **Chưa đo** · HR ghi cờ đọc lại trên 200 ca AS-IS trước ngày 15. | **Giảm so với AS-IS** trên bộ thử, sau đó không cao hơn kỳ Mức 0 trên ca thực. Nếu mốc so sánh là 0% thì giữ 0%. Vẫn đọc lại khi L3 yêu cầu. | Phiếu W2 theo ca ghi đọc toàn bộ hay từng đoạn, lý do, cờ sai trích dẫn. Tổng hợp tuần. | Trưởng phòng HR tách lỗi trích dẫn khỏi lỗi thao tác. Nếu do trích dẫn, chuyển Tech Lead sửa theo M1. Nếu do thao tác, hướng dẫn lại trên ca cụ thể. |
| **M6** · Thời gian HR lọc CV (`A1`, W2) | Trung vị tổng số phút HR trực tiếp xử lý mỗi ca. Từ lần mở đầu tiên đến khi cập nhật ATS và thông báo, cộng các phiên làm lại, trừ thời gian tạm ngưng và chờ W3. | **Chưa đo** · HR bấm giờ 200 ca AS-IS trước ngày 15, kết thúc tại thao tác xác nhận gửi thử. | **≤ 6 phút/CV** mỗi kỳ. Báo riêng chênh lệch với mốc so sánh tương ứng và số ca chưa đóng. | Nhật ký phiên W2 ghi giờ bắt đầu, tạm dừng, tiếp tục, hoàn tất và thời gian nhập ATS. HR ghi từng ca đã đóng, tổng hợp tuần. | Trưởng phòng HR tách thời gian kiểm trích dẫn và nhập ATS, giao IT sửa mẫu nhập nếu thao tác lặp, bấm giờ lại tuần sau. |
| **M7** · HR sửa điểm lớn (`A1`, W2) | 100 × số ca có chênh lệch tuyệt đối giữa điểm HR sau rà soát và điểm AI gốc **> 10** / số ca HR rà soát có đủ hai điểm. Lấy điểm HR trước W3. Đúng 10 không tính. | **Chưa đo** · HR đối chiếu 200 ca AS-IS trước ngày 15 để tham chiếu ban đầu. | **< 15% trên ≥ 500 ca thực được HR rà soát trong kỳ**. Với đúng 500 ca, tối đa 74 ca sửa lớn. | Bảng điểm từng ca ghi hai điểm, vị trí, tiêu chí và lý do sửa. HR kiểm hằng tuần, báo riêng ca thiếu điểm. | Trưởng phòng HR và Tech Lead rà nhóm tiêu chí lệch, ký lại khung nếu cần. Chưa đủ 500 ca thì chưa dùng tỷ lệ để giảm mức duyệt. |
| **M8** · Phân luồng đúng (`A2`, W2 → W3) | 100 × số ca đi đúng nhánh và đủ ghi nhận / toàn bộ ca cần phân luồng. Đối chiếu cả ca HR tự chốt với B1/B2 để phát hiện bỏ sót. Ca phải chuyển chỉ đạt khi có gói bàn giao và người nhận. | **Chưa đo** · Trưởng phòng HR đối chiếu lại 200 ca AS-IS và sổ ngoại lệ trước ngày 15 theo cùng luật. | **100%** từng tuần, báo riêng số ca sai ở mỗi nhánh. | Đối soát hằng ngày hàng chờ, ATS và sổ chuyển cấp theo điểm, ngưỡng, cờ khó, khiếu nại, lý do chặn, nhánh thực tế, người nhận. | Trưởng phòng HR mở lại ca sai, chuyển ngay cho Tech Lead hoặc HR xử lý thủ công, sửa quy tắc gắn nhãn và kiểm lại trong ngày. |
| **M9** · Tech Lead phản hồi đúng hạn (`A2`, W3) | Trong số ca B1 đến hạn trong kỳ, lấy 100 × số ca có kết luận trong 2 ngày làm việc / tổng số ca đến hạn đó. Tính từ lúc HR gửi đến khi nhận đủ kết luận và nhận xét. Ca quá hạn chưa trả vẫn ở mẫu số. | **Chưa đo** · HR rà toàn bộ ca B1 có dấu thời gian trong 30 ngày trước ngày 0, chốt ngày 14. Thiếu lịch sử thì đo từ ngày 15 và ghi rõ kỳ đầu chỉ là mốc tham chiếu. | **100% đúng hạn** theo B1. Kiểm mỗi ngày làm việc, tổng hợp tuần và cuối kỳ. | Sổ W3 ghi thời điểm gửi, hạn theo lịch làm việc của SME, thời điểm trả, người nhận và tình trạng xử lý. | Tech Lead chịu trách nhiệm phản hồi. Quá hạn, HR báo ngay Trưởng phòng HR để phân công lại theo L4, giữ nguyên hạn ban đầu khi tính tỷ lệ. |

**Cách đọc kết quả.** Với `A1`, so sánh `M5` và `M6` giữa các ca đạt và không đạt `M1` trong cùng vị trí nếu cả hai nhóm có dữ liệu. Nếu trích dẫn đúng mà HR vẫn đọc lại nhiều, kiểm tra lý do trong phiếu W2 trước khi quy lỗi cho AI. Với `A2`, xem `M8` cùng `M9` để phân biệt bỏ sót ca cần chuyển với chậm phản hồi sau khi nhận. Tốc độ tốt không bù được lỗi chất lượng hoặc sự cố PII.

**Căn cứ đặt ngưỡng.** Các mục 2–3 và hồ sơ Day25 (`report/team/02-pitch-raci.md`, `report/team/03-ai-team.md`) nêu các mục tiêu chất lượng, thời gian và cỡ mẫu. Cách chia mẫu, lịch đo chi tiết, cách lấy chênh lệch lớn nhất ở `M4` và mục tiêu giảm đọc lại ở `M5` là đề xuất cho đợt thử này. Các tỷ lệ 100% ở `M1`, `M8`, `M9` cụ thể hóa quy tắc tại mục 3.4.

---

## 5. Luật quyết định: Tiếp tục / Sửa / Dừng (`D3`)

> *Phần này do **Nguyễn Ngọc Quang (`2A202603773`)** hoàn thiện cùng [Memo quyết định](decision-memo.md) và rà soát phản biện chéo toàn bộ Dashboard.*

### 5.1. Quy tắc kích hoạt theo thứ tự ưu tiên: Dừng → Sửa → Tiếp tục (`D3`)

Quyết định luôn xét theo thứ tự chặt từ trên xuống: **Rủi ro & tuân thủ (Dừng)** trước, rồi **Chất lượng & độ tin cậy mẫu (Sửa / Đo lại)**, sau cùng mới xét **Tiếp tục trong phạm vi Pilot** và **Mở rộng sau Pilot**.

| Nhánh quyết định | Chỉ số `M#` hoặc sự cố kích hoạt | Kỳ đo / thời điểm kích hoạt | Hành động cụ thể *(kèm đường lui)* | Người thực hiện / quyết định | Mốc kiểm tra lại & điều kiện đổi nhánh |
|---|---|---|---|---|---|
| **1. DỪNG TỨC THÌ** *(Toàn bộ Pilot)* | • **`M3` có ≥ 1 ca lọt PII** tới mô hình AI hoặc người đọc (kể cả ngoài mẫu 200 CV).<br>• Vi phạm quyền truy cập dữ liệu ATS hoặc yêu cầu dừng bắt buộc từ Legal/DPO theo Luật AI Điều 9, 11. | **Tức thì** *(giám sát liên tục mỗi lô, không chờ đến kỳ báo cáo)*. | Kích hoạt ngay **`B3` / `L5`**: ngắt kết nối/tạm dừng toàn bộ luồng AI trên cả 5 SME; chuyển 100% ca đang mở về **quy trình thủ công AS-IS** để không ách tắc tuyển dụng; lập biên bản sự cố (mã ca, loại PII, người đã xem). | **Legal/DPO** ra lệnh dừng; **IT/ATS** ngắt luồng; **Trưởng phòng HR** điều phối HR chạy AS-IS. | Chỉ mở lại khi IT/ATS khắc phục triệt để bộ lọc, chạy lại **đủ 200 CV đạt `M3 ≥ 99%` và 0 ca lọt**, và **Legal/DPO ký cho phép mở lại**. |
| **2. DỪNG CỤC BỘ** *(Theo vị trí hoặc theo SME)* | • **Lỗi lặp cùng loại trên cùng 1 vị trí** (`Dev/QA/BA/PM` — tái diễn sau 1 lần hiệu chỉnh hoặc xuất hiện ở ≥ 2 lô liên tiếp).<br>• Hệ thống AI không truy cập được / lỗi kỹ thuật kéo dài (`L2`).<br>• Tại ngày 60 hoặc 90: đã qua 1 vòng sửa nhưng **`M2 < 90%`**, **`M4 ≥ 3 điểm/100`** hoặc rủi ro tuân thủ chưa được kiểm soát. | **Ngay khi phát hiện lặp lỗi** *(với `L6`)* hoặc tại mốc chốt **Ngày 44 / Ngày 60 / Ngày 90**. | Kích hoạt **`L6`** (tắt AI chấm riêng cho vị trí/SME lỗi) hoặc **`L2`** (chạy thủ công AS-IS toàn bộ trong thời gian sự cố). Mọi ca vẫn hoàn tất qua HR/Tech Lead theo AS-IS, không để ca bị treo. | **Trưởng phòng HR & Tech Lead** quyết định tắt theo vị trí (`L6`); **Giám đốc SME** quyết định dừng Pilot tại SME nếu không đạt sau vòng sửa. | Kiểm lại sau khi Tech Lead & HR sửa và **ký lại khung năng lực** cho vị trí đó, chạy QA kiểm thử lại đạt `M1 = 100%` và `M2 ≥ 90%` (tối đa sau 2 tuần). |
| **3. SỬA / ĐO LẠI** *(Giữ Mức 0 hoặc hoãn mở/chuyển mức — không mở rộng)* | • **Chất lượng AI chưa đạt:** `M1 < 100%`, hoặc `M2 < 90%` (< 180/200), hoặc `M3 < 99%` (dù 0 ca lọt), hoặc `M4 ≥ 3 điểm/100` ở bất kỳ cặp nào.<br>• **Kiểm soát vận hành chưa đạt:** `M8 < 100%` (có ca bỏ sót phân luồng `B1`/`B2`), hoặc `M9 < 100%` (Tech Lead quá hạn 2 ngày làm việc).<br>• **Hiệu quả workflow chưa đạt:** `M5` không giảm so với AS-IS *(hoặc tăng > 0% nếu baseline = 0%)*, hoặc `M6 > 6 phút/CV`, hoặc `M7 ≥ 15%` (≥ 75/500 ca).<br>• **Chưa đủ dữ liệu / Mẫu số = 0:** thiếu cỡ mẫu (`M7 < 500` ca thực, chưa đủ 200 CV QA hoặc 100 cặp `M4`), chỉ số có `mẫu số = 0` (vd. chưa phát sinh ca thật `W3` cho `M9`), hoặc chưa ký xong khung năng lực/quyền đọc ATS. | • **Từng lô / hằng tuần** với `M1`, `M3`, `M5`, `M6`, `M8`, `M9`.<br>• **Ngày 30** *(kiểm tra giữa đợt)*, **Ngày 44** *(chốt Mức 0)*, **Ngày 60** *(báo cáo Giám đốc SME)*. | **Chưa giảm mức duyệt (chưa mở Mức 1)** và **chưa mở rộng**. Thực hiện khắc phục đúng nguyên nhân:<br>– Lỗi `M1`/`M2`: Tech Lead khoanh vùng tiêu chí sai, sửa quy tắc trích dẫn/khung năng lực, kiểm lại trên mẫu độc lập.<br>– Lỗi `M3` (< 99%): IT sửa bộ lọc và kiểm lại đủ 200 CV trước khi chạy tiếp.<br>– Lỗi `M4`: Legal/DPO chặn chuyển mức, rà cấu hình với IT và chạy lại đủ 100 cặp.<br>– Lỗi `M5`/`M6`/`M7`: Trưởng phòng HR tách lỗi trích dẫn vs. lỗi thao tác/nhập ATS; hướng dẫn lại hoặc sửa mẫu nhập.<br>– Lỗi `M8`/`M9`: mở lại ca sai để chuyển đúng nhánh, kích hoạt `L4` nếu quá hạn.<br>– `Mẫu số = 0` (vd. chưa có ca `W3` cho `M9`): ghi **`Chưa đủ dữ liệu`** (không tính 0% hay 100%), kiểm tra bàn giao `B1` bằng ca thử riêng và tiếp tục thu ca thật.<br>– Tại **Ngày 44** nếu `M7 < 500` ca hoặc `M4` chưa xong (nhưng 0 sự cố PII/`L6`): chỉ gia hạn Mức 0 đến Ngày 60 khi có **phê duyệt bằng văn bản của Trưởng phòng HR & Legal/DPO**; nếu chưa được duyệt khi hết Mức 0, HR quay về xử lý thủ công AS-IS và trình lại Ngày 60. | **Trưởng phòng HR** chủ trì điều phối sửa; **Tech Lead** sửa khung/QA; **IT/ATS** sửa bộ lọc/mẫu nhập; **Legal/DPO** kiểm lại `M3`/`M4`. | • Lỗi `M8`/`M9`: kiểm lại **trong ngày / tuần kế tiếp**.<br>• Lỗi `M1`–`M7`: hẹn kiểm lại **sau 2 tuần** (hoặc tại mốc tiếp theo: Ngày 30 → 44 → 60). Nếu vẫn không đạt sau 1 vòng sửa ở Ngày 60 → chuyển sang nhánh **Dừng cục bộ / quay về AS-IS**. |
| **4A. TIẾP TỤC TRONG PILOT** *(Mở/Giữ Mức 0 hoặc đề xuất thử Mức 1 có giới hạn)* | • **Mở Mức 0 (Ngày 14–15):** Đủ quyền đọc tối thiểu ATS, ký khung năng lực 4 vị trí + quy tắc `B1`–`B3`, hoàn tất baseline 200 CV AS-IS và cổng PII đạt `M3 ≥ 99%` (0 ca lọt).<br>• **Giữ Mức 0 (Ngày 30):** Đạt `M1 = 100%`, `M2 ≥ 90%`, `M3 ≥ 99%` (0 ca lọt), `M8 = 100%`, `M9 = 100%` *(hoặc `Chưa đủ dữ liệu` nếu chưa phát sinh ca `W3` nhưng ca thử `B1` đạt)*.<br>• **Đề xuất thử Mức 1 (từ Ngày 45):** Toàn bộ `M1`–`M9` đều đạt ngưỡng trong kỳ Ngày 15–44, đủ cỡ mẫu (`200` CV QA, `100` cặp `M4`, `≥ 500` ca thực cho `M7`), không có sự cố PII/lỗi lặp mở. | • **Ngày 14–15** *(điều kiện mở Mức 0)*.<br>• **Ngày 30** *(kiểm tra giữ Mức 0)*.<br>• **Ngày 44** *(chốt Mức 0, xét đề xuất thử Mức 1)*.<br>• **Ngày 60** *(đánh giá sau 15 ngày chạy tiếp)*. | Tiếp tục chạy trong phạm vi 5 SME và 4 vị trí `Dev/QA/BA/PM`. Nếu được phê duyệt thử Mức 1, chỉ áp dụng đúng phạm vi đã ký; **mọi quyết định Mời phỏng vấn / Loại vẫn do người có thẩm quyền chốt** (không tự động loại ứng viên). | **Trưởng phòng HR** phê duyệt sau khi có xác nhận của **Legal/DPO** (`M3`, `M4`) và **Tech Lead** (`M1`, `M2`). | Kiểm tra lại vào **Ngày 60** trên dữ liệu riêng từ Ngày 45–60 (không gộp lượt kiểm thử). Nếu bất kỳ chỉ số nào trượt ngưỡng → hạ về Mức 0 / chuyển nhánh **Sửa**. |
| **4B. MỞ RỘNG SAU PILOT** *(Duy trì dài hạn / mở rộng phạm vi)* | • Kỳ **Ngày 61–90** đạt đủ cỡ mẫu độc lập (200 CV QA mới, ca thực đủ mẫu) và **đồng thời đạt toàn bộ `M1`–`M9`**, thời gian lọc giảm rõ so với AS-IS (`M6 ≤ 6 phút/CV`), `M5` giảm ổn định *(hoặc giữ 0% nếu baseline = 0%)*, 0 sự cố nghiêm trọng còn mở, và đã chốt nhân sự vận hành + ngân sách duy trì. | **Ngày 90** *(chốt toàn bộ Pilot)*. | Phê duyệt chuyển sang vận hành ổn định sau Pilot; lập kế hoạch tích hợp ATS hoặc mở rộng vị trí/SME ở giai đoạn tiếp theo (ngoài phạm vi 90 ngày hiện tại). | **Giám đốc / Founder SME** quyết định trên báo cáo tổng hợp của **Trưởng phòng HR**, **Tech Lead** và **Legal/DPO**. | Rà soát định kỳ hằng quý theo cùng bộ chỉ số `M1`–`M9` và kiểm thử lại `M1`–`M4` mỗi khi đổi phiên bản AI hoặc khung năng lực. |

### 5.2. Quy tắc ưu tiên khi các chỉ số trái chiều (`D3`)

Khi các chỉ số di chuyển ngược chiều nhau, **không lấy tốc độ hoặc số lượt dùng để bù cho rủi ro, chất lượng hay làm lại**. Thứ tự ưu tiên bắt buộc gồm 3 tầng:

1. **Tầng 1 — Rủi ro & Tuân thủ (`M3`, `M4`, sự cố `B3/L5`) — Quyền phủ quyết tuyệt đối:**
   - Ví dụ: `M6 ≤ 6 phút/CV` và `M5` giảm mạnh, nhưng có **1 ca lọt PII (`M3`)** → **Dừng tức thì (`B3/L5`)**; hoặc có cặp lệch **`M4 ≥ 3 điểm/100`** → **chặn chuyển Mức 1**, chuyển nhánh **Sửa**.
2. **Tầng 2 — Chất lượng đầu ra AI, Làm lại & Kỷ luật kiểm soát (`M1`, `M2`, `M7`, `M8`, `M9`, lỗi lặp `L6`) — Ưu tiên cao hơn tốc độ:**
   - Ví dụ 1: Thời gian lọc đạt **`M6 ≤ 6 phút/CV`** (nhanh hơn), nhưng **`M1 < 100%`** (thiếu/sai trích dẫn) hoặc **`M2 < 90%`** (lệch Tech Lead) hoặc **`M7 ≥ 15%`** (HR phải sửa điểm lớn nhiều / làm lại cao) → kết luận là **nhanh nhưng không tin cậy**, chọn **Sửa** (không mở Mức 1).
   - Ví dụ 2: Tỷ lệ đọc lại **`M5`** giảm và **`M6`** giảm, nhưng **`M8 < 100%`** (HR tự chốt ca sát ngưỡng ±5 điểm mà không chuyển `W3`) → kết luận là **tốc độ đến từ việc bỏ qua kiểm soát**, chọn **Sửa** (mở lại ca sai, siết lại luật phân luồng).
3. **Tầng 3 — Tốc độ, Công sức & Độ đủ mẫu (`M5`, `M6` và cỡ mẫu `200 CV`, `100 cặp`, `≥ 500 ca`) — Điều kiện cần để chứng minh giá trị:**
   - Ví dụ 1: `M1`–`M4`, `M7`–`M9` đều đạt nhưng **`M5` không giảm** *(khi baseline > 0%)* và **`M6 > 6 phút/CV`** → AI đúng nhưng chưa giảm tải cho HR, chọn **Sửa** (tách rõ do thao tác/mẫu nhập ATS hay do thói quen đọc lại theo phiếu `W2`).
   - Ví dụ 2: `M1`–`M6`, `M8`–`M9` đều đạt nhưng **`M7` chưa đủ 500 ca thực** → **`Chưa đủ dữ liệu`**, giữ Mức 0 có phê duyệt để đo tiếp, không dùng mẫu nhỏ để giảm mức duyệt sớm.

### 5.3. Kết luận tại thời điểm hiện tại (Ngày 0 — trước khi có số đo)

- Toàn bộ chỉ số `M1`–`M9` đang ở trạng thái **`Chưa đo`**, do đó nhóm **không khẳng định Pilot đã đạt hay mở Mức 1**.
- Nhánh quyết định hiện tại là **đề xuất có điều kiện**: **SỬA (chuẩn hóa thiết kế TO-BE, hoàn tất cổng kiểm soát và đo baseline)**, và **chỉ chuyển sang TIẾP TỤC (mở Pilot Mức 0 trong 30 ngày đầu)** sau khi hoàn tất điều kiện tiên quyết Tuần 1–2 (ký khung năng lực 4 vị trí, xác nhận quyền đọc ATS, đo baseline 200 CV và đạt cổng PII `M3 ≥ 99%`, 0 ca lọt); **chưa mở Mức 1 và chưa mở rộng**. Chi tiết trình bày tại [Memo quyết định](decision-memo.md).
