# Dashboard Hành Động v2 — Trợ lý AI sàng lọc CV kỹ thuật cho SME phần mềm

> **Dự án:** Trợ lý AI sàng lọc CV kỹ thuật cho SME phần mềm (Nhóm **4CE** · Giai đoạn chuẩn bị & khởi chạy Pilot 90 ngày trên 5 SME, Mức 0 → Mức 1).  
> **Trạng thái hoàn thiện:** Đã hoàn thành **Phần 1 (Khóa phạm vi & Triệu chứng)** và **Phần 2 (Quét 5 vùng & Nguyên nhân gốc `A1`, `A2`)** *(Nguyễn Hoàng Anh — `2A202603385`)*. Các phần tiếp theo chờ thành viên 2, 3, 4 hoàn thiện theo [chiaviec.md](../chiaviec.md).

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
| **`A2`** | **Tin cậy & Workflow**<br>(`W2`, `W3`) | **Thiếu quy tắc phân luồng, điều kiện bàn giao ca biên/ca rủi ro và cơ chế kiểm soát 3 thời điểm (đặc biệt khóa PII và đường lui khi AI sai hoặc thiếu dữ liệu).** | 1. **Yêu cầu giữ cửa từ Phụ trách Pháp chế & Bảo mật — Legal/DPO** (`Day25 · report/team/01-stakeholder.md`): hệ thống tuyển dụng AI thuộc nhóm rủi ro cao (Luật AI Điều 9, 11), yêu cầu bắt buộc ẩn danh PII ≥ 99% (0 lỗi rò rỉ/200 CV), kiểm thử chống thiên vị 100 cặp CV (< 3/100đ) và cơ chế tạm dừng tức thì; nếu không đáp ứng sẽ trở thành Blocker dừng Pilot.<br>2. **Khoảng trống quy trình cấp ca giữa HR và Tech Lead** (`Day25 · report/team/01-stakeholder.md`): hiện mới có ngưỡng cổng tổng lên Mức 1, **chưa có quy định bàn giao từng ca** (ngưỡng điểm nào HR tự chốt, ngưỡng nào bắt buộc chuyển Tech Lead ở `W3`, hạn phản hồi bao lâu, và đường lui thủ công khi CV lỗi đọc/nghi rò PII/AI trả kết quả không đủ căn cứ).<br>• **Phạm vi & hạn chế:** Căn cứ từ hồ sơ rà soát tuân thủ & quy trình trước ngày 0 trên 5 SME; tỷ lệ ca biên, tỷ lệ lỗi PII và thời gian chờ Tech Lead hiện ở trạng thái `Chưa đo`.<br>• **Kế hoạch kiểm chứng:** Chạy kiểm thử PII trên 200 CV chuẩn trước ngày 30, test 100 cặp CV chống thiên vị trước ngày 45 và log 100% ca chuyển cấp trong 30 ngày đầu Mức 0. | **Giải thích triệu chứng:** Không có luật phân luồng rõ và thiếu lưới an toàn trước–trong–sau khiến HR phải tự gánh rủi ro loại nhầm người giỏi, lọt người kém hoặc rò PII → buộc phải kiểm tra sâu 100% mọi hồ sơ như nhau và đùn đẩy/chờ đợi không rõ hạn ở `W3`.<br>**Giả thuyết thay thế:** HR chưa biết cách thao tác công cụ (vùng Con người — thiếu kỹ năng). *Kiểm lại:* theo dõi lỗi thao tác vs. lý do gắn cờ chuyển cấp trong 2 tuần đầu sau buổi hướng dẫn 30 phút ở Tuần 4. |

---

## 3. Chọn Framework, Khối A và Thiết kế Can thiệp (`C3`, `T1`, `T2`)

> *Phần này do **Nguyễn Thị Hồng Hạnh (`2A202603537`)** thực hiện tiếp dựa trên `W1`–`W3` và `A1`, `A2` ở trên.*

- **3.1. Framework đã chọn & lý do (`C3`):** *(Đang chờ hoàn thiện)*
- **3.2. Khối A — Bảng Chẩn đoán và Can thiệp:** *(Đang chờ hoàn thiện; cột `Chỉ số liên kết (M#)` sẽ do Người 3 điền)*
- **3.3. Workflow AS-IS và TO-BE (`T1`):** *(Đang chờ hoàn thiện)*
- **3.4. Kiểm soát 3 thời điểm & Quy tắc bàn giao / Đường lui (`T2`):** *(Đang chờ hoàn thiện)*

---

## 4. Lộ trình 30–60–90 ngày và Khối B — Đo lường (`T3`, `D1`, `D2`)

> *Phần này do **Nguyễn Minh Quân (`2A202603794`)** thực hiện tiếp.*

- **4.1. Lộ trình triển khai 30–60–90 ngày (`T3`):** *(Đang chờ hoàn thiện)*
- **4.2. Khối B — Hệ chỉ số 2 cấp & Khả năng đo lại (`D1`, `D2`):** *(Đang chờ hoàn thiện)*

---

## 5. Luật quyết định: Tiếp tục / Sửa / Dừng (`D3`)

> *Phần này do **Nguyễn Ngọc Quang (`2A202603773`)** thực hiện tiếp cùng `report/decision-memo.md` và phản biện chéo.*

- **5.1. Quy tắc kích hoạt Tiếp tục / Sửa / Dừng & Ưu tiên khi chỉ số trái chiều (`D3`):** *(Đang chờ hoàn thiện)*
