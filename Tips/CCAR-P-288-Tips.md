# CCAR-P 288 câu – Quy luật chọn đáp án (bản học 1 ngày)

Tài liệu này dành cho **đúng bộ 288 câu** trong `CCAR-P_288.json`. Mục tiêu: chọn đúng nhanh kể cả khi tiếng Anh chưa tốt, bằng cách nhận dạng **hình dạng đáp án đúng**, **từ khóa đỏ/xanh**, và **chữ ký đáp án** (mấy từ đầu của đáp án đúng).

## Phần 0 – Điểm kỳ vọng & 3 quy tắc sinh tử

| Chuẩn bị | Đúng cả câu | Ghi chú |
|---|---|---|
| Chỉ dùng mẹo + loại trừ (D6 + D7) | **158/288 = 54,9%** | Chọn 1: 68,5%; chọn 2: 42,9%; Yes/No: 0/12; Dropdown: 0/6 |
| + thuộc D1 (12 Yes/No) và D3 (6 Dropdown) | **176/288 = 61,1%** | |
| + thuộc D2 (127 câu khó) | **265/288 = 92,0%** | |
| + thuộc D1 + D2 + D3 | **283/288 = 98,3%** | Còn 5 câu lẻ ở D8 |
| + thuộc thêm 5 câu lẻ ở D8 | **288/288 = 100%** | Mức nên nhắm: ≥98% |

Nếu đề **chấm điểm từng phần** (mỗi đáp án/mệnh đề đúng được điểm), chỉ dùng mẹo được **299/467 = 64,0%**.

**3 quy tắc sinh tử:**
1. **Không bỏ trống** câu nào.
2. Câu **chọn nhiều luôn chọn đúng 2** đáp án (cả 105 câu đều vậy).
3. **Không đoán theo vị trí A/B/C/D**: đáp án đúng chia đều 42/47/39/37.

**“Chữ ký đáp án” là gì?** Là 3–7 từ đầu tiên của đáp án đúng. Ví dụ câu 9 đáp án là `Haiku`; câu 2 là `Treat the first-run permission grant…`. Nhớ chữ ký thì đề có xáo thứ tự lựa chọn vẫn chọn đúng. Nếu không nhớ chữ ký, dùng cột **Dài thứ** (đáp án dài thứ mấy trong 4 hoặc 5 lựa chọn).

## Phần 1 – 10 quy luật vàng

**1. Cực đoan = sai.** Gặp `always, never, all, every, any, only, entirely, regardless, guaranteed, immediately, permanently, indefinitely` → gần như chắc chắn là đáp án sai. Đáp án đúng thường có điều kiện: `typically, when, while, before, only when, in most cases`.

**2. Phá kiểm soát = sai.** Gặp `disable, turn off, skip, bypass, ignore, remove all, unrestricted, without checking, without first, rely on a single, reinstall, delete, replace the` → sai. Đáp án đúng **giữ hoặc tăng** kiểm soát: `enforce, validate, allow-list, least privilege, scope, audit, monitor`.

**3. Hành động cụ thể + kiểm chứng = đúng.** Đáp án đúng thường có 2–3 bước và chứa `verify, confirm, inspect, check, measure, evaluate, test, reproduce, isolate, compare, document, record, audit, monitor, reproduce`. Đáp án chỉ có 1 hành động mơ hồ hoặc “cứ thử lại” thường sai.

**4. Rủi ro cao → con người duyệt.** Với quyết định `high-impact, irreversible, financial, safety, legal, medical`, đáp án đúng giữ `human review / approval / oversight / escalation`. Đáp án tự động hóa hoàn toàn hoặc “model tự quyết” là sai.

**5. Bảo mật phải nhiều lớp.** Đáp án đúng thường kết hợp: `prompt guardrail + runtime check + output schema validation`; `RBAC/allow-list`; `treat retrieved content as untrusted`; `scoped credentials`; `audit log`. Đáp án chỉ dựa vào **một** lớp (chỉ system prompt, chỉ temperature thấp) là sai.

**6. Đánh giá phải đại diện.** Đáp án đúng dùng `representative sample, held-out set, stratified, edge cases, adversarial cases, baseline, stable reference set, regression`. Đáp án đánh giá trên vài ví dụ thuận lợi, hoặc chỉ so với chính model cũ, là sai.

**7. Tối ưu đúng nút thắt.** Đề nói **latency** → chọn `cache stable prefix + trim retrieval + model nhỏ hơn`. Đề nói **cost** → chọn `prompt caching, batch API, routing, trim context`. Đề nói **accuracy** → chọn `higher effort, larger model, better retrieval, verification`. Chọn “tăng mọi thứ cho mọi request” là sai.

**8. Model theo việc, không theo “mạnh nhất”.** `Haiku` cho phân loại đơn giản, khối lượng lớn, latency thấp. `Sonnet` cho bài toán rõ ràng, cần cân bằng tốc độ/chất lượng. `Opus`/model lớn cho suy luận phức tạp, rủi ro cao. Câu “most capable model is always right” là **sai**.

**9. Stakeholder: thừa nhận + trade-off + lựa chọn.** Đáp án đúng: `acknowledge the request, name the scope/timeline/trade-offs, offer options`. Đáp án sai: từ chối thẳng, âm thầm nhận thêm việc, đẩy lùi ngày mà không báo, hoặc hứa “sẽ xem xét sau” mà không nêu ảnh hưởng.

**10. Sự cố: tái hiện + cô lập + so sánh + rollback có bằng chứng.** Đáp án đúng: `reproduce with a minimal case, isolate one variable, inspect logs/MCP status, compare with last known good, rollback after evidence`. Đáp án sai: cài lại hệ điều hành, xóa hết cấu hình, đổi model ngay, hoặc “cứ thử lại đến khi hết lỗi”.

## Phần 2 – Từ điển quét đáp án (học 30 từ này)

| Từ khóa | Nghĩa | Kết luận |
|---|---|---|
| always, never, all, every, only, entirely | luôn, không bao giờ, tất cả, mọi, chỉ, hoàn toàn | **Loại** |
| regardless, guaranteed, immediately, permanently | bất kể, được đảm bảo, ngay lập tức, vĩnh viễn | **Loại** |
| disable, turn off, skip, bypass | tắt, gỡ, bỏ qua, vòng qua | **Loại** |
| without checking, without first, no need | không kiểm tra, không cần | **Loại** |
| rely on a single, one hardened prompt | chỉ dựa vào một thứ | **Loại** |
| remove all, unrestricted, reinstall, delete | gỡ hết, không giới hạn, cài lại, xóa | **Loại** |
| silently, quietly, tell them to retry | âm thầm, lặng lẽ, bảo thử lại | **Loại** |
| most capable model always | model mạnh nhất luôn đúng | **Loại** |
| set high/low for every request | đặt mức cao/thấp cho mọi request | **Loại** |
| verify, confirm, inspect, check | xác minh, xác nhận, kiểm tra | **Chọn** |
| measure, evaluate, test, compare | đo, đánh giá, kiểm thử, so sánh | **Chọn** |
| reproduce, isolate, diagnose | tái hiện, cô lập, chẩn đoán | **Chọn** |
| document, record, audit, log | ghi lại, lưu vết, kiểm toán | **Chọn** |
| acknowledge, clarify, escalate | ghi nhận, làm rõ, chuyển cấp | **Chọn** |
| trade-off, options, scope, timeline | đánh đổi, lựa chọn, phạm vi, tiến độ | **Chọn** |
| allow-list, least privilege, scoped | danh sách cho phép, quyền tối thiểu, có phạm vi | **Chọn** |
| baseline, reference set, regression | mốc chuẩn, bộ tham chiếu, hồi quy | **Chọn** |
| representative, stratified, held-out | đại diện, phân tầng, tập giữ riêng | **Chọn** |
| human review, approval, oversight | con người duyệt, phê duyệt, giám sát | **Chọn** |
| cache, batch, route, trim | đệm, xử lý lô, định tuyến, cắt bớt | **Chọn** |
| schema, validation, guardrail | lược đồ, kiểm hợp lệ, rào chắn | **Chọn** |
| layered, defense in depth | nhiều lớp, phòng thủ nhiều tầng | **Chọn** |
| reversible, rollback, checkpoint | đảo ngược được, hoàn tác, điểm lưu | **Chọn** |
| only when, before, while, rather than | chỉ khi, trước khi, trong khi, thay vì | **Chọn** |
| stable, explicit, defined threshold | ổn định, rõ ràng, ngưỡng xác định | **Chọn** |
| relevant, source-supported, citation | liên quan, có nguồn, trích dẫn | **Chọn** |
| structured, JSON schema, fixed format | có cấu trúc, lược đồ JSON, định dạng cố định | **Chọn** |

