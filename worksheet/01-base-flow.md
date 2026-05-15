# 01 · Base Flow + Chốt 3 Knobs

> **Mục tiêu**: Hiểu chatbot hoạt động ra sao ở mức base (không chọn config gì) — và xác định 3 knobs nhóm sẽ tweak ở các bước sau.
>
> **Thời gian**: 7 phút (trong 15 phút phần Setup)

---

## Bước 1 — Đọc base flow trong cost reference card

Mở file `cost-reference-card.md` ở phần **2. Base Flow** — xem flow chatbot mặc định. Đây là cấu trúc mọi config sẽ build dựa trên.

Đọc xong, tự kiểm tra hiểu:

- Khi tourist gửi tin nhắn, AI làm gì đầu tiên?
- 5 intent dẫn đến 5 hành động khác nhau — hành động nào tốn LLM, hành động nào không?
- Sau khi route, AI ráp gì lại để generate response?

Nếu chưa hiểu → quay lại đọc lại 1 lần nữa. Đừng đi tiếp khi còn mơ hồ.

---

## Bước 2 — Vẽ lại flow theo cách hiểu của nhóm

Vẽ flow ra giấy hoặc trên bảng (1 thành viên vẽ, cả nhóm góp ý). Có thể dùng ASCII đơn giản:

```text
Tourist nhắn tin
      │
      ▼
┌─ INTENT CLASSIFICATION ───────────────────────────────┐
│  Bot phân tích ý định → map vào 1 trong 5 intent      │
│  Options: Keyword match ($0) hoặc LLM classifier      │
│  (~$0.000035/call, nhanh hơn, chính xác hơn)          │
└────────┬──────────────────────────────────────────────┘
         │
    ┌────┼──────┬──────────┬────────────┐
    ▼    ▼      ▼          ▼            ▼
  Visa  Guide  Weather  Booking    Complaint
    │    │       │          │            │
    ▼    ▼       ▼          ▼            ▼
┌────────────────────┐  ┌──────────┐  ┌──────────┐
│  KNOWLEDGE LOOKUP  │  │ HANDOFF  │  │ ESCALATE │
│  RAG: top-5 chunks │  │  Sales   │  │ Manager  │
│  = 1,250 tokens    │  │ ($0 LLM) │  │ ($0 LLM) │
│  + Web search?     │  └──────────┘  └──────────┘
│  = +800 tokens     │
│  + $0.008/query    │
└────────┬───────────┘
         │
         ▼
┌─ CONTEXT ASSEMBLY ────────────────────────────────────┐
│  System prompt (500 tokens)                            │
│  + History (Last 3/5/Full × 260 tokens/turn)           │
│  + RAG top-5 chunks (1,250 tokens)                     │
│  + Web search results (800 tokens nếu bật)             │
│  + User message (80 tokens)                            │
└────────┬──────────────────────────────────────────────┘
         │
         ▼
┌─ RESPONSE GENERATION ─────────────────────────────────┐
│  Model tạo câu trả lời (180 tokens output avg)         │
│  Cost = (input tokens × $/M_in + output × $/M_out)     │
│         ÷ 1,000,000                                    │
└───────────────────────────────────────────────────────┘
```

Khi vẽ, đảm bảo flow có 4 điểm:

1. **Intent classification** — phân loại ý định
2. **Route theo intent** — 5 nhánh đi đâu (RAG / Web search / Handoff / Escalate)
3. **Context assembly** — ráp system prompt + history + RAG + web (nếu bật) + user msg
4. **Response generation** — model tạo câu trả lời

Nếu nhóm vẽ thiếu 1 trong 4 bước → bổ sung trước khi đi tiếp.

---

## Bước 3 — Xác định 3 Knobs

3 knobs là 3 quyết định thiết kế nhóm có thể tweak. Mỗi config nhóm thiết kế = 1 bộ chọn tại 3 knobs này.

Trước khi điền vào ô bên dưới, đọc nhanh mục **3. Decision Points** của `cost-reference-card.md`. Sau đó tự hỏi:

- Knob 1 — Model tier: model rẻ và model mạnh chênh bao nhiêu lần? Có thể mix theo intent không?
- Knob 2 — Web search: intent nào *cần* real-time? intent nào không cần?
- Knob 3 — History: 7 lượt chat cuối đắt hay rẻ? Cắt history có rủi ro gì?

### Knob 1 — Model tier

**Câu hỏi:** Chất lượng câu trả lời ở mức nào?

Options:

```text
□ Cheap        (Gemini Flash-Lite / DeepSeek V4 Flash / GPT-4o-mini)
□ Mid          (Gemini Flash / Claude Haiku 4.5)
□ Strong       (DeepSeek V4 Pro / Claude Sonnet 4.6)
□ Premium      (Claude Opus 4.7 / GPT-5.5)
☑ Mix          (model khác nhau cho intent khác nhau — viết rõ)
```

**Câu hỏi gợi mở cho nhóm** (trả lời trước khi chọn):

- Mục tiêu chính là chi phí thấp hay chất lượng cao?
- Tourist hỏi câu phức tạp hay đơn giản hơn?
- Có nên dùng cheap cho phân loại + strong cho trả lời không?

```text
Suy nghĩ của nhóm:
- Nhóm quyết định thử 3 mức độ khác nhau để so sánh tradeoff rõ ràng.
- Config 1 (Budget): Gemini 2.5 Flash-Lite cho tất cả — rẻ nhất, phù hợp mùa thấp điểm.
- Config 2 (Smart Mix): Gemini Flash-Lite (classifier) + DeepSeek V4 Pro (response) —
  dùng đúng mức "trí thông minh" cho đúng task, giữ cost hợp lý nhưng chất lượng cao.
- Config 3 (Premium): Claude Sonnet 4.6 toàn bộ — quality cao nhất cho mùa cao điểm.
- Insight quan trọng: classifier chỉ tốn ~170 tokens ($0.000035), còn response mới
  tốn chính. → Nên invest vào response model nhiều hơn classifier model.
```

### Knob 2 — Web search

**Câu hỏi:** Có cần thông tin real-time không?

Options:

```text
□ OFF              (chỉ dùng RAG — knowledge base có sẵn)
☑ ON selective    (bật cho 1–2 intent cần real-time: Visa + Weather)
□ ON broad         (bật cho hầu hết intent)
```

**Câu hỏi gợi mở:**

- Visa policy đổi mỗi tháng — RAG có đủ không?
- Weather là thông tin real-time tự nhiên — không có lựa chọn khác đúng không?
- Web search tốn $0.008/call + 800 tokens — bật bừa có lợi không?

```text
Suy nghĩ của nhóm:
- Visa/Policy: PHẢI bật web search. Chính sách visa Việt Nam thay đổi theo hiệp định
  ngoại giao, thời hạn exemption đổi → RAG 40 articles không đủ tươi để tin tưởng.
  Trả lời sai về visa có thể khiến khách bị từ chối nhập cảnh → rủi ro nghiêm trọng.
- Weather/Event: PHẢI bật web search. Thời tiết real-time — không có RAG nào cover được.
- Guide/Destination: OFF — KB 15 articles đủ tốt cho info không thay đổi (địa điểm,
  văn hóa, ẩm thực). Bật web search cho Guide = tốn tiền không cần thiết.
- Booking + Complaint: $0 LLM cost (handoff) — web search không áp dụng.
→ Quyết định: ON selective cho Visa + Weather. Config 3 (Premium) có thể bật broad
  để thêm context cho Guide nếu budget cho phép.
```

### Knob 3 — History management

**Câu hỏi:** Chatbot cần nhớ bao nhiêu context của conversation?

Options:

```text
□ Last 3 turns        (nhẹ nhất, dễ quên)
☑ Last 5 turns        (cân bằng)
□ Full history        (nhớ tất cả, đắt nhất ở conv dài)
□ Summarize every 5   (nâng cao — cần 1 LLM call phụ để tóm tắt)
```

**Câu hỏi gợi mở:**

- Tourist hay nói "tôi đã nói budget là $500 ở turn 1" rồi turn 7 hỏi gợi ý — nếu quên thì sao?
- Scenario A trung bình 4 lượt → full history có tốn nhiều không?
- Scenario B trung bình 7 lượt → mỗi turn thêm 260 tokens — tổng thêm bao nhiêu?

```text
Suy nghĩ của nhóm:
- Last 3 (Config 1 Budget): phù hợp với conversation ngắn, đơn giản. Rủi ro: tourist
  đề cập budget ở turn 1, đến turn 4 bot quên → gợi ý tour đắt hơn yêu cầu.
- Last 5 (Config 2 Smart Mix): bao phủ 90% Scenario A (4 turns), và phần lớn Scenario B.
  Đây là điểm cân bằng tốt — không tốn nhiều cost nhưng đủ context thực tế.
- Full history (Config 3 Premium): với 7 turns, full history thêm tối đa 6 × 260 = 1,560
  tokens vào input. Đắt hơn Last 5 nhưng đảm bảo không mất context → phù hợp premium.
- Scenario B: mỗi turn thêm 260 tokens. Turn 7 với Full history = 6 × 260 = 1,560 extra
  tokens so với Turn 1. Với model rẻ ($0.10/1M input) chênh ~$0.00016/turn — không đáng kể.
  Với model đắt (Sonnet $3.00/1M input) chênh ~$0.0047/turn — cộng dồn 7 turns đáng cân nhắc.
```

---

## Bước 4 — Sơ bộ nhóm muốn thử những combo nào?

Chưa cần quyết định cuối cùng. Chỉ cần phác thảo: nhóm dự định thử ít nhất 3 combo khác nhau. Càng khác nhau, càng dễ thấy tradeoff.

**Combo 1 (định hướng cheap)**:

```text
Model: Gemini 2.5 Flash-Lite (Cheap)    Web: OFF    History: Last 3    (Tên dự kiến: "Budget Bot")
```

**Combo 2 (định hướng balanced / smart mix)**:

```text
Model: Flash-Lite (classifier) + DeepSeek V4 Pro (response)    Web: ON selective (Visa + Weather)    History: Last 5    (Tên dự kiến: "Smart Mix")
```

**Combo 3 (định hướng premium)**:

```text
Model: Claude Sonnet 4.6 (Strong)    Web: ON broad (Visa + Weather + Guide)    History: Full    (Tên dự kiến: "Premium Concierge")
```

**Combo 4** (optional — nếu nhóm có ý tưởng khác):

```text
Model: GPT-4o-mini (Cheap)    Web: ON selective (Visa + Weather)    History: Last 5    (Tên dự kiến: "Mid-Budget Explorer")
Lý do: Test xem GPT-4o-mini + web selective có compete được với Smart Mix không.
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Đã vẽ flow base có đủ 4 bước (Intent → Route → Context → Response)
- [x] Hiểu Booking + Khiếu nại = $0 LLM cost (chuyển con người)
- [x] Đã phác thảo ≥3 combo khác nhau (chưa cần chi tiết)
- [x] Nhóm đồng thuận về hướng đi mỗi combo

Xong → 10:25 chuyển sang **Main phase**. Mở `02-config-design.md`.
