# Báo cáo cá nhân — Nguyễn Hồ Bắc-03351

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hồ Bắc
- MSSV: 2A202603351
- Email: hobacnguyen2004@gmail.com
- STT trong nhóm (khớp `6.json`): 6
- Khúc phụ trách (frame): 17–24
- Vai trò trong nhóm: Viết báo cáo

## 2. Phần việc phụ trách

- Tổng hợp số liệu bất đồng trước/sau, các ca khó nhất và hoàn thiện báo cáo nhóm `report/team/group_report.md`.
- Gán cuboid 3D (Phase 1) và gộp Track + `gid` (Phase 2) cho khúc frame `17–24` (gối frame 17 với STT 5).
- Kiểm chéo khúc frame `0–3` của STT 1 (Nguyễn Nhật Minh).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 & 12, ghi chép lại các trường hợp gây tranh luận ban đầu để tổng hợp vào báo cáo nhóm.
- **Phase 1 (cuboid):** Hoàn thành 54 cuboid trên 8 frame `17–24`, căn chỉnh kích thước và cao độ mặt đường `z` (tăng đến `+0,44 m` ở frame 24) cho xe van `gid=6`, xe SLK `gid=3`, xe xa `gid=4`, xe tải `gid=5` và 3 người đi bộ `gid=14,15,16`, lưu bản gốc `nop_bai/p1/goc/6.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `0–3` của STT 1, phát hiện `gid=12` thiếu `truncated = có` ở frame 3 và xác nhận nhóm 3 người `gid=14..16` giữ đúng ID; tự sửa cao độ đáy `gid=2` ở frame 17 và bật `Occluded` cho `gid=3` ở frame 17–20 theo góp ý của STT 5.
- **Phase 2 (tracking & `gid`):** Gộp 8 Track và 1 khối 1-frame (`gid=17` ở frame 17), giữ liền mạch Track `gid=3` qua đoạn bị van che khuất (frame 17–20) rồi hiện lại rõ ở frame 21–24, đặt `Outside` đúng cho `gid=2` (sau frame 19) và `gid=6` (sau frame 22).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/6.json`, `nop_bai/p2/goc/6.json`
- Bản sau sửa: `nop_bai/p1/6.json`, `nop_bai/p2/6.json`
- Ghi nhận khác: `report/team/group_report.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Xử lý tình huống xe bị che khuất hoàn toàn rồi hiện lại (`gid=3` tại frame 17–24) giúp hiểu rõ giá trị của trạng thái `Occluded (Q)` trong tracking 3D.
- Tổng hợp báo cáo nhóm bám sát bằng chứng thực tế (`khac_biet*.csv`, `QUYET_DINH.md`, `SO_ID.csv`) giúp kiểm chứng lại toàn bộ chất lượng bài nộp trước khi push.
