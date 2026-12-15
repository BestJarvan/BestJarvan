<div align="center">

<a href="https://github.com/BestJarvan">
  <img src="https://github.com/BESTJARVAN/BESTJARVAN/raw/text/typing.svg" alt="Hello, I'm Yahui Jiang" />
</a>

<p>
  <a href="https://jiangyh.cn/"><img src="https://img.shields.io/badge/Blog-jiangyh.cn-0f766e?style=flat-square&logo=astro&logoColor=white" alt="Blog" /></a>
  <a href="mailto:j532547613@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20me-2563eb?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/BestJarvan"><img src="https://img.shields.io/github/followers/BestJarvan?label=Followers&style=flat-square&logo=github" alt="GitHub followers" /></a>
  <a href="https://tokscale.ai/u/BestJarvan"><img src="https://img.shields.io/badge/AI%20coding-Tokscale-0ea5e9?style=flat-square" alt="Tokscale AI coding stats" /></a>
</p>

<p><i>Frontend architect · AI-native engineer · Tool builder</i></p>

</div>

<picture>
  <img align="right" width="34%" src="https://fastly.jsdelivr.net/gh/BestJarvan/pic-imgs/imgs/202303221702310.gif" alt="Pixel art animation" />
</picture>

## 👋 About me

I design frontend systems that stay understandable after the first release — clear boundaries, explicit contracts, useful observability, and delivery workflows that the team can trust.

In the AI era, I treat coding agents as an engineering system rather than autocomplete. I use **agent harnesses** to turn requirements into executable plans, keep repository context and constraints visible, delegate bounded tasks, and verify every change with tests, diffs, and review. The goal is not to write more code; it is to make better technical decisions and shorten the path from idea to reliable software.