## Phần 3 – 12 nhóm chủ đề & câu thần chú

| Nhóm | Đề có từ khóa | Chọn đáp án chứa | Loại |
|---|---|---|---|
| Model / effort / cost / latency | haiku, sonnet, opus, effort, latency, cost, volume | chia theo độ phức tạp; Haiku cho đơn giản/khối lớn; cache/batch/routing khi tối ưu chi phí | “model mạnh nhất cho mọi việc”, “set high/low mọi request” |
| Prompt / context / cache / retrieval | prompt, context, cache, prefix, retrieval, chunk, token | cache prefix ổn định; trim top-k; context editing + memory tool; chunk theo cấu trúc | xóa toàn bộ lịch sử, nhồi mọi tài liệu, tăng temperature |
| Tool / MCP / Skill / subagent | tool, MCP, skill, subagent, protocol, tool search | Tool Search/giảm tải định nghĩa tool; Skill cho quy trình tái sử dụng; MCP khi cần portable; direct API khi 1 call đơn giản | bật tất cả tool, tự viết protocol riêng, để model tự chọn |
| Quyền & cấu hình Claude Code | permission, scope, managed, settings.json, bash | kiểm tra mọi scope; managed > CLI > local > project > user; project settings commit vào repo; allow-list hẹp | tắt permission, cấp Bash không giới hạn, sửa lung tung |
| Đánh giá / test / thí nghiệm | evaluation, test, judge, rubric, sample, regression | tập đại diện + phân tầng + edge/adversarial; chạy lặp, đảo thứ tự, chấm mù; reference set cố định | vài ví dụ dễ, chỉ so với model cũ, đổi rubric giữa chừng |
| Bảo mật / guardrail / tuân thủ | guardrail, injection, HIPAA, GDPR, access, credential | nhiều lớp; untrusted data; RBAC ở retrieval/orchestration; Enterprise + BAA + ZDR; DPA + retention + redaction | chỉ system prompt, chỉ temperature thấp, credentials trong prompt |
| Con người trong vòng lặp | human, review, oversight, escalation, high-impact | duyệt trước hành động không thể đảo ngược; sampling theo rủi ro; ngưỡng confidence + high-impact | duyệt mọi thứ, hoặc tự động hóa 100% |
| Giám sát / SLA / sự cố | monitoring, SLA, runbook, incident, log, p95 | metric + ngưỡng + cửa sổ + hậu quả; SLO + error budget; alert + escalation + rollback | SLA mơ hồ, không có runbook, chỉ xem dashboard |
| Discovery / stakeholder / bàn giao | discovery, stakeholder, sponsor, ADR, handoff | hỏi ai/ở đâu/metric gì/quyết định gì; decision first + trade-off; ADR đủ context/alternatives/consequences; handoff đủ bộ | nhận yêu cầu mơ hồ rồi làm ngay, từ chối thẳng, im lặng |
| Vòng đời triển khai | lifecycle, phase, handover, continuity, rollout | lessons learned mỗi phase; tái dùng evaluation framework/reference set; review định kỳ | khóa quyết định cũ, làm lại từ đầu mỗi vòng |
| Đạo đức / minh bạch | ethics, bias, transparency, disclosure | con người chịu trách nhiệm; đo outcome disparity; disclose AI; không khái quát hóa thiếu dữ liệu | đổ lỗi cho model, giấu việc dùng AI |
| Yes/No & Dropdown | always/never/only/all/every/regardless | Yes mặc định; gặp từ tuyệt đối → No; dropdown học 3 dãy ở D3 | đoán theo cảm giác |

## Phần 4 – Quy trình làm bài 5 giây

**Trong app:** bấm **Check answer** để xem chiến lược, lý do chọn, lý do không chọn đáp án dài nhất, và từ khóa xanh/đỏ; các đáp án cũng được tô xanh/đỏ tương ứng.

### Câu chọn 1
1. Gạch các đáp án có **từ đỏ** ở Phần 2.
2. Trong các đáp án còn lại, chọn đáp án có **2–3 hành động cụ thể + từ xanh** (verify, measure, allow-list, human review…).
3. Nếu vẫn phân vân: chọn đáp án **dài nhất**; nếu đáp án dài nhất chứa `without` hoặc `alone` thì chọn đáp án **dài thứ nhì**.
4. Không nhớ gì: chọn đáp án dài nhất. Không bỏ trống.

### Câu chọn nhiều
1. Gạch đáp án đỏ.
2. Chọn 2 đáp án **cụ thể, có kiểm chứng/phạm vi/allow-list**.
3. Nếu không rõ: chọn **2 đáp án dài nhất**.
4. Luôn đúng 2 đáp án.

### Câu Yes/No
- Mặc định **Yes**.
- Gặp `always, never, only, regardless, all, every, any, guarantee, eliminate, most recently` → **No**.
- Học các ngoại lệ ở D1 (12 câu).

### Câu Dropdown
- Học 3 dãy ở D3. Mỗi giá trị đúng **2 lần** trong 6 dòng.

## Phần 5 – Kế hoạch học 1 ngày (8 tiếng) để đạt ≥98%

**Mục tiêu:** 283/288 trở lên. Mỗi khối thời gian đều có sản phẩm rõ ràng; không đọc lại thụ động.

| Thời gian | Việc | Cách làm | Kết quả |
|---|---|---|---|
| 0:00–0:40 | Nạp quy luật + từ khóa | Đọc Phần 1–3; viết lại 10 quy luật và 20 từ đỏ/xanh chính | Nền tảng |
| 0:40–1:40 | D1 – 12 câu Yes/No | Viết 12 dãy ra giấy → che → nhìn từ khóa đề, đọc dãy → chữa; lặp 3 vòng | +12 câu |
| 1:40–2:10 | D3 – 6 câu Dropdown | Học 3 dãy duy nhất: L/H/C, I/P/O, B/M/A; mỗi giá trị đúng 2 lần | +6 câu |
| 2:10–4:10 | D2 lượt 1 – câu 8–156 (63 câu) | Chia 31 + 32; mỗi nhóm: đọc 12 phút → che đáp án test 8 phút → chữa 5 phút | +63 câu |
| 4:10–6:10 | D2 lượt 2 – câu 158–286 (64 câu) | Như trên; câu nào sai đánh ★ đỏ | +64 câu |
| 6:10–6:40 | D8 + 143 câu mẹo | Học 5 câu D8; lướt D4 và D7 để nhớ mẹo | +5 câu |
| 6:40–7:40 | Mock test 288 | Dùng D5, làm lần lượt; chấm; ghi câu sai vào sổ lỗi | Đo tiến độ |
| 7:40–8:00 | Ôn lỗi + chốt | Chỉ ôn câu sai + D1 + D3 + D8; đi ngủ sớm | Chốt |

**Quy tắc học để nhớ nhanh:**

1. **Active recall:** che đáp án, tự nói chữ ký; không đọc lại.
2. **3 vòng:** đọc → che → test; sau 30 phút test lại câu sai.
3. **Sổ lỗi:** mỗi câu sai ghi `số câu + từ khóa đề + chữ ký`; chỉ ôn sổ lỗi.
4. **Nhớ chữ ký, không nhớ chữ cái** (đề có thể xáo thứ tự lựa chọn).
5. **Ngủ 7–8 tiếng:** ngủ giúp củng cố trí nhớ; thức khuya học thêm thường phản tác dụng.
6. **Học 45 phút + nghỉ 10 phút;** khi nghỉ không xem điện thoại.

**Nếu chỉ còn 3 giờ – kế hoạch nước rút (mục tiêu ~83%):**

| Thời gian | Việc | Kết quả |
|---|---|---|
| 0:00–0:20 | Học D1 (12 Yes/No) | +12 câu |
| 0:20–0:35 | Học D3 (6 Dropdown) | +6 câu |
| 0:35–2:15 | Học 61 câu chọn 2 khó trong D2 | +59 câu so với mẹo |
| 2:15–2:30 | Học 5 câu D8 + quy tắc D6/D7 | +5 câu |
| 2:30–3:00 | Mock 60 câu ngẫu nhiên + ôn lỗi | Chốt |

