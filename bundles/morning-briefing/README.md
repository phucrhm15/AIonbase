# Morning Briefing Agent

Agent trả phí theo bundle [Morning Briefing](https://agentic.market/bundles/morning-briefing) và trả về **một bài brief thị trường đầy đủ**.

## Cách dùng trong Cursor

1. Cài skill (đã có trong repo):
   ```bash
   npx skills add . --skill morning-briefing -a cursor
   ```
   Hoặc dùng skill tại `.agents/skills/morning-briefing/`.

2. Đăng nhập + nạp ví Circle:
   ```bash
   circle wallet login <email>
   circle wallet fund --address <addr> --chain BASE --amount 1 --method crypto --open
   ```

3. Trong chat, gửi:
   ```text
   Chạy morning briefing hôm nay
   ```
   Hoặc dán nội dung từ `prompt.md`.

## Agent sẽ làm gì?

| Bước | Hành động | Chi phí ước tính |
|------|-----------|------------------|
| 1 | Gọi song song Seerium + toon.haus + Orbis | ~$0.02–0.05 |
| 2 | Chọn tin quan trọng nhất | (agent) |
| 3 | Exa Search + Parallel Search song song | ~$0.017 |
| 4 | Viết brief 5 phần + nguồn | (agent) |

**Tổng:** khoảng **$0.04–0.08 USDC** / lần.

## File trong thư mục

| File | Mục đích |
|------|----------|
| `bundle.json` | Schema workflow (machine-readable) |
| `config.json` | URL đã biết + placeholder discovery |
| `prompt.md` | Prompt copy-paste cho agent |

## Lưu ý

- Feed Seerium / toon / Orbis: URL có thể đổi — agent sẽ `circle services search` + `inspect` trước khi trả tiền.
- Cần **≥ 0.08 USDC** trên BASE để tránh fail giữa chừng.
- Nếu một feed lỗi, brief vẫn ra nhưng ghi rõ phần thiếu dữ liệu.

## Ví dụ output

```markdown
# Morning Briefing — 2026-06-02

## World
- ...

## Markets
- ...

## AI
- ...

## Crypto
- Sentiment: **62/100** — Neutral
- ...

## Deep dive
...

## Sources
1. https://...
```
