<!--
  Sweety W 的 GitHub 主页 README
  参考 / 使用的开源项目：
  - rahuldkjain/github-profile-readme-generator  主页 README 结构参考
  - kyechan99/capsule-render                     顶部 / 底部动态横幅
  - DenverCoder1/readme-typing-svg               打字机标语
  - tandpfun/skill-icons                         技术栈图标
  - anuraghazra/github-readme-stats              GitHub 数据 / 常用语言卡片
  - DenverCoder1/github-readme-streak-stats      连续贡献卡片
  - vn7n24fzkq/github-profile-summary-cards      个人贡献总览卡片
  - Platane/snk                                  贡献贪吃蛇（GitHub Actions 自动生成）
-->

<div align="center">
  <img class="avatar" src="https://github.com/wangcyuyan.png?size=240" width="112" height="112" alt="Sweety W 的头像" />
  <br/><br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=190&section=header&text=Sweety%20W&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Code%20%C2%B7%20Build%20%C2%B7%20Learn&descSize=16&descAlignY=56" width="100%" alt="Sweety W banner" />
  <br/><br/>
  <a href="https://github.com/wangcyuyan">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=3B82F6&center=true&vCenter=true&width=620&height=45&lines=Hi%2C+I%27m+Sweety+W+%F0%9F%91%8B;Build+things+that+actually+work.;Python+%C3%97+TypeScript+%C3%97+Electron;Keep+learning%2C+keep+shipping." alt="Typing SVG" />
  </a>
  <p>
    你好，我是 <b>Sweety W</b> —— 一个喜欢把想法做成「能跑起来的东西」的开发者。<br/>
    主力 <b>Python</b> / <b>TypeScript</b>，最近沉迷 <b>Electron</b>、<b>AI Agent</b> 与实用小工具。
  </p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,ts,js,electron,html,css,java,androidstudio,git,github,vscode,windows,pytorch,ubuntu,linux,bash,powershell,firefox&perline=18&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py,ts,js,electron,html,css,java,androidstudio,git,github,vscode,windows,pytorch,ubuntu,linux,bash,powershell,firefox&perline=18&theme=light" />
    <img src="https://skillicons.dev/icons?i=py,ts,js,electron,html,css,java,androidstudio,git,github,vscode,windows,pytorch,ubuntu,linux,bash,powershell,firefox&perline=18&theme=light" alt="Tech Stack" />
  </picture>
</div>

## 🙋 关于我

- 🧰 技能点亮：**Python · TypeScript · Electron · PyTorch · Linux 自动化**
- 🧪 喜欢把重复的事交给脚本：采集、整理、总结、提醒
- 🧠 用长期知识库 + 三阶段阶梯法，让每个项目都比上一个更省力
- 💡 相信「能跑起来的想法，才算真的想法」
- 💬 欢迎交流 AI 小工具、桌面应用与自动化
- ⭐ 如果某个项目对你有帮助，欢迎点个 Star 支持一下

## 🚀 精选项目

### 📥 douyin-favorites-harvest

<table>
  <tr>
    <td width="100%" valign="top">
      <p><b>抖音收藏 / 博主内容提取与分级总结</b> —— 把收藏或指定博主的图文、视频，变成一份带 🌟🌟🌟 / 🌟🌟 / 🌟 分级与行动建议的《分析总结.md》。</p>
      <ul>
        <li><b>Firefox 自主扫码登录</b>：独立会话，用抖音 App 亲自扫码；<b>不读取、不复用</b>系统浏览器 Cookie 或旧登录态</li>
        <li><b>图文 / 视频通吃</b>：图文逐字提取 + 配图 + 可选 OCR；视频经 <b>faster-whisper</b> 内置语音转写，自动识别并跳过占位音频</li>
        <li><b>抗风控与断点续跑</b>：接口顺序采集、暖场节流、失败冷却重试、已处理条目自动跳过</li>
        <li><b>验证闭环</b>：覆盖率、正文质量、占位词、编码、分级与分析建议逐项过闸，不过关不交付</li>
        <li><b>可复用的 Agent Skill</b>：SKILL.md + 确定性脚本 + 20 条真实踩坑记录，支持 Codex / Claude Code / WorkBuddy 等能读 SKILL.md 的代理</li>
      </ul>
      <p>
        <a href="https://github.com/wangcyuyan/douyin-favorites-harvest"><b>👉 查看项目</b></a> ｜
        <a href="https://github.com/wangcyuyan/douyin-favorites-harvest/blob/main/SKILL.md">SKILL.md</a> ｜
        <a href="https://github.com/wangcyuyan/douyin-favorites-harvest/releases">Release</a>
      </p>
      <p><code>Python</code> <code>Playwright Firefox</code> <code>faster-whisper</code> <code>Agent Skill</code> <code>MIT</code></p>
    </td>
  </tr>
</table>

### 📅 daily-apk

<table>
  <tr>
    <td width="100%" valign="top">
      <p><b>每日一思</b> —— 每天两页：一页心理学，一页毛选。自动生成、离线可用的每日阅读 PWA / Android WebView 壳。</p>
      <ul>
        <li><b>每日自动更新</b>：GitHub Actions 定时生成内容并发布到 GitHub Pages，打开即看当天最新</li>
        <li><b>双端体验</b>：浏览器直接访问，或安装 Android APK；壳与内容分离，装一次持续更新</li>
        <li><b>离线可用</b>：Service Worker 缓存 + 离线兜底语料，断网也有内容可读</li>
        <li><b>可回溯</b>：每日数据带归档与 JSON 校验，支持切换日期回看</li>
      </ul>
      <p>
        <a href="https://wangcyuyan.github.io/daily-apk/"><b>🌐 在线体验</b></a> ｜
        <a href="https://github.com/wangcyuyan/daily-apk/releases/latest"><b>⬇️ 下载 APK</b></a> ｜
        <a href="https://github.com/wangcyuyan/daily-apk"><b>查看源码</b></a>
      </p>
      <p><code>Python</code> <code>JavaScript PWA</code> <code>Android WebView</code> <code>GitHub Pages</code> <code>MIT</code></p>
    </td>
  </tr>
