# PRD — Lanternly (Webapp huyền học · trải nghiệm văn hóa & tự soi chiếu)

> **Mục đích tài liệu:** PRD tổng hợp **kết luận** đã chốt của dự án để đưa cho **Claude Code phân tích & thiết kế hệ thống**. Tài liệu này **không lặp lại kỹ thuật chi tiết** — mỗi mục **tham chiếu spec gốc** (xem §13). Chi tiết triển khai bàn trực tiếp với Claude Code khi implement.
> **Nguồn chốt phạm vi & tier:** `1_feature-catalog.md`. **Thứ tự build:** `2_mvp-roadmap.md`. **Nền tảng kỹ thuật:** `3_platform-kien-truc-nen.md`.
> **Trạng thái:** toàn bộ 24 spec + 8 bộ knowledge base (đa ngôn ngữ VI/EN/JA) + bộ prompt FLUX đã hoàn tất. Sẵn sàng implement.

---

## 1. Tổng quan sản phẩm

Webapp huyền học/văn hóa kết hợp nhiều hệ: **xem chỉ tay, phong thủy không gian từ ảnh, lá số tử vi, tarot, nhân số học (numerology), xem tướng mặt**, và một **"thầy" hội thoại đa hệ có trí nhớ** đóng vai trò trung tâm giữ chân. Sản phẩm phục vụ thị trường **Việt Nam (mặc định) + Nhật Bản**, đa ngôn ngữ.

**Định vị (bất biến, xuyên suốt):** **trải nghiệm văn hóa & công cụ tự soi chiếu — KHÔNG phải lời tiên tri.** Với phần đa hệ, tuyệt đối không dùng từ "đã xác nhận/chứng minh"; framing là *"các hệ truyền thống cùng nhấn mạnh…"*. Guardrails an toàn nội dung: cấm phán bi quan; khủng hoảng tâm lý → chuyển nguồn hỗ trợ thật (xem `5_privacy-an-toan-noi-dung.md`).

**Vai trò 3 nhóm tính năng:**
- **Kéo vào (acquisition):** vision — xem chỉ tay, phong thủy.
- **Giữ lại (retention engine):** thầy hội thoại đa hệ có trí nhớ.
- **Nhiên liệu hằng ngày:** tarot (lá bài hôm nay) + ngày cá nhân (nhân số học) + vận hạn — **gộp vào MỘT tin nhắn buổi sáng** của thầy.

---

## 2. Thương hiệu (Brand)

- **Tên dự án: Lanternly** ("ngọn đèn dẫn lối" — soi sáng để tự chiêm nghiệm; ấm áp, an yên, không kiểu bói toán/quả cầu pha lê).
- **Domain:** `.com` đã có người giữ → **dùng `lanternly.net` (đã xác nhận trống)** làm domain chính; thử thêm `lanternly.ai`. *Cần xác nhận cuối ở nhà đăng ký* (DNS trống ≠ chắc đăng ký được).
- **Social handle:** `@lanternly` chưa thấy bị chiếm trên IG/TikTok/X/Facebook → **giữ chỗ sớm** (xác nhận trực tiếp khi đăng ký).
- **Nhãn hiệu:** "Lanternly" không thấy trùng trong mảng app huyền học/wellness; **cần tra chính thức** USPTO / J-PlatPat (JP) / IPVIETNAM (VN) trước khi nộp đăng ký (class 9 app, 41 nội dung, 45 dịch vụ cá nhân). Gốc "Lantern" rất đông ở ngành khác → luôn dùng nguyên chữ **"Lanternly"**, không tách.
- **Bảng màu:** amber `#F2B544` · indigo `#171A3A` · cream `#F6F1E6` · (phụ) teal `#2C6E6A`.
- **Logo:** hướng "ngọn đèn dẫn lối"; **icon sinh bằng FLUX** (flat 2D vector, viền dày sạch, glow ấm, palette trên), **wordmark đặt riêng bằng font vector** (FLUX render chữ không ổn). Concept ưu tiên: đèn nét tối giản + ngọn lửa hình sao (app icon); đèn lồng giấy phát sáng (gốc VI/JA); monogram "L" thành đèn. Sinh 1024×1024 trên nền màu phẳng → tách nền (`rembg`) → trace vector. Cần bản đơn sắc + bản nền tối/sáng; đọc được ở 48px.

---

## 3. Quyết định kỹ thuật bất biến (đã chốt — áp dụng toàn hệ thống)

