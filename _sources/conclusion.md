# Tổng kết

Trang này tổng hợp ngắn gọn các phát hiện chính và kết quả thực nghiệm qua từng chương của đồ án trên hai tập dữ liệu *Credit Risk Dataset* và *New Plant Diseases Dataset*.

## Chương 1: Khám phá Dữ liệu Bảng - *Credit Risk Dataset*

Tập dữ liệu gồm $32{,}581$ bản ghi và $12$ thuộc tính. Trong số $12$ thuộc tính, có $7$ thuộc tính số và $5$ thuộc tính phân loại bao gồm cả thuộc tính nhãn `loan_status`. Thuộc tính mất dữ liệu nhiều nhất là `loan_int_rate` với gần $10\%$ bản ghi thiếu. Như vậy tập dữ liệu đáp ứng đầy đủ các yêu cầu của đồ án liên quan tới độ lớn và cấu trúc.

Ngoài ra trong $5$ thuộc tính phân loại, có $2$ thuộc tính nhị phân, $1$ thuộc tinh thứ tự và $1$ thuộc tính định danh.

Kiểm định phân phối bằng Spearman và D'Agostino-Pearson với mức ý nghĩa $\alpha=0.05$ cho kết luận không có thuộc tính *số* nào tuân theo phân phối chuẩn. Kết quả này là cơ sở để đánh giá các phương pháp chuẩn hóa ở chương tiếp theo.

Kết quả phân tích tương quan đa biến cho thấy tập dữ liệu có ít cặp đa cộng tuyến mạnh, chỉ có `person_age` – `cb_person_cred_hist_length` đạt ngưỡng $|r| \ge 0.8$. Một trong hai thuộc tính sẽ được loại bỏ ở chương tiếp theo.

Kết quả phân tích dữ liệu thiếu cho thấy chỉ có $2$ thuộc tính bị thiếu dữ liệu - `loan_int_rate` ($9.56\%$) và `person_emp_length` ($2.75\%$). Cặp thuộc tính này có các giá trị thiếu độc lập với $r \approx 0$. Ngoài ra, kiểm định Little's MCAR cho kết luận dữ liệu thiếu không hoàn toàn do ngẫu nhiên. Hơn nữa, khi phân tích riêng từng thuộc tính cho thấy các dữ liệu thiếu của `person_emp_length` mang cơ chế MAR, trong khi `loan_int_rate` không tương quan với thuộc tính còn lại nào. Chiến lược điền khuyết hai thuộc tính này sẽ được lựa chọn ở chương tiếp theo.

## Chương 2: Tiền xử lý Dữ liệu Bảng - *Credit Risk Dataset*

Để xử lý cặp thuộc tính tương quan mạnh, `person_age` và `cb_person_cred_hist_length` được phân tích tương quan với thuộc tính nhãn `loan_status`. Do tương quan của `person_age` lớn hơn, thuộc tính `cb_person_cred_hist_length` đã bị loại bỏ. Như vậy, bộ dữ liệu còn $11$ thuộc tính gồm $6$ thuộc tính số và $5$ thuộc tính phân loại.

Kết quả so sánh các chiến lược điền khuyết Mean, Median, Mode, k-NN và MICE cho thấy MICE hiệu quả nhất với RMSE thấp nhất trên cả hai thuộc tính bị thiếu dữ liệu là `person_emp_length` và `loan_int_rate`.

Kết quả so sánh các chiến lược xử lý ngoại lai IQR, Z-score, Isolation Forest, LOF và DBSCAN cho thấy Isolation Forest hiệu quả nhất khi loại $325$ bản ghi và không làm thay đổi phân phối theo kiểm định KS.

Kết quả so sánh các phương pháp chuẩn hóa gồm Z-score, Min-Max, Robust, QT Uniform và Normal bằng kiểm định Levene và violin plot cho thấy Quantile Transformer (Uniform) tốt nhất để loại bỏ ảnh hưởng do phân phối lệch phải mạnh của các thuộc tính như `person_income` và `person_age`, đồng thời giảm mạnh chênh lệch phương sai giữa các thuộc tính.