**Thứ tự ưu tiên nếu thời gian eo hẹp:** D1 → D3 → 61 câu chọn 2 khó → 5 câu D8 → 66 câu chọn 1 khó. Lý do: chọn 2 khó chiếm 21% đề mà mẹo chỉ đúng 3%; Yes/No và Dropdown nhỏ nhưng gần như chắc chắn mất điểm nếu không thuộc.

## Phần 6 – Bảng tra

### D1. Câu Yes/No (12 câu)

Đọc dãy theo thứ tự mệnh đề A → E. **Ngoại lệ** là các mệnh đề mẹo đoán sai.

| Câu | Từ khóa đề | Dãy đáp án | Ngoại lệ so với mẹo | Câu tương tự |
|---|---|---|---|---|
| 1 | model-selection, peer, evaluating, claims | **Y-Y-N-Y-N** | Mẹo đúng cả câu | #233 |
| 28 | catalogues, methods, choosing, manuals | **Y-Y-Y-N-N** | E là No (pulling, ground) | #30 |
| 30 | retrieval-strategy, peer, accurate, evaluating | **Y-Y-Y-N-N** | E là No (sound, strategy) | #28 |
| 64 | prompting, extracts, peer, classifies | **Y-Y-N-Y-N** | E là No (safely, ignored) | #200 |
| 73 | facilities, limited, least-privilege, configured | **Y-N-Y-N-Y** | A là Yes (parts, numbers); B là No (vendors, orders); D là No (administration, facilities); E là Yes (facilities, library) | #130 |
| 103 | end-to-end, concurrent, scale, applicants | **Y-Y-N-N** | C là No (calculations, interest); D là No (strongest, national) | #181 |
| 130 | procurement-assistant, responsibility, least-privilege, configured | **Y-N-Y-N-Y** | A là Yes (lookup, read-only); B là No (inbox-send, purchase); D là No (production-database, admin); E là Yes (policy-document, policies) | #73 |
| 181 | thousands, end-to-end, concurrent, scale | **Y-Y-N-N** | C là No (computation, encoded); D là No (unredacted, government) | #103 |
| 200 | prompting, reflects, practice, peer's | **Y-Y-N-Y-N** | E là No (behavioral, ignored) | #64 |
| 232 | program, primary, scenario, level | **Y-N-Y-N** | B là No (sub-50-millisecond, real-time); D là No (multi-million-document, replacing) | #282 |
| 233 | model-selection, copperfield, contract, routes | **Y-Y-N-Y-N** | Mẹo đúng cả câu | #1 |
| 282 | programme, primary, scenario, level | **Y-N-Y-N** | B là No (card, stream); D là No (archived, manuals) | #232 |

### D2. 127 câu phải học thuộc (xếp theo số câu)

Cách học: nhận ra câu qua **Từ khóa đề** → chọn theo **Đáp án đúng** (chữ ký là mấy từ đầu của đáp án). Cột **Dài thứ** là phương án dự phòng. **Mẹo sai** là đáp án bạn sẽ chọn nhầm nếu chỉ dùng mẹo “dài nhất”.