1. **Tính toán xác định bằng CODE, LLM chỉ luận giải/hội thoại.** Lá số tử vi, biểu đồ/con số nhân số học, Phi Tinh, lịch âm–dương → tính bằng code unit-test được, lưu **canonical** + `algorithm_version`; LLM chỉ diễn giải trên dữ liệu đã tính. (Xem `3_…` §8.)
2. **Nghi thức hằng ngày = MỘT tin nhắn buổi sáng của thầy**, gộp 3 nguồn: vận hạn + lá bài tarot hôm nay + ngày cá nhân.
3. **Lá bài hôm nay rút theo seed xác định (user + ngày)** — mở lại trong ngày vẫn ra cùng lá.
4. **Thu hướng la bàn qua browser `DeviceOrientationEvent`** (`webkitCompassHeading` iOS Safari, `deviceorientationabsolute` Android/Chrome) — **KHÔNG dùng EXIF**, cross-platform, luôn cho user xác nhận/chỉnh bằng dial UI.
5. **Bộ bài tarot 78 lá tự sinh bằng FLUX** (branding riêng + né bản quyền) — xem `tarot-flux-prompts-78-cards.md`.
6. **Đa ngôn ngữ từ đầu:** phần tính toán độc lập ngôn ngữ; chỉ nội dung luận giải/AI phụ thuộc `lang`. UI i18n qua Nuxt. Datamaster đa ngôn ngữ theo `lang` (xem §9). *Cập nhật so với spec cũ:* knowledge base **đã đủ 3 ngôn ngữ VI/EN/JA** (specs cũ ghi "song ngữ VN/EN").
7. **Claude API trả tiền theo token** (không gói consumer): **Sonnet cho vision** (chỉ tay/phong thủy/hợp đôi/tướng mặt cấu trúc); **Haiku cho chat thường của thầy + luận giải sâu (xuất PDF) + khí sắc hằng ngày (vision nhẹ — `27_`) + text rẻ** (gloss, ngày/năm cá nhân, tin buổi sáng batch); **Opus cho báo cáo PDF cao cấp** (mua lẻ). **Prompt caching** cho system prompt lớn (persona thầy + kiến thức); **Batch API** cho sinh nội dung qua đêm; **cache kết quả trong DB** (xem lại không gọi lại). **Chi phí AI + định mức điểm:** xem `26_chi-phi-ai-va-dinh-muc-diem.md`. (Xem `3_…` §7.)
8. **PostgreSQL 16 — KHÔNG extension**; `jsonb` là kiểu core (structured result). Mã hóa PII (tên, ngày sinh, giờ sinh). (Xem `3_…` §11.)
9. **Lưu ảnh Cloudflare R2/S3** (không ghi thẻ SD của Pi); signed URL; **xóa ảnh sau phân tích**, giữ structured result. **Không lưu GPS.**
10. **Toàn bộ frontend web yêu cầu login → không cần SEO.** Hai surface API tách biệt **web vs admin**, guard/rate-limit riêng; **web auth = Sanctum token (Bearer); admin auth = JWT do app cấp + IP allowlist (tầng ứng dụng, KHÔNG dùng Cloudflare Access)**.

**Stack chốt:** Laravel 13 · PostgreSQL 16 (no extension) · Nuxt 4 CSR · Cloudflare Tunnel + PM2 · **Raspberry Pi 5 → AWS EC2** (tầng ảnh R2/S3 external nên ít phải đổi khi nâng cấp).

---

## 4. Đối tượng & ngôn ngữ

- Thị trường: **Việt Nam** (chính) + **Nhật Bản**; cộng đồng nói tiếng Anh.
- Ngôn ngữ: **`vi` mặc định + `en`**, **`ja`** (knowledge base đã sẵn sàng cho cả 3). Ngôn ngữ lưu theo user.

---

## 5. Phạm vi tính năng & tier (kết luận)

Nguồn chốt: `1_feature-catalog.md`. Tổng kết tier: **Core 17 · Nền tảng 14 · Nice 16 · Option 0 · Cắt 1.** *(Hệ điểm/point: Option → Nền tảng/MVP; +Cung hoàng đạo, +Guiding Light Core/MVP; +Khí sắc hằng ngày Nice.)*

| Nhóm | Core (cốt lõi) | Nền tảng (bắt buộc) | Nice (sau MVP) |
|---|---|---|---|
| Đọc cốt lõi | Xem chỉ tay; Phong thủy từ ảnh; Lá số tử vi; Tarot; Nhân số học; **Cung hoàng đạo (hệ riêng — `28_`, $0, free mọi tier, MVP)**; Tổng hợp đa hệ | — | Xem tướng mặt |
| Giữ chân/nghi thức | Vận hạn hằng ngày; Lá bài hôm nay + streak; Tin buổi sáng chủ động; Lớp thời gian (enabler); Thầy hội thoại có trí nhớ; **Guiding Light (marquee lời khuyên — `29_`, $0, free mọi tier)** | — | Lịch ngày tốt xấu; Nhật ký vận (**timeline hợp nhất**, retention 15 ngày/1 năm); Hồ sơ gamify đầy đủ; **Khí sắc hằng ngày** (selfie sáng, 15đ/Haiku, trial 7 ngày — `27_`) |
| Xã hội/lan truyền | Hợp đôi qua ảnh + vòng mời | — | Đọc cho người thân; Tặng reading; Chia sẻ MXH; Referral |
| Doanh thu | Báo cáo PDF à la carte (*sau MVP*) | Subscription + thanh toán (**giá theo thị trường**); Free tier + paywall; **Hệ điểm (point) cho thao tác AI** | Báo cáo theo sự kiện; Mua thêm điểm (top-up) |
| Nền tảng/xuyên suốt | i18n; Bộ bài FLUX | Auth; Thu hướng la bàn; Export; Guardrails; Privacy/consent/deletion; Notification; Onboarding; Freemium gating; Admin CRUD; KB management; Prompt templates | Dashboard analytics; Kiểm duyệt output AI; TTS; Chiến dịch mùa/Tết; Suggested prompts; Weekly digest |

**Cắt khỏi phạm vi:** Community feed + mở API cho agent ngoài.

---

## 6. MVP — phạm vi & thứ tự build

Nguồn chốt: `2_mvp-roadmap.md`. **MVP = 11 tính năng end-user + toàn bộ Nền tảng bắt buộc; phải xong hết mới lên production.** Các Stage là **thứ tự BUILD theo lệ thuộc kỹ thuật**, không phải các đợt release riêng.

**11 tính năng MVP:** ① Xem chỉ tay · ② Phong thủy từ ảnh · ③ Nhân số học · ④ Lá số tử vi · ⑤ Lá bài hôm nay + streak · ⑥ Tarot · ⑦ Hợp đôi qua ảnh + vòng mời · ⑧ Đọc cho người thân · ⑨ Lớp thời gian · ⑩ Thầy hội thoại có trí nhớ · ⑪ Vận hạn hằng ngày.

