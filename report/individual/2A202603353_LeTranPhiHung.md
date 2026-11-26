# Báo cáo Day 14 — Lê Trần Phi Hùng — 2A202603353

- Mã học viên dùng với `--student`: `2A202603353`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tôi dự đoán tăng `score_thr` từ 0.1 lên 0.4 sẽ giảm công sửa nhiều nhất.
- Ở frame `s01f19`, ảnh BEV và các góc camera cho thấy nhiều hộp dự đoán dọc mép đường, kể cả trên dải cây. Đối chiếu với nhãn tham chiếu trong bán kính 50 m, cấu hình gốc có 39 hộp cần xóa, 5 hộp cần thêm và 0 hộp cần sửa trên ba frame, tổng chi phí 16,7 điểm. Nhiều hộp thừa có điểm tin cậy dưới 0.4, nên tôi dự đoán tăng ngưỡng sẽ giảm số lần xóa. Một hộp khớp nhãn cũng có điểm dưới 0.4. Vì thêm một hộp tốn 1 điểm và xóa một hộp tốn 0,3 điểm, cần loại ít nhất bốn hộp thừa để bù cho mỗi hộp đúng bị lọc.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603353/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603353/frames_B.txt --config d14_2A202603353/best_config.json --gt d14_2A202603353/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
