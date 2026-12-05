# AI Task Board · 本机 AI 工作任务看板

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4)](https://github.com/AiHarryone/ai-taskboard)
[![Python](https://img.shields.io/badge/python-3.10%2B-3776ab)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![No Cloud](https://img.shields.io/badge/cloud-none-brightgreen)](https://github.com/AiHarryone/ai-taskboard)
[![Local Only](https://img.shields.io/badge/runs%20on-127.0.0.1-blueviolet)](https://github.com/AiHarryone/ai-taskboard)

**一个只跑在自己电脑上的任务看板，专门用来管「我有好几个 AI 在替我干活，到底谁在做什么」。**

A local-only task board for people who run multiple coding agents (pi, Claude Code, Codex, Gemini CLI, Qwen, OpenCode, DeepSeek Harness…). One card per task, one click into the right agent's window.

![看板截图](docs/screenshot.png)

---

## 你可能也遇到过

- 装了五六个编码 agent，每天开一堆窗口，**过两天就忘了哪个任务做到哪一步**
- 想接着昨天的活，得翻半天聊天记录才知道上次停在哪
- 任务在 pi 里做到一半，想换 Claude Code 接着做，**上下文全丢了**
- 后台跑着脚本、计划任务、每天更新的东西，**没有一个地方能一眼看全**

这个看板就是解决这个：任务写成卡片，卡片上写着"进度 / 今天做了什么 / 下一步"，点一下直接进对应 agent 的窗口，它会先读这张卡片再干活。

## 它能做什么

| 能力 | 说明 |
|---|---|
| 🗂 **任务卡片墙** | 按状态分组（进行中 / 等待外部 / 卡住 / 已完成…），一眼看清全部 |
| 🎯 **每个任务绑定 agent** | 卡片上直接写"在 Claude Code 上做"，点「打开对话」就开它的窗口 |
| 🔄 **换 agent 不丢进度** | 进度写在卡片里，换人接手时生成交接单，新 agent 读一遍就能接上 |
| ⭐ **星标置顶** | 关键任务固定在组内第一位，且**不允许误删** |
| 🏷 **手动/自动归类** | 一键把任务挪到别的类别，也能就地新建类别；不确定时让它按内容自动判断 |
| ➕ **建完就开干** | 新建任务时选好 agent，创建完直接弹出那个 agent 的窗口 |
| 🔍 **自动发现本机 agent** | 每次启动重扫一遍，新装的工具自动出现，卸掉的自动变灰 |
| 🔒 **纯本地** | 只监听 `127.0.0.1`，没有账号、没有云、没有遥测 |

## 支持的 agent

**能直接进对话（命令行）**：pi · Claude Code · Codex · Gemini CLI · Qwen Code · OpenCode · Aider · DeepSeek Harness

**只能打开应用（GUI）**：豆包工作、WorkBuddy、Trae CN、TRAE SOLO，以及你自己在配置里加的任何 exe
（这类没有命令行入口，看板会启动应用并把任务说明复制到剪贴板，进去 `Ctrl+V` 就贴上）

没装的会自动灰掉，不会让你点了才报错。

![换 AGENT](docs/screenshot-agents.png)

## 快速开始

需要 Windows + Python 3.10+（用 `py` 启动器）。Node.js 只在你要用 Codex / Gemini 这类 CLI 时才需要。

```bash
git clone https://github.com/AiHarryone/ai-taskboard
cd ai-taskboard
```

**双击 `dash-open.cmd`** —— 它会启动服务、在后台扫一遍本机 agent、打开 <http://127.0.0.1:8765/>。

想要桌面图标：右键 `dash-open.cmd` → 发送到 → 桌面快捷方式。

也可以手动跑：

```bash
py -X utf8 dash_server.py     # 起服务
py -X utf8 agent_scan.py      # 只扫 agent，终端出表
```

## 配置

第一次运行会自动生成 `~/.taskboard/config.json`：

```json
{
  "data_dir": "~/.taskboard/data",
  "tmp_dir": "~/.taskboard/tmp",
  "port": 8765,
  "dsh_bin": "~/.dsh/app/node_modules/@deepseek-ai/dsh/lib/bin.js",
  "apps": {
    "doubao": { "label": "豆包工作", "exe": "C:/path/to/DoubaoWork.exe" }
  }
}
```

- `data_dir`：`tasks.json`（任务台账）、`agents.json`（扫描结果）放这里
- `tmp_dir`：打开对话时生成的交接单 `open-<id>.txt` 和启动脚本 `open-<id>.cmd`
- `apps`：你自己的 GUI agent，键名随意，`exe` 不存在就不显示
- 改完双击一次快捷方式生效

## 换 agent 之后，工作能接上吗

能，靠**文件交接**，不是会话记忆搬家 —— 不同 agent 之间没有共享上下文，这点任何工具都做不到。

1. 卡片上的 `进度 / 今天 / 下一步 / 相关文件 / 日志` 就是交接单，存在 `tasks.json` 里
2. 点「打开对话」时生成 `tmp_dir/open-<id>.txt`：交接单 + 一句"先读这份说明再继续"
3. 新 agent 在窗口里能看到这个文件路径，读一下就知道干到哪、下一步做什么
4. 干完把 `progress/today/next/status` 更新回 `tasks.json`，看板刷新就同步

想让交接更准：`next` 写具体动作（"写完第 20 章存 ch020.md，先别发布"），别写"继续推进"。

## 任务数据长什么样

`tasks.json` 是唯一状态源，纯 JSON，手改也行：

```json
{
  "updated": "2026-12-05 17:10",
  "categories": ["每周更新"],
  "tasks": [
    {
      "id": "novel",
      "title": "每天更新一章小说",
      "platform": "写作平台",
      "status": "每天更新中",
      "progress": "已发 17 章 / 3.5 万字",
      "today": "第 17 章已发布",
      "next": "明天发第 18 章",
      "deadline": "2026-12-07",
      "files": "D:/work/novel",
      "agent": "pi",
      "star": true
    }
  ],
  "archived": []
}
```

文件写坏了也不怕：服务会把它改名成 `.broken.json`，再用空台账继续跑。

## 安全说明

- 只绑 `127.0.0.1`，局域网里别人访问不到
- 所有写操作校验 `Host` 与 `Origin`，跨站页面调不动你的接口
- 任务文本进 HTML 前统一转义（防 XSS）
- 拼进 `.cmd` 的文字会剔除 `& | < > ^ % " \``（防命令注入）
- `tasks.json` 用"临时文件 + 原子替换"并加锁，并发写不会写坏
- 删掉的任务进 `archived`，不是真删；星标任务禁止删除

## 常见问题

**Q：能装在 Mac / Linux 上吗？**
暂时不行，启动脚本用了 cmd / schtasks / PowerShell。核心逻辑（Python + 标准库）是跨平台的，欢迎 PR。

**Q：能多台电脑同步吗？**
把 `data_dir` 放到网盘目录就行，没有别的同步机制。

**Q：会把我任务内容传到网上吗？**
不会。整个程序没有任何出网请求，你可以拔网线用。

**Q：为什么不用现成的任务管理工具？**
Notion / Todoist 不知道"pi"和"Claude Code"是什么，也没法帮你开窗口。这个工具的全部价值就在这层桥接上。

## 路线图

- [ ] macOS / Linux 支持
- [ ] 任务拖拽换分组
- [ ] 每个任务的运行日志侧栏
- [ ] 导入 Claude Code / Codex 的历史会话，自动生成任务卡

## 参与

Issue、PR、想法都欢迎。这是个自己用着顺手才做出来的小工具，最想要的是"你用它时哪里别扭"的反馈。

## License

MIT © ai-taskboard contributors