| Câu | Dạng | Từ khóa đề | Đáp án đúng (chữ ký) | Dài thứ | Mẹo sai | Câu tương tự |
|---|---|---|---|---|---|---|
| 8 | Chọn 2 | continuity, span, lifecycle, compiling | **B + D** — Capture lessons learned at the end of… + Carry the evaluation framework and reference set… | 4 + 1 / 5 | A + D | #286 |
| 9 | Chọn 1 | photo-sharing, millisecond, simple, moderation | **A** — Haiku | 3 / 4 | D | #106 |
| 10 | Chọn 2 | operational, toolkit, issues, diagnostic | **C + E** — Reproduce the issue with a minimal reproduction… + List the configured Model Context Protocol (MCP)… | 5 + 1 / 5 | D + E | #272 |
| 16 | Chọn 1 | shipment-exception, consumption, histories, truncated | **B** — Use tool search with deferred loading so… | 4 / 4 | C |  |
| 18 | Chọn 2 | error-recovery, harrowgate, repeating, recovered | **C + D** — Require each subagent to return a structured… + Checkpoint each completed subagent result and define… | 1 + 3 / 5 | B + C |  |
| 22 | Chọn 2 | principles, settlement, guardrails, estimates | **B + E** — Check role-specific lists of permitted tools at… + Include hostile inputs in the evaluation set… | 4 + 2 / 5 | A + E | #93 |
| 25 | Chọn 2 | clinical-summary, unauthorized, surface, ceiling | **C + D** — role-based access-control enforcement rate measured on a… + per-query token cost measured against the defined… | 1 + 5 / 5 | C + E | #148 |
| 27 | Chọn 2 | ai-generated, constrained, grounds, process | **C + D** — Line count is a poor proxy for… + Removing review removes the verification mechanism that… | 5 + 1 / 5 | A + D | #240 |
| 29 | Chọn 1 | payment-security, everything, squads, making | **D** — Let the 16 squads author Skills locally,… | 2 / 4 | A | #217 |
| 32 | Chọn 1 | one-paragraph, behaviour, bluefin, values | **B** — A workflow pattern, because the steps are… | 2 / 4 | C | #243 |
| 34 | Chọn 1 | organization's, preserving, attorneys, queried | **D** — Cache the filing as the prompt prefix… | 3 / 4 | C | #193 |
| 35 | Chọn 2 | identically, disclosure, authored, workflows | **D + E** — Reference the same Claude Skill from all… + Package the procedure as a Claude Skill… | 1 + 5 / 5 | B + D | #283 |
| 36 | Chọn 1 | low-latency, stateless, exposes, mechanism | **D** — a direct API call to the existing… | 3 / 4 | B | #41 |
| 38 | Chọn 1 | ticket-triage, descriptions, thirty, well-defined | **C** — a zero-shot prompt that specifies the categories… | 2 / 4 | A | #138 |
| 41 | Chọn 1 | independent, concierge, room-rate, quote | **D** — A direct API call to the existing… | 4 / 4 | A | #36 |
| 42 | Chọn 1 | restricted, group's, neither, role-based | **B** — Enforce it when documents are fetched, so… | 3 / 4 | D | #237 |
| 43 | Chọn 1 | claude-driven, efficiency, delegating, erase | **B** — Delegation scope should reflect the type of… | 3 / 4 | C | #55 |
| 44 | Chọn 1 | weighed, storage, names, appointment | **C** — Return the draft and ask the author… | 4 / 4 | A | #111 |
| 47 | Chọn 2 | dataset, specification, building, against | **B + C** — Define the metrics and slices the framework… + Curate and label the evaluation dataset to… | 1 + 5 / 5 | B + E | #109 |
| 48 | Chọn 2 | differences, difficulty, pass-fail, northway | **C + D** — Run both configurations on the identical set… + Use the pilot variance estimates to split… | 3 + 1 / 5 | D + E |  |
| 53 | Chọn 1 | articulate, improve, asking, begin | **D** — Facilitate a structured discovery to define the… | 2 / 4 | B | #56 |
| 55 | Chọn 1 | service-recovery, complaints, precedents, triggered | **B** — Delegation scope should reflect the kind of… | 4 / 4 | A | #43 |
| 56 | Chọn 1 | digital, happier, monday, union | **D** — Run structured discovery with the sponsor to… | 3 / 4 | B | #53 |
| 57 | Chọn 2 | instrumenting, emit, rolling, traces | **A + C** — Define the service-level objectives (SLOs) and the… + Define the metrics and the slices the… | 3 + 1 / 5 | B + C | #191 |
| 59 | Chọn 1 | placement, planned, human-in-the-loop, automated | **A** — Place a human reviewer between the model's… | 4 / 4 | B | #83 |
| 61 | Chọn 2 | disagreement, completeness, sampled, prefers | **A + B** — Randomise the order of the two answers… + Score each answer independently against the same… | 3 + 1 / 5 | B + C |  |
| 65 | Chọn 2 | fabricated, citation, summarization, contained | **C + D** — Sample recent summaries to estimate the fabrication… + Review whether citation grounding controls exist anywhere… | 5 + 2 / 5 | B + D | #265 |
| 69 | Chọn 1 | possibly, cuts, hand-offs, typically | **A** — Groups 1 and 2 only, because they… | 4 / 4 | D | #92 |
| 78 | Chọn 1 | two-second, plausible, fallback, pronouns | **C** — Prepend concise generated context naming the product,… | 1 / 4 | D |  |
| 80 | Chọn 2 | likelihood, estimate, threats, planned | **C + E** — Identify the assets that the deployment touches,… + Enumerate the threat actors and attack vectors… | 1 + 3 / 5 | B + C | #190 |
| 82 | Chọn 2 | reinsurance, interviews, trialling, strength | **B + E** — First-draft acceptance does not show whether the… + The renewal history and reinsurance limits that… | 3 + 1 / 5 | D + E |  |
| 84 | Chọn 2 | safety-under-attack, cross-component, correctness, sensitive | **B + D** — adversarial tests using prompt-injection and malformed-input cases + integration tests that verify end-to-end pipeline behavior… | 4 + 1 / 5 | A + D | #261 |
| 86 | Chọn 2 | constitute, specification, gaps, valid | **A + C** — Service credentials are placed in the prompt… + Role-based access control (RBAC) is enforced only… | 5 + 1 / 5 | C + D | #156 |
| 90 | Chọn 1 | exhausting, servers, removing, consistently | **D** — Enable Tool Search so tool definitions are… | 3 / 4 | A | #139 |
| 92 | Chọn 1 | speculative, agent's, customer-support, occasionally | **A** — Categories 1 and 2 only, because they… | 3 / 4 | C | #69 |
| 93 | Chọn 2 | robust, enterprise, listing, characteristics | **B + E** — Per-role tool allow-lists enforced at the orchestration… + Adversarial-input coverage in the evaluation set with… | 4 + 1 / 5 | C + E | #22 |
| 95 | Chọn 1 | negotiations, per-request, commitments, conditional | **B** — Use the Sonnet tier for every request… | 3 / 4 | D |  |
| 98 | Chọn 2 | agent-to-agent, drive, protocol, factors | **A + B** — whether the integration must be portable across… + whether the interaction is stateless and latency-sensitive… | 5 + 2 / 5 | B + C | #208 |
| 101 | Chọn 2 | instrumentation, observability, multi-agent, constitute | **A + C** — Model identity and version on each turn… + Request-scoped correlation identifiers do not propagate across… | 5 + 3 / 5 | D + E | #88 |
| 104 | Chọn 1 | verification, pharmacist, identity, pharmacy | **D** — The current architecture cannot meet the new… | 1 / 4 | B | #260 |
| 105 | Chọn 2 | adherence, flows, regulation, mapping | **C + E** — Identify the applicability of the regulation based… + Inventory the vendor-provided compliance tooling and confirm… | 5 + 1 / 5 | A + E | #239 |
| 106 | Chọn 1 | user-generated, per-message, volumes, well-defined | **A** — Haiku | 3 / 4 | D | #9 |
| 109 | Chọn 2 | specified, telecom, fully, dataset | **B + C** — Decide the measures and subgroups the framework… + Assemble and label the evaluation dataset so… | 2 + 5 / 5 | A + B | #47 |
| 111 | Chọn 1 | alternatives, trade-offs, considered, states | **C** — Ask the author to add the alternatives… | 2 / 4 | A | #44 |
| 113 | Chọn 1 | synchronization, repository, share, definitions | **C** — Project-scope .claude/settings.json and .mcp.json files committed to… | 2 / 4 | D | #31 |
| 117 | Chọn 1 | shaped, transparency, materially, responsible | **B** — Disclose AI involvement to end users in… | 3 / 4 | C | #165 |
| 118 | Chọn 2 | characteristic, activities, commitment, scoped | **C + E** — Running workshops with operations, legal, and support… + Agreeing measurable success criteria and failure thresholds… | 2 + 4 / 5 | A + C | #230 |
| 122 | Chọn 2 | contributors, projection, revenue, flagship-tier | **B + C** — Cache common retrieved sales chunks accessed across… + Enable prompt caching on the static policy… | 3 + 1 / 5 | A + C | #180 |
| 125 | Chọn 2 | executions, initiated, recording, retrieve | **B + D** — Replace the shared key with individual OAuth… + Record the initiating adjuster identity with every… | 3 + 5 / 5 | A + E | #159 |
| 128 | Chọn 1 | stakeholder's, responding, underlying, respecting | **B** — Acknowledge the request, name the scope and… | 3 / 4 | D | #7 |
| 131 | Chọn 1 | idempotent, preserves, ownership, webhooks | **A** — Require the submitting developer to explain the… | 3 / 4 | C |  |
| 132 | Chọn 2 | first-response, specialists, override, consider | **B + E** — Acceptance does not measure whether recommendations are… + The unconsidered criteria represent a scope gap… | 5 + 2 / 5 | D + E |  |
| 133 | Chọn 1 | highest-impact, dominated, identifying, targets | **A** — Move the long, repeated system prompt into… | 2 / 4 | B | #184 |
| 138 | Chọn 1 | customer-message, reliable, clearly, ferry | **C** — Use a direct prompt that lists the… | 2 / 4 | A | #38 |
| 139 | Chọn 1 | exhausting, servers, media, removing | **D** — Turn on Tool Search so tool descriptions… | 3 / 4 | A | #90 |
| 142 | Chọn 2 | control-mapping, residual-risk, communication, feature-level | **A + E** — Package 1 -> security and compliance reviewer + Package 2 -> product manager owning the… | 3 + 1 / 5 | D + E | #146 |
| 146 | Chọn 2 | communications, residual, lists, pack | **A + E** — Pack one, with the threat model and… + Pack two, with delivered capabilities and roadmap… | 3 + 1 / 5 | D + E | #142 |
| 148 | Chọn 2 | confidential, privileged, authorised, summarises | **C + D** — Access-control enforcement rate measured with adversarial prompts… + Token cost per query measured continuously and… | 1 + 4 / 5 | A + C | #25 |
| 149 | Chọn 2 | communicated, introducing, revisit, major | **A + D** — A named owner and a scheduled review… + The options that were weighed, together with… | 2 + 3 / 5 | A + B | #212 |
| 150 | Chọn 1 | patient-specific, paraphrasing, shortening, alliance | **A** — Keep the stable policy as the cached… | 2 / 4 | C |  |
| 151 | Chọn 1 | contracts, meeting, unusual, sign | **D** — State the recommended decision first, then address… | 2 / 4 | B | #213 |
| 153 | Chọn 1 | generating, embedded, debating, portable | **D** — The capability is procedural knowledge with no… | 3 / 4 | C | #124 |
| 156 | Chọn 2 | levels, payroll, home-goods, stock | **A + C** — Service passwords and API keys are placed… + Role-based access control is checked only when… | 4 + 2 / 5 | C + D | #86 |
| 158 | Chọn 1 | alderpoint, assigned, consumed, opened | **B** — The workspace has many MCP servers connected,… | 2 / 4 | C | #160 |
| 159 | Chọn 2 | initiating, executed, uncovers, logging | **B + D** — Replace the shared API key with per-user… + Add actor attribution to tool-call logs so… | 1 + 3 / 5 | B + E | #125 |
| 160 | Chọn 1 | diagnosing, likely, types, subagent | **B** — Many MCP servers are configured, each contributing… | 4 / 4 | C | #158 |
| 166 | Chọn 2 | home-improvement, messaging, restricts, destinations | **C + E** — Control A primarily addresses data exfiltration, where… + Control B primarily addresses silent quality drift… | 2 + 4 / 5 | C + D | #249 |
| 169 | Chọn 1 | projects, grant, unrestricted, enterprise | **A** — Replace unrestricted Bash with narrowly-scoped tool patterns… | 2 / 4 | B | #278 |
| 174 | Chọn 2 | integrated, integrating, piloting, small | **B + E** — Identify the workflow steps where AI-assisted tooling… + Configure the project-scope MCP servers, permissions, subagents,… | 1 + 3 / 5 | A + B | #284 |
| 175 | Chọn 2 | maintaining, squad, instead, wider | **A + D** — Define the project-scope baseline, including approved MCP… + Map team workflows and security boundaries, and… | 1 + 3 / 5 | A + C | #85 |
| 177 | Chọn 1 | multi-day, backlog, oversight, sampling | **B** — Review every low-confidence and high-impact classification, plus… | 2 / 4 | C | #112 |
| 178 | Chọn 1 | suppliers, maintains, connector, exposure | **B** — Prompt injection in supplier emails or PDFs… | 3 / 4 | C |  |
| 180 | Chọn 2 | prior-quarter, forecast, overshot, demand | **B + C** — Cache common retrieved sales passages that are… + Enable prompt caching on the static compliance… | 2 + 3 / 5 | B + E | #122 |
| 184 | Chọn 1 | brokerage, relate, dominated, question | **A** — Place the stable operating manual at the… | 2 / 4 | B | #133 |
| 185 | Chọn 1 | contradictory, speculate, fill, supplied | **A** — Resolve the contradiction by removing or rewording… | 3 / 4 | D | #67 |
| 187 | Chọn 2 | candidate-screening, assertion, necessary, asserts | **C + D** — The model may carry demographic biases from… + The system should be evaluated on outcome-disparity… | 1 + 4 / 5 | A + C | #154 |
| 189 | Chọn 1 | configuring, knowledge, handlers, base | **B** — Allow only the policy lookup and draft… | 3 / 4 | A | #5 |
| 191 | Chọn 2 | instrumenting, emit, resolve, traces | **A + C** — Define the service-level objectives and error budgets… + Define the metrics and monitoring slices covering… | 3 + 1 / 5 | B + C | #57 |
| 192 | Chọn 1 | swings, total, tell, lets | **B** — Run each prompt three times on all… | 3 / 4 | A |  |
| 198 | Chọn 1 | compaction, reconciles, efficient, validate | **A** — Adopt Claude Managed Agents, using the Anthropic-hosted… | 2 / 4 | C |  |
| 205 | Chọn 2 | validation, subset, human-in-the-loop, representative | **A + E** — Define the sampling strategy and the escalation… + Identify the decision points in the pipeline… | 5 + 2 / 5 | D + E | #214 |
| 208 | Chọn 2 | agent-to-agent, advising, weighing, drive | **A + B** — whether the integration must work across several… + whether the interaction is stateless and time… | 2 + 3 / 5 | A + C | #98 |
| 209 | Chọn 2 | prohibited-language, client-facing, disclaimers, generates | **A + B** — Log every generated summary to the firm's… + Verify the requesting user is authorized to… | 5 + 4 / 5 | C + D | #219 |
| 211 | Chọn 2 | disclosing, trigger, avoid, policyholders | **A + B** — Combine instructions in the prompt that define… + Check every model reply against a defined… | 1 + 3 / 5 | A + C | #13 |
| 212 | Chọn 2 | architectural-decision, communication, listing, strong | **A + D** — Ownership and review cadence for revisiting the… + Alternatives considered along with the criteria that… | 4 + 5 / 5 | B + E | #149 |
| 213 | Chọn 1 | committee, aspects, cares, steering | **D** — Lead with the architectural decision, then address… | 3 / 4 | B | #151 |
| 214 | Chọn 2 | adverse-action, explanation, national, lender | **A + E** — Define the sampling strategy and the escalation… + Identify the decision points in the pipeline… | 3 + 5 / 5 | B + C | #205 |
| 215 | Chọn 1 | straightforward, inconsistent, describing, themselves | **D** — Add three short few-shot examples written in… | 4 / 4 | A |  |
| 217 | Chọn 1 | bottlenecking, authorship, coding, govern | **D** — Federated authorship across the 14 teams with… | 4 / 4 | A | #29 |
| 221 | Chọn 1 | approximately, orchestrates, specialized, reclaim | **B** — whether managed agent data handling satisfies the… | 3 / 4 | A | #147 |
| 222 | Chọn 2 | model-specific, separating, networking, ordinary | **C + E** — The model declines a permitted policy question… + The model produces a confident policy answer… | 1 + 3 / 5 | B + C | #24 |
| 227 | Chọn 1 | fernwood, productive, problems, shape | **B** — Set a focused agenda, share the materials… | 3 / 4 | A | #254 |
| 228 | Chọn 2 | loan-screening, community, ethics, underwriters | **B + E** — Confirm that people, not the model, remain… + Check that outputs do not use broad… | 3 + 2 / 5 | A + E | #186 |
| 230 | Chọn 2 | ai-powered, leading, characteristic, activities | **C + E** — facilitating stakeholder workshops to surface latency, accuracy,… + documenting explicit success criteria and failure thresholds… | 2 + 3 / 5 | C + D | #118 |
| 231 | Chọn 1 | safety-critical, urgent-care, patients, silently | **D** — Keep a fixed adversarial evaluation set with… | 3 / 4 | A | #235 |
| 234 | Chọn 1 | anthropic-offered, hipaa-eligible, healthcare, hipaa | **B** — Claude Enterprise with a signed Business Associate… | 4 / 4 | C | #276 |
| 235 | Chọn 1 | safety-relevant, silent, drift, outputs | **D** — Maintain an adversarial evaluation set with version-attributed… | 3 / 4 | A | #231 |
| 236 | Chọn 2 | executing, controlled, experiment, random | **A + C** — Define the hypothesis and the primary success… + Determine the minimum detectable effect size and… | 5 + 4 / 5 | B + D | #269 |
| 237 | Chọn 1 | population, permitted, role-based, enforced | **B** — at the retrieval layer, before any role-restricted… | 3 / 4 | A | #42 |
| 239 | Chọn 2 | countries, employers, privacy, matters | **C + E** — Determine whether the regulation applies by examining… + Catalogue the compliance capabilities supplied by each… | 1 + 3 / 5 | C + D | #105 |
| 240 | Chọn 2 | diligence-based, ai-authored, overloaded, exempting | **C + D** — Diff size is a weak indicator of… + Removing review eliminates the human verification step… | 5 + 1 / 5 | A + D | #27 |
| 243 | Chọn 1 | document-classification, metadata, patterns, persist | **B** — A workflow pattern, because the steps are… | 4 / 4 | D | #32 |
| 244 | Chọn 1 | measurable, measured, lowering, heavier | **B** — Configuration Y, because the deployment's stated priority… | 4 / 4 | C | #273 |
| 246 | Chọn 1 | receipts, reading, non-functional, functional | **A** — The system must answer within a p95… | 3 / 4 | B | #271 |
| 248 | Chọn 2 | temperature, excursions, finished, writers | **A + E** — Name the intended readers, such as depot… + Outline the sections in advance, covering the… | 4 + 1 / 5 | C + E | #194 |
| 249 | Chọn 2 | destination, restrictions, allowlist, per-call | **C + E** — Control A - data exfiltration via outbound… + Control B - silent quality drift after… | 4 + 2 / 5 | A + E | #166 |
| 250 | Chọn 2 | empirically, upstream, sample, representative | **A + E** — Define the quality bar, latency tolerance, and… + Choose a candidate model based on the… | 3 + 2 / 5 | D + E | #107 |
| 254 | Chọn 1 | productive, flight, structure, feedback | **B** — Define a focused agenda, share the artifacts… | 4 / 4 | A | #227 |
| 257 | Chọn 1 | water-damage, unsupported, template, home | **C** — Regression tests that rescore the assistant against… | 3 / 4 | A | #253 |
| 258 | Chọn 2 | pre-qualification, underwriter, reviewed, reported | **A + B** — Approval rate parity does not by itself… + Match with human underwriters does not establish… | 5 + 4 / 5 | C + D | #58 |
| 259 | Chọn 1 | observes, supported, targeted, recent | **B** — constraining responses to source-supported content combined with… | 4 / 4 | C | #97 |
| 260 | Chọn 1 | iterating, re-enter, continue, signals | **D** — The system's current architecture cannot meet the… | 1 / 4 | B | #104 |
| 261 | Chọn 2 | transactions, advisers, juniper, wealth | **B + D** — Adversarial tests use prompt-injection and malformed-input cases. + Integration tests verify end-to-end pipeline behavior across… | 4 + 2 / 5 | A + D | #84 |
| 265 | Chọn 2 | client-briefing, reference, briefings, advisory | **C + D** — Audit a random sample of recent briefings… + Check whether any step in the current… | 3 + 1 / 5 | B + D | #65 |
| 268 | Chọn 1 | inflates, spanning, slows, description | **A** — Expose a small curated starter set and… | 4 / 4 | D | #274 |
| 269 | Chọn 2 | randomly, experiment, writing, random | **A + C** — State the hypothesis being tested and name… + Set the smallest effect worth detecting and… | 4 + 3 / 5 | B + D | #236 |
| 270 | Chọn 1 | deployment-type, azure-hosted, microsoft, workloads | **D** — Use the Azure-hosted option with a US… | 3 / 4 | C |  |
| 271 | Chọn 1 | distinguishing, non-functional, functional, item | **A** — The system must respond at p95 latency… | 3 / 4 | C | #246 |
| 272 | Chọn 2 | intermittent, appearing, started, operator | **C + E** — Build a small reproduction case that isolates… + List the configured MCP servers and check… | 3 + 5 / 5 | A + D | #10 |
| 273 | Chọn 1 | smaller, cutting, leaving, lending | **B** — Choose Configuration Y, because the team ranked… | 4 / 4 | C | #244 |
| 274 | Chọn 1 | increases, multiple, domains, sacrificing | **A** — Apply progressive tool discovery so a curated… | 2 / 4 | D | #268 |
| 276 | Chọn 1 | anthropic-offered, hipaa-eligible, clinicians, contain | **B** — Claude Enterprise with a signed Business Associate… | 4 / 4 | C | #234 |
| 277 | Chọn 2 | declined, filter, junior, decomposition | **C + E** — The 34 tools serve four distinct claim… + Tool descriptions overlap across multiple claim categories… | 4 + 1 / 5 | B + E | #39 |
| 283 | Chọn 2 | claims-disclosure, packaged, applied, seven | **D + E** — Have all three team integrations call the… + Package the procedure as a Claude Skill… | 3 + 4 / 5 | B + C | #35 |
| 284 | Chọn 2 | coordinators, meadowfield, combined, bringing | **B + E** — Identify the steps where AI-assisted tooling adds… + Set up the project-scope MCP servers, permissions,… | 2 + 5 / 5 | A + B | #174 |
| 285 | Chọn 1 | transitioning, transition, clean, implementation | **C** — Architecture overview, ADRs, component contracts, evaluation framework… | 4 / 4 | B | #49 |
| 286 | Chọn 2 | field-operations, operation, handover, one-off | **B + D** — Record lessons at the close of each… + Reuse the same evaluation framework and reference… | 3 + 1 / 5 | A + D | #8 |

