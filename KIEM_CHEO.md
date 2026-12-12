# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | STT 1 (Minh) → STT 2 (Triết) | 3 | Xe buýt/tải trắng (`gid=5`) | Chiều dài cuboid ở frame gối 3 ngắn hơn chuẩn chốt 6,80 m (>15%) | Có |
| Phase 1 | STT 2 (Triết) → STT 3 (Thịnh) | 6 | Xe đỗ xa lề trái (`gid=4`) | Chưa đánh dấu `uncertain = có` và `occlusion = 2` khi bị che một phần | Có |
| Phase 1 | STT 3 (Thịnh) → STT 4 (Thái An) | 9 | Xe xanh đậm lề trái (`gid=1`) | Chưa bật `truncated = có` khi đuôi xe chạm mép trái ảnh camera | Có |
| Phase 1 | STT 4 (Thái An) → STT 5 (Bình An) | 12 | Nữ đi xe đạp (`gid=7`) | Hướng mũi khối lệch ~18° so với hướng chuyển động ngược chiều | Có |
| Phase 1 | STT 5 (Bình An) → STT 6 (Bắc) | 17 | Xe Mercedes A-Class (`gid=2`) | Đáy khối hơi ăn xuống mặt đường do cao độ `z` tăng từ frame 15 | Có |
| Phase 1 | STT 6 (Bắc) → STT 1 (Minh) | 3 | Người đi bộ ngoài cùng phải (`gid=12`) | Chưa đặt `truncated = có` ở frame cuối trước khi rời khung ảnh | Có |
| Phase 2 | STT 1 (Minh) → STT 2 (Triết) | 3 | Người đi bộ `gid=12` (1 frame ở khúc 2) | Khối đơn 1-frame tại frame gối 3 bị quên điền `gid=12` trong `DETAILS` | Có |
| Phase 2 | STT 4 (Thái An) → STT 5 (Bình An) | 12–16 | Xe đỗ xa lề trái (`gid=4`) | Các frame bị van `gid=6` che hẳn chưa bật trạng thái `Occluded (Q)` | Có |
| Phase 2 | STT 5 (Bình An) → STT 6 (Bắc) | 17–20 | Xe SLK đen (`gid=3`) | Khung nội suy khi bị van `gid=6` che chưa bật `Occluded (Q)`, dễ gây hiểu nhầm vỡ Track | Có |
| Phase 2 | STT 6 (Bắc) → STT 1 (Minh) | 0–3 | Nhóm 3 người đi ngược chiều (`gid=14,15,16`) | Đã rà màu **Color by → Instance**, xác nhận không đổi màu hay tráo `gid` qua frame gối 3 | Có |
