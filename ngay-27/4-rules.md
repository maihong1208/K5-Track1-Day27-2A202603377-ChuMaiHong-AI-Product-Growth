# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 <30.6% trong báo cáo activation
- TRONG: 2 cohort tuần liên tiếp
- VÀ: mỗi cohort có ít nhất 1.000 đăng ký mới
- THÌ: Đóng băng việc tăng ngân sách quảng cáo, phỏng vấn 8 người không hoàn tất biên bản và thử một sửa đổi onboarding trong 7 ngày.
- KHÔNG THÌ: Không tăng chi quảng cáo để bù cho luồng kích hoạt yếu.

## Luật 2 · L2 ⏹
- NẾU: L2 <4.59%
- TRONG: 2 cohort trial liên tiếp đã đủ 30 ngày
- VÀ: mỗi cohort có ít nhất 500 tài khoản trial hợp lệ
- THÌ: Dừng mở rộng campaign trả phí, gọi 10 người đã tạo biên bản nhưng chưa trả tiền và thử một thay đổi paywall.
- KHÔNG THÌ: Không kéo dài trial hoặc thêm giảm giá để che conversion thấp.

## Luật 3 · O2
- NẾU: O2 >46.500đ/người/tháng
- TRONG: 2 kỳ hóa đơn tuần liên tiếp
- VÀ: nhóm 10% dùng nặng có ít nhất 10 thuê bao trả tiền
- THÌ: Chuyển nhóm vượt trần sang model rẻ hơn, đặt cảnh báo cứng ở 46.500đ và yêu cầu khách xác nhận trước khi phát sinh thêm chi phí.
- KHÔNG THÌ: Không để tài khoản dùng không giới hạn và không tắt log theo user.

## Luật 4 · O3 ⏹
- NẾU: O3 >1.253,89đ/người miễn phí/tháng
- TRONG: 1 kỳ hóa đơn tháng đã khép sổ
- VÀ: có ít nhất 1.000 tài khoản miễn phí hoạt động trong kỳ
- THÌ: Đóng băng việc tăng quota miễn phí, đối chiếu log inference với hóa đơn trong 2 ngày và chỉ giữ luồng demo không phát sinh AI cho đến khi chi phí được xác nhận.
- KHÔNG THÌ: Không tăng quota free hoặc mua thêm quảng cáo để bù cho chi phí inference miễn phí.

## Luật 5 · G1 ⏹
- NẾU: G1 >8 tháng
- TRONG: 2 cohort thuê bao mới liên tiếp ở kỳ chốt tháng
- VÀ: mỗi cohort có ít nhất 100 thuê bao trả tiền và đã phân bổ đủ AI cost paid/free
- THÌ: Dừng scale quảng cáo, lập báo cáo payback theo kênh và trình quyết định kill kênh CAC cao trước kỳ ngân sách kế tiếp.
- KHÔNG THÌ: Không đổi định nghĩa payback hoặc loại chi phí free khỏi phép tính để làm đèn xanh.

## Guardrail

- Khi hạ chi phí AI để cải thiện O2/O3, tỷ lệ biên bản dùng được trong 5 phút không được giảm hơn 2 điểm phần trăm so với cùng cohort trước thay đổi; đo từ log hoàn tất, và hoàn tác rollout nếu vượt mức đó.