</table>

### 🧭 git-visualizer

<table>
  <tr>
    <td width="100%" valign="top">
      <p><b>AI 时代 Git 可视化学习站点</b> —— 把“看不见摸不着”的 Git 过程做成可看、可点、可回放的页面：11 幕剧本、四格子流水线、分支图、回滚实验室、worktree 与 Issue/PR 协作闭环，并支持本机真实 Git 仓库只读查看。</p>
      <ul>
        <li><b>11 幕 37 步剧本</b>：从 <code>git init</code> 到 Issue/PR 合并关闭，覆盖视频全部知识点</li>
        <li><b>可视化回放</b>：工作区 → 暂存区 → 提交历史 → 远端仓库四格子状态流转</li>
        <li><b>真实仓库只读</b>：本地服务读取本机 Git 仓库，不修改原仓库</li>
        <li><b>在线 + 本地双形态</b>：GitHub Pages 在线体验；本地双击 <code>start.bat</code> 读取自己的仓库</li>
      </ul>
      <p>
        <a href="https://wangcyuyan.github.io/git-visualizer/"><b>🌐 在线体验</b></a> ｜
        <a href="https://github.com/wangcyuyan/git-visualizer"><b>查看源码</b></a>
      </p>
      <p><code>React</code> <code>TypeScript</code> <code>Vite</code> <code>React Flow</code> <code>Git</code> <code>MIT</code></p>
    </td>
  </tr>
</table>
### 📦 更多项目

- 🐟 [ToastFish-KaoYan1000](https://github.com/wangcyuyan/ToastFish-KaoYan1000) —— 考研英语背单词小工具
- 🐾 [xiaoxiaoyan-desktop-pet](https://github.com/wangcyuyan/xiaoxiaoyan-desktop-pet) —— Electron AI 桌面宠物

## 🧠 我的工作法 · 来自长期知识库

> 把踩过的坑沉淀成可复用的方法，让每个项目都比上一个更省力。

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📚 长期记忆知识库</h3>
      <p>把跨工具通用的认知沉淀成「外置大脑」，而不是每次都从零解释。</p>
      <ul>
        <li><b>八类归档</b>：档案 / 偏好 / 项目 / 知识 / 技能 / 提示词 / 决策 / 复盘，全部双向链接</li>
        <li><b>主动学习</b>：认可的方法 → 技能；纠正的问题 → 规则；明确的偏好 → 记忆</li>
        <li><b>持续维护</b>：每日整理 + 每周复盘，防止知识库腐化</li>
      </ul>
      <p><code>Markdown</code> <code>双向链接</code> <code>Personal Agent</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🪜 三阶段阶梯法</h3>
      <p>做「提取 → 分析总结 → 验证」类 AI 工作流的通用方法。</p>
      <ul>
        <li><b>菜谱化 Skill</b>：先亮默认约定与必问清单，再写清踩坑背景</li>
        <li><b>确定性脚本</b>：把可重复的部分交给代码，支持断点续跑与风控退避</li>
        <li><b>机械验证闭环</b>：覆盖率 / 正文质量 / 占位词 / 编码 / 分级建议逐项过闸，不过即失败</li>
      </ul>
      <p><code>AI Workflow</code> <code>Agent Skill</code> <code>Quality Gate</code></p>
    </td>
  </tr>
</table>

### 🧰 更多可复用沉淀

- 🐧 **Ubuntu 24.04 全自动部署**：xorriso 全量重制 ISO + autoinstall 配置，预置账户、中文环境与 VirtualBox 增强组件，全程零手动步骤。
- 🎯 **交付纪律**：先出方案再执行；交付物是用户要的结果，而不是流水线的中间产物；每条结论都附可复核的实测证据。

## 🧭 探索方向

- 📡 **调制识别**：基于 RML2016.10a 的通信信号调制识别，技术栈 PyTorch + Transformer，补强机器学习实战能力。
- 🤖 **Personal Agent**：长期记忆系统、每日自动化与知识沉淀，让 AI 越用越顺手。
- 🐧 **Linux 与虚拟化**：Ubuntu 全自动部署与可重复环境，把重复劳动交给脚本。

## 📊 GitHub 数据

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=wangcyuyan&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&rank_icon=github&locale=cn" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=wangcyuyan&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&locale=cn" alt="Top Languages" />
</div>
<br/>
<div align="center">
  <img src="https://streak-stats.demolab.com?user=wangcyuyan&theme=tokyonight&hide_border=true&locale=zh-hans&date_format=Y.n.j" alt="GitHub Streak" />
</div>
<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=wangcyuyan&theme=tokyonight" width="100%" alt="Profile Summary" />
</div>

## 🐍 贡献贪吃蛇

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wangcyuyan/wangcyuyan/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wangcyuyan/wangcyuyan/output/snake.svg" />
    <img alt="GitHub 贡献贪吃蛇" src="https://raw.githubusercontent.com/wangcyuyan/wangcyuyan/output/snake.svg" />
  </picture>
  <br/>
  <sub>贪吃蛇由 GitHub Actions 每 12 小时自动更新 · Powered by <a href="https://github.com/Platane/snk">Platane/snk</a></sub>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer&text=Thanks%20for%20visiting!&fontSize=22&fontColor=ffffff&animation=fadeIn&fontAlignY=70" width="100%" alt="footer" />
</div>
