# Thử nghiệm tối ưu S1

> Bản nháp có AI hỗ trợ, tổng hợp kết quả đo trên Colab Tesla T4.

## Baseline

Profile train ghi trung vị **6,20 ms chờ dữ liệu** và **17,13 ms cho truyền dữ liệu cộng tính toán** mỗi bước. Profile gộp truyền dữ liệu với tính toán, nên hai số này chỉ cho biết nhóm nào chiếm nhiều thời gian hơn. Lượt `change-me` có cùng hash pipeline với baseline và được xem là một lần chạy lặp. [Profile](../../results/s1/profile_baseline_summary.json) · [Baseline](../../results/s1/bench_baseline.json) · [Lượt lặp](../../results/s1/bench_change-me.json)

| Lượt | Train (ảnh/s) | Inference (ảnh/s) | p95 mỗi batch (ms) | Cold start (s) | Agreement |
|---|---:|---:|---:|---:|---:|
| Baseline | 721,7 | 1.817,8 | 3,98 | 0,199 | 100% |
| [workers-1](../../results/s1/bench_workers-1.json) | 800,2 | 1.692,6 | 5,78 | 0,248 | 100% |
| [infer-batch-32](../../results/s1/bench_infer-batch-32.json) | 818,7 | 2.130,8 | 4,95 | 0,298 | 100% |
| [infer-fp16](../../results/s1/bench_infer-fp16.json) | 828,5 | 1.819,8 | 4,47 | 0,452 | 100% |

## Từng thay đổi

- **`workers-1`.** Thử tăng `NUM_WORKERS` từ 0 lên 1 vì profile có thời gian chờ dữ liệu đáng kể. Train tăng 10,9%, inference giảm 6,9% và p95 batch tăng. Chi phí phối hợp giữa các process có thể bù mất phần lợi ở inference. Cần profile riêng để xác nhận cơ chế.
- **`infer-batch-32`.** Đưa worker về 0 và tăng riêng batch inference từ 16 lên 32. Throughput tăng 17,2% và p95 mỗi batch tăng 24,4%. Batch lớn tận dụng thêm năng lực xử lý của GPU trong mỗi lần gọi, đồng thời một batch mất nhiều thời gian hơn.
- **`infer-fp16`.** Đưa batch về 16 và bật FP16 autocast trong forward inference để thử giảm thời gian tính. Throughput chỉ tăng khoảng 0,1% so với baseline, trong khi p95 và cold start tăng. Chi phí autocast và chuẩn bị đầu vào vẫn có thể chiếm tỷ trọng đáng kể ở batch nhỏ. Số đo hiện có chưa cô lập các chi phí đó, và chênh lệch throughput nhỏ hơn mức chênh giữa hai lượt baseline cùng mã.

## Lượt export

`infer-batch-32` được chọn vì có throughput inference cao nhất và agreement 100%. Loss cuối trung bình của lượt này là 1,9266, so với 1,9185 ở baseline. Chênh lệch throughput train giữa các lượt chỉ sửa inference được xem là biến động giữa lượt chạy, vì cấu hình train không đổi. Cold start 0,298 giây gồm nạp trọng số, chuẩn bị mô hình và batch đầu tiên theo benchmark. [Bản export](../../results/s1.json)
