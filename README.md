# 《AI 夜航》

中文双人 AI 新闻播客，15 分钟一期。主播：小六（男声）、小航（女声）。
每期聊过去 24–48 小时最值得知道的 AI 新闻，再用大白话解读前一晚《新闻联播》里跟生意、跟普通人钱包有关的事。

这个仓库只做两件事：**放 RSS 订阅源 `feed.xml`**，以及**用 GitHub Release 托管每期的 MP3 音频**。它和老大（Bin9506）的其它项目无关。

## 订阅源地址

- **RSS（主，给播客平台/客户端用）**：
  `https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/feed.xml`
- RSS 备用镜像（jsDelivr，国内访问更稳）：
  `https://cdn.jsdelivr.net/gh/Bin9506/ai-night-flight@main/feed.xml`
- 节目封面（3000×3000，JPG 456 KB / PNG 3.9 MB）：
  - `https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/artwork/cover.jpg`
  - `https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/artwork/cover.png`

在任何播客 App 里「通过 URL 添加节目 / 添加播客」，粘贴上面的 RSS 地址即可订阅。

## 目录结构

```
feed.xml                  播客 RSS（新增单集就是改它）
artwork/cover.jpg         节目封面（RSS 里引用这张，3000×3000、72 dpi、RGB、无透明通道）
artwork/cover.png         同一张封面的 PNG 原图（3000×3000）
audio-src/                最近一期用于上传 Release 的 MP3 副本（不放 git，见 .gitignore）
```

音频不提交进 git，全部挂在 Releases 里：
`https://github.com/Bin9506/ai-night-flight/releases`

## 以后怎么加下一期（三步）

1. **把新一期 MP3 传成新的 Release 附件**
   打开仓库 → Releases → Draft a new release →
   Tag 写 `ep002-YYYY-MM-DD`（集数 + 日期）→ 标题写「第 2 期 · 标题」→ 把 mp3 拖进附件区（文件名只用英文字母、数字、短横线，比如 `ai-night-flight-ep002-2027-01-01.mp3`）→ Publish release。
   发布后记下两样东西：附件下载地址 `https://github.com/Bin9506/ai-night-flight/releases/download/ep002-YYYY-MM-DD/文件名.mp3`，和文件**准确的字节数**（`stat -c %s 文件名.mp3`）。
   （命令行等价：`gh release create ep002-YYYY-MM-DD --repo Bin9506/ai-night-flight --title "第 2 期 · 标题" --notes "本期梗概" 文件.mp3`）

2. **在 `feed.xml` 的 `<channel>` 里、第 1 期 `<item>` 的上面，加一个新的 `<item>`**
   照着这个模板填：

   ```xml
   <item>
     <title>第 2 期 · 这一期的标题</title>
     <description><![CDATA[<p>本期梗概……</p>]]></description>
     <enclosure url="https://github.com/Bin9506/ai-night-flight/releases/download/ep002-YYYY-MM-DD/ai-night-flight-ep002-YYYY-MM-DD.mp3" length="音频准确字节数" type="audio/mpeg" />
     <guid isPermaLink="false">ai-night-flight-ep002-YYYY-MM-DD</guid>
     <pubDate>Fri, 01 Jan 2027 08:00:00 +0800</pubDate>
     <itunes:title>第 2 期 · 这一期的标题</itunes:title>
     <itunes:episode>2</itunes:episode>
     <itunes:season>1</itunes:season>
     <itunes:episodeType>full</itunes:episodeType>
     <itunes:duration>时长（秒）</itunes:duration>
     <itunes:explicit>false</itunes:explicit>
     <itunes:image href="https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/artwork/cover.jpg" />
     <link>https://github.com/Bin9506/ai-night-flight</link>
   </item>
   ```

   **每次要改的 5 个地方**：
   - `guid`：全站唯一、永不改（推荐 `ai-night-flight-ep002-2027-01-01` 这种「集数+日期」）
   - `pubDate`：RFC 2822 格式，带星期几和时区，例如 `Fri, 01 Jan 2027 08:00:00 +0800`
   - `itunes:episode`：集数编号（1 递增）
   - `length`：MP3 的准确字节数；填错会被 Apple 校验打回
   - `itunes:duration`：时长，秒数（如 `893`）或 `14:53` 都行
   - 顺手把 `<lastBuildDate>` 也改成当前北京时间。

3. **提交并推送，然后核对**

   ```bash
   git add feed.xml && git commit -m "ep002: 第 2 期" && git push
   curl -s https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/feed.xml | python3 -c "import sys, xml.etree.ElementTree as ET; ET.parse(sys.stdin); print('XML OK')"
   curl -I -L -r 0-1 "新一期 enclosure 的 URL"   # 看 206 + content-type: audio/mpeg
   ```

   推送后一般几分钟内 Apple Podcasts / 小宇宙会自动从 RSS 拉到新一期，不用重新提交。

## 怎么让别人搜到

