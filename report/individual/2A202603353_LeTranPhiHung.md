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
| Gốc | 39 | 5 | 0 | 16,7 |
| `best_config.json` | 6 | 6 | 0 | 7,8 |

- `score_thr` tăng từ 0.1 lên 0.5, với `min_points=0`.
- Tính lại leave-one-out từ `sweep.csv`. Cả ba lượt đều chọn `score_thr=0.5`, `min_points=0`. Chi phí trên frame giữ lại lần lượt là 2,3 điểm cho `s01f19`, 4,3 điểm cho `s04f36` và 1,2 điểm cho `s05f31`. Mỗi mức đều bằng chi phí thấp nhất trong lưới trên frame đó.
- Tôi chọn cấu hình này vì cả ba lượt đều cho cùng cấu hình và giảm chi phí so với cấu hình gốc trên từng frame.

## 3. Trước/sau (bước 8)

![So sánh trước và sau trên frame s01f19](../../d14_2A202603353/compare/s01f19.jpg)

- Chi phí sửa trên tập A giảm 8,9 điểm, từ 16,7 xuống 7,8 điểm (53,3%).
- Dự đoán đúng về hướng tăng ngưỡng. Mức 0.4 với `min_points=0` giảm chi phí còn 11,1 điểm, còn mức tốt nhất trong sweep là 0.5. So với cấu hình gốc, cấu hình được chọn giúp bớt 33 hộp cần xóa, thêm 1 hộp cần bổ sung và có 0 hộp cần sửa ở cả hai cấu hình.

## 4. Tập B

Đối chiếu `pred_B.json` với `ref_B.json` trên đủ 12 frame trong phạm vi 50 m, dùng cùng công thức với `scripts/pp_prelabel.py --gt`.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 29 | 42 | 4 | 52,7 |

- Thêm hộp bị sót tốn nhiều công nhất, chiếm 42 trên 52,7 điểm. Trong các lớp, `Car` tốn nhiều công nhất với 17 hộp cần thêm, 14 hộp cần xóa và 2 hộp cần sửa, tương đương 22,2 điểm.

## 5. Giới hạn

- Chỉ dùng ba frame tập A để chọn cấu hình, nên leave-one-out chưa đủ để kết luận ngưỡng 0.5 sẽ hiệu quả trên dữ liệu khác.
- Chi phí dùng trọng số cố định cho xóa, thêm và sửa. Các điểm này không đo thời gian thao tác thực tế trên CVAT.
