# rules_rails_ritual.md

**Student:** Hoàn Đỗ  
**Day:** 21 — AI Governance & Risk  
**Product:** AI Revenue Recovery Agent for appointment-based SMBs  
**Wedge:** Phòng khám nha khoa tư nhân tại Việt Nam  

---

## Risk lớn nhất tôi chọn

**Customer-facing AI risk:** AI nói sai về chính sách đặt lịch, giá tham khảo, hoặc ưu đãi, khiến khách hàng tin và hành động theo thông tin sai.

Lý do tôi chọn risk này: đây là risk gần nhất với case Air Canada. Với sản phẩm của tôi, chatbot/front-desk AI là phần customer nhìn thấy trực tiếp. Nếu nó nói sai chính sách của phòng khám, startup không thể đổ lỗi cho model.

---

## R1 — RULES

**Version:** v1  
**Owner update:** Founder  
**Last updated:** 2026-05-07

### ❌ KHÔNG được làm
- KHÔNG để AI tự tạo mới giá dịch vụ, policy hoàn tiền, chính sách đổi lịch hoặc ưu đãi nếu dữ liệu đó không nằm trong knowledge base đã duyệt.
- KHÔNG paste customer chat, số điện thoại, lịch sử khám, hoặc dữ liệu định danh khách hàng vào ChatGPT public hay Claude public.
- KHÔNG launch prompt mới cho customer-facing AI nếu chưa có pre-launch review bởi founder + 1 người phụ trách vận hành.
- KHÔNG để AI tự gửi xác nhận booking cuối cùng khi confidence thấp hoặc khi thiếu dữ liệu lịch hẹn.

### ✅ Được làm
- DÙNG **OpenAI Team / Enterprise-style workspace** cho tác vụ nội bộ, data không dùng để train public model.  
  **Cost:** khoảng **$25–30/user/tháng**.
- DÙNG knowledge base nội bộ trên Notion/Google Drive chỉ chứa bản policy đã được founder duyệt.
- DÙNG human handoff: nếu AI không chắc, chuyển sang lễ tân hoặc founder review trước khi phản hồi khách.
- DÙNG prompt versioning trong repo nội bộ, không sửa prompt production trực tiếp bằng tay.

### ⚠️ Hậu quả vi phạm
- Lần 1: founder nói chuyện 1-1, ghi note và yêu cầu sửa quy trình ngay.
- Lần 2: dừng quyền deploy / dừng quyền access công cụ AI liên quan.
- Lần 3 hoặc vi phạm nghiêm trọng với customer data: let go.

### 🔄 Update mechanism
- Founder update trực tiếp trên Notion governance page.
- Mỗi lần đổi pricing/policy/booking rule phải update trong ngày.
- Link chuẩn: `[Notion governance page nội bộ]`

---

## R2 — RAILS

Mục tiêu: chặn risk bằng tool rẻ, không enterprise-y, implement được trong 1 tuần.

### Rail 1 — Prompt/response logging
- **Tool:** Helicone
- **Mục đích:** log toàn bộ prompt/response cho customer-facing AI để verify nhanh khi có incident
- **Cost:** $0–20/tháng
- **Vì sao cần:** nếu có screenshot viral, tôi phải check trong 5 phút xem đó có thật là response từ hệ thống của mình không

### Rail 2 — Secrets & policy deployment control
- **Tool:** git-secrets + GitHub branch protection
- **Mục đích:** chặn API keys bị commit nhầm và buộc prompt/policy changes phải qua review
- **Cost:** $0
- **Vì sao cần:** nhiều incident không đến từ model mà đến từ prompt sửa tay hoặc config sai

### Rail 3 — DNS / access hygiene cho public LLM
- **Tool:** NextDNS
- **Mục đích:** chặn team paste dữ liệu nhạy cảm vào public AI tools ngoài stack được cho phép
- **Cost:** khoảng $20–40/tháng
- **Vì sao cần:** founder không thể chỉ tin vào “mọi người sẽ nhớ rule”

### Rail 4 — Rule-based fallback path
- **Tool:** internal fallback FAQ / rule-based responder
- **Mục đích:** khi AI có vấn đề, switch sang chế độ an toàn chỉ trả lời FAQ cố định + đưa khách sang người thật
- **Cost:** chi phí build nội bộ, không thêm SaaS đáng kể
- **Vì sao cần:** soft kill tốt hơn hard kill

### Tổng cost RAILS
- Helicone: $0–20/tháng
- git-secrets + GitHub rules: $0
- NextDNS: $20–40/tháng
- Tổng vận hành ngoài team cost: **khoảng $20–60/tháng**, dưới ngưỡng $500/tháng rất xa.

---

## R3 — RITUAL

### Weekly ritual: Friday 30' Customer-facing AI Risk Review
- **Tần suất:** mỗi thứ Sáu
- **Thời lượng:** 30 phút
- **Người tham gia:** founder + tech lead + 1 người vận hành
- **Input review:**
  1. 5 conversation có confidence thấp nhất tuần
  2. 5 handoff sang người thật
  3. 3 complaint hoặc edge case tệ nhất
- **Founder question bắt buộc hỏi team:**  
  **“Tuần này AI đã nói gì mà nếu khách hàng tin hoàn toàn thì mình có thể mất tiền hoặc mất trust?”**
- **Founder question bắt buộc hỏi 1 customer/tuần:**  
  **“AI của bên em có lúc nào làm anh/chị phải dừng lại để check lại với người thật không? Lúc đó nó nói gì?”**
- **Output:** update 1 trong 3 thứ:
  - knowledge base
  - prompt rules
  - handoff condition

### Vì sao ritual này hợp startup
- Không cần hire compliance officer
- Founder vẫn trực tiếp nghe rủi ro từ customer
- Dưới 1 giờ/tuần nhưng tạo loop học thật
- Implement được ngay trong tuần đầu

---

## Self-check
- **Tổng cost RAILS < $500/tháng?** Có  
- **Implement được trong 1 tuần?** Có  
- **Founder-led, không enterprise template?** Có
