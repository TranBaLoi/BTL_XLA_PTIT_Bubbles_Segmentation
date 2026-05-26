# Bubbles_Segmentation

## Mô tả

Bubbles_Segmentation là một dự án để phát hiện và phân đoạn "bong bóng" trong ảnh (microscopy / imaging). Dự án cung cấp pipeline để huấn luyện, suy luận (inference) và đánh giá mô hình phân đoạn, tận dụng các kiến trúc như StarDist / U-Net và các script tiện ích sẵn có trong repository.

## Tính năng chính
- Huấn luyện mô hình phân đoạn trên bộ dữ liệu bong bóng.
- Suy luận trên thư mục ảnh (batch inference).
- Lưu/nạp mô hình đã huấn luyện (weights).
- Đánh giá kết quả phân đoạn (các metric có thể tuỳ chỉnh).

## Yêu cầu
- Python 3.8+
- GPU (tùy chọn, giúp huấn luyện nhanh hơn)
- Cài đặt các phụ thuộc: tham khảo `Implement-StarDist-main/requirements.txt` hoặc file `requirements.txt` tương ứng

## Cài đặt nhanh
1. Tạo môi trường ảo và kích hoạt:

```powershell
python -m venv venv
venv\Scripts\activate
```

2. Cài đặt phụ thuộc:

```powershell
pip install -r Implement-StarDist-main/requirements.txt
```

## Cấu trúc chính của repository (tóm tắt)
- `Implement-StarDist-main/`: scripts chính (ví dụ: `train.py`, `predict_test_folder.py`, `evaluate.py`, `models.py`, ...)
- `stardist_bubble/`, `models_v2/`: chứa cấu hình (`config.json`, `thresholds.json`) và weights (`weights_best.h5`, `weights_last.h5`)
- `CodeRepo/`: notebook demo và utilities (ví dụ `Prediction_demo.ipynb`, các hàm tiện ích)
- `frames/`, `Test/`: ví dụ dữ liệu đầu vào / ground-truth

## Ví dụ sử dụng

- Huấn luyện (ví dụ):

```powershell
cd Implement-StarDist-main
python train.py --config config.json --save-dir ../trained_models
```

- Suy luận trên thư mục ảnh (ví dụ):

```powershell
python predict_test_folder.py --weights ../models_v2/weights_best.h5 --input_folder ../frames --output_folder ../results
```

- Đánh giá (ví dụ):

```powershell
python evaluate.py --predictions results/ --ground_truth Test/
```

Lưu ý: tham số dòng lệnh cụ thể có thể khác tuỳ script; xem help `--help` của từng script để biết chi tiết.

## Mô hình có sẵn
- Tham khảo các weights đã lưu trong `models_v2/` và `stardist_bubble/` (ví dụ: `weights_best.h5`).

## Ghi chú
- Kiểm tra `config.json` và `thresholds.json` trong thư mục model để điều chỉnh tham số tiền xử lý, kích thước ảnh, ngưỡng phân đoạn.
- Ảnh đầu vào nên ở định dạng PNG/TIFF/JPEG; tuỳ script có yêu cầu chuẩn hóa cường độ.

## Kết quả
![Kết quả](KetQua.png)
