# Báo cáo cá nhân — Đào Bình An-03264

## 1. Thông tin thành viên

- Họ tên: Đào Bình An
- MSSV: 03264
- Email: daoan2004@users.noreply.github.com
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 12–17
- Vai trò trong nhóm: Kiểm hướng và kích thước

## 2. Phần việc phụ trách

- Rà soát sai lệch kích thước (>15%), lệch hướng (>15°) và cao độ mặt đường `z` tại các frame gối cũng như theo `khac_biet_p1.csv`, `khac_biet_p2.csv`.
- Gán cuboid 3D (Phase 1) và gộp Track + `gid` (Phase 2) cho khúc frame `12–17` (gối frame 12 với STT 4 và frame 17 với STT 6).
- Kiểm chéo khúc frame `17–24` của STT 6 (Nguyễn Hồ Bắc).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 & 12; phát hiện sự thay đổi cao độ mặt đường `z` từ frame 15 trở đi và đề xuất quy ước căn đáy theo cao độ mặt đường cục bộ từng frame trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành 57 cuboid trên 6 frame `12–17`, đảm bảo đáy mọi khối chạm sát mặt đường khi `z` tăng từ `-1,85 m` lên `-0,29 m`, lưu bản gốc `nop_bai/p1/goc/5.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `17–24`, phát hiện đáy khối `gid=2` bị thấp ở frame 17 và nhắc bật `Occluded` cho `gid=3` ở frame 17–20; tự sửa góc hướng `gid=7` tại frame 12 và bổ sung `Occluded` cho `gid=4` (frame 12–16) theo góp ý của STT 4.
- **Phase 2 (tracking & `gid`):** Gộp 12 Track và 1 khối 1-frame (`gid=1` ở frame 12), xử lý đúng `Outside` khi `gid=7` (frame 13), `gid=13` (frame 15) và `gid=18` (frame 16) rời khung ảnh.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Luôn kiểm tra đủ ba hình chiếu (Top, Side, Front) cho mỗi cuboid, đặc biệt ở đoạn đường có cao độ thay đổi, để tránh khối lơ lửng hoặc lún xuống đất.
- Kiểm tra chéo hướng và kích thước trước khi ghép giúp giảm số dòng bất đồng về 0 ngay sau vòng sửa đầu tiên.
