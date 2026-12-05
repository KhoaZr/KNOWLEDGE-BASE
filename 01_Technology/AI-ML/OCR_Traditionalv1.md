# BÁO CÁO KỸ THUẬT: PHÁT TRIỂN MODULE OCR TRUYỀN THỐNG (COMPUTER VISION & OCR ENGINE)

- **Ngày thực hiện:** 03 - 12 - 2026
- **Tác giả:** DƯƠNG CÔNG KHOA
- **Phân loại:** [Dự án thực tế / Học tập ]
- **Trạng thái:** [Đang thực hiện / Hoàn thành / Tạm dừng]
- **Vai trò:** Người học và làm dự án

---

## 1. BỐI CẢNH & MỤC TIÊU (CONTEXT & OBJECTIVES)

### 1.1. Bối cảnh
Sau khi hoàn thành endpoint trích xuất và trả về nội dung văn bản từ hình ảnh thông qua API Gemini trong dự án AI Portfolio, tôi nhận thấy OCR (Optical Character Recognition) là một thành phần quan trọng có thể được phát triển theo nhiều hướng tiếp cận khác nhau.

Bên cạnh việc sử dụng các mô hình AI và dịch vụ OCR có sẵn, tôi muốn tìm hiểu sâu hơn về cách một hệ thống OCR hoạt động ở mức xử lý ảnh truyền thống (Traditional Computer Vision). Đặc biệt, sau khi vừa hoàn thành môn học Xử lý ảnh tại trường, tôi muốn vận dụng những kiến thức đã học vào một sản phẩm thực tế thay vì chỉ dừng lại ở lý thuyết.

Vì vậy, tôi quyết định phát triển một module OCR truyền thống với mục tiêu tự xây dựng quy trình tiền xử lý ảnh, phân tích và nhận dạng ký tự dựa trên các thuật toán Computer Vision và OCR Engine. Thông qua đó, tôi có thể hiểu rõ hơn các bước từ một hình ảnh đầu vào đến kết quả văn bản đầu ra, bao gồm những vấn đề như nhiễu ảnh, độ tương phản, phân ngưỡng, phân đoạn ký tự và nhận dạng văn bản.

Ngoài mục đích học tập và nghiên cứu, module này còn được định hướng tích hợp vào hệ thống AI Portfolio hiện tại. Việc kết hợp OCR truyền thống với giải pháp trích xuất văn bản bằng Gemini sẽ tạo điều kiện để so sánh hai hướng tiếp cận, đánh giá ưu điểm, hạn chế và khả năng ứng dụng của từng phương pháp trong những trường hợp xử lý tài liệu khác nhau.

Đây cũng là cơ hội để tôi củng cố kiến thức về Image Processing, Computer Vision, thuật toán nhận dạng mẫu và kỹ thuật xây dựng một pipeline xử lý dữ liệu hình ảnh hoàn chỉnh.

### 1.2. Mục tiêu

- **Phát triển Pipeline OCR cục bộ:** Xây dựng quy trình tiền xử lý ảnh bằng OpenCV và NumPy, tích hợp EasyOCR để nhận dạng văn bản tiếng Việt và tiếng Anh mà không cần gửi hình ảnh đến dịch vụ AI bên ngoài.

- **Xây dựng API OCR độc lập:** Đóng gói Pipeline A thành module Python và tích hợp vào backend FastAPI hiện tại, đảm bảo có thể tiếp nhận hình ảnh và trả về kết quả nhận dạng thông qua REST API.

- **Chuẩn hóa hai phương pháp OCR:** Đưa Pipeline A (OpenCV + EasyOCR) và Pipeline B (Gemini API) về cùng một định dạng đầu vào, đầu ra và cơ chế kiểm thử.

- **Thực nghiệm và đánh giá:** So sánh hai phương pháp trên cùng bộ dữ liệu dựa trên độ chính xác văn bản, thời gian xử lý, tài nguyên sử dụng, chi phí vận hành và khả năng xử lý các loại hình ảnh khác nhau.

