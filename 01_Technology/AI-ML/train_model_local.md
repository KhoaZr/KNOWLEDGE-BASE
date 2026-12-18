# BÁO CÁO KỸ THUẬT: TỰ HUẤN LUYỆN MODEL NHẬN DIỆN CHỮ VIẾT TAY THAY THẾ MODEL EASYOCR CÓ SẴN CHO DỰ ÁN AI - PORTFOLIO

- **Ngày thực hiện:** 2026-12-07 – 2026-12-18
- **Tác giả:** Dương Công Khoa
- **Phân loại:** Dự án thực tế / Học tập và nghiên cứu
- **Trạng thái:** Đang thực hiện
- **Vai trò:** Người nghiên cứu, phát triển và triển khai mô hình

---

## 1. BỐI CẢNH & MỤC TIÊU (CONTEXT & OBJECTIVES)

### 1.1. Bối cảnh

- Đã hoàn thành chức năng OCR sử dụng Gemini API (Pipeline B) trong dự án AI Portfolio.
- Đang phát triển Pipeline A sử dụng phương pháp OCR truyền thống kết hợp thư viện EasyOCR.
- EasyOCR cung cấp các model đã được huấn luyện trước, hỗ trợ nhận diện chữ viết trong hình ảnh. Tuy nhiên, khả năng nhận diện chữ viết tay tiếng Việt có thể chưa đáp ứng đầy đủ yêu cầu của dự án.
- Vì vậy, định hướng tiếp theo là nghiên cứu và tự huấn luyện một mô hình nhận diện chữ viết tay tiếng Việt dựa trên kiến trúc CRNN (Convolutional Recurrent Neural Network).
- Sử dụng bộ dữ liệu chữ viết tay có sẵn, được tổ chức dưới dạng hình ảnh và file nhãn `labels.json`.
- Triển khai quá trình huấn luyện trực tiếp trên máy tính cá nhân bằng GPU NVIDIA GeForce RTX 4050 Laptop GPU.

### 1.2. Mục tiêu

- Nghiên cứu và xây dựng mô hình CRNN có khả năng nhận diện chữ viết tay tiếng Việt từ hình ảnh.
- Xây dựng quy trình đọc dữ liệu huấn luyện từ hình ảnh và file nhãn JSON thông qua PyTorch Dataset.
- Kết hợp CNN và BiLSTM để trích xuất đặc trưng hình ảnh và học ngữ cảnh của chuỗi ký tự.
- Sử dụng CTC Loss để huấn luyện mô hình nhận diện chuỗi ký tự có độ dài khác nhau.
- Thiết lập môi trường PyTorch hỗ trợ CUDA để tận dụng GPU RTX 4050, giảm thời gian huấn luyện so với CPU.
- Tạo nền tảng để tích hợp mô hình tự huấn luyện vào Pipeline A và so sánh kết quả với EasyOCR và Pipeline B sử dụng Gemini API.

### 1.3. Phạm vi thực hiện

**Phạm vi đã thực hiện:**

- Chuẩn bị môi trường Python bằng `uv` và `.venv`.
- Cài đặt PyTorch và các thư viện phục vụ xử lý ảnh, huấn luyện mô hình.
- Xây dựng module Dataset để đọc dữ liệu từ `labels.json`.
- Xây dựng kiến trúc CRNN gồm CNN, BiLSTM và Linear Classifier.
- Xử lý các lỗi trong quá trình xây dựng và kết nối các thành phần mô hình.
- Cấu hình PyTorch CUDA 12.8 và xác nhận GPU RTX 4050 được nhận diện thành công.

**Phạm vi chưa hoàn thành:**

- Hoàn thiện và chạy toàn bộ quá trình huấn luyện trên bộ dữ liệu.
- Đánh giá mô hình bằng các chỉ số CER, WER và Loss.
- Tối ưu siêu tham số và đánh giá khả năng tổng quát hóa.
- Tích hợp model đã huấn luyện vào API OCR.
- So sánh định lượng giữa model tự huấn luyện, EasyOCR và Gemini API.

