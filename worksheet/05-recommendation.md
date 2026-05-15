# 05 · Recommendation + Justification — Kết luận & Chuẩn bị Present

> **Mục tiêu**: Chọn 1 config (hoặc combo) nhóm recommend deploy, viết justification ngắn gọn, và chuẩn bị 5 phút present.
>
> **Thời gian**: 10 phút (cuối phần Final) — Pens down lúc 12:00

---

## Bảng số ai cũng tính được. PM giỏi phải **recommend** và **justify**.

Đây là phần quan trọng nhất — phần phân biệt nhóm chỉ làm xong với nhóm thực sự hiểu sản phẩm.

---

## 4 câu hỏi nhóm phải trả lời

Mỗi câu trả lời 2–4 câu. Không lan man, không clichés. Mỗi câu phải justify được bằng số trong bảng so sánh.

### Câu 1 — Recommend config nào?

Trước khi viết, thảo luận 1 phút:

- Recommend 1 config duy nhất chạy quanh năm? Hay 2 configs khác nhau cho mùa thấp / mùa cao?
- Có nên recommend "Smart Mix model theo intent" thay vì pick 1 config cố định không?
- Nếu sếp nói "chỉ deploy 1 config thôi" — chọn cái nào?

```text
Nhóm recommend chiến lược 2-config theo mùa:
  • Mùa thấp điểm (tháng 5–9): Smart Mix ⚡ — DeepSeek V4 Pro + Web selective + Last 5
  • Mùa cao điểm (tháng 10–4): Smart Mix ⚡ giữ nguyên (không upgrade Premium)

Lý do chọn Smart Mix làm "default all-year config": Monthly cost $264 (A) / $1,369 (B)
tiết kiệm 94.1% / 92.4% so với human — margin tốt. Quan trọng hơn, web ON selective
đảm bảo visa info luôn fresh (critical cho tourist quốc tế tránh bị từ chối nhập cảnh).
Quality High từ DeepSeek V4 Pro đủ phục vụ cả tourist phổ thông lẫn khách kỹ tính.

Nếu sếp ép "chỉ deploy 1 config": chọn Smart Mix. Budget Bot rẻ nhưng rủi ro visa
outdated quá cao. Premium Concierge đắt hơn 5× mà không tăng savings đủ để justify
khi Smart Mix đã đủ chất lượng phục vụ 95%+ nhu cầu.
```

### Câu 2 — So với human baseline $0.50/conv → tiết kiệm bao nhiêu? Có đắt hơn human ở chỗ nào không?

```text
Smart Mix tiết kiệm $4,236/tháng (A) và $16,631/tháng (B) so với human baseline:
  • Scenario A: $264 vs $4,500 → tiết kiệm 94.1% ($4,236/tháng)
  • Scenario B: $1,369 vs $18,000 → tiết kiệm 92.4% ($16,631/tháng)
  • Cộng thêm 1 sales agent $450/tháng để handle handoff: total $1,819 (B)
    → vẫn tiết kiệm 89.9% vs $18,000 full human team

Không có config nào đắt hơn human. Tuy nhiên AI không replace 100%: vẫn cần 1 agent
handle Booking (35%) và Complaint (10%) ở Scenario B — đây là cost ẩn không tính trong
AI monthly. Nhưng nhìn tổng thể: 1 agent + AI = $1,819/tháng vs 40 agents = $18,000
→ giảm headcount 97.5%, giữ được service quality cho 90%+ conversations.
```

### Câu 3 — Khi nào nên upgrade / downgrade config?

Trước khi viết, tự hỏi:

- Volume bao nhiêu thì cost AI scale lớn hơn benefit?
- Quality complaint rate bao nhiêu thì biết Budget Bot không đủ?
- Có signal nào báo nên chuyển sang Premium? (mùa cao điểm bắt đầu? customer feedback?)

