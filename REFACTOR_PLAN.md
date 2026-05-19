# openreader-rev 重构方案

> 基于开源项目 [hectorqin/reader](https://github.com/hectorqin/reader) v2.5.4 进行重构
> 技术栈：Kotlin(Spring Boot + Vert.x) + Vue2 → **Go + Vue3**

---

## 目录

1. [原项目深度分析](#一原项目深度分析)
2. [重构目标](#二重构目标)
3. [技术选型](#三技术选型)
4. [项目结构](#四项目结构)
5. [详细实施阶段](#五详细实施阶段)
6. [关键模块设计](#六关键模块设计)
7. [数据存储设计](#七数据存储设计)
8. [SQLite 数据库设计](#八sqlite-数据库设计)
9. [原项目数据迁移](#九原项目数据迁移)
10. [Docker 部署与卷挂载](#十docker-部署与卷挂载)
11. [风险与应对](#十一风险与应对)
12. [API 路由完整清单](#十二api-路由完整清单)

---

## 一、原项目深度分析

### 1.1 技术栈详情

| 层级 | 技术 | 版本 |
|------|------|------|
| 后端框架 | Spring Boot + Vert.x | SB 2.1.6 / Vert.x 3.8.1 |
| 语言 | Kotlin (主) + Java (辅) | Kotlin 1.5.21 / Java 8 |
| HTTP服务 | Vert.x Web (自实现协程封装) | 3.8.1 |
| HTTP客户端 | OkHttp 4.9 / Retrofit 2.6 / Vert.x WebClient | - |
| HTML解析 | Jsoup 1.14 + JsoupXpath 2.5 + JsonPath 2.6 | - |
| JS引擎 | Mozilla Rhino (自定义封装 RhinoScriptEngine) | - |
| 存储 | 纯文件系统JSON (无数据库, 无SQLite) | - |
| 缓存 | ACache (文件缓存, 最大2MB/10000条目) | - |
| 定时任务 | Spring @Scheduled (cron表达式) | - |
| 前端 | Vue 2.6 + Vuex 3.x + Vue Router 3.x + Element UI 2.15 | - |
| 其他前端 | CodeJar 3.5 / PrismJS / SortableJS / localforage / axios | - |
| 部署 | Docker (hectorqin/reader基础镜像) + JRE 11 | - |

### 1.2 数据存储目录结构

```
storage/
├── assets/                          # 静态资源
│   ├── {username}/                  # 用户资源目录
│   │   ├── covers/                  # 本地EPUB封面图片
│   │   ├── background/              # 自定义阅读背景图
│   │   └── book/                    # 上传的本地书籍文件
│   └── reader.css                   # 自定义全局CSS样式
├── cache/                           # 缓存目录
│   ├── {md5}.jpg                    # 封面图片缓存
│   ├── bookInfoCache/               # 书籍信息缓存 (ACache, 2MB/10000条)
│   └── invalidBookSourceCache/      # 失效书源缓存 (5MB)
├── data/                            # 核心数据目录
│   ├── default/                     # 默认用户 (secure=false时)
│   │   ├── bookSource.json          # 书源列表 [BookSource]
│   │   ├── bookshelf.json           # 书架数据 [Book]
│   │   ├── bookGroups.json          # 书籍分组 [BookGroup]
│   │   ├── rssSources.json          # RSS源 [RssSource]
│   │   ├── replaceRules.json        # 替换规则 [ReplaceRule]
│   │   ├── bookmarks.json           # 书签 [Bookmark]
│   │   ├── userConfig.json          # 用户本地配置备份
│   │   ├── webdav/                  # WebDAV同步目录
│   │   │   ├── backup2021-09-15.zip # 备份文件
│   │   │   └── bookProgress/        # 阅读进度
│   │   └── {书名}_{作者}/           # 书籍缓存目录
│   │       ├── {书源md5}.json       # 目录列表缓存
│   │       ├── {书源md5}/           # 章节内容缓存目录
│   │       └── bookSource.json      # 该书籍可用的书源列表
│   ├── {username}/                  # 其他用户数据 (secure=true时)
│   │   └── ...                      # 与default结构相同
│   └── users.json                   # 用户列表 (secure=true时)
├── localStore/                      # 本地书仓 (多用户共享)
│   ├── 斗罗大陆.txt
│   └── ...
└── windowConfig.json                # 桌面客户端窗口配置
```

### 1.3 核心数据模型详解

#### BookSource（书源定义）
```
BookSource {
    bookSourceName   string        // 书源名称
    bookSourceGroup  *string       // 分组
    bookSourceUrl    string        // 书源URL
    bookSourceType   int           // 0=文本 1=音频
    bookUrlPattern   *string       // 详情页URL正则
    customOrder      int           // 手动排序号
    enabled          bool          // 是否启用
    enabledExplore   bool          // 是否启用发现
    concurrentRate   *string       // 并发率 "3/5000"=每5秒最多3请求
    header           *string       // 请求头JSON
    loginUrl         *string       // 登录地址
    loginCheckJs     *string       // 登录检测JS
    lastUpdateTime   int64         // 最后更新时间
    weight           int           // 智能排序权重
    exploreUrl       *string       // 发现URL
    ruleExplore      *ExploreRule  // 发现规则
    searchUrl        *string       // 搜索URL
    ruleSearch       *SearchRule   // 搜索规则
    ruleBookInfo     *BookInfoRule // 书籍信息页规则
    ruleToc          *TocRule      // 目录页规则
    ruleContent      *ContentRule  // 正文页规则
    bookSourceComment *string      // 注释
    respondTime      int64         // 响应时间(毫秒)
}
```

#### Book（书籍信息）
```
Book {
    bookUrl           string    // 详情页URL
    tocUrl            string    // 目录页URL
    origin            string    // 书源URL
    originName        string    // 书源名称
    name              string    // 书名
    author            string    // 作者
    kind              *string   // 分类
    customTag         *string   // 用户自定义分类
    coverUrl          *string   // 封面URL
    customCoverUrl    *string   // 用户自定义封面
    intro             *string   // 简介
    customIntro       *string   // 用户自定义简介
    charset           *string   // 字符集(本地书)
    type              int       // 书籍类型 (0=文本 1=音频)
    group             int       // 分组ID
    latestChapterTitle *string  // 最新章节标题
    latestChapterTime int64     // 最新章节更新时间
    lastCheckTime     int64     // 最后检查更新
    lastCheckCount    int       // 最新发现章节数
    totalChapterNum   int       // 总章节数
    durChapterTitle   *string   // 当前阅读章节
    durChapterIndex   int       // 当前章节索引
    durChapterPos     int       // 当前章节内位置
    durChapterTime    int64     // 最近阅读时间
    wordCount         *string   // 字数
    canUpdate         bool      // 是否允许更新
    order             int       // 排序号
    originOrder       int       // 书源排序号
    useReplaceRule    bool      // 是否使用替换规则
    variable          *string   // 自定义变量JSON
    readConfig        *ReadConfig // 阅读配置
}
```

#### BookChapter（章节信息）
```
BookChapter {
    url             string    // 章节地址
    title           string    // 章节标题
    isVolume        bool      // 是否为卷名
    baseUrl         string    // 基础URL(拼接相对路径)
    bookUrl         string    // 书籍URL
    index           int       // 序号
    resourceUrl     *string   // 音频URL
    tag             *string   // 标签
    start           *int64    // 章节起始位置(本地TXT)
    end             *int64    // 章节结束位置(本地TXT)
    startFragmentId *string   // EPUB起始片段
    endFragmentId   *string   // EPUB结束片段
    variable        *string   // 变量
}
```

#### SearchResult（搜索结果，仅内存使用）
```
SearchResult {
    searchBooks []SearchBook   // 搜索结果列表
    sourceUrl   string         // 来源书源URL
    lastIndex   int            // 下次搜索起始索引
}
```

#### 规则子实体

```
ExploreRule     { exploreList, rowRule, bookList, name, author, kind, wordCount,
                  lastChapter, intro, coverUrl, bookUrl }
SearchRule      { bookList, name, author, kind, wordCount, lastChapter, intro,
                  coverUrl, bookUrl, checkKeyWord }
BookInfoRule    { init, name, author, kind, wordCount, lastChapter, intro,
                  coverUrl, tocUrl, canReName, downloadUrls }
TocRule         { chapterList, chapterName, chapterUrl, isVolume, isVip,
                  payAction, updateTime, nextTocUrl, prePageUrl, nextPageUrl }
ContentRule     { content, sourceRegex, webJs, nextContentUrl, replaceRegex,
                  imageStyle, imageAutoWidth, imagePaddingLeft, resetCookies }
```

### 1.4 规则引擎深度分析（项目核心）

这是整个项目最核心、最复杂的部分。书源通过JSON格式的规则声明就能适配任意网站。

#### 规则语法体系

**1. 解析模式前缀**
| 前缀 | 模式 | 解析器 | 示例 |
|------|------|--------|------|
| (默认/CSS) | Default | Jsoup (CSS选择器) | `div.title` |
| `@XPath:` | XPath | XPath引擎 | `@XPath://div[@class='title']` |
| `@Json:` | JsonPath | JsonPath引擎 | `@Json:$.data.list` |
| `$.` / `$[` | 自动识别JsonPath | JsonPath | `$.data[0].name` |
| `//` | 自动识别XPath | XPath | `//div[@class='content']` |
| `:` (开头) | AllInOne/Regex | 正则匹配 | `:第.*章` |
| `<js>...</js>` | JavaScript | Rhino引擎 | `<js>result.replace(...)</js>` |
| `@js:` | JavaScript | Rhino引擎 | `@js:encodeURI(result)` |
| `@@` | 转义(强制CSS) | Jsoup | `@@//text` (把//当CSS而非XPath) |
| `@CSS:` | 强制CSS | Jsoup | `@CSS:div.title` |

**2. 规则连接符**
- `##` — 分割规则+正则替换：`div.title##第.*章##$1##true`
  - 第1段：选择器规则
  - 第2段：正则匹配 (可选)
  - 第3段：替换内容 (可选)
  - 第4段：`true`=只替换第一个 (可选)

**3. 变量操作**
- `@put:{key:value}` — 存储变量 (穿插在规则中)
- `@get:{key}` — 取出变量值
- `{{js表达式}}` — 内嵌JS求值并替换
- `$1`, `$2` ... — 正则组引用

**4. URL选项 (AnalyzeUrl)**
规则URL支持附加JSON配置 (逗号分隔的JSON对象):
```
https://example.com/search?q=key,{
    "method": "POST",
    "charset": "gbk",
    "headers": {"Referer": "..."},
    "body": "key={{key}}&page=<1,10,20>",
    "retry": 2,
    "type": "image",
    "js": "encodeURI(result)",
    "webView": true,
    "webJs": "..."
}
```

**5. JS引擎绑定上下文**
- `java` — JsExtensions实例 (含 ajax 跨域访问)
- `cookie` — CookieStore (cookie管理)
- `cache` — CacheManager
- `source` — 当前BookSource/RssSource
- `book` — 当前Book
- `result` — 前一步解析结果
- `baseUrl` — 当前基础URL
- `chapter` — 当前章节
- `title` — 章节标题
- `key` — 搜索关键词
- `page` — 搜索页码

#### 规则执行流程

```
1. analyzeJs()     — 执行URL中的 <js> 和 @js:
2. replaceKeyPageJs() — 替换 {{js}} 和页码模板 <1,2,3>
3. analyzeUrl()    — 解析最终URL (相对→绝对, 提取URL选项)
4. fetchStart()    — 并发率控制
5. getStrResponseAwait() — HTTP请求 (支持GET/POST/Form/JSON/Multipart)
6. fetchEnd()      — 释放并发槽
7. setContent()    — 将响应体交给AnalyzeRule
8. AnalyzeRule.getString/getStringList/getElements — 按规则链逐步提取
```

#### 规则示例 (完整书源)

```json
{
  "bookSourceName": "示例书源",
  "bookSourceUrl": "https://www.example.com",
  "searchUrl": "/search?keyword={{key}}&page=<1,2,3>",
  "ruleSearch": {
    "bookList": ".result-item",
    "name": ".title a",
    "author": ".author",
    "coverUrl": "img@attr[src]",
    "bookUrl": ".title a@attr[href]",
    "intro": ".desc",
    "kind": ".category"
  },
  "ruleBookInfo": {
    "name": "h1.book-title",
    "author": ".author span",
    "intro": ".description@textNodes",
    "coverUrl": ".cover img@attr[src]",
    "tocUrl": ".toc-link@attr[href]"
  },
  "ruleToc": {
    "chapterList": ".chapter-list li",
    "chapterName": "a",
    "chapterUrl": "a@attr[href]"
  },
  "ruleContent": {
    "content": "#content@html##.*广告.*##",
    "nextContentUrl": ".next@attr[href]"
  }
}
```

### 1.5 前端架构分析

#### 路由 (仅2个主路由)
```
/        → Index.vue    (书架主页 + 管理面板)
/reader  → Reader.vue   (阅读页)
```

#### 组件树
```
App.vue
├── Index.vue (书架主页)
│   ├── BookShelf.vue         — 书架展示 (列表/网格布局)
│   ├── BookSource.vue        — 书源管理 (增删改/导入/导出/编辑JSON)
│   ├── Explore.vue           — 书海/发现 浏览
│   ├── BookInfo.vue          — 书籍详情弹窗
│   ├── BookManage.vue        — 书架批量管理
│   ├── BookGroup.vue         — 分组管理
│   │   ├── BookGroup.vue     — 分组列表 (递归嵌套)
│   ├── ReplaceRule.vue       — 替换规则管理
│   │   └── ReplaceRuleForm.vue
│   ├── WebDAV.vue            — WebDAV文件管理
│   ├── RssSourceList.vue     — RSS源列表
│   ├── RssArticleList.vue    — RSS文章列表
│   ├── RssArticle.vue        — RSS文章内容
│   ├── LocalStore.vue        — 本地书仓浏览
│   ├── SearchBookContent.vue — 全文搜索
│   ├── Bookmark.vue          — 书签管理
│   │   └── BookmarkForm.vue
│   ├── UserManage.vue        — 用户管理
│   │   └── AddUser.vue
│   └── MPCode.vue            — 公众号二维码
└── Reader.vue (阅读页)
    ├── Content.vue            — 正文显示区域
    ├── PopCatalog.vue         — 弹出目录
    └── ReadSettings.vue       — 阅读设置面板
```

#### 状态管理 (Vuex)
原项目通过 `plugins/vuex.js` 集中管理状态，主要包括：
- 用户登录状态及 token
- 书架数据
- 界面偏好 (miniInterface, 主题等)
- 书源列表

#### 前端工具函数 (plugins/)
```
cache.js       — localforage 本地持久化存储
chinese.js     — 简繁体转换 (T2S)
config.js      — 全局配置
eventBus.js    — 组件间事件总线
helper.js      — 通用辅助函数
jump.js        — 页面跳转逻辑
md5.js         — MD5哈希
safe-json-stringify.js — 安全JSON序列化
```

### 1.6 完整配置项

```yaml
reader:
  app:
    storagePath:          # 数据存储目录，默认 "storage"
    secure: false         # 是否开启登录鉴权(多用户模式)
    inviteCode: ""        # 注册邀请码(空=开放注册)
    secureKey: ""         # 管理密码
    cacheChapterContent: true  # 是否缓存章节内容
    debugLog: false       # 是否开启调试日志
    autoClearInactiveUser: 0   # 自动清理N天未登录用户(0=不清理)
    mongoUri: ""          # MongoDB URI(可选,用于备份)
    mongoDbName: "reader" # MongoDB数据库名
    shelfUpdateInterval: 10    # 书架更新间隔(分,10的倍数)
    userLimit: 15         # 用户上限
    remoteWebviewApi: ""  # remote-webview服务地址
    remoteBookSourceUpdateInterval: 720  # 远程书源更新间隔(分钟)
    defaultUserEnableWebdav: true       # 新用户默认启用WebDAV
    defaultUserEnableLocalStore: true   # 新用户默认启用书仓
    defaultUserEnableBookSource: true   # 新用户默认可编辑书源
    defaultUserEnableRssSource: true    # 新用户默认可编辑RSS
    defaultUserBookSourceLimit: 100     # 新用户书源上限
    defaultUserBookLimit: 200           # 新用户书籍上限
    autoBackupUserData: false           # 是否自动备份
    minUserPasswordLength: 8            # 密码最小长度

  server:
    port: 8080           # 服务端口
    contextPath: ""      # 二级目录前缀
    webUrl: http://localhost:${reader.server.port}  # Web地址
```

### 1.7 功能清单汇总

| 分类 | 功能 | 状态 |
|------|------|------|
| 书源 | CRUD、JSON文件导入/导出、远程拉取、默认书源设置、用户书源隔离、调试(SSE实时日志) | 已分析 |
| 搜索 | 单源搜索、多源并发搜索(SSE)、书源搜索(换源搜索) | 已分析 |
| 书架 | 增删改、排序、分组、批量操作、更新检查、失效书源检测 | 已分析 |
| 阅读 | 章节列表、正文获取(含缓存)、阅读进度、换源、内容替换净化 | 已分析 |
| 本地书籍 | TXT/EPUB/UMD/CBZ/PDF导入、智能分章、元数据提取、封面提取 | 已分析 |
| 书籍导出 | TXT导出、EPUB导出 | 已分析 |
| 缓存 | 章节缓存(预缓存)、书籍信息缓存(ACache)、封面缓存 | 已分析 |
| RSS | 源管理、文章列表、文章正文 | 已分析 |
| WebDAV | 备份/恢复、文件管理、进度同步 | 已分析 |
| 用户 | 登录/注册(邀请码)、密码管理、权限控制、不活跃清理 | 已分析 |
| 书仓 | 本地文件上传/管理/批量导入、多用户共享 | 已分析 |
| 全文搜索 | 书籍内容全本搜索 | 已分析 |
| 书签 | 增删改管理 | 已分析 |
| 前端 | 自定义主题/背景/样式、手势翻页、分页/滚动模式、移动端适配、Kindle简化版、TTS听书 | 已分析 |
| 定时任务 | 书架自动更新(每10分钟)、不活跃用户清理(每日)、远程书源更新 | 已分析 |
| 网络代理 | HTTP/SOCKS代理支持（用于访问受限书源） | 已分析 |
| 二级目录 | contextPath 支持（部署在 /reader 等子路径下） | 已分析 |
| 章节预缓存 | 批量预加载章节正文（cacheBookSSE/缓存信息查询/删除缓存） | 已分析 |

---

## 二、重构目标

### 2.1 架构目标

| 指标 | 原项目 | 重构后 |
|------|--------|--------|
| 运行时依赖 | JRE 11+ (~200MB) | 无 (静态二进制) |
| Docker镜像 | ~300MB | ~30MB |
| 内存占用 | 256MB-1GB | 50-200MB |
| 启动速度 | 3-10秒 | <1秒 |
| 并发模型 | Vert.x Reactor | Go goroutine |
| API路径 | `/reader3/*` | **保持不变** |
| 数据格式 | JSON文件 | **保持不变** |
| 配置文件 | application.yml | **保持不变** |

### 2.2 兼容性保证

1. **API完全兼容** — 路径、请求体、响应体格式不变
2. **数据文件兼容** — `storage/` 目录结构完全一致，可实现无缝迁移
3. **书源规则兼容** — 完整实现原规则语法 (CSS/XPath/JsonPath/Regex/JS)
4. **WebDAV兼容** — 备份文件格式一致，可互相恢复

---

## 三、技术选型

### 3.1 后端 (Go)

| 用途 | 选型 | 替代原项目 | 说明 |
|------|------|-----------|------|
| HTTP框架 | **Gin** | Spring Boot + Vert.x | 性能优异、生态丰富 |
| HTTP客户端 | **net/http + resty** | OkHttp + Vert.x WebClient | 标准库+便捷封装 |
| HTML解析 | **goquery** | Jsoup | CSS选择器 |
| XPath | **antchfx/htmlquery** | JsoupXpath | XPath查询 |
| JSON/JsonPath | **tidwall/gjson + sjson** | JsonPath | 高性能JsonPath |
| JS引擎 | **dop251/goja** | Rhino | 纯Go ES5.1引擎 |
| 协程管理 | **Go goroutine + channel** | Vert.x CoroutineVerticle | 语言原生支持 |
| 配置管理 | **spf13/viper** | Spring @Value | YAML读取 |
| 日志 | **uber/zap** | kotlin-logging | 高性能 |
| 数据库 | **mattn/go-sqlite3** (CGO) 或 **modernc.org/sqlite** (纯Go) | 无(原项目无数据库) | SQLite嵌入式数据库 |
| 全文搜索 | **SQLite FTS5** + **blevesearch** | 文件遍历搜索 | 中文分词+索引 |
| 字符编码 | **saintfish/chardet** | EncodingDetectHelp | 自动编码检测 |
| 定时任务 | **robfig/cron/v3** | Spring @Scheduled | cron表达式 |
| SSE推送 | **http.Flusher** | Vert.x SSE | 标准库支持 |
| 文件操作 | **标准库 + archiver** | Guava + hutool | 压缩/解压 |
| EPUB解析 | **自研(基于archive/zip+goquery)** | epublib | EPUB3结构解析 |
| 密码加密 | **golang.org/x/crypto** | hutool-crypto | bcrypt/scrypt |

### 3.2 前端 (Vue3)

| 用途 | 选型 | 替代原项目 |
|------|------|-----------|
| 构建 | **Vite 5+** | Vue CLI |
| 框架 | **Vue 3.4+** + Composition API | Vue 2.6 |
| UI库 | **Element Plus** | Element UI |
| 状态管理 | **Pinia** | Vuex |
| 路由 | **Vue Router 4** | Vue Router 3 |
| HTTP | **axios** | axios |
| 代码编辑 | **CodeMirror 6** (或 Monaco) | CodeJar+PrismJS |
| 拖拽 | **sortablejs** (保持) | sortablejs |
| 缓存 | **localforage** (保持) | localforage |
| TS | **TypeScript** | JavaScript |

---

## 四、项目结构

```
openreader-rev/
├── server/                          # Go后端
│   ├── main.go                      # 程序入口
│   ├── go.mod
│   ├── cmd/
│   │   └── root.go                  # 命令行参数处理
│   ├── internal/
│   │   ├── config/
│   │   │   └── config.go            # 配置结构 + viper加载
│   │   ├── router/
│   │   │   └── router.go            # 路由注册 (仿原RestVerticle)
│   │   ├── handler/                 # HTTP处理层 (Controller)
│   │   │   ├── base.go              # 公共方法 (checkAuth, getUserNameSpace)
│   │   │   ├── book.go              # 书籍相关 (~35个端点)
│   │   │   ├── book_source.go       # 书源相关 (~15个端点)
│   │   │   ├── rss_source.go        # RSS相关 (~6个端点)
│   │   │   ├── user.go              # 用户相关 (~10个端点)
│   │   │   ├── webdav.go            # WebDAV相关 (~7个端点)
│   │   │   ├── replace_rule.go      # 替换规则 (~5个端点)
│   │   │   └── bookmark.go          # 书签 (~5个端点)
│   │   ├── service/                 # 业务逻辑层
│   │   │   ├── book_service.go      # 书籍核心业务 (search/getInfo/chapter/content)
│   │   │   ├── shelf_service.go     # 书架管理 (CRUD/排序/分组/进度)
│   │   │   ├── source_service.go    # 书源管理 (导入/导出/远程拉取)
│   │   │   ├── parser/              # ★ 规则解析引擎 (核心模块)
│   │   │   │   ├── engine.go        # AnalyzeRule 主入口
│   │   │   │   ├── rule.go          # SourceRule 规则拆解
│   │   │   │   ├── url.go           # AnalyzeUrl URL解析
│   │   │   │   ├── css.go           # CSS选择器 (goquery)
│   │   │   │   ├── xpath.go         # XPath (htmlquery)
│   │   │   │   ├── jsonpath.go      # JsonPath (gjson)
│   │   │   │   ├── regex.go         # 正则解析
│   │   │   │   ├── js.go            # JS引擎 (goja)
│   │   │   │   └── fetch.go         # HTTP请求 + 并发控制
│   │   │   ├── local_book.go        # 本地书籍解析 (TXT/EPUB/UMD/CBZ)
│   │   │   ├── rss_service.go       # RSS解析
│   │   │   ├── user_service.go      # 用户管理
│   │   │   ├── webdav_service.go    # WebDAV客户端
│   │   │   └── export_service.go    # 书籍导出 (TXT/EPUB)
│   │   ├── model/                   # 数据模型 (对标原entities)
│   │   │   ├── book.go              # Book + ReadConfig
│   │   │   ├── book_chapter.go      # BookChapter
│   │   │   ├── search_book.go       # SearchBook + SearchResult
│   │   │   ├── book_source.go       # BookSource + 规则子结构
│   │   │   ├── book_group.go        # BookGroup
│   │   │   ├── rss_source.go        # RssSource
│   │   │   ├── rss_article.go       # RssArticle
│   │   │   ├── replace_rule.go      # ReplaceRule
│   │   │   ├── bookmark.go          # Bookmark
│   │   │   ├── user.go              # User
│   │   │   └── return_data.go       # ReturnData 统一响应
│   │   ├── store/                   # 存储层 (SQLite + JSON双写)
│   │   │   ├── database.go          # SQLite 初始化/连接/WAL/迁移
│   │   │   ├── store.go             # 通用JSON文件读写 + 文件锁
│   │   │   ├── book_store.go        # 书架/章节缓存/全文搜索FTS5
│   │   │   ├── source_store.go      # 书源/RSS源
│   │   │   └── user_store.go        # 用户数据
│   │   ├── migrate/                 # 原项目数据迁移
│   │   │   ├── migrate.go           # 迁移引擎 (自动检测/命令行/API)
│   │   │   └── validator.go         # 迁移后数据校验
│   │   ├── middleware/              # 中间件
│   │   │   ├── auth.go              # Session鉴权
│   │   │   ├── cors.go              # CORS
│   │   │   └── logger.go            # 访问日志
│   │   ├── cron/                    # 定时任务
│   │   │   └── jobs.go              # 书架更新/用户清理/远程书源更新
│   │   └── util/                    # 工具函数
│   │       ├── file.go              # 文件操作
│   │       ├── crypto.go            # 密码加密 (bcrypt)
│   │       ├── encoding.go          # 字符编码检测 (chardet+meta+BOM)
│   │       ├── epub.go              # EPUB解析/生成
│   │       ├── text.go              # 文本处理 (简繁转换T2S)
│   │       ├── md5.go               # MD5哈希
│   │       └── proxy.go             # HTTP/SOCKS代理拨号器
│   └── embed/                       # 嵌入资源
│       ├── web/                     # 编译后的前端 (go embed)
│       └── application.yml          # 默认配置
│
├── web/                             # Vue3前端 (独立开发构建)
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── index.html
│   └── src/
│       ├── main.ts
│       ├── App.vue
│       ├── router/index.ts          # / 和 /reader 两个路由
│       ├── stores/                  # Pinia
│       │   ├── app.ts               # 全局状态 (主题/布局/用户)
│       │   └── book.ts              # 书架/阅读状态
│       ├── views/
│       │   ├── Index.vue            # 主页
│       │   └── Reader.vue           # 阅读页
│       ├── components/
│       │   ├── layout/              # 布局组件
│       │   ├── shelf/               # 书架相关
│       │   ├── reader/              # 阅读器相关
│       │   ├── source/              # 书源管理
│       │   ├── user/                # 用户相关
│       │   └── common/              # 通用组件
│       ├── api/index.ts             # axios封装 + 所有API调用
│       └── utils/                   # 工具函数
│           ├── cache.ts             # localforage
│           ├── chinese.ts           # 简繁转换
│           └── helper.ts            # 通用函数
│
├── Dockerfile                       # 多阶段构建 (前端构建 + Go编译)
├── docker-compose.yml
└── REFACTOR_PLAN.md
```

---

## 五、详细实施阶段

### 阶段一：基础框架搭建

**目标**：最小闭环 —— 启动服务 → 读取书源 → 搜索一本书 → 显示内容

#### Step 1.1 Go 项目初始化
- 初始化 go module
- 实现 `config.go`：viper 读取 application.yml，环境变量覆盖
- 实现 `main.go`：Gin 引擎创建、中间件注册、路由注册
- 实现 `middleware/`：CORS、日志、Session管理 (7天超时+自动续期)
- 实现 `model/return_data.go`：统一响应 `{isSuccess, errorMsg, data}`

#### Step 1.2 存储层
- 实现 `store/store.go`：
  - 通用 `ReadJSON(path, &target)` / `WriteJSON(path, data)`
  - 文件锁 `flock` 保证并发安全
  - 自动创建父目录
  - `getWorkDir()` 路径拼接函数
- 实现 `store/source_store.go`：书源的CRUD (对标原 `getStorage/saveStorage`)
- 数据结构与原有JSON完全一致

#### Step 1.3 规则引擎骨架
- 实现 `parser/rule.go`：
  - `SplitSourceRule(ruleStr)` → `[]SourceRule`
  - 解析 `@XPath:` `@Json:` `@CSS:` `@@` 前缀
  - 识别 `<js>...</js>` `@js:` 块
  - 处理 `##` 分隔符 (规则+正则+替换+首替换标记)
  - `@put:` `@get:` `{{}}` `$1` 变量处理
- 实现 `parser/css.go`：goquery 封装
- 实现 `parser/xpath.go`：htmlquery 封装
- 实现 `parser/jsonpath.go`：gjson/sjson 封装
- 实现 `parser/regex.go`：正则匹配和替换
- 实现 `parser/url.go`：`AnalyzeUrl` 完整实现 (JS执行、页码模板、URL选项、并发率)
- 实现 `parser/js.go`：goja引擎绑定 (暴露 `java/ajax`, `cookie`, `cache`, `source`, `book`, `result`, `baseUrl` 等)
- 实现 `parser/fetch.go`：HTTP请求 (支持GET/POST/Form/JSON/Multipart)、代理、Cookie管理

#### Step 1.4 核心API
- 实现 `handler/book_source.go`：书源 CRUD 端点
- 实现 `handler/book.go` 基础端点：
  - `getBookInfo` — 获取书籍详情
  - `searchBook` — 单源搜索
  - `getChapterList` — 获取章节列表
  - `getBookContent` — 获取正文内容
  - `cover` — 封面代理 (缓存到storage/cache/)

#### Step 1.5 前端骨架
- Vite + Vue3 + TypeScript 项目初始化
- Element Plus 引入
- 2个路由：`/` (Index) 和 `/reader` (Reader)
- Index.vue 骨架 (书架展示区域 + 搜索栏 + 管理面板入口)
- Reader.vue 骨架 (正文显示 + 目录切换 + 设置面板)
- API 封装 (axios + `/reader3/` 前缀)

#### 阶段一产出物
- ✅ Go 服务可运行，能加载书源、搜索书籍、显示章节正文
- ✅ Vue3 前端骨架可运行，能展示基础书架和阅读页

---

### 阶段二：核心功能完善

#### Step 2.1 规则引擎完善
- 完整的 `AnalyzeRule` (对标原 `AnalyzeRule.kt`)
  - `getString()` / `getStringList()` / `getElements()` / `getElement()`
  - 完整的 `SourceRule.makeUpRule()` 逻辑
  - `evalJS()` 完整绑定
- 完整的 `BookInfo.analyzeBookInfo()` (对标原)
- 完整的 `BookChapterList.analyzeChapterList()` (对标原)
- 完整的 `BookContent.analyzeContent()` (对标原)
- 完整的 `BookList.analyzeBookList()` (对标原，含搜索结果去重)
- 并发率控制 (对标原 `fetchStart/fetchEnd`)

#### Step 2.2 搜索模块完整实现
- `searchBook` — 单书源搜索 (支持分页)
- `searchBookMulti` — 多源并发搜索 (goroutine + channel 聚合)
- `searchBookMultiSSE` — SSE实时推送 (http.Flusher + channel)
- `searchBookSource` / `getAvailableBookSource` — 书源搜索/换源搜索
- `searchBookSourceSSE` — SSE推送可用的书源搜索结果
- `bookSourceDebugSSE` — 书源调试SSE (实时日志推送)
- 搜索结果缓存 (ACache对标)

#### Step 2.3 书架完整实现
- `getBookshelf` — 书架列表 (支持分组筛选)
- `saveBook` — 添加/更新书籍 (含cover/intro字段合并)
- `deleteBook/deleteBooks` — 删除书籍
- 阅读进度 `saveBookProgress` + WebDAV进度同步
- 书籍分组 CRUD + 排序
- 批量添加/移除分组
- 失效书源检测 (`getInvalidBookSources`)

#### Step 2.4 本地书籍
- TXT 解析：编码检测 → 智能分章 (正则规则匹配) → 分段读取
- EPUB 解析：container.xml → content.opf → 解析metadata(书名/作者/封面) → 解析spine/manifest → 提取章节 → HTML→纯文本
- UMD 解析 (自定义漫画格式)
- CBZ 解析 (ZIP图片集)
- 书籍信息提取 (文件名解析 → 书名+作者)

#### Step 2.5 前端完善
- **书架页**：列表/网格布局切换、拖拽排序、分组折叠、批量管理、封面展示
- **搜索页**：搜索栏(实时建议)、结果列表(含封面)、多源并发进度显示
- **阅读页**：
  - 正文渲染 (HTML净化 → 分段 → 显示)
  - 翻页模式 (滚动/左右滑页/上下翻页)
  - 进度保存 (自动+手动)
  - 目录弹窗 (PopCatalog)
  - 设置面板 (字体大小/主题/背景/间距)
  - 移动端手势 (左右滑翻页, 点击中区弹出目录)
- **书源管理**：列表+状态(启用/禁用)、CodeMirror6 JSON编辑器、批量导入/导出、远程拉取

#### 阶段二产出物
- ✅ 完整的多源搜索和阅读功能
- ✅ 书架管理与分组
- ✅ 本地书籍导入
- ✅ 功能齐全的前端

---

### 阶段三：辅助功能

1. **RSS模块** — RSS源CRUD + 文章列表(XML解析) + 正文获取
2. **替换规则** — 正文净化规则管理 (正则替换)
3. **书签** — 阅读书签增删改
4. **WebDAV** — 远程文件列表/上传/下载/删除 + 备份恢复
5. **用户系统** — 登录(密码+盐值)/注销/注册(邀请码)/用户管理/权限控制/默认权限设置
6. **书籍导出** — TXT导出(合并章节) / EPUB导出(生成epub结构，含封面和元数据)
7. **全文搜索** — SQLite FTS5中文分词索引 (替代原项目文件遍历)
8. **书仓** — 本地文件上传/管理/批量导入书架
9. **定时任务** — 书架自动更新 / 不活跃用户清理 / 远程书源自动拉取
10. **TTS听书** — 基于浏览器 Web Speech API，朗读正文内容
11. **simple-web** — Kindle等低性能设备的极简Web页面 (纯HTML+少量CSS)
12. **代理配置** — HTTP/SOCKS代理支持，为特定书源配置代理访问
13. **contextPath** — 支持二级目录部署 (`/reader/` 子路径)
14. **章节预缓存** — 后台批量预加载章节正文 (SSE进度推送 + 缓存信息查询)

---

### 阶段四：优化与发布

1. **性能优化** — GC优化、并发控制调优、缓存策略
2. **Docker** — 多阶段构建 (node编译前端 → Go编译 → Alpine运行时)、镜像<30MB
3. **数据迁移** — `reader-migrate` 命令，直接从原 storage/ 目录导入
4. **文档** — README/API文档/部署指南/书源规则编写指南
5. **测试** — 常见书源格式兼容性测试、多用户并发测试

---

## 六、关键模块设计

### 6.1 规则引擎核心接口设计

```go
// parser/engine.go

// AnalyzeRule 规则解析引擎
type AnalyzeRule struct {
    content    interface{}          // 待解析内容 (string | gjson.Result | *html.Node)
    source     *model.BaseSource    // 当前书源
    book       *model.Book          // 当前书籍 (可选)
    chapter    *model.BookChapter   // 当前章节 (可选)
    baseUrl    string
    redirectUrl *url.URL
    isJSON     bool

    // 缓存解析器实例
    xpathAnalyzer  *XPathAnalyzer
    cssAnalyzer    *CSSAnalyzer
    jsonAnalyzer   *JsonPathAnalyzer
}

// SourceRule 单条规则
type SourceRule struct {
    Rule         string            // 选择器表达式
    Mode         ParseMode          // XPath / Json / Default(CSS) / Js / Regex
    ReplaceRegex string            // ## 后的正则
    Replacement  string            // ## 后的替换文本
    ReplaceFirst bool              // 是否只替换第一个
    PutMap       map[string]string // @put 变量
    ruleParams   []string          // 动态参数 (来自 @get / {{}} / $1)
    ruleTypes    []int             // 参数类型
}

// ParseMode 解析模式
type ParseMode int
const (
    ModeDefault ParseMode = iota  // CSS (goquery)
    ModeXPath                     // XPath
    ModeJson                      // JsonPath
    ModeRegex                     // 正则
    ModeJs                        // JavaScript (goja)
)

// 核心方法
func (ar *AnalyzeRule) SetContent(content interface{}) *AnalyzeRule
func (ar *AnalyzeRule) GetString(ruleStr string) (string, error)
func (ar *AnalyzeRule) GetStringList(ruleStr string) ([]string, error)
func (ar *AnalyzeRule) GetElements(ruleStr string) ([]interface{}, error)
func (ar *AnalyzeRule) GetElement(ruleStr string) (interface{}, error)
func (ar *AnalyzeRule) EvalJS(jsStr string, result interface{}) (interface{}, error)
func (ar *AnalyzeRule) Put(key, value string) string
func (ar *AnalyzeRule) Get(key string) string

// SplitSourceRule 分解复合规则为 []SourceRule
func SplitSourceRule(ruleStr string, allInOne bool) []SourceRule
```

### 6.2 URL解析器接口设计

```go
// parser/url.go

type AnalyzeUrl struct {
    RawUrl    string
    Key       string   // 搜索关键词
    Page      int      // 页码
    BaseUrl   string
    Source    *model.BaseSource
    RuleData  RuleDataInterface
    Chapter   *model.BookChapter
    HeaderMap map[string]string
}

type UrlOption struct {
    Method  string         `json:"method"`  // GET/POST
    Charset string         `json:"charset"`
    Headers json.RawMessage `json:"headers"`
    Body    interface{}    `json:"body"`
    Retry   int            `json:"retry"`
    Type    string         `json:"type"`    // 为空=文本, "image"=二进制
    WebView bool           `json:"webView"`
    WebJs   string         `json:"webJs"`
    Js      string         `json:"js"`
}

// 核心方法
func (au *AnalyzeUrl) Init() error                  // URL初始化 (JS→参数替换→绝对URL)
func (au *AnalyzeUrl) GetStrResponse() (*StrResponse, error)  // 发起HTTP请求
func (au *AnalyzeUrl) GetByteArray() ([]byte, error)           // 获取二进制响应
func (au *AnalyzeUrl) EvalJS(jsStr string, result interface{}) (interface{}, error)
```

### 6.3 并发搜索设计

```go
// service/book_service.go

type SearchResult struct {
    SearchBooks []model.SearchBook
    SourceUrl   string
    LastIndex   int
    Error       string
}

func SearchBookMulti(sources []model.BookSource, key string, page int) (<-chan SearchResult) {
    resultCh := make(chan SearchResult, len(sources))
    var wg sync.WaitGroup

    for _, source := range sources {
        if !source.Enabled { continue }
        wg.Add(1)
        go func(src model.BookSource) {
            defer wg.Done()
            // 并发限制 (按source.concurrentRate)
            books, err := searchOneSource(&src, key, page)
            resultCh <- SearchResult{SearchBooks: books, SourceUrl: src.BookSourceUrl,
                                     LastIndex: len(books), Error: errToString(err)}
        }(source)
    }

    go func() { wg.Wait(); close(resultCh) }()
    return resultCh
}

// SSE推送
func SearchBookMultiSSE(c *gin.Context, sources []model.BookSource, key string) {
    c.Header("Content-Type", "text/event-stream")
    c.Header("Cache-Control", "no-cache")
    c.Header("Connection", "keep-alive")

    for result := range SearchBookMulti(sources, key, 1) {
        data, _ := json.Marshal(result)
        fmt.Fprintf(c.Writer, "data: %s\n\n", data)
        c.Writer.Flush()
    }
    fmt.Fprintf(c.Writer, "data: [DONE]\n\n")
    c.Writer.Flush()
}
```

### 6.4 字符编码处理

```go
// util/encoding.go

func DecodeBody(body []byte, contentType string, declaredCharset string) (string, error) {
    // 1. 从Content-Type检测
    // 2. 从HTML <meta charset>检测
    // 3. chardet 自动检测
    // 4. 转换 UTF-8
    // 5. 返回文本
}
```

原项目要求支持 GBK, GB2312, BIG5, EUC-JP, EUC-KR, UTF-8, UTF-16, ISO-8859-1 等编码。

---

## 七、数据存储设计

### 7.1 存储原则

- 完全保持原有 `storage/` 目录结构
- 每个JSON文件独立读写，使用文件锁
- 用户数据按 namespace 隔离 (`default` 或 `{username}`)
- 缓存使用 ACache 风格的文件缓存

### 7.2 文件锁实现

```go
// store/store.go
import "golang.org/x/sys/unix"

func (s *Store) ReadJSON(path string, target interface{}) error {
    s.mu.Lock()
    defer s.mu.Unlock()
    data, err := os.ReadFile(path)
    if err != nil {
        return err
    }
    return json.Unmarshal(data, target)
}

func (s *Store) WriteJSON(path string, data interface{}) error {
    s.mu.Lock()
    defer s.mu.Unlock()
    // 先写临时文件，再原子重命名
    tmpPath := path + ".tmp"
    bytes, _ := json.MarshalIndent(data, "", "  ")
    os.WriteFile(tmpPath, bytes, 0644)
    return os.Rename(tmpPath, path)
}
```

### 7.3 数据路径对照

| 数据类型 | 路径 | Go结构体 |
|---------|------|---------|
| 书源列表 | `storage/data/{ns}/bookSource.json` | `[]model.BookSource` |
| 书架 | `storage/data/{ns}/bookshelf.json` | `[]model.Book` |
| 分组 | `storage/data/{ns}/bookGroups.json` | `[]model.BookGroup` |
| RSS源 | `storage/data/{ns}/rssSources.json` | `[]model.RssSource` |
| 替换规则 | `storage/data/{ns}/replaceRules.json` | `[]model.ReplaceRule` |
| 书签 | `storage/data/{ns}/bookmarks.json` | `[]model.Bookmark` |
| 用户配置 | `storage/data/{ns}/userConfig.json` | `map[string]interface{}` |
| 用户列表 | `storage/data/users.json` | `map[string]model.User` |
| 章节缓存 | `storage/data/{ns}/{bookDir}/{sourceMd5}.json` | `[]model.BookChapter` |
| 正文缓存 | `storage/data/{ns}/{bookDir}/{sourceMd5}/{chapter-md5}.nb` | string |

---

## 八、SQLite 数据库设计

### 8.1 设计目标

原项目纯文件系统JSON存储在以下场景存在明显瓶颈：

| 场景 | 文件存储的问题 | SQLite 改进 |
|------|--------------|-------------|
| 100+本书全文搜索 | 遍历所有缓存文件逐个读取，O(n)扫描 | FTS5全文索引，毫秒级响应 |
| 书架排序/筛选 | 整文件读取→排序→过滤，每次O(n) | SQL排序+索引，O(log n) |
| 搜索历史/去重 | 无索引，需遍历全部书源结果 | 唯一索引+LIKE模糊搜索 |
| 阅读进度查询 | 反序列化整个书架JSON再查找 | 单条SELECT，O(1) |
| 并发读写 | 文件锁阻塞所有操作 | SQLite WAL模式，读写并发 |

### 8.2 数据库选型：SQLite

**理由**：
- **零部署依赖** — 单文件嵌入，无需安装数据库服务（与Go二进制一起分发）
- **FTS5全文索引** — 内置全文搜索引擎，中文分词可通过jieba分词器 + 自定义tokenizer实现
- **WAL模式** — Write-Ahead Log，支持读写并发
- **体积可控** — 即使存储1000本书的元数据和进度，数据库文件通常在10-50MB
- **备份简单** — 单文件复制即可备份，与JSON文件并存

使用 `modernc.org/sqlite`（纯Go实现，无CGO依赖，交叉编译更方便）。

### 8.3 数据库表设计

```sql
-- ========== 核心数据表 ==========

-- 书源表 (替代 bookSource.json)
CREATE TABLE IF NOT EXISTS book_sources (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    user_namespace  TEXT NOT NULL DEFAULT 'default',
    source_url      TEXT NOT NULL,            -- bookSourceUrl, 唯一标识
    source_name     TEXT NOT NULL DEFAULT '',
    source_group    TEXT DEFAULT NULL,
    source_type     INTEGER NOT NULL DEFAULT 0,  -- 0=文本 1=音频
    source_json     TEXT NOT NULL,            -- 完整BookSource JSON (保留所有字段)
    enabled         INTEGER NOT NULL DEFAULT 1,
    custom_order    INTEGER NOT NULL DEFAULT 0,
    weight          INTEGER NOT NULL DEFAULT 0,
    created_at      INTEGER NOT NULL DEFAULT (strftime('%s','now')),
    updated_at      INTEGER NOT NULL DEFAULT (strftime('%s','now')),
    UNIQUE(user_namespace, source_url)
);
CREATE INDEX IF NOT EXISTS idx_sources_enabled ON book_sources(user_namespace, enabled);
CREATE INDEX IF NOT EXISTS idx_sources_group ON book_sources(user_namespace, source_group);

-- 书籍表 (替代 bookshelf.json)
CREATE TABLE IF NOT EXISTS books (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    user_namespace  TEXT NOT NULL DEFAULT 'default',
    book_url        TEXT NOT NULL,            -- 详情页URL
    name            TEXT NOT NULL DEFAULT '',
    author          TEXT NOT NULL DEFAULT '',
    kind            TEXT DEFAULT NULL,
    custom_tag      TEXT DEFAULT NULL,
    cover_url       TEXT DEFAULT NULL,
    intro           TEXT DEFAULT NULL,
    origin          TEXT NOT NULL DEFAULT '', -- 书源URL
    origin_name     TEXT NOT NULL DEFAULT '',
    toc_url         TEXT NOT NULL DEFAULT '',
    type            INTEGER NOT NULL DEFAULT 0,
    group_id        INTEGER NOT NULL DEFAULT 0,
    latest_chapter_title TEXT DEFAULT NULL,
    latest_chapter_time  INTEGER NOT NULL DEFAULT 0,
    total_chapter_num    INTEGER NOT NULL DEFAULT 0,
    dur_chapter_title    TEXT DEFAULT NULL,
    dur_chapter_index    INTEGER NOT NULL DEFAULT 0,
    dur_chapter_pos      INTEGER NOT NULL DEFAULT 0,
    dur_chapter_time     INTEGER NOT NULL DEFAULT 0,
    word_count      TEXT DEFAULT NULL,
    can_update      INTEGER NOT NULL DEFAULT 1,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    use_replace_rule INTEGER NOT NULL DEFAULT 1,
    variable        TEXT DEFAULT NULL,        -- JSON变量
    read_config     TEXT DEFAULT NULL,        -- ReadConfig JSON
    book_json       TEXT NOT NULL,            -- 完整Book JSON (冗余，方便兼容)
    created_at      INTEGER NOT NULL DEFAULT (strftime('%s','now')),
    updated_at      INTEGER NOT NULL DEFAULT (strftime('%s','now')),
    UNIQUE(user_namespace, book_url)
);
CREATE INDEX IF NOT EXISTS idx_books_name ON books(user_namespace, name);
CREATE INDEX IF NOT EXISTS idx_books_author ON books(user_namespace, author);
CREATE INDEX IF NOT EXISTS idx_books_group ON books(user_namespace, group_id);
CREATE INDEX IF NOT EXISTS idx_books_kind ON books(user_namespace, kind);
CREATE INDEX IF NOT EXISTS idx_books_dur_time ON books(user_namespace, dur_chapter_time DESC);  -- 最近阅读排序

-- 书籍分组表
CREATE TABLE IF NOT EXISTS book_groups (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    user_namespace  TEXT NOT NULL DEFAULT 'default',
    group_id        INTEGER NOT NULL,
    group_name      TEXT NOT NULL DEFAULT '',
    sort_order      INTEGER NOT NULL DEFAULT 0,
    visible         INTEGER NOT NULL DEFAULT 1,
    UNIQUE(user_namespace, group_id)
);

-- 替换规则表
CREATE TABLE IF NOT EXISTS replace_rules (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    user_namespace  TEXT NOT NULL DEFAULT 'default',
    rule_id         INTEGER NOT NULL DEFAULT 0,
    name            TEXT NOT NULL DEFAULT '',
    rule_group      TEXT DEFAULT NULL,
    pattern         TEXT NOT NULL DEFAULT '',
    replacement     TEXT NOT NULL DEFAULT '',
    scope           TEXT DEFAULT NULL,
    is_enabled      INTEGER NOT NULL DEFAULT 1,
    is_regex        INTEGER NOT NULL DEFAULT 0,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    UNIQUE(user_namespace, rule_id)
);

-- 书签表
CREATE TABLE IF NOT EXISTS bookmarks (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    user_namespace  TEXT NOT NULL DEFAULT 'default',
    book_url        TEXT NOT NULL,
    book_name       TEXT NOT NULL DEFAULT '',
    book_author     TEXT NOT NULL DEFAULT '',
    chapter_index   INTEGER NOT NULL DEFAULT 0,
    chapter_pos     INTEGER NOT NULL DEFAULT 0,
    chapter_name    TEXT NOT NULL DEFAULT '',
    book_text       TEXT NOT NULL DEFAULT '',
    content         TEXT NOT NULL DEFAULT '',
    created_at      INTEGER NOT NULL DEFAULT (strftime('%s','now'))
);
CREATE INDEX IF NOT EXISTS idx_bookmarks_book ON bookmarks(user_namespace, book_url);

-- ========== 全文搜索表 (FTS5) ==========

-- 章节内容全文索引
CREATE VIRTUAL TABLE IF NOT EXISTS chapter_content_fts USING fts5(
    user_namespace,
    book_url,
    book_name,
    chapter_title,
    chapter_index,
    content,
    tokenize='unicode61'  -- 使用 gojieba 自定义分词器替换
);

-- 书籍元数据全文索引 (用于书架搜索)
CREATE VIRTUAL TABLE IF NOT EXISTS book_meta_fts USING fts5(
    user_namespace,
    book_url,
    name,
    author,
    kind,
    intro,
    content='books',          -- 外部内容表
    content_rowid='id',
    tokenize='unicode61'
);
```

### 8.4 双写策略（JSON + SQLite 并存）

为保证与原项目兼容和数据安全，采用**双写策略**：

```
写入路径:
  请求 → Handler → Service → {
    1. 写入 SQLite (主要读写)
    2. 异步写入 JSON 文件 (兼容备份)
  }

读取路径:
  请求 → Handler → Service → SQLite 读取 (主要)
  
启动时:
  1. 检查 SQLite 文件是否存在
  2. 若不存在 → 检查 JSON 文件 → 自动导入 SQLite
  3. 若 SQLite 版本号 < JSON 版本号 → 从 JSON 恢复
```

**写入策略对照**：

| 数据类型 | 主存储 | 备份格式 | 说明 |
|---------|--------|---------|------|
| 书源 | SQLite → `book_sources` | `bookSource.json` (与原来一致) | 频繁查询、搜索 |
| 书架 | SQLite → `books` | `bookshelf.json` | 排序、筛选、进度查询 |
| 分组 | SQLite → `book_groups` | `bookGroups.json` | 简单KV |
| 替换规则 | SQLite → `replace_rules` | `replaceRules.json` | CRUD |
| 书签 | SQLite → `bookmarks` | `bookmarks.json` | CRUD |
| RSS源/文章 | SQLite → `rss_sources` | `rssSources.json` | CRUD |
| 用户 | SQLite → `users` | `users.json` | CRUD |
| 章节列表 | 文件 `{sourceMd5}.json` | 保持不变 | 体积大、顺序读 |
| 章节正文 | 文件 `{chapterMd5}.nb` | 保持不变 | 体积大 |
| 全文索引 | FTS5 `chapter_content_fts` | 无 | 新功能 |

### 8.5 全文搜索实现

```
用户搜索 "斗罗大陆 唐三"
  → Go 端 jieba 分词: ["斗罗大陆", "唐三"]
  → FTS5 查询: SELECT * FROM chapter_content_fts WHERE content MATCH '斗罗大陆 AND 唐三'
  → 返回匹配的章节列表 (book_name, chapter_title, snippet)
  → 前端点击跳转到对应章节
```

**性能对比**：

| 指标 | 原项目 (文件遍历) | 重构后 (SQLite FTS5) |
|------|-------------------|---------------------|
| 100本书全文搜索 | 5-30秒 | <100ms |
| 1000本书全文搜索 | 30秒-2分钟 | <500ms |
| 搜索结果排序 | 无 (按遍历顺序) | 按相关度 (bm25) |
| 搜索摘要 | 无 | 带高亮片段 |

---

## 九、原项目数据迁移

### 9.1 迁移需求

迁移覆盖以下所有用户数据：

| 数据类型 | 来源文件 | 目标表 | 关键字段 |
|---------|---------|--------|---------|
| 书源列表 | `bookSource.json` | `book_sources` | 全部字段 |
| 书架书籍 | `bookshelf.json` | `books` | 含阅读进度(`durChapterIndex`, `durChapterPos`) |
| 书籍分组 | `bookGroups.json` | `book_groups` | groupId, groupName, order |
| 书签 | `bookmarks.json` | `bookmarks` | chapterName, chapterPos, content |
| 替换规则 | `replaceRules.json` | `replace_rules` | pattern, replacement, isRegex |
| RSS源 | `rssSources.json` | `rss_sources` | 全部字段 |
| 用户列表 | `users.json` | `users` | username, password, salt, token |
| 用户配置 | `userConfig.json` | `user_configs` | 全部 |
| 书籍封面 | `bookInfoCache/` | 文件拷贝 | 缓存文件 |
| 章节缓存 | `{bookDir}/{sourceMd5}.json` | 文件拷贝 | 目录缓存 |
| 章节正文 | `{bookDir}/{sourceMd5}/*.nb` | 文件拷贝 | 正文缓存 |

### 9.2 迁移方式

提供**三种迁移方式**：

#### 方式一：启动时自动检测迁移（推荐）
```
1. 服务启动
2. 检查 storage/data/ 是否存在 JSON 文件
3. 检查 SQLite 中对应表是否为空
4. 若JSON存在且SQLite为空 → 自动执行迁移
5. 迁移完成后标记 .migrated 文件，下次启动跳过
```

#### 方式二：命令行工具
```bash
# 指定原 storage 路径进行迁移
./openreader-rev migrate --from /path/to/reader-original/storage

# 仅迁移指定用户
./openreader-rev migrate --from ./storage --user default

# 预览模式（不实际写入）
./openreader-rev migrate --from ./storage --dry-run
```

#### 方式三：Web 界面触发
```
系统管理页 → 数据迁移 → 输入原 storage 路径 → 点击迁移 → 实时进度
```

### 9.3 迁移核心逻辑

```go
// migrate/migrate.go

type MigrationReport struct {
    BookSources int    `json:"bookSources"`
    Books       int    `json:"books"`
    BookGroups  int    `json:"bookGroups"`
    Bookmarks   int    `json:"bookmarks"`
    ReplaceRules int   `json:"replaceRules"`
    RssSources  int    `json:"rssSources"`
    Users       int    `json:"users"`
    Chapters    int    `json:"chaptersCopied"`
    Covers      int    `json:"coversCopied"`
    Errors      []string `json:"errors"`
}

func MigrateFromStorage(storagePath string, db *sql.DB) (*MigrationReport, error) {
    report := &MigrationReport{}

    // 1. 迁移书源
    sources, err := loadJSON[[]BookSource](filepath.Join(storagePath, "data", ns, "bookSource.json"))
    for _, s := range sources {
        db.Exec("INSERT INTO book_sources (...) VALUES (...)", s.Fields()...)
        report.BookSources++
    }

    // 2. 迁移书架 (★ 关键：保留阅读进度)
    books, err := loadJSON[[]Book](filepath.Join(storagePath, "data", ns, "bookshelf.json"))
    for _, b := range books {
        db.Exec("INSERT INTO books (...) VALUES (...)",
            b.BookUrl, b.Name, b.Author,
            b.DurChapterIndex, b.DurChapterPos,  // ← 阅读进度
            b.DurChapterTitle, b.DurChapterTime,
            b.Group, b.SortOrder,
            // ... 其他字段
        )
        report.Books++
    }

    // 3. 迁移书签 (★ 关键：保留书签位置)
    bookmarks, err := loadJSON[[]Bookmark](filepath.Join(storagePath, "data", ns, "bookmarks.json"))
    for _, bm := range bookmarks {
        db.Exec("INSERT INTO bookmarks (...) VALUES (...)",
            bm.BookUrl, bm.BookName, bm.BookAuthor,
            bm.ChapterIndex, bm.ChapterPos,  // ← 书签位置
            bm.ChapterName, bm.Content,
        )
        report.Bookmarks++
    }

    // 4. 迁移分组 (★ 关键：保留分组关系)
    groups, err := loadJSON[[]BookGroup](filepath.Join(storagePath, "data", ns, "bookGroups.json"))
    for _, g := range groups {
        db.Exec("INSERT INTO book_groups (...) VALUES (...)", g.Fields()...)
        report.BookGroups++
    }

    // 5. 拷贝章节缓存和正文文件 (不变，仅复制)
    copyDir(filepath.Join(storagePath, "data", ns), targetDataDir)

    // 6. 拷贝封面缓存
    copyDir(filepath.Join(storagePath, "cache"), targetCacheDir)

    return report, nil
}
```

### 9.4 迁移数据校验

迁移完成后自动进行数据完整性检查：

```go
func ValidateMigration(storagePath string, db *sql.DB) []string {
    // 1. 统计源JSON中的数量 vs SQLite中的数量
    // 2. 检查每个用户的书籍阅读进度是否完整
    // 3. 检查书签关联的书籍URL是否存在
    // 4. 检查分组ID引用是否有效
    // 5. 输出不一致报告
}
```

---

## 十、Docker 部署与卷挂载

### 10.1 多阶段构建 Dockerfile

```dockerfile
# 阶段1: 前端构建
FROM node:20-alpine AS web-builder
WORKDIR /web
COPY web/package.json web/yarn.lock ./
RUN yarn install --frozen-lockfile
COPY web/ ./
RUN yarn build

# 阶段2: Go编译
FROM golang:1.22-alpine AS go-builder
WORKDIR /app
COPY server/go.mod server/go.sum ./
RUN go mod download
COPY server/ ./
COPY --from=web-builder /web/dist ./embed/web/
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o openreader-rev .

# 阶段3: 运行时
FROM alpine:3.20
RUN apk add --no-cache ca-certificates tzdata
ENV TZ=Asia/Shanghai
WORKDIR /app
COPY --from=go-builder /app/openreader-rev .
COPY --from=go-builder /app/embed/application.yml .
RUN mkdir -p /app/storage /app/logs
EXPOSE 8080
ENTRYPOINT ["./openreader-rev"]
```

### 10.2 Docker Compose + 卷挂载

```yaml
# docker-compose.yml
version: "3.8"

services:
  reader:
    image: openreader-rev:latest
    container_name: reader-rev
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - READER_APP_SECURE=false
      - READER_SERVER_PORT=8080
    volumes:
      # 数据持久化 (书架/书源/进度/配置等所有数据)
      - ./storage:/app/storage

      # 日志
      - ./logs:/app/logs

      # ★ 本地书仓：书籍拖入此目录即可在Web界面浏览导入
      - ./localStore:/app/storage/localStore

      # ★ 自定义CSS (覆盖默认样式)
      - ./reader.css:/app/storage/assets/reader.css

      # ★ 自定义背景图
      - ./backgrounds:/app/storage/assets/default/background

      # ★ 上传的书籍文件持久化
      - ./uploads:/app/storage/assets/default/book

    # 可选：指定用户运行 (解决文件权限问题)
    # user: "1000:1000"
```

### 10.3 卷挂载详细说明

| 容器内路径 | 宿主机默认路径 | 用途 | 必须挂载 |
|-----------|--------------|------|---------|
| `/app/storage` | `./storage` | 所有数据（含SQLite DB） | **是** |
| `/app/storage/localStore` | `./localStore` | 本地书仓（放TXT/EPUB） | 推荐 |
| `/app/storage/assets/reader.css` | `./reader.css` | 自定义CSS | 可选 |
| `/app/storage/assets/*/background` | `./backgrounds` | 阅读背景图 | 可选 |
| `/app/storage/assets/*/book` | `./uploads` | 上传的本地书籍 | 可选 |
| `/app/storage/cache` | `./covers` | 封面缓存 | 可选 |
| `/app/logs` | `./logs` | 应用日志 | 推荐 |

### 10.4 本地书仓工作流

```
用户操作:
  1. docker-compose up -d                            ← 启动服务
  2. cp 斗罗大陆.txt ./localStore/             ← 把书籍放入书仓目录
  3. 打开 Web → 浏览书仓 → 看到"斗罗大陆.txt"   ← 点击即可导入书架
  4. 导入后书籍文件自动拷贝到用户数据目录           ← 书仓文件仍保留可二次导入

导出书架书籍:
  1. Web → 书籍管理 → 导出 → 选择 TXT/EPUB
  2. 导出文件保存在 ./exports/ 目录               ← 可以额外挂载为卷
```

### 10.5 SQLite 数据库位置

SQLite 数据库文件存放在容器内：
```
/app/storage/data/reader.db          # 主数据库
/app/storage/data/reader.db-wal      # WAL日志
/app/storage/data/reader.db-shm      # 共享内存
```

挂载 `./storage` 后，数据库文件会持久化到宿主机，容器重建也不会丢失数据。

---

## 十一、风险与应对

| 风险 | 影响等级 | 详细说明 | 应对措施 |
|------|---------|---------|---------|
| goja 不兼容 Rhino JS | **高** | 部分书源的JS规则使用了Rhino特有的Java互操作(如`new java.lang.String`)，goja无法执行 | 1) goja 完全实现 ES5.1，优先覆盖常用JS语法；2) 对纯JS逻辑规则完全兼容；3) 对涉及Java调用的规则提供Go端替代API |
| 编码检测准确性 | **中** | 某些网站使用非标准编码或混合编码 | 1) 三重检测 (Content-Type → meta标签 → chardet)；2) 允许书源指定 charset |
| EPUB格式多样性 | **中** | EPUB3规范复杂，各厂商实现差异大 | 优先支持标准EPUB2/3，逐步完善兼容 |
| 规则语法细节遗漏 | **高** | 原规则引擎实现非常复杂，部分边界情况可能遗漏 | 1) 完整阅读原AnalyzeRule/AnalyzeUrl源码逐行对照；2) 编写规则语法单元测试集；3) 用真实书源做兼容测试 |
| 并发竞争 | **中** | 文件存储在高并发场景下的数据竞争 | 文件锁 + 读写互斥锁 + 原子写(先写tmp再rename) |
| 前端重构工作量 | **中** | 原前端~20个组件，全部需要Vue3重写 | 优先实现核心组件(书架/阅读器/书源管理)，其余渐进 |
| 数据迁移完整性 | **高** | 用户可能有数百本书的阅读进度和书签，迁移丢失将严重影响体验 | 1) 迁移前自动备份原JSON至storage/backup/；2) 迁移后自动校验条数一致性；3) 提供 dry-run 预览模式 |
| SQLite数据库损坏 | **低** | 异常断电等极端情况下SQLite数据损坏 | 1) WAL模式大幅降低损坏概率；2) JSON文件作为备份始终同步写入；3) 定时VACUUM+BACKUP |
| SQLite锁竞争 | **中** | 多用户高并发下的SQLite写锁 | 1) WAL模式支持一写多读；2) 批量写入合并(书架扫描结果一次性写入)；3) 写操作通过channel串行化 |
| 中文分词效果差 | **中** | FTS5默认分词器对中文支持不佳导致搜索精度差 | 1) 集成gojieba中文分词作为FTS5自定义tokenizer；2) 提供拼音搜索辅助 |

