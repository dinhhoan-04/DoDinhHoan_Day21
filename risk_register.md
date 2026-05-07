# risk_register.md

**Student:** Hoàn Đỗ  
**Product:** AI Revenue Recovery Agent for appointment-based SMBs  
**Burn-rate reference:** dùng logic Day 18 đã làm trước đó; tôi quy ước burn rate vận hành gần đúng ở giai đoạn seed/pilot là **250 triệu VND/tháng**.

### Quy đổi nhanh sang tháng runway
- **25 triệu VND** ≈ **0.1 tháng runway**
- **125 triệu VND** ≈ **0.5 tháng runway**
- **250 triệu VND** ≈ **1 tháng runway**
- **500 triệu VND** ≈ **2 tháng runway**
- **750 triệu VND** ≈ **3 tháng runway**
- **1.5 tỷ VND** ≈ **6 tháng runway**

---

## Risk 1 — Vendor / LLM policy or rate-limit shock

**Type:** Vendor

**If** OpenAI hoặc vendor model chính siết rate limit, tăng giá mạnh, hoặc thay đổi ToS với use case customer-facing scheduling/reply,  
**Then** chất lượng hoặc tốc độ phản hồi của AI giảm đột ngột, lead recovery flow chậm, pilot customer thấy hệ thống “không ổn định” và dừng dùng,  
**Leading to** mất khoảng **2–3 tháng runway** vì vừa mất doanh thu pilot, vừa phải tốn engineering time + cost chuyển vendor.

- **Likelihood (1-5):** 4  
  Lý do: vendor change là chuyện có thật và startup phụ thuộc hạ tầng ngoài.
- **Impact (1-5):** 3  
  2–3 tháng runway mất.
- **Score:** 12

**Mitigation hiện có:**
- abstraction layer cho model calls
- chuẩn bị fallback model thứ hai
- cache + soft degradation cho một số flow đơn giản

**Ghi chú:** chưa vào KILL ZONE nhưng là risk rất thực và phải theo dõi liên tục.

---

## Risk 2 — Customer-facing hallucination on policy / pricing

**Type:** Customer-facing

**If** AI bịa hoặc diễn giải sai về giá, ưu đãi, đổi lịch, hoàn tiền, hoặc điều kiện đặt lịch,  
**Then** khách hàng tin vào thông tin sai, yêu cầu startup/phòng khám thực hiện đúng lời AI nói; có thể phát sinh hoàn tiền, tranh chấp, hoặc viral screenshot làm giảm trust của design partners,  
**Leading to** mất khoảng **3–4 tháng runway** vì compensation, mất pilot, chậm sales cycle, và founder phải chuyển gần như toàn bộ thời gian sang xử lý khủng hoảng.

- **Likelihood (1-5):** 4  
  Lý do: đây là risk sát use case nhất; model hội thoại luôn có xác suất bịa nếu KB/prompt/handoff chưa chặt.
- **Impact (1-5):** 4  
  3–4 tháng runway mất nếu xảy ra đúng khách hàng đầu tiên hoặc bị viral.
- **Score:** 16

**Trạng thái:** **KILL ZONE**

**Mitigation hiện có / cần làm ngay:**
- giới hạn AI chỉ được trả lời từ approved KB
- hard rule: policy/price ambiguity phải handoff
- log toàn bộ response
- có DM founder template + refund playbook sẵn

---

## Risk 3 — Founder-bandwidth single point of failure

**Type:** Founder-bandwidth

**If** founder bận gọi vốn, ốm, hoặc vắng 3–5 ngày đúng lúc có incident/customer escalation,  
**Then** không ai đủ context để sửa prompt, review logs, nói chuyện trực tiếp với khách, và ra quyết định stop-the-bleeding nhanh,  
**Leading to** mất khoảng **1–2 tháng runway** vì khách hàng pilot churn sớm, incident kéo dài, và team phản ứng chậm.

- **Likelihood (1-5):** 3  
  Lý do: không xảy ra hàng tuần nhưng hoàn toàn thực tế ở startup nhỏ.
- **Impact (1-5):** 2  
  1–2 tháng runway mất.
- **Score:** 6

**Mitigation hiện có / cần làm:**
- viết incident playbook 1 trang
- có người backup verify log + flip fallback
- lưu rõ owner cho từng task incident
- founder phải train 1 người thứ hai xử lý customer comm tối thiểu

---

## 2x2 ưu tiên nhanh

### KILL ZONE
- **Customer-facing hallucination on policy/pricing** — Score 16

### WATCH / MITIGATE
- Vendor / LLM policy or rate-limit shock — Score 12
- Founder-bandwidth single point of failure — Score 6

---

## Reflection
Blindspot lớn nhất của tôi trước Day 21 là founder-bandwidth risk. Trước đây tôi hay nghĩ risk lớn nhất chỉ là model hoặc competitor. Nhưng với startup nhỏ, “founder không xử lý được incident đúng lúc” cũng là một risk sống còn thật sự.