```text
Nên UPGRADE lên Premium Concierge khi tất cả 3 điều sau xảy ra đồng thời:
  1. Monthly volume > 40,000 conversations (Scenario B kéo dài > 3 tháng liên tiếp)
  2. Quality complaint rate > 3% (khách phàn nàn bot trả lời thiếu chính xác/nuance)
  3. Booking convert rate tăng > 8% khi test A/B Smart Mix vs Premium Concierge
     → chứng minh quality Premium dẫn đến doanh thu tăng đủ để justify +$1,534/tháng extra cost

Nên DOWNGRADE về Budget Bot khi:
  1. Monthly volume < 5,000 conversations (off-season cực thấp)
  2. Revenue per booking < $50 (margin quá mỏng, mọi cost đều phải cắt)
  3. Intent mix thực tế cho thấy > 80% là Guide đơn giản (RAG đủ, không cần web)

Trigger mechanism: Monitor weekly — nếu daily conversations vượt 800 liên tục 7 ngày
→ signal chuẩn bị peak season → review upgrade decision trong 48h.
```

### Câu 4 — Rủi ro lớn nhất của config được chọn?

Trước khi viết, tự hỏi:

- Rủi ro về quality? (visa info outdated? language mismatch?)
- Rủi ro về cost? (provider tăng giá? volume spike?)
- Rủi ro về business? (khách bị bot trả lời sai → bad review → mất khách?)
- Có mitigation plan không?

```text
Rủi ro #1 — Provider lock-in + giá tăng đột ngột (HIGH):
  DeepSeek V4 Pro hiện hưởng promo 75% off đến 31/05/2026 ($0.435/$0.87 thay vì $1.74/$3.48).
  Sau promo, cost Smart Mix tăng ×4 → monthly B từ $1,369 lên ~$5,476. Vẫn rẻ hơn human
  3.3× nhưng margin giảm mạnh. Mitigation: có sẵn fallback sang Gemini 2.5 Flash ($0.30/$2.50)
  — deploy switch A/B trong 24h nếu DeepSeek tăng giá > 50%.

Rủi ro #2 — Web search cho Visa vẫn có thể miss thông tin mới nhất (MEDIUM):
  Tavily index không real-time tuyệt đối — thường lag 24–48h. Nếu chính sách visa thay đổi
  vào buổi chiều, bot vẫn có thể trả lời theo thông tin sáng. Mitigation: thêm disclaimer
  chuẩn trong system prompt: "Always verify entry requirements at official embassy website
  or Vietnam Immigration Department before booking." — giảm liability nếu thông tin lag.

Rủi ro #3 — Volume spike đột ngột (LOW-MEDIUM):
  Viral social media post về Việt Nam → traffic tăng ×10 trong 24h → cost spike $13,690
  trong 1 ngày (Scenario B × 10). Mitigation: set monthly budget cap $3,000 trong API
  dashboard → tự động switch về Budget Bot khi vượt ngưỡng, alert Ops team trong 5 phút.
```

---

## Final answer — Recommendation in 1 paragraph

Tổng hợp 4 câu trên thành 1 paragraph 5–7 câu — đây là phần nhóm sẽ đọc / chiếu khi present.

```text
Nhóm recommend triển khai Smart Mix ⚡ (DeepSeek V4 Pro + Web selective cho Visa/Weather
+ Last 5 history) làm config mặc định quanh năm. Config này tiết kiệm 94% chi phí so với
nhân viên ($264/tháng thấp điểm, $1,369/tháng cao điểm, so với $4,500–$18,000 nếu dùng
người), đồng thời đảm bảo visa info luôn fresh — yếu tố quan trọng nhất vì sai thông tin
visa ảnh hưởng trực tiếp đến trải nghiệm và uy tín agency. Knob ảnh hưởng cost nhất là
model tier (chiếm ~80% tổng cost), nên Smart Mix cân bằng bằng cách dùng Strong model cho
response nhưng Cheap model cho classifier. Rủi ro chính là DeepSeek promo hết hạn 31/05/2026
— đã có fallback plan sang Gemini Flash trong 24h. Không nên upgrade lên Premium Concierge
trừ khi booking convert rate chứng minh được thêm $1,534/tháng cost là worth it.
```

---

## Chuẩn bị Present (5 phút)