RSS 建好后，**别人还不能在 Apple 播客或小宇宙里搜到**——要本人（我或老大）去两个平台各提交一次 RSS。以下是两步，均需用**本人账号**登录，我（AI）不会登录他的账号。

### 1. Apple Podcasts（Apple 播客）提交

入口：<https://podcastsconnect.apple.com>（需用**他自己的 Apple ID** 登录；首次使用要同意协议，可能要求补全付款/姓名信息用于账户启用）。

要点：
1. 登录后点左上/顶部 **「+」→ New Show / 新节目 → 「Add a show with an RSS feed」/「添加有 RSS Feed 的节目」**。
2. 粘贴 RSS：`https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/feed.xml`（也可用直通链接一步带入：`https://podcastsconnect.apple.com/my-podcasts/new-feed?submitfeed=https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/feed.xml`）。
3. 系统会自动从 RSS 读出节目信息（RSS 里的元数据会覆盖你在 Connect 里手填的内容）：
   - **节目名**：AI 夜航
   - **语言**：简体中文（zh-cn）
   - **分类**：News（新闻）
   - **Explicit / 儿童不宜**：否（false）
   - **封面**：RSS 里已指向 `artwork/cover.jpg`（3000×3000 方图、JPG、RGB、无透明通道，满足 Apple 1400–3000 px 要求），无需再传
4. 「节目信息」页核对无误 → 填「内容版权」（是否有第三方版权音乐/素材，本节目为原创口播，选无第三方素材即可）→ 填**联系人信息**（邮箱、姓名，Apple 出问题时联系用）→「供应情况」里选国家/地区（默认全部；只想中文区也可只选中国等）、勾选「分发此节目」（同意进入 Apple 播客目录，别人才能搜到）、公开时间选「发布后立即」。
5. 点「存储」→ 回节目页点**「发布 / Submit for Review」**。系统会先做 RSS 技术校验（几分钟内出结果），通过后进入人工审核。
6. **审核时长**：官方没有承诺固定时效，一般 **1–3 个工作日**（Apple 自己说可能更久，也见过 24 小时内通过）。通过后会发确认邮件，附上节目在 Apple 播客的链接；之后在 Apple 播客里搜「AI 夜航」就能搜到。状态可在 Connect 里看。

### 2. 小宇宙 提交（creator center）

入口：<https://podcaster.xiaoyuzhoufm.com>（用手机号登录小宇宙账号；主播后台部分功能要**实名认证**：手持身份证照片 + 姓名 + 身份证号）。

要点：
1. 登录主播后台 → 按页面提示**「导入已有节目 / 通过 RSS 创建播客」**，粘贴 RSS：`https://raw.githubusercontent.com/Bin9506/ai-night-flight/main/feed.xml`。
2. 等待小宇宙抓取，会读出节目名、简介、封面和现有单集。确认抓到的单集是第 1 期、时长 14:53。
3. **验证所有权**：小宇宙会给「RSS 里登记的邮箱」发验证码（**目前 feed.xml 里没有写 owner 邮箱，因为不想把他的个人邮箱公开在公网 XML 里**）。没有邮箱时可走「上传主播后台/节目后台截图」方式验证；或以后在 `feed.xml` 的 `<channel>` 里加 `<itunes:owner><itunes:name>小航</itunes:name><itunes:email>他的邮箱</itunes:email></itunes:owner>` 再验证。
4. 提交后等审核（通常 1–2 天，也有当天通过）。通过后在小宇宙里搜「AI 夜航」即可找到；之后 RSS 更新会自动同步单集。

> 备注：小宇宙对「纯 RSS 搬运、简介太短、只有 1 期」的节目审核有时偏严，简介和单集转折写足会更容易过。两个平台都提交后，别人就能直接搜到；把 RSS 链接发给朋友也能在任何播客 App 里直接订阅。

## 已验证的技术要求（对照 Apple 规范）

- RSS 2.0 + `<?xml version="1.0" encoding="UTF-8"?>` 声明，`xmlns:itunes` 与 `xmlns:atom` 命名空间完整
- `<channel>`：`title` / `description` / `language=zh-cn` / `itunes:author` / `itunes:category text="News"` / `itunes:explicit=false` / `itunes:image` / `image` / `copyright` / `link` / `atom:link self`
- `<item>`：`title` / `description`（CDATA）/ `enclosure`（url + length + type="audio/mpeg"）/ `guid isPermaLink="false"` / `pubDate`（RFC 2822，`+0800`）/ `itunes:duration` / `itunes:episode` / `itunes:season` / `itunes:episodeType` / `itunes:explicit` / `itunes:image`
- 字体编码：UTF-8，正文用中文引号「」，没有 `&rsquo;` 之类的 HTML 命名实体；`&` 已转义为 `&amp;`
- 封面：3000×3000 正方形、JPG/PNG、RGB、无 alpha、72 dpi（RSS 用 `cover.jpg`，456 KB；`cover.png` 为原图）
- 音频：MP3，893 秒，7,145,132 字节，`length` 与文件一致
- 托管：音频在 GitHub Releases，支持 HEAD 与 Range（206 partial content）