---

## 十二、API 路由完整清单

所有路径保持 `/reader3/*` 不变：

### 系统
```
GET       /reader3/getSystemInfo
```

### 书源管理 (16个)
```
POST      /reader3/saveBookSource
POST      /reader3/saveBookSources
GET/POST  /reader3/getBookSource
GET/POST  /reader3/getBookSources
POST      /reader3/deleteAllBookSources
POST      /reader3/deleteBookSource
POST      /reader3/deleteBookSources
POST      /reader3/readSourceFile
POST      /reader3/readRemoteSourceFile
POST      /reader3/setAsDefaultBookSources
POST      /reader3/deleteUserBookSource
POST      /reader3/deleteBookSourcesFile
GET       /reader3/bookSourceDebugSSE
```

### 书籍管理 (37个)
```
GET       /reader3/getBookshelf
GET       /reader3/getShelfBook
POST      /reader3/saveBook
POST      /reader3/deleteBook
POST      /reader3/deleteBooks
POST      /reader3/getInvalidBookSources
GET/POST  /reader3/exploreBook
GET/POST  /reader3/searchBook
GET/POST  /reader3/searchBookMulti
GET       /reader3/searchBookMultiSSE
GET/POST  /reader3/getBookInfo
GET/POST  /reader3/getChapterList
GET/POST  /reader3/getBookContent
POST      /reader3/saveBookProgress
GET       /reader3/cover
GET/POST  /reader3/searchBookSource
GET/POST  /reader3/getAvailableBookSource
GET       /reader3/searchBookSourceSSE
GET/POST  /reader3/setBookSource
POST      /reader3/saveBookGroupId
POST      /reader3/addBookGroupMulti
POST      /reader3/removeBookGroupMulti
POST      /reader3/importBookPreview
POST      /reader3/refreshLocalBook
GET       /reader3/getTxtTocRules
POST      /reader3/getChapterListByRule
GET       /reader3/getBookGroups
POST      /reader3/saveBookGroup
POST      /reader3/deleteBookGroup
POST      /reader3/saveBookGroupOrder
GET       /reader3/cacheBookSSE
GET       /reader3/getShelfBookWithCacheInfo
POST      /reader3/deleteBookCache
GET/POST  /reader3/exportBook
GET/POST  /reader3/searchBookContent
```

