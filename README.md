# 微博数据接口（Weibo API）：微博搜索、评论、用户、热搜

**微博数据 API · 微博搜索 · 微博评论采集 · 微博用户主页 · 微博热搜榜。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-weibo-api) 的微博接口示例：58 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新注册的账户一般自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-weibo-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-weibo-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-weibo-api)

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
| [微博视频转文字](https://okdata.online/zh/apis/weibo/videos/transcript/get/?src=gh-weibo-api) | 按微博 ID 或链接取微博里的视频所说的话：全文和带时间的分段，来自微博为视频生成的字幕，保持原来的语言；没有字幕的视频由语音识别从声音转写（支持 30 分钟以内的视频）。字幕是自动生成的，可能有错字。同一个视频再次查询直接返回已转好的文字。 | $0.06 / 次 | `GET /v1/weibo/videos/transcript/get` |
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
| [微博视频搜索](https://okdata.online/zh/apis/weibo/videos/search/?src=gh-weibo-api) | 按关键词搜带视频的微博，每页 10 条：默认看热门，也可以看全部。每条带微博 ID、链接、正文、发布时间、作者昵称和头像，以及点赞、评论和转发数；ext 里有发布来源。 | $0.0025 / 次 | `GET /v1/weibo/search/videos` |
| [微博视频频道](https://okdata.online/zh/apis/weibo/videos/channels/list/?src=gh-weibo-api) | 微博视频站的频道，一次返回 17 个（美食、游戏、音乐、体育……），每个后面跟着它的子频道，共 95 条：ID（作为 id 传给 weibo.list.channel_videos）、名称（label）、分组（频道或子频道），子频道还带所属频道的名称（parent）。 | $0.007 / 次 | `GET /v1/weibo/list/video_channels` |
| [微博视频频道的视频](https://okdata.online/zh/apis/weibo/channels/videos/list/?src=gh-weibo-api) | 按 weibo.list.video_channels 返回的 ID 取微博视频站某个频道或子频道的视频：最热（频道的默认，每页约 12 条）或最新（每页最多 20 条；子频道只有最新）。每条有链接、正文（有的话）、发布时间、作者昵称和头像、播放数（metrics.views，超过 1 万时微博给的是约数，原文在 ext.views_label）、时长和封面。不含作者 UID、点赞、评论、转发和视频文件：把 id 传给 weibo.get.post 取互动数，传给 weibo.get.post_media 取视频文件。一页不满 20 条不代表到底。 | $0.0025 / 次 | `GET /v1/weibo/list/channel_videos` |
| [微博用户的音频](https://okdata.online/zh/apis/weibo/users/audios/list/?src=gh-weibo-api) | 按 UID 取微博账号发的音频（播客和其他有声内容），从新到旧，每页最多 20 条：节目标题（title）、微博正文、发布时间、点赞、评论、转发和播放数（metrics.views）；ext 里有 MP3 链接（audio_url，约 1 小时内有效，过期再调一次拿新的）、时长、封面、微博生成的 AI 摘要和章节（含起止秒数，有的话）以及所属节目名（series）。长微博是截短的（ext.text_truncated 标明），全文用 weibo.get.post 取。没有音频的账号返回空列表。一页不满 20 条不代表到底。 | $0.0025 / 次 | `GET /v1/weibo/list/user_audios` |
| [微博账号的超话](https://okdata.online/zh/apis/weibo/users/super_topic/get/?src=gh-weibo-api) | 按 UID 取关于某个微博账号的超话（粉丝社区），不是这个账号关注的超话：超话 ID、名称、主页链接、简介、图标和粉丝数（metrics.members，微博给的是约数，原文在 ext.members_label）；ext 里有最多 2 条精华微博和约 7 条热门微博，含正文、作者、发布时间、点赞、评论和转发。粉丝只给人数，不列出名单。没有超话的账号返回未找到（not_found）。 | $0.0025 / 次 | `GET /v1/weibo/get/user_super_topic` |
| [微博正在直播的直播间](https://okdata.online/zh/apis/weibo/live/rooms/list/?src=gh-weibo-api) | 微博此刻推荐的直播间，约 50 个，从新到旧一次返回：是微博自己挑的，不是所有正在播的直播间。每个有直播间 ID（作为 id 传给 weibo.get.live_room 取标题、观看量和直播流地址）、链接、封面以及主播昵称和 UID。 | $0.06 / 次 | `GET /v1/weibo/list/live_rooms` |
| [微博直播间](https://okdata.online/zh/apis/weibo/live/rooms/get/?src=gh-weibo-api) | 按直播间 ID（weibo.list.live_rooms 返回的）或链接取一个微博直播间：标题、封面、是否在播（status；微博自己的状态 scheduled 未开始、live 直播中、ended 已结束在 ext.state）、开播和结束时间（未开始的给预告时间，在 ext.scheduled_at）、开播以来的累计观看量（metrics.total_viewers，不是此刻在看的人数）、点赞数，以及主播昵称、UID、头像、粉丝数和是否认证；ext 里有评论数、转发数、发这场直播的微博、画面尺寸，直播中有直播流地址（FLV 和 HLS），结束后主播保留了回放时有回放地址（HLS）。 | $0.035 / 次 | `GET /v1/weibo/get/live_room` |
| [微博头条文章](https://okdata.online/zh/apis/weibo/articles/get/?src=gh-weibo-api) | 按 22 位文章 ID（2309 开头）或链接取一篇微博头条文章，比如 weibo.list.user_articles 结果里的 ext.article_url：标题、全文（HTML 在 ext.html）、图片（封面在前）、阅读数（metrics.views，超过 10 万时微博给的是约数，原文在 ext.views_label）、发布时间，以及发文账号的昵称、UID、头像、粉丝数和是否认证；ext 里有文中的链接和发这篇文章的那条微博（post_id 和 post_url：点赞、评论、转发属于那条微博，用 weibo.get.post 取）。仅粉丝可见或付费的文章，正文停在未登录读者看到的地方（ext.text_truncated 标明，ext.followers_only 或 ext.paid 说明原因）。 | $0.035 / 次 | `GET /v1/weibo/get/article` |
| [微博今日热搜](https://okdata.online/zh/apis/weibo/trends/today/list/?src=gh-weibo-api) | 微博「今日热搜」页上的 50 条热搜，已经下榜的也在内，按页面的顺序：排名、热搜词、热度和搜索链接；ext 里有上榜时间（listed_at）、微博的标签（如「热」，有的话），话题类热搜还有带 # 的搜索写法（query）。排名和热度是这张页面上的，不是此刻热搜榜上的；此刻的热搜榜见 weibo.list.trends。一天刚开始时有些条目还是前一天的，看 listed_at。 | $0.0025 / 次 | `GET /v1/weibo/list/today_trends` |
| [微博单条热搜记录](https://okdata.online/zh/apis/weibo/trends/get/?src=gh-weibo-api) | 按热搜词的原文取一条微博热搜的记录（weibo.list.trends 或 weibo.list.today_trends 结果里的 name 可以直接用），都在 ext 里：现在是否在榜和榜上名次、最高名次、上榜和下榜时间、在榜分钟数（中途掉榜不计）、热度（在榜时是此刻榜上的数，不在榜时是走势最后一格的）、微博的热搜指数和搜索、讨论、传播三项热度，以及从上榜前后起最多 24 格的走势（history，每格带名次、热度和三项热度；名次大于 50 说明那时还没进榜）。还没进榜、正在上升的词有 is_rising 和 rising_rank。早几天的词没有走势。不含阅读量和讨论量。最近 30 天没上过热搜总榜、或只上过分类榜的词，返回未找到。 | $0.035 / 次 | `GET /v1/weibo/get/trend` |
| [微博每日热搜简报](https://okdata.online/zh/apis/weibo/trends/briefs/list/?src=gh-weibo-api) | 微博每天的热搜简报：约 20 件事，按简报的顺序，每件带标题、微博 AI 写的摘要（description）和搜索链接；ext 里有在简报中的位次、分类、微博标的热度说明（highlights，如「TOP1热搜×5」「热搜霸榜16小时」）、这件事背后的热搜词（related_queries）、摘要引用的微博（citations：微博 ID 和作者昵称；按 ID 取一条微博见 weibo.get.post）、配图及各自出自哪条微博（images），以及摘要的更新时间。有的事件没有热度说明或热搜词。不含阅读量和讨论量。 | $0.0025 / 次 | `GET /v1/weibo/list/trend_briefs` |
| [微博话题数据](https://okdata.online/zh/apis/weibo/topics/get/?src=gh-weibo-api) | 按话题名或搜索链接取一个微博 #话题# 的数据：话题名、导语（有的话）、链接，以及从有这个话题起的阅读量和讨论量（metrics.views、metrics.posts）。ext 里有分类、封面、总互动量、原创微博数和原创作者数；最近 24 小时和最近 30 天的阅读、讨论、互动和原创微博数（一些是微博给的约数：旁边的 _label 字段保留微博的原文，如「2608.8万」）；实时热度（0～10，按最近 3 小时算）和星级（0～5）；发过这个话题的媒体数；主持人（UID、昵称、主页链接和主持起始日，有的话）；现在所在的榜单和名次（current_ranks）；最近 30 天每个榜单一条的上榜记录（最高名次、上榜和下榜时间、在榜分钟数）；以及微博给的各项热度评分（满分 10）。不存在的话题返回未找到。 | $0.035 / 次 | `GET /v1/weibo/get/topic` |
| [微博话题走势](https://okdata.online/zh/apis/weibo/topics/history/?src=gh-weibo-api) | 一个微博 #话题# 的走势，逐格给出：每格新增的阅读（views）、互动（engagements）和原创微博数（notes），每格新增的讨论量在 ext.discussions。period 为 24h（默认）时是 24 个小时格，1h 是 6 个 10 分钟格，7d 和 30d 每天一格。最后一格通常还没走完（ext.latest_partial 为 true），做累计或对比时去掉它。这段时间没有阅读和发博、或不存在的话题，返回未找到。 | $0.06 / 次 | `GET /v1/weibo/history/topic` |
| [微博关键词声量](https://okdata.online/zh/apis/weibo/keywords/metrics/?src=gh-weibo-api) | 一个词在微博上的声量，按提到它的微博算：最近 30 天的阅读量和讨论量（metrics.views、metrics.posts）；ext 里有最近 24 小时和最近 30 天的阅读、讨论、互动、原创微博数和视频播放量（一些是微博给的约数：旁边的 _label 字段保留微博的原文，如「5.3亿」）、提到它的媒体数，有的话还有现在所在的榜单、最近 30 天的上榜记录和微博的热度评分。词按微博的写法给出（英文为小写）。微博只为品牌、人物、产品和常见行业词记这些数，其他词返回未找到。 | $0.035 / 次 | `GET /v1/weibo/metrics/keyword` |
| [微博关键词走势](https://okdata.online/zh/apis/weibo/keywords/history/?src=gh-weibo-api) | 一个词在微博上的走势，按提到它的微博逐格给出：每格新增的阅读（views）、互动（engagements）和原创微博数（notes），每格新增的讨论量和视频播放量在 ext.discussions 和 ext.video_views。period 为 24h（默认）时是 24 个小时格，1h 是 6 个 10 分钟格，7d 和 30d 每天一格。最后一格通常还没走完（ext.latest_partial 为 true），做累计或对比时去掉它。微博只为品牌、人物、产品和常见行业词记这些数，其他词返回未找到。 | $0.06 / 次 | `GET /v1/weibo/history/keyword` |
| [微博智搜指数](https://okdata.online/zh/apis/weibo/ai_search/index/history/?src=gh-weibo-api) | 按全名取一位公众人物在微博的智搜指数：约 30 个按天的点（search_index），到北京时间昨天为止；ext 里有最近一小时的指数、上周平均（带微博给的约数原文，如「1580万」）、最近一天逐小时的 24 个点（hourly）、微博给的排名说明（有的话），以及此人的微博 UID 和昵称。微博只给影视明星、歌手、运动员等公众人物算这个指数，其他人返回未找到。指数是微博按搜索热度算的分，不是次数。 | $0.012 / 次 | `GET /v1/weibo/history/ai_search_index` |
| [微博智搜相关问题](https://okdata.online/zh/apis/weibo/questions/related/?src=gh-weibo-api) | 微博智搜对一个词或一句话给出的相关追问，通常 3 个，按微博的顺序，每个带搜索链接（ext.url）。问题跟着近期的微博变，同一个词过段时间可能不同。微博没法据此生成问题的内容，返回空列表。智搜的回答本身见 weibo.ai_answers.get。 | $0.0025 / 次 | `GET /v1/weibo/related/questions` |
| [微博某一时刻的热搜榜](https://okdata.online/zh/apis/weibo/trends/snapshot/list/?src=gh-weibo-api) | 微博热搜榜在最近 30 天内某一时刻的样子，可选热搜总榜或分类榜：50 条热搜，带排名、热度和搜索链接。榜单每 2 分钟记录一次，返回所问时刻之前最近的一次记录（ext.recorded_at）；ext 里还有微博的标签（如「新」「爆」）和话题类热搜带 # 的搜索写法（query）。记录从北京时间 2026-12-24 20:14 开始（分类榜从 2026-12-25 00:50 开始），保留 30 天。没有记录的时刻返回空列表。此刻的热搜榜见 weibo.list.trends。 | $0.0025 / 次 | `GET /v1/weibo/list/trend_snapshot` |
| [微博每日热搜全榜](https://okdata.online/zh/apis/weibo/trends/history/?src=gh-weibo-api) | 微博热搜榜最近 30 天内某一天上过榜的所有热搜（默认今天到目前为止），每页 50 条，完整一天约 500 条，按峰值热度排（也可按在榜时长或首次上榜时间）：每条带峰值热度和搜索链接；ext 里有达到峰值的时间、最高排名、首次和最后在榜时间、在榜分钟数、微博的标签、当天热搜总数（day_total）和记录缺失的分钟数（missing_minutes）。可选热搜总榜或分类榜。记录从北京时间 2026-12-24 20:14 开始（分类榜从 2026-12-25 00:50 开始），保留 30 天。 | $0.0035 / 次 | `GET /v1/weibo/history/trends` |
| [微博分类话题榜](https://okdata.online/zh/apis/weibo/topics/ranking/list/?src=gh-weibo-api) | 微博某个分类的热门 #话题#，按微博的顺序，每页最多 50 个，共 40 到 110 个：每个话题的名称、搜索链接，以及从有这个话题起的阅读量和讨论量（metrics.views、metrics.posts）；ext 里有位次、分类、封面和微博给的约数原文（views_label、posts_label）。顺序看的是近期活跃度而不是总阅读量，几分钟内就会变，所以一页可能不到 50 个。单个话题的数据用话题名调 weibo.get.topic。 | $0.06 / 次 | `GET /v1/weibo/list/topic_ranking` |
| [微博超话搜索](https://okdata.online/zh/apis/weibo/super_topics/search/?src=gh-weibo-api) | 按名称搜微博超话（粉丝社区），每页约 20 个，名称完全一致的排前面，最多约 1000 个：每个带 ID、名称、超话主页链接、简介、图标和成员数（metrics.members；ext.members_label 是微博给的约数原文）。某个账号的超话见 weibo.get.user_super_topic。 | $0.0025 / 次 | `GET /v1/weibo/search/super_topics` |
| [微博分类超话榜](https://okdata.online/zh/apis/weibo/super_topics/ranking/list/?src=gh-weibo-api) | 微博某个分类下的所有超话，按微博的顺序（超话榜），每页 20 个；游戏、动漫这样的大分类有 2 万多个：每个带位次（ext.rank）、ID、名称、超话主页链接、简介、图标和成员数（1 万以上微博给的是约数，ext.members_label 是原文）。 | $0.06 / 次 | `GET /v1/weibo/list/super_topic_ranking` |
| [微博相关账号推荐](https://okdata.online/zh/apis/weibo/users/related/?src=gh-weibo-api) | 微博在某个账号主页旁推荐的账号，最多 32 个（关注这个账号的人也关注的），按微博的顺序：每个账号的 UID、公开昵称和主页链接，以及微博写的推荐理由（ext.reason）。不含这些账号的其他信息；单个账号详情见 weibo.get.user。有的账号没有推荐，返回空列表。 | $0.06 / 次 | `GET /v1/weibo/related/users` |
| [微博博主影响力榜](https://okdata.online/zh/apis/weibo/influencers/ranking/list/?src=gh-weibo-api) | 微博官方博主影响力榜某个领域的榜单，每页 20 人，一般共 200 人，默认最新一周，也可以是最新一个月或更早的周、月：每人的 UID、公开昵称和主页链接，ext 里有排名、上期排名、名次变化、影响力分（满分 100）及传播、内容、活跃三项分（spread_score、content_score、activity_score）、领域和周期。只给个人认证博主排名，不含企业和媒体；一周从周一算起、下周三出榜，微博保留最近 4 周和最近 1 个月。音频榜（音频）100 人一页，没有三项分。查某人在哪个领域：weibo.search.influencers。 | $0.06 / 次 | `GET /v1/weibo/list/influencer_ranking` |
| [微博影响力榜博主搜索](https://okdata.online/zh/apis/weibo/influencers/search/?src=gh-weibo-api) | 按昵称在微博官方博主影响力榜里找人，一次返回全部：每人的 UID、公开昵称、主页链接和所在领域（ext.field、ext.field_id；把领域传给 weibo.list.influencer_ranking 看排名和分数）。只收最近一周得分 50 以上的博主；其他账号用 weibo.search.users。 | $0.06 / 次 | `GET /v1/weibo/search/influencers` |
| [微博数据走势](https://okdata.online/zh/apis/weibo/posts/history/?src=gh-weibo-api) | 一条微博的点赞、评论和转发数随时间的变化，从早到晚：ext.points 里是每次记录的时间和数据，最多 200 个点，最后一个是此刻读的；metrics 是最新的数据。微博不给历史数据，这些是从 2026-12-04 起对被查询过的微博保存的记录，最长 180 天。之前没人查过的微博返回未找到，并从这次开始记录：几个小时后再查。by=day 每天只留最后一次记录；超过 200 个点时 ext.has_more 为 true，用 by=day 或 since、until 缩小范围。 | $0.06 / 次 | `GET /v1/weibo/history/post` |
| [微博编辑历史](https://okdata.online/zh/apis/weibo/posts/versions/list/?src=gh-weibo-api) | 一条微博的所有版本，从新到旧，每页 20 个：每个版本的全文、图片、话题、链接和时间，ext 里有版本号、是否当前版本和改动类型（change_type：published 是首发版本，edited 是改了内容，visibility 是只改了可见范围）。没编辑过的微博只有一个版本。 | $0.035 / 次 | `GET /v1/weibo/list/post_versions` |
| [微博地点搜索](https://okdata.online/zh/apis/weibo/places/search/?src=gh-weibo-api) | 按名称搜微博上的地点：店铺、景点、商场、学校、城市和国家，约 20 个：每个带地点 ID、名称、地点页链接、地址、坐标（GCJ-02，国内地图用的坐标系）和封面；ext.is_region 表示国家、省、市或区县。前面加城市名就只搜那里（如「西安 万象城」）。把 ID 传给 weibo.get.place 或 weibo.list.place_posts，地区的 ID 传给 weibo.list.place_ranking。 | $0.06 / 次 | `GET /v1/weibo/search/places` |
| [微博地点人气榜](https://okdata.online/zh/apis/weibo/places/ranking/list/?src=gh-weibo-api) | 微博每天的地点人气榜：一个国家、省、市或区县的景点（默认）、美食或酒店榜，不填地区为全国榜；前 20 名：每个地点的排名、名称和页面链接，ext 里有热度、所在区县、榜单名称和日期，以及本月签到数（微博显示的话）。有自己超话的景点给的是超话 ID（ext.super_topic_id）而不是地点 ID。街道和乡镇大多没有榜单，返回空列表。 | $0.06 / 次 | `GET /v1/weibo/list/place_ranking` |
| [微博地点详情](https://okdata.online/zh/apis/weibo/places/get/?src=gh-weibo-api) | 按地点 ID 或地点页链接取微博上的一个地点：分类、地址、坐标（GCJ-02）、封面和现在是否营业（微博显示的话）；ext 里有营业时间、总微博数和总访客数及微博给的约数原文、刚才在这里发微博的人数（recent_posters）、店铺的人均消费（元）和地区的本月签到数。 | $0.035 / 次 | `GET /v1/weibo/get/place` |
| [微博地点页的微博](https://okdata.online/zh/apis/weibo/places/posts/list/?src=gh-weibo-api) | 微博上某个地点页里的微博，最多 20 条，按最新或最热：正文、图片、时间、点赞、评论和转发数、作者的公开昵称，以及这条微博标注的地点（ext.place、ext.place_id；没有的是微博关联到这个地点的微博）。带关键词时，城市的地点页给出当地人关于这个词说了什么，按最新排。只有第一页是公开的：热门地点隔一段时间再调，按 id 去重。 | $0.06 / 次 | `GET /v1/weibo/list/place_posts` |
| [微博带地点的微博搜索](https://okdata.online/zh/apis/weibo/posts/checkins/search/?src=gh-weibo-api) | 搜带地点标注和图片的微博，按最新排，一次最多 500 条：看一个品牌或活动在哪些地方出现（热门词 500 条大约是一周）。每条带正文（约 140 字截断，看 ext.is_truncated；全文用 weibo.get.post）、最多 9 张图、话题、时间、作者公开昵称和标注的地点（ext.place、ext.place_id）。不含点赞、评论和转发数。 | $0.06 / 次 | `GET /v1/weibo/search/checkin_posts` |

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

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新注册的账户一般自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-weibo-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-weibo-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-weibo-api

## English

Examples for the okdata Weibo API: 58 live endpoints behind one API key, pay per call from $0.0025, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-weibo-api, docs at https://okdata.online/apis/?src=gh-weibo-api, MCP at https://okdata.online/mcp/?src=gh-weibo-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
