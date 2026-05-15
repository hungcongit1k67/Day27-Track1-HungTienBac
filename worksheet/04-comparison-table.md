# 04 · Comparison Table — Bảng so sánh đầy đủ

> **Mục tiêu**: Tổng hợp tất cả số đã tính ở `03-cost-calculation.md` thành 1 bảng so sánh duy nhất — đây là artifact chính nhóm sẽ present.
>
> **Thời gian**: 10 phút (đầu phần Final)

---

## Vì sao có bảng so sánh?

Khi sếp hỏi "Nên deploy config nào?", bạn cần đặt lên bàn **1 bảng** thay vì đọc 3 báo cáo riêng. Bảng so sánh đầy đủ cho phép so sánh thẳng từng dòng, dễ nhìn ra tradeoff.

---

## Bảng chính

| | Config 1 | Config 2 | Config 3 | Config 4 |
|---|---|---|---|---|
| **Tên** | Budget Bot 🤖 | Smart Mix ⚡ | Premium Concierge 🎩 | Mid-Budget Explorer 🗺️ |
| **① Model** | Gemini 2.5 Flash-Lite ($0.10/$0.40) | DeepSeek V4 Pro ($1.74/$3.48) | Claude Sonnet 4.6 ($3.00/$15.00) | GPT-4o-mini ($0.15/$0.60) |
| **② Web search** | OFF | ON selective (Visa + Weather) | ON broad (Visa + Weather + Guide) | ON selective (Visa + Weather) |
| **③ History** | Last 3 | Last 5 | Full history | Last 5 |
| **Intent classifier** | Keyword ($0) | Gemini Flash-Lite (~$0.000025) | Claude Haiku 4.5 (~$0.000170) | Keyword ($0) |
| **Cost / conv (Scenario A — 4 turns)** | $0.0010 | $0.0294 | $0.0672 | $0.0200 |
| **Cost / conv (Scenario B — 7 turns)** | $0.0013 | $0.0380 | $0.0807 | $0.0250 |
| **Monthly A** (300 conv/day × 30) | **$9.34** | **$264** | **$606** | **$180** |
| **Monthly B** (1,200 conv/day × 30) | **$47** | **$1,369** | **$2,904** | **$900** |
| **vs human $4,500/mo (A)** | rẻ **481×** | rẻ **17×** | rẻ **7.4×** | rẻ **25×** |
| **vs human $18,000/mo (B)** | rẻ **381×** | rẻ **13×** | rẻ **6.2×** | rẻ **20×** |
| **Savings % (A)** | **99.8%** | **94.1%** | **86.5%** | **96.0%** |
| **Savings % (B)** | **99.7%** | **92.4%** | **83.9%** | **95.0%** |
| **Quality estimate** | Low–Med | **High** | **High+** | Med–High |
| **Speed estimate** | **High** (~200ms) | Med (~1–2s) | Low–Med (~2–4s) | Med (~1–2s) |
| **Điểm yếu chính** | Visa info có thể outdated; bot quên context sau 3 turns | DeepSeek data residency concern; web cost tăng nếu Visa % cao | Đắt nhất; latency cao; margin mỏng nếu API tăng giá | GPT-4o-mini quality tốt nhưng không bằng DeepSeek V4 Pro |
| **Best for** | Mùa thấp điểm, FAQ đơn giản, startup budget siết | Balanced mọi mùa, cần visa/weather fresh, team kỹ thuật tốt | Mùa cao điểm, khách VIP, booking convert rate cao | Agency muốn OpenAI ecosystem, tránh phụ thuộc DeepSeek |

---

## Quan sát nhanh từ bảng

Trước khi sang file recommendation, trả lời 4 câu — đây là material để present:

### Câu 1 — Config rẻ nhất là gì? Đắt nhất là gì?

```text
Rẻ nhất: Budget Bot 🤖 — monthly B = $47/tháng
Đắt nhất: Premium Concierge 🎩 — monthly B = $2,904/tháng
Chênh: 62× lần

Tuy nhiên cả 4 config đều rẻ hơn human baseline rất nhiều (6-481× tùy config).
Ngay cả config đắt nhất (Premium Concierge) vẫn tiết kiệm 83.9% so với thuê nhân viên.
→ "Nên dùng config nào?" không phải câu hỏi "config nào rẻ nhất" mà là
"config nào cho ROI tốt nhất tính trên quality + business outcome?"
```

### Câu 2 — Knob nào ảnh hưởng cost nhiều nhất?