### 本地书仓 (6个)
```
GET       /reader3/getLocalStoreFileList
GET       /reader3/getLocalStoreFile
POST      /reader3/deleteLocalStoreFile
POST      /reader3/deleteLocalStoreFileList
POST      /reader3/importFromLocalPathPreview
POST      /reader3/uploadFileToLocalStore
```

### 用户管理 (12个)
```
POST      /reader3/uploadFile
POST      /reader3/deleteFile
POST      /reader3/login
POST      /reader3/logout
GET       /reader3/getUserInfo
POST      /reader3/saveUserConfig
GET       /reader3/getUserConfig
GET       /reader3/getUserList
POST      /reader3/deleteUsers
POST      /reader3/addUser
POST      /reader3/resetPassword
POST      /reader3/updateUser
```

### WebDAV (7个)
```
GET       /reader3/getWebdavFileList
GET       /reader3/getWebdavFile
POST      /reader3/uploadFileToWebdav
GET/POST  /reader3/deleteWebdavFile
POST      /reader3/deleteWebdavFileList
POST      /reader3/restoreFromWebdav
POST      /reader3/backupToWebdav
```

### RSS (6个)
```
GET       /reader3/getRssSources
POST      /reader3/saveRssSource
POST      /reader3/saveRssSources
POST      /reader3/deleteRssSource
GET/POST  /reader3/getRssArticles
GET/POST  /reader3/getRssContent
```

