# Báo cáo cá nhân — Đinh Hữu Thái An-03283

## 1. Thông tin thành viên

- Họ tên: Đinh Hữu Thái An
- MSSV: 2A202603283
- Email: dinhhuuthaian9191@gmail.com
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 9–12
- Vai trò trong nhóm: QC

## 2. Phần việc phụ trách

- Điều phối quy trình kiểm chéo vòng tròn cho cả Phase 1 & Phase 2, theo dõi trạng thái sửa lỗi trong `KIEM_CHEO.md`.
- Gán cuboid 3D (Phase 1) và gộp Track + `gid` (Phase 2) cho khúc frame `9–12` (gối frame 9 với STT 3 và frame 12 với STT 5).
- Kiểm chéo khúc frame `12–17` của STT 5 (Đào Bình An).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 & 12 (đặc biệt frame 12 là frame gối cuối khúc của mình) để chốt chuẩn kích thước và vị trí của nữ đi xe đạp `gid=7` và xe van `gid=6`.
- **Phase 1 (cuboid):** Hoàn thành 52 cuboid trên 4 frame `9–12`, căn chỉnh cẩn thận các vật tiến gần mép ảnh (`gid=1`, `gid=8`, `gid=9`), lưu bản gốc `nop_bai/p1/goc/4.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `12–17`, phát hiện hướng mũi khối `gid=7` bị lệch tại frame gối 12 và thiếu `Occluded` cho `gid=4` ở frame 12–16; tiếp nhận góp ý của STT 3 để bổ sung `truncated = có` cho `gid=1` ở frame 9–12.
- **Phase 2 (tracking & `gid`):** Gộp 14 Track và 1 khối 1-frame (`gid=9` ở frame 9), bật `Occluded` cho `gid=4` (frame 11–12) và `gid=14` (frame 12), đặt `Outside` đúng thời điểm cho `gid=8` sau frame 11.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Quy trình kiểm chéo vòng tròn giúp phát hiện lỗi thuộc tính (`truncated`, `occlusion`) và lỗi hướng mà chính người gán dễ bỏ sót.
- Việc phân biệt rõ `Occluded (Q)` khi vật bị che hoàn toàn với thuộc tính `occlusion = 0/1/2` giúp giữ Track liền mạch khi ghép toàn chuỗi.