| Stage | Nội dung | Spec |
|---|---|---|
| **0 — Nền tảng dùng chung** | Auth (web Sanctum / admin JWT+IP allowlist), tách web/admin, i18n (VI/EN/JA), schema PG16, lưu ảnh R2/S3, privacy/deletion, guardrails, admin CRUD + KB + prompt templates, **ingest datamaster (3 bộ)**, notification, paywall/subscription khung, export, **bộ bài FLUX**. | `3_`, `4_`, `5_`, `6_` |
| **1 — Lõi deterministic ($0 API, không vision)** | ③ Nhân số học (mở vòng daily rẻ nhất qua "ngày cá nhân") · ④ Lá số tử vi (code) · ⑨ Lớp thời gian (build cùng ③/④). | `7_`, `9_`, `8_` |
| **2 — Pipeline vision (khối nặng, có chi phí)** | ① Chỉ tay (dựng hạ tầng vision dùng chung) · ② Phong thủy + thu hướng la bàn + nối Phi Tinh. | `10_`, `11_` |
| **3 — Nghi thức hằng ngày + Thầy (retention)** | Bộ bài FLUX → ⑥ Tarot + ⑤ lá bài hôm nay + streak · ⑪ Vận hạn · ⑩ Thầy → **đấu nối 3 cơ chế daily chạy QUA thầy** (1 tin buổi sáng). | `12_`, `13_` |
| **4 — Xã hội/growth** | ⑦ Hợp đôi + vòng mời · ⑧ Đọc cho người thân (multi-profile). | `14_` |

Sau MVP: toàn bộ **Nice** + **Tổng hợp đa hệ** (Core nhưng hoãn). Xem §13.

---

## 7. Kiến trúc nền (foundation)

Chi tiết: `3_platform-kien-truc-nen.md`. Kết luận chính:

- **Hai surface API tách biệt** (web end-user vs admin) trên **cùng host `api.lanternly.net`**, tách bằng **base path + guard/middleware/rate-limit riêng** (KHÔNG host riêng); **web auth = Sanctum token; admin auth = JWT do app cấp + IP allowlist (tầng ứng dụng, KHÔNG dùng Cloudflare Access)** (token/guard user và admin tách biệt), cross-origin SPA.
- **Tài khoản:** email+mật khẩu, verify email, reset, **xóa tài khoản kéo theo xóa dữ liệu**; user có `locale` + `plan` (free/pro).
- **i18n:** **VI/EN/JA — cả 3 ngay từ MVP** (mặc định `vi`); tính toán độc lập ngôn ngữ, chỉ luận giải/AI nhận `lang`.
- **Lưu ảnh:** R2/S3, signed URL, key có cấu trúc, **xóa sau phân tích**; export text/markdown ở MVP, PDF sau MVP.
- **Pipeline vision dùng chung** (chỉ tay/phong thủy/tướng mặt/hợp đôi): client upload → strip EXIF → server resize/nén (không 4K) → Claude vision (prompt cache) → lưu structured result → **không gọi lại khi xem lại**; tác vụ dài qua **queue + polling/websocket**, reveal tuần tự che latency; lưu ý concurrency Pi 5. (Xem `3_…` §6.)
- **Lớp Claude API:** chọn model theo tác vụ (Sonnet/Haiku/Opus), prompt caching, Batch API (tin buổi sáng qua đêm), cache kết quả DB, retry/timeout, giám sát chi phí. **(CHỐT 2026-06-10)** Transport = **official `laravel/ai` SDK** (Agent classes + middleware CostLedger/TierFallback/SanitizeError, thay client tự chế); tier-fallback âm thầm trong Anthropic (không multi-provider); Thầy chat **streaming SSE** với guardrail buffer-then-emit; structured output cho Forecast/Vision; admin AI-cost dashboard. Spec: `docs/specs/prd-laravel-ai-sdk.md` (Approved) — **migrate TRƯỚC khi build Stage 9 hệ điểm**.
- **Lớp tính toán xác định:** tách khỏi LLM, canonical + `algorithm_version`.
- **Notification:** web push + email, opt-in (xin quyền đúng lúc trong onboarding), batch qua đêm.
- **Hạ tầng:** Pi 5 (Postgres trên SSD NVMe, Cloudflare Tunnel ingress, PM2 cho Nuxt) → đường nâng cấp EC2 rõ. Pi chủ yếu là API gateway + DB + serve (tính nặng đã offload sang Claude API).
- **Cross-cutting:** error handling nhất quán (mã **paywall** rõ ràng), async/queue, **log sự kiện funnel từ MVP** (cho analytics sau), entitlement hook theo plan/giới hạn.

---

## 8. Onboarding & Freemium

Chi tiết: `4_freemium-onboarding-spec.md`. Kết luận:

- **Onboarding = lần đọc đầu tiên:** lead bằng **nhân số học** ($0 API, không cần ảnh) → chỉ tay → gieo daily + xin quyền notification đúng lúc → thanh **"hồ sơ khám phá %"** (bản gamify đầy đủ là Nice).
- **Freemium gating:** entitlement Basic/Pro + giới hạn free; **Pro subscription = đường kiếm tiền DUY NHẤT ở MVP**. Mã paywall trả về frontend khi vượt giới hạn.

---

## 9. Dữ liệu & Knowledge Base

**Tính toán xác định** (lá số, nhân số học, Phi Tinh, lịch âm–dương) → code; **nội dung luận giải tĩnh** → knowledge base nạp vào PostgreSQL.

