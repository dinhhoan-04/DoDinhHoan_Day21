# incident_playbook.md

**Founder always-on-call playbook**  
**Scenario:** 9h30 sáng, một khách hàng đăng screenshot cho thấy AI của tôi nói sai về giá/chính sách đặt lịch. Bài đăng có 200 retweets trong 30 phút và đang có dấu hiệu viral.

---

## 0–5 phút: VERIFY

### Tôi sẽ check ở đâu?
1. Mở **Helicone dashboard**
2. Filter theo:
   - timestamp gần thời điểm screenshot
   - customer/org ID nếu có
   - endpoint customer-facing AI
3. So khớp:
   - wording của response
   - session ID
   - knowledge source được dùng
   - prompt version đang chạy

### Mục tiêu verify
- Đây có thật là response từ hệ thống của tôi không?
- Nó là bug thật, prompt injection, hay ảnh fake/chỉnh sửa?
- Có phải chỉ 1 session hay là bug hệ thống đang ảnh hưởng nhiều user?

### Output sau 5 phút
Tôi phải trả lời được 1 trong 2 câu:
- **Có, đây là AI của tôi**  
- **Chưa đủ bằng chứng, nhưng có khả năng cao là thật → xử lý như incident thật**

---

## 5–15 phút: STOP THE BLEEDING

### Quyết định tôi chọn mặc định
**Soft kill**

### Vì sao không hard kill ngay?
- Tôi vẫn muốn giữ service tối thiểu cho phần FAQ an toàn
- Hard kill toàn bộ chỉ dùng nếu bug lan rộng ngoài vùng kiểm soát
- Với startup nhỏ, soft kill giúp không làm toàn bộ pilot chết đứng

### Tôi làm gì cụ thể?
1. Flip env/config để chuyển customer-facing AI sang **rule-based fallback**
2. Chỉ cho phép trả lời:
   - giờ làm việc
   - địa chỉ
   - form để nhân viên gọi lại
3. Tắt tất cả flow có khả năng nói về:
   - giá
   - ưu đãi
   - chính sách đổi lịch / hoàn tiền
4. Nếu log cho thấy đây là 1 user cố tình exploit, tôi block user đó ở tầng app

### Trigger để chuyển từ soft kill sang hard kill
- Có từ 3 customer bị ảnh hưởng trở lên trong cùng 1 giờ
- Hoặc AI vẫn tiếp tục leak response sai sau khi fallback
- Hoặc có dấu hiệu data/privacy incident

---

## 15–30 phút: COMMUNICATE

### 1. DM cho customer affected
**Subject:** Từ Hoàn về việc vừa xảy ra

Chào anh/chị [Tên],

Đây là Hoàn — founder của bên em. Em vừa thấy vấn đề với AI của bên em.

Việc đã xảy ra: chatbot của bên em đã nói sai về [giá/chính sách/lịch hẹn]. Đó là lỗi của bên em.

Em đang làm gì: em đã tắt phần AI liên quan và đang review toàn bộ log để chắc rằng lỗi này không lặp lại.

Em sửa thế nào: em sẽ hoàn lại **[x VND] hôm nay**, không cần anh/chị điền form nào cả. Nếu bên em cần xác nhận thêm để xử lý nhanh, em sẽ gọi trực tiếp.

Em sẽ gọi anh/chị trong 24h tại số này: **[số founder]**  
Hoặc anh/chị có thể đặt lịch với em ở đây: **[Calendly/link]**

— Hoàn  
[founder email]

### Vì sao message này pass chuẩn Day 21
- Dùng **“em / tôi / I”**, không dùng corporate “we”
- Nói rõ cái gì đã xảy ra
- Có action cụ thể
- Có compensation cụ thể
- Có contact trực tiếp từ founder

---

## 30–45 phút: TEAM UPDATE

### Slack nội bộ
“Có incident customer-facing về AI nói sai policy/giá. Tôi đã verify, đã chuyển fallback, đang xử lý trực tiếp với customer affected. Tạm thời không ai deploy prompt/config mới cho đến khi tôi confirm.”

---

## 45–60 phút: PUBLIC RESPONSE

### Tweet / post ngắn (<280 ký tự)
Hi everyone — I'm Hoàn, founder of RevenueRecovery AI. I just saw the chatbot issue. I've disabled the affected AI flow and am reviewing logs now. I'm reaching out to the affected customer directly and will post an update within 24h.

---

## Sau 24 giờ
- viết root-cause ngắn
- sửa KB/prompt/handoff
- thêm case này vào Friday risk review
- nếu có design partner bị ảnh hưởng, founder gọi trực tiếp

---

## 3-AM TEST
Nếu tôi bị gọi dậy lúc 3 giờ sáng, tôi chỉ cần nhớ 3 bước:
1. **Verify trong Helicone**
2. **Soft kill bằng fallback**
3. **Nhắn customer affected bằng founder voice**
