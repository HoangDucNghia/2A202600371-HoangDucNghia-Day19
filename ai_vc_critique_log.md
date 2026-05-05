# AI VC Critique Log — UniInfoAI

---

## PITCH GỐC (trước critique)

### Pitch Memo gốc

**THE PROBLEM:** Các trường đại học mới mở đang bị gặp vấn đề phòng tuyển sinh của họ đang không đủ resource để handle lượng lớn tương tác tìm hiểu về trường trong mùa tuyển sinh. Điều này xảy ra suốt 3 tháng của mỗi mùa tuyển sinh hàng năm và khiến cho sinh viên phải tốn quá nhiều thời gian tìm hiểu về trường, dẫn đến việc sinh viên thấy chản nản, bỏ tìm hiểu về trường nữa. Hậu quả là số lượng sinh viên nộp đơn vào trường giảm và trường vẫn cứ obscure.

**THE INSIGHT:** Người ta nghĩ rằng chỉ cần một con AI chatbot trả về thông tin là đủ rồi, nhưng làm thế thì không thực sự làm sinh viên cảm thấy hứng thú về trường, thuyết phục sinh viên nộp đơn vào trường.

**THE SOLUTION:** 
- Sản phẩm của tôi thì sẽ đưa user vào một conversation flow để nó có thể guide sinh viên tìm hiểu về trường đúng hướng. Sản phẩm của tôi sẽ đưa cho sinh viên một bộ thông tin về trường đầy đủ, chính xác nhất thay vì chỉ là các faq rời rạc về trường
- Các đối thủ thì chỉ có chatbot nhận các câu hỏi của sinh viên và trả về thông tin tương ứng một cách rời rạc, còn sản phẩm của tôi sẽ xâu chuỗi câu hỏi và câu trả lời thành một cuộc hội thoại thực sự
- AI giúp bằng cách nó sẽ thực sự đọc và hiểu câu hỏi của user và sẽ trả lời một cách tự nhiên nhất dựa vào câu hỏi đó và context của những câu hỏi trước đó, cũng như đưa ra gợi ý về hướng tìm hiểu tiếp theo cho người dùng. AI sẽ thực sự giúp đỡ người dùng đi đúng hướng trong việc tìm hiểu về trường, thay vì chỉ trả về thông tin rời rạc.

**WHY NOW:** Với số lượng các trường đại học ngày càng tăng lên nên các trường đại học mới mở càng phải tìm cách attract sinh viên muốn tìm hiểu ứng tuyển vào trường. Vì thế nên, nếu trường cứ sử dụng faq retrieval chatbot thì sinh viên sẽ khó thấy hứng thú với trường và trường sẽ không attract sinh viên. Cạnh tranh giữa các trường đại học ngày càng tăng kết hợp với việc conversation AI ngày càng phát triển nên trường cần đi trước trong việc implement một con agent hỗ trợ thông tin về trường


**TRACTION:** 
- Optimistic: 40000 user/tháng
- Nhân viên tuyển sinh nhận thấy số lượng câu hỏi lặp lại cần trả lời thủ công giảm rõ rệt trong ngày
- Optimistic: LTV/CAC = 17.5x, payback= 1 tháng

**THE ASK:** Tôi cần vốn 3 tỷ VND, một bộ CRM thông tin về trường cũng như 1 group gồm 100 người để thử sản phẩm. Trong 12 tháng tới, tôi sẽ build và test sản phẩm dựa vào resource đã được cho cũng như test luôn tính thực tế của sản phẩm trước khi launch

---

### Twitter Pitch gốc

Bọn em là UniInfoAI.
Bọn em giúp các trường đại học mới mở
giải quyết các tương tác tìm hiểu về trường trong mùa tuyển sinh
bằng AI hiểu ngữ cảnh để trả lời 24/7 & gợi ý hướng tìm hiểu.

Hiện đã có dự tính 40000 user/tháng.
LTV/CAC = 17.5x, payback 1 tháng.

Đang gọi 3 tỷ để build và test sản phẩm để có thể launch ra thị trường thực tế.

---