**8 bộ knowledge base — đã hoàn tất, đầy đủ VI/EN/JA** (xem §13 datasets):
- `NhanSoHoc-TongHop.zip` — nhân số học.
- `TuViTongHop.zip` — tử vi (đã đào sâu: thêm 3 vòng sao + phụ tinh mở rộng + cách cục).
- `TarotTongHop.zip` — tarot (kèm tham chiếu bộ prompt FLUX 78 lá).
- `ChonNgay-TongHop.zip` — chọn ngày / trạch nhật (Á Đông + Rokuyō + Electional).
- `ChiTay-TongHop.zip` — xem chỉ tay / chỉ tay học (hình bàn tay, đường, gò, ngón, dấu hiệu).
- `PhongThuy-TongHop.zip` — phong thủy / Phi Tinh (cửu tinh, cửu vận, bát cung, tổ hợp sao, ngũ hành).
- `HopDoi-TongHop.zip` — hợp đôi / tương hợp (con giáp, quan hệ tuổi, ngũ hành cặp đôi).
- `TuongMat-TongHop.zip` — xem tướng mặt / nhân tướng (tam đình, ngũ quan, 12 cung diện tướng, hình mặt, nốt ruồi).

**Bộ KB "Chọn ngày" — ĐÃ HOÀN TẤT (đa ngôn ngữ VI/EN/JA, ~313 file, cùng quy ước):** phục vụ tính năng Xem & chọn ngày (`17`/`24`). `datamaster/` gồm: `hoang-dao/` (12 thần hoàng đạo–hắc đạo), `truc/` (12 Trực Kiến–Bế), `nhi-thap-bat-tu/` (28 Tú), `than-sat/` (7 sao cát + 12 sao hung — Thiên/Nguyệt Đức, Thiên Ân, Thiên Hỷ, Sinh Khí, Lộc Mã, Tam Hợp; Tam Nương, Nguyệt Kỵ, Sát Chủ, Thọ Tử, Trùng Tang, Trùng Phục, Cô Thần–Quả Tú, Kim Lâu, Hoang Ốc, Tam Tai, Tam Sát, Thái Tuế), `loai-viec/` (11 loại việc → yếu tố nên/kỵ: cưới, khai trương, động thổ, nhập trạch, xuất hành, ký kết, mua xe, cầu tài, nhập học, **an táng, cải táng**), `electional/` (5 tín hiệu phương Tây: pha trăng, Void-of-Course, Mercury retrograde, ngày hành tinh, góc chiếu); `bai-hoc/` 4 bài (trạch nhật là gì; đọc tổng hợp một ngày; khi các hệ mâu thuẫn + đạo đức/định vị; chọn ngày an táng/cải táng với giọng trân trọng). **Nguồn chuẩn đã chốt:** thiên văn = **Hồ Ngọc Đức** (múi giờ VN GMT+7 / Nhật GMT+9); quy tắc trạch nhật = **Hiệp Kỷ Biện Phương Thư (協紀辨方書)** (bản Việt Mai Cốc Thành); Rokuyō = (tháng+ngày ÂL) mod 6; Electional = ephemeris Skyfield/astropy. **Việc tang (an táng/cải táng):** trình bày với giọng trân trọng — tham khảo theo phong tục, quyết định thuộc về gia đình, app không hướng dẫn nghi lễ hóa giải. **Để sau (cố ý):** tinh chỉnh số liệu theo bản dịch HKBPS khi dựng engine.

**Bộ KB "Xem chỉ tay" — ĐÃ HOÀN TẤT (đa ngôn ngữ VI/EN/JA, ~142 file, cùng quy ước):** phục vụ tính năng Xem chỉ tay (`10_xem-chi-tay.md`). `datamaster/` gồm: `hinh-ban-tay/` (4 loại — Đất/Khí/Lửa/Nước), `duong-chi-tay/` (11 đường — Tâm/Trí/Sinh Đạo, Định Mệnh, Thái Dương, Sức Khỏe, Hôn Nhân, Con Cái, Trực Giác, Vòng Kim Tinh, Du Lịch), `go/` (7 gò — Kim/Mộc/Thổ Tinh, Thái Dương, Thủy Tinh, Mặt Trăng, Hỏa Tinh), `ngon-tay/` (5 ngón), `dau-hieu/` (9 dấu hiệu); `bai-hoc/` 6 bài. **Guardrail an toàn (bắt buộc):** Đường Sinh Đạo KHÔNG đo tuổi thọ; đứt gãy trên Sinh Đạo không phải điềm tử vong; Đường Sức Khỏe không chẩn đoán bệnh; định vị "trải nghiệm văn hóa, không tiên tri".

**Bộ KB "Phong thủy / Phi Tinh" — ĐÃ HOÀN TẤT (đa ngôn ngữ VI/EN/JA, ~130 file, cùng quy ước):** phục vụ `11_phong-thuy-khong-gian-spec.md`. `datamaster/` gồm: `cuu-tinh/` (9 sao Phi Tinh 1–9), `van/` (Tam Nguyên Cửu Vận — đương vận = **Vận 9, 2024–2043**, sao Cửu Tử vượng), `bat-cung/` (8 cung/hướng + quẻ + lĩnh vực đời sống), `to-hop-sao/` (8 tổ hợp sơn–hướng: 1-4, 6-8, 8-8, 2-5, 2-3, 7-9, 4-7, 5-9), `ngu-hanh-phong-thuy/` (5 hành cho hóa giải & kích hoạt); `bai-hoc/` 6 bài. Engine tính bản đồ sao từ ảnh + hướng la bàn (spec 8/11); KB luận giải. **Định vị/an toàn:** gợi ý sắp đặt không gian theo văn hóa, KHÔNG hứa giàu sang/điềm gở; không hù dọa; vấn đề nhà cửa thực (điện/nước/kết cấu/an ninh) → chuyên gia thật; không động thổ ở cung Ngũ Hoàng.

