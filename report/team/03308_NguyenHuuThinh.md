# Báo cáo cá nhân — Nguyễn Hữu Thịnh-03308

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hữu Thịnh
- MSSV: 2A202603308
- Email: nguyenhuuthinh.tabu@gmail.com
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 6–9
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

- Quản lý `SO_ID.csv`, kiểm soát việc cấp `gid` số nguyên dương liên tiếp và đối chiếu không trùng hay tráo ID qua các frame gối.
- Gán cuboid 3D (Phase 1) và gộp Track + `gid` (Phase 2) cho khúc frame `6–9` (gối frame 6 với STT 2 và frame 9 với STT 4).
- Kiểm chéo khúc frame `9–12` của STT 4 (Đinh Hữu Thái An).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 & 12, đối chiếu vị trí nhóm 5 người đi bộ vỉa hè phải và nhóm 3 người đi ngược chiều để đảm bảo không nhầm thứ tự.
- **Phase 1 (cuboid):** Hoàn thành 61 cuboid trên 4 frame `6–9`, chú ý các người đi bộ lần lượt ra khỏi mép phải ảnh (`gid=11` frame 6, `gid=10` frame 7, `gid=9` frame 9), lưu bản gốc `nop_bai/p1/goc/3.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `9–12`, phát hiện `gid=1` ở frame 9 chưa bật `truncated = có`; cập nhật `occlusion = 2` và `uncertain = có` cho `gid=4` theo góp ý của STT 2.
- **Phase 2 (tracking & `gid`):** Gộp 16 Track và 1 khối 1-frame (`gid=11` ở frame 6), bật `Occluded` cho `gid=3` (frame 7) và `gid=13` (frame 9), bật `Outside` đúng frame khi `gid=10` rời khung; hoàn thiện đầy đủ 18 dòng trong `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Quản lý sổ `SO_ID.csv` rõ ràng kèm mô tả màu áo/vị trí giúp cả nhóm nhận diện chính xác cùng một vật ở các frame gối, tránh hoàn toàn lỗi tráo ID giữa các người đi bộ đi sát nhau.
- Bật chế độ **Color by → Instance** giúp phát hiện tức thì nếu có Track bị đứt hoặc đổi màu bất thường.
