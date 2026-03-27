# AI Builders CN — 追踪建造者，不追踪网红

追踪 X/Twitter 和 YouTube 上顶尖 AI 建造者的最新动态，自动整理成中文简报，定时推送到**飞书**。

**理念：** 关注真正在造产品、有原创观点的人，不关注只会转发的网红。

## 你会收到什么

每日或每周简报，通过飞书推送，包含：

- X/Twitter 上 25 位 AI 建造者的最新观点摘要
- 顶尖 AI 播客/YouTube 频道的新内容摘要
- Anthropic 等官方博客的最新文章
- 所有内容均附原文链接，可直接点击查看
- 支持中文、英文或双语

## 快速开始

1. 安装 OpenClaw，连接飞书频道
2. 安装此 Skill：`git clone https://github.com/你的用户名/ai-builders-cn.git ~/skills/ai-builders-cn`
3. 对 Agent 说"设置 ai-builders-cn"或执行 `/ai`
4. Agent 会引导你完成设置（频率、时间、语言）

无需 API Key，内容从中央数据源自动拉取，首次设置后立即收到第一份简报。

## 修改设置

直接用对话修改，无需编辑配置文件：

- "改成每周一早上推送"
- "语言改成中文"
- "摘要写短一点"
- "显示我的当前设置"

The source list (builders and podcasts) is curated centrally and updates
automatically — you always get the latest sources without doing anything.

## Customizing the Summaries

The skill uses plain-English prompt files to control how content is summarized.
You can customize them two ways:

**Through conversation (recommended):**
Tell your agent what you want — "Make summaries more concise," "Focus on actionable
insights," "Use a more casual tone." The agent updates the prompts for you.

**Direct editing (power users):**
Edit the files in the `prompts/` folder:
- `summarize-podcast.md` — how podcast episodes are summarized
- `summarize-tweets.md` — how X/Twitter posts are summarized
- `summarize-blogs.md` — how blog posts are summarized
- `digest-intro.md` — the overall digest format and tone
- `translate.md` — how English content is translated to Chinese

These are plain English instructions, not code. Changes take effect on the next digest.

## Default Sources

### Podcasts (5)
- [Latent Space](https://www.youtube.com/@LatentSpacePod)
- [Training Data](https://www.youtube.com/playlist?list=PLOhHNjZItNnMm5tdW61JpnyxeYH5NDDx8)
- [No Priors](https://www.youtube.com/@NoPriorsPodcast)
- [Unsupervised Learning](https://www.youtube.com/@RedpointAI)
- [Data Driven NYC](https://www.youtube.com/@DataDrivenNYC)

### AI Builders on X (25)
[Andrej Karpathy](https://x.com/karpathy), [Swyx](https://x.com/swyx), [Josh Woodward](https://x.com/joshwoodward), [Kevin Weil](https://x.com/kevinweil), [Peter Yang](https://x.com/petergyang), [Nan Yu](https://x.com/thenanyu), [Madhu Guru](https://x.com/realmadhuguru), [Amanda Askell](https://x.com/AmandaAskell), [Cat Wu](https://x.com/_catwu), [Thariq](https://x.com/trq212), [Google Labs](https://x.com/GoogleLabs), [Amjad Masad](https://x.com/amasad), [Guillermo Rauch](https://x.com/rauchg), [Alex Albert](https://x.com/alexalbert__), [Aaron Levie](https://x.com/levie), [Ryo Lu](https://x.com/ryolu_), [Garry Tan](https://x.com/garrytan), [Matt Turck](https://x.com/mattturck), [Zara Zhang](https://x.com/zarazhangrui), [Nikunj Kothari](https://x.com/nikunj), [Peter Steinberger](https://x.com/steipete), [Dan Shipper](https://x.com/danshipper), [Aditya Agarwal](https://x.com/adityaag), [Sam Altman](https://x.com/sama), [Claude](https://x.com/claudeai)

### Official Blogs (2)
- [Anthropic Engineering](https://www.anthropic.com/engineering) — technical deep-dives from the Anthropic team
- [Claude Blog](https://claude.com/blog) — product announcements and updates from Claude

## 安装

### OpenClaw（推荐，支持飞书推送）
```bash
git clone https://github.com/你的用户名/ai-builders-cn.git ~/skills/ai-builders-cn
cd ~/skills/ai-builders-cn/scripts && npm install
```

### Claude Code（按需触发，无自动推送）
```bash
git clone https://github.com/你的用户名/ai-builders-cn.git ~/.claude/skills/ai-builders-cn
cd ~/.claude/skills/ai-builders-cn/scripts && npm install
```

## Requirements

- An AI agent (OpenClaw, Claude Code, or similar)
- Internet connection (to fetch the central feed)

That's it. No API keys needed. All content (blog articles + YouTube transcripts + X/Twitter posts)
is fetched centrally and updated daily.

## How It Works

1. A central feed is updated daily with the latest content from all sources
   (blog articles via web scraping, YouTube transcripts via Supadata, X/Twitter via official API)
2. Your agent fetches the feed — one HTTP request, no API keys
3. Your agent remixes the raw content into a digestible summary using your preferences
4. The digest is delivered to your messaging app (or shown in-chat)

See [examples/sample-digest.md](examples/sample-digest.md) for what the output looks like.

## Privacy

- No API keys are sent anywhere — all content is fetched centrally
- If you use Telegram/email delivery, those keys are stored locally in `~/.follow-builders/.env`
- The skill only reads public content (public blog posts, public YouTube videos, public X posts)
- Your configuration, preferences, and reading history stay on your machine

## License

MIT

