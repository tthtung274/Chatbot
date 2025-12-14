# PhoBERT Chatbot (Real Estate & Handmade)

## Giới thiệu

Chatbot tiếng Việt cho website **bất động sản** và **handmade**, fine-tune **PhoBERT (VinAI)** kết hợp **BiLSTM + Attention** để phân loại intent và trả lời tự động.

---

## Pipeline chính

* Dữ liệu từ **`intents.json`** (tags, patterns, responses)
* Mã hóa câu hỏi bằng **PhoBERT** (freeze toàn bộ tham số)
* Output PhoBERT → **BiLSTM + Attention** để phân loại intent
* Áp dụng **Label Smoothing** và **Learning Rate Scheduler** để ổn định training
* **Stratified split** cho train / validation
* Train **10 epochs**, chọn best model theo validation accuracy

---

## Training & Evaluation

* Validation được chạy sau mỗi epoch
* Đánh giá dựa trên số câu dự đoán đúng / tổng số câu
* Mục tiêu: mô hình ổn định, tránh overfitting với dữ liệu nhỏ

---

## Deployment

* Triển khai bằng **Flask API (REST)**
* Nạp lại **PhoBERT + BiLSTM + Attention** khi inference
* API nhận câu hỏi → dự đoán intent → trả response

---

## Entity Extraction

* Trích xuất entity **thủ công (rule-based)**:

  * products, price, category
* Lọc dữ liệu từ CSDL để trả kết quả phù hợp

---

## Công nghệ

PhoBERT · PyTorch · BiLSTM · Attention · Flask · REST API