---

## 2. CÔNG NGHỆ & CÔNG CỤ SỬ DỤNG (TECH STACK & SKILLS)

| Công nghệ / Công cụ | Vai trò trong dự án | Mức độ sử dụng |
|---|---|---:|
| Python 3.14 | Ngôn ngữ lập trình chính | 4.0 |
| PyTorch 2.11.0+cu128 | Xây dựng và huấn luyện mô hình CRNN | 3.5 |
| TorchVision 0.26.0+cu128 | Hỗ trợ xử lý ảnh và các thành phần liên quan đến PyTorch | 3.0 |
| CUDA 12.8 | Tăng tốc tính toán trên GPU NVIDIA | 3.0 |
| NVIDIA RTX 4050 | Phần cứng thực hiện huấn luyện mô hình | 3.0 |
| uv | Quản lý môi trường ảo và dependencies | 4.0 |
| NumPy | Xử lý dữ liệu số và mảng | 3.0 |
| Pillow | Đọc và xử lý hình ảnh | 3.0 |
| OpenCV | Hỗ trợ xử lý ảnh đầu vào | 2.5 |
| JSON | Lưu trữ và quản lý nhãn dữ liệu | 3.0 |
| EasyOCR | Model OCR có sẵn để tham khảo và so sánh | 3.0 |
| VS Code | Môi trường phát triển và gỡ lỗi | 4.0 |

*Lưu ý: Điểm số là mức tự đánh giá sơ bộ dựa trên những phần đã trực tiếp triển khai, không phải kết quả kiểm tra năng lực độc lập.*

### 2.1. Công nghệ chính

- **PyTorch:** Framework Deep Learning được sử dụng để xây dựng kiến trúc CRNN, quản lý tensor, tính toán lan truyền xuôi (Forward Propagation), lan truyền ngược (Backpropagation) và tối ưu trọng số mô hình.
- **CNN (Convolutional Neural Network):** Trích xuất đặc trưng hình ảnh từ dữ liệu chữ viết tay, nhận diện các đặc trưng như nét chữ, đường cong và hình dạng ký tự.
- **BiLSTM (Bidirectional Long Short-Term Memory):** Học thông tin ngữ cảnh của chuỗi đặc trưng theo cả hai chiều, hỗ trợ nhận diện các ký tự trong mối liên hệ với những ký tự xung quanh.
- **CTC (Connectionist Temporal Classification):** Hàm mất mát hỗ trợ huấn luyện mô hình nhận diện chuỗi ký tự mà không cần căn chỉnh chính xác từng ký tự với từng vị trí trong ảnh.
- **CUDA:** Cho phép PyTorch thực hiện các phép tính trên GPU NVIDIA thay vì chỉ sử dụng CPU.
- **uv:** Quản lý dependencies và môi trường Python. Đồng thời cấu hình nguồn package PyTorch CUDA để tránh việc đồng bộ môi trường làm thay đổi phiên bản PyTorch.
- **JSON:** Lưu trữ thông tin nhãn tương ứng với các hình ảnh trong bộ dữ liệu huấn luyện.

### 2.2. Kiến thức và kỹ năng áp dụng

#### 2.2.1. Kiến thức chuyên môn

- **CRNN:** Kiến trúc kết hợp CNN, RNN và CTC để giải quyết bài toán nhận diện chuỗi ký tự từ hình ảnh.
- **CNN:** Phép tích chập (Convolution), hàm kích hoạt ReLU, Max Pooling và Batch Normalization.
- **BiLSTM:** Cấu trúc LSTM hai chiều, hidden state và khả năng học quan hệ ngữ cảnh trong chuỗi.
- **CTC Loss:** Cơ chế tính toán sai số giữa chuỗi dự đoán và chuỗi nhãn, bao gồm cơ chế Blank và Collapse khi giải mã.
- **Deep Learning:** Tensor, Forward Propagation, Backpropagation, Optimizer và Epoch.
- **Computer Vision:** Đọc ảnh, chuyển đổi ảnh sang grayscale, chuẩn hóa dữ liệu và thay đổi kích thước ảnh.
- **OCR:** Nhận diện ký tự và chuyển đổi nội dung hình ảnh thành văn bản.
- **GPU Computing:** Phân biệt CPU và GPU, CUDA Runtime và cách chuyển tensor giữa CPU và GPU.

