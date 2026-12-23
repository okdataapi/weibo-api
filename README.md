# 微博数据接口（Weibo API）：微博搜索、评论、用户、热搜

**微博数据 API · 微博搜索 · 微博评论采集 · 微博用户主页 · 微博热搜榜。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-weibo-api) 的微博接口示例：26 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新 key 自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-weibo-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-weibo-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-weibo-api)

## 接口清单

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [微博搜索](https://okdata.online/zh/apis/weibo/posts/search/?src=gh-weibo-api) | 按关键词搜微博，可按实时或热门，带转发、评论和点赞。 | $0.0025 / 次 | `GET /v1/weibo/search/posts` |
| [微博热搜](https://okdata.online/zh/apis/weibo/trends/list/?src=gh-weibo-api) | 微博热搜榜，带排名和热度。 | $0.0025 / 次 | `GET /v1/weibo/list/trends` |
| [微博账号信息](https://okdata.online/zh/apis/weibo/users/get/?src=gh-weibo-api) | 账号的粉丝数、微博数、认证和简介。 | $0.0025 / 次 | `GET /v1/weibo/get/user` |
| [微博详情](https://okdata.online/zh/apis/weibo/posts/get/?src=gh-weibo-api) | 按 ID 或链接取一条微博：全文（长微博也是全文）、作者、点赞、评论、转发、阅读数（视频微博是播放数）、图片、话题和 IP 属地。 | $0.0025 / 次 | `GET /v1/weibo/get/post` |
| [微博评论](https://okdata.online/zh/apis/weibo/posts/comments/list/?src=gh-weibo-api) | 按 ID 或链接取微博评论，按热度排：内容、评论者、点赞、回复数、发布时间和 IP 属地。 | $0.0025 / 次 | `GET /v1/weibo/list/post_comments` |
| [微博评论回复](https://okdata.online/zh/apis/weibo/comments/replies/list/?src=gh-weibo-api) | 按评论 ID 取它下面的回复：内容、回复者、点赞、回复的是哪一条（parent_id）、发布时间和 IP 属地。 | $0.0025 / 次 | `GET /v1/weibo/list/comment_replies` |
| [微博用户微博](https://okdata.online/zh/apis/weibo/users/posts/list/?src=gh-weibo-api) | 按用户 ID 取账号主页上的微博（原创和转发），从新到旧：正文（长微博在这里是截短的，ext.text_truncated 标明）、点赞、评论、转发、视频播放数、图片和话题。 | $0.0025 / 次 | `GET /v1/weibo/list/user_posts` |
| [微博用户搜索](https://okdata.online/zh/apis/weibo/users/search/?src=gh-weibo-api) | 按关键词搜微博账号：用户 ID、昵称、头像和主页链接。 | $0.0025 / 次 | `GET /v1/weibo/search/users` |
| [微博用户视频](https://okdata.online/zh/apis/weibo/users/videos/list/?src=gh-weibo-api) | 按用户 ID 取账号的视频，从新到旧：微博 ID 和正文（截短）、播放数、时长和封面。不给发布时间；weibo.posts.get 有发布时间和其他数据。 | $0.0025 / 次 | `GET /v1/weibo/users/videos/list` |
| [微博视频转文字](https://okdata.online/zh/apis/weibo/videos/transcript/get/?src=gh-weibo-api) | 按微博 ID 或链接取微博里的视频里说的话：全文和带时间的分段，由语音识别从视频声音转写。支持 30 分钟以内的视频，更长的会被拒绝。同一个视频再次查询直接返回已转好的文字。 | $0.06 / 次 | `GET /v1/weibo/videos/transcript/get` |
| [微博话题搜索](https://okdata.online/zh/apis/weibo/topics/search/?src=gh-weibo-api) | 按关键词搜微博 #话题#，每页约 20 个：话题名、链接、部分话题的导语、阅读量和讨论量，带封面图。 | $0.0025 / 次 | `GET /v1/weibo/search/topics` |
| [微博转发列表](https://okdata.online/zh/apis/weibo/posts/reposts/list/?src=gh-weibo-api) | 按 ID 或链接取一条微博的转发，从新到旧，每页约 20 条：转发时写的话、转发者、点赞、评论、二次转发数、时间和 IP 属地。 | $0.0025 / 次 | `GET /v1/weibo/list/post_reposts` |
| [微博按时间段搜索](https://okdata.online/zh/apis/weibo/posts/timerange/search/?src=gh-weibo-api) | 按关键词搜某两天之间（北京时间）发的微博，从新到旧，每页约 10 条：正文、作者、所转发的原微博、图片和精确到分钟的发布时间。可以查到实时搜索翻不到的较早内容。 | $0.0025 / 次 | `GET /v1/weibo/search/post_timerange` |
| [微博视频/图片文件地址](https://okdata.online/zh/apis/weibo/posts/media/get/?src=gh-weibo-api) | 按微博 ID 或链接取微博里视频和图片的下载地址：视频的各个清晰度（最高 4K，含大小和码率），以及每张图片的原图。微博的视频服务器要求带 https://weibo.com/ 作为 Referer（见 referer 字段）。链接会过期，多数几小时内失效，请拿到后尽快下载。 | $0.0025 / 次 | `GET /v1/weibo/get/post_media` |
| [微博分类热榜](https://okdata.online/zh/apis/weibo/hotspots/list/?src=gh-weibo-api) | 微博分类热榜之一，约 50 条，带热度：文娱榜、生活榜或社会榜。综合热搜见 weibo.trends.list。 | $0.0025 / 次 | `GET /v1/weibo/hotspots/list` |
| [微博智搜回答](https://okdata.online/zh/apis/weibo/ai_answers/get/?src=gh-weibo-api) | 微博智搜对一个问题或关键词的回答：基于近期微博写成的回答正文（ai_overview），以及它引用的微博（organic，带链接）。回答由微博生成，需要一些时间；尚未写完的回答会较短。 | $0.0025 / 次 | `GET /v1/weibo/ai_answers/get` |
| [微博账号内搜索](https://okdata.online/zh/apis/weibo/users/posts/search/?src=gh-weibo-api) | 按用户 ID 在一个微博账号自己发的微博里按关键词搜，和主页上的搜索框一样：正文、发布时间、点赞、评论、转发、图片和发布设备。长微博是截短的（ext.text_truncated 标明），全文用 weibo.get.post 取。 | $0.0025 / 次 | `GET /v1/weibo/search/user_posts` |
| [微博热门榜](https://okdata.online/zh/apis/weibo/posts/trending/?src=gh-weibo-api) | 微博热门榜（热门微博）：小时榜（默认）、昨日榜、前日榜、周榜，或男性榜、女性榜，按榜单顺序每页 20 条，最多 100 条：正文、作者、发布时间、点赞、评论、转发和图片。长微博是截短的（ext.text_truncated 标明）。热搜词见 weibo.list.trends。 | $0.0025 / 次 | `GET /v1/weibo/trending/posts` |
| [微博用户文章](https://okdata.online/zh/apis/weibo/users/articles/list/?src=gh-weibo-api) | 按用户 ID 取一个账号最近发的微博文章（头条文章），约 10 篇：每篇分享文章的那条微博，带正文、发布时间、点赞、评论和转发；ext 里是文章标题、链接和封面。 | $0.0025 / 次 | `GET /v1/weibo/list/user_articles` |
| [微博用户的视频合集](https://okdata.online/zh/apis/weibo/users/collections/list/?src=gh-weibo-api) | 按 UID 取微博用户建的视频合集：合集 ID、名称和视频数；ext.paid 标出付费合集。合集里的视频用 weibo.list.collection_videos。 | $0.0025 / 次 | `GET /v1/weibo/list/user_collections` |
| [微博合集里的视频（视频合集）](https://okdata.online/zh/apis/weibo/collections/videos/list/?src=gh-weibo-api) | 按合集 ID（weibo.list.user_collections 返回的）取微博视频合集里的视频，每页约 20 条：正文、链接、作者、点赞数、评论数、转发数、播放数（有的话）和发布时间。 | $0.0025 / 次 | `GET /v1/weibo/list/collection_videos` |
| [微博首页推荐（首页推荐）](https://okdata.online/zh/apis/weibo/home/posts/list/?src=gh-weibo-api) | 微博首页推荐给未登录访客的内容，每页约 10 条：正文、链接、作者、点赞数、评论数、转发数、图片和发布时间。内容由微博挑选，用 cursor 继续取；热门微博榜用 weibo.trending.posts。 | $0.0025 / 次 | `GET /v1/weibo/list/home_posts` |
| [微博精选视频](https://okdata.online/zh/apis/weibo/videos/featured/list/?src=gh-weibo-api) | 微博视频频道当前的「视频精选」，约 10 条，按微博给的顺序：正文、链接、作者、点赞数、播放数、时长和封面。这里微博常常不给发布时间。 | $0.0025 / 次 | `GET /v1/weibo/list/featured_videos` |
| [微博相似搜索词（相关搜索）](https://okdata.online/zh/apis/weibo/keywords/related/?src=gh-weibo-api) | 按关键词取微博推荐的相似搜索词，最多约 50 个，按微博给的顺序，每个带排名和微博给它的分值（ext.score）。 | $0.0025 / 次 | `GET /v1/weibo/related/keywords` |
| [微博图片搜索（图片搜索）](https://okdata.online/zh/apis/weibo/images/search/?src=gh-weibo-api) | 按关键词搜微博帖子里的图片，每页约 20 张，按微博的排序：原图、缩略图、所在帖子，标题是帖子第一行；ext 里有帖子 ID、作者昵称和 UID，以及发布时间。 | $0.0025 / 次 | `GET /v1/weibo/search/images` |
| [微博用户相册](https://okdata.online/zh/apis/weibo/users/photos/list/?src=gh-weibo-api) | 按 UID 取微博用户相册里的图片，每页约 20 张，按相册顺序：原图和所在帖子（ext.post_id）。 | $0.0025 / 次 | `GET /v1/weibo/list/user_photos` |

## 快速开始

1. 在 [okdata 控制台](https://okdata.online/zh/signup/?src=gh-weibo-api) 用邮箱注册，拿到 `okd_` 开头的 Key。
2. 调一次接口：

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/weibo/search/posts" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=新品发布'
```

Python 版在 [examples/quickstart.py](examples/quickstart.py)（只用标准库，会顺带演示翻页）：`python3 examples/quickstart.py`。

返回统一的结构：列表在 `data.items`，下一页用 `page.next_cursor` 传回 `cursor`，这次扣了多少钱在 `meta.billing.amount`，平台不提供的字段为 null 并在 `meta.unavailable` 里写明原因。

热搜榜不用翻页，一条命令取 50 条：

```bash
curl -G "https://api.okdata.online/v1/weibo/trends/list" \
  -H "Authorization: Bearer $OKDATA_API_KEY"
```

### 真实输出（2026-11-22 实跑）

上面这条命令当天取回 50 个上榜话题，前三条是：

```console
1  主播私闯果园带货糟蹋一千多斤苹果  2,516,054
2  女博士卧底当主播称至今心理阴影      998,475
3  温差待消弭信心不可失              798,218
花费 $0.002
```

完整响应在 [examples/weibo.trends.list.json](examples/weibo.trends.list.json)（50 条，含每条的 `rank`、`name`、`heat` 和微博搜索链接）。热搜会变，榜单以你调用时为准。

## 让 AI 直接用（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

接好以后直接用中文说需求，比如「微博搜索：新品发布」。AI 会先用免费的 `find`、`describe` 找接口和看价格，再用 `call` 取数据。

## 常见问题

**要登录平台账号吗？** 不用。数据是公开内容，okdata 在服务端获取，你的账号完全不参与。

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新 key 自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-weibo-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-weibo-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-weibo-api

## English

Examples for the okdata Weibo API: 26 live endpoints behind one API key, pay per call from $0.0025, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-weibo-api, docs at https://okdata.online/apis/?src=gh-weibo-api, MCP at https://okdata.online/mcp/?src=gh-weibo-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
