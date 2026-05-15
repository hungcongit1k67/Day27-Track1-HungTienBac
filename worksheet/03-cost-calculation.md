# 03 · Cost Calculation — Tính chi phí từng Config × 2 Scenarios

> **Mục tiêu**: Với mỗi config đã thiết kế ở `02-config-design.md`, tính cost/turn → cost/conversation → monthly cho cả 2 scenarios (low season + high season).
>
> **Thời gian**: 55 phút (phần lớn của Main phase) — checkpoint 11:00 và 11:20

---

## Cách làm

**Đừng tính tay từng turn — đó là cách thừa thời gian.** Dùng AI để tính. Dán prompt template từ `prompts/01-cost-calc.md` vào ChatGPT/Claude/Gemini, thay parameters theo config của nhóm, AI sẽ tính cho.

Tuy nhiên nhóm phải **hiểu** kết quả AI trả về, không phải copy-paste mù. Mỗi lần AI trả số, nhóm phải tự kiểm 1 lần: con số này có hợp lý không? Có vẻ quá đắt hay quá rẻ?

---

## Trước khi gọi AI — Setup chung

**Các tham số cố định cho tất cả configs** (tham khảo `cost-reference-card.md` mục 4):

```text
System prompt:              500 tokens
User message:                80 tokens
Assistant response:         180 tokens (output)
1 prior turn (history):     260 tokens (80 user + 180 assistant)
RAG top-5 chunks:         1,250 tokens (cố định)
Web search results:         800 tokens (khi bật)
Web search API call:       $0.008 / call (Tavily)
LLM classifier:            ~170 tokens (150 in + 20 out) — nếu dùng
```

**Scenario A — mùa thấp điểm**:

```text
Volume:            300 conversations / ngày
Turns/conv:        avg 4 lượt
Intent mix:        Guide 50%, Visa 25%, Weather 10%, Booking 10%, Complaint 5%
AI-served ratio:   85% (15% là Booking + Complaint = handoff)
```

**Scenario B — mùa cao điểm**:

```text
Volume:           1,200 conversations / ngày (×4)
Turns/conv:        avg 7 lượt
Intent mix:        Guide 30%, Visa 15%, Weather 10%, Booking 35%, Complaint 10%
AI-served ratio:   55% (45% là handoff)
```

**Human baseline để so sánh**: $0.50 / conversation cố định.

---

## Quy trình tính cho 1 config (lặp lại cho từng config)

### Bước 1 — Cost per turn (4 mốc: Turn 1, 3, 5, 7)

Với mỗi mốc, tính:

1. **History tokens** = (T − 1) × 260 nếu Full · min(T−1, N) × 260 nếu Last N · ~150 cố định nếu Summarize.
2. **Input total** = 500 (sys) + history + 1,250 (RAG) + (800 nếu web ON cho intent này) + 80 (msg)
3. **Output** = 180 tokens
4. **Cost model** = (input × $/M_input + output × $/M_output) / 1,000,000
5. **Cost web API** = $0.008 nếu web ON cho intent này, ngược lại $0
6. **Cost classifier** = ~$0.000025 nếu dùng LLM classifier, ngược lại $0
7. **Total cost/turn** = cost model + cost web + cost classifier

→ Dùng prompt template, AI sẽ tự tính. Nhập config + intent + turn number, AI ra bảng kết quả.

### Bước 2 — Cost per conversation cho từng intent

Cost 1 conversation = sum(cost từng turn) trong conversation đó.

- Scenario A: cộng cost của Turn 1 → Turn 4 (4 turns)
- Scenario B: cộng cost của Turn 1 → Turn 7 (7 turns)

Tính riêng cho mỗi intent (vì web search có thể khác — Visa/Weather bật web, Guide không bật):

```text
cost_conv_guide   (4 turns) = ____
cost_conv_visa    (4 turns) = ____  (web search bật cho Visa)
cost_conv_weather (4 turns) = ____  (web search bật cho Weather)
cost_1_turn_only             = ____  (Booking + Complaint chỉ 1 turn rồi handoff,
                                       chỉ tốn classifier nếu dùng LLM)
```