#### 2.2.2. Kỹ năng lập trình

- Xây dựng Dataset tùy chỉnh bằng `torch.utils.data.Dataset`.
- Sử dụng `DataLoader` để tổ chức dữ liệu thành các batch.
- Xây dựng mô hình Deep Learning bằng `torch.nn.Module`.
- Quản lý tensor và thiết bị tính toán bằng `torch.device`.
- Xử lý dữ liệu JSON bằng Python.
- Quản lý dependencies bằng `uv`.
- Phân tích traceback và xử lý lỗi trong quá trình phát triển.
- Kiểm tra khả năng sử dụng CUDA của PyTorch.

---

## 3. QUÁ TRÌNH TRIỂN KHAI & CHỨNG CỨ THỰC HÀNH (IMPLEMENTATION & EVIDENCE)

### 3.1. Các bước triển khai

**Bước 1: Chuẩn bị môi trường và cài đặt thư viện**

- **Mô tả:** Sử dụng `uv` để quản lý môi trường Python `.venv`. Cài đặt PyTorch, TorchVision và các thư viện hỗ trợ xử lý hình ảnh, dữ liệu và huấn luyện mô hình.
- **Kết quả:** Các thư viện cần thiết đã được cài đặt. Ban đầu PyTorch được cài dưới dạng CPU-only.
- **Công nghệ sử dụng:** Python, uv, PyTorch, TorchVision.

**Bước 2: Xây dựng Dataset đọc dữ liệu từ JSON**

- **Mô tả:** Cập nhật class `HandwritingDataset` trong `app/services/ml/dataset.py` để đọc thông tin nhãn từ file `labels.json`, liên kết nhãn với hình ảnh tương ứng và chuẩn bị dữ liệu đầu vào cho quá trình huấn luyện.
- **Kết quả:** Đã triển khai chức năng đọc dữ liệu JSON. Trong quá trình thực hiện đã xử lý lỗi import vòng và sai đường dẫn thư mục dữ liệu.
- **Công nghệ sử dụng:** Python, PyTorch Dataset, JSON, Pillow.

**Bước 3: Xây dựng kiến trúc mô hình CRNN**

- **Mô tả:** Tạo file `app/services/ml/model.py` để định nghĩa mô hình CRNN gồm ba thành phần chính:
  - CNN Feature Extractor: Trích xuất đặc trưng hình ảnh.
  - BiLSTM: Học thông tin ngữ cảnh của chuỗi đặc trưng theo hai chiều.
  - Linear Classifier: Chuyển đổi đặc trưng thành xác suất dự đoán các lớp ký tự.
- **Kết quả:** Đã xây dựng cấu trúc CNN và BiLSTM. Đã xử lý lỗi do LSTM trả về tuple khi sử dụng bên trong `nn.Sequential`, bằng cách tách các tầng LSTM và Linear thành những module riêng biệt.
- **Công nghệ sử dụng:** Python, PyTorch, CNN, BiLSTM.

**Bước 4: Xây dựng quy trình huấn luyện model**

- **Mô tả:** Sử dụng file `scripts/train_local.py` để tổ chức quá trình huấn luyện mô hình trên bộ dữ liệu chữ viết tay. Thiết lập thiết bị tính toán, đưa dữ liệu vào model và sử dụng GPU nếu CUDA khả dụng.
- **Kết quả:** Đã xác định được cơ chế lựa chọn thiết bị CPU/GPU. Tuy nhiên, quá trình huấn luyện hoàn chỉnh và kết quả đánh giá mô hình chưa được xác nhận.
- **Công nghệ sử dụng:** Python, PyTorch, DataLoader, CTC Loss.

