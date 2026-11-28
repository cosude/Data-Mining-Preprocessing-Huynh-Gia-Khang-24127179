# Đồ án Khai thác dữ liệu và ứng dụng: Tiền xử lý dữ liệu - Huỳnh Gia Khang - 24127179

Trang này giới thiệu tổng quan mục tiêu, hai tập dữ liệu nghiên cứu, quy trình thực hiện và cấu trúc các phần trong đồ án.

## 1. Mục tiêu đồ án

Đồ án thực hiện quy trình khám phá dữ liệu - EDA và tiền xử lý - Preprocessing trên hai loại dữ liệu phổ biến, gồm:

1. **Dữ liệu dạng bảng:** *Credit Risk Dataset*.
2. **Dữ liệu hình ảnh (Image Data):** *New Plant Diseases Dataset*.

Mỗi bước tiền xử lý sẽ được trình bày theo các phần gồm: cơ sở lý thuyết (công thức toán, nếu có), mã nguồn, thực nghiệm so sánh các phương pháp, kết luận và quyết định xử lý.

## 2. Thông tin các tập dữ liệu

| Đặc điểm | Credit Risk Dataset (Tabular) | New Plant Diseases Dataset (Image) |
| :--- | :--- | :--- |
| **Nguồn** | [Credit Risk](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) | [New Plant Diseases](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset) |
| **Độ lớn** | $32{,}581$ bản ghi, $12$ thuộc tính | $70{,}295$ ảnh màu, $38$ lớp cây bệnh hoặc bình thường |
| **Thuộc tính nhãn** | `loan_status`: $0$ - không vỡ nợ, $1$ - vỡ nợ | Thể hiện ở tên tệp thư mục |

## 3. Quy trình thực hiện

### Phần A: Dữ liệu dạng bảng - *Credit Risk Dataset*
**1. Tải tập dữ liệu Credit Risk**
**2. Khám phá dữ liệu - EDA:** Kiểm định phân phối, phân tích tương quan đa biến và phân tích, xác định cơ chế của dữ liệu thiếu.
**3. Tiền xử lý - Preprocessing:** Xử lý các cặp thuộc tính đa cộng tuyến mạnh, xử lý dữ liệu thiếu, phát hiện và xử lý ngoại lai, chuẩn hóa dữ liệu, mã hóa thuộc tính phân loại, giảm chiều dữ liệu, phát hiện và xử lý mất cân bằng lớp.
**4. Lưu dữ liệu đã được xử lý**

### Phần B: Dữ liệu hình ảnh - *New Plant Diseases Dataset*
**1. Tải tập dữ liệu New Plant Diseases**
**2. Khám phá dữ liệu - EDA:** Phân tích phân phối giá trị pixel, phát hiện mất cân bằng lớp, phát hiện ảnh trùng/gần trùng, phân tích độ sáng/tương phản.
**3. Tiền xử lý - Preprocessing:** Loại bỏ ảnh trùng/gần trùng, giảm kích thước ảnh, chuyển đổi không gian màu, chuẩn hóa, tăng cường dữ liệu, phân tích PCA, phát hiện cạnh.
**4. Lưu dữ liệu đã được xử lý**

## 4. Cấu trúc tài liệu
- **Chương 1 – 2:** Khám phá và tiền xử lý cho dữ liệu dạng bảng (*Credit Risk Dataset*).
- **Chương 3 - 4:** Khám phá và tiền xử lý kèm Ablation Studies cho dữ liệu hình ảnh (*New Plant Diseases Dataset*).