**Bộ KB "Hợp đôi / Tương hợp" — ĐÃ HOÀN TẤT (đa ngôn ngữ VI/EN/JA, ~85 file, cùng quy ước):** phục vụ `14_hop-doi-va-doc-cho-nguoi-than.md`. `datamaster/` gồm: `con-giap/` (12 con giáp + tính cách + tam hợp/lục hợp + lục xung/lục hại, quan hệ sinh tự động từ bảng địa chi), `quan-he-tuoi/` (tam hợp, lục hợp, lục xung, lục hại, tứ hành xung), `ngu-hanh-cap-doi/` (tương sinh/tương khắc/bình hòa); `bai-hoc/` 5 bài. **Guardrail mạnh:** hợp đôi để **hiểu nhau**, KHÔNG bao giờ là lời phán "không thể ở bên nhau"; xung/khắc/hại luôn kèm cách dung hòa (thấu hiểu, tôn trọng, giao tiếp).

**Bộ KB "Xem tướng mặt / Nhân tướng" — ĐÃ HOÀN TẤT (đa ngôn ngữ VI/EN/JA, ~130 file, cùng quy ước):** phục vụ `16_xem-tuong-mat.md` (Nice/sau MVP). `datamaster/` gồm: `tam-dinh/` (3 đình), `ngu-quan/` (mày/mắt/mũi/miệng/tai), `hinh-mat/` (5 hình mặt theo ngũ hành), `thap-nhi-cung/` (12 cung diện tướng), `not-ruoi/` (7 vùng); `bai-hoc/` 6 bài. **Guardrail rất nghiêm:** trải nghiệm văn hóa & tự chiêm nghiệm, KHÔNG phán số phận/tính cách cố định/sức khỏe/giá trị con người; **không miệt thị ngoại hình**; "tướng do tâm sinh"; Tật Ách ≠ chẩn đoán, nốt ruồi đổi màu/hình → bác sĩ da liễu. **Riêng tư:** ảnh mặt = dữ liệu sinh trắc đặc biệt → consent, mã hóa, **xóa sau phân tích**.

**Đào sâu Tử Vi (đã bổ sung):** `TuViTongHop.zip` nay ~391 file — thêm 3 vòng sao (`vong-truong-sinh/` Tràng Sinh 12 sao, `vong-thai-tue/` Thái Tuế 12 sao, `vong-loc-ton/` vòng Bác Sĩ 12 sao), `phu-tinh-them/` (phụ tinh mở rộng), `cach-cuc/` (các cách cục cơ bản) + bài học 09 (ba vòng sao), 10 (phụ tinh mở rộng), 11 (cách cục cơ bản).

**Nguyên tắc i18n toàn app (đã chốt):** ưu tiên **dịch trọn** thuật ngữ sang ngôn ngữ hiển thị (hạn chế lẫn ngôn ngữ); **danh từ riêng không dịch được** (vd Rokuyō 大安) → **nghĩa đã dịch làm nhãn chính + dòng phụ nhỏ giữ gốc kèm gloss**, áp dụng nhất quán.

**Convention chung mỗi bộ** (đồng bộ qua rà soát thuật ngữ):
- Cấu trúc: `00-MUC-LUC.md` (manifest, chỉ VI) + `bai-hoc/` (bài học) + `datamaster/` (dữ liệu tra cứu). Bản EN trong `en/`, JA trong `ja/`.
- **Frontmatter dùng khóa tiếng Việt** (`loai`, `ten`, `tu_khoa`, + khóa định danh theo nhóm); chỉ **giá trị** được dịch; bản VI không có `lang`, EN có `lang: en`, JA có `lang: ja`.
- Heading thân bài đồng bộ: `Tổng quan`/`Overview`/`概要`, `Kết luận`/`In short`/`まとめ`; nhãn `Từ khóa:`/`Keywords:`/`キーワード:`.

**Mô hình ingest (xem `6_admin.md`):**
- Mỗi `(loai/key, lang)` = **một bản ghi**; admin chỉnh **cả 3 ngôn ngữ trên cùng một bản ghi logic**.
- **Khác biệt schema có chủ đích (không ép giống):** Tarot dùng **một** `loai: tarot` + phân nhánh `bo`/`chat`/`hang` (seeder key = `la`); còn Tử Vi & Nhân Số Học dùng `loai` **theo từng nhóm** (`con_so_chu_dao`, `chinh_tinh`, `cung`…). Seeder phải xử lý `key` theo từng bộ.
- **Hệ nguyên tố khác nhau là đúng:** Tử Vi = ngũ hành (5 hành, không có "khí/air"); Tarot = 4 nguyên tố phương Tây (Kiếm = Khí). Không hợp nhất hai bộ thuật ngữ.

**Nhân số học — convention thuật toán (xem `7_nhan-so-hoc-spec.md`):** giữ **10/11/22-4** (không 33, không rút 10→1); quy tắc `y` (nguyên âm khi đóng vai nguyên âm); mốc tuổi đỉnh cao **11/22 → 2/4**; chuẩn hóa tên đầy đủ (không dấu); **luôn dùng ngày sinh Dương lịch**. Gồm: con số chủ đạo, chỉ số tên (sứ mệnh/tâm hồn/thể hiện), biểu đồ ngày sinh + mũi tên, 4 đỉnh cao, 3 giai đoạn, năm cá nhân, **ngày cá nhân (daily)**.

