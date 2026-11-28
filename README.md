# Đồ án Khai thác dữ liệu và ứng dụng: Tiền xử lý dữ liệu - Huỳnh Gia Khang - 24127179

**Jupyter Book (GitHub Pages):** [https://cosude.github.io/Data-Mining-Preprocessing-Huynh-Gia-Khang-24127179/](https://cosude.github.io/Data-Mining-Preprocessing-Huynh-Gia-Khang-24127179/)

## 1. Thông tin sinh viên

- **Họ và tên:** Huỳnh Gia Khang
- **MSSV:** 24127179
- **Môn học:** Khai thác dữ liệu và ứng dụng

## 2. Tổng quan đồ án

Đồ án thực hiện quy trình khám phá dữ liệu - EDA và tiền xử lý - Preprocessing trên hai loại dữ liệu phổ biến, gồm:

1. **Dữ liệu dạng bảng:** *Credit Risk Dataset*.
2. **Dữ liệu hình ảnh (Image Data):** *New Plant Diseases Dataset*.

Mỗi bước tiền xử lý sẽ được trình bày theo các phần gồm: cơ sở lý thuyết (công thức toán, nếu có), mã nguồn, thực nghiệm so sánh các phương pháp, kết luận và quyết định xử lý.

## 3. Mô tả và liên kết dữ liệu

Dữ liệu thô có dung lượng lớn nên không lưu trong repository. Mã tải và giải nén tự động từ Kaggle được tích hợp trực tiếp ở đầu các notebook EDA.

| Đặc điểm | Credit Risk Dataset (Tabular) | New Plant Diseases Dataset (Image) |
| :--- | :--- | :--- |
| **Nguồn** | [Credit Risk](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) | [New Plant Diseases](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset) |
| **Độ lớn** | $32{,}581$ bản ghi, $12$ thuộc tính | $70{,}295$ ảnh màu, $38$ lớp cây bệnh hoặc bình thường |
| **Thuộc tính nhãn** | `loan_status`: $0$ - không vỡ nợ, $1$ - vỡ nợ | Thể hiện ở tên thư mục |

## 4. Cấu trúc repository

```text
Data-Mining-Preprocessing-Huynh-Gia-Khang-24127179
├── README.md
├── requirements.txt
├── .gitignore
├── book/
│   ├── _config.yml
│   ├── _toc.yml
│   ├── index.md                              # Trang mở đầu giới thiệu đồ án
│   ├── chap01_tabular_EDA.ipynb              # Chương 1: EDA dữ liệu bảng (Credit Risk)
│   ├── chap02_tabular_preprocessing.ipynb    # Chương 2: Tiền xử lý dữ liệu bảng
│   ├── chap03_image_EDA.ipynb                # Chương 3: EDA dữ liệu ảnh (New Plant Diseases)
│   ├── chap04_image_preprocessing.ipynb      # Chương 4: Tiền xử lý dữ liệu ảnh
│   └── conclusion.md                         # Tổng kết kết quả thực nghiệm
└── data/                                     
    ├── raw/                                  # Dữ liệu gốc tải từ Kaggle
    ├── interim/                              # Dữ liệu trung gian
    └── processed/                            # Dữ liệu sau tiền xử lý
```

## 5. Hướng dẫn cài đặt và build Jupyter Book

### Bước 1: Tạo môi trường ảo và cài đặt thư viện

```bash
git clone https://github.com/cosude/Data-Mining-Preprocessing-Huynh-Gia-Khang-24127179
cd Data-Mining-Preprocessing-Huynh-Gia-Khang-24127179

python -m venv venv
```
Nếu sử dụng Window Powershell
```bash
.\venv\Scripts\activate
```
Nếu sử dụng MacOS hoặc Linux
```bash
source venv/bin/activate
```
Tải thư viện
```bash
pip install -r requirements.txt
```

### Bước 2: Cấu hình Kaggle API để tải dữ liệu

1. Tải tệp `kaggle.json` từ trang tài khoản Kaggle: Settings $\rightarrow$ API $\rightarrow$ Create New Token.
2. Đặt tệp tại `~/.kaggle/kaggle.json` (hoặc `C:\Users\<Username>\.kaggle\kaggle.json` trên Windows).
3. Chạy lần lượt các notebook trong thư mục `book/` theo thứ tự từ `chap01` đến `chap04`.

### Bước 3: Build cuốn sách tĩnh

```bash
jupyter-book build book/
```

Kết quả HTML được xuất tại `book/_build/html/index.html`.

### Bước 4: Xuất bản lên GitHub Pages

```bash
ghp-import -n -p -f book/_build/html
```