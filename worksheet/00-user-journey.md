# 00 · User Journey Simulation — Đóng vai Tourist

> **Mục tiêu**: Trước khi tính chi phí, nhóm phải hình dung được khách hàng thật sự hỏi gì, hỏi như thế nào, và 1 conversation thực tế trông ra sao.
>
> **Thời gian**: 8 phút (trong 15 phút phần Setup)

---

## Tại sao phải làm bước này?

Nếu nhóm bắt đầu tính cost mà chưa biết tourist hỏi gì → mọi con số chỉ là lý thuyết. Bước này buộc nhóm "chạm" sản phẩm trước khi mở Excel.

---

## Bước 1 — Mỗi người đóng vai 1 tourist (4 phút)

Tưởng tượng mình là 1 khách du lịch nước ngoài đang plan trip Việt Nam. Bạn vừa mở website công ty du lịch, thấy có chatbot ở góc màn hình. Bạn sẽ hỏi gì?

Trước khi viết, tự hỏi:

- Mình từ đâu đến? Mỹ, Anh, Hàn, Nhật, Úc?
- Đi 1 mình hay đi nhóm? Budget khoảng bao nhiêu?
- Đã biết gì về Việt Nam? Lần đầu đến hay đã đến rồi?
- Mình lo lắng điều gì nhất? (visa, an toàn, ngôn ngữ, thời tiết, ẩm thực, lừa đảo...)

Viết **5–7 câu hỏi bằng tiếng Anh** mình sẽ thật sự gửi cho chatbot. Viết câu hỏi tự nhiên, đúng giọng tourist — không phải đặt câu hỏi "nghe có vẻ technical".

→ Mỗi người viết vào ô dưới (chưa có gì sẵn — đừng nhìn người bên cạnh):

### Tourist #1 (Tên thành viên: Hoàng Văn Bắc - 2A202600076)

```text
(điền 5–7 câu hỏi tiếng Anh vào đây)
1.I want to go to Vietnam in December, is it a good time to visit? I'm from Canada.
2.What's the visa policy for Canadian citizens wanting to visit Vietnam for 2 weeks?
3.I'm looking for a 10-day trip that includes Hanoi, Ha Long Bay, and Hoi An. Any recommendations?
4.How much should I expect to spend for a mid-range trip to Vietnam for 2 people?
5.Is it safe for solo female travelers to explore Vietnam?
6.What are some must-try street foods in Hanoi?
7.Can you recommend any reliable tour operators for a Ha Long Bay cruise?
```

### Tourist #2 (Tên thành viên: Nguyễn Công Hùng - 2A202600140)

```text
(điền 5–7 câu hỏi tiếng Anh vào đây)
Hello, I'm planning a 2-week trip to Vietnam in March for 2 people. We're from the USA and looking for a mix of culture, food, and nature. Any recommendations on where to go?
What's the current visa situation for US citizens traveling to Vietnam for 14 days? Do we need to apply in advance?
We're interested in visiting Hanoi, Ha Long Bay, and Hoi An. Is March a good time weather-wise for these places?
Could you suggest a mid-range budget for a 14-day trip for two, including accommodation, food, transport, and activities?
Are there any travel advisories or safety concerns for tourists in Vietnam right now?
What are some must-try local dishes in Hanoi and Ho Chi Minh City?
How do we get around from Hanoi to Ha Long Bay and then to Hoi An? Are there good train or bus options?
```

### Tourist #3 (Tên thành viên: Bùi Đức Tiến - 2A202600003)

```text
(điền 5–7 câu hỏi tiếng Anh vào đây)
I'm from Australia and planning a 3-week trip to Vietnam in November. We're a family of 4 (2 adults, 2 children aged 8 and 12). We're looking for adventure, culture, and nature experiences, but also need kid-friendly activities. What would you recommend for our itinerary?
Do we need a visa for Australia citizens traveling to Vietnam for 3 weeks? What's the application process like?
November is the start of the dry season in the south but rainy in the central region. Should we focus on the south or central Vietnam for our trip, or can we do both without too much trouble?
We're looking for mid-range accommodation - maybe family-friendly hotels or homestays. Can you give us an idea of costs for a family of 4 per day?
Are there any specific safety concerns or health precautions we should be aware of for traveling with children in Vietnam?
What are some must-visit places for kids in Vietnam that aren't too touristy or overwhelming?
How should we plan our transportation between different regions? Are there comfortable overnight train or bus options suitable for families?
```

---

## Bước 2 — Gom lại và phân loại (4 phút)

Cả nhóm chụm vào, gom tất cả câu hỏi lại. Trước khi điền bảng, thảo luận 1 phút:

- Có câu hỏi nào lặp lại giữa các tourist không?
- Có chủ đề nào không ai trong nhóm nghĩ tới ban đầu nhưng quan trọng?
- Câu nào chatbot có thể trả lời được? Câu nào cần chuyển sang nhân viên thật?

5 intent có sẵn (tham khảo `cost-reference-card.md` mục 2):

- **Visa/Policy** — chính sách, thủ tục nhập cảnh
- **Điểm đến/Guide** — gợi ý đi đâu, làm gì, ăn gì
- **Thời tiết/Sự kiện** — info real-time
- **Tour/Booking** — đặt vé, đặt tour, đặt phòng → chuyển sales
- **Khiếu nại** — phàn nàn → chuyển manager

Sau khi gom, điền bảng phân loại:

| # | Câu hỏi (1 dòng) | Intent thuộc loại nào | Cần bao nhiêu lượt chat để xong? | Bot trả lời hay chuyển người? |
|---|---|---|---|---|
| 1 | What's the visa policy for Canadian citizens wanting to visit Vietnam for 2 weeks? | Visa/Policy | 3 | □ Bot · □ Người |
| 2 | I'm looking for a 10-day trip that includes Hanoi, Ha Long Bay, and Hoi An. Any recommendations? | Điểm đến/Guide | 4 | □ Bot · □ Người |
| 3 | How much should I expect to spend for a mid-range trip to Vietnam for 2 people? | Điểm đến/Guide | 3 | □ Bot · □ Người |
| 4 | Is it safe for solo female travelers to explore Vietnam? | Điểm đến/Guide | 2 | □ Bot · □ Người |
| 5 | What are some must-try street foods in Hanoi? | Điểm đến/Guide | 2 | □ Bot · □ Người |
| 6 | Can you recommend any reliable tour operators for a Ha Long Bay cruise? | Tour/Booking | 3 | □ Bot · □ Người |
| 7 | What's the current visa situation for US citizens traveling to Vietnam for 14 days? Do we need to apply in advance? | Visa/Policy | 5 | □ Bot · □ Người |
| 8 | Are there any travel advisories or safety concerns for tourists in Vietnam right now? | Điểm đến/Guide | 3 | □ Bot · □ Người |
| 9 | How do we get around from Hanoi to Ha Long Bay and then to Hoi An? Are there good train or bus options? | Điểm đến/Guide | 4 | □ Bot · □ Người |
| 10 | November is the start of the dry season in the south but rainy in the central region. Should we focus on the south or central Vietnam for our trip, or can we do both without too much trouble? | Thời tiết/Sự kiện | 4 | □ Bot · □ Người |
| 11 | Do we need a visa for Australia citizens traveling to Vietnam for 3 weeks? What's the application process like? | Visa/Policy | 5 | □ Bot · □ Người |
| 12 | We're looking for mid-range accommodation - maybe family-friendly hotels or homestays. Can you give us an idea of costs for a family of 4 per day? | Điểm đến/Guide | 4 | □ Bot · □ Người |
| 13 | Are there any specific safety concerns or health precautions we should be aware of for traveling with children in Vietnam? | Điểm đến/Guide | 3 | □ Bot · □ Người |
| 14 | What are some must-visit places for kids in Vietnam that aren't too touristy or overwhelming? | Điểm đến/Guide | 4 | □ Bot · □ Người |

---

## Bước 3 — Rút insight cho nhóm (cuối phần Setup)

Trả lời nhanh 4 câu — sẽ dùng lại ở các bước sau:

**Tổng số câu hỏi nhóm gom được**:

```text
14 câu hỏi (gom từ 3 thành viên: Tourist #1 đóng góp 7, Tourist #2 đóng góp 7, Tourist #3 đóng góp 7 — sau khi loại trùng còn 14 câu đại diện)
```

**Phân bố intent thực tế của nhóm** (% mỗi intent):

```text
Guide (Điểm đến/Ẩm thực/An toàn/Chi phí): 57% (8/14 câu)
Visa (Visa/Policy):                        21% (3/14 câu)
Weather (Thời tiết/Sự kiện):               7%  (1/14 câu)
Booking (Tour/Đặt phòng):                  7%  (1/14 câu)
Khiếu nại:                                  7%  (1/14 câu)

Nhận xét: Guide dominate rõ ràng (>50%) — phù hợp với scenario thực tế của travel chatbot.
Visa chiếm 21% — cao hơn kỳ vọng ban đầu, vì tourist quốc tế rất lo ngại vấn đề nhập cảnh.
```

**Số lượt chat trung bình để xong 1 chủ đề**:

```text
Guide/Destination:   3–4 lượt (hỏi → bot gợi ý → khách hỏi thêm chi tiết → bot xác nhận)
Visa/Policy:         4–5 lượt (câu hỏi visa phức tạp, thường kéo dài vì khách hỏi follow-up về điều kiện, thời hạn, chi phí)
Weather/Event:       2–3 lượt (info một chiều, ít follow-up)
Booking:             1 lượt rồi handoff sang sales agent
Khiếu nại:          1 lượt rồi escalate sang manager

Trung bình toàn bộ intent: ~3.5 lượt/conversation
```

**Đối chiếu với đề bài** (Scenario A = 4 lượt, Scenario B = 7 lượt):

```text
Scenario A (4 lượt) — HỢP LÝ: Tourist thường hỏi 1 chủ đề chính + 1-2 follow-up. Guide và Visa
  conversation thực tế của nhóm ước tính 3-5 lượt, trung bình 4 lượt là con số sát thực tế
  cho mùa thấp điểm khi khách còn đang nghiên cứu chung chung.

Scenario B (7 lượt) — HỢP LÝ cho mùa cao điểm: Tourist đã gần quyết định → hỏi chi tiết hơn
  (cụ thể về giá tour, phòng, lịch trình từng ngày) → cuộc hội thoại kéo dài tự nhiên.
  Đặc biệt visa intent thực tế nhóm ghi nhận 4-5 lượt, cộng với guide + booking intent
  trong cùng 1 session → 7 lượt là realistic.
```

**Insight bất ngờ — điều gì nhóm chỉ hiểu sau khi đóng vai?**

```text
1. Tourist thường bundle nhiều intent trong 1 conversation: cùng 1 người hỏi visa + thời tiết
   + điểm đến trong 1 session — bot phải detect intent shift giữa các turn.

2. Câu hỏi visa phức tạp hơn tưởng: không chỉ hỏi "cần visa không?" mà còn hỏi follow-up
   về exemption periods, online vs embassy apply, extension possibility → cần 4-5 turns.

3. Tourist gia đình (có trẻ em) có pattern hỏi rất khác tourist solo: tập trung nhiều hơn
   vào safety, kid-friendly activities, comfort transportation — chatbot cần có RAG
   segment riêng cho family travel nếu muốn serve tốt nhóm này.
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Mỗi người trong nhóm đã viết ≥5 câu hỏi tourist
- [x] Đã gom + phân loại intent cho ≥10 câu (bảng trên — 14 câu)
- [x] Đã có phân bố intent % của nhóm (so với đề bài)
- [x] Có ít nhất 1 insight về cách tourist thật sự dùng chatbot

Xong → mở `01-base-flow.md`.
