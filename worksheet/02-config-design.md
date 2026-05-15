# 02 · Configuration Design — Đặt tên + Chốt knobs cho ≥3 Configs

> **Mục tiêu**: Biến phác thảo ở `01-base-flow.md` thành ≥3 configurations chi tiết, mỗi config có tên + 3 knobs đã chốt + lý do chọn.
>
> **Thời gian**: 15 phút (đầu phần Main, trước khi tính cost)

---

## Tại sao đặt tên + viết lý do?

Khi present, nhóm sẽ nói "Config 1, Config 2, Config 3" → người nghe sẽ chán ngay. Đặt tên gợi mở (Budget Bot, Premium Concierge, Smart Mix...) giúp memorable + cho thấy nhóm hiểu rõ tradeoff. Viết lý do giúp nhóm tự kiểm tra: "Mình chọn config này vì lý do gì? Có justify được không?"

---

## Cách điền

Với mỗi config: đặt tên + chốt 3 knobs + viết 2–3 câu lý do chọn. Mỗi câu lý do phải gắn với 1 tình huống thực tế (volume thấp / khách hỏi visa nhiều / budget bị siết...).

Tham khảo bảng pricing chi tiết tại `cost-reference-card.md` mục **3. Decision Points**.

---

## Config 1

**Tên config** (gợi mở: "Budget Bot", "Bare Minimum", "Lean Mode", "Night Mode" — đặt tên có cá tính):

```text
Budget Bot 🤖
```

### 3 Knobs

**① Model tier**:

```text
Response model:   Gemini 2.5 Flash-Lite (Google)  → giá $0.10 / $0.40  per 1M tokens (input/output)
Classifier model: Keyword match (rule-based)        → $0  (không tốn LLM)
```

**② Web search**:

```text
☑ OFF  — chỉ dùng RAG knowledge base có sẵn (40 articles, 120 chunks)
□ ON selective — bật cho intent: __________________
□ ON broad
```

**③ History management**:

```text
☑ Last 3
□ Last 5
□ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

Trước khi viết, tự hỏi:

- Config này phục vụ tình huống nào tốt nhất? (mùa thấp điểm? night-time? volume cao đột biến?)
- Trade-off chính là gì? (Rẻ nhưng kém chất lượng? Đắt nhưng chính xác?)
- Khách hàng nào sẽ hài lòng nhất với config này? Khách nào sẽ thất vọng?

```text
Budget Bot được thiết kế cho mùa thấp điểm (Scenario A: 300 conv/ngày) khi volume thấp
và agency muốn tối thiểu hóa chi phí vận hành. Sử dụng Gemini Flash-Lite — model rẻ nhất
nhưng vẫn đủ chất lượng cho câu hỏi đơn giản về điểm đến và ẩm thực.

Web OFF giảm latency và loại bỏ hoàn toàn web search cost ($0.008/query). Phù hợp khi
tourist chỉ hỏi các câu FAQ về địa điểm — RAG 40 articles đủ để trả lời chính xác.

Last 3 phù hợp với conversation ngắn (trung bình 3–4 lượt), tiết kiệm thêm ~520 tokens
input so với Full history. Khách hỏi trực tiếp, bot trả lời trực tiếp.
```

### Rủi ro lớn nhất của config này

```text
Web OFF: Visa policy có thể outdated → bot trả lời sai về chính sách visa mới nhất →
khách bị từ chối tại cửa khẩu → bad review và mất uy tín agency. Cần có disclaimer
rõ ràng: "Please verify visa requirements at official embassy website before traveling."
```

---

## Config 2

**Tên config**:

```text
Smart Mix ⚡
```

### 3 Knobs

**① Model tier**:

```text
Response model:   DeepSeek V4 Pro (DeepSeek)      → giá $1.74 / $3.48  per 1M tokens
Classifier model: Gemini 2.5 Flash-Lite (Google)  → giá $0.10 / $0.40  per 1M tokens
                  (~170 tokens/call → ~$0.000025/classify — gần như miễn phí)
```

**② Web search**:

```text
□ OFF
☑ ON selective — bật cho intent: Visa/Policy + Weather/Event
□ ON broad
```

**③ History management**:

```text
□ Last 3
☑ Last 5
□ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

