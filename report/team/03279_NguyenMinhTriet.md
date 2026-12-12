# Báo cáo cá nhân — Nguyễn Minh Triết-03279

## 1. Thông tin thành viên

- Họ tên: Nguyễn Minh Triết
- MSSV: 03279
- Email: 03279@users.noreply.github.com
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 3–6
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Quản lý `QUYET_DINH.md`, tổng hợp các ca khó và chốt quy ước thống nhất theo `GUIDELINE.md`.
- Gán cuboid 3D (Phase 1) và gộp Track + `gid` (Phase 2) cho khúc frame `3–6` (gối frame 3 với STT 1 và frame 6 với STT 3).
- Kiểm chéo khúc frame `6–9` của STT 3 (Nguyễn Hữu Thịnh).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Chủ trì tổng hợp các điểm bất đồng sau khi so sánh frame 0 & 12 và ghi nhận 6 quyết định cốt lõi vào `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành 65 cuboid trên 4 frame `3–6`, bổ sung xe đỗ xa lề trái bắt đầu vào vùng gán từ frame 6, lưu bản gốc `nop_bai/p1/goc/2.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `6–9`, nhắc STT 3 cập nhật `occlusion = 2` và `uncertain = có` cho `gid=4` tại frame 6; tự sửa chiều dài `gid=5` tại frame gối 3 và điền `gid=12` cho khối 1-frame theo góp ý của STT 1.
- **Phase 2 (tracking & `gid`):** Gộp 16 Track và gán đúng `gid` cho 2 khối đơn 1-frame (`gid=12` ở frame 3 và `gid=4` mới xuất hiện ở frame 6), cấp mới `gid=4` vào `SO_ID.csv`, đánh dấu `Occluded` cho `gid=13` tại frame 4 khi bị thân cây che khuất.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Hiểu sâu cách áp dụng guideline 3D vào các ca biên (xe đạp không người, xe chỉ thấy mặt sau, vật mới vào vùng 40 m).
- Đặc biệt lưu ý các vật chỉ xuất hiện ở đúng 1 frame gối trong khúc của mình vẫn phải điền đủ `gid` dù không Merge thành Track được.