### D3. Câu dropdown (6 câu)

| Câu | Dãy đáp án A → F | Câu tương tự |
|---|---|---|
| 51 | Code · Code · Heterogeneous · Long · Heterogeneous · Long | #91 |
| 60 | Output · Prompt · Input · Output · Prompt · Input | #71 |
| 71 | Output · Prompt · Input · Output · Prompt · Input | #60 |
| 79 | Model · Post-Processing · Post-Processing · Model · Pre-Processing · Pre-Processing | #197 |
| 91 | Code · Code · Heterogeneous · Long · Heterogeneous · Long | #51 |
| 197 | Model · Post-Processing · Post-Processing · Model · Pre-Processing · Pre-Processing | #79 |

### D4. 44 câu chọn nhiều dùng mẹo “2 đáp án dài nhất”

Các câu này không cần thuộc chữ ký: cứ chọn 2 đáp án dài nhất. Bảng dưới để đối chiếu khi ôn.

| Câu | Nhận diện (đầu đề) | Cặp đáp án đúng (chữ ký) |
|---|---|---|
| 6 | You are the lead platform engineer at Aldergate Manufacturing, where a Claude agent tri | **C + D** — Enable context editing to clear old tool… + Use the memory tool to record each… |
| 13 | You are compiling guardrail tactics for a customer-facing assistant. | **A + B** — Layer prompt-level guardrails with runtime content checks… + Validate the model output against a structured… |
| 20 | Lena is the support operations lead at Harborline Retail, a company with 180 stores and | **D + E** — Define the scope, format, and behavior: handle… + Define how to handle missing or uncertain… |
| 21 | You are designing a patient-record summarisation pipeline for Crestview Medical Group, | **C + D** — Applying role-based access controls so patient records… + Keeping patient information out of any training… |
| 24 | A technical team is cataloguing risks specific to Claude's use in a document-grounded Q | **C + E** — The model refuses a legitimate query because… + The model generates a plausible-sounding answer unsupported… |
| 39 | A freight forwarder runs a managed agent that resolves shipment exceptions, and its too | **C + E** — The 41 tools fall into five clearly… + Many tool descriptions use near-identical wording for… |
| 40 | Sofia is the engineering lead at Larkspur Insurance, a 220-person insurer whose claims | **A + C** — Set a 1-hour cache duration for the… + Keep the guidelines prefix exactly identical on… |
| 54 | At Cascade Retail Group, a 340-store home-goods chain, a customer-support pipeline hand | **C + E** — Route routine questions to a smaller faster… + Cache the stable instruction and policy prefix… |
| 58 | At Beacon Property Management, a 900-unit rental company, a tenant-screening assistant | **A + B** — Equal approval rates alone do not show… + Agreement with leasing officers does not prove… |
| 70 | At Beaconfield Legal Research, a 140-person law firm, a Claude-based research assistant | **A + B** — Run the same failing prompts on the… + Review the system prompt grounding rules to… |
| 74 | At a 480-person insurance software firm, the platform lead is weighing two ways to add | **B + C** — The chat channel option adds friction by… + The editor option cuts context switching by… |
| 75 | A platform team at an organization needs to reduce per-query cost and p95 latency for a | **C + E** — Route straightforward query types to a smaller,… + Enable prompt caching on the static system-prompt… |
| 85 | You are rolling out a standardized Claude Code configuration to an engineering team and | **A + D** — Define the project-scope baseline covering Model Context… + Identify the team workflows, security boundaries, and… |
| 88 | At Meridian Freight, a 340-person logistics broker, a multi-agent dispatch system assig | **A + C** — The model name and version for each… + A request-scoped correlation identifier is not carried… |
| 89 | You are reviewing Claude Code setup for engineers at Beaconfield Logistics, a freight c | **A + B** — Saving a developer's chosen editor colour theme… + Storing a developer's preferred reply language for… |
| 94 | Elena is the product lead at Northwind Retail, a 240-person retailer whose support team | **B + D** — Require a fixed structure of three bullets… + State that the summary must use only… |
| 99 | At Willow Creek Bank, a regional bank with 140 engineers, you are setting up Claude Cod | **A + B** — Use project scope for the shared MCP… + Apply managed configuration centrally for security-critical settings,… |
| 107 | Nimbus Travel, an online travel agency, plans a Claude workload to rewrite 120,000 itin | **A + E** — Spell out the required answer quality, the… + Pick a promising candidate model from the… |
| 110 | A retail bank is launching a customer-facing budgeting assistant that may explain gener | **A + B** — Run an output classifier over every draft… + State explicit out-of-scope categories in the system… |
| 136 | You are the lead platform engineer at Halcyon Retail Group, where a fleet of Claude age | **B + C** — Emit structured per-step events for each delegation,… + Add outcome checks that compare each reported… |
| 140 | A Claude architect is designing a HIPAA-compliant pipeline that processes patient records. | **C + D** — Enforcing role-based access controls so that PHI… + Ensuring patient data is never included in… |
| 141 | Harborline Mutual is running a Claude-powered claims automation rollout for eighteen mo | **D + E** — Hold a fixed quarterly review where the… + Surface conflicting views openly, record how they… |
| 144 | A logistics company runs a Claude pipeline that extracts shipment fields as JSON for a | **B + E** — Diff the current system prompt and structured… + Replay saved pre-change requests on the current… |
| 145 | A Claude architect is implementing safety controls for a customer-facing advice assista | **A + B** — Add an output classifier that detects and… + Define explicit out-of-scope categories in the system… |
| 152 | A Claude architect is auditing configuration scope assignments. | **A + B** — Persisting personal editor theme preferences that follow… + Saving a preferred Claude response language that… |
| 154 | Northgate Retail Group is about to deploy a Claude-based screening tool for 4800 wareho | **C + D** — The model can still carry demographic biases… + Before launch, the tool should be measured… |
| 164 | An operations engineer reports that a Claude-based pipeline began returning malformed J | **B + E** — Compare the current system prompt and output… + Replay a set of pre-maintenance requests against… |
| 170 | The engineering lead at Trenova Systems, Inc. | **B + C** — Proposal B introduces workflow friction by requiring… + Proposal A reduces context switching by providing… |
| 171 | Sofia is the director of trust and safety at Northgate Marketplace, which has more than | **B + E** — Use an augmented-LLM pattern in which Claude… + Require explicit human approval and a complete… |
| 179 | You are the AI platform lead at Halloran Insurance, where a Claude assistant summarizes | **A + E** — Audit usage by API key and model… + Re-tune the report-format prompts for the replacement… |
| 183 | You are building a feedback-and-alignment routine for a multi-stakeholder deployment. | **D + E** — Set a regular cadence for revisiting expectations… + Reconcile divergent stakeholder positions explicitly rather than… |
| 186 | You are building an ethics review checklist for deployments supported by artificial int | **B + E** — Confirm that high-impact decisions retain human accountability… + Verify that outputs do not rely on… |
| 190 | At Larkspur Regional Bank, a team is preparing a Claude assistant that will help 60 loa | **C + E** — List every system, data store and record… + List the likely attackers and the ways… |
| 194 | You are producing an architecture guide for a new deployment and must complete the plan | **A + E** — Identify the audience and the questions the… + Outline the guide sections covering the overview,… |
| 201 | At Harborview Logistics, a 420-employee freight company, an architect is preparing the | **A + B** — It defines the integration contracts, configuration formats,… + It contains a decision record explaining why… |
| 202 | At Beaconfield Insurance, a 900-employee insurer, a Claude assistant drafts claim summa | **A + E** — Share measured median and 95th-percentile reply times… + Rework the service targets together with brokers… |
| 203 | You are the evaluation lead at Beacon Insurance, where an LLM judge ranks claim summari | **B + E** — Remove all model labels, standardise formatting and… + Score completeness and conciseness as separate rubric… |
| 216 | You are the lead AI engineer at Harborne Insurance, where a Claude application reviews | **A + C** — Raise the effort parameter so the model… + Require structured output with a JSON schema… |
| 218 | An architect is reviewing a set of architecture documentation packages before handing o | **A + B** — The document specifies integration contracts, configuration schemas,… + The document includes a decision log that… |
| 219 | At Aldermore Therapeutics, a 280-person drug maker, the compliance team has approved a | **A + B** — Record every generated guide in the company's… + Confirm that the requesting clinician is authorized… |
| 220 | Daniel is the product lead at Cascade Financial, a 260-person payments company whose re | **C + D** — Increase retrieval from the top 3 chunks… + Move from the smallest model tier to… |
| 251 | A senior architect is managing stakeholder expectations for a Claude-based reporting as | **A + E** — Present measured p50 and p95 latency baselines… + Revise the SLA definition collaboratively with stakeholders… |
| 256 | A Claude-based research assistant begins producing responses that confidently contradic | **A + B** — Isolate whether the failure reproduces on the… + Inspect system-prompt grounding instructions to determine whether… |
| 266 | You are compiling team-setup practices for a Claude Code rollout across an engineering | **A + B** — Use project scope for team-shared Model Context… + Apply managed configuration centrally for security-critical settings… |