**Bước 5: Khắc phục lỗi tương thích PyTorch CUDA**

- **Mô tả:** Trong quá trình kiểm tra, phát hiện PyTorch ban đầu có phiên bản `2.15.0+cpu`, khiến `torch.cuda.is_available()` trả về `False` mặc dù hệ điều hành nhận diện NVIDIA RTX 4050.
- **Nguyên nhân:** PyTorch được cài dưới dạng CPU-only. Ngoài ra, `uv run` đồng bộ môi trường theo cấu hình dependencies và lockfile, khiến phiên bản CUDA vừa cài thủ công bị thay thế.
- **Giải pháp:** Cài đặt đồng bộ PyTorch và TorchVision bản CUDA 12.8, đồng thời cấu hình nguồn package và chiến lược giải quyết dependencies để giữ phiên bản CUDA trong dự án.
- **Kết quả:** PyTorch đã nhận diện thành công GPU NVIDIA GeForce RTX 4050 Laptop GPU.
- **Công nghệ sử dụng:** uv, PyTorch CUDA 12.8, NVIDIA Driver.

**Bước 6: Kiểm tra khả năng tính toán trên GPU**

- **Mô tả:** Kiểm tra phiên bản PyTorch, CUDA Runtime, khả năng nhận diện GPU và thực hiện phép tính tensor trên thiết bị CUDA.
- **Kết quả đã xác nhận:**

```text
PyTorch: 2.11.0+cu128
CUDA: 12.8
Available: True
GPU: NVIDIA GeForce RTX 4050 Laptop GPU
```

- **Công nghệ sử dụng:** PyTorch, CUDA, NVIDIA RTX 4050.

### 3.2. Kiến trúc và thiết kế kỹ thuật

#### 3.2.1. Kiến trúc tổng thể CRNN

Mô hình được xây dựng theo kiến trúc CRNN, kết hợp khả năng trích xuất đặc trưng không gian của CNN với khả năng học chuỗi của BiLSTM.

```text
Input Image
    |
    v
Image Preprocessing
    |
    v
CNN Feature Extractor
    |
    v
Feature Maps
    |
    v
Reshape / Permute
    |
    v
BiLSTM Layer 1
    |
    v
Linear Layer
    |
    v
BiLSTM Layer 2
    |
    v
Fully Connected Layer
    |
    v
Character Probabilities
    |
    v
CTC Loss / CTC Decoder
    |
    v
Recognized Text
```

#### 3.2.2. Vai trò của từng thành phần

**CNN Feature Extractor:**

- Nhận hình ảnh đầu vào dưới dạng tensor.
- Sử dụng các lớp Convolution để trích xuất đặc trưng.
- Sử dụng ReLU để tăng khả năng biểu diễn phi tuyến.
- Sử dụng Max Pooling để giảm kích thước đặc trưng.
- Sử dụng Batch Normalization để hỗ trợ ổn định quá trình huấn luyện.
- Chuyển Feature Maps thành chuỗi đặc trưng để đưa vào BiLSTM.

**BiLSTM:**

- Tiếp nhận chuỗi đặc trưng từ CNN.
- Học thông tin theo chiều tiến và chiều ngược.
- Sử dụng hai tầng BiLSTM, kết hợp Linear Layer ở giữa để điều chỉnh kích thước đặc trưng.
- Tạo biểu diễn ngữ cảnh phục vụ dự đoán ký tự.

**Linear Classifier:**

- Chuyển đổi đặc trưng đầu ra thành các điểm số tương ứng với các lớp ký tự.
- Số lượng lớp phụ thuộc vào bộ từ vựng và lớp Blank phục vụ CTC.

**CTC Loss và Decoder:**

- CTC Loss đánh giá sự khác biệt giữa chuỗi dự đoán và nhãn thực tế.
- CTC Decoder chuyển chuỗi xác suất thành văn bản bằng cách xử lý Blank và các ký tự lặp.
- Đây là thành phần cần được kết nối hoàn chỉnh trong quy trình huấn luyện và đánh giá.

