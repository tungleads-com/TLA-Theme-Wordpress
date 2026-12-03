# WORKLOG — bàn giao công việc giữa các model

**Phần:** `parent-theme/` trong monorepo `TLA-Theme-Wordpress` (có remote; push khi Tùng yêu cầu)
**Lưu ý:** đây là repo parent dùng chung cho nhiều site khách — sửa ở đây ảnh hưởng mọi child theme.

> Chỉ dùng **2 model: `claude` (Claude Code) và `deepseek` (DeepSeek)** — **chạy tuần tự, không đồng thời**.
> **Không cần script, không cần cài gì** — chỉ đọc và sửa markdown.
> Luật chi tiết ở `CLAUDE.md` (Claude Code) và `AGENTS.md` (DeepSeek), mục "Phối hợp giữa các model".
> P-index của repo này: `P1`–`P7` — bảng nghĩa ở `CLAUDE.md`.
>
> 1. **Đầu phiên:** đọc `§1 ĐANG LÀM` + 10 dòng cuối của `§2`.
> 2. **Bắt đầu việc:** cập nhật `§1` (model, việc, file sẽ chạm, trạng thái).
> 3. **Hết việc/phiên:** cập nhật lại `§1` (xong / dang dở + việc tiếp theo) rồi ghi 1 dòng vào `§2`.
> 4. `§1` **ghi đè** (chỉ giữ khối mới nhất) · `§2` **chỉ ghi thêm**, không sửa dòng cũ.

---

## §1 ĐANG LÀM (bàn giao — ghi đè mỗi phiên, chỉ giữ 1 khối)

- **Model:** `claude`.
- **XONG 2026-12-03:** sửa tài liệu lệch thực tế sau khi gộp monorepo; không đụng code.
- **CI (Tùng chốt 2026-12-03):** chỉ kiểm cú pháp ở gốc repo (`.github/workflows/syntax.yml`); `ci.yml` của parent giữ nguyên, không chạy.

## §2 NHẬT KÝ (chỉ ghi thêm, mới nhất ở dưới)

| Thời gian | Model | Việc đã làm | File chính | Trạng thái |
|---|---|---|---|---|
| 2026-09-13 19:45 | deepseek | Tạo worklog bàn giao + luật phối hợp model | `.ai/WORKLOG.md`, `CLAUDE.md`, `AGENTS.md` | xong |
| 2026-09-13 19:50 | deepseek | Chốt nhãn model chỉ còn `claude`/`deepseek` (bỏ codex/copilot) | như trên + 3 file child | xong |
| 2026-09-18 10:58 | deepseek | `fix(P2.3)` emoji: gỡ twemoji ở **wp-admin** (thêm `admin_init` vì `admin-filters.php` nạp sau `init` gắn lại hook) + bỏ `emoji_svg_url`=`false` (làm twemoji rơi về base jsdelivr **404** ⇒ ảnh vỡ). Đo: 4 màn admin + front-end `_wpemojiSettings` không còn, tiêm emoji vào DOM ⇒ 0 `<img>` | `src/Features/Performance.php`, `CHANGELOG.md`, `.ai/FEATURE_MAP.md` | xong |


| 2026-09-18 12:32 | deepseek | Rút `AGENTS.md` 9,9 KB → 1,6 KB (trước trùng **97,6%** với `CLAUDE.md`) + thêm hạn mức tài liệu & luật “chỉ TRỎ, không chép lại”. Không mất luật nào. | `AGENTS.md`, `.ai/WORKLOG.md` | xong |
| 2026-09-18 13:28 (giờ thật) | deepseek | ❌ **ĐÍNH CHÍNH luật §2** — thêm luật “SỰ THẬT = §1 + FEATURE_MAP (sửa tại chỗ) · LỊCH SỬ = §2 + archive (chỉ thêm, phải có nhãn `❌ đã …`)”. | `CLAUDE.md`, `.ai/WORKLOG.md` | xong |
| 2026-12-03 | claude | Đồng bộ tài liệu với monorepo (đường dẫn Docker, git tag chưa gắn, CI không chạy). Không sửa code. | `CLAUDE.md`, `README.md`, `AGENTS.md`, `.ai/` | ✅ |