---

## 10. Privacy, an toàn & guardrails

Chi tiết: `5_privacy-an-toan-noi-dung.md`. Kết luận:
- **Privacy/consent/deletion** tuân **APPI (Nhật) + GDPR**; **xóa ảnh sau phân tích**, **không lưu GPS**, mã hóa PII; xóa tài khoản kéo theo xóa dữ liệu.
- **Guardrails nội dung** (xuyên suốt, mạnh hơn ở phần đa hệ): cấm phán bi quan/định mệnh; khủng hoảng tâm lý → chuyển **nguồn hỗ trợ thật**, không tự ý chẩn đoán.
- (Nice) Kiểm duyệt/review output AI.

---

## 11. Doanh thu

- **MVP:** chỉ **Pro subscription** (tháng/năm) + free tier + paywall. **Giá bản địa lưu cứng theo từng nước** (bảng `prices` + catalog `products`, quản ở **màn Sản phẩm + Giá**, `6_`): vd **US $9.99 · JP ¥1.480 (税込) · VN ₫250.000** (≈$9.99, re-tune qua admin) — **hiển thị = thu** (cùng row, không quy đổi runtime). Thuế: **VN `inclusive`** (tự nộp VAT), **US/JP `mor_handled`** (Paddle = Merchant of Record). Định mức điểm (1.200) ở `products.points_granted`. Gói năm (field `interval`) giảm ~2 tháng. Cơ sở chi phí AI + bảng điểm → **`26_chi-phi-ai-va-dinh-muc-diem.md`**.
- **Hệ điểm (point) — TRONG MVP (đã chốt):** tính năng **không-AI = không giới hạn**; tính năng **AI** (chat thầy + vision chỉ tay/phong thủy/hợp đôi + luận giải sâu) = **trừ điểm** từ **định mức/tháng theo thị trường** (có **trần** chống lạm dụng; định mức đủ hào phóng để user điển hình không chạm trần) + **mua thêm điểm**. Chat = Haiku; tin buổi sáng = perk không trừ điểm. **Định mức 1.200đ đồng nhất mọi thị trường** (admin chỉnh). **Giá điểm:** chat 5 · vision 50 · luận giải sâu 25 · gloss 5. *(Định mức ≠ "mua thêm điểm" one-off.)*
- **Sau MVP:** **báo cáo PDF à la carte** (Opus, **giá bản địa ≈$4.99** — product `report_premium` trong bảng `prices`; mua 1 lần, tải lại thoải mái; `19_bao-cao-premium-pdf.md`); báo cáo theo sự kiện (**đặt tên con — `25_dat-ten-cho-con.md`**, chọn ngày cưới/khai trương/chuyển nhà); **mua thêm điểm (top-up)** cho power-user.

---

## 12. Quyết định cần xác nhận (ảnh hưởng phạm vi)

1. **"Tổng hợp & đối chiếu đa hệ"** (Core) không nằm trong list 11 → **đã chốt: đẩy sau MVP**. Phân biệt: thầy ⑩ vẫn **dẫn chiếu chéo các hệ trong hội thoại** (thuộc MVP); còn **bản báo cáo tổng hợp đa hệ chuyên biệt** là deliverable riêng (sau MVP).
2. **Thanh toán ở launch:** **đã chốt — payment SẴN SÀNG khi launch** (paywall + đường trả phí có ngay ở Stage 0). **Đa PSP theo vùng:** VN dùng VNPay/Momo/ZaloPay; Nhật/quốc tế dùng Paddle (Merchant of Record, lo 消費税/JCT) và/hoặc Stripe; Apple/Google Pay là wallet rail. **Không** ra mắt free-trước rồi gắn thanh toán fast-follow.

---

## 13. Tham chiếu spec đầy đủ (source of truth)

> Quy ước: `X_[tên].md`, **X = độ ưu tiên/thứ tự**. Tất cả nằm cùng thư mục với PRD này. **Toàn bộ đã viết.**

**Planning / nguồn chốt**
- `1_feature-catalog.md` — danh mục tính năng + tier + các quyết định xuyên suốt (nguồn duy nhất về scope).
- `2_mvp-roadmap.md` — phạm vi MVP + thứ tự build (Stage 0–4).

**Nền tảng (Stage 0)**
- `3_platform-kien-truc-nen.md` — API web/admin, auth (web Sanctum / admin JWT+IP allowlist), i18n, lưu trữ, pipeline vision dùng chung, lớp Claude API, lớp tính toán xác định, notification, hạ tầng, quy ước PostgreSQL.
- `4_freemium-onboarding-spec.md` — Basic/Pro + gating + onboarding (lead bằng nhân số học).
- `5_privacy-an-toan-noi-dung.md` — privacy/consent/deletion (APPI+GDPR) + guardrails + kiểm duyệt + sức khỏe tinh thần.
- `6_admin.md` — admin CRUD + knowledge base + prompt templates + **mô hình ingest (loai/key, lang)**.

**Tính năng MVP (theo thứ tự build)**
- `7_nhan-so-hoc-spec.md` — nhân số học (4 biểu đồ + thuật toán + test vectors).
- `8_lop-thoi-gian.md` — enabler: đại vận/tiểu vận, transit, Phi Tinh, năm/ngày cá nhân, đỉnh cao.
- `9_la-so-tu-vi.md` — lá số tử vi (lập số bằng code + luận giải LLM).
- `10_xem-chi-tay.md` — xem chỉ tay từ ảnh (vision).
- `11_phong-thuy-khong-gian-spec.md` — phong thủy không gian từ ảnh (Phi Tinh + la bàn browser).
- `12_tarot-va-la-bai-hom-nay.md` — tarot + lá bài hôm nay + streak (chung deck FLUX).
- `13_thay-hoi-thoai-va-nghi-thuc-hang-ngay.md` — thầy hội thoại đa hệ có trí nhớ + vận hạn + tin buổi sáng (retention engine).
- `14_hop-doi-va-doc-cho-nguoi-than.md` — hợp đôi qua ảnh + vòng mời + đọc cho người thân.

