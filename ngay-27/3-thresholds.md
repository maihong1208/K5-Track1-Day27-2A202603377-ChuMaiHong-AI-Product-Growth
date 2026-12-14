# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt ngày đầu | >=34.0% | 30.6%–<34.0% | <30.6% | TỰ ĐO: mốc tháng đầu 34%; xác nhận 2 cohort tuần từ 15/12/2026, chốt 29/12/2026 | Xanh giữ mốc quan sát đầu; đỏ là giảm hơn 10% tương đối so với 34%, đủ lớn để dừng tăng acquisition và sửa activation. |
| L2 | Trial-to-paid conversion | >=5.10% | 4.59%–<5.10% | <4.59% | TỰ ĐO: mốc tháng đầu 5.1%; xác nhận 2 cohort trial đủ 30 ngày từ 15/12/2026, chốt 29/12/2026 | Mốc xanh giữ kết quả ban đầu; 4.59% là 90% × 5.10%, báo giảm ít nhất 10% tương đối thay vì phản ứng với nhiễu nhỏ. |
| L3 | Giữ chân W1 không trọng số | >=54.0% | 48.6%–<54.0% | <48.6% | TỰ ĐO: trung bình sơ bộ 3 cohort tháng đầu; xác nhận 2 cohort mới từ 15/12/2026, chốt 29/12/2026 | 54% là trung bình (58%+55%+49%)/3; đỏ dưới 90% mốc này là tín hiệu cần kiểm tra cohort, không phải benchmark ngành. |
| O1 | Chi phí AI trung bình mỗi người trả tiền | <=29.000đ/tháng | >29.000–<=46.500đ/tháng | >46.500đ/tháng | TỰ TÍNH: xem phép tính O1 | Xanh đáp ứng hoàn vốn CAC trong 6 tháng nếu chưa phân bổ chi phí free; vàng còn trong vùng 8 tháng để sửa, đỏ vượt cả vùng đó. |
| O2 | Chi phí AI nhóm 10% trả tiền dùng nặng | <=29.000đ/người/tháng | >29.000–<=46.500đ/người/tháng | >46.500đ/người/tháng | TỰ TÍNH: xem phép tính O2 | Dùng cùng trần contribution trên mỗi thuê bao; đuôi chi phí cao không được làm một tài khoản mất khả năng hoàn vốn. |
| O3 | Chi phí AI mỗi người dùng miễn phí | <=67.78đ/tháng | >67.78–<=1.253,89đ/tháng | >1.253,89đ/tháng | TỰ TÍNH: xem phép tính O3 | Trần xanh là phần ngân sách còn lại sau chi phí AI người trả tiền để đạt 6 tháng; vàng nới đến giới hạn 8 tháng, vượt nữa thì free tier phá payback. |
| O4 | Tổng chi phí AI tháng | <=17.690.000đ | >17.690.000–<=28.365.000đ | >28.365.000đ | TỰ TÍNH: xem phép tính O4 | So tổng inference với doanh thu trả tiền và mức contribution cần để CAC hoàn vốn trong 6 tháng; 8 tháng là vùng sửa cuối cùng. |
| G1 | Payback CAC sau phân bổ toàn bộ AI cost | <=6 tháng | >6–<=8 tháng | >8 tháng | TỰ TÍNH: xem phép tính G1 | 6 tháng là mục tiêu Khối 1; trên 8 tháng không đạt mục tiêu ngay cả khi dùng vùng sửa hai tháng. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O1

- CAC cần thu hồi mỗi tháng = 420000 / 6 = 70000đ.
- Chi phí AI tối đa mỗi người trả tiền = 99000 - 70000 = 29000đ/tháng.
- Vùng 8 tháng = 99000 - 420000 / 8 = 46500đ/tháng.

### O2

- Dùng cùng mức giá và CAC của Khối 1: 99000 - 420000 / 6 = 29000đ/người/tháng.
- Mức đỏ sau vùng sửa 8 tháng = 99000 - 420000 / 8 = 46500đ/người/tháng.

### O3

- Doanh thu tháng từ 610 người trả tiền = 610 × 99.000đ = 60.390.000đ.
- Tổng AI cost tối đa để thu CAC trong 6 tháng = 60.390.000đ - (610 × 420.000đ / 6) = 17.690.000đ.
- Paid AI cost theo Khối 1 = 610 × 28.000đ = 17.080.000đ.
- Ngân sách free còn lại = 17.690.000đ - 17.080.000đ = 610.000đ.
- Trần free mỗi người = 610.000đ / 9.000 = 67,78đ/tháng.
- Trần vùng 8 tháng = ((60.390.000đ - 610 × 420.000đ / 8) - 17.080.000đ) / 9.000 = 1.253,89đ/người/tháng.

### O4

- AI cost tối đa để hoàn CAC trong 6 tháng = 610 × (99.000đ - 420.000đ / 6) = 17.690.000đ/tháng.
- AI cost tối đa để hoàn CAC trong 8 tháng = 610 × (99.000đ - 420.000đ / 8) = 28.365.000đ/tháng.

### G1

- Paid AI cost = 610 × 28.000đ = 17.080.000đ; free AI cost = 9.000 × 2.500đ = 22.500.000đ.
- Tổng AI cost mô hình = 17.080.000đ + 22.500.000đ = 39.580.000đ.
- Contribution sau AI = 610 × 99.000đ - 39.580.000đ = 20.810.000đ/tháng.
- Contribution mỗi thuê bao = 20.810.000đ / 610 = 34.114,75đ/tháng.
- Payback CAC ước tính = 420.000đ / 34.114,75đ = 12,31 tháng.