## AI VC CRITIQUE — Full Feedback

**Prompt dùng:** AI VC Critique Prompt (Sequoia Partner, tired & skeptical)

---

### Phản hồi của AI VC

---

**1. THE 8-SECOND TEST — FAIL**

“Các trường đại học mới mở đang bị gặp vấn đề…”

Không. Bạn mất tôi ngay câu đầu.

Vì:

Dài, rối, không có số liệu
Không có urgency
Không có insight mới, chỉ là “thiếu resource” — cái này ai cũng biết

Bạn đang mở đầu như một bài báo cáo, không phải pitch.

Cách sửa:

“80% câu hỏi tuyển sinh là lặp lại, nhưng trường mới không trả lời kịp → mất applicant.”

→ Có số, có pain, có hậu quả → tôi sẽ nghe tiếp.

---

**2. THE INSIGHT TEST — FAIL**

Insight bạn claim:

“Chatbot FAQ không đủ để thuyết phục sinh viên”

Nghe quen không? Vì tuần này tôi nghe 10 founder nói y hệt:

“Chatbot không engage”
“Cần conversation”
“Cần context-aware AI”

👉 Đây KHÔNG phải non-obvious insight.

Insight sắc hơn cần là:

“Decision apply không phải do thông tin thiếu, mà do không có ai dẫn dắt hành trình quyết định”
hoặc
“Conversion không nằm ở trả lời câu hỏi, mà ở sequence câu hỏi đúng thời điểm”

👉 Nếu bạn không chuyển từ “chatbot tốt hơn” → “decision funnel control”, bạn chỉ là wrapper quanh LLM.
---

**3. THE OPENAI THREAT — FAIL**

Câu hỏi thẳng:

Nếu OpenAI release “Admissions Assistant API” tuần sau, bạn còn gì?

Hiện tại:

Bạn = LLM + context + flow
→ OpenAI làm được 80% trong 1 sprint

Moat của bạn đang = 0 hoặc rất yếu

Bạn cần trả lời 1 trong 3 hướng:

Data moat
Bạn có data gì độc quyền? (hành vi applicant? conversion funnel?)
Distribution moat
Bạn đã lock được bao nhiêu trường?
Workflow moat
Bạn integrate sâu vào CRM / pipeline tuyển sinh?

Hiện tại bạn đang:

“AI hiểu context và trả lời tự nhiên”

→ Đây là feature, không phải moat

---

**4. THE NUMBERS TEST — FAIL**

Bạn ghi:

“Optimistic: 40000 user/tháng”
“LTV/CAC = 17.5x”
“payback = 1 tháng”

Phản ứng thật của tôi:
→ “You made these numbers up.”

Vì:

“Optimistic” = chưa có → vậy tại sao tôi tin?
Không có:
số trường đang dùng
số conversation/ngày
conversion rate
LTV/CAC cực đẹp nhưng:
CAC = ? (sales cycle B2B education không hề rẻ)
LTV = ? (contract bao lâu?)

👉 Đây là deck số đẹp kiểu textbook, không phải số thật.

Tôi muốn thấy:

“Pilot với 2 trường, 3,200 conversations, giảm 35% workload”
Không cần đẹp, cần real

---

**5. THE WEAKEST LINE**

“AI sẽ thực sự đọc và hiểu câu hỏi của user và sẽ trả lời một cách tự nhiên nhất…”

Đây là câu tôi ghét nhất trong mọi pitch tuần này.

Vì:

generic
ai cũng nói
không kiểm chứng được

Rewrite:

“System chủ động dẫn dắt hội thoại theo funnel (ngành học → học phí → deadline), không chỉ trả lời từng câu hỏi rời rạc.”

→ cụ thể hơn, có hành vi rõ ràng

---

## QUYẾT ĐỊNH ACCEPT / REJECT / PARTIAL

### Point 1 — 8-second test fail

**Quyết định: ACCEPT**

Đã rewrite mở bài pitch với:
- Có số liệu rõ ràng
- Pain rõ ràng
- Có hậu quả, có urgency

---

### Point 2 — Insight chưa đúng

