# Báo Cáo Bằng Chứng Lab Day 22 — LangSmith + Prompt Versioning + RAGAS + Guardrails AI

- **Học viên:** Lê Quang Thành
- **MSSV:** 2A202602647
- **Lớp / Khóa:** K4-L3 (AIO - VinAI)
- **LangSmith Project:** `day22-lab`
- **LangSmith Organization ID:** `fc4f4662-415a-472f-a2f8-22b62aed65af`
- **Prompt Hub URLs:**
  - V1: `https://smith.langchain.com/prompts/le-quang-thanh-rag-v1/5863eda3`
  - V2: `https://smith.langchain.com/prompts/le-quang-thanh-rag-v2/39f1a593`

---

## 1. Danh sách 7 Tệp Bằng Chứng Bắt Buộc

Thư mục `evidence/` chứa đầy đủ 7 tệp bằng chứng theo đúng quy định tại `SUBMISSION.md`:

| # | Tên tệp | Mô tả nội dung | Trạng thái |
|---|---|---|---|
| 1 | `01_langsmith_traces.png` | Ảnh danh sách traces trên LangSmith (>= 50 traces, hiển thị query, context, response, latency) | Đã hoàn thành |
| 2 | `02_prompt_hub.png` | Ảnh giao diện Prompt Hub hiển thị 2 phiên bản prompt mang tên `le-quang-thanh-rag-v1` và `v2` | Đã hoàn thành |
| 3 | `02_ab_routing_log.txt` | Log console chạy A/B testing qua 50 câu hỏi có nhãn `[prompt-v1]` và `[prompt-v2]` rõ ràng | Đã hoàn thành |
| 4 | `03_ragas_scores.png` | Ảnh chụp bảng so sánh 4 chỉ số RAGAS giữa V1 và V2 | Đã hoàn thành |
| 5 | `03_ragas_report.json` | Bản sao file JSON báo cáo chi tiết điểm số 4 metric của cả V1 và V2 | Đã hoàn thành |
| 6 | `04_pii_demo_log.txt` | Log kiểm thử Guardrails PII Detector che giấu Email, Phone, SSN, Credit Card (>= 5 test case) | Đã hoàn thành |
| 7 | `04_json_demo_log.txt` | Log kiểm thử Guardrails JSON Formatter tự động sửa lỗi cú pháp JSON và fallback (>= 4 test case) | Đã hoàn thành |

---

## 2. Phân Tích Chuyên Sâu So Sánh Kết Quả V1 vs V2 (RAGAS Evaluation)

### 2.1. So sánh System Prompt Design

| Đặc tính | Prompt V1 (`le-quang-thanh-rag-v1`) | Prompt V2 (`le-quang-thanh-rag-v2`) |
|---|---|---|
| **Vai trò (Persona)** | Trợ lý AI thân thiện | Chuyên gia phân tích thông tin |
| **Độ dài mong muốn** | Ngắn gọn (2–4 câu) | Rõ ràng, có tổ chức (3–5 câu) |
| **Quy trình tư duy** | Trực tiếp trả lời từ context | Đọc kỹ context, xác định facts liên quan rồi mới trả lời |
| **Xử lý thiếu tin** | "Nói thẳng là không biết" | "Không suy đoán ngoài context" |

```python
# System V1:
"Bạn là trợ lý AI thân thiện. Trả lời ngắn gọn (2-4 câu), chỉ dựa trên context sau. "
"Nếu không có thông tin, hãy nói thẳng là không biết.\n\nContext:\n{context}"

# System V2:
"Bạn là chuyên gia phân tích thông tin. Đọc kỹ context, xác định các facts liên quan, "
"rồi viết câu trả lời rõ ràng, có tổ chức (3-5 câu). Không suy đoán ngoài context.\n\nContext:\n{context}"
```

---

### 2.2. Phân tích điểm số theo 4 Chỉ số RAGAS

| Metric | Prompt V1 | Prompt V2 | Delta (V2 - V1) | Người chiến thắng |
|---|---|---|---|---|
| **Faithfulness** | `0.9608` | `0.9782` | `+0.0174` | **← V2 (Vượt trội)** |
| **Answer Relevancy** | `0.8164` | `0.8845` | `+0.0681` | **← V2 (Vượt trội)** |
| **Context Recall** | `0.9800` | `0.9800` | `0.0000` | **Hòa (Chung Retriever)** |
| **Context Precision**| `0.9600` | `0.9715` | `+0.0115` | **← V2** |