Chia 5 phút thành 5 nhịp. 1 người trong nhóm chính phụ trách 1 nhịp. Người còn lại trả lời Q&A.

### Nhịp 0:00 – 0:30 — Base flow + 3 knobs đã chọn

Ai trình bày: **Hoàng Văn Bắc**

Nói gì:

```text
"Chatbot travel agency này có 4 bước core: Intent Classification → Route (5 intent) →
Context Assembly → Response Generation. Nhóm tập trung vào 3 knob quyết định cost:
Model tier, Web search ON/OFF, và History management. Booking và Complaint = handoff
sang người, $0 LLM cost — đây là insight quan trọng ảnh hưởng đến cost calculation."
```

### Nhịp 0:30 – 1:00 — Config overview

Ai trình bày: **Nguyễn Công Hùng**

Nói gì (đọc nhanh tên + knobs 3 configs):

```text
"Nhóm thiết kế 3 configs:
Config 1 — Budget Bot: Gemini Flash-Lite, Web OFF, Last 3 turns → cheapest, fastest.
Config 2 — Smart Mix: DeepSeek V4 Pro, Web ON selective (Visa+Weather), Last 5 → balanced.
Config 3 — Premium Concierge: Claude Sonnet 4.6, Web ON broad, Full history → premium quality.
Ba configs đủ khác biệt để thấy rõ tradeoff cost vs quality."
```

### Nhịp 1:00 – 2:00 — Cost comparison

Ai trình bày: **Bùi Đức Tiến**

Nói gì (chiếu bảng so sánh, highlight rẻ nhất / đắt nhất):

```text
"Nhìn vào bảng so sánh — tất cả 3 configs đều rẻ hơn human baseline rất nhiều.
Rẻ nhất: Budget Bot, $47/tháng mùa cao điểm — rẻ hơn human 381 lần.
Đắt nhất: Premium Concierge, $2,904/tháng — vẫn rẻ hơn human 6.2 lần.
Knob ảnh hưởng cost nhất là model tier — chuyển từ Cheap sang Strong tăng cost 65 lần.
Đáng chú ý: Scenario B không đắt x7 so với A như kỳ vọng, vì peak season có 45%
Booking/Complaint handoff = $0 LLM cost."
```

### Nhịp 2:00 – 3:00 — Key insight

Ai trình bày: **Hoàng Văn Bắc**

Nói gì (knob nào ảnh hưởng cost nhiều nhất + tại sao):

```text
"Key insight: Model tier là knob quan trọng nhất, chiếm ~80% tổng cost.
Đổi từ Gemini Flash-Lite sang Sonnet 4.6: input đắt hơn 30×, output đắt hơn 37.5×.
Web search chỉ thêm $0.008/turn — ảnh hưởng nhỏ hơn nhiều so với model choice.
History chỉ đáng kể ở model đắt + conversation dài: Scenario B Full history vs Last 3
chênh ~$0.012/conv với Sonnet — không đáng kể với Gemini Flash-Lite."
```

### Nhịp 3:00 – 4:30 — Recommendation + justification

Ai trình bày: **Nguyễn Công Hùng** (thường là người mạnh nhất trong nhóm)

Nói gì (đọc paragraph "Final answer" ở trên):

```text
"Nhóm recommend triển khai Smart Mix ⚡ (DeepSeek V4 Pro + Web selective cho Visa/Weather
+ Last 5 history) làm config mặc định quanh năm. Config này tiết kiệm 94% chi phí so với
nhân viên ($264/tháng thấp điểm, $1,369/tháng cao điểm, so với $4,500–$18,000 nếu dùng
người), đồng thời đảm bảo visa info luôn fresh — yếu tố quan trọng nhất vì sai thông tin
visa ảnh hưởng trực tiếp đến trải nghiệm và uy tín agency. Knob ảnh hưởng cost nhất là
model tier (chiếm ~80% tổng cost), nên Smart Mix cân bằng bằng cách dùng Strong model cho
response nhưng Cheap model cho classifier. Rủi ro chính là DeepSeek promo hết hạn 31/05/2026
— đã có fallback plan sang Gemini Flash trong 24h. Không nên upgrade lên Premium Concierge
trừ khi booking convert rate chứng minh được thêm $1,534/tháng cost là worth it."
```