#### 3.2.3. Luồng dữ liệu

```text
Dataset
   |
   v
labels.json + Image Files
   |
   v
HandwritingDataset
   |
   v
Image Preprocessing
   |
   v
DataLoader
   |
   v
CRNN Model
   |
   v
Predicted Logits
   |
   v
CTC Loss
   |
   v
Backpropagation
   |
   v
Optimizer Update
   |
   v
Model Checkpoint
```

### 3.3. Chứng cứ thực hành (Evidence)

| Loại bằng chứng | Mô tả | Đường dẫn / Link |
|---|---|---|
| Source code | Module đọc dữ liệu và nhãn | `app/services/ml/dataset.py` |
| Source code | Kiến trúc CRNN | `app/services/ml/model.py` |
| Source code | Script huấn luyện model | `scripts/train_local.py` |
| Dataset | Dữ liệu hình ảnh và nhãn | `data/vn_handwritten_images/` |
| Dataset | File nhãn dữ liệu | `data/vn_handwritten_images/labels.json` |
| Configuration | Cấu hình dependencies | `pyproject.toml`, `uv.lock` |
| Environment | Môi trường Python | `.venv/` |
| GPU Test | Kết quả PyTorch nhận diện RTX 4050 | Terminal CMD / VS Code |
| GPU Test | Kết quả phiên bản CUDA 12.8 | `torch.version.cuda` |
| Screenshot | Ảnh minh họa quá trình huấn luyện | Chưa bổ sung |
| Model Checkpoint | Trọng số model sau huấn luyện | Chưa xác nhận |
| Evaluation | Kết quả CER, WER, Loss | Chưa thực hiện |

---

## 4. THÁCH THỨC & BÀI HỌC KINH NGHIỆM (CHALLENGES & KEY LEARNINGS)

### 4.1. Thách thức gặp phải

**Vấn đề 1: Import vòng trong module Dataset**

- **Nguyên nhân:** Module `dataset.py` tự import một thành phần được định nghĩa trong chính module đó, gây ra lỗi circular import.
- **Ảnh hưởng:** Không thể import Dataset để khởi tạo quá trình huấn luyện.
- **Giải pháp:** Loại bỏ import không cần thiết và sử dụng trực tiếp thành phần đã được định nghĩa trong module.

**Vấn đề 2: Sai đường dẫn Dataset**

- **Nguyên nhân:** Tên thư mục trong code không trùng với tên thư mục thực tế. Code sử dụng `vn_handwritten_image` trong khi thư mục dữ liệu có tên `vn_handwritten_images`.
- **Ảnh hưởng:** Python không tìm thấy file `labels.json`.
- **Giải pháp:** Kiểm tra lại cấu trúc thư mục và đồng bộ đường dẫn trong code.

**Vấn đề 3: Lỗi truyền dữ liệu qua các tầng LSTM**

- **Nguyên nhân:** `nn.LSTM` trả về tuple gồm output và trạng thái ẩn. Khi đưa trực tiếp vào `nn.Sequential`, tầng Linear tiếp theo nhận tuple thay vì Tensor.
- **Ảnh hưởng:** Mô hình phát sinh lỗi `TypeError: linear(): argument 'input' must be Tensor, not tuple`.
- **Giải pháp:** Tách các tầng LSTM thành những module riêng và xử lý output bằng cú pháp `out, _ = self.rnn1(out)` trước khi đưa qua Linear Layer.
- **Kết quả:** Cấu trúc xử lý dữ liệu giữa CNN, BiLSTM và Linear Layer được điều chỉnh phù hợp hơn.

**Vấn đề 4: PyTorch không nhận diện GPU CUDA**

