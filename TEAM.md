# TEAM — Danh sách thành viên nhóm

**Bắt buộc:** giữ tệp `TEAM.md` ở thư mục gốc của fork nộp bài. Liệt kê đầy đủ mọi thành viên, **bao gồm nhóm trưởng**. Thêm hoặc bớt dòng cho đúng số người thực tế; không để dòng điền mẫu trong bản nộp.

- **Tên nhóm:** 4CE
- **Nhóm trưởng:** Nguyễn Hoàng Anh (`2A202603385`)

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Nguyễn Hoàng Anh | 2A202603385 | Nhóm trưởng · Điều phối & Chẩn đoán | Khóa phạm vi (`W#`), triệu chứng, quét 5 vùng, chốt 1–2 nguyên nhân gốc (`A1`, `A2`) kèm bằng chứng (`P1`, `P2`, `C1`, `C2`); quản lý fork và nộp bài |
| 2 | Nguyễn Thị Hồng Hạnh | 2A202603537 | Thành viên · Framework & Thiết kế Workflow | Chọn framework, thiết kế can thiệp, lập bảng AS-IS/TO-BE, kiểm soát 3 thời điểm & bàn giao, hoàn thiện Khối A (`C3`, `T1`, `T2`) |
| 3 | Nguyễn Minh Quân | 2A202603794 | Thành viên · Lộ trình & Đo lường | Xây dựng lộ trình 30–60–90 ngày, thiết kế hệ chỉ số 2 cấp (`M#`), hoàn thiện Khối B và nối Khối A ↔ Khối B (`T3`, `D1`, `D2`) |
| 4 | Nguyễn Ngọc Quang | 2A202603773 | Thành viên · Luật quyết định, Memo & QA | Chốt luật Tiếp tục/Sửa/Dừng, viết `report/decision-memo.md`, phản biện chéo, soát Rubric/Checklist và hoàn thiện hồ sơ nộp (`D3`, `M1`, `M2`) |

## INDIVIDUAL — Đóng góp của từng thành viên

Thêm một mục cho mỗi người trong bảng, kể cả nhóm trưởng. Ghi việc thực tế đã làm, không chỉ chép lại phân công ban đầu. Không cần tạo tệp riêng cho từng người.

### NguyenHoangAnh-2A202603385

- **Công việc đã làm:** Điều phối phân công 4 thành viên theo trình tự nối tiếp (`chiaviec.md`), khóa phạm vi bài toán Trợ lý AI sàng lọc CV kỹ thuật cho 5 SME phần mềm (1 công cụ, 1 nhóm người dùng chính HR Recruiter, 3 workflow `W1`–`W3`), mô tả triệu chứng quan sát được kèm đơn vị quan sát (`1 CV–JD`) và quy tắc loại trừ, quét đủ 5 vùng chẩn đoán, và chốt 2 nguyên nhân gốc (`A1`, `A2`) kèm bằng chứng từ hồ sơ chuẩn bị Pilot Day 25 và kế hoạch đo baseline 200 CV.
- **Minh chứng:** [chiaviec.md](chiaviec.md), Phần 1 và Phần 2 trong [report/dashboard-v2.md](report/dashboard-v2.md) (tiêu chí `P1`, `P2`, `C1`, `C2`).
- **Điều đã học:** Cách tách bạch triệu chứng quan sát được khỏi giả thuyết nguyên nhân, giữ kỷ luật không điền số giả khi chưa có dữ liệu đo pilot (`Chưa đo` + kế hoạch đo cụ thể), và xác định đúng đơn vị quan sát/quy tắc loại trừ để các bước thiết kế workflow và đo lường phía sau bám trên cùng một mẫu số.

### NguyenThiHongHanh-2A202603537

