# Thiết kế dịch vụ phân loại ảnh kiện hàng

> Bản nháp có AI hỗ trợ dựa trên số đo lab và các giả định trong design.yaml.

## 1. Ứng dụng và tải

Nhân viên kho chụp ảnh kiện hàng và nhận nhãn phân loại để tiếp tục thao tác. Kịch bản tăng từ 1 lên 100 điểm quét. Giờ cao điểm, mỗi điểm gửi một ảnh mỗi 10 giây, tương đương 10 request/giây. Tải trung bình giả định là 2 request/giây. Mục tiêu p95 đầu cuối là 200 ms để phản hồi trong lúc nhân viên còn ở trạm quét. Tải và SLO là giả định cần đối chiếu với dữ liệu ca làm thực tế. [Thông số thiết kế](design.yaml)

## 2. Nút thắt và bằng chứng

Tiền xử lý tốn CPU để giải mã, kiểm tra và resize ảnh. Tầng GPU gom ảnh, chạy ResNet-18 và trả nhãn. S1 đạt 2.130,83 ảnh/giây và p95 GPU 4,95 ms mỗi batch 32. Đây là benchmark chạy với dữ liệu sẵn có. Ở 10 request/giây, chỉ chờ đủ batch 32 có thể mất vài giây, vượt mục tiêu 200 ms. Tầng phục vụ cần gom batch theo thời hạn và phải đo lại throughput với batch nhỏ. Trong S2, p95 chờ là 2 giây với policy Queue và 113 giây với policy CPU trên cùng trace. Điều này minh họa giá trị của việc quan sát hàng đợi khi tải tăng. SLO của dịch vụ ảnh cần được kiểm chứng bằng thử tải riêng. [S1](../../results/s1.json) · [S2](../../results/s2.json)

## 3. Sizing

Mỗi ảnh đi qua cả hai tầng, nên tải đỉnh mỗi tầng là 10 request/giây. Dùng mức sử dụng mục tiêu 70%. Các số về dịch vụ và cold start pod trong bảng là giả định.

| Tầng | Năng lực/replica | Replica tối thiểu / đỉnh | Thời gian trung bình | In-flight ở đỉnh | Cold start pod | Request đến trong cold start |
|---|---:|---:|---:|---:|---:|---:|
| CPU | 12,5 request/s | 1 / 2 | 80 ms | 0,80 | 3 s | 30 |
| GPU | 40 request/s | 1 / 1 | 35 ms | 0,35 | 15 s | 150 |

Replica đỉnh tính theo `ceil(λ / (X × 0,7))`. In-flight là `λ × thời gian trung bình`. Số request đến trong cold start là `λ × T_cold` trước khi trừ phần mà replica đang Ready có thể phục vụ. Cold start 0,298 giây ở S1 đo từ lúc nạp trọng số đến batch đầu. Ước lượng 15 giây của pod GPU còn tính đến khởi động tiến trình và readiness trên node đã chạy. Cần thử tải theo nhịp mới và đo riêng thời gian pod chuyển Ready. [Sizing và bằng chứng](design.yaml)

## 4. Kiến trúc và autoscale

```mermaid
flowchart LR
    A[Camera tại kho] --> B[API và tiền xử lý CPU]
    B --> Q[Hàng đợi có giới hạn]
    Q --> C[Service và Deployment suy luận T4]
    C --> D[Nhãn phân loại trả về trạm quét]
```

Tầng CPU scale theo mức sử dụng CPU do phần việc chính là giải mã và resize. Hàng đợi nằm trước tầng GPU. Độ dài hàng đợi và tuổi request lâu nhất cho biết tầng suy luận có đang bị dồn việc. Chỉ mở rộng GPU khi tải thực vượt năng lực đã kiểm chứng và có GPU trống. Giữ một replica GPU ấm theo thiết kế. Giới hạn thời gian gom batch theo ngân sách của SLO và trả 429 khi không còn đủ chỗ hoặc thời gian xử lý.

## 5. Phân bổ GPU

Một replica dùng một T4 dành riêng để giảm cạnh tranh tài nguyên với tác vụ khác và dễ kiểm chứng latency. Thiết kế giả định nhóm vận hành có một GPU cho dịch vụ thường trực. Nếu dùng chung cụm, đặt quota GPU theo namespace và cấp quota Kueue cho các job batch của từng nhóm. Khi giới hạn chỉ có một GPU, khôi phục pod hoặc cập nhật model có thể tạo gián đoạn. Cần GPU dự phòng nếu yêu cầu phục vụ trong lúc thay pod.

## 6. Manifest

Deployment yêu cầu một GPU và Service nội bộ trỏ đến các pod có nhãn `app: parcel-inference`. Image mẫu phải được thay bằng image phục vụ thật. Endpoint `/readyz` cần báo sẵn sàng sau khi nạp trọng số lên GPU và chạy warm-up thành công. Các manifest là thiết kế đã qua checker YAML. [Deployment](manifests/inference-deployment.yaml) · [Service](manifests/inference-service.yaml)

## 7. Hỏng hóc

| Tình huống | Phát hiện | Phản ứng |
|---|---|---|
| Camera gửi ảnh hỏng hoặc sai định dạng | Tỷ lệ lỗi giải mã theo camera | Trả lỗi rõ ràng và yêu cầu chụp lại |
| Một ca quét dồn làm đầy hàng đợi | Độ dài hàng đợi và tuổi request lâu nhất | Trả 429 khi đầy và backoff ở trạm quét |
| Pod mới không nạp được checkpoint | Lỗi nạp trọng số và thời gian chưa Ready | Giữ pod mới ngoài Service và rollback image |

Nếu replica GPU duy nhất lỗi, Service có thể tạm thời không có endpoint Ready. Trạm quét cần hiển thị trạng thái chờ và thử lại có giới hạn. Vận hành cần theo dõi số endpoint Ready để phát hiện gián đoạn.

## 8. Chi phí và đánh đổi

Với một GPU chạy cả ngày và đơn giá giả định 0,50 USD/GPU-giờ, cả cấu hình tối thiểu và đỉnh trong thiết kế dùng 24 GPU-giờ/ngày, tức 12 USD/ngày. Ở tải trung bình 2 request/giây trong 24 giờ, hệ thống xử lý 172.800 request/ngày, tương đương khoảng 0,0694 USD mỗi 1.000 request cho riêng GPU. Chưa tính CPU, mạng, lưu trữ hoặc GPU dự phòng.

Nếu kho chỉ cần xử lý trong các ca đã biết, có thể tắt GPU ngoài ca và bật trước giờ mở. Chạy 16 giờ/ngày theo kịch bản này giảm tiền GPU còn 8 USD/ngày. Đổi lại, request ngoài ca cần chờ hoặc được xử lý thủ công. Cần tính lại chi phí mỗi 1.000 request theo lượng request thực tế trong 16 giờ.
