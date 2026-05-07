# risk_register_v2.md

**AI-augmented governance register**  
**Product:** AI Revenue Recovery Agent for appointment-based SMBs  
**Burn rate used for conversion:** ~250 triệu VND/tháng

> Ghi chú trung thực: bản v2 này mở rộng từ 3 risk thủ công ở Workshop 2 lên 10+ risk. Tôi đánh dấu riêng những risk mà AI likely sẽ tìm ra còn tôi dễ bỏ sót.

---

## Impact scale theo runway
- **1:** < 1 tháng runway
- **2:** 1–2 tháng runway
- **3:** 3 tháng runway
- **4:** 3–6 tháng runway
- **5:** > 6 tháng runway

---

## 1. Hallucinated policy / pricing
- **Type:** Customer-facing
- **If:** AI trả lời sai về giá, ưu đãi, đổi lịch, refund
- **Then:** khách tin và yêu cầu thực hiện đúng lời AI
- **Leading to:** **3–4 tháng runway**
- **Likelihood:** 4
- **Impact:** 4
- **Score:** 16
- **Mitigation:**
  1. approved KB only
  2. handoff khi dính policy/price ambiguity
  3. soft-kill fallback cho toàn bộ pricing/policy flows

---

## 2. Vendor rate-limit shock
- **Type:** Vendor
- **If:** model provider siết rate limit bất ngờ
- **Then:** response chậm, lead recovery flow hỏng
- **Leading to:** **2–3 tháng runway**
- **Likelihood:** 4
- **Impact:** 3
- **Score:** 12
- **Mitigation:**
  1. abstraction layer đa model
  2. cache cho common requests
  3. degraded mode cho non-critical paths

---

## 3. Vendor pricing hike
- **Type:** Vendor
- **If:** giá model tăng mạnh hoặc pricing tier thay đổi
- **Then:** gross margin mỏng đi, pilot lỗ trên mỗi account
- **Leading to:** **1–2 tháng runway**
- **Likelihood:** 3
- **Impact:** 2
- **Score:** 6
- **Mitigation:**
  1. hybrid pricing với usage cap
  2. usage monitoring theo account
  3. quyền đổi model cho low-risk queries

---

## 4. ToS / acceptable use mismatch
- **Type:** Vendor
- **If:** vendor cập nhật ToS khiến một phần use case outbound/follow-up không còn phù hợp
- **Then:** feature bị dừng hoặc account bị cảnh báo
- **Leading to:** **2 tháng runway**
- **Likelihood:** 3
- **Impact:** 2
- **Score:** 6
- **Mitigation:**
  1. review ToS hàng tháng
  2. log use case map theo vendor
  3. backup vendor cho flow nhạy cảm

**AI-found note:** đây là loại risk tôi dễ gộp chung vào “vendor risk”, nhưng thực ra ToS risk khác với rate-limit/pricing risk.

---

## 5. Prompt injection through customer text
- **Type:** Customer-facing
- **If:** khách cố tình chèn nội dung làm AI bỏ rule hoặc lộ logic hệ thống
- **Then:** AI trả lời lệch, tiết lộ instruction, hoặc nói sai trước công khai
- **Leading to:** **2–3 tháng runway**
- **Likelihood:** 3
- **Impact:** 3
- **Score:** 9
- **Mitigation:**
  1. instruction hardening
  2. input sanitization cho user text
  3. canary prompt tests hàng tuần

---

## 6. Wrong booking state sync
- **Type:** Customer-facing
- **If:** hệ thống đồng bộ sai trạng thái booking giữa AI và lịch thật
- **Then:** khách nhận xác nhận sai giờ hoặc bị trùng lịch
- **Leading to:** **2 tháng runway**
- **Likelihood:** 3
- **Impact:** 2
- **Score:** 6
- **Mitigation:**
  1. booking confirmation phải qua state validation
  2. không auto-confirm khi thiếu source of truth
  3. alert khi write conflict

---

## 7. Founder unavailable during incident
- **Type:** Founder-bandwidth
- **If:** founder ốm/bận/đang fundraising khi incident nổ ra
- **Then:** verify + customer comm + decision bị chậm
- **Leading to:** **1–2 tháng runway**
- **Likelihood:** 3
- **Impact:** 2
- **Score:** 6
- **Mitigation:**
  1. 1 backup owner có quyền flip fallback
  2. incident playbook 1 trang
  3. templated customer comm đã viết sẵn