So sánh các config khác nhau ở knob nào, chênh bao nhiêu. Thường: model tier > history > web search.

```text
Knob ảnh hưởng lớn nhất: MODEL TIER (theo thứ tự giảm dần)

1. Model tier: Budget Bot ($0.10/$0.40) vs Premium Concierge ($3.00/$15.00)
   → Input đắt hơn 30×, output đắt hơn 37.5×
   → Monthly A chênh $605.89 - $9.34 = $596.55 (64× difference)
   → Đây là knob quan trọng nhất, ảnh hưởng cost nhất

2. Web search: Config 2 vs Config 1 (cùng model scale)
   → Web ON selective cho Visa + Weather (35% intents, avg 4 turns)
   → Thêm ~$0.008 × 35% × 4 turns = $0.0112 per avg conv
   → Smart Mix đắt hơn Budget Bot khoảng 28× nhưng phần lớn do model,
      web search chỉ đóng góp ~$8/tháng trong scenario A

3. History: Last 3 vs Full history (cùng model)
   → Scenario A (4 turns): Last 3 vs Full history chênh ~$0.001/conv (không đáng kể ở cheap model)
   → Scenario B (7 turns): Full history thêm 4 prior turns × 260 tokens × $3.00/1M
     = ~$0.003/turn × 4 turns = $0.012 thêm/conv cho Sonnet
   → History knob quan trọng hơn ở model đắt + conversation dài (Scenario B Premium)
```

### Câu 3 — Tại sao Scenario B không đắt ×7 lần Scenario A?

Volume Scenario B = ×4 lần Scenario A. Turns dài hơn (7 vs 4 = ×1.75). Mong đợi monthly B ≈ A × 7. Thực tế có thể thấp hơn vì sao?

```text
Thực tế: monthly B / monthly A = $1,369/$264 = 5.2× (Config 2) — thấp hơn ×7 kỳ vọng.

Lý do: Intent mix Scenario B có 45% là Booking + Complaint = handoff = $0 LLM cost,
so với chỉ 15% handoff ở Scenario A. Phần AI-served thực sự:
  - Scenario A: 85% × 300 × 30 = 7,650 conv cần LLM/tháng
  - Scenario B: 55% × 1,200 × 30 = 19,800 conv cần LLM/tháng
  → Ratio AI-served: 19,800 / 7,650 = 2.6× (không phải ×7)
  → Cộng thêm turns dài hơn 7/4 = 1.75× → tổng: 2.6 × 1.75 ≈ 4.5×
  → Sai số so với 5.2× thực tế: do history tokens tích lũy trong Scenario B (Last 5/Full)

Insight: Volume spike ×4 không có nghĩa là cost spike ×4 — vì peak season kéo theo
nhiều booking intent hơn (handoff) và ít guide/visa intent (tỉ lệ %).
```

### Câu 4 — Có config nào AI đắt hơn human không?

So sánh monthly từng config với human baseline ($4,500 cho A, $18,000 cho B). Nếu AI rẻ hơn → savings %. Nếu đắt hơn → cần justify.

```text
Không có config nào AI đắt hơn human — tất cả 4 configs đều rẻ hơn đáng kể.

Config đắt nhất (Premium Concierge) tốn $2,904/tháng (B) vs human $18,000/tháng
→ Tiết kiệm $15,096/tháng (83.9%). Nếu Anthropic tăng giá API ×3 → Premium Concierge
tốn ~$8,712/tháng (B) — vẫn rẻ hơn human $18,000/tháng. API phải tăng ×6.2× thì
Premium Concierge mới đắt hơn human ở Scenario B → margin safety buffer lớn.

Tuy nhiên: AI không replace 100% nhân viên. 1 sales agent vẫn cần để handle handoff
(Booking 35%/Complaint 10% ở Scenario B). Chi phí thực tế = AI cost + 1 agent × $450/tháng.
→ Total Scenario B với Smart Mix: $1,369 + $450 = $1,819/tháng — vẫn rẻ hơn team
nhân viên $18,000 gấp 9.9×. AI thắng ở: 24/7 availability, đa ngôn ngữ (EN/ZH/KO/JA),
handle volume peak tức thì không cần hire.
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Bảng đầy đủ — không còn ô trống
- [x] Đã có 4 câu trả lời cho 4 quan sát ở trên
- [x] Nhóm đồng thuận về số trong bảng (đã sanity check)

Xong → mở `05-recommendation.md` để viết recommendation cuối + chuẩn bị present.