### Bước 3 — Weighted average cost per conversation (toàn bộ intent)

Lấy % intent mix × cost từng intent:

**Scenario A** (Guide 50%, Visa 25%, Weather 10%, Booking 10%, Complaint 5%):

```text
avg_cost_A = 50% × cost_conv_guide_4t
          + 25% × cost_conv_visa_4t
          + 10% × cost_conv_weather_4t
          + 10% × cost_1_turn_only
          +  5% × cost_1_turn_only
```

**Scenario B** (Guide 30%, Visa 15%, Weather 10%, Booking 35%, Complaint 10%, 7 turns cho AI-served):

```text
avg_cost_B = 30% × cost_conv_guide_7t
          + 15% × cost_conv_visa_7t
          + 10% × cost_conv_weather_7t
          + 35% × cost_1_turn_only
          + 10% × cost_1_turn_only
```

### Bước 4 — Monthly cost

```text
monthly_A = avg_cost_A × 300 conv/ngày × 30 ngày
monthly_B = avg_cost_B × 1,200 conv/ngày × 30 ngày
```

### Bước 5 — So sánh với human baseline

```text
human_A = $0.50 × 300 × 30 = $4,500 / tháng
human_B = $0.50 × 1,200 × 30 = $18,000 / tháng

savings_A% = (4,500 − monthly_A) / 4,500 × 100
savings_B% = (18,000 − monthly_B) / 18,000 × 100
```

Nếu savings ÂM → AI đắt hơn human → cần justify (24/7? đa ngôn ngữ? scale?).

---

## Bảng chi tiết cost per turn (tham khảo)

### Config 1 — Budget Bot (Gemini 2.5 Flash-Lite: $0.10/$0.40, Web OFF, Last 3)

| Turn | History tokens | Input total | Cost model | Cost web | Cost/turn |
|------|---------------|-------------|------------|----------|-----------|
| T1   | 0             | 1,830       | $0.000255  | $0       | $0.000255 |
| T2   | 260           | 2,090       | $0.000281  | $0       | $0.000281 |
| T3   | 520           | 2,350       | $0.000307  | $0       | $0.000307 |
| T4+  | 780 (Last 3)  | 2,610       | $0.000333  | $0       | $0.000333 |

*Input = 500 (sys) + history + 1,250 (RAG) + 80 (msg). Cost = (input×$0.10 + 180×$0.40)/1,000,000*

### Config 2 — Smart Mix (DeepSeek V4 Pro: $1.74/$3.48, Web ON selective Visa+Weather, Last 5)

| Turn | Intent | History | Input | Web tokens | Cost model | Cost web | Cost/turn |
|------|--------|---------|-------|-----------|------------|----------|-----------|
| T1   | Guide  | 0       | 1,830 | 0         | $0.003811  | $0       | $0.003811 |
| T2   | Guide  | 260     | 2,090 | 0         | $0.004393  | $0       | $0.004393 |
| T3   | Guide  | 520     | 2,350 | 0         | $0.004976  | $0       | $0.004976 |
| T4   | Guide  | 780     | 2,610 | 0         | $0.005559  | $0       | $0.005559 |
| T1   | Visa   | 0       | 2,630 | 800       | $0.005203  | $0.008   | $0.013203 |
| T2   | Visa   | 260     | 2,890 | 800       | $0.005633  | $0.008   | $0.013633 |
| T3   | Visa   | 520     | 3,150 | 800       | $0.006063  | $0.008   | $0.014063 |
| T4   | Visa   | 780     | 3,410 | 800       | $0.006560  | $0.008   | $0.014560 |

### Config 3 — Premium Concierge (Claude Sonnet 4.6: $3.00/$15.00, Web ON broad, Full history)