---

## 8. Founder bottleneck on policy updates
- **Type:** Founder-bandwidth
- **If:** mọi KB/policy update đều chờ founder duyệt quá lâu
- **Then:** AI dùng policy cũ, response quality giảm, team lách rule bằng cách sửa tắt
- **Leading to:** **1 tháng runway**
- **Likelihood:** 4
- **Impact:** 1
- **Score:** 4
- **Mitigation:**
  1. daily update SLA cho critical policy
  2. phân quyền 1 người ops review cấp 1
  3. versioning + diff review gọn

**AI-found note:** risk này không “drama” nhưng rất startup-realistic; founder là bottleneck cũng là risk vận hành.

---

## 9. Personal data handling / GDPR-like complaint
- **Type:** Regulatory
- **If:** khách hoặc đối tác cho rằng hội thoại/lịch sử chứa dữ liệu cá nhân bị xử lý không minh bạch
- **Then:** phải dừng pilot, giải trình data flow, và có thể mất đối tác enterprise nhỏ đầu tiên
- **Leading to:** **2–4 tháng runway**
- **Likelihood:** 2
- **Impact:** 3
- **Score:** 6
- **Mitigation:**
  1. data retention policy rõ
  2. xóa/export data theo yêu cầu
  3. privacy FAQ + founder-approved consent text

---

## 10. Cross-border data transfer issue
- **Type:** Regulatory
- **If:** một khách hàng enterprise hoặc chuỗi phòng khám hỏi dữ liệu đi qua đâu, có ra ngoài VN không
- **Then:** sales cycle dừng lại vì startup không trả lời rõ
- **Leading to:** **1–2 tháng runway**
- **Likelihood:** 2
- **Impact:** 2
- **Score:** 4
- **Mitigation:**
  1. kiến trúc data flow 1 trang
  2. trả lời sẵn về storage, retention, vendors
  3. nếu cần, cho option no-PII mode

**AI-found note:** đây là risk kiểu “deal blocker”, không hẳn lawsuit ngay nhưng có thể giết momentum gọi vốn/bán hàng.

---

## 11. Viral screenshot reputational incident
- **Type:** Reputational
- **If:** một response sai bị chụp màn hình và lan mạnh trên X/TikTok
- **Then:** design partners hoài nghi, khách mới dừng onboarding
- **Leading to:** **2–3 tháng runway**
- **Likelihood:** 3
- **Impact:** 3
- **Score:** 9
- **Mitigation:**
  1. incident playbook + founder tweet template
  2. verify logs trong 5 phút
  3. direct comm với affected customer trước khi public defense

---

## 12. Silent communication after vendor-caused degradation
- **Type:** Reputational / Vendor
- **If:** vendor gây degradation nhưng startup không nói rõ với customer
- **Then:** khách nghĩ sản phẩm “lúc được lúc không” và churn vì mất trust
- **Leading to:** **3 tháng runway**
- **Likelihood:** 3
- **Impact:** 3
- **Score:** 9
- **Mitigation:**
  1. founder update template cho degraded mode
  2. status notice trong app
  3. customer list ưu tiên để gọi trực tiếp

**AI-found note:** đây là bài học rất gần case Replika: communication risk cộng với vendor risk mới là thứ giết sản phẩm.

---

# Top 5 KILL / Near-KILL priorities
1. Hallucinated policy / pricing — 16
2. Vendor rate-limit shock — 12
3. Prompt injection through customer text — 9
4. Viral screenshot incident — 9
5. Silent communication after degradation — 9

---

## Hai risk AI likely giúp tôi thấy rõ hơn
1. **ToS / acceptable use mismatch** — trước đó tôi chỉ nghĩ “vendor đổi giá hoặc rate limit”, chưa tách riêng risk ToS.  
2. **Founder bottleneck on policy updates** — đây không phải risk hào nhoáng nhưng rất thật ở startup nhỏ.

---

## Coverage check
- [x] Vendor
- [x] Customer-facing
- [x] Founder-bandwidth
- [x] Regulatory
- [x] Reputational

---

## Reflection cuối
Điểm tôi học được từ Day 21 là risk không nên viết như danh sách “AI có thể sai”. Với startup, risk phải viết theo cách founder có thể nhìn vào và hỏi ngay:  
**“Nếu chuyện này xảy ra, tôi mất bao nhiêu tháng runway, và tôi có chặn được trong 1 tuần không?”**