Các phương pháp mã hóa biến phân loại được đánh giá bằng VIF kèm với phân loại ở Chương 1 cho kết quả như sau: dùng One-Hot cho `person_home_ownership` và `loan_intent`; Ordinal $A \to 1 \dots G \to 7$ cho `loan_grade`; nhị phân $0/1$ cho `cb_person_default_on_file`. Kết quả mã hóa thu được $16$ đặc trưng.

Kết quả so sánh các phương pháp giảm chiều dữ liệu cho quyết định giữ lại toàn bộ $16/16$ đặc trưng.

Credit Risk có tỷ lệ lớp là $78.36\% / 21.64\%$, tương đối mất cân bằng. Để xử lý, áp dụng resampling **chỉ trên tập huấn luyện** (tập kiểm tra giữ nguyên phân phối gốc). AUC-ROC gần như không đổi ($0.9237$–$0.9272$): **Baseline** đạt F1-Macro cao nhất ($0.8828$, Precision $0.9709$, Recall $0.6934$), trong khi các kỹ thuật resampling dịch chuyển đánh đổi sang ưu tiên Recall (**SMOTE** giữ F1-Macro tốt nhất trong nhóm resampling và tăng Recall $+0.037$; **ADASYN** đạt Recall cao nhất $0.7944$).

Tập dữ liệu sau khi được xử lý còn lại $32{,}256$ bản ghi và $16$ đặc trưng + nhãn `loan_status`.

## Chương 3: Khám phá Dữ liệu Hình ảnh - *New Plant Diseases Dataset*

Tập dữ liệu gồm $70{,}295$ ảnh màu có kích thước $256 \times 256$ thuộc $38$ lớp bệnh lá cây hoặc bình thường. Như vậy tập dữ liệu đáp ứng đầy đủ các yêu cầu của đồ án liên quan tới độ lớn và cấu trúc.

Phân phối giá trị pixel trên kênh màu Đỏ Lục Lam của mẫu con $500$ ảnh cho thấy cả $3$ kênh đều có phân phối không chuẩn. Các kênh có phân phối tương đối khác nhau, kênh Lục tập trung cao và hẹp ở $100$–$170$, kênh Lam cao ở vùng tối $0$–$80$, kênh Đỏ nhỉnh hơn ở vùng sáng $170$–$225$. Ngoài ra còn có các đỉnh bão hòa tại biên $0$ và $255$. Đây là cơ sở để so sánh chuẩn hóa Z-score theo từng kênh với Z-score toàn cục ở chương tiếp theo.

Lớp có nhiều mẫu nhất là `Soybean___healthy` với $2{,}022$ ảnh trong khi `Corn_(maize)___Cercospora_leaf_spot Gray_leaf_spot` có ít ảnh nhất - $1{,}642$. Như vậy tỉ lệ mất cân bằng lớp là $1.23\times << 3.0\times$, chứng tỏ dữ liệu không bị mất cân bằng và không cần áp dụng resampling.

Kết quả phát hiện ảnh trùng/gần trùng bằng pHash cho thấy có $380$ ảnh trùng với khoảng cách Hamming $\leq 3$, chiếm chỉ $0.54\%$ số ảnh. Kết quả trực quan cho thấy Hamming $=2$ xuất hiện trùng lặp giả và Hamming $=1$ không có trường hợp nào nên quyết định chỉ loại các ảnh trùng hoàn toàn, gồm $110$ ảnh, chiếm $0.16\%$. Các ảnh này sẽ được lưu đường dẫn tạm và thực hiện loại trùng ở chương tiếp theo.

Kết quả phân tích độ sáng và độ tương phản cho thấy các lớp có độ sáng chủ yếu trong khoảng $100$–$150$, độ tương phản $28$–$63$, nhưng có sự khác biệt đáng kể giữa các lớp (ngay trên cùng một loài cây nhưng nhau tới $\sim 60$ đơn vị) . Ngoài ra một số ảnh ngoại lai gần trắng/đen cũng được phát hiện ở một số lớp.

