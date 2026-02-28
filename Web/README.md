# Hệ thống Hỗ trợ Lái xe Thông minh

Hệ thống hỗ trợ lái xe thông minh với các tính năng:
- Giám sát tài xế
- Cảnh báo biển báo giao thông
- Phân tích lưu lượng giao thông
- Cảnh báo va chạm và lệch làn
- Điều khiển bằng cử chỉ tay

## Cài đặt

1. Cài đặt Python 3.8 hoặc cao hơn
2. Cài đặt các thư viện cần thiết:
```bash
pip install -r requirements.txt
```

3. Tải model YOLO:
```bash
mkdir weights
cd weights
wget https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt
```

## Cấu trúc thư mục

```
py/Web/
├── app.py              # File chính chạy ứng dụng
├── dan.py             # Module xử lý giám sát lái xe
├── hand_control.py    # Module xử lý điều khiển bằng tay
├── requirements.txt   # Danh sách thư viện cần thiết
├── templates/         # Thư mục chứa các file HTML
│   ├── trang_chu.html
│   ├── lai_xe.html
│   └── hands.html
└── static/           # Thư mục chứa tài nguyên tĩnh
    ├── images/
    └── audio/
```

## Chạy ứng dụng

1. Khởi động ứng dụng:
```bash
python app.py
```

2. Mở trình duyệt và truy cập:
- Trang chủ: http://127.0.0.1:5001/
- Trang lái xe: http://127.0.0.1:5001/lai_xe
- Trang điều khiển bằng tay: http://127.0.0.1:5001/hands

**Lưu ý:** Cổng mặc định là 5001. Nếu cổng này bị chiếm, bạn có thể thay đổi biến `PORT` trong file Python tương ứng.

## Tính năng

### Giám sát tài xế
- Phát hiện buồn ngủ
- Phát hiện ngáp
- Phát hiện sử dụng điện thoại
- Kiểm tra dây an toàn
- Giám sát tay lái

### Cảnh báo biển báo
- Nhận diện biển báo giao thông
- Cảnh báo tốc độ
- Cảnh báo cấm rẽ

### Phân tích lưu lượng
- Đếm phương tiện
- Phân loại xe
- Cảnh báo kẹt xe

### Cảnh báo va chạm
- Phát hiện khoảng cách
- Cảnh báo va chạm
- Cảnh báo lệch làn

### Điều khiển bằng tay
- Điều khiển âm thanh
- Điều khiển ứng dụng
- Điều khiển camera 