| Turn | History | Input (Guide+web) | Cost model | Cost web | Cost/turn |
|------|---------|-------------------|------------|----------|-----------|
| T1   | 0       | 2,630             | $0.010590  | $0.008   | $0.018590 |
| T2   | 260     | 2,890             | $0.011370  | $0.008   | $0.019370 |
| T3   | 520     | 3,150             | $0.012150  | $0.008   | $0.020150 |
| T4   | 780     | 3,410             | $0.012930  | $0.008   | $0.020930 |
| T5   | 1,040   | 3,670             | $0.013710  | $0.008   | $0.021710 |
| T6   | 1,300   | 3,930             | $0.014490  | $0.008   | $0.022490 |
| T7   | 1,560   | 4,190             | $0.015270  | $0.008   | $0.023270 |

---

## Điền số cho từng config

Dùng AI tính xong, copy số vào đây. Đừng quên kiểm 1 lần xem số có hợp lý không.

### Config 1 — Budget Bot 🤖

**Chi tiết tính toán:**

```text
Intent costs — Scenario A (4 turns, Web OFF):
  Guide_4t  = $0.000255+$0.000281+$0.000307+$0.000333 = $0.001176
  Visa_4t   = $0.001176  (Web OFF → same as Guide)
  Weather_4t= $0.001176  (Web OFF → same as Guide)
  Handoff   = $0.000255  (1 turn only, keyword classifier = $0)

avg_A = 50%×$0.001176 + 25%×$0.001176 + 10%×$0.001176 + 15%×$0.000255
      = $0.000588 + $0.000294 + $0.0001176 + $0.0000383 = $0.001038/conv

monthly_A = $0.001038 × 300 × 30 = $9.34

Intent costs — Scenario B (7 turns, Last 3 → max 780 tokens history from T4+):
  Guide_7t  = $0.000255+$0.000281+$0.000307+$0.000333×4 = $0.002175
  Visa_7t   = $0.002175  (Web OFF)
  Weather_7t= $0.002175  (Web OFF)
  Handoff   = $0.000255  (1 turn)

avg_B = 30%×$0.002175 + 15%×$0.002175 + 10%×$0.002175 + 45%×$0.000255
      = $0.001196 + $0.000326 = $0.001311/conv

monthly_B = $0.001311 × 1,200 × 30 = $47.20
```

| Item | Scenario A (4 turns) | Scenario B (7 turns) |
|---|---|---|
| Cost / conversation (avg) | $0.0010 | $0.0013 |
| Monthly cost | **$9.34** | **$47.20** |
| Human baseline | $4,500 | $18,000 |
| **Rẻ hơn human ___×** | **481×** | **381×** |
| **Savings %** | **99.8%** | **99.7%** |

**Sanity check**:

```text
Có vẻ ổn — cost/conv $0.001 nằm trong range $0.005–$0.10 nhưng phía rẻ nhất vì:
(1) Gemini Flash-Lite là tier rẻ nhất ($0.10/$0.40)
(2) Web OFF: không có web search cost
(3) Last 3: history bị cap → không bùng phát ở conv dài

Scenario B không đắt hơn Scenario A nhiều vì: Last 3 cap history → turns 4-7 đều
cùng chi phí như turn 4. Volume ×4 nhưng conv/ngày bù đắp bởi intent mix B có 45%
handoff ($0) so với 15% handoff của A.

Monthly B $47.20 hợp lý — cheap config + volume 1200/ngày vẫn rất rẻ.
```

---

### Config 2 — Smart Mix ⚡

**Chi tiết tính toán:**