- **Công việc đã làm:** Dựa trên `W1`–`W3` và hai nguyên nhân gốc `A1`, `A2` do Người 1 bàn giao, chọn 2 framework: **Chuỗi kiểm soát tin cậy** và **Mollick**. Nêu lý do không dùng ADKAR và Readiness Check, và chỉ ra 4 thay đổi thiết kế mà framework tạo ra. Lập bảng **Khối A** nối `A1`, `A2` với can thiệp chính, can thiệp hỗ trợ, owner và điều kiện hoàn thành, để sẵn cột `M#` cho Người 3. Vẽ **AS-IS/TO-BE** cho cả 3 workflow trên cùng đơn vị `1 CV–JD`, đánh dấu bước mới/đổi và ranh giới Người làm / AI hỗ trợ / Người duyệt, kiểm tra luồng bằng 3 ca thử. Thiết kế **kiểm soát ở 3 thời điểm**, **3 quy tắc bàn giao** (`B1`–`B3`, ca sát ngưỡng ±5 điểm chuyển Tech Lead, hạn 2 ngày làm việc) và **6 đường lui** (`L1`–`L6`) quay về quy trình thủ công khi AI sai, thiếu dữ liệu hoặc lỗi.
- **Minh chứng:** Mục 3 trong [report/dashboard-v2.md](report/dashboard-v2.md) (tiêu chí `C3`, `T1`, `T2`).
- **Điều đã học:** Framework chỉ có giá trị khi nó làm thay đổi thiết kế, không phải để kể tên. Mollick giúp mình thấy bước chấm điểm "được giao cho AI" trên giấy nhưng thực tế HR vẫn làm lại từ đầu. Khi giao việc cho AI phải tách rõ tạo nháp với phê duyệt, và mỗi kiểm soát phải có người chịu trách nhiệm, dấu hiệu theo dõi và đường lui về cách làm thủ công.

### NguyenMinhQuan-2A202603794

- **Công việc đã làm:** Thiết kế lộ trình 30–60–90 ngày cho pilot sàng lọc CV, xác định người phụ trách, điều kiện qua từng mốc và cách xử lý khi chưa đạt. Nối `A1`, `A2` với 4 chỉ số sản phẩm và 5 chỉ số workflow. Viết công thức, kế hoạch đo baseline, ngưỡng và hành động cho từng chỉ số. Các kết quả pilot vẫn ở trạng thái `Chưa đo`.
- **Minh chứng:** Hàng “Chỉ số liên kết” ở [Khối A](report/dashboard-v2.md#khoi-a) và [Phần 4 — Lộ trình và Khối B](report/dashboard-v2.md#lo-trinh-do-luong) (`T3`, `D1`, `D2`).
- **Điều đã học:** Khi đánh giá AI, cần giữ điểm nháp trước khi HR chỉnh sửa để biết chất lượng thật của đầu ra. Bộ 200 CV dùng để đối chiếu với Tech Lead, còn tỷ lệ HR sửa điểm lớn cần ít nhất 500 ca thực được rà soát. Dùng nhầm mẫu có thể dẫn đến quyết định giảm mức duyệt quá sớm.

### NguyenNgocQuang-2A202603773

- **Công việc đã làm:** Hoàn thiện **Phần 5 — Luật quyết định Tiếp tục / Sửa / Dừng** (`D3`) trong `report/dashboard-v2.md` (5 nhánh từ Dừng tức thì, Dừng cục bộ, Sửa/Đo lại, Tiếp tục trong Pilot đến Mở rộng sau Pilot kèm quy tắc ưu tiên 3 tầng khi chỉ số trái chiều); viết **`report/decision-memo.md`** (`M1`, `M2`) đủ 5 ý khớp hoàn toàn với Dashboard v2 và ghi chú sử dụng AI theo `RULES.md`; thực hiện phản biện chéo lần mạch `A1`/`A2` → `M1`–`M9` → Luật quyết định → Memo theo 4 câu hỏi trong `docs/06-memo-va-nop-bai.md` và checklist `RUBRIC.md`; gắn liên kết 2 báo cáo vào `README.md` và rà soát toàn bộ hồ sơ nộp bài (`TEAM.md`, ẩn danh dữ liệu, trạng thái `Chưa đo`).
- **Minh chứng:** Phần 5 trong [report/dashboard-v2.md](report/dashboard-v2.md), [report/decision-memo.md](report/decision-memo.md), [README.md](README.md) và [TEAM.md](TEAM.md) (tiêu chí `D3`, `M1`, `M2` + QA nộp bài).
- **Điều đã học:** Luật quyết định chỉ thực sự dùng được khi sắp xếp đúng thứ tự ưu tiên **Rủi ro/Tuân thủ > Chất lượng/Kiểm soát > Tốc độ/Công sức** để tránh cái bẫy "lọc nhanh hơn nhưng bỏ qua kiểm soát hoặc sai trích dẫn". Khi toàn bộ chỉ số `M1`–`M9` còn ở trạng thái `Chưa đo`, việc giữ kỷ luật nêu rõ **đề xuất có điều kiện**, cỡ mẫu tối thiểu và đường lui an toàn về AS-IS giúp người quyết định hành động được ngay mà không phóng đại kết quả Pilot.
