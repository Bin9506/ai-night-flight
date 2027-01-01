# 《不止于 AI》

一档每天两期的中文双人 AI 播客。主播：小六（男声）、小航（女声）。节目由 AI 辅助创作与语音合成；人物、日期、论文与数字均核对公开出处，争议之处如实标明。

名字叫《不止于 AI》，是因为它不只讲模型和参数：早上一档把 AI 七十多年的来路从头讲一遍，傍晚一档是完全不打招呼的深度脑洞。

## 两档节目（2027-01-02 起）

| 档期 | 时间 | 节目 | 时长 | 一句话 |
| --- | --- | --- | --- | --- |
| 晨间连载 | 每天 07:00 | 《AI 从无到有》 | 约 15 分钟 | 30 讲，4 季，从 1950 年图灵一路讲到 2027 年 AI 手机 |
| 傍晚深度 | 每天 18:00 | 完全盲盒深度版 | 约 25–30 分钟 | 每天只挑最有画面感、最反常识、资料最硬的一个题 |

### 晨间连载《AI 从无到有》｜4 季 30 讲

- 第一季　造梦与挨打（1950–1988）　第 1–8 讲：图灵之问、达特茅斯会议、ELIZA 乌龙、感知机与一本书判的死刑、第一次寒冬、专家系统、反向传播、卷积网络与支票邮编
- 第二季　蓄力与炸场（1997–2016）　第 9–15 讲：深蓝、ImageNet、AlexNet、辛顿的秘密拍卖、DeepMind 打雅达利、AlphaGo 第 37 手、AlphaFold
- 第三季　引擎与豪赌（2017–2022）　第 16–22 讲：Transformer、BERT 与 GPT 分岔、OpenAI 转身、GPT-2 与 GPT-3、RLHF、2022-11-30
- 第四季　群雄与当下（2023–2027）　第 23–30 讲：谷歌红色警报、OpenAI 五日宫斗、扩散模型、DeepSeek 时刻、慢思考、Agent、算力与电、AI 手机与 AIOS

每一讲都是真人真事：有打赌、有吵架、有乌龙，也有反转。

### 傍晚深度版｜完全盲盒

不设栏目框，每天一个独立主题，从科学史、物理、心理实验或AI 现场里挑一个，按“开场钩子—故事展开—争议与反证—落回一个想半宿的问题”讲完。

## 制作规范

- 普通话双人对话，24000 Hz 单声道 64 kbps，每期分 3–6 段合成后拼接。
- 固定片头 10 秒 + 固定片尾 20 秒；片头压低后有一句利落的双人开场报幕，然后直接进故事钩子。
- 少写解释：不念教科书定义，不堆“换句话说”，多讲人物、时间线和真实细节。
- 每期内容必须联网核查出处；节目结尾标注“AI 辅助创作与语音合成”。

## 封面

- 现行封面：`artwork/cover-buzhi-3000-72.jpg`（3000×3000，RGB，暗炭底纯棱镜无字版，满足 Apple Podcasts 3000×3000 封面要求）。RSS 的 `itunes:image` 与 `image/url` 都指向它。
- 旧版封面 `artwork/cover.jpg`、`artwork/cover.png`（3000×3000，带《AI 夜航》字样）仅作历史存档，RSS 已不再引用。

## 订阅源与分发路线

当前分发路线：**喜马拉雅是总源头**（专辑《不止于 AI》，官方播客 RSS 同步开通后作为国内主源）；**小宇宙**和 **Apple Podcasts** 通过 RSS 认领同步；本 GitHub 仓库与 jsDelivr 是技术订阅源与备份源。

- **RSS 订阅源（主，也是 `feed.xml` 里 `atom:link rel="self"` 指向的地址）**  
  `https://cdn.jsdelivr.net/gh/Bin9506/ai-night-flight@main/feed.xml`
- **RSS 备用（GitHub raw，国内访问可能不稳）**  
  `https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/feed.xml`
- **封面直链**  
  `https://bin9506.github.io/ai-night-flight/artwork/cover-buzhi-3000-72.jpg`

在任何播客 App 里“通过 URL 添加节目 / 添加播客”，粘贴上面的 RSS 地址即可订阅。

## 仓库结构

```
feed.xml                        播客 RSS（新增一期就是改它）
episodes/                       每期 MP3，文件名 epNNN-YYYY-MM-DD.mp3，按不可变 commit SHA 直链引用
artwork/cover-buzhi-3000-72.jpg        现行封面（3000×3000，纯棱镜无字版）
artwork/cover.jpg / cover.png   旧版带字封面，仅存档
```

音频直接提交在 `episodes/` 里，RSS 用“commit SHA 锁死的 jsDelivr 直链”引用（例如 `@a4598540.../episodes/ep004-2027-01-01.mp3`），这样不会受 `@main` 缓存影响，也不会被后续提交覆盖。

## 已上线单集

| 期号 | 日期 | 档期 | 标题 | 时长 | 字节数 |
| --- | --- | --- | --- | --- | --- |
| 第 4 期 | 2027-01-01 | 深度版 | 如果宇宙是一段刚跑起来的代码，为什么它舍不得给我们无限分辨率？ | 29:11 | 14,006,444 |
| 第 3 期 | 2027-01-01 | 晨间版 | AI 逼着全球提前八年换密码；8.8 万颗卫星要上天当机房；新年贺词单独点名 AI | 16:00 | 7,679,660 |
| 第 2 期 | 2026-12-31 | 深度版 | 如果 AI 真有了意识，你根本测不出来（缸中之脑 + 中文屋 + AI 撒谎实测） | 28:21 | 13,609,127 |
| 第 1 期 | 2026-12-31 | 试听版 | AI 圈抢老师，新闻联播讲了两件和装修生意有关的事 | 14:53 | 7,145,132 |

