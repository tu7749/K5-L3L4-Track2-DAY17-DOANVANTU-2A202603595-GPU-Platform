# Stack GPU của S1

Nguồn thông số: [kết quả kiểm tra môi trường Colab](../../results/env.json).

```text
Tesla T4 (compute capability 7.5, sm_75, 15.360 MiB VRAM)
    → driver NVIDIA 580.82.07 trên Linux x86_64
    → CUDA 13.0 và cuDNN (mã phiên bản 92800)
    → PyTorch 2.14.1+cu130 trên Python 3.13.16
    → pipeline ResNet-18 của S1
```

PyTorch xác nhận `cuda_available: true` và profile baseline ghi thiết bị `cuda`. [Profile baseline](../../results/s1/profile_baseline_summary.json)

## Wheel CUDA cần driver mới hơn

Nếu driver thấp hơn mức tối thiểu mà CUDA runtime trong wheel yêu cầu, CUDA có thể báo `cudaErrorInsufficientDriver` khi khởi tạo. Lỗi nằm ở giao diện giữa CUDA runtime và driver NVIDIA. [Tài liệu tương thích CUDA](https://docs.nvidia.com/deploy/cuda-compatibility/minor-version-compatibility.html)

## Chạy image chỉ chứa mã GPU cho sm_90

Tesla T4 có compute capability 7.5. Nếu các kernel trong image chỉ có mã máy `sm_90` và không có mã tương thích với T4, CUDA sẽ không tìm được mã để chạy kernel trên thiết bị. Image cần chứa mã cho `sm_75` hoặc PTX mà driver có thể biên dịch cho T4. [Compute capability của GPU NVIDIA](https://developer.nvidia.com/cuda/gpus) · [Tương thích CUDA trên Turing](https://docs.nvidia.com/cuda/turing-compatibility-guide/)