**Nice (sau MVP)**
- `15_tong-hop-da-he.md` — tổng hợp & đối chiếu đa hệ (Core, hoãn sau MVP).
- `16_xem-tuong-mat.md` — xem tướng mặt từ ảnh.
- `17_lich-ngay-tot-xau.md` — **Xem & chọn ngày (hệ Á Đông: Can-Chi + Rokuyō)**; 2 chế độ đánh-giá-ngày / tìm-ngày; cá nhân hóa xung tuổi.
- `24_electional-astrology.md` — **Chọn ngày theo chiêm tinh phương Tây (Electional)**; phổ quát mọi thị trường, engine ephemeris mới; chung vỏ UX với `17`.
- `18_nhat-ky-van.md` — nhật ký vận / journaling + pattern; **= timeline lịch sử hợp nhất** (khí sắc/vận hạn/ngày cá nhân/bút ký); retention **Basic 15 ngày / Pro 1 năm**, enforce ở API, config admin.
- `29_guiding-light.md` — **Guiding Light / Lời soi đường** (**đã chốt — Core/MVP**): marquee lời khuyên sống từ **7 truyền thống minh triết** (Phật·Chúa·Đạo·Khổng·nhân quả·Stoicism·tục ngữ), mỗi lời = **tóm tắt ≤3 câu (marquee) + chi tiết (màn riêng tương lai)**; hiển thị **Home + màn loading vision**; tốc độ px/s, pause hover, reduced-motion→crossfade; admin CRUD tab VI/EN/JA + published per-lang; **API web/admin tách guard, web không trả detail**; bảng riêng `wisdom_quotes`+translations; **$0, free mọi tier**; guardrail không truyền giáo + luôn ghi nguồn. Seed: `GuidingLight-Seed.zip` (63 lời).
- `28_cung-hoang-dao.md` — **cung hoàng đạo** (chiêm tinh phương Tây, **đã chốt hướng — Core/MVP**): **hệ RIÊNG không trộn tử vi đẩu số** (khác gốc: Babylon/Ptolemy vs Trung Hoa); sun sign **tính bằng code từ ngày sinh** + **KB tĩnh** → **$0, free không giới hạn mọi tier**; **daily horoscope 12 cung** sinh **batch Haiku shared** (12×3 ngôn ngữ/ngày, ~vài cent/ngày toàn hệ thống, free) + trích vào tin buổi sáng; hợp cung 12×12 feed `14_`; cusp show cả hai cung; Big Three (Mặt Trăng/Ascendant) = đường mở rộng Pro sau. KB: `CungHoangDao-TongHop.zip`.
- `27_khi-sac-hang-ngay.md` — **khí sắc hằng ngày** (selfie buổi sáng, **đã chốt hướng**): đọc **khí sắc/trạng thái** (KHÔNG phải tướng cốt — khác `16_`), Haiku vision **15đ/lần, 1 lần/ngày**, nhập **tin buổi sáng** làm nguồn thứ 4; **trial 7 ngày từ lần dùng đầu** (framework `feature_trials` tổng quát); ảnh xóa sau phân tích, **không embedding**, consent sinh trắc riêng; lịch sử vào `18_`. KB: tái dùng TuongMat + bổ sung lớp khí sắc.
- `19_bao-cao-premium-pdf.md` — báo cáo PDF à la carte + báo cáo theo sự kiện.
- `20_growth-social.md` — chia sẻ MXH, gift, referral, chiến dịch mùa/Tết, digest tuần.
- `21_analytics-dashboard.md` — analytics + giám sát chi phí Claude API.
- `22_ho-so-gamify.md` — hồ sơ huyền học hoàn thiện dần (bản gamify đầy đủ).
- `23_audio-tts.md` — giọng đọc luận giải (TTS, nền VibeVoice).
- `25_dat-ten-cho-con.md` — **đặt tên cho con** (event-based, **đã chốt hướng**): gate đủ profile cha & mẹ; engine đa văn hóa (VN ngũ hành/Hán-Việt + số tên · JP 姓名判断/画数 *tự dạng hiện đại*), không hợp nhất, **song tịch song song**; **deliverable: Pro tool + PDF à la carte** (`19_`). **"Chấm tên" tách riêng — không gate, freemium/viral.** **Cần KB mới** (chữ Hán-Việt *khóa theo âm* + kanji/画数; nguồn ở spec §7b).