- 🏗️ **Architecture** — frontend platforms, modularization, design systems, performance, and observability
- 🧭 **Problem solving** — production issues shipped with numbers: 20-page PDFs 20s → 680ms, polling replaced by SSE, sourcemap pipeline for error tracing
- 🤖 **AI-native workflow** — agent harnesses, context engineering, spec → plan → implement → verify
- 🧰 **Tooling** — Vue / React / TypeScript, Node.js, CLI automation, and cross-platform apps
- ✍️ **Writing** — practical notes on my [blog](https://jiangyh.cn/) (中文)
- 🏍️ **Outside work** — motorcycles, travel, movies, and games

## 💼 Selected projects

| Project | What it solves |
| :--- | :--- |
| [utils-tools](https://github.com/BestJarvan/utils-tools) ![stars](https://img.shields.io/github/stars/BestJarvan/utils-tools?style=flat-square&color=0f766e) | Frontend utility collection with an [online playground](https://www.jiangyh.cn/utils-tools/) |
| [webpack-upload-sourcemap-plugin](https://github.com/BestJarvan/webpack-upload-sourcemap-plugin) | Uploads source maps to the cloud at build time, so production errors resolve to real stack traces |
| [maa-notify](https://github.com/BestJarvan/maa-notify) | Parses MAA logs to judge each task success/failure, pushes to a Feishu bot; ships a macOS menu-bar app with auto start/stop |
| [rule-engine](https://github.com/BestJarvan/rule-engine) + [helper-cli](https://github.com/BestJarvan/helper-cli) | Rule engine with a React visual builder and CLI workflow |

## 🤖 How I work with AI

```
Requirement ──▶ Spec ──▶ Agent harness ──▶ Implement ──▶ Verify
                 ▲                                          │
                 └───────────── iterate ───────────────────◀┘
```

Every step is engineered, not prompted blindly: requirements become specs, specs become bounded agent tasks, and nothing lands without tests and a reviewable diff. I instrument my own AI usage — the loop above is measurable on [Tokscale](https://tokscale.ai/u/BestJarvan).

## 🧯 Problems I've solved

| Problem | Approach & result | Write-up |
| :--- | :--- | :---: |
| 20-page PDF generation took 20s+ and requests timed out | Traced the regression to a Chromium 119 bug, pinned the kernel version → **20s → 680ms (~30×)** | [笔记](https://jiangyh.cn/2023/12/28/node/puppeteer-pdf/index.html) |
| Production errors impossible to locate (tests can't cover 100%) | Self-built monitoring: Webpack plugin uploads sourcemaps + Performance API + SendBeacon collection | [笔记](https://jiangyh.cn/2024/02/26/js/monitor/index.html) |
| Global message center short-polling flooded the network | Replaced short-polling with SSE + Visibility API | [笔记](https://jiangyh.cn/2023/12/10/js/sse/index.html) |
| Puppeteer Chromium download failed on servers | Domestic mirror + `PUPPETEER_DOWNLOAD_BASE_URL` environment variable solution | [笔记](https://jiangyh.cn/2023/09/19/node/puppeteer/index.html) |

## 🧩 Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=vue,react,ts,js,nodejs,python,html,css,git,github,webpack" alt="Tech stack: Vue, React, TypeScript, JavaScript, Node.js, Python, HTML, CSS, Git, GitHub, Webpack" />
</p>

## ✏️ Writing

| Article | Date |
| :--- | :---: |
| [puppeteer 生成 pdf 加载动态网络图片](https://jiangyh.cn/2024/04/10/node/axios-img/) | 2024-04-10 |
| [Web API - ResizeObserver 详解](https://jiangyh.cn/2024/03/15/js/ResizeObserver/) | 2024-03-15 |
| [前端错误监控平台搭建](https://jiangyh.cn/2024/02/26/js/monitor/index.html) | 2024-02-26 |
| [Puppeteer 生成 PDF 卡顿解决方案](https://jiangyh.cn/2023/12/28/node/puppeteer-pdf/index.html) | 2023-12-28 |
| [SSE + Visibility API 在项目中的应用](https://jiangyh.cn/2023/12/10/js/sse/index.html) | 2023-12-10 |

<p align="right"><a href="https://jiangyh.cn/">更多文章 →</a></p>

## 📊 GitHub at a glance

<div align="center">
  <a href="https://github.com/BestJarvan">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=BestJarvan&show_icons=true&theme=tokyonight&hide_border=true" />
      <source media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)" srcset="https://github-readme-stats.vercel.app/api?username=BestJarvan&show_icons=true&theme=default&hide_border=true" />
      <img height="180" src="https://github-readme-stats.vercel.app/api?username=BestJarvan&show_icons=true&theme=default&hide_border=true" alt="GitHub statistics" />
    </picture>
  </a>
  <a href="https://github.com/BestJarvan">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs?username=BestJarvan&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" />
      <source media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)" srcset="https://github-readme-stats.vercel.app/api/top-langs?username=BestJarvan&layout=compact&langs_count=8&theme=default&hide_border=true" />
      <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs?username=BestJarvan&layout=compact&langs_count=8&theme=default&hide_border=true" alt="Most used languages" />
    </picture>
  </a>
</div>

## 🤖 AI coding footprint

Tokscale tracks my local AI coding usage and publishes aggregated, non-content usage statistics. [View my Tokscale profile →](https://tokscale.ai/u/BestJarvan)

<div align="center">
  <a href="https://tokscale.ai/u/BestJarvan">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://tokscale.ai/api/embed/BestJarvan/svg?template=graph&color=teal&theme=dark&period=all" />
      <source media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)" srcset="https://tokscale.ai/api/embed/BestJarvan/svg?template=graph&color=teal&theme=light&period=all" />
      <img src="https://tokscale.ai/api/embed/BestJarvan/svg?template=graph&color=teal&theme=light&period=all" alt="Tokscale AI coding statistics" />
    </picture>
  </a>
</div>

<div align="center">
  <sub>Thanks for stopping by — feel free to <a href="mailto:j532547613@gmail.com">say hello</a>.</sub>
</div>