### D5. Đáp án nhanh toàn bộ 288 câu

- 1:YYNYN · 2:A · 3:D · 4:C · 5:B · 6:C,D · 7:B · 8:B,D
- 9:A · 10:C,E · 11:A · 12:C · 13:A,B · 14:B · 15:D · 16:B
- 17:C · 18:C,D · 19:D · 20:D,E · 21:C,D · 22:B,E · 23:B · 24:C,E
- 25:C,D · 26:C · 27:C,D · 28:YYYNN · 29:D · 30:YYYNN · 31:C · 32:B
- 33:C · 34:D · 35:D,E · 36:D · 37:A · 38:C · 39:C,E · 40:A,C
- 41:D · 42:B · 43:B · 44:C · 45:B · 46:A · 47:B,C · 48:C,D
- 49:C · 50:B · 51:CCHLHL · 52:C · 53:D · 54:C,E · 55:B · 56:D
- 57:A,C · 58:A,B · 59:A · 60:OPIOPI · 61:A,B · 62:C · 63:C · 64:YYNYN
- 65:C,D · 66:B · 67:A · 68:A · 69:A · 70:A,B · 71:OPIOPI · 72:B
- 73:YNYNY · 74:B,C · 75:C,E · 76:C · 77:A · 78:C · 79:MAAMBB · 80:C,E
- 81:B · 82:B,E · 83:A · 84:B,D · 85:A,D · 86:A,C · 87:C · 88:A,C
- 89:A,B · 90:D · 91:CCHLHL · 92:A · 93:B,E · 94:B,D · 95:B · 96:A
- 97:B · 98:A,B · 99:A,B · 100:B · 101:A,C · 102:C · 103:YYNN · 104:D
- 105:C,E · 106:A · 107:A,E · 108:A · 109:B,C · 110:A,B · 111:C · 112:B
- 113:C · 114:C · 115:A · 116:B · 117:B · 118:C,E · 119:B · 120:D
- 121:C · 122:B,C · 123:C · 124:D · 125:B,D · 126:C · 127:D · 128:B
- 129:B · 130:YNYNY · 131:A · 132:B,E · 133:A · 134:A · 135:A · 136:B,C
- 137:C · 138:C · 139:D · 140:C,D · 141:D,E · 142:A,E · 143:A · 144:B,E
- 145:A,B · 146:A,E · 147:B · 148:C,D · 149:A,D · 150:A · 151:D · 152:A,B
- 153:D · 154:C,D · 155:D · 156:A,C · 157:D · 158:B · 159:B,D · 160:B
- 161:D · 162:D · 163:A · 164:B,E · 165:B · 166:C,E · 167:D · 168:C
- 169:A · 170:B,C · 171:B,E · 172:C · 173:D · 174:B,E · 175:A,D · 176:A
- 177:B · 178:B · 179:A,E · 180:B,C · 181:YYNN · 182:C · 183:D,E · 184:A
- 185:A · 186:B,E · 187:C,D · 188:B · 189:B · 190:C,E · 191:A,C · 192:B
- 193:D · 194:A,E · 195:A · 196:A · 197:MAAMBB · 198:A · 199:C · 200:YYNYN
- 201:A,B · 202:A,E · 203:B,E · 204:D · 205:A,E · 206:B · 207:A · 208:A,B
- 209:A,B · 210:A · 211:A,B · 212:A,D · 213:D · 214:A,E · 215:D · 216:A,C
- 217:D · 218:A,B · 219:A,B · 220:C,D · 221:B · 222:C,E · 223:A · 224:A
- 225:C · 226:C · 227:B · 228:B,E · 229:C · 230:C,E · 231:D · 232:YNYN
- 233:YYNYN · 234:B · 235:D · 236:A,C · 237:B · 238:D · 239:C,E · 240:C,D
- 241:D · 242:B · 243:B · 244:B · 245:C · 246:A · 247:B · 248:A,E
- 249:C,E · 250:A,E · 251:A,E · 252:C · 253:C · 254:B · 255:B · 256:A,B
- 257:C · 258:A,B · 259:B · 260:D · 261:B,D · 262:D · 263:C · 264:C
- 265:C,D · 266:A,B · 267:A · 268:A · 269:A,C · 270:D · 271:A · 272:C,E
- 273:B · 274:A · 275:D · 276:B · 277:C,E · 278:A · 279:D · 280:C
- 281:A · 282:YNYN · 283:D,E · 284:B,E · 285:C · 286:B,D · 287:A · 288:B

