# novel-checkpoint（小说防吃书存档包）

把 Muse 用的 checkpoint + loader 逻辑移植到 Gemini，专门治长篇小说写到后面忘设定、吃书的问题：设定不靠模型记性，靠项目文件夹里的档案。

## 原理

- `设定集.md` 是锁定设定，与正文同等效力，冲突时以它为准
- `剧情存档.md` 是活文档：章节摘要、角色当前状态、时间线、伏笔登记表
- 写之前先读档复述（loader），每章写完同轮存档（checkpoint），伏笔有编号有回收状态

## 一键安装（Gemini CLI）

一条命令装好：

```text
gemini extensions install https://github.com/inl-xin/novel-checkpoint-kit
```

装完后在小说项目里把 `templates/` 里的两份模板拷到项目根目录，改名为 `设定集.md` 和 `剧情存档.md`，之后：

- 续写时先打 `/resume`，让它读档复述，确认无误再动笔
- 每章写完打 `/checkpoint`，强制它当场存档

## 用在 Gemini 网页版或 App（Gem 模式）

没有扩展机制时，把 `GEMINI.md` 的全文贴进一个 Gem 的指令框，再把两份模板作为知识文件上传。效果一样：规矩常驻，每次开新对话先让它读档复述。

## 注意

- 这套档案治的是「模型忘了」，治不了「模型偷懒不读」：每次续写坚持先 `/resume` 复述，复述错了当场纠正，比写完再改便宜得多。
- 已有小说要中途上这套：先让 Gemini 通读已有章节，一次性把设定集和剧情存档补建出来，再开始续写。
