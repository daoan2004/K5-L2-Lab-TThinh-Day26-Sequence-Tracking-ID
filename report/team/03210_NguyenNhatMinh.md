# Báo cáo cá nhân — Nguyễn Nhật Minh-03210

## 1. Thông tin thành viên

- Họ tên: Nguyễn Nhật Minh
- MSSV: 03210
- Email: nguyennhatminh140@gmail.com
- STT trong nhóm: 1 (tệp `1.json`)
- Khúc phụ trách: frame 0–3
- Vai trò: Trưởng nhóm

## 2. Phần việc phụ trách

Tôi thiết lập repo nhóm, quản lý phân công trong `TEAM.md`, ghép kết quả hai phase bằng `tools/ghep.py` và chạy `tools/kiem_tra.py` cho từng phase với tham số `--so-nguoi 6`. Tôi trực tiếp gán cuboid 3D, tạo track và cấp `gid` cho các vật xuất hiện trong khúc đầu chuỗi (frame 0–3). Tôi cũng kiểm chéo khúc frame 3–6 của Nguyễn Minh Triết (STT 2), với frame 3 là điểm bàn giao giữa hai khúc.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh tại frame 0 và 12.** Tôi gán độc lập hai frame rồi đối chiếu với nhóm. Với xe thùng trắng (`gid=5`), LiDAR chủ yếu ghi được mặt sau. Nhóm thống nhất dùng lớp `Truck` và chiều dài 6,80 m. Nhóm cũng thống nhất bỏ qua xe đạp dựng bên lề phải vì không có người ngồi trên xe.
- **Phase 1 – Gán cuboid.** Tôi gán 63 cuboid trên bốn frame, lần lượt là 14, 15, 17 và 17 khối. Khúc này có ba ô tô đỗ lề trái, một xe tải trắng, một xe van bắt đầu được gán từ frame 1, một phụ nữ đi xe đạp và 11 người đi bộ.
- **Kiểm chéo và sửa lỗi.** Tại frame 3 của Triết, tôi phát hiện cuboid xe tải `gid=5` ngắn hơn chiều dài đã chốt trên 15%. Sang Phase 2, tôi phát hiện khối người đi bộ chỉ xuất hiện một frame trong khúc của Triết bị thiếu `gid=12`. Ở khúc của mình, tôi tiếp nhận góp ý của Nguyễn Hồ Bắc (STT 6) và bổ sung `truncated = có` cho chính người đi bộ này tại frame 3, khi người đó chạm mép phải ảnh.
- **Phase 2 – Tracking và bàn giao ID.** Tôi tạo 17 track trong khúc 0–3, cấp các `gid` từ 1 đến 3 và từ 5 đến 18, rồi bàn giao qua `SO_ID.csv`. Triết cấp `gid=4` cho xe đỗ phía xa khi xe xuất hiện ở frame 6. Sau khi tôi ghép sáu khúc, bản nhóm có 18 track. Theo biên bản tổng hợp của nhóm, số bất đồng tại các frame gối sau xử lý là 0.

## 4. Bằng chứng

- Bản gốc cá nhân: [Phase 1](../../nop_bai/p1/goc/1.json) và [Phase 2](../../nop_bai/p2/goc/1.json).
- Bản cá nhân sau sửa: [63 cuboid ở frame 0–3](../../nop_bai/p1/1.json) và [17 track đầu chuỗi](../../nop_bai/p2/1.json).
- Phân công, hiệu chỉnh và kiểm chéo: [TEAM.md](../../TEAM.md), [sổ quyết định](../../QUYET_DINH.md) và [biên bản kiểm chéo](../../KIEM_CHEO.md).
- Bàn giao và ghép chuỗi: [sổ ID](../../SO_ID.csv), [bản ghép Phase 1](../../nop_bai/p1/nhom.json), [bản ghép Phase 2](../../nop_bai/p2/nhom.json) và [báo cáo nhóm](group_report.md).

## 5. Tự đánh giá và bài học rút ra

Qua lần bàn giao ở frame 3, tôi học được cách dùng frame gối và kết quả của `tools/ghep.py` để rà lại cùng một vật ở hai khúc liền nhau. Trường hợp xe tải trắng cho thấy cần chốt kích thước ngay từ bước hiệu chỉnh khi LiDAR chỉ nhìn thấy một mặt của vật. Lần sau, trước khi ghép, tôi sẽ đối chiếu chiều dài cuboid với sổ quyết định và kiểm tra riêng trường `gid` của những vật chỉ xuất hiện một frame trong khúc nhận bàn giao.