Quy ước: câu chọn nhiều ghi 2 chữ cái; Yes/No ghi Y/N theo A→E; Dropdown ghi L/H/C (Long/Hetero/Code), I/P/O (Input/Prompt/Output), B/M/A (Pre/Model/Post).

### D6. Từ khóa loại trừ cho câu chọn 2 (105 câu)

Đo trên đúng 105 câu chọn 2. **Không lọc đỏ hàng loạt rồi chọn 2 đáp án dài nhất**: cách đó chỉ đúng 31,4%, tệ hơn chọn 2 dài nhất (41,0%). Từ khóa chỉ dùng để **phá hòa** khi 2–3 đáp án cùng độ dài, hoặc để xác nhận lại cặp đã nhớ ở D2.

**Đỏ gần như tuyệt đối — thấy là loại:**

| Cụm từ | Số lần gặp | Số đúng | Kết luận |
|---|---|---|---|
| `temperature` (tăng/giảm sampling) | 11 | 0 | Loại |
| `document the ...` | 8 | 0 | Loại |
| `dashboard(s)` | 8 | 0 | Loại |
| `session` (session length, customer session…) | 7 | 0 | Loại |
| `sign-off` / `sign off` | 6 | 0 | Loại |
| `recording` (ghi âm, record session) | 4 | 0 | Loại |
| `max_tokens` | 3 | 0 | Loại |
| `pilot findings` | 3 | 0 | Loại |
| `mandatory training` | 2 | 0 | Loại |
| `use local scope for security-critical` | 2 | 0 | Loại |
| `switch the workload to a ... model` | 2 | 0 | Loại |
| `a larger sample is needed` | 2 | 0 | Loại |
| `lower the ...` / `reduce the number of ...` | 6 | 0 | Loại |

**Cụm câu mồi lặp lại — thấy nguyên câu là loại:**