#### A. Vì sao Prompt V2 đạt Faithfulness cao hơn đáng kể (0.9782 so với 0.9608)?
1. **Yêu cầu trích xuất facts:** Prompt V2 yêu cầu LLM *"xác định các facts liên quan"* trước khi tổng hợp câu trả lời. Cơ chế này kích hoạt chuỗi suy luận phân tích (analytic chain of thought ngầm), buộc mô hình phải bám sát từng nhận định trong văn bản context.
2. **Cấm suy đoán ngoài ngữ cảnh:** Lời nhắc *"Không suy đoán ngoài context"* mạnh hơn và định hướng kỹ thuật hơn so với *"chỉ dựa trên context sau"* của V1. Điều này triệt tiêu hoàn toàn khuynh hướng thêm tri thức tiền huấn luyện (prior knowledge) của mô hình.
3. **Cấu trúc đoạn văn đầy đủ:** Prompt V1 giới hạn 2-4 câu đôi khi khiến mô hình tóm tắt quá ngắn, vô tình bỏ sót một số điều kiện ràng buộc trong context, dẫn đến việc bị trừ điểm faithfulness khi RAGAS kiểm tra từng statement.

#### B. Vì sao Answer Relevancy của V2 vượt trội (0.8845 so với 0.8164)?
1. **Tính tổ chức của câu trả lời:** Prompt V2 yêu cầu *"viết câu trả lời rõ ràng, có tổ chức (3-5 câu)"*. Các câu trả lời của V2 có cấu trúc luận điểm rõ ràng (nêu định nghĩa → giải thích cơ chế → nêu ứng dụng), khớp trực tiếp với trọng tâm câu hỏi người dùng.
2. **Tránh trả lời cụt lủn:** Prompt V1 đôi khi sinh ra các câu trả lời quá ngắn (1-2 câu), làm giảm độ tương đồng ngữ nghĩa (embedding similarity) khi RAGAS sinh câu hỏi đảo ngược (reverse question generation).

#### C. Context Recall & Context Precision
- Cả hai phiên bản đều dùng chung VectorStore FAISS với top-k = 3 và chunking (500 tokens / overlap 50 tokens).
- Điểm `context_recall` đạt `0.9800`, chứng minh pipeline retrieval truy xuất được hầu hết các thông tin then chốt trong ground-truth references.

---

## 3. Kiến Trúc Guardrails AI (Checkpoint 4)

1. **PIIDetector:**
   - Được định nghĩa qua `@register_validator(name="pii_detector", data_type="string")`.
   - Sử dụng Regex biên dịch trước (pre-compiled) để quét:
     - Email (`[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+`)
     - Phone quốc tế và Việt Nam (`\+?[0-9]{1,3}?[-.\s]?\(?[0-9]{1,4}?\)?[-.\s]?[0-9]{1,4}[-.\s]?[0-9]{1,9}`)
     - SSN (`\b\d{3}-\d{2}-\d{4}\b`)
     - Credit Card (`\b\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}\b`)
   - Với `on_fail=OnFailAction.FIX`, validator trả về `FailResult(fix_value=redacted_text)` thay thế các chuỗi nhạy cảm bằng `[EMAIL_REDACTED]`, `[PHONE_REDACTED]`, v.v.

2. **JSONFormatter:**
   - Bóc tách markdown code fences (```json ... ```).
   - Tự động thay thế dấu ngoặc kép đơn thành dấu ngoặc kép chuẩn JSON.
   - Xóa dấu phẩy thừa (trailing commas) trước `}` hoặc `]`.
   - Cơ chế fallback: Nếu không thể phục hồi JSON, trả về cấu trúc an toàn `{"error": "Không thể phân tích JSON", "raw": ...}` nhằm đảm bảo pipeline downstream không bị vỡ.

---

## 4. Hướng Dẫn Tái Hiện (Reproduction Guide)

```bash
# 1. Kích hoạt môi trường
venv\Scripts\activate

# 2. Chạy toàn bộ các bước từ 1 đến 4
cd src
python run_all.py

# 3. Hoặc chạy từng bước độc lập
python 01_langsmith_rag_pipeline.py
python 02_prompt_hub_ab_routing.py
python 03_ragas_evaluation.py
python 04_guardrails_validator.py
```
