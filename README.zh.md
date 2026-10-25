<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/app-icon-dark.png">
    <img src="brand/app-icon.png" width="128" alt="ffmpeg-skill app icon">
  </picture>
</p>

<h1 align="center">ffmpeg-skill 中文版（ffmpeg-skill-zh）</h1>

<p align="center"><b>给你的编程 Agent 一个视频剪辑师。</b><br>
Claude Code、Cursor、Codex 或任意 MCP 客户端，用本地 FFmpeg 剪辑你的素材，然后自己检查输出。<br>
不用云服务 · 不要 API key · 纯 Python 标准库</p>

> **这是什么**：本仓库是 [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)（2.3k★，MIT）的非官方简体中文汉化版。安装说明、工作原理、设计原则等核心章节已译为中文；**Agent 运行时消费的 `SKILL.md`、`references/` 参考文档与全部脚本逐字节保留英文原文**，保证与上游行为完全一致（安装与更新也走上游 `npx ffmpeg-skill`，与本仓库无关）。翻译如有出入，以上游文档为准。同步基线：上游 2026-10 快照。汉化 by [@bayshier](https://github.com/bayshier)。

<p align="center">
  <a href="#快速开始"><b>快速开始</b></a> ·
  <a href="docs/demos.md">66 个前后对比演示</a> ·
  <a href="#工具一览">工具</a> ·
  <a href="#mcp">MCP</a> ·
  <a href="https://www.npmjs.com/package/ffmpeg-skill">npm</a> ·
  <a href="https://github.com/kajisho5/ffmpeg-skill">上游原文</a>
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/demos/captions_pop_karaoke.gif" alt="animated captions with a karaoke highlight"><br><sub><code>caption.py --animate pop --karaoke</code></sub></td>
    <td width="50%"><img src="docs/demos/reframe_crop.gif" alt="16:9 reframed to 9:16"><br><sub><code>fit.py --aspect 9:16 --fit crop</code></sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/demos/silence_removal.gif" alt="silence removed, timeline shorter"><br><sub><code>silence.py --threshold -35</code></sub></td>
    <td width="50%"><img src="docs/demos/loudness.gif" alt="waveform before and after loudness normalisation"><br><sub><code>loudness.py -I -14 --tp -1</code></sub></td>
  </tr>
</table>

左边是输入，右边是命令产出的结果。**[全部 66 组前后对比演示（每组附确切命令）→](docs/demos.md)**——全部由 `python3 demos/build.py` 从合成素材生成，每一帧你都可以自己复现。

`ffmpeg-skill` 是一个 [Agent Skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills)，面向 Claude Code、Cursor、Codex 以及一切读取 `SKILL.md` 的 Agent。它教会 Agent 一套固定工作流（**探测 → 尽量无损剪辑 → 检查 → 验证**），并附带 **42 个工具**，用 `ffmpeg` / `ffprobe` 干实际活：剪切、拼接、去静音、时长与画幅适配、字幕与卡拉OK、贴片与动效、HDR→SDR 与 LUT、音频清理与动态、带漂移修正的同步、多机位、响度、交付检查、整片项目渲染、批量文件夹。每个工具同时可作为 MCP 工具调用（`tools/list` 默认只广播核心 12 个以保持客户端上下文精简，设 `FFMPEG_SKILL_MCP_FULL=1` 列出全部 42 个；无论哪种方式，每个工具都能通过 `tools/call` 按名调用），整套工具由一份机器可读契约描述。

只要 `ffmpeg` 和 `python3` 在 PATH 上，它就能干活：离线，在你不想上传的素材上。

> **SPEC**（Self-Producing Execution Contract，自产出执行契约）：每个工具的 `input_schema`——契约与 MCP 工具定义中必须与 CLI 逐旗对应的部分——从不手工维护。它在运行时从定义 CLI 的同一个 `argparse` 解析器派生，任何漂移都会让 CI 构建失败。
> → [完整说明](#什么是-spec)

---

## 独立可用，也是生态的一环

**独立使用**时，这是一台本地 FFmpeg 引擎：探测 → 剪辑 → 验证，一条 `npx ffmpeg-skill` 别无其他。不要 API key、不要账号、不需要别的仓库。本节上下的全部内容描述的都是这个独立工具，你不读后面的生态部分也不影响任何功能。

**在 [kajisho5](https://github.com/kajisho5) 更大的视频生产生态**里，本仓库是「双手」：它剪切、度量、导出文件，并以结构化 JSON 汇报。它不决定剪哪里、交付物是否可过审、什么算精彩瞬间、字幕该写什么（用户的 cue 文本按原样烧录，绝不改写迁就时长）——这些是「大脑」的职责，站在引擎前面，而不是长在引擎里。

| 你想… | 用 |
|---|---|
| 立刻剪切 / 拼接 / 度量 / 导出一个文件 | **本仓库**（`ffmpeg-skill`），独立使用 |
| 决定剪切点、审批交付物、规划整支片子 | [`video-production-agent`](https://github.com/kajisho5/video-production-agent) / [`AI-video-production-OS`](https://github.com/kajisho5/AI-video-production-OS) |
| 在工作区构建类型化的剪辑图，不写裸 `ffmpeg` | [`video-editing-skill`](https://github.com/kajisho5/video-editing-skill) / [`audio-production-skill`](https://github.com/kajisho5/audio-production-skill) |
| 把 Remotion 动效（动效字幕、静音跳切、音频峰值动效）叠到真实录制上 | [`remotion-ffmpeg-skill`](https://github.com/kajisho5/remotion-ffmpeg-skill)：其 composition 的时长、fps、帧、静音、场景切点、音频峰值与节拍来自本仓库的 `probe.py`、`silence.py`、`scenes.py`；用 `check.py` 与 `look.py` 验证渲染，用 `overlay.py` 合成图层，经 `render.py --template` 交付 |

生态里的其他仓库——[`media-analysis-skill`](https://github.com/kajisho5/media-analysis-skill)、[`transcription-skill`](https://github.com/kajisho5/transcription-skill)、[`subtitle-skill`](https://github.com/kajisho5/subtitle-skill)、[`thumbnail-skill`](https://github.com/kajisho5/thumbnail-skill)、[`color-grading-skill`](https://github.com/kajisho5/color-grading-skill)、[`motion-graphics-skill`](https://github.com/kajisho5/motion-graphics-skill)、[`qc-skill`](https://github.com/kajisho5/qc-skill)——读取本仓库的 `contract --json`、各工具的 `--json` 输出与 `doctor`，方式与任何 Agent 框架相同；本仓库不反向调用它们。依赖是单向的。

---

**目录**
[独立与生态](#独立可用也是生态的一环) · [为什么](#为什么) · [快速开始](#快速开始) · [工作原理](#工作原理) · [设计原则](#设计原则) · [工具一览](#工具一览) · [音频是一等输入](#音频是一等输入) · [为 Agent 而生](#为-agent-而生) · [FAQ](#faq) · [FFmpeg 兼容性](#ffmpeg-兼容性) · [真实素材实测](#真实素材实测) · [安装](#安装) · [要求](#要求) · [开发](#开发) · [文档](#文档)

---

## 为什么

一个「懂 FFmpeg」的 Agent 照样会猜：假设帧率、选一个容器装不下的编码器、把只需要流复制的文件重新编码，然后不看结果就报告「完成」。这个技能把猜测拿掉：

- **真实文件优先。** 每个任务从 `probe.py` 开始；Agent 依据实测的时长、fps、分辨率、色彩与音频布局做决定，而不是文件名。
- **结构化工具，不是 shell 字符串。** 每个操作都是一个带类型化参数的脚本。任何东西都不经过 shell 跑；不接受调用方塞进来的 filter graph。
- **Agent 能读的契约。** `contract --json` 为每个工具声明：接受什么、写出什么、需要哪些 FFmpeg 组件、结果如何验证。MCP 接口由它派生。
- **执行后验证。** 结果会被 probe，按目标平台规格检查；画面变了还会生成联系表图目检。
- **本地优先。** 不上云、不要 API key、零 Python 依赖。可选的本地转写（装了 Parakeet 或 whisper 时）只被 `caption.py --transcribe` 与 `silence.py --filler --transcribe` 使用，绝非必需——两者也接受你已有的转写文本；都带 `--engine`/`--model`。引擎跑在你机器上，音频永不上传；模型权重首次运行时下载。

## 快速开始

```bash
# 1. 为 Claude Code 安装技能（Cursor: --cursor，Codex: --codex，三个都装: --all）
npx ffmpeg-skill

# 2. 检查机器：ffmpeg、ffprobe 与工具需要的每个 FFmpeg 组件
npx ffmpeg-skill doctor

# 3. （面向 Agent 框架）读机器可读契约
npx ffmpeg-skill contract --json | head -40
```

已装过？重跑 `npx ffmpeg-skill` 刷新 `~/.claude/skills/ffmpeg-skill`。副本不会自动更新。

`doctor` 的整体 `ok` 与单个工具的 `usable: no` 是两种信号：`ok` 只说明「所有工具共同需要」的东西不缺——macOS 上的 Homebrew 版 ffmpeg 可能整体 `ok` 而 `caption.py` 单独跑不了（缺 `subtitles` filter）——要看每个工具的答案，请查 `doctor --json` 的 `tools` 字段，别只看 `ok`。

然后跟你的 Agent 说：

> 「把 interview.mp4 保留 0:45–3:10 和 5:00–6:30，做成正好 60 秒的竖屏 Reels。」

Agent 会跑 `probe.py`、`cut.py --segments 0:45-3:10,5:00-6:30`、`fit.py --duration 60 --aspect 9:16 --fit crop`、`export.py --preset reels`、`check.py --platform reels` 和 `look.py`，然后汇报「final.mp4: 59.98 s, 1080×1920, 30 fps, AAC stereo」，附它目检过的联系表。

### 交付到平台

每个目的地一条命令，并把平台自身的 UI 纳入考量：

```bash
python3 $S/render.py talk.mp4 --template tiktok --cues cues.txt
```

它会填充内置的 `templates/tiktok.json`：9:16 裁切、字幕在 TikTok 描述栏之上逐词弹出并避开点赞列、−14 LUFS、`tiktok` 导出预设，以及对自己产出文件的一次 `check.py --platform tiktok`。内置模板覆盖 `tiktok`、`reels`、`shorts`、`youtube-shorts`、`youtube`、`x`、`linkedin`、`facebook`、`podcast`；`--template all`（或逗号分隔列表）从同一份剪辑渲染所有目的地，并写一张 `<name>_pack.md` 汇总表。`render.py --list-templates` 打印全部模板的画幅、限制与安全区。平台别名处处可用（`youtube-shorts` = `shorts`，`ig` = `reels`，`twitter` = `x`，`fb` = `facebook`）。

工具也可以脱离 Agent 独立用，任意 shell 里：

```bash
S=~/.claude/skills/ffmpeg-skill/scripts
python3 $S/probe.py input.mp4 --compact
python3 $S/fit.py input.mp4 --duration 60 --aspect 9:16 --dry-run    # 只打印计划，不执行
python3 $S/export.py input.mp4 --preset reels --json                 # 结构化结果 + 输出探针
```

## 工作原理

```mermaid
flowchart TD
    U[用户请求] --> A[AI Agent<br/>Claude Code · Cursor · Codex]
    A -->|读取| S[SKILL.md<br/>工作流、请求→工具映射、汇报格式]
    A -->|运行| T[结构化工具<br/>scripts/&lt;name&gt;.py，类型化 argparse 参数]
    T --> C[契约<br/>输入 schema · 角色 · 能力 · 验证策略]
    C --> D[能力探测<br/>doctor: available / missing / unknown]
    D --> F[FFmpeg 执行<br/>不过 shell，能流复制就流复制]
    F --> V[验证<br/>probe · check · look.py 联系表]
    V --> R[结构化结果<br/>--json: 状态、输出、命令、探针]
    R --> A
```

经 MCP 时，同一批工具通过一个自身不维护工具表的传输层到达：

```mermaid
flowchart LR
    M[MCP 客户端<br/>Claude Desktop · Cursor · 任意客户端] --> P[mcp/server.py<br/>stdio JSON-RPC]
    P -->|tools/list| C[契约派生的 ToolSpecs<br/>名称 · 顺序 · inputSchema]
    P -->|tools/call| T[scripts/&lt;name&gt;.py]
    C -.派生自.-> K[scripts/_contract.py]
    T -.由…描述.-> K
```

`tools/list` 的名称、顺序与 `inputSchema` 在启动时从每个工具的 argparse 解析器翻译而来——新增参数或新脚本无需改 `mcp/` 就会出现在 MCP 里。有一个测试会复制技能、增删改脚本、再读一次 `tools/list` 来证明这一点。

## 设计原则

这些是技能文件交给 Agent、再由代码强制执行的规则：

1. **先探测。** 没有工具凭文件名做决定。`probe.py` 在动剪刀之前测量时长、fps（含可变帧率检测）、分辨率、旋转、位深、HDR 格式（含杜比视界）、色彩标签与每一条音频流。
2. **能无损就无损。** `cut.py`、`join.py`、`loudness.py` 对不需要碰的视频流做流复制。只在必须时重编码：帧精确剪切、滤镜、格式变更，或关键帧超出容差。
3. **渲染前有计划。** 每个工具都带 `--dry-run`（打印 ffmpeg 命令行、不写任何东西）、`--plan FILE`（把 dry run 存成计划，输入带指纹，`render.py FILE` 稍后执行、输入变了就拒绝）、`--json`（结构化结果含输出探针）、`--fast`（预览画质）、`--progress`（百分比与 ETA）、`--timeout`（挂死的 ffmpeg 会被杀掉并报告，绝不无限等待）、`--overwrite`（覆盖既有输出前需显式同意）。有一个测试在假 ffmpeg 下对每个工具跑 `--dry-run`，断言没有发生任何 ffmpeg 调用、没有出现任何文件。
4. **机器可读契约。** `contract --json` 描述全部 42 个工具：从解析器生成的输入 schema、输出 schema、角色、必需与条件性 FFmpeg 能力、dry-run 支持、之后要跑的验证工具、是否需要目检，以及 `mutates_input: false`。
5. **契约派生的 MCP。** `mcp/server.py` 的 `tools/list` 从契约构建；工具名、顺序与 `inputSchema` 不可能与脚本漂移，有测试保证两者逐字节一致。
6. **能力探测。** `doctor` 读取 `ffmpeg -encoders / -filters / -bsfs`，在任务在 ffmpeg 内部失败之前，报告这套构建里工具需要的组件（libx264、libass、zscale、loudnorm、xfade…）哪些在。
7. **未知不等于缺失。** 当清单读不出来（解析器不认识的布局、ffmpeg 非零退出），受影响的能力标为 `unknown`：绝不标 `missing`，也绝不默默标 `available`。装了的滤镜不会被报缺失；失败的探测不会被算通过。
8. **验证结果。** 输出会被 probe；画面变了（字幕、贴片、裁切、调色、转场）Agent 会跑 `look.py` 目检 PNG。报告没有写出 `Look:` 行指向那张图就不算完成；纯音频任务写 `Look: not needed`。**「目检」指调用方 Agent 自己的视觉能力，不是本技能的功能**：`look.py` 只渲染 PNG；本仓库没有任何东西检测人脸、产品、主体或「有意思的片段」。裁切/reframe 需要保住画面特定部位时（`fit.py --fit crop --crop-x/-y`），是多模态 Agent 看着 PNG 选锚点——无视觉的调用方（脚本、看不见联系表的 CLI 用户）需要自己提供这个决定，默认是居中裁切。
9. **每份报告一个标签。** 完成是 `Done:`，失败或拒绝是 `Failed:`，部分完成是 `Done:` 并在 `Notes:` 里写明缺口——永远不会有第三种标签如 `Done (partially)`。
10. **保留原件。** 任何工具都不覆盖输入。输出默认为新文件 `<input>_<operation>.<ext>`；有测试在跑完后对每个输入做哈希校验。

## 工具一览

42 个公开工具，全部为 Python 3.9 标准库实现，全部带 `--help`、`--dry-run`、`--json`、`--plan FILE`、失败时非零退出并在 stderr 给出原因。按职能分组（**每个工具的完整参数表见英文原文 [Tools](https://github.com/kajisho5/ffmpeg-skill#tools) 章节与 `references/scripts.md`**）：

| 分组 | 工具（部分） |
|---|---|
| 探测与度量 | `probe.py`（时长/fps/分辨率/HDR/音频流）、`doctor`、`check.py`（交付合规）、`loudness.py`（LUFS 响度归一）、`silence.py`（静音检测/移除/填充）、`scenes.py`（场景检测与高光）、`stabilize.py`、`cropdetect.py` |
| 剪辑与组装 | `cut.py`（关键帧无损/帧精确）、`join.py`（拼接）、`fit.py`（时长与 9:16/1:1 画幅适配）、`speed.py`、`multicam.py`（多机位同步） |
| 字幕与贴片 | `caption.py`（SRT/ASS、逐词弹出、卡拉OK）、`overlay.py`（logo/文字/角标）、`subtitles` 烧录 |
| 调色与导出 | `color.py`（HDR→SDR、LUT）、`export.py`（平台预设）、`render.py`（项目文件整片渲染 + 平台模板）、`look.py`（联系表目检图） |

共享旗标（每个工具都有）：`--dry-run`；`--json`（输出路径、探针、执行过的命令）；`--json-brief`（精简版，约三分之一字节）；`--fast`（预览画质）；`--progress`；`--timeout`；`--overwrite`；`--plan FILE`。重编码类工具另收 `--hw`（Apple Silicon GPU 硬件加速）、`--codec h264|hevc|av1|prores` 与 `--quality N`。所有时间旗标接受秒、`mm:ss`、`hh:mm:ss.fff` 或 SMPTE `hh:mm:ss:ff`（可带 `@fps`）。

## 音频是一等输入

音频文件（wav/m4a/mp3/flac…）与视频同为输入：`loudness.py` 单独归一音频、`cut.py` 剪音频、`caption.py --transcribe` 从语音生成字幕（本地转写引擎，音频不上传）、`silence.py --filler` 移除口播填充词。外部麦克风与多机位同步（`sync.py`/`multicam.py`）带漂移修正。

## 为 Agent 而生

### 什么是 SPEC？

SPEC（Self-Producing Execution Contract，自产出执行契约）：每个工具的 `input_schema`——契约与 MCP 工具定义里必须与 CLI 逐旗对齐的部分——从不在代码旁边手工维护，而是在运行时从同一个 `argparse` 解析器派生，漂移即 CI 失败。

### 机器可读契约

`npx ffmpeg-skill contract --json` 为规划型 Agent 描述全部 42 个工具：输入/输出 schema、角色、FFmpeg 能力需求、验证工具、是否需要目检。跨仓库的能力 id（`ffmpeg-skill.cut`、`ffmpeg-skill.loudness`…）供上层生态消费。

### MCP

`mcp/server.py` 是 stdio JSON-RPC 服务器：`tools/list` 默认广播核心 12 个工具（保持客户端上下文精简），`FFMPEG_SKILL_MCP_FULL=1` 列全 42 个；每个工具都能经 `tools/call` 按名调用。任何 MCP 客户端（Claude Desktop、Cursor…）都能接，无需本技能的 Agent Skill 形态。

### 能力探测

`npx ffmpeg-skill doctor` 在任务失败之前报告这台机器的 ffmpeg 构建缺什么（编码器/滤镜/位流滤镜逐一核对）。

## FAQ

**能直接传裸 ffmpeg 参数或 filter_complex 吗？** 不能——这是设计决定：结构化工具才能被契约描述、被验证覆盖。见英文原文 FAQ。
**和 Remotion 比怎么样？** 互补：Remotion 做程序化动效，本仓库做本地素材的剪切度量与交付；生态里有 [`remotion-ffmpeg-skill`](https://github.com/kajisho5/remotion-ffmpeg-skill) 把两者接起来。
**能去掉烧录在画面里的字幕或 logo 吗？** 不能，这不属于本技能（那是 inpainting 问题）。
**会自动追踪人脸/主体做 reframe 吗？** 不会——`look.py` 出联系表，是看图的多模态 Agent 自己选裁切锚点（默认居中裁切）。
**用 GPU 编码吗？** Apple Silicon 上 `export.py --hw`（VideoToolbox）可选开启；默认软编码保证一致性。

完整问答见英文原文 [FAQ](https://github.com/kajisho5/ffmpeg-skill#faq)。

## FFmpeg 兼容性

CI 覆盖 FFmpeg **5.1 / 6.1 / 7.1 / 8 / 9**。`doctor` 会对本机构建逐一报告组件可用性。

## 真实素材实测

上游在 iPhone HDR、GoPro、DJI、屏幕录制、Zoom 录像等真实素材上做了端到端实测，记录见英文原文 [Tested on real footage](https://github.com/kajisho5/ffmpeg-skill#tested-on-real-footage) 与 `references/devices.md`。

## 安装

```bash
npx ffmpeg-skill          # Claude Code（Cursor: --cursor，Codex: --codex，全装: --all）
npx ffmpeg-skill doctor   # 机器体检
```

技能装到 `~/.claude/skills/ffmpeg-skill`（或对应目录）。也发布在 [npm](https://www.npmjs.com/package/ffmpeg-skill)。更新 = 重跑安装命令。

## 要求

- 本机安装 [FFmpeg](https://ffmpeg.org)（含 `ffprobe`）与 Python 3.10+（3.9 已弃用）；无云、无 API key、零第三方 Python 依赖
- 各工具需要的具体 FFmpeg 组件用 `npx ffmpeg-skill doctor --json` 查看

## 文档

- 英文原文（最全）：[上游 README](https://github.com/kajisho5/ffmpeg-skill) · [SKILL.md](https://github.com/kajisho5/ffmpeg-skill/blob/main/SKILL.md) · [全部演示](https://github.com/kajisho5/ffmpeg-skill/blob/main/docs/demos.md)
- 本仓库：`references/scripts.md`（42 个脚本的全部参数）、`references/gotchas.md`（坑大全）、`references/devices.md`（设备素材）、`docs/contract.md`（契约）——均保留英文原文

## 支持

上游仓库提 [issue](https://github.com/kajisho5/ffmpeg-skill/issues)；汉化问题请到 [本仓库](https://github.com/bayshier/ffmpeg-skill-zh/issues)提 issue。

## 许可证

MIT（见 [LICENSE](LICENSE)），版权归上游作者 kajisho5 所有；中文翻译 by [@bayshier](https://github.com/bayshier)。
