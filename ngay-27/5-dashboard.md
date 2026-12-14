# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026 · số liệu Khối 2 tháng đầu
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt ngày đầu · hiện 34% (4.080/12.000) · XANH

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt ngày đầu | 4.080/12.000 = 34% | Xanh >=34.0% · Vàng 30.6–<34.0% · Đỏ <30.6% | TỰ ĐO | G1 · 2–4 tuần | XANH |
| BÁO SỚM | L2 | Trial-to-paid conversion | 5.1% (Khối 2) | Xanh >=5.10% · Vàng 4.59–<5.10% · Đỏ <4.59% | TỰ ĐO | G1 · 1–2 tuần | XANH |
| BÁO SỚM | L3 | Giữ chân W1 không trọng số | (58%+55%+49%)/3 = 54% | Xanh >=54.0% · Vàng 48.6–<54.0% · Đỏ <48.6% | TỰ ĐO | G1 · 4 tuần | XANH |
| VẬN HÀNH | O1 | Chi phí AI trung bình mỗi người trả tiền | 28.000đ/tháng (giả định Khối 1; chưa đối chiếu hóa đơn) | Xanh <=29.000đ · Vàng >29.000–<=46.500đ · Đỏ >46.500đ | TỰ TÍNH | O4 · tối đa 1 tuần | XANH |
| VẬN HÀNH | O2 | Chi phí AI nhóm 10% trả tiền dùng nặng | XÁM · chỉ có giả định Khối 1 là 85.000đ; chưa có phân phối tháng đầu | Xanh <=29.000đ · Vàng >29.000–<=46.500đ · Đỏ >46.500đ | TỰ TÍNH | O4 · tối đa 1 tuần | XÁM |
| VẬN HÀNH | O3 | Chi phí AI mỗi người dùng miễn phí | 2.500đ/tháng (giả định Khối 1; chưa đối chiếu hóa đơn) | Xanh <=67.78đ · Vàng >67.78–<=1.253,89đ · Đỏ >1.253,89đ | TỰ TÍNH | O4 · tối đa 1 tuần | ĐỎ |
| VẬN HÀNH | O4 | Tổng chi phí AI tháng | 610×28.000 + 9.000×2.500 = 39.580.000đ (ước tính) | Xanh <=17.690.000đ · Vàng >17.690.000–<=28.365.000đ · Đỏ >28.365.000đ | TỰ TÍNH | G1 · kỳ chốt tháng | ĐỎ |
| KẾT QUẢ | G1 | Payback CAC sau phân bổ toàn bộ AI cost | 420.000/((60.390.000-39.580.000)/610) = 12.31 tháng (ước tính) | Xanh <=6 tháng · Vàng >6–<=8 tháng · Đỏ >8 tháng | TỰ TÍNH | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. NẾU L1 <30.6% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort >=1.000 đăng ký THÌ đóng băng tăng ngân sách quảng cáo và thử một sửa đổi onboarding KHÔNG THÌ không tăng chi quảng cáo. ⏹
2. NẾU L2 <4.59% TRONG 2 cohort trial đủ 30 ngày VÀ mỗi cohort >=500 tài khoản THÌ dừng mở rộng campaign và thử một thay đổi paywall KHÔNG THÌ không kéo dài trial hoặc thêm giảm giá. ⏹
3. NẾU O2 >46.500đ/người/tháng TRONG 2 kỳ hóa đơn tuần VÀ nhóm dùng nặng >=10 thuê bao THÌ chuyển sang model rẻ hơn và đặt cảnh báo cứng KHÔNG THÌ không để dùng không giới hạn hoặc tắt log.
4. NẾU O3 >1.253,89đ/người miễn phí/tháng TRONG 1 kỳ hóa đơn tháng VÀ >=1.000 tài khoản miễn phí THÌ đóng băng tăng quota và đối chiếu log với hóa đơn KHÔNG THÌ không tăng quota free hoặc mua thêm quảng cáo. ⏹
5. NẾU G1 >8 tháng TRONG 2 cohort thuê bao mới liên tiếp VÀ mỗi cohort >=100 thuê bao THÌ dừng scale quảng cáo và lập payback theo kênh KHÔNG THÌ không đổi định nghĩa payback hoặc loại chi phí free. ⏹

- GUARDRAIL: Khi giảm chi phí AI, tỷ lệ biên bản dùng được trong 5 phút không được giảm hơn 2 điểm phần trăm so với cohort trước thay đổi; vượt mức thì hoàn tác rollout.
- LUẬT CHẠY ĐẦU TIÊN: Luật 4 ở chế độ kiểm chứng: O3 ước tính 2.500đ/người miễn phí/tháng > ngưỡng đỏ 1.253,89đ trong tháng đầu; đóng băng tăng quota và đối chiếu hóa đơn trước khi áp dụng biện pháp dài hạn.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Kích hoạt ngày đầu | >=34% trong 2 cohort tuần liên tiếp; mỗi cohort >=1.000 đăng ký | Báo cáo cohort từ event log đăng ký và lưu biên bản | FIX: sửa một bước onboarding nếu kích hoạt thấp hơn mốc |
| Ngày 60 | O3 · Chi phí AI mỗi người miễn phí | <=1.253,89đ/tháng với >=1.000 người miễn phí | Hóa đơn nhà cung cấp + export usage theo tài khoản miễn phí | PIVOT: giới hạn AI miễn phí ở một biên bản rồi chuyển sang trả phí |
| Ngày 90 | G1 · Payback CAC sau AI cost | <=6 tháng trong 2 cohort; mỗi cohort >=100 thuê bao | Báo cáo CAC theo kênh, billing và AI cost đã phân bổ | KILL: dừng kênh quảng cáo nếu payback không đạt |

- KILL CRITERIA: Đến 14/03/2027, nếu G1 vẫn >8 tháng trong 2 cohort liên tiếp có ít nhất 100 thuê bao mỗi cohort thì KILL paid acquisition và gói free có inference.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O2 · Chi phí AI nhóm 10% trả tiền dùng nặng | Export chi phí inference theo user ID đã ẩn danh, xếp hạng theo tháng; mẫu ít nhất 50 thuê bao trả tiền | 28/12/2026 |
