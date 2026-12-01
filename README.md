# dlz-clash-rules

Custom Clash rule files for 大龙爪子的代理 (DaLongZhuaZi's Proxy) merged subscription.

Each file is a YAML `payload` list of domains (suffix match with `+.domain.com`, exact match with bare `domain.com`), in the same format as Loyalsoldier's clash-rules. Used as `rule-provider` (behavior: domain, format: yaml, interval 86400) via jsDelivr:

```
https://cdn.jsdelivr.net/gh/DaLongZhuaZi/dlz-clash-rules@main/<file>
```

## Service groups

| File | Group | Notes |
|---|---|---|
| `ai.txt` | AI网站 | Gemini, Antigravity, Google AI, OpenAI, Claude, Bing AI, DeepSeek, Perplexity, Grok, Mistral, Kimi, Qwen, etc. |
| `microsoft.txt` | 微软服务 | Microsoft / Office / Outlook / Xbox / Azure |
| `onedrive.txt` | OneDrive | OneDrive endpoints |
| `media.txt` | 媒体解锁 | Netflix, YouTube, Disney+, HBO, Spotify, TikTok, Bilibili, iQiyi, etc. |
| `games.txt` | 游戏下载 | Steam, Epic, EA, Blizzard, Riot, Ubisoft, Nintendo, PlayStation, Xbox, etc. |
| `ads.txt` | 广告拦截 | Google / Meta / common ad & tracking domains → REJECT |

## Provider groups

| File | Group | Notes |
|---|---|---|
| `google.txt` | Google | General Google services NOT on google.com / googleapis.com / gstatic.com / googleusercontent.com (those four suffixes are forced to AI网站 by DOMAIN-SUFFIX overrides, since they carry the Gemini/API endpoints). Covers YouTube, regional Google search domains, etc. |
| `apple.txt` | Apple | App Store, iCloud, Apple Music, etc. |
| `cloudflare.txt` | Cloudflare | Cloudflare-the-company's own services (not "sites protected by Cloudflare") |
| `aws.txt` | AWS | Amazon Web Services |
| `meta.txt` | Meta | Facebook, Instagram, WhatsApp, Threads |
| `x.txt` | X | Twitter / X |
| `telegram.txt` | Telegram | Telegram |
| `discord.txt` | Discord | Discord |
| `github.txt` | GitHub | GitHub code hosting |
| `tiktok.txt` | TikTok | TikTok (superset of media.txt's TikTok entries, plus ByteDance infra domains) |

## Notes

- Steam is covered by `games.txt` (游戏下载 group); no separate steam.txt.
- Netflix is covered by `media.txt` (媒体解锁 group); no separate netflix.txt.
- `google.com`, `googleapis.com`, `gstatic.com`, `googleusercontent.com` are sent to AI网站 by explicit DOMAIN-SUFFIX rules placed BEFORE the `google` rule, because the Gemini/Antigravity API endpoints live on those suffixes. General Google traffic on other domains (YouTube, regional search) goes to the Google group.
- Loyalsoldier's `private` / `direct` / `proxy` / `gfw` / `reject` lists are reused directly from Loyalsoldier (not copied here).