### 替换规则 (5个)
```
GET       /reader3/getReplaceRules
POST      /reader3/saveReplaceRule
POST      /reader3/saveReplaceRules
POST      /reader3/deleteReplaceRule
POST      /reader3/deleteReplaceRules
```

### 书签 (5个)
```
GET       /reader3/getBookmarks
POST      /reader3/saveBookmark
POST      /reader3/saveBookmarks
POST      /reader3/deleteBookmark
POST      /reader3/deleteBookmarks
```

### 非API路由
```
GET       /health                      → 健康检查
GET       /simple-web                  → Kindle极简Web版 (纯HTML, 适配电子墨水屏)
GET       /simple-web/*                → simple-web子页面
GET       /*                           → Vue3 SPA (默认Web版)
GET       /assets/*                    → storage/assets/ 静态资源
GET       /epub/*                      → storage/data/ EPUB资源访问
```

---

> **总计：约 95+ 个API端点，需完整重构**

---

## 附录A：原项目代码行数统计

| 模块 | 文件数 | 估计行数 |
|------|-------|---------|
| YueduApi (路由+定时任务) | 1 | ~850 |
| BookController | 1 | ~3260 |
| BookSourceController | 1 | ~200 |
| RssSourceController | 1 | ~200 |
| UserController | 1 | ~300 |
| WebdavController | 1 | ~300 |
| ReplaceRuleController | 1 | ~100 |
| BookmarkController | 1 | ~100 |
| AnalyzeRule 引擎 | 5+ | ~1200 |
| AnalyzeUrl | 1 | ~450 |
| WebBook / BookInfo / BookList / BookChapterList / BookContent | 5 | ~1000 |
| LocalBook / Epub / Umd / Cbz | 5+ | ~1000 |
| Rss / RssParserByRule | 3 | ~400 |
| epublib 库 | ~50 | ~8000 |
| umdlib 库 | ~5 | ~800 |
| kxml2 库 | ~10 | ~3000 |
| 其他 (utils/help/config) | ~20 | ~3000 |