## 怎么加下一期

1. **放音频**：把剪好的 MP3 放到 `episodes/epNNN-YYYY-MM-DD.mp3`（只用英文字母、数字、短横线），提交并推送，记下这次提交的**完整 commit SHA** 和文件准确字节数（`stat -c %s 文件.mp3`）。
2. **改 `feed.xml`**：在 `<channel>` 里、上一条 `<item>` 的上面插入新的一条，模板如下（`itunes` 命名空间沿用文件头部的声明）：

   ```xml
   <item>
     <title>第 5 期 · 这一期的标题</title>
     <description><![CDATA[<p>两三句钩子 + 本期要点列表 + 主播署名</p>]]></description>
     <enclosure url="https://cdn.jsdelivr.net/gh/Bin9506/ai-night-flight@COMMIT_SHA/episodes/ep005-2027-01-02.mp3" length="音频准确字节数" type="audio/mpeg" />
     <guid isPermaLink="false">ai-night-flight-ep005-2027-01-02</guid>
     <pubDate>Sat, 02 Jan 2027 07:00:00 +0800</pubDate>
     <itunes:title>第 5 期 · 这一期的标题</itunes:title>
     <itunes:episode>5</itunes:episode>
     <itunes:season>1</itunes:season>
     <itunes:episodeType>full</itunes:episodeType>
     <itunes:duration>900</itunes:duration>
     <itunes:explicit>false</itunes:explicit>
     <itunes:image href="https://bin9506.github.io/ai-night-flight/artwork/cover-buzhi-3000-72.jpg" />
     <link>https://github.com/Bin9506/ai-night-flight</link>
   </item>
   ```

   每次要改的地方：
   - `guid`：全站唯一、**永不修改**（推荐 `ai-night-flight-epNNN-YYYY-MM-DD`）
   - `pubDate`：RFC 2822 格式，带星期与 `+0800`（晨间档 07:00，傍晚档 18:00）
   - `itunes:episode`：集数编号，逐期加 1
   - `enclosure url`：把 `COMMIT_SHA` 换成放音频那次提交的完整 40 位 SHA，**不要用 `@main`**
   - `length`：MP3 的准确字节数；填错会被平台校验打回
   - `itunes:duration`：时长（秒）
   - `lastBuildDate`：改成当前北京时间
3. **校验并推送**：

   ```bash
   python3 -c "import xml.etree.ElementTree as ET; ET.parse('feed.xml'); print('XML OK')"
   git add feed.xml episodes && git commit -m "EP05: 第 5 期上线" && git push
   curl -sS "https://purge.jsdelivr.net/gh/Bin9506/ai-night-flight@main/feed.xml"   # 清 jsDelivr 的 @main 缓存
   curl -sIL -r 0-1 "新一期 enclosure 的 URL"                                     # 应为 206 + content-type: audio/mpeg
   ```

推送后，各平台会按各自的 RSS 抓取节奏自动拉到新一期。

## 元信息约定（改 `feed.xml` 前先看）

- `<atom:link rel="self">` **必须等于主订阅源**，也就是 `https://cdn.jsdelivr.net/gh/Bin9506/ai-night-flight@main/feed.xml`；不要写回 `raw.githubusercontent.com`，否则从 jsDelivr 订阅会被客户端改指向 raw 而卡住或没反应。
- 频道级 `<itunes:image>`、`<image><url>` 与每条 `<item>` 的 `<itunes:image>` 统一指向 `artwork/cover-buzhi-3000-72.jpg` 的 GitHub Pages 地址（`https://bin9506.github.io/ai-night-flight/artwork/cover-buzhi-3000-72.jpg`，带 HTTP HEAD 与 Last-Modified，用于通过 Apple 封面校验）；封面规格 3000×3000、72 dpi、RGB、JPEG、436 KB。
- 节目名统一为《不止于 AI》；`<copyright>` 为 `© 2027 不止于 AI`。
- 这个仓库是公开的：`feed.xml` 与 `README.md` 都**不写**任何个人邮箱、手机号、账号、密钥或凭据。
- 现有 4 期的 `guid`、`pubDate`、`enclosure`（其中第 2–4 期为 commit SHA 不可变直链）已冻结，不随元信息调整而改动。

## 已验证的技术要点

- RSS 2.0 + `<?xml version="1.0" encoding="UTF-8"?>`，`xmlns:itunes` 与 `xmlns:atom` 命名空间完整；`xml.etree.ElementTree` 解析通过。
- `<channel>`：`title` / `description` / `language=zh-cn` / `copyright` / `itunes:author` / `itunes:type=episodic` / `itunes:category text="News"` / `itunes:explicit=false` / `itunes:image` / `image` / `link` / `atom:link rel="self"` / `lastBuildDate`。
- `<item>`：`title` / `description`（CDATA）/ `enclosure`（url + length + type="audio/mpeg"）/ `guid isPermaLink="false"` / `pubDate`（RFC 2822，+0800）/ `itunes:title` / `itunes:episode` / `itunes:season` / `itunes:episodeType` / `itunes:duration` / `itunes:explicit` / `itunes:image` / `link`。
- 文本编码 UTF-8，正文用中文引号，`&` 一律转义为 `&amp;`，不使用 HTML 命名实体。
- 封面为 3000×3000 正方形 JPG、RGB、无透明通道，满足 Apple Podcasts 3000×3000 封面校验要求。
- 音频为 MP3，`length` 与实际文件字节数一致；jsDelivr 直链支持 HEAD 与 Range（`206 partial content`，`accept-ranges: bytes`）。

## 版权与声明

节目内容由 AI 辅助创作与语音合成；文稿中的年份、人物、论文与数字均核对公开出处，不编造。© 2027 不止于 AI。