### Nhịp 4:30 – 5:00 — Hardest question prep

Ai trình bày: **Bùi Đức Tiến**

Nhóm dự đoán câu hỏi khó nhất sẽ bị hỏi là gì?

```text
"Tại sao chọn Smart Mix thay vì Budget Bot? Budget Bot rẻ hơn 28× mà vẫn rẻ hơn
human 381× — savings đã quá cao rồi, cần gì phải trả thêm cho Smart Mix?"
```

Câu trả lời sẵn:

```text
"Budget Bot tắt web search → visa info có thể outdated. Travel chatbot phục vụ khách
quốc tế — sai visa policy là rủi ro pháp lý và uy tín, không phải chỉ là UX issue.
1 bad review vì bot cho thông tin visa sai có thể mất 50+ potential bookings → revenue
loss >> $255/tháng tiết kiệm được từ Budget Bot. Smart Mix đảm bảo visa luôn fresh
với chỉ $255/tháng thêm (A) — đây là 'insurance' rẻ nhất agency có thể mua."
```

---

## Q&A — 2 phút sau khi present xong

Sẵn sàng cho 1 câu từ class + 1 câu từ instructor. Không cần lo lắng — nếu chưa biết câu trả lời, nói "đây là điểm nhóm chưa nghĩ đến — sẽ tính lại sau buổi".

**3 câu instructor thường hỏi**:

1. *"Knob nào ảnh hưởng cost nhiều nhất trong config của nhóm? Tại sao?"*
2. *"Nếu provider tăng giá API ×2 → config của nhóm còn sống được không?"*
3. *"So với nhóm X (vừa present trước) — tại sao nhóm bạn chọn khác?"*

Suy nghĩ trước câu trả lời ngắn:

```text
1. Model tier ảnh hưởng nhất — chiếm ~80% total cost. Chứng minh: đổi Gemini Flash-Lite
   ($0.10) sang Sonnet 4.6 ($3.00) = 30× đắt hơn ở input, dù tất cả knob khác giữ nguyên.
   Web search ($0.008/turn) và History chỉ ảnh hưởng ở biên.

2. DeepSeek V4 Pro tăng giá ×2 → Smart Mix monthly B từ $1,369 lên ~$2,300.
   Vẫn rẻ hơn human $18,000 gấp 7.8× → config vẫn sống tốt.
   Nếu tăng ×6 (DeepSeek V4 Pro ngang Sonnet 4.6) → monthly B $8,000 → vẫn rẻ hơn
   human 2.25× → vẫn positive ROI. Breakeven chỉ xảy ra khi API tăng ~13×.

3. (Linh hoạt theo nhóm X — nếu nhóm X chọn Premium: "Chúng tôi thấy 83.9% savings
   của Premium vs 92.4% của Smart Mix không đủ justify chi phí cao hơn 2.1×. Smart Mix
   đủ chất lượng cho 95%+ use cases và rẻ hơn 2× tại Scenario B.")
```

---

## Bảng kiểm cuối cùng — trước 12:00 Pens Down

- [x] Đã trả lời 4 câu PM (Recommend / Savings / Threshold / Risk)
- [x] Final answer paragraph viết gọn (5–7 câu)
- [x] Phân công 5 nhịp present cho mỗi thành viên
- [x] Có sẵn câu trả lời cho 3 câu Q&A dự đoán
- [x] Comparison table có sẵn để chiếu / chuyền tay khi present
- [ ] Repo đã commit + push (sẽ nộp link sau buổi học)

---

## Sau buổi học

1. **Commit + push repo** với tất cả file đã điền.
2. **Dán link repo** vào Discord `#day27-evidence-boards` trước 23:59.
3. **Chuẩn bị cho D28**: peer review giữa các nhóm — sẽ bị hỏi câu chất vấn khó hơn instructor. Polish thêm bảng + recommendation tối nay.

*Hôm nay bạn chứng minh bằng số. Ngày mai bạn bảo vệ bằng logic.*