- **Nguyên nhân:** Phiên bản PyTorch ban đầu là `2.15.0+cpu`, không hỗ trợ CUDA. NVIDIA Control Panel không phải nguyên nhân trực tiếp.
- **Ảnh hưởng:** Quá trình huấn luyện chỉ có thể sử dụng CPU dù laptop được trang bị NVIDIA RTX 4050.
- **Giải pháp:** Cài đặt PyTorch và TorchVision phiên bản CUDA 12.8, kiểm tra tương thích giữa driver và runtime, đồng thời cấu hình nguồn package trong dự án.
- **Kết quả:** `torch.cuda.is_available()` trả về `True`, GPU RTX 4050 được nhận diện thành công.

**Vấn đề 5: uv tự đồng bộ lại PyTorch CPU**

- **Nguyên nhân:** Lockfile và cấu hình dependencies ban đầu chưa khai báo nguồn PyTorch CUDA. Khi chạy `uv run`, môi trường bị đồng bộ về phiên bản CPU.
- **Ảnh hưởng:** Phiên bản CUDA vừa cài bị thay thế, khiến GPU tiếp tục không khả dụng.
- **Giải pháp:** Cấu hình nguồn package PyTorch và giải quyết dependencies bằng chiến lược phù hợp, sau đó kiểm tra lại môi trường bằng `uv run`.
- **Kết quả:** `uv run` hiện sử dụng PyTorch `2.11.0+cu128` và nhận diện CUDA thành công.

### 4.2. Giải pháp xử lý

- **Phương pháp:** Xử lý lỗi theo từng lớp, bắt đầu từ môi trường Python, dữ liệu đầu vào, kiến trúc model và cuối cùng là thiết bị tính toán.
- **Các bước thực hiện:**
  1. Kiểm tra traceback để xác định module gây lỗi.
  2. Kiểm tra cấu trúc thư mục và đường dẫn dữ liệu.
  3. Phân tích cách hoạt động của `nn.LSTM` và sửa luồng Tensor.
  4. Kiểm tra NVIDIA Driver bằng `nvidia-smi`.
  5. Kiểm tra khả năng hỗ trợ CUDA bằng PyTorch.
  6. Thay PyTorch CPU bằng PyTorch CUDA.
  7. Điều chỉnh cấu hình `uv` để tránh đồng bộ về phiên bản CPU.
  8. Kiểm tra lại bằng `uv run` và xác nhận thiết bị CUDA.
- **Kết quả:** Đã giải quyết được các lỗi môi trường và một số lỗi cấu trúc model. Hệ thống hiện có khả năng sử dụng GPU RTX 4050 thông qua PyTorch CUDA.

### 4.3. Bài học kinh nghiệm

- **Về kiến trúc Deep Learning:** Hiểu rõ hơn cách CNN chuyển đổi hình ảnh thành Feature Maps và cách BiLSTM xử lý chuỗi đặc trưng.
- **Về PyTorch:** Nắm được cách sử dụng `nn.Module`, `nn.Sequential`, `nn.LSTM`, Tensor và cơ chế chuyển dữ liệu lên GPU.
- **Về CTC:** Hiểu vai trò của CTC trong bài toán nhận diện chuỗi ký tự có độ dài khác nhau.
- **Về quản lý môi trường:** Hiểu rằng việc cài đặt package trực tiếp không đồng nghĩa với việc cấu hình dependency đã được lưu bền vững trong `pyproject.toml` và `uv.lock`.
- **Về GPU:** Phân biệt NVIDIA Driver, CUDA Runtime và phiên bản PyTorch hỗ trợ CUDA.
- **Về Debugging:** Cần kiểm tra lần lượt dữ liệu, kiến trúc, môi trường và thiết bị tính toán thay vì thay đổi nhiều thành phần cùng lúc.
- **Về thiết kế hệ thống:** Cần xây dựng quy trình kiểm thử riêng cho Dataset, Model và Training Loop trước khi chạy huấn luyện toàn bộ.

---

## 5. KẾT QUẢ & ĐÁNH GIÁ (RESULTS & EVALUATION)

### 5.1. Kết quả đạt được