- **Tích hợp và mở rộng AI Portfolio:** Hoàn thiện hệ thống trích xuất văn bản với khả năng lựa chọn giữa OCR Engine chạy cục bộ và dịch vụ AI bên ngoài.

### 1.3. Phạm vi thực hiện

**Phạm vi triển khai:**

- Tiếp nhận hình ảnh đầu vào với các định dạng phổ biến như PNG, JPG và JPEG.
- Xây dựng pipeline tiền xử lý ảnh bằng OpenCV.
- Nghiên cứu và áp dụng các kỹ thuật Image Processing: Grayscale, Gaussian Blur, Median Blur, Adaptive Thresholding, Otsu Thresholding, Morphological Operations.
- Tìm hiểu và sử dụng Tesseract OCR Engine để nhận dạng văn bản.
- Thử nghiệm các cấu hình OCR khác nhau và đánh giá ảnh hưởng của tiền xử lý đến kết quả nhận dạng.
- Xây dựng module Python độc lập, có khả năng tái sử dụng.
- Định hướng tích hợp module vào backend FastAPI của AI Portfolio.
- So sánh kết quả OCR truyền thống với phương pháp trích xuất văn bản thông qua Gemini API.

**Ngoài phạm vi triển khai ban đầu:**

- Tự huấn luyện một mô hình Deep Learning OCR từ đầu.
- Xây dựng hệ thống nhận dạng chữ viết tay có độ chính xác cao.
- Nhận dạng và tái tạo hoàn chỉnh bố cục tài liệu phức tạp.
- Xử lý tài liệu đa ngôn ngữ với độ chính xác thương mại.
- Xây dựng giao diện người dùng riêng cho module OCR.

Các nội dung ngoài phạm vi có thể được xem xét trong những giai đoạn phát triển tiếp theo.

---

## 2. CÔNG NGHỆ & CÔNG CỤ SỬ DỤNG (TECH STACK & SKILLS)

Liệt kê công nghệ, công cụ và vai trò cụ thể của từng thành phần.

| Công nghệ / Công cụ | Vai trò trong dự án | Mức độ sử dụng |
|---|---|---|
| Python | Ngôn ngữ phát triển module | 4.0 |
| OpenCV | Tiền xử lý và phân tích ảnh | 4.0 |
| NumPy | Thao tác và xử lý ma trận pixel | 3.5 |
| FastAPI | Xây dựng API tích hợp | 3.0 |
| Git/Github | Quản lý mã nguồn | 3.0 |

### 2.1. Công nghệ chính
- **OpenCV:** Xây dụng tiền xử lý ảnh và phân tích ảnh. Áp dụng thuật toán nhị phân hóa Otsu và lọc nhiễu Gaussian.
- **EasyOCR:** Engine nhận diện ký tự tiếng Việt và Tiếng anh trên nền ma trận điểm ảnh 
- **Numpy:** Thao tác ma trận 2D độ sáng ánh xám

### 2.2. Kiến thức và kỹ năng áp dụng

**Kiến thức chuyên môn:**
- Digital Image Processing: Biểu diễn ảnh số, Pixel, Image Matrix và Grayscale.
- Image Enhancement: Cải thiện chất lượng hình ảnh đầu vào.
- Image Filtering: Gaussian Blur và các phương pháp lọc nhiễu.
- Image Thresholding: Global Thresholding và Otsu Thresholding.
- Computer Vision: Phân tích và xử lý dữ liệu hình ảnh.
- Optical Character Recognition: Text Detection và Text Recognition.
- Deep Learning Fundamentals: Hiểu cơ chế sử dụng mô hình đã huấn luyện trong EasyOCR.

**Kỹ năng lập trình:**
- Python Programming và Modular Programming.
- Xử lý dữ liệu ảnh với OpenCV và NumPy.
- Tích hợp OCR Engine vào ứng dụng Python.
- Xây dựng REST API với FastAPI.
- Quản lý thư viện và môi trường phát triển Python.

