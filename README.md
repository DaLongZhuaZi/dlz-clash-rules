# dlz-clash-rules

Custom Clash (mihomo) rule files for DaLongZhuaZi's merged proxy subscription (ECS + RainYun Korea).

Each file is a YAML `payload` list for a `behavior: domain` rule-provider (`format: yaml`).
Entries use `+.domain.com` for suffix match and a bare domain for an exact match,
the same format as Loyalsoldier's clash-rules.

| File | Group | Purpose |
|---|---|---|
| ai.txt | AI网站 | Gemini, Antigravity, OpenAI, Claude, Bing AI, DeepSeek, etc. |
| microsoft.txt | 微软服务 | Microsoft / Office / Outlook / Xbox / Azure |
| onedrive.txt | OneDrive | OneDrive endpoints |
| media.txt | 媒体解锁 | Netflix, YouTube, Disney+, HBO, Spotify, TikTok, etc. |
| games.txt | 游戏下载 | Steam, Epic, EA, Blizzard, Riot, Ubisoft, etc. |
| ads.txt | 广告拦截 | Ad / tracking domains (routed to REJECT) |

Referenced by the merged subscription via jsdelivr, e.g.
`https://cdn.jsdelivr.net/gh/DaLongZhuaZi/dlz-clash-rules@main/ai.txt`.