> **后端估算: ~21,000 行** (含第三方库)
> **核心逻辑估算: ~9,000 行** (不含纯库代码)

| 前端模块 | 文件数 | 估计行数 |
|---------|-------|---------|
| App.vue | 1 | ~400 |
| Index.vue (含子组件弹窗) | 1 | ~2000 |
| Reader.vue | 1 | ~800 |
| 组件 (20个) | 20 | ~5000 |
| 插件/工具 | 9 | ~800 |

> **前端估算: ~9,000 行**

## 附录B：重构后代码行数预估

| 模块 | Go | Vue3 | 说明 |
|------|-----|------|------|
| 规则引擎 | ~2000 | - | 最核心部分，需精心实现 |
| 模型/存储 | ~800 | - | Go结构体+JSON序列化 |
| Handler层 | ~2000 | - | 95+个端点 |
| Service层 | ~2500 | - | 业务逻辑 |
| 本地书籍 | ~800 | - | TXT/EPUB/UMD/CBZ |
| 工具/MW/定时 | ~1000 | - | |
| 前端核心 | - | ~3000 | Vue3重写 |
| 前端组件 | - | ~5000 | 20个组件 |
| **总计** | **~9,100** | **~8,000** | **~17,000行 (减少~40%)** |

Go 代码量减少主要得益：去除epublib/kxml2/umdlib等Java库的Go替代更精简；Gin框架比Spring Boot+Vert.x更简洁；Go语言本身更简洁。