```text
Smart Mix là "best of both worlds" — dùng mô hình Strong (DeepSeek V4 Pro) cho response
generation nhưng vẫn kiểm soát cost nhờ không dùng Premium model. DeepSeek V4 Pro có
chất lượng tương đương Claude Sonnet nhưng rẻ hơn ~2× (giá web search May 2026).

Web ON selective cho Visa + Weather giải quyết đúng 2 điểm yếu của Budget Bot: visa
info luôn fresh (critical cho tourist quốc tế) và weather luôn real-time. 2 intents này
chỉ chiếm 35% trong Scenario A → web search cost không bùng phát toàn bộ conversations.

Last 5 turns đủ phủ 100% Scenario A (avg 4 turns) và phần lớn Scenario B (7 turns).
Tourist đề cập budget ở turn 1 → bot vẫn nhớ đến turn 5, đủ để gợi ý tour phù hợp.
```

### Rủi ro lớn nhất của config này

```text
DeepSeek V4 Pro là provider Trung Quốc — data residency có thể là vấn đề nếu agency
có khách VIP lo ngại về privacy. Ngoài ra, nếu intent Visa + Weather chiếm tỉ lệ cao
hơn dự đoán (ví dụ mùa lễ hội visa policy thay đổi nhiều), web search cost tăng theo.
```

---

## Config 3

**Tên config**:

```text
Premium Concierge 🎩
```

### 3 Knobs

**① Model tier**:

```text
Response model:   Claude Sonnet 4.6 (Anthropic)   → giá $3.00 / $15.00  per 1M tokens
Classifier model: Claude Haiku 4.5 (Anthropic)    → giá $1.00 / $5.00   per 1M tokens
                  (~170 tokens/call → ~$0.00012/classify)
```

**② Web search**:

```text
□ OFF
□ ON selective — bật cho intent: __________________
☑ ON broad — bật cho Visa + Weather + Guide (lấy latest travel advisories, events)
```

**③ History management**:

```text
□ Last 3
□ Last 5
☑ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

```text
Premium Concierge nhắm đến mùa cao điểm (Scenario B: 1,200 conv/ngày) khi agency có
doanh thu cao và yêu cầu chất lượng cũng cao nhất. Claude Sonnet 4.6 là model mạnh nhất
trong budget tốt — trả lời phong phú, nhiều ngôn ngữ tự nhiên, nuance tốt cho tourist VIP.

Web ON broad thêm context từ web cho cả Guide intent — lấy được latest travel advisories,
seasonal events, newly opened restaurants → câu trả lời phong phú và "tươi" hơn so sánh
với RAG-only. Đây là điểm phân biệt quan trọng so với chatbot đối thủ.

Full history đảm bảo không mất bất kỳ context nào trong conversation dài 7 turns —
khách VIP thường hỏi detail sau nhiều turn và kỳ vọng bot nhớ toàn bộ yêu cầu của họ
(ngân sách, số người, điểm khởi hành, dietary restrictions...).
```

### Rủi ro lớn nhất của config này

```text
Cost spike mạnh ở Scenario B: với 1,200 conv/ngày × 7 turns × Full history + ON broad →
monthly cost có thể lên $2,000–$4,000 — vẫn rẻ hơn human nhưng margin co lại đáng kể.
Nếu Anthropic tăng giá API thêm 30%, config này đột nhiên trở nên khó justify. Cần có
fallback plan sang DeepSeek V4 Pro nếu Claude API cost vượt ngưỡng cho phép.
```

---

## Config 4 (optional — nếu thời gian dư)

Nhóm có thể thiết kế thêm config thứ 4 để có thêm điểm so sánh. Không bắt buộc.

**Tên config**:

```text
Mid-Budget Explorer 🗺️
```

### 3 Knobs

```text
Model: GPT-4o-mini (Cheap, $0.15/$0.60)    Web: ON selective (Visa + Weather)    History: Last 5
```

### Lý do

```text
Test xem GPT-4o-mini (OpenAI ecosystem) với web selective có tạo điểm cân bằng cost-quality
tốt hơn hoặc comparable với Smart Mix (DeepSeek) không. Cho phép so sánh provider ảnh hưởng
cost như thế nào khi các knobs khác giống hệt nhau.
```

---

## Bảng kiểm trước khi tính cost

- [x] ≥3 configs đã đặt tên (không chỉ "Config 1/2/3")
- [x] Mỗi config đã chốt rõ 3 knobs (không còn ô trống)
- [x] Mỗi config có ≥2 câu lý do
- [x] 3 configs đủ khác biệt — không phải chỉ đổi mỗi 1 knob nhỏ
- [x] Nhóm đồng thuận đây là 3 configs đáng so sánh

**Nếu 3 configs quá giống nhau** (chỉ đổi model, knobs khác giống hệt) → quay lại tweak. Mục đích là thấy tradeoff — configs giống nhau quá → không thấy tradeoff.

Xong → mở `03-cost-calculation.md` để bắt đầu tính cost.
