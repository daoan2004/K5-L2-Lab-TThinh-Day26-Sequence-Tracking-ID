# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: NhomTThinh
- Số thành viên: 6
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Ngay đầu buổi, nhóm đã phân 6 vai trò và chia chuỗi 25 frame (`0–24`) thành 6 khúc gối nhau 1 frame (`0–3`, `3–6`, `6–9`, `9–12`, `12–17`, `17–24`). Ở bước hiệu chỉnh (phút 20–40), cả 6 thành viên gán độc lập **frame 0** và **frame 12**, sau đó đặt kết quả cạnh nhau để đối chiếu số vật, tên lớp, kích thước và hướng.

Nhóm phát hiện 6 điểm khác biệt ban đầu (chủ yếu ở cách phân loại xe thùng trắng giữa đường, ước lượng chiều dài xe chỉ thấy mặt sau, loại trừ xe đạp dựng không người, ngưỡng 40 m cho xe van xanh lam ở frame 0–1, và độ dốc cao độ `z` tăng từ frame 15). Toàn bộ 6 quy ước đã được biểu quyết thống nhất và ghi nhận trong [QUYET_DINH.md](../../QUYET_DINH.md) trước khi tách ra làm Phase 1.

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng sai lệch ghi nhận qua kiểm chéo và `tools/ghep.py` ở lần rà soát đầu tiên so với bản ghép cuối cùng:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 6 | 0 | Lệch kích thước >15% ở vật chỉ thấy mặt sau (`gid=5`), lệch hướng ở frame gối (`gid=7`), thiếu `truncated` ở mép ảnh |
| Phase 2 (`khac_biet_p2.csv`) | 4 | 0 | Quên điền `gid` cho khối 1-frame tại frame gối (`gid=12`), thiếu đánh dấu `Occluded (Q)` khi xe bị van che khuất |

Kết quả bản ghép cuối cùng:
- **Phase 1 (`nop_bai/p1/nhom.json`):** 285 cuboid 3D trên 25 frame, 0 bất đồng tại các frame gối (`3, 6, 9, 12, 17`).
- **Phase 2 (`nop_bai/p2/nhom.json`):** 18 Track thống nhất (`gid` từ `1` đến `18`), khớp 100% với [SO_ID.csv](../../SO_ID.csv), không vỡ Track hay tráo ID khi kiểm tra bằng chế độ **Color by → Instance**.

## 4. Ba ca khó nhất

1. **Xe buýt/tải thùng trắng chạy giữa đường (`gid=5`, frame `0–24`):** Vì xe chạy cùng chiều ngay phía trước xe ghi hình, LiDAR chỉ thu được mặt phẳng phía sau (~500 điểm/frame) mà không thấy mặt hông hay đầu xe. Một số thành viên ban đầu vẽ khối dẹt theo đám điểm hoặc phân nhầm sang `Van`. Nhóm đo bề rộng (~2,50 m) và chiều cao (~2,75 m), thống nhất gán lớp `Truck` và giữ nguyên kích thước thật `6,80 × 2,50 × 2,75 m` xuyên suốt 25 frame.
2. **Xe Mercedes SLK đen (`gid=3`, frame `17–20`) và xe đỗ phía xa (`gid=4`, frame `11–16`) bị xe van ngược chiều (`gid=6`) che khuất hoàn toàn:** Ở các frame bị che, đám điểm LiDAR giảm xuống dưới 10 điểm. Nhóm thống nhất ở Phase 1 không vẽ khối ma, còn ở Phase 2 giữ nguyên 1 Track và 1 `gid` duy nhất, bật trạng thái `Occluded (Q)` trên các frame nội suy để không bị vỡ Track khi xe hiện lại ở frame 21–24.
3. **Biến thiên cao độ mặt đường (`z`) từ frame 15 đến frame 24:** Từ frame 0–14 mặt đường nằm quanh `z ≈ -1,75 m`, nhưng từ frame 15–24 cao độ điểm mặt đường tăng dần lên đến `+0,44 m`. Nếu giữ cao độ cũ, các khối ở khúc 5 và khúc 6 bị chìm xuống đất. Nhóm đã kiểm tra mặt chiếu cạnh (Side/Front) theo từng frame và căn đáy từng cuboid theo cao độ mặt đường cục bộ của đúng frame đó.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 6 tệp báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md`. Tất cả 6 thành viên đều hoàn thành đủ bản gốc cá nhân (`nop_bai/p1/goc/1..6.json`, `nop_bai/p2/goc/1..6.json`), tham gia kiểm chéo vòng tròn và sửa dứt điểm lỗi tại các frame gối.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Bổ sung quy ước rõ hơn về **kích thước mặc định cho vật chỉ nhìn thấy 1 mặt** (như mặt sau của `Truck`/xe buýt) ngay từ đầu để giảm lệch kích thước >15% ở các frame gối.
- Nhắc trước hiện tượng **cao độ mặt đường `z` thay đổi giữa chuỗi** để các thành viên phụ trách khúc cuối chủ động kiểm tra hình chiếu cạnh ở mọi frame.
- Trong Phase 2, lập checklist riêng cho **các vật chỉ xuất hiện 1 frame tại frame gối** (vốn không Merge thành Track được trên CVAT) để không bỏ sót thuộc tính `gid`.
