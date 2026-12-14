# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự mua gói Keeply 99.000đ/tháng; không có doanh nghiệp hay đối tác trả thay.
- Ai dùng: Chính cá nhân đăng ký dùng app để ghi và lưu biên bản họp; người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có bên trung gian; Keeply chạm người dùng trực tiếp qua app và biên bản họ tạo.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì cá nhân tự trả tiền, chính cá nhân đó dùng sản phẩm và công ty chạm họ trực tiếp qua app, không qua bên mua hay nền tảng trung gian.

## Bộ chỉ số của mô hình: đo được hay chưa

Deck Day 27 không có trong repo hiện tại, nên bảng dưới là checklist B2C cốt lõi suy ra từ đề Keeply, chưa thể xác nhận là chép đủ mọi chỉ số trên slide LMS. Đối chiếu slide trước khi nộp; không coi danh sách này là bản chép nguyên văn.

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt ngày đầu | Đo được hôm nay | Khối 2: 4.080/12.000 đăng ký mới lưu biên bản ngay ngày đầu (34%). |
| Trial-to-paid conversion | Đo được hôm nay | Khối 2: 5,1%; cần CRM/cổng thanh toán để kiểm lại mẫu số và cửa sổ chuyển đổi. |
| W1 / W4 retention theo cohort | Đo được hôm nay | Khối 2 có tỷ lệ từng cohort; cần cỡ cohort để tính tỷ lệ gộp có trọng số. |
| CAC và payback | Đo được hôm nay | Khối 1: CAC 420.000đ; payback tháng đầu chỉ là ước tính từ chi phí AI giả định. Cần chi quảng cáo và biên lợi nhuận thực tế theo cohort. |
| Chi phí AI theo người trả tiền | Đo được hôm nay | Khối 1: trung bình 28.000đ/tháng; đối chiếu hóa đơn nhà cung cấp với số người trả tiền. |
| Chi phí AI nhóm 10% dùng nặng nhất | Chưa đo được, làm được trong 2 tuần | Cần xuất log AI theo user ID đã ẩn danh, xếp theo chi phí và tính trung bình nhóm 10% cao nhất; có báo cáo đầu tiên ngày 28/12/2026. |
| Chi phí AI người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/người/tháng; Khối 2 có 9.000 người miễn phí. Đây là ước tính mô hình, cần hóa đơn/log để xác nhận. |
| Số thuê bao trả tiền cuối tháng | Đo được hôm nay | Khối 2: 610 người trả tiền cuối tháng; đối chiếu báo cáo billing. |
| Doanh thu thuê bao tháng | Đo được hôm nay | Ước tính từ Khối 1 × Khối 2: 610 × 99.000đ = 60.390.000đ, chưa trừ hoàn tiền/thuế. |
| Churn người trả tiền | Chưa đo được, làm được trong 2 tuần | Cần cohort billing đủ một chu kỳ gia hạn và định nghĩa rõ hoàn tiền/hủy; báo cáo đầu tiên ngày 28/12/2026. |
