# Buổi 7: AI hoạt động như thế nào? Từ hệ chuyên gia đến học máy và học sâu

- **Họ và tên:** Vũ BảoLâm
- **Mã sinh viên:** 26022909
- **Lớp:** QH-2026-I/CQ-A-AI3

Cài đặt và chạy lại các đoạn code trong slide. Toàn bộ câu lệnh, kết quả chạy, hình vẽ và nhận xét nằm trong notebook **[buoi-7.ipynb](buoi-7.ipynb)**.

## Cấu trúc thư mục

| Tệp / thư mục | Nội dung |
|---|---|
| `buoi-7.ipynb` | Notebook đã chạy, có sẵn kết quả |
| `code/` | 14 tệp `.py` kèm theo slide |
| `data/` | `iris.csv`, `diem_thi.csv`, `khach_hang.csv` |
| `gen_data.py` | Sinh lại dữ liệu với seed cố định |
| `requirements.txt` | Thư viện cần cài |

## Cách chạy

```bash
pip install -r requirements.txt
python code/01_linreg.py       # chạy từng tệp, từ thư mục gốc của repo
jupyter notebook buoi-7.ipynb  # hoặc mở notebook rồi chọn Run All
```

## Báo cáo kết quả

Môi trường chạy: Python 3.13, numpy 2.5.3, pandas 3.0.5, scikit-learn 1.9.1, matplotlib 3.11.2.

Cả 14 tệp trong `code/` và 5 đoạn code chỉ có trên slide đều chạy được, kết quả khớp với slide.

| Nội dung | Slide | Code | Kết quả chạy lại | Khớp slide |
|---|---|---|---|---|
| Hệ chuyên gia | 10 | notebook 1.1 | `nghi_cum` → `nen_nghi_ngoi` | ✓ |
| Hạ gradient | 21 | `02` | w = 0,873; b = 0,915; MSE = 0,652 | ✓ |
| Hồi quy tuyến tính | 22 | `01` | RMSE = 0,71; R² = 0,897; học 6 giờ, vắng 1 buổi → 6,6 điểm | ✓ |
| Hồi quy logistic | 25 | `03` | Accuracy = 0,867; P(đậu) khi học 4 giờ = 0,492 | ✓ |
| k-NN viết từ đầu | 28 | `04` | Accuracy = 0,978 | ✓ |
| Cây quyết định | 31–32 | `05` | Accuracy = 0,933 | ✓ |
| k-means viết từ đầu | 35 | `06` | 8 vòng lặp; kích thước cụm 50, 60, 40 | ✓ |
| Q-learning | 38–39 | `07` | Tới đích sau 6 bước, tránh được bẫy | ✓ |
| Một nơ-ron | 45 | notebook 3.1 | z = 0,9; ReLU = 0,9; sigmoid = 0,711 | ✓ |
| Perceptron | 47 | `08` | AND = 1,00; OR = 1,00; XOR = 0,50 | ✓ |
| Lan truyền tới và ngược | 55 | `09` | p = 0,542; L = 0,21 | ✓ |
| Mạng nơ-ron giải XOR | 58 | `10` | Loss 0,2749 → 0,0006; dự đoán 0,02; 0,98; 0,98; 0,03 | ✓ |
| MLP trên Iris | 62 | notebook 3.5 | Accuracy = 0,956 | ✓ |
| So sánh trên make_moons (test) | 63 | `11` | Logistic 0,908; k-NN 0,950; cây 0,908; MLP 0,942 | ✓ |
| Nhận dạng chữ số | 66 | `12` | Train = 1,0; test = 0,976 | ✓ |
| Tích chập | 69 | `13` | Ảnh 8×8 → bản đồ đặc trưng 6×6 | ✓ |
| Điều chuẩn (test) | 73 | `14` | Không điều chuẩn 0,850; weight decay 0,858; early stopping 0,800 | ✓ |
| Kiểm tra chéo 5 phần | 79 | notebook 3.7 | Cây 0,960; k-NN 0,960; MLP 0,967 | ✓ |
| Đánh giá mô hình | 81 | notebook 3.6 | 43/45 đúng; 2 virginica bị nhầm sang versicolor | ✓ |

Hai chỗ trên slide còn thiếu code và cách xử lý:

- Slide 31 thiếu các dòng huấn luyện và in kết quả của cây quyết định: dùng theo tệp `05_tree.py`.
- Slide 79 dùng biến `knn` nhưng không có đoạn nào tạo ra nó: tạo `KNeighborsClassifier(n_neighbors=5)`.

## Hoạt động: k-NN và MLP trên hoa Iris

| Cách đánh giá | k-NN (k = 5) | MLP (16, 8) |
|---|---|---|
| Một tập kiểm tra 45 mẫu | **0,978** (44/45, số đo gốc) | 0,956 (43/45) |
| Kiểm tra chéo 5 phần | 0,960 ± 0,025 | **0,967** ± 0,030 |

Hai cách đánh giá cho thứ tự ngược nhau và chênh lệch đều rất nhỏ, nên chưa thể nói mô hình nào tốt hơn trên Iris. Với dữ liệu ít và đơn giản, k-NN đã đủ tốt mà không cần huấn luyện mạng nơ-ron.

## Trả lời câu hỏi thảo luận

**1. Khi nào nên dùng hệ chuyên gia thay vì học máy?**

Khi luật đã rõ ràng, ổn định, phạm vi hẹp, có ít dữ liệu và cần giải thích được từng kết luận. Ví dụ, tính thuế theo quy định hoặc kiểm tra điều kiện tốt nghiệp: luật có sẵn bằng văn bản, kết quả phải đúng theo luật và phải chỉ ra được lý do. Ngược lại, những việc khó viết thành luật như nhận dạng chữ viết tay thì nên dùng học máy.

**2. Vì sao học sâu cần rất nhiều dữ liệu và năng lực tính toán lớn?**

- *Dữ liệu:* mạng có rất nhiều tham số. Nếu ít dữ liệu, mạng dễ nhớ luôn tập huấn luyện thay vì học quy luật chung. Ở mục 3.11, mạng (100, 100) chỉ có 180 mẫu huấn luyện, đạt 0,906 trên tập huấn luyện nhưng còn 0,850 trên tập kiểm tra. Ngoài ra, mạng phải tự học đặc trưng từ dữ liệu thô nên cần nhiều ví dụ đa dạng.
- *Tính toán:* mỗi bước huấn luyện phải lan truyền tới và ngược qua mọi tham số, lặp lại qua nhiều epoch. Phần lớn là phép nhân ma trận, chạy song song được nên cần GPU/TPU.

**3. Các phương pháp khác nhau như thế nào?**

| | Hệ chuyên gia | Học máy | Học sâu |
|---|---|---|---|
| Quy luật từ đâu ra | Con người viết | Học từ dữ liệu, đặc trưng thường do người chọn | Học từ dữ liệu, tự học cả đặc trưng |
| Dữ liệu cần | Ít | Vừa phải | Rất nhiều |
| Khả năng giải thích | Rõ ràng | Trung bình, tùy mô hình | Khó |
| Khi quy luật thay đổi | Sửa luật bằng tay | Huấn luyện lại | Huấn luyện lại, thường cần GPU |
| Ví dụ trong bài | Luật chẩn đoán cúm | Dự đoán điểm thi, phân cụm khách hàng | Nhận dạng ảnh bằng CNN |

Học sâu là một nhánh của học máy. Phương pháp phức tạp hơn không mặc định tốt hơn, cần chọn theo dữ liệu, yêu cầu giải thích và hậu quả khi sai.