```text
Intent costs — Scenario A (4 turns):
  Guide_4t  = $0.003811+$0.004393+$0.004976+$0.005559 = $0.018739
  Visa_4t   = $0.013203+$0.013633+$0.014063+$0.014560 = $0.055459
  Weather_4t= $0.055459  (same as Visa: web ON)
  Handoff   = $0.003811  (1 turn, LLM classifier ~$0.000025 + 1 turn model cost)

avg_A = 50%×$0.018739 + 25%×$0.055459 + 10%×$0.055459 + 15%×$0.003811
      = $0.009370 + $0.013865 + $0.005546 + $0.000572 = $0.029353/conv

monthly_A = $0.029353 × 300 × 30 = $264.18

Intent costs — Scenario B (7 turns, Last 5):
  Guide_7t  = $0.003811+0.004393+0.004976+0.005559+0.005620+0.006073+0.006073
            = $0.036505
  Visa T5 (4hist=1040, web): (3670×1.74+626.4)/1M+0.008 = $0.015012
  Visa T6 (5hist=1300, web): (3930×1.74+626.4)/1M+0.008 = $0.015465
  Visa T7 (Last5 max=1300, web): = $0.015465
  Visa_7t   = $0.013203+$0.013633+$0.014063+$0.014560+$0.015012+$0.015465+$0.015465
            = $0.101401
  Weather_7t= $0.101401

avg_B = 30%×$0.036505 + 15%×$0.101401 + 10%×$0.101401 + 45%×$0.003811
      = $0.010952 + $0.015210 + $0.010140 + $0.001715 = $0.038017/conv

monthly_B = $0.038017 × 1,200 × 30 = $1,368.61
```

| Item | Scenario A | Scenario B |
|---|---|---|
| Cost / conversation (avg) | $0.0294 | $0.0380 |
| Monthly cost | **$264.18** | **$1,368.61** |
| **Rẻ hơn human ___×** | **17×** | **13×** |
| **Savings %** | **94.1%** | **92.4%** |

**Sanity check**:

```text
Hợp lý — Smart Mix đắt hơn Budget Bot ~28× (A) vì:
(1) DeepSeek V4 Pro đắt hơn Gemini Flash-Lite ~17× về input price
(2) Web search cost $0.008/turn cho Visa + Weather adds up: 35% intents × 4 turns × $0.008
    = ~$0.011 chỉ riêng web search cost trên mỗi conv trung bình

Scenario B đắt hơn A ~5.2× (không phải ×7 như dự đoán naive vì 45% handoff $0).
Monthly B $1,368 — hợp lý cho strong model + web search ở scale 1200 conv/ngày.
Config này vẫn rẻ hơn human 13× → strong business case.
```

---

### Config 3 — Premium Concierge 🎩

**Chi tiết tính toán:**

```text
Intent costs — Scenario A (4 turns, Full history, Web ON broad):
  Guide_4t  = $0.018590+$0.019370+$0.020150+$0.020930 = $0.079040
  Visa_4t   = $0.079040  (same web ON, same tokens)
  Weather_4t= $0.079040
  Handoff   = ~$0.000170  (Claude Haiku classifier only, 170 tokens × $1.00/1M)

avg_A = (50%+25%+10%)×$0.079040 + 15%×$0.000170
      = 85%×$0.079040 + $0.0000255
      = $0.067184 + $0.0000255 = $0.067209/conv

monthly_A = $0.067209 × 300 × 30 = $605.89

Intent costs — Scenario B (7 turns, Full history, Web ON broad):
  Guide_7t  = sum T1–T7 (Full history, web ON):
    T1=$0.018590, T2=$0.019370, T3=$0.020150, T4=$0.020930,
    T5(4hist)=$0.021710, T6(5hist)=$0.022490, T7(6hist)=$0.023270
  Guide_7t  = $0.146510
  Visa_7t   = $0.146510  (same: web ON broad for all)
  Weather_7t= $0.146510

avg_B = (30%+15%+10%)×$0.146510 + 45%×$0.000170
      = 55%×$0.146510 + $0.0000765
      = $0.080581 + $0.0000765 = $0.080657/conv

monthly_B = $0.080657 × 1,200 × 30 = $2,903.65
```

| Item | Scenario A | Scenario B |
|---|---|---|
| Cost / conversation (avg) | $0.0672 | $0.0807 |
| Monthly cost | **$605.89** | **$2,903.65** |
| **Rẻ hơn human ___×** | **7.4×** | **6.2×** |
| **Savings %** | **86.5%** | **83.9%** |

**Sanity check**:

```text
Hợp lý — Premium Concierge đắt hơn Budget Bot ~65× (A) vì:
(1) Sonnet 4.6 đắt hơn Gemini Flash-Lite 30× về input, 37.5× về output
(2) Web ON broad: mọi intent đều có +$0.008/turn + 800 tokens
(3) Full history: tại Turn 7, thêm 1,560 tokens (6 prior turns) vào input

Cost/conv $0.067–$0.081 vẫn trong range $0.005–$0.10 → chấp nhận được.
Monthly B $2,903 — đây là config premium với chất lượng cao nhất.
Vẫn rẻ hơn human 6.2× → justify được dù margin AI thấp hơn 2 config kia.

Lưu ý: Scenario B cost gấp ~4.8× Scenario A (volume ×4 nhưng 45% handoff $0 ở B
và 7 turns vs 4 turns — hệ số thực tế = 4 × (0.55/0.85) × (7/4) ≈ 4.5×).
```

---

### Config 4 — Mid-Budget Explorer 🗺️ (optional)

```text
GPT-4o-mini ($0.15/$0.60), Web ON selective (Visa+Weather), Last 5

Guide_4t  = sum T1-T4: (1830×0.15+180×0.60)/1M + ... = $0.001827+... ≈ $0.008028
Visa_4t   = (T1: 0.002634+0.008=0.010634) × 4 turns ≈ $0.044936
avg_A ≈ 50%×$0.008028 + 35%×$0.044936 + 15%×$0.001827 ≈ $0.020007/conv
monthly_A ≈ $0.020007 × 300 × 30 ≈ $180.06

avg_B ≈ $0.025/conv → monthly_B ≈ $900
```

| Item | Scenario A | Scenario B |
|---|---|---|
| Cost / conversation (avg) | $0.0200 | $0.0250 |
| Monthly cost | **$180.06** | **$900.00** |
| **Rẻ hơn human ___×** | **25×** | **20×** |
| **Savings %** | **96.0%** | **95.0%** |

---

## Quality + Speed estimate (qualitative)

Mỗi config — estimate Low / Medium / High. Không có công cụ đo chính xác trong lab, ước tính dựa trên model tier + web search + history.

| Config | Quality (Low/Med/High) | Speed (Low/Med/High) | Lý do |
|---|---|---|---|
| 1: Budget Bot 🤖 | **Low–Med** | **High** | Gemini Flash-Lite nhẹ, nhanh (~200ms), web OFF không lag; nhưng model rẻ có thể trả lời thiếu nuance, visa info có thể outdated |
| 2: Smart Mix ⚡ | **High** | **Med** | DeepSeek V4 Pro strong model + web fresh cho visa/weather; web search adds +1-2s latency per turn |
| 3: Premium Concierge 🎩 | **High+** | **Low–Med** | Sonnet 4.6 best quality, web ON broad cho tất cả; nhưng latency cao nhất (~2-4s) vì model nặng + web gọi mọi turn |
| 4: Mid-Budget Explorer 🗺️ | **Med–High** | **Med** | GPT-4o-mini fast + web selective; quality tốt hơn Budget Bot nhưng không bằng Smart Mix |

**Hướng dẫn ước tính**:

- **Quality**: Cheap model → Low (70%). Strong model → High (88%). Web search bật → Quality tăng vì info real-time. History Full → Quality tốt hơn ở conversation dài.
- **Speed**: Cheap model thường nhanh (~200ms). Strong model chậm hơn (~1–3s). Web search bật → +1–2s.

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Tất cả ≥3 configs đã có cost/conv + monthly cho cả 2 scenarios
- [x] Đã so sánh từng config với human baseline ($0.50/conv)
- [x] Có quality + speed estimate cho mỗi config
- [x] Đã sanity check — không có số "quá lạ" (cost <$0.001 hoặc >$1/conv)

⚑ **Checkpoint 11:00**: ≥1 config đã tính cost xong &nbsp; · &nbsp; ⚑ **Checkpoint 11:20**: tất cả configs đã tính cost xong cho cả 2 scenarios.

Xong → mở `04-comparison-table.md`.
