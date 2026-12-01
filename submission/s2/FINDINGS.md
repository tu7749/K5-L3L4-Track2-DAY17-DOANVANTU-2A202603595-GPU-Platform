# Phân tích S2

> Bản nháp có AI hỗ trợ, phân tích các số đo đã lưu trên Mac.

## Dự đoán và matrix

File dự đoán được commit trước matrix với 8 worker. Chín dự đoán và phần lý do còn để mặc định, vì vậy không có dự đoán định lượng để đối chiếu. Matrix có đủ 12 ô. Bảng lấy thời gian tuần tự chia cho thời gian của từng chế độ. [Dự đoán đã lưu](predictions.yaml) · [Kết quả matrix](../../results/s2/matrix.json)

| Workload | Threads | Processes | Async |
|---|---:|---:|---:|
| W1 tính chi phí tuyến đường | 1,08× | 3,08× | 1,04× |
| W2 tính SHA-256 | 5,47× | 2,88× | 1,00× |
| W3 gọi dịch vụ cục bộ | 7,79× | 6,53× | 7,74× |

- **W1.** Vòng lặp Python thuần bị giới hạn bởi GIL trong một process. Process riêng có GIL riêng và chạy song song. Coroutine gọi hàm CPU đồng bộ nên event loop gần như chạy tuần tự.
- **W2.** Các lần băm khối lớn có thể nhả GIL, cho phép nhiều thread băm đồng thời. Process cũng chạy song song nhưng trả thêm chi phí khởi động bằng spawn. Async vẫn gọi hàm băm đồng bộ trên event loop.
- **W3.** Threads và async chồng thời gian chờ socket. Process pool cũng làm được nhưng có chi phí khởi động và điều phối lớn hơn trong lượt đo này.

## Scaling W1

| Process | Thời gian (s) | Speed-up so với 1 process |
|---:|---:|---:|
| 1 | 1,9991 | 1,00× |
| 2 | 1,0328 | 1,94× |
| 4 | 0,5797 | 3,45× |
| 8 | 0,4880 | 4,10× |

Dùng `S(n) = T(1) / T(n)` và fit bình phương tối thiểu trên speed-up với `S(n) = 1 / (s + (1 − s) / n)` cho `s ≈ 0,122`. Đây là phần thời gian hiệu dụng không được tăng tốc theo mô hình, có thể bao gồm cả chi phí tạo process và điều phối. Ở 8 process, hiệu suất khoảng 51%, nên tốc độ tăng đã chậm lại. [Scaling W1](../../results/s2/scale_w1_processes.json)

## Sharding và autoscale

Dùng toàn bộ mã kiện và BLAKE2b để phân tải ổn định qua các process. Kết quả là 6.000 kiện xử lý đúng một lần, 0 trùng, 0 mất và imbalance 1,03×. [Kết quả shard](../../results/s2/shard.json)

Hai policy dùng cùng seed 1886 và cold start 0,298 giây từ S1. Chi phí mô phỏng bằng worker-giây cộng 0,2 lần tổng giây chờ vượt SLO 2 giây. [Policy CPU](../../results/s2/autoscale_cpu_sim.json) · [Policy Queue](../../results/s2/autoscale_queue_sim.json)

| Chỉ số | CPU | Queue |
|---|---:|---:|
| p95 thời gian chờ | 113 s | 2 s |
| Worker-giây | 198 | 300 |
| Tỷ lệ chờ quá SLO | 93,00% | 4,05% |
| Chi phí mô phỏng | 17.203,0 | 314,6 |

Policy CPU giữ một worker vì mô hình IO-bound dùng ít CPU ngay cả khi hàng đợi dài. Policy Queue tăng worker khi số tác vụ chờ tăng, tính cả worker đang khởi động và giữ worker thêm 10 giây sau khi hàng đợi trống. Cách này tốn thêm 102 worker-giây nhưng giảm mạnh phần chi phí chờ quá SLO trong trace đã đo.