- “Iterate the … based on pilot findings before broader rollout” → 0/6 đúng.
- “Document the … dashboards / for sign-off” → 0/8 đúng.
- “Lower/Reduce the sampling temperature …” → 0/11 đúng.
- “Switch to a smaller / different model tier” → sai (ngoại lệ: “move to a **larger** model tier for multi-step reasoning” có thể đúng).
- “Increase max_tokens …” → 0/3 đúng.
- “Cap each customer session / limit session length” → 0/2 đúng.
- “Restart the full investigation whenever …” → sai.
- “Roll back immediately …” → sai.
- “Disable the assistant immediately for all users” → sai.
- “Use local scope for security-critical permission rules” → sai (phải `managed` hoặc `project-scope`).

**Xanh — ưu tiên chọn khi phân vân:**

| Cụm từ | Số lần | Số đúng | Ghi chú |
|---|---|---|---|
| `Define the …` (động từ, đầu câu) | 16 | 16 | Cực mạnh |
| `Identify the …` | 8 | 8 | Cực mạnh |
| `rather than …` | 7 | 7 | Cực mạnh |
| `explicit …` | 6 | 6 | Mạnh |
| `subagents` | 5 | 5 | Mạnh |
| `project-scope …` | 4 | 4 | Mạnh |
| `oversight …` | 4 | 4 | Mạnh |
| `Apply managed configuration centrally` | 2 | 2 | Mạnh |
| `Package the procedure as …` | 2 | 2 | Mạnh |
| `sampling strategy` / `decision points` | 2 | 2 | Mạnh |
| `role-based access` | 6 | 5 | Khá, có ngoại lệ |
| `MCP servers` | 7 | 5 | Chỉ đúng khi đi với `project-scope`; đi với `user scope` là sai |
| `verify` / `inspect` | 12 | 9 | Chỉ đúng khi là hành động mạnh, không phải “smoke test” |

**Quy trình đúng cho câu chọn 2:**

1. Nhận ra câu → nhớ cặp đáp án trong D2 (61 câu khó).
2. Không nhận ra → chọn 2 đáp án dài nhất (41%).
3. Nếu vị trí thứ 2 bị hòa độ dài → ưu tiên đáp án có `Define the…`, `Identify the…`, `rather than`, `explicit`, `project-scope`, `oversight`; loại đáp án có `temperature`, `document the`, `dashboard`, `session`, `sign-off`, `pilot findings`.
4. Luôn chọn đúng 2, không chọn 1 hay 3.

**Lưu ý:** các từ khóa này đo riêng cho **câu chọn 2**. `document` trong câu chọn 1 thường là từ tốt, nhưng `document the…` trong câu chọn 2 lại là mồi. Riêng `temperature` sai ở cả hai dạng.

### D7. Cụm đỏ trong đáp án dài nhất (câu chọn 1)

Đo trên 165 câu chọn 1: đáp án dài nhất đúng 92/165 (55,8%), sai 73/165 (44,2%). Nếu đáp án dài nhất chứa **cụm đỏ** bên dưới, nó chỉ đúng **4/39 (10,3%)** → gần như chắc chắn sai. Nếu không chứa cụm đỏ, nó đúng **88/126 (69,8%)**.

**Quy tắc:** nếu đáp án dài nhất có cụm đỏ → bỏ nó, chọn **đáp án dài nhất trong các đáp án còn lại không có cụm đỏ**. Quy tắc này đạt **113/165 = 68,5%** (so với 55,8% nếu luôn chọn dài nhất); sửa được 25/73 câu sai, làm sai 4/92 câu đang đúng.

| Cụm từ | Dài nhất sai | Dài nhất đúng | Độ chính xác khi kết luận “sai” |
|---|---|---|---|
| `alone` | 3 | 0 | 100% |
| `regardless` | 3 | 0 | 100% |
| `entirely` | 2 | 0 | 100% |
| `disable` | 2 | 0 | 100% |
| `ad-hoc` | 2 | 0 | 100% |
| `independently` | 2 | 0 | 100% |
| `with no …` | 7 | 1 | 88% |
| `every tool` / `for every` | 6 | 0 | 100% |
| `every …` | 12 | 4 | 75% |
| `without …` | 9 | 3 | 75% |
| `personal …` | 5 | 2 | 71% |
| `split the …` | 2 | 0 | 100% |
| `no business associate` | 2 | 0 | 100% |
| `source code alone` | 2 | 0 | 100% |
| `separate model call` | 2 | 0 | 100% |

**Cụm câu mồi điển hình — thấy là loại:**

- “… alone with no …” / “with no integrating architecture overview…” / “without component-level diagrams, interface contracts…”
- “personal Claude account” / “personal ~/.claude/settings.json” / “ad-hoc personal…”
- “with no Business Associate Agreement” / “Zero Data Retention and no…”
- “for every …” / “every tool” / “single session loads every tool”
- “regardless of …” / “… entirely …”
- “split the …” / “separate model call … every user turn” / “shrink/condense all tool descriptions”
- “switch/route to a smaller model …” như giải pháp duy nhất
- “source code alone”
- “dashboard and log references only”
- “five-year cost forecast”
- “highest available capability”

**Quy trình 3 bước khi làm câu chọn 1:**

1. Nhìn đáp án **dài nhất**.
2. Nếu nó có **cụm đỏ** → bỏ; chọn đáp án **dài nhất trong các đáp án còn lại không có cụm đỏ**.
3. Nếu nó **không có cụm đỏ** → chọn luôn đáp án dài nhất.
4. Nếu 2 đáp án dài bằng nhau → ưu tiên đáp án có từ xanh: `verify`, `confirm`, `measure`, `allow-list`, `scoped`, `baseline`, `human review`, `oversight`.

**Cảnh báo:**

- **Đừng loại chỉ vì có chữ `no`**: có đáp án đúng chứa “no live external-system calls” (câu 153). Chỉ dùng cụm cụ thể như `with no`, `no escalation`, `no Business Associate Agreement`.
- `without` chỉ đúng 75%, không tuyệt đối.
- Ở **câu chọn 1**, các từ `document`, `verify`, `measure`, `inspect` là **từ xanh**, đừng loại.
- Quy tắc này chỉ đạt ~68,5%; 48/73 câu sai còn lại vẫn phải học trong D2 để chắc ăn.

### D8. 5 câu lẻ cần nhớ thêm (để đạt 100%)

5 câu này không nằm trong D2 nhưng mẹo mới vẫn chọn sai. Học cùng lúc với D2.

| Câu | Dạng | Từ khóa đề | Đáp án đúng (chữ ký) |
|---|---|---|---|
| 12 | Chọn 1 | precedence, managed, command-line, scopes | **C** — Managed > command-line arguments > local > project > user |
| 114 | Chọn 1 | rail, disruption, retrieval, latency | **C** — Trim retrieval to the top passages… + cache the stable instruction block |
| 124 | Chọn 1 | medical device, reusable capability, procedural | **D** — The capability is procedural guidance… no live external system connection |
| 264 | Chọn 1 | precedence, managed, CLI, shared project | **C** — Managed settings > command-line flags > local project settings > shared project settings > user settings |
| 183 | Chọn 2 | feedback, multi-stakeholder, alignment | **D + E** — Set a regular cadence… + Reconcile divergent stakeholder positions… |

## Phần 7 – Checklist trước giờ thi

- [ ] Đã thuộc 12 dãy Yes/No ở D1.
- [ ] Đã thuộc 6 dãy Dropdown ở D3.
- [ ] Đã ôn 127 câu ở D2 + 5 câu lẻ ở D8 (tổng 132 câu) ít nhất 2 lượt; các câu sai đã đánh dấu.
- [ ] Đã làm mock test 288 câu bằng D5 và ghi lại các câu sai.
- [ ] Nhớ 3 quy tắc: không bỏ trống; chọn nhiều đúng 2; bí thì chọn dài nhất.
- [ ] Nhớ 10 từ đỏ chính: always, never, all, every, only, entirely, regardless, disable, skip, without.
- [ ] Nhớ 10 từ xanh chính: verify, confirm, measure, inspect, document, allow-list, least privilege, human review, baseline, rollback.
- [ ] Câu chọn 2: nhớ 8 từ đỏ ở D6 (temperature, document the, dashboard, session, sign-off, pilot findings, max_tokens, model tier).
- [ ] Câu chọn 1: nhớ cụm đỏ ở D7 (alone, with no, without, regardless, entirely, disable, personal, every tool, source code alone).
- [ ] Khi làm bài: câu dễ làm trước, câu dài đánh dấu lại; không dừng quá 60 giây/câu.