**Datasets (knowledge base + asset)**
- `NhanSoHoc-TongHop.zip` — datamaster + bài học nhân số học (VI/EN/JA).
- `TuViTongHop.zip` — tử vi: datamaster (14 chính tinh, phụ tinh, tứ hóa, 12 cung, ngũ hành cục) + **đào sâu**: 3 vòng sao (Tràng Sinh/Thái Tuế/Bác Sĩ, mỗi vòng 12 sao), phụ tinh mở rộng, cách cục + 11 bài học (VI/EN/JA); ~391 file.
- `TarotTongHop.zip` — datamaster (78 lá) + bài học tarot (VI/EN/JA); ~275 file. **Đã làm sâu** nghĩa từng lá theo cấu trúc tarotawakenings.com (Tổng quan / xuôi / ngược / chiêm tinh / kết luận + chiêm tinh cho cả 78 lá + từ khóa mở rộng; đã đối chiếu tên/thứ tự/nguyên tố khớp nguồn) và **thêm Bài 8 — Luận giải tổng hợp (1 lá & 3 lá)** làm khung để app sinh phần đọc tổng hợp.
- `ChonNgay-TongHop.zip` — chọn ngày/trạch nhật: datamaster (hoàng đạo, 12 trực, 28 tú, thần sát, loại việc gồm cả an táng/cải táng, electional) + 4 bài học (VI/EN/JA); ~313 file. Manifest ghi nguồn chuẩn (Hồ Ngọc Đức + Hiệp Kỷ Biện Phương Thư + Rokuyō + Electional).
- `ChiTay-TongHop.zip` — xem chỉ tay: datamaster (hình bàn tay, đường chỉ tay, gò, ngón tay, dấu hiệu) + 6 bài học (VI/EN/JA); ~142 file. Guardrail: Sinh Đạo ≠ tuổi thọ, không chẩn đoán bệnh.
- `PhongThuy-TongHop.zip` — phong thủy/Phi Tinh: datamaster (cửu tinh, cửu vận, bát cung, tổ hợp sao, ngũ hành) + 6 bài học (VI/EN/JA); ~130 file. Đương vận = Vận 9 (2024–2043); engine tính bản đồ sao, KB luận giải.
- `HopDoi-TongHop.zip` — hợp đôi/tương hợp: datamaster (12 con giáp, quan hệ tuổi, ngũ hành cặp đôi) + 5 bài học (VI/EN/JA); ~85 file. Guardrail: hiểu nhau chứ không phán "không hợp"; xung/khắc luôn kèm cách dung hòa.
- `GuidingLight-Seed.zip` — **Guiding Light** (phục vụ `29_`): `quotes.jsonl` 63 lời × 7 truyền thống × VI/EN/JA (summary+detail+source_ref, tự diễn đạt lại từ nguồn public domain) + README ingest/biên tập.
- `CungHoangDao-TongHop.zip` — **cung hoàng đạo** (phục vụ `28_`): datamaster 12 cung × VI/EN/JA (36 file: tổng quan/mạnh-yếu/tình yêu/sự nghiệp/wellness/biểu tượng) + `bang-ngay-cung.json` + `bang-nguyen-to-modality.json` + `bang-hop-cung.json` (12×12 aspect+nguyên tố) + 6 bài học trilingual (gồm Barnum & dùng lành mạnh, hướng dẫn daily batch). Nguồn: Ptolemy Tetrabiblos + quy ước phổ biến.
- `TuongMat-TongHop.zip` — xem tướng mặt/nhân tướng: datamaster (tam đình, ngũ quan, 12 cung diện tướng, hình mặt theo ngũ hành, nốt ruồi 7 vùng) + 6 bài học (VI/EN/JA); ~130 file. Guardrail nghiêm: không phán số phận/sức khỏe, không miệt thị ngoại hình; ảnh mặt = sinh trắc → xóa sau phân tích.
- `KanjiNaming-TongHop.zip` — **đặt tên cho con — hệ Nhật** (phục vụ `25_`): datamaster `kanji-ten.jsonl` (**2.998 kanji hợp lệ** = 2.136 常用 + 862 人名用; **số nét tự dạng hiện đại**; âm 音/訓 + **nanori**; nghĩa EN; bộ thủ; ngũ hành ~1/3) + `bang-cat-hung-81.json` (五格 **Kumazaki 1–81**: 35 吉/40 凶/6 半吉) + 4 bài học (VI/EN/JA); 20 file. Nguồn: **KANJIDIC2** + **法務省/文化庁**.
- `TenHanViet-TongHop.zip` — **đặt tên cho con — hệ Việt/Hán-Việt** (phục vụ `25_`): datamaster `chu-han-viet.jsonl` (**9.898 chữ**: âm Hán-Việt 100% + nghĩa VI 100% + nghĩa EN 97% + số nét 79% + ngũ hành theo bộ thủ ~28%) + `index-am.json` (**2.081 âm Quốc ngữ → chữ ứng viên**, lookup chính khi đặt tên) + `bang-bo-thu-ngu-hanh.json` + 5 bài học (VI/EN/JA); 24 file. Nguồn: **Thiều Chửu + Unihan + KANJIDIC2**.
- `tarot-flux-prompts-78-cards.md` — prompt FLUX sinh bộ bài tarot 78 lá (STYLE/NEGATIVE + prompt từng lá; English).

---

## 14. Định hướng cho Claude Code

1. Đọc PRD này trước, rồi `1_feature-catalog.md` (scope) + `2_mvp-roadmap.md` (build order) + `3_platform-kien-truc-nen.md` (foundation).
2. Thiết kế **Stage 0 trước** (nền tảng dùng chung) — mọi tính năng phụ thuộc.
3. Tôn trọng các **quyết định bất biến §3** (đặc biệt: tính xác định bằng code/LLM chỉ luận giải; 1 tin buổi sáng; la bàn DeviceOrientationEvent; PG16 no-extension; R2/S3 + xóa ảnh sau phân tích; web/admin tách — web Sanctum / admin JWT+IP allowlist; trilingual VI/EN/JA).
4. Implement theo **thứ tự build Stage 0→4**; mỗi tính năng đọc spec tương ứng (§13).
5. Hai điểm ở §12 **đã chốt** (đa hệ tổng hợp hoãn sau MVP; payment sẵn sàng khi launch) — không còn chờ xác nhận.
