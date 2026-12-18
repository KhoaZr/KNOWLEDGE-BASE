# KIẾN TRÚC CRNN (CONVOLUTIONAL RECURRENT NEURAL NETWORK)
## 1. Tổng quan về CRNN
### 1.1. CRNN là gì?
- CRNN là viết tắt của Convolutional Recurrent Neural Network.
- Đây là kiến trúc Deep Learning kết hợp hai loại mạng Neural Network:
    - CNN (Convolutional Neural Network): Trích xuất đặc trưng từ hình ảnh.
    - RNN (Recurrent Neural Network): Phân tích chuỗi dữ liệu theo thứ tự.
- Trong bài toán OCR, CRNN thường kết hợp thêm CTC (Connectionist Temporal Classification) để chuyển các dự báo theo từng bước thời gian thành văn bản hoàn chỉnh.
- Công thức khái quát: $$ CRNN = CNN + RNN + CTC $$
Lưu ý: CTC không phải là một loại Neural Network mà nó là phương pháp tính Loss và giải mã chuỗi thường được dùng cùng với CRNN.
### 1.2. CRNN giải quyết được vấn đề gì?
- Đầu vào là một hình ảnh có dòng chữ "Hello" --> Đầu ra là một chuỗi kí tự "Hello". Mục tiêu là chuyển hình ảnh chứa văn bản thành văn bản.
- Một mô hình CNN thông thường có thể học cách phân loại hình ảnh hoặc nhận dạng các đặc trưng ký tự. Tuy nhiên, nhận dạng một dòng văn bản có nhiều khó khăn:
    1. Số lượng kí tự trong mỗi dòng không cố định.
    2. Độ rộng của từng kí tự khác nhau.
    3. Khoảng cách giữa các kí tự không đồng đều.
    4. Chữ viết có thể bị nghiêng, méo hoặc nhiễu.
    5. Không phải lúc nào cũng biết vị trí chính xác của từng kí tự trong ảnh.
- CRNN được thiết kế để xử lý bài toán nhận dạng chuỗi văn bản mà không cần cắt riêng từng ký tự trước khi nhận dạng.

## 2. Sơ đồ kiến trúc tổng thể CRNN
```text
Input Image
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
BiLSTM
    |
    v
Fully Connected / Linear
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
### 2.1. Input Image
- Là ảnh đầu vào chứa nội dung văn bản cần nhận dạng (OCR).
- Ảnh đầu vào được tiền xử lý trước khi đưa vào mô hình:
    - Chuyển sang ảnh xám (grayscale) nếu mô hình yêu cầu.
    - Resize ảnh về kích thước phù hợp với kiến trúc CNN.
    - Chuẩn hóa giá trị pixel, thường đưa pixel về khoảng giá trị [0,1] hoặc [-1,1].
    - Padding nếu cần thiết để đảm bảo các ảnh có cùng kích thước.
- Đối với OCR nhận dạng văn bản trên 1 dòng, ảnh thường có chiều cao cố định và chiều rộng có thể thay đổi.

### 2.2. CNN Feature Extractor
- CNN (Convolutional Neural Network) là mạng nơ ron tích chập, có nhiệm vụ trích xuất các đặc trưng hình ảnh từ ảnh đầu vào.
- Sử dụng các kennel (bộ lọc) có kích thước nhỏ như (3x3) hoặc (5x5) để quét qua toàn bộ ảnh theo từng vùng.
- Mỗi kernel học cách phát hiện một loại đặc trưng khác nhau chẳng hạn:
    - Các đường thẳng ngang, dọc.
    - Các đường cong.
    - Các cạnh và góc của kí tự.
    - Các nét đặc trưng của từng chữ cái và chữ số.
- Thông qua nhiều lớp Convolution và Pooling, CNN dần chuyển đổi ảnh đầu vào là các bản đồ đặc trưng (Feature Maps) 
- Ở những lớp đầu, CNN thường học các đặc trưng đơn giản như cạnh và đường nét. Ở những lớp sâu hơn, CNN có thể học được các đặc trưng phức tạp hơn như cấu trúc của ký tự hoặc một phần kí tự.  
**Kết quả:** Một tập hợp các feature maps chứa các thông tin đặc trưng của hình ảnh, thay vì chỉ chứa các giá trị pixel ban đầu.

### 2.3. Feature Maps
- Là đầu ra của CNN sau khi trích xuất đặc trưng.
- Feature map thường có 3 chiều:
    - Height (H): Chiều cao.
    - Width (W): Chiều rộng.
    - Channels (C): Số lượng kênh đặc trưng.
- Nối Channel biểu diễn một loại đặc trưng mà CNN đã học được
- So với ảnh ban đầu, Feature maps thường có kích thước nhỏ hơn do các phép Convolution và Pooling.
### 2.4. Reshape / Permute - Chuyển đổi kích thước và thứ tự dữ liệu
- Đây là bước chuyển đổi Feature maps thành chuỗi đặc trưng (Feature Sequence) để đưa vào RNN.
- CNN xử lý hình ảnh dưới dạng ma trận không gian 2D, trong khi RNN xử lý dữ liệu đưới dạng chuỗi tuần tự.
- Vì vậy, cần chuyển đổi Feature maps thành một chuỗi các vector đặc trưng theo chiều ngang của ảnh.  
- Lưu ý: Bước này chỉ thay đổi cách tổ chức dữ liệu, không thêm các đặc trưng mới.  
**Ví dụ**

```text
(H, W, C) = (8, 100, 512)
    |
    v
(W, H, C) = (100, 8, 512)
    |
    v
(W, H * C) = (100, 4096)

```  
- Ý nghĩa:
    - Có 100 bước thời gian (time steps)
    - Mỗi bước thời gian chứa một vector gồm 4096 giá trị đặc trưng.
    - Mỗi vector biểu diễn thông tin hình ảnh tại một vị trí theo chiều ngang

### 2.5. BiLSTM (bidirectional Long Short-Term Memory)
- BiLSTM là mạng nơ-ron hồi quy hai chiều, được xây dựng dựa trên kiến trúc LSTM,
- Có nhiệm vụ học mối quan hệ giữa các đặc trưng theo thứ tự xuất hiện trong dòng văn bản.
- Khác với CNN chỉ tập trung vào đặc trưng hình ảnh cục bộ, BiLSTM có khả năng khai thác thông tin ngữ cảnh giữa các vị trí trong chuỗi.
* BiLSTM bao gồm hai hướng xử lý:
    - Forward LSTM (Chiều thuận): Đọc chuỗi đặc trưng từ trái sang phải. Ghi nhận thông tin từ những kí tự hoặc vùng hình ảnh xuất hiện trước đó.
    - Backward LSTM (Chiều ngược): Đọc chuỗi từ phải sang trái. Ghi nhận thông tin từ những ký tự hoặc vùng hình ảnh xuất hiện phía sau.   
**==> Hai kết quả được kết hợp lại để tạo thành biểu diễn đặc trưng hai chiều**

### 2.6. Fully Connected / Linear (Lớp kết nối đầy đủ)
- Đây là lớp biến đổi các đặc trưng đầu ra từ BiLSTM thành điểm số dự đoán cho từng kí tự.
- Mỗi Time step từ BiLSTM được đưa qua một lớp Linear.
- Lớp Linear ánh xạ vector đặc trưng thành một vector có số chiều đúng bằng kích thước bộ ký tự 