- Đã xây dựng module `HandwritingDataset` để đọc thông tin nhãn từ `labels.json` và chuẩn bị dữ liệu cho quá trình huấn luyện.
- Đã định nghĩa kiến trúc CRNN gồm CNN Feature Extractor, hai tầng BiLSTM, Linear Layer và Classifier.
- Đã xử lý lỗi import vòng, lỗi đường dẫn Dataset và lỗi truyền tuple từ LSTM sang Linear Layer.
- Đã chuyển môi trường PyTorch từ CPU-only sang CUDA.
- Đã xác nhận GPU NVIDIA GeForce RTX 4050 Laptop GPU được PyTorch nhận diện.
- Đã xác nhận `uv run` sử dụng được PyTorch CUDA sau khi điều chỉnh cấu hình dependencies.

**Kết quả kiểm tra môi trường:**

| Thành phần | Kết quả |
|---|---|
| PyTorch | 2.11.0+cu128 |
| TorchVision | 0.26.0+cu128 |
| CUDA Runtime | 12.8 |
| NVIDIA GPU | GeForce RTX 4050 Laptop GPU |
| `torch.cuda.is_available()` | True |
| Thiết bị tính toán | CUDA |

**Lưu ý:** Đây là kết quả kiểm tra môi trường và khả năng nhận diện GPU, chưa phải kết quả đánh giá độ chính xác của mô hình CRNN.

### 5.2. Đánh giá mức độ thành thạo

| Công nghệ / Kỹ năng | Điểm tự đánh giá (1.0 - 5.0) | Cơ sở đánh giá |
|---|---:|---|
| Python | 4.0 | Xây dựng Dataset, xử lý JSON và tổ chức module |
| PyTorch | 3.5 | Xây dựng CNN, BiLSTM và cấu trúc model |
| CRNN | 3.0 | Đã nghiên cứu và triển khai kiến trúc cơ bản |
| CNN | 3.0 | Xây dựng các tầng Convolution, Pooling và BatchNorm |
| BiLSTM | 3.0 | Triển khai hai tầng BiLSTM và xử lý output |
| CTC | 2.5 | Đang nghiên cứu và tích hợp vào quy trình huấn luyện |
| CUDA | 3.0 | Cấu hình PyTorch CUDA và xác nhận GPU |
| Computer Vision | 3.0 | Đọc ảnh, xử lý ảnh và chuẩn bị dữ liệu |
| uv | 4.0 | Quản lý dependencies, lockfile và nguồn package |
| Debugging | 3.5 | Xử lý các lỗi import, dữ liệu, model và môi trường |

*Các điểm số phản ánh mức độ tự đánh giá tại thời điểm lập báo cáo. Chưa đánh giá năng lực thông qua kết quả huấn luyện hoàn chỉnh.*

### 5.3. Hạn chế hiện tại

- Chưa xác nhận quá trình huấn luyện CRNN hoàn tất trên toàn bộ Dataset.
- Chưa có số liệu Loss trên tập Training và Validation.
- Chưa đánh giá mô hình bằng Character Error Rate (CER) và Word Error Rate (WER).
- Chưa kiểm tra đầy đủ khả năng nhận diện các dấu tiếng Việt, chữ viết khó đọc và các kiểu chữ viết khác nhau.
- Chưa thực hiện so sánh định lượng với EasyOCR và Gemini API trên cùng một tập dữ liệu kiểm thử.
- Chưa tối ưu Batch Size, Learning Rate, Image Size và các tham số huấn luyện.
- Chưa xác định thời gian huấn luyện và mức sử dụng VRAM thực tế của RTX 4050 trong quá trình train.
- Chưa tích hợp trọng số model đã huấn luyện vào API OCR của dự án.

---

## 6. ĐỊNH HƯỚNG PHÁT TRIỂN (FUTURE IMPROVEMENTS)

### 6.1. Hoàn thiện quá trình huấn luyện