**Kỹ năng phân tích và giải quyết vấn đề:**
- Phân tích ảnh đầu vào và xác định nguyên nhân ảnh hưởng đến chất lượng nhận dạng.
- Thử nghiệm nhiều phương pháp tiền xử lý ảnh.
- So sánh kết quả nhận dạng giữa các cấu hình OCR.
- Đánh giá hiệu quả dựa trên độ chính xác và thời gian xử lý.
- Thiết kế pipeline xử lý ảnh có khả năng tái sử dụng.
---

## 3. QUÁ TRÌNH TRIỂN KHAI & CHỨNG CỨ THỰC HÀNH (IMPLEMENTATION & EVIDENCE)

Mô tả những công việc thực tế đã thực hiện. Ưu tiên bằng chứng có thể kiểm chứng.

### 3.1. Các bước triển khai

**Bước 1: Cài đặt thư viện cho pipeline**
- Mô tả: Sử dụng uv để thêm thư viện opencv và EasyOCR
- Kết quả: Thư viện đã được thêm vào dự án.
- Công nghệ sử dụng: uv

**Bước 2: Viết Module OCR Truyền Thống**
- Mô tả: Viết file traditional_ocr
- Kết quả: Đã có các hàm xử lý ảnh và tách chữ ra khỏi ảnh bằng EasyOCR.
- Công nghệ sử dụng: python

**Bước 3: Thêm Endpoint Thử Nghiệm**
- Mô tả: Bổ sung endpoint để gọi chạy riêng biệt mà không đè lên dữ liệu của dữ liệu Gemini
- Kết quả: Đã có endpoint để thử nghiệm
- Công nghệ sử dụng: FastAPI

### 3.2. Kiến trúc và thiết kế kỹ thuật

1. Upload ảnh: FastAPI nhận file

2. Lưu file: Lưu ảnh vào uploads/

3. Lưu đường dẫn: Database lưu FILE_PATH

4. Traditional OCR: OpenCV đọc ảnh → EasyOCR nhận diện chữ

5. Trả kết quả: Extracted text

### 3.3. Chứng cứ thực hành (Evidence)

| Loại bằng chứng | Mô tả | Đường dẫn / Link |
|---|---|---|
| Screenshot | Ảnh test API | ![alt text](image.png) |


---

## 4. THÁCH THỨC & BÀI HỌC KINH NGHIỆM (CHALLENGES & KEY LEARNINGS)

---

## 5. KẾT QUẢ & ĐÁNH GIÁ (RESULTS & EVALUATION)

### 5.1. Kết quả đạt được
- Đã xử lý được pipeline xử lý ảnh cơ bản.
- Đã triển khai được API tách chữ bằng EasyOCR

### 5.2. Đánh giá mức độ thành thạo

| Công nghệ / Kỹ năng | Điểm tự đánh giá (1.0 - 5.0) | Cơ sở đánh giá |
|---|---:|---|
| FastAPI | 3.0 | Đã triển khai được API trên Swagger |
| Python | 4.0 | Viết hàm xử lý ảnh |
| OpenCv | 3.0 | Dùng để tiền xử lý ảnh |

### 5.3. Hạn chế hiện tại
- Đã tách được chữ nhưng chữ bị sai hoàn toàn. Cần cải thiện ở bước xử lý ảnh và xây lại model nhận diện chữ viết tay thay vì sử dụng model có sẵn như EasyOCR.

---

## 6. ĐỊNH HƯỚNG PHÁT TRIỂN (FUTURE IMPROVEMENTS)

- Cải thiện lại bước xử lý ảnh.
- Xây dựng lại model nhận diện chữ viết tay thay vì sử dụng model có sẵn.
---

## 7. TỪ KHÓA & NĂNG LỰC LIÊN QUAN (TAGS & COMPETENCIES)

**Technical Tags:** [Python, FastAPI, PostgreSQL, ...]

**Skills:** [Backend Development, Database Design, ...]

**Related Projects:** AI - Portfolio


---
