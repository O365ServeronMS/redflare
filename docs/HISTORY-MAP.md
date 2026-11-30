# History map — 275 commit → 10 checkpoint

Ngày rewrite: **2026-11-30**. Trước rewrite, `main` có 275 commit với HEAD là `448c14d`. Sau rewrite, `main` có đúng 10 commit; **tree của commit cuối giữ nguyên code đang chạy**, chỉ bổ sung chính file này.

| # | Commit mới | Commit gốc | Ngày | Mốc |
|---|---|---|---|---|
| 1 | `c5294b2` | `c5294b2` | 2026-06-17 | Initial commit — gốc dự án |
| 2 | `ba89c55` | `164db8b` | 2026-06-17 | `v1.0` — SWR Edge Cache (Pages Functions + KV) |
| 3 | `701c248` | `81e498a` | 2026-06-26 | Chuyển sang VPS `catalog-api`, site tĩnh |
| 4 | `6df59f2` | `38087fb` | 2026-08-06 | Migration OPhim (chết) → KKPhim |
| 5 | `72dbe96` | `1f9b8e5` | 2026-08-07 | `feat!`: cắt sang SSR, bỏ worker/KV/D1 cũ |
| 6 | `74d34c2` | `31853a1` | 2026-08-07 | Khôi phục SPA trên D1 Worker — kiến trúc hiện tại |
| 7 | `4a7da67` | `a346a64` | 2026-08-13 | Cron → 5 Cloudflare Workflows |
| 8 | `ff02def` | `17bc785` | 2026-09-12 | D1 write-budget governor + subrequest cap |
| 9 | `fd7504a` | `98b4c1c` | 2026-09-12 | Bật recommendation resolve/refresh jobs |
| 10 | HEAD (commit cuối) | `448c14d` | 2026-11-30 | Unslop polish + font Montserrat + history map |

## Cách đọc lịch sử mới

- Mỗi checkpoint là một **snapshot đầy đủ** của codebase tại thời điểm đó, giữ nguyên tác giả, ngày và message của commit gốc.
- Các commit bị gộp (53 commit `docs:`/state-log, dependency bump, fix nhỏ) **không làm mất code**: nội dung của chúng đã nằm trong tree của checkpoint ngay sau đó. Chỉ mất khả năng truy vết từng bước.
- Nhiều file `docs/state-*.md` vẫn trỏ tới SHA cũ (`97a179d`, `98b4c1c`, `17bc785`, `a346a64`, `2aebc08`, `7ae7104`, `26cec11`, `4b3d541`, `9f0d082`, `a4826f7`, ...). Dùng cột "Commit gốc" ở trên để đối chiếu khi đọc các state log đó.
- Tag: `v1.0` → checkpoint #2, `v3.0` → checkpoint #5. `v1.1`, `v1.2`, `v2.0` bị xoá (đều là mốc UI/caching đã retired). `v4.0` được tạo tại HEAD hiện tại.
- Backup cục bộ: tag `backup/pre-history-rewrite` → `448c14d`. Tag này **không được push**; có thể xoá sau khi đã verify mọi thứ ổn.

Part of the audit/polish workflow from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