- Hoàn thiện Training Loop trong `scripts/train_local.py`.
- Kiểm tra tính tương thích giữa kích thước ảnh, Feature Maps và đầu vào BiLSTM.
- Hoàn thiện việc tính toán `input_lengths`, `target_lengths` và CTC Loss.
- Xây dựng cơ chế lưu checkpoint, lưu model tốt nhất và khôi phục quá trình huấn luyện.
- Theo dõi Training Loss và Validation Loss qua từng Epoch.

### 6.2. Tối ưu hiệu suất GPU

- Thử nghiệm các Batch Size khác nhau để tận dụng VRAM của RTX 4050.
- Theo dõi GPU Utilization và VRAM bằng `nvidia-smi`.
- Nghiên cứu Mixed Precision Training với `torch.autocast` và GradScaler khi phù hợp.
- Tối ưu DataLoader bằng `num_workers`, `pin_memory` và các phương pháp nạp dữ liệu phù hợp với Windows.
- So sánh thời gian huấn luyện giữa CPU và GPU.

### 6.3. Đánh giá chất lượng mô hình

- Xây dựng tập Validation và Test riêng biệt.
- Sử dụng CER để đánh giá tỷ lệ lỗi ký tự.
- Sử dụng WER để đánh giá tỷ lệ lỗi từ.
- Kiểm tra khả năng nhận diện dấu tiếng Việt và các ký tự đặc biệt.
- Phân tích các trường hợp nhận diện sai để cải thiện dữ liệu và kiến trúc model.

### 6.4. Tích hợp vào dự án AI Portfolio

- Lưu trọng số mô hình sau khi huấn luyện thành công.
- Xây dựng module inference để tải model và dự đoán văn bản từ hình ảnh mới.
- Tích hợp model vào API OCR hiện tại.
- Tổ chức Pipeline A theo hướng sử dụng model tự huấn luyện, đồng thời duy trì EasyOCR làm phương án đối chiếu.
- So sánh Pipeline A với Pipeline B sử dụng Gemini API trên cùng dữ liệu đầu vào.
- Xây dựng báo cáo đánh giá về độ chính xác, thời gian xử lý và tài nguyên sử dụng.

---

## 7. TỪ KHÓA & NĂNG LỰC LIÊN QUAN (TAGS & COMPETENCIES)

**Technical Tags:**

Python, PyTorch, TorchVision, CUDA, NVIDIA RTX 4050, CRNN, CNN, BiLSTM, LSTM, CTC Loss, OCR, Handwriting Recognition, Computer Vision, Deep Learning, Dataset, DataLoader, JSON, uv, EasyOCR.

**Skills:**

- Python Programming
- Deep Learning Model Development
- Computer Vision
- OCR Development
- Dataset Preparation
- Neural Network Architecture
- GPU Computing
- PyTorch Development
- Environment and Dependency Management
- Debugging and Problem Solving
- Model Evaluation

**Related Projects:**

- AI Portfolio – Personal Information and Project Management.
- Gemini OCR Pipeline B.
- Traditional OCR Pipeline A.
- Local Vietnamese Handwriting Recognition – CRNN.

**Key Achievements:**

- Xây dựng cấu trúc Dataset phục vụ bài toán nhận diện chữ viết tay.
- Triển khai kiến trúc CRNN kết hợp CNN và BiLSTM.
- Xử lý lỗi tương thích giữa LSTM và Linear Layer trong PyTorch.
- Khắc phục vấn đề PyTorch CPU-only và cấu hình thành công PyTorch CUDA 12.8.
- Xác nhận NVIDIA RTX 4050 Laptop GPU hoạt động với PyTorch trong môi trường `.venv`.
- Xây dựng nền tảng kỹ thuật cho quá trình tự huấn luyện mô hình nhận diện chữ viết tay tiếng Việt.

---

*Báo cáo được xây dựng dựa trên quá trình triển khai thực tế đến ngày 18-12-2026. Các nội dung về huấn luyện hoàn chỉnh, độ chính xác và hiệu suất mô hình sẽ được cập nhật sau khi có kết quả thực nghiệm và dữ liệu kiểm thử.*