## Chương 4: Tiền xử lý Dữ liệu Hình ảnh - *New Plant Diseases Dataset*

Các ảnh trùng được phát hiện ở Chương 3 được loại bỏ. Như vậy, tập dữ liệu còn lại $70{,}185$ ảnh trên $38$ lớp với độ mất cân bằng không đổi. Các thực nghiệm Ablation Study được thực hiện trên tập huấn luyện, chiếm $80\%$ số ảnh.

Kết quả so sánh các kích thước ảnh cho thấy SSIM và PSNR tỉ lệ thuận với kích thước, song hiệu suất của k-NN lại tỉ lệ nghịch do curse of dimensionality. Như vậy, kích thước $128 \times 128$ được lựa chọn để cân bằng giữa việc giữ chi tiết hình ảnh (vết, đốm bệnh,...) và chi phí tính toán.

Kết quả so sánh các không gian màu cho thấy phương sai giải thích bởi PCA ($k=50$) lại ngược với hiệu suất của k-NN. Cụ thể, Grayscale có phương sai giải thích cao nhất với $0.806$ nhưng lại k-NN lại phân loại kém nhất do mất thông tin màu sắc các đốm, vết bệnh trên lá. Ngược lại, HSV mặc dù có phương sai tích lũy thấp nhất với $0.694$ nhưng k-NN lại có hiệu suất tốt nhất với accuracy $0.384$ và $0.369$ trong khi màu gốc RGB chỉ đạt $0.279/0.265$. Như vậy không gian màu được chọn là HSV.

Kết quả so sánh các phương pháp chuẩn hóa cho thấy Per-Channel Z-score đạt kết quả tốt nhất với accuracy tăng lên $0.405$ và F1-macro $0.392$. Điều này phù hợp với kết quả phân tích phân phối pixel ở Chương 3.

Pipeline tăng cường dữ liệu gồm $5$ phép biến đổi được cài đặt và áp dụng cho tập huấn luyện. Song, kết quả so sánh cho thấy thêm ảnh tăng cường không cải theienj hiệu suất của k-NN. Ngoài ra, trực quan hóa t-SNE cho thấy dữ liệu augment mở rộng độ phủ không gian đặc trưng (dù chưa đồng đều), phù hợp hơn với các mô hình học sâu.

Trên toàn tập mẫu, các ngưỡng $90\% / 95\% / 99\%$ phương sai cần $k = 485 / 882 / 1{,}532$ thành phần. Trong khi áp dụng cho tập huấn luyện, PCA $90\%$ ($k = 427$) làm tăng Accuracy k-NN từ $0.4053$ lên **$0.4553$** và tăng tốc $30$–$60\times$; giữ quá nhiều thành phần ($95\%, 99\%$) làm giảm hiệu năng do giữ lại nhiễu. Trực quan hóa 2D (PCA & t-SNE) cho thấy $38$ lớp chưa tách biệt tuyến tính trong không gian điểm ảnh thô.

Kết quả so sánh các kỹ thuật phát hiện cạnh bằng kiểm định ANOVA một chiều trên *Edge Density* cho khác biệt rất có ý nghĩa giữa $38$ lớp ($p < 0.001$, kích thước hiệu ứng lớn $\eta^2 \approx 0.43$–$0.50$, cao nhất ở Canny $(100, 200)$ với $\eta^2 = 0.4971$). Tuy nhiên k-NN trên bản đồ cạnh còn thấp (cao nhất Prewitt thô $0.155$, Sobel $k=3$ là $0.126$), nên thông tin cạnh chỉ phù hợp làm đặc trưng bổ trợ.

Tập dữ liệu sau khi được xử lý còn lại $70{,}185$ ảnh $128 \times 128$ và $38$ nhãn.