**Quyết định: ACCEPT**

Đã xác định cần viết insight sắc hơn, chuyển từ “chatbot tốt hơn” → “decision funnel control”

---
### Point 3 — Thiếu moat

**Quyết định: ACCEPT**

Đã bổ sung:
- Data moat (dữ liệu dự án, chủ đầu tư)
- Distribution moat (kênh môi giới, cộng đồng đầu tư)
- Workflow moat (integration vào pipeline tuyển sinh)

---

### Point 4 — Thiếu số liệu

**Quyết định: Partial**
Lý do: Tôi giữ góc nhìn thị trường rộng do tôi thấy rằng nhiều trường hiện nay đều có nhu cầu và pitch cần thể hiện tiềm năng scale, nên không muốn giới hạn bằng một con số TAM quá cụ thể ở thời điểm này. Tuy nhiên, critique là đúng ở chỗ: thiếu số liệu vận hành thực tế làm giảm độ tin cậy. Vì vậy, tôi không thay đổi framing về thị trường, nhưng bổ sung các leading indicators có thể đo được trong pilot để chứng minh sản phẩm hoạt động trong thực tế.

Đã thêm:
- Số conversation/ngày
- Conversion rate

---

### Point 5 — Why Now yếu

**Quyết định: ACCEPT**

Phần này đang bị generic nên cần rewrite với:
- Market volatility
- Data explosion
- AI đủ tốt để xử lý

---

## PITCH FINAL (sau critique)

### Pitch Memo final

**THE PROBLEM:**  
80% câu hỏi tuyển sinh là lặp lại, nhưng mỗi mùa tuyển sinh (3 tháng/năm), một trường mới phải xử lý hàng nghìn inbox/ngày với team <5 người → phản hồi chậm >24h, làm mất lead và giảm tỷ lệ apply.

**THE INSIGHT:**  
Vấn đề không phải thiếu thông tin, mà là không có ai dẫn dắt hành trình ra quyết định — chatbot FAQ trả lời câu hỏi, nhưng không tối ưu conversion.

**THE SOLUTION:**  
- Sản phẩm của tôi không chỉ trả lời, mà chủ động dẫn dắt hội thoại theo funnel tuyển sinh (ngành học → học phí → deadline → apply).
- Differentiator: System được thiết kế như một conversion engine, track trạng thái user và điều hướng câu hỏi tiếp theo — thay vì chỉ Q&A như ChatGPT hoặc chatbot retrieval.
- AI dùng LLM để hiểu ngữ cảnh, nhưng giá trị cốt lõi nằm ở workflow + dữ liệu hành vi tuyển sinh riêng của từng trường (không phải model).

**WHY NOW:**  
Cạnh tranh giữa các trường mới tăng nhanh, trong khi Gen Z kỳ vọng phản hồi tức thì. Đồng thời, LLM đã đủ tốt để xử lý hội thoại, cho phép chuyển từ “FAQ bot” → “decision funnel automation”.

**TRACTION / PROOF:**
- Interview 15 sinh viên: 12/15 bỏ cuộc khi không được hướng dẫn rõ bước tiếp theo
- Target pilot: 3,000–5,000 conversations/tháng, đo conversion từ “hỏi → đăng ký”
- Unit economics (giả định pilot): LTV/CAC target >6x, payback <2 tháng (sẽ validate trong pilot)

**THE ASK:**  
Gọi 3 tỷ VND để build MVP + pilot với 2–3 trường trong 12 tháng, validate conversion funnel và thu thập dữ liệu hành vi để xây moat workflow + data.

---

### Twitter Pitch final

Bọn em là UniInfoAI.
Bọn em giúp các trường đại học mới mở
giải quyết các tương tác tìm hiểu về trường trong mùa tuyển sinh
bằng AI hiểu ngữ cảnh để trả lời 24/7 & gợi ý hướng tìm hiểu.

Hiện đang dự tính 40000 user/tháng.
LTV/CAC >6x, payback <2 tháng.

Đang gọi 3 tỷ để build và test sản phẩm để có thể launch ra thị trường thực tế.

---
