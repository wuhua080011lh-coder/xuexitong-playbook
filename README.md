# xuexitong-playbook · 学习通 / 超星自动化知识库

**仓库地址：<https://github.com/wuhua080011lh-coder/xuexitong-playbook>**

一个**纯静态、可离线浏览**的站点，加上一套基于**浏览器同源接口**的实操方法论。

- 站点镜像了 GitHub 上「学习通刷课 / 超星自动化」相关开源项目的**目录结构与要点摘要**（源码仅在本地镜像，不入库）；
- 方法论记录了从登录、任务点判定、章节测验、投票问卷、视频文档到风控边界的完整流程；
- 站点根目录提供 `AGENTS.md` / `llms.txt` / `manifest.json`，可直接交给 AI Agent 按方法论执行任务。

> **合规声明**：本项目仅供学习与技术交流。请遵守所在学校的规定与平台用户协议，**不得用于考试作弊、伪造签到、绕过监考或代刷牟利**。

---

## 目录结构

```
.
├── README.md                  # 本文件
├── fetch-report.md            # 每个仓库的下载渠道、状态、失败原因
├── data/
│   └── repos.json             # 仓库清单（结构化，机器可读）
├── docs/
│   ├── methodology/           # 公开方法论（8 篇）
│   └── repos/                 # 每个镜像仓库的要点摘要
├── site/                      # 纯静态站点（双击 index.html 即可打开）
│   ├── index.html             # 总览：搜索 / 分类 / 排序 / 筛选
│   ├── repo.html              # 仓库详情：摘要 / README / 源码树 / 文件查看
│   ├── methodology.html       # 方法论正文
│   ├── ai-guide.html          # 怎么让 AI 按站点执行任务
│   ├── AGENTS.md              # 给 AI Agent 的行为规则
│   ├── llms.txt               # 站点结构索引（llms.txt 约定）
│   ├── manifest.json          # 机器可读清单
│   ├── assets/                # CSS / JS（无 CDN、无外部字体）
│   ├── data/                  # 站点内联数据（JS 变量，兼容 file://）
│   └── repos/                 # 第三方仓库本地镜像（.gitignore，不入库）
├── tools/                     # 抓取 / 生成脚本（Node.js，仅本地使用）
└── legacy/                    # 历史占位页归档
```

---

## 怎么浏览站点

### 方式一：直接双击

双击 `site/index.html`，用浏览器打开即可。

站点所有数据都以内联 JS 变量的形式提供，**不发起任何外部网络请求**，因此 `file://` 协议下也能正常工作。

### 方式二：本地起一个静态服务器（推荐）

```bash
# Python
python -m http.server 8000

# 或 Python Launcher（Windows）
py -3 -m http.server 8000

# 或 Node
npx serve .
```

然后访问 <http://localhost:8000/site/>。

> 站点的「本地镜像」链接指向 `site/repos/<owner>__<name>/`，用静态服务器访问时可以直接点开原始文件。

---

## 方法论目录

| 文件 | 内容 |
| --- | --- |
| [01-原理总览](docs/methodology/01-原理总览.md) | 两条主流路线、整体流程、能力边界 |
| [02-环境与登录](docs/methodology/02-环境与登录.md) | 浏览器准备、登录态、课程定位、公共参数 |
| [03-数据结构与任务点](docs/methodology/03-数据结构与任务点.md) | `cards` 页、`mArg`、`job` 字段判定 |
| [04-章节测验全流程](docs/methodology/04-章节测验全流程.md) | 取卷、字体解码、选项 `data` 字母、提交与镜像节点 |
| [05-投票与问卷](docs/methodology/05-投票与问卷.md) | 活动定位、`doQuestion` 字段、已结束活动处理 |
| [06-视频与文档任务点](docs/methodology/06-视频与文档任务点.md) | 播放心跳、`enc` 校验、文档阅读 |
| [07-风控与合规](docs/methodology/07-风控与合规.md) | 频率纪律、验证码、合规边界 |
| [08-常见问题](docs/methodology/08-常见问题.md) | 报错对照与排查顺序 |

一句话版本：

> **`job` 有值 = 未完成；`job` 消失 = 已完成。** 提交类操作一次只做一项，做完立刻回查；状态不明就停，绝不重放。

---

## 给 AI Agent 用

把站点地址或本地目录交给 AI，并要求它：

1. 先读 `site/AGENTS.md`（行为规则与红线）；
2. 再读 `site/llms.txt`（站点结构）；
3. 然后按 `docs/methodology/` 的 01 → 08 顺序建立完整认知；
4. 动手前**只读**确认登录态与任务点状态，把未完成清单交给你确认；
5. 一次只处理一项，做完回查；遇登录失效 / 验证码 / 页面异常立刻暂停。

详见 [site/ai-guide.html](site/ai-guide.html)。

---

## 仓库镜像说明

`data/repos.json` 记录了镜像清单，每条包含：`full_name`、`owner`、`name`、`description`、`stars`、`language`、`license`、`updated_at`、`html_url`、`category`、`local_path`、`fetch_status`、`commit`。

**本仓库不包含任何第三方仓库的源码。** 原因：

- 各仓库许可协议不同（GPL-3.0 / MIT / AGPL / 未声明等），整包再分发需要逐一履行义务；
- 本项目只做「索引 + 摘要」，源码请到原仓库或本地镜像目录查看。

`site/repos/`、`site/data/repos/` 已在 `.gitignore` 中排除。摘要文件位于 `docs/repos/`，均标注了原仓库链接与许可协议。

抓取过程、每个仓库使用的下载渠道、跳过的目录与文件、失败原因，见 [fetch-report.md](fetch-report.md)。

---

## 本地重建

抓取与生成脚本位于 `tools/`，需要 Node.js 18+ 与 git：

```bash
node tools/fetch-meta.mjs   # 抓取元数据与搜索结果（GitHub API，未认证 60 次/小时）
node tools/mirror.mjs       # 多渠道镜像仓库到 site/repos/
node tools/report.mjs       # 生成 fetch-report.md
node tools/build.mjs        # 生成 data/repos.json 与站点数据
```

GitHub API 未认证配额为 60 次/小时，因此仓库内容下载全程走 `git clone` / `codeload` / 镜像加速站，不消耗 API 配额；只有元数据与搜索使用 API。

---

## 许可

- 本站点代码与方法论文档：**CC BY-NC-SA 4.0**（署名 - 非商业性使用 - 相同方式共享）；
- 第三方仓库内容：版权归原作者所有，遵守各自 LICENSE；
- 摘要为二次整理，不冒充原创。

---

## 致谢

感谢所有把实现开源出来的作者。方法论中的接口细节、字体解码思路与 `enc` 校验方式，均来自这些公开项目的阅读与实测。
