# AI 视觉生成资源榜 · AI Visual Generation Index

> 收罗并展示目前 **AI 生图 / 生视频** 领域的工具、模型与平台资源，按 **热度** 与 **实用性** 制作排名榜，**每日自动检索新资源、自动收录进榜并刷新全站数据**。
>
> **本项目只做整理归纳与展示：不托管、不下载、不分发任何模型权重、数据集或素材，全部资源仅提供官方超链接。**

[![每日自动更新榜单](https://github.com/Rythonme/ai-visual-gen-index/actions/workflows/weekly-update.yml/badge.svg)](https://github.com/Rythonme/ai-visual-gen-index/actions/workflows/weekly-update.yml)
[![部署榜单网站](https://github.com/Rythonme/ai-visual-gen-index/actions/workflows/pages.yml/badge.svg)](https://github.com/Rythonme/ai-visual-gen-index/actions/workflows/pages.yml)
![收录资源](https://img.shields.io/badge/收录-90%2B%20项-blue)
![许可](https://img.shields.io/badge/license-MIT%20%2F%20CC%20BY%204.0-green)

🌐 **在线榜单网站（GitHub Pages）**：<https://rythonme.github.io/ai-visual-gen-index/>
📊 **项目进展看板**：[docs/kanban.html](docs/kanban.html) ｜ 🗂 **每周报告**：[reports/README.md](reports/README.md)

---

## 一、这个项目解决什么

AI 生图 / 生视频的工具、模型、平台迭代极快，信息散落在 GitHub、Hugging Face、官网、评测榜和社区里。本项目把散落的入口收拢成一份**可检索、可排序、可复算、每日自动发现新资源并刷新**的中文导航：

- **只给链接**：每个条目都指向官方仓库 / 官网 / 模型卡 / 文档，不下载、不镜像、不转存任何素材；
- **双维度排名**：既看社区热度（GitHub Stars、增速、维护活跃度、HF 下载/点赞），也看实用性（易上手、成本与许可、输出质量、中文支持、生态文档、硬件效率）；
- **六类榜单**：综合榜、热度榜、实用榜、上升榜、开源榜、新收录榜（自动发现的最新项目），另有 7 个分类速览；
- **每日自动更新与收录**：GitHub Actions 每日检索近 120 天新建项目 → 护栏过滤后**自动收录进榜** → 抓取公开 API 重算分数 → 生成榜单 / README / 周报 / 历史快照 → 自动提交 → 自动部署网站；
- **自动收录有护栏、可复核**：Star 阈值、生图生视频关键词白名单、营销与接口封装类黑名单、归档/Fork 排除、两层清单去重、每轮与总量上限，全部公开在 `data/config.json → auto_admit`；自动条目带「自动收录 · 待复核」标记，人工清单永不被脚本改写。

---

## 二、榜单（自动生成）

<!-- BEGIN AUTO-GENERATED RANKING -->
> **榜单数据更新时间：2026-12-12 22:58 (UTC+8)** ｜ 第 2026-W50 周 ｜ 共收录 **119** 项资源，其中开源/开放权重 **80** 项、自动收录待复核 **29** 项。
> 本区块由 `scripts/build.py` 自动生成，请勿手动编辑；完整可筛选榜单见 [在线网站](https://rythonme.github.io/ai-visual-gen-index/)。

### 🏆 综合榜 Top 20（热度 45% + 实用性 55%）

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **Google Gemini 图像** | 生图平台 | 97.0 | 90.4 | **93.4** | [官网](https://gemini.google.com/) · [文档](https://ai.google.dev/gemini-api/docs/image-generation) · [API](https://deepmind.google/models/imagen/) |
| 2 | **可灵 Kling** | 生视频平台 | 93.0 | 92.8 | **92.9** | [官网](https://app.klingai.com/cn/) · [文档](https://app.klingai.com/global/quickstart/klingai-video-3-model-user-guide) · [API](https://klingai.com/) |
| 3 | **即梦 Seedance** | 生视频平台 | 92.0 | 92.8 | **92.4** | [官网](https://jimeng.jianying.com/) · [文档](https://seed.bytedance.com/) |
| 4 | **OpenAI GPT Image** | 生图平台 | 98.0 | 86.8 | **91.8** | [官网](https://openai.com/) · [文档](https://platform.openai.com/docs/guides/image-generation) · [API](https://platform.openai.com/docs/api-reference/images) |
| 5 | **ComfyUI** | 工具框架 | 89.8 | 90.4 | **90.1** | [GitHub](https://github.com/Comfy-Org/ComfyUI) · [官网](https://www.comfy.org/) · [文档](https://docs.comfy.org/) · [示例](https://comfyanonymous.github.io/ComfyUI_examples/) |
| 6 | **海螺 Hailuo AI** | 生视频平台 | 89.0 | 89.2 | **89.1** | [官网](https://hailuoai.com/) · [文档](https://platform.minimax.io/docs/guides/video-generation) |
| 7 | **Wan 2.2** | 生视频模型 | 85.5 | 91.6 | **88.9** | [GitHub](https://github.com/Wan-Video/Wan2.2) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) · [文档](https://github.com/Wan-Video/Wan2.2#readme) |
| 8 | **Seedream / 即梦生图** | 生图平台 | 88.0 | 89.2 | **88.7** | [官网](https://jimeng.jianying.com/) · [文档](https://seed.bytedance.com/) |
| 9 | **MoneyPrinterTurbo** | 工具框架 | 93.6 | 84.0 | **88.3** | [GitHub](https://github.com/harry0703/MoneyPrinterTurbo) · [官网](https://github.com/harry0703/MoneyPrinterTurbo) |
| 10 | **Midjourney** | 生图平台 | 96.0 | 80.8 | **87.6** | [官网](https://www.midjourney.com/) · [文档](https://docs.midjourney.com/) |
| 11 | **通义万相（视频）** | 生视频平台 | 86.0 | 88.4 | **87.3** | [官网](https://tongyi.aliyun.com/wan/) · [文档](https://help.aliyun.com/zh/model-studio/) |
| 12 | **OpenAI Sora** | 生视频平台 | 95.0 | 80.8 | **87.2** | [官网](https://openai.com/sora/) · [文档](https://platform.openai.com/docs/) |
| 13 | **Google Veo / Flow** | 生视频平台 | 94.0 | 80.8 | **86.7** | [官网](https://deepmind.google/models/veo/) · [文档](https://ai.google.dev/gemini-api/docs/video) · [API](https://labs.google/flow/about) |
| 14 | **通义万相（生图）** | 生图平台 | 84.0 | 88.4 | **86.4** | [官网](https://tongyi.aliyun.com/wan/) · [文档](https://help.aliyun.com/zh/model-studio/) |
| 15 | **Runway** | 生视频平台 | 92.0 | 78.4 | **84.5** | [官网](https://runwayml.com/) · [文档](https://docs.runwayml.com/) |
| 16 | **Vidu** | 生视频平台 | 84.0 | 84.8 | **84.4** | [官网](https://www.vidu.com/) · [文档](https://www.vidu.studio/) |
| 17 | **rembg** | 控制增强 | 79.5 | 87.2 | **83.7** | [GitHub](https://github.com/danielgatis/rembg) · [官网](https://github.com/danielgatis/rembg) |
| 18 | **Adobe Firefly** | 生图平台 | 88.0 | 80.0 | **83.6** | [官网](https://firefly.adobe.com/) · [文档](https://firefly.adobe.com/generate/images) |
| 19 | **PixVerse** | 生视频平台 | 83.0 | 82.4 | **82.7** | [官网](https://pixverse.ai/) |
| 20 | **ComfyUI-Manager** | 工具框架 | 73.7 | 89.6 | **82.4** | [GitHub](https://github.com/ltdrdata/ComfyUI-Manager) · [官网](https://github.com/ltdrdata/ComfyUI-Manager) |

<details><summary>🔥 热度榜 Top 10</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **OpenAI GPT Image** | 生图平台 | 98.0 | 86.8 | **91.8** | [官网](https://openai.com/) · [文档](https://platform.openai.com/docs/guides/image-generation) · [API](https://platform.openai.com/docs/api-reference/images) |
| 2 | **Google Gemini 图像** | 生图平台 | 97.0 | 90.4 | **93.4** | [官网](https://gemini.google.com/) · [文档](https://ai.google.dev/gemini-api/docs/image-generation) · [API](https://deepmind.google/models/imagen/) |
| 3 | **Midjourney** | 生图平台 | 96.0 | 80.8 | **87.6** | [官网](https://www.midjourney.com/) · [文档](https://docs.midjourney.com/) |
| 4 | **OpenAI Sora** | 生视频平台 | 95.0 | 80.8 | **87.2** | [官网](https://openai.com/sora/) · [文档](https://platform.openai.com/docs/) |
| 5 | **Google Veo / Flow** | 生视频平台 | 94.0 | 80.8 | **86.7** | [官网](https://deepmind.google/models/veo/) · [文档](https://ai.google.dev/gemini-api/docs/video) · [API](https://labs.google/flow/about) |
| 6 | **MoneyPrinterTurbo** | 工具框架 | 93.6 | 84.0 | **88.3** | [GitHub](https://github.com/harry0703/MoneyPrinterTurbo) · [官网](https://github.com/harry0703/MoneyPrinterTurbo) |
| 7 | **可灵 Kling** | 生视频平台 | 93.0 | 92.8 | **92.9** | [官网](https://app.klingai.com/cn/) · [文档](https://app.klingai.com/global/quickstart/klingai-video-3-model-user-guide) · [API](https://klingai.com/) |
| 8 | **即梦 Seedance** | 生视频平台 | 92.0 | 92.8 | **92.4** | [官网](https://jimeng.jianying.com/) · [文档](https://seed.bytedance.com/) |
| 9 | **Runway** | 生视频平台 | 92.0 | 78.4 | **84.5** | [官网](https://runwayml.com/) · [文档](https://docs.runwayml.com/) |
| 10 | **ComfyUI** | 工具框架 | 89.8 | 90.4 | **90.1** | [GitHub](https://github.com/Comfy-Org/ComfyUI) · [官网](https://www.comfy.org/) · [文档](https://docs.comfy.org/) · [示例](https://comfyanonymous.github.io/ComfyUI_examples/) |

</details>

<details><summary>🧰 实用榜 Top 10</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **Wan 2.1** | 生视频模型 | 65.1 | 95.6 | **81.9** | [GitHub](https://github.com/Wan-Video/Wan2.1) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B) |
| 2 | **可灵 Kling** | 生视频平台 | 93.0 | 92.8 | **92.9** | [官网](https://app.klingai.com/cn/) · [文档](https://app.klingai.com/global/quickstart/klingai-video-3-model-user-guide) · [API](https://klingai.com/) |
| 3 | **即梦 Seedance** | 生视频平台 | 92.0 | 92.8 | **92.4** | [官网](https://jimeng.jianying.com/) · [文档](https://seed.bytedance.com/) |
| 4 | **Z-Image** | 生图模型 | 60.3 | 92.0 | **77.7** | [GitHub](https://github.com/Tongyi-MAI/Z-Image) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) · [文档](https://github.com/Tongyi-MAI/Z-Image#readme) |
| 5 | **Wan 2.2** | 生视频模型 | 85.5 | 91.6 | **88.9** | [GitHub](https://github.com/Wan-Video/Wan2.2) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) · [文档](https://github.com/Wan-Video/Wan2.2#readme) |
| 6 | **Google Gemini 图像** | 生图平台 | 97.0 | 90.4 | **93.4** | [官网](https://gemini.google.com/) · [文档](https://ai.google.dev/gemini-api/docs/image-generation) · [API](https://deepmind.google/models/imagen/) |
| 7 | **ComfyUI** | 工具框架 | 89.8 | 90.4 | **90.1** | [GitHub](https://github.com/Comfy-Org/ComfyUI) · [官网](https://www.comfy.org/) · [文档](https://docs.comfy.org/) · [示例](https://comfyanonymous.github.io/ComfyUI_examples/) |
| 8 | **ComfyUI-Manager** | 工具框架 | 73.7 | 89.6 | **82.4** | [GitHub](https://github.com/ltdrdata/ComfyUI-Manager) · [官网](https://github.com/ltdrdata/ComfyUI-Manager) |
| 9 | **海螺 Hailuo AI** | 生视频平台 | 89.0 | 89.2 | **89.1** | [官网](https://hailuoai.com/) · [文档](https://platform.minimax.io/docs/guides/video-generation) |
| 10 | **Seedream / 即梦生图** | 生图平台 | 88.0 | 89.2 | **88.7** | [官网](https://jimeng.jianying.com/) · [文档](https://seed.bytedance.com/) |

</details>

<details><summary>📈 上升榜 Top 10（仅有 GitHub 热度追踪的项目）</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **Wan 2.2** | 生视频模型 | 85.5 | 91.6 | **88.9** | [GitHub](https://github.com/Wan-Video/Wan2.2) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) · [文档](https://github.com/Wan-Video/Wan2.2#readme) |
| 2 | **MiniMax H3** | 生视频模型 | 84.2 | 78.4 | **81.0** | [GitHub](https://github.com/MiniMax-AI/MiniMax-H3) · [官网](https://www.minimax.io/) · [模型](https://huggingface.co/MiniMaxAI) · [文档](https://platform.minimax.io/docs/guides/video-generation) |
| 3 | **open-higgsfield** | 工具框架 | 82.1 | 57.6 | **68.6** | [GitHub](https://github.com/wide-trace/open-higgsfield) · [官网](https://github.com/wide-trace/open-higgsfield) |
| 4 | **Qwen-Image-2.1** | 生图模型 | 75.0 | 57.6 | **65.4** | [GitHub](https://github.com/QwenLM/Qwen-Image-2.1) · [官网](https://github.com/QwenLM/Qwen-Image-2.1) |
| 5 | **SparkDiffusion** | 生视频模型 | 72.2 | 57.6 | **64.2** | [GitHub](https://github.com/AlibabaResearch/SparkDiffusion) · [官网](https://github.com/AlibabaResearch/SparkDiffusion) |
| 6 | **lemo-animi** | 生图模型 | 69.1 | 57.6 | **62.8** | [GitHub](https://github.com/lemomo-ai/lemo-animi) · [官网](https://github.com/lemomo-ai/lemo-animi) |
| 7 | **MAGI-2-preview** | 生视频模型 | 68.2 | 57.6 | **62.4** | [GitHub](https://github.com/SandAI-org/MAGI-2-preview) · [官网](https://github.com/SandAI-org/MAGI-2-preview) |
| 8 | **MiniMax-H3-Image** | 生图模型 | 68.2 | 57.6 | **62.4** | [GitHub](https://github.com/MiniMax-AI/MiniMax-H3-Image) · [官网](https://github.com/MiniMax-AI/MiniMax-H3-Image) |
| 9 | **nightmare-mobile** | 控制增强 | 68.3 | 57.6 | **62.4** | [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · [官网](https://github.com/AbrahamPaulJ/nightmare-mobile) |
| 10 | **turbo-mlx** | 生视频模型 | 67.6 | 57.6 | **62.1** | [GitHub](https://github.com/rinste/turbo-mlx) · [官网](https://github.com/rinste/turbo-mlx) |

</details>

### 🧩 开源榜 Top 10（仅开放权重 / 开源项目）

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **ComfyUI** | 工具框架 | 89.8 | 90.4 | **90.1** | [GitHub](https://github.com/Comfy-Org/ComfyUI) · [官网](https://www.comfy.org/) · [文档](https://docs.comfy.org/) · [示例](https://comfyanonymous.github.io/ComfyUI_examples/) |
| 2 | **Wan 2.2** | 生视频模型 | 85.5 | 91.6 | **88.9** | [GitHub](https://github.com/Wan-Video/Wan2.2) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) · [文档](https://github.com/Wan-Video/Wan2.2#readme) |
| 3 | **MoneyPrinterTurbo** | 工具框架 | 93.6 | 84.0 | **88.3** | [GitHub](https://github.com/harry0703/MoneyPrinterTurbo) · [官网](https://github.com/harry0703/MoneyPrinterTurbo) |
| 4 | **rembg** | 控制增强 | 79.5 | 87.2 | **83.7** | [GitHub](https://github.com/danielgatis/rembg) · [官网](https://github.com/danielgatis/rembg) |
| 5 | **ComfyUI-Manager** | 工具框架 | 73.7 | 89.6 | **82.4** | [GitHub](https://github.com/ltdrdata/ComfyUI-Manager) · [官网](https://github.com/ltdrdata/ComfyUI-Manager) |
| 6 | **Wan 2.1** | 生视频模型 | 65.1 | 95.6 | **81.9** | [GitHub](https://github.com/Wan-Video/Wan2.1) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B) |
| 7 | **MiniMax H3** | 生视频模型 | 84.2 | 78.4 | **81.0** | [GitHub](https://github.com/MiniMax-AI/MiniMax-H3) · [官网](https://www.minimax.io/) · [模型](https://huggingface.co/MiniMaxAI) · [文档](https://platform.minimax.io/docs/guides/video-generation) |
| 8 | **Hugging Face Diffusers** | 工具框架 | 73.9 | 83.2 | **79.0** | [GitHub](https://github.com/huggingface/diffusers) · [官网](https://huggingface.co/docs/diffusers/) · [文档](https://huggingface.co/docs/diffusers/index) |
| 9 | **AUTOMATIC1111 WebUI** | 工具框架 | 71.9 | 82.8 | **77.9** | [GitHub](https://github.com/AUTOMATIC1111/stable-diffusion-webui) · [官网](https://github.com/AUTOMATIC1111/stable-diffusion-webui) |
| 10 | **Z-Image** | 生图模型 | 60.3 | 92.0 | **77.7** | [GitHub](https://github.com/Tongyi-MAI/Z-Image) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) · [文档](https://github.com/Tongyi-MAI/Z-Image#readme) |

### 🆕 新收录榜 Top 10（自动发现，按收录新鲜度 / 综合分）

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **LynnReal-Omni** | 控制增强 | 55.1 | 57.6 | **56.5** | [GitHub](https://github.com/LynnReal-AI/LynnReal-Omni) · [官网](https://github.com/LynnReal-AI/LynnReal-Omni) |
| 2 | **MovieRoll** | 生视频模型 | 59.6 | 57.6 | **58.5** | [GitHub](https://github.com/Tencent-Hunyuan/MovieRoll) · [官网](https://github.com/Tencent-Hunyuan/MovieRoll) |
| 3 | **omni-reason** | 生视频模型 | 58.9 | 57.6 | **58.2** | [GitHub](https://github.com/hokindeng/omni-reason) · [官网](https://github.com/hokindeng/omni-reason) |
| 4 | **VideoRSI-code** | 生视频模型 | 64.7 | 57.6 | **60.8** | [GitHub](https://github.com/Steller-Chen/VideoRSI-code) · [官网](https://github.com/Steller-Chen/VideoRSI-code) |
| 5 | **adobe-firefly** | 生图模型 | 57.9 | 57.6 | **57.7** | [GitHub](https://github.com/orlovchinedu/adobe-firefly) · [官网](https://github.com/orlovchinedu/adobe-firefly) |
| 6 | **lemo-animi** | 生图模型 | 69.1 | 57.6 | **62.8** | [GitHub](https://github.com/lemomo-ai/lemo-animi) · [官网](https://github.com/lemomo-ai/lemo-animi) |
| 7 | **comfyui** | 控制增强 | 57.5 | 57.6 | **57.6** | [GitHub](https://github.com/haticescott326/comfyui) · [官网](https://github.com/haticescott326/comfyui) |
| 8 | **turbo-mlx** | 生视频模型 | 67.6 | 57.6 | **62.1** | [GitHub](https://github.com/rinste/turbo-mlx) · [官网](https://github.com/rinste/turbo-mlx) |
| 9 | **seedance-2-5-flash-camera-movements** | 生视频模型 | 48.9 | 57.6 | **53.7** | [GitHub](https://github.com/fujc683/seedance-2-5-flash-camera-movements) · [官网](https://github.com/fujc683/seedance-2-5-flash-camera-movements) |
| 10 | **nightmare-mobile** | 控制增强 | 68.3 | 57.6 | **62.4** | [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · [官网](https://github.com/AbrahamPaulJ/nightmare-mobile) |

### 分类速览（各类别综合分 Top 5）

<details><summary>生图模型（21 项）</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **Z-Image** | 生图模型 | 60.3 | 92.0 | **77.7** | [GitHub](https://github.com/Tongyi-MAI/Z-Image) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) · [文档](https://github.com/Tongyi-MAI/Z-Image#readme) |
| 2 | **Qwen-Image** | 生图模型 | 58.1 | 88.0 | **74.5** | [GitHub](https://github.com/QwenLM/Qwen-Image) · [官网](https://qwen.ai/) · [模型](https://huggingface.co/Qwen/Qwen-Image) · [文档](https://qwenlm.github.io/blog/qwen-image/) |
| 3 | **Stable Diffusion XL** | 生图模型 | 60.2 | 85.2 | **74.0** | [GitHub](https://github.com/Stability-AI/generative-models) · [官网](https://stability.ai/) · [模型](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) · [文档](https://github.com/Stability-AI/generative-models#readme) |
| 4 | **SANA** | 生图模型 | 72.0 | 70.4 | **71.1** | [GitHub](https://github.com/NVlabs/Sana) · [官网](https://nvlabs.github.io/Sana/) · [模型](https://huggingface.co/Efficient-Large-Model/SANA1.6B_1024px) |
| 5 | **FLUX.1** | 生图模型 | 56.5 | 79.6 | **69.2** | [GitHub](https://github.com/black-forest-labs/flux) · [官网](https://bfl.ai/) · [模型](https://huggingface.co/black-forest-labs/FLUX.1-dev) · [文档](https://github.com/black-forest-labs/flux#readme) |

</details>

<details><summary>生视频模型（30 项）</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **Wan 2.2** | 生视频模型 | 85.5 | 91.6 | **88.9** | [GitHub](https://github.com/Wan-Video/Wan2.2) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) · [文档](https://github.com/Wan-Video/Wan2.2#readme) |
| 2 | **Wan 2.1** | 生视频模型 | 65.1 | 95.6 | **81.9** | [GitHub](https://github.com/Wan-Video/Wan2.1) · [官网](https://tongyi.aliyun.com/wan/) · [模型](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B) |
| 3 | **MiniMax H3** | 生视频模型 | 84.2 | 78.4 | **81.0** | [GitHub](https://github.com/MiniMax-AI/MiniMax-H3) · [官网](https://www.minimax.io/) · [模型](https://huggingface.co/MiniMaxAI) · [文档](https://platform.minimax.io/docs/guides/video-generation) |
| 4 | **DiffSynth-Studio** | 生视频模型 | 69.7 | 82.4 | **76.7** | [GitHub](https://github.com/modelscope/DiffSynth-Studio) · [官网](https://modelscope.cn/) · [文档](https://github.com/modelscope/DiffSynth-Studio#readme) |
| 5 | **LongCat-Video** | 生视频模型 | 84.1 | 70.4 | **76.6** | [GitHub](https://github.com/meituan-longcat/LongCat-Video) · [官网](https://github.com/meituan-longcat) · [模型](https://huggingface.co/meituan-longcat) |

</details>

<details><summary>生图平台（13 项）</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **Google Gemini 图像** | 生图平台 | 97.0 | 90.4 | **93.4** | [官网](https://gemini.google.com/) · [文档](https://ai.google.dev/gemini-api/docs/image-generation) · [API](https://deepmind.google/models/imagen/) |
| 2 | **OpenAI GPT Image** | 生图平台 | 98.0 | 86.8 | **91.8** | [官网](https://openai.com/) · [文档](https://platform.openai.com/docs/guides/image-generation) · [API](https://platform.openai.com/docs/api-reference/images) |
| 3 | **Seedream / 即梦生图** | 生图平台 | 88.0 | 89.2 | **88.7** | [官网](https://jimeng.jianying.com/) · [文档](https://seed.bytedance.com/) |
| 4 | **Midjourney** | 生图平台 | 96.0 | 80.8 | **87.6** | [官网](https://www.midjourney.com/) · [文档](https://docs.midjourney.com/) |
| 5 | **通义万相（生图）** | 生图平台 | 84.0 | 88.4 | **86.4** | [官网](https://tongyi.aliyun.com/wan/) · [文档](https://help.aliyun.com/zh/model-studio/) |

</details>

<details><summary>生视频平台（15 项）</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **可灵 Kling** | 生视频平台 | 93.0 | 92.8 | **92.9** | [官网](https://app.klingai.com/cn/) · [文档](https://app.klingai.com/global/quickstart/klingai-video-3-model-user-guide) · [API](https://klingai.com/) |
| 2 | **即梦 Seedance** | 生视频平台 | 92.0 | 92.8 | **92.4** | [官网](https://jimeng.jianying.com/) · [文档](https://seed.bytedance.com/) |
| 3 | **海螺 Hailuo AI** | 生视频平台 | 89.0 | 89.2 | **89.1** | [官网](https://hailuoai.com/) · [文档](https://platform.minimax.io/docs/guides/video-generation) |
| 4 | **通义万相（视频）** | 生视频平台 | 86.0 | 88.4 | **87.3** | [官网](https://tongyi.aliyun.com/wan/) · [文档](https://help.aliyun.com/zh/model-studio/) |
| 5 | **OpenAI Sora** | 生视频平台 | 95.0 | 80.8 | **87.2** | [官网](https://openai.com/sora/) · [文档](https://platform.openai.com/docs/) |

</details>

<details><summary>工具框架（16 项）</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **ComfyUI** | 工具框架 | 89.8 | 90.4 | **90.1** | [GitHub](https://github.com/Comfy-Org/ComfyUI) · [官网](https://www.comfy.org/) · [文档](https://docs.comfy.org/) · [示例](https://comfyanonymous.github.io/ComfyUI_examples/) |
| 2 | **MoneyPrinterTurbo** | 工具框架 | 93.6 | 84.0 | **88.3** | [GitHub](https://github.com/harry0703/MoneyPrinterTurbo) · [官网](https://github.com/harry0703/MoneyPrinterTurbo) |
| 3 | **ComfyUI-Manager** | 工具框架 | 73.7 | 89.6 | **82.4** | [GitHub](https://github.com/ltdrdata/ComfyUI-Manager) · [官网](https://github.com/ltdrdata/ComfyUI-Manager) |
| 4 | **Hugging Face Diffusers** | 工具框架 | 73.9 | 83.2 | **79.0** | [GitHub](https://github.com/huggingface/diffusers) · [官网](https://huggingface.co/docs/diffusers/) · [文档](https://huggingface.co/docs/diffusers/index) |
| 5 | **AUTOMATIC1111 WebUI** | 工具框架 | 71.9 | 82.8 | **77.9** | [GitHub](https://github.com/AUTOMATIC1111/stable-diffusion-webui) · [官网](https://github.com/AUTOMATIC1111/stable-diffusion-webui) |

</details>

<details><summary>控制增强（13 项）</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **rembg** | 控制增强 | 79.5 | 87.2 | **83.7** | [GitHub](https://github.com/danielgatis/rembg) · [官网](https://github.com/danielgatis/rembg) |
| 2 | **Real-ESRGAN** | 控制增强 | 58.0 | 83.6 | **72.1** | [GitHub](https://github.com/xinntao/Real-ESRGAN) · [官网](https://github.com/xinntao/Real-ESRGAN) |
| 3 | **ControlNet** | 控制增强 | 50.8 | 88.0 | **71.3** | [GitHub](https://github.com/lllyasviel/ControlNet) · [官网](https://github.com/lllyasviel/ControlNet) |
| 4 | **Segment Anything** | 控制增强 | 54.2 | 83.2 | **70.2** | [GitHub](https://github.com/facebookresearch/segment-anything) · [官网](https://github.com/facebookresearch/segment-anything) · [模型](https://huggingface.co/facebook/sam-vit-huge) |
| 5 | **GFPGAN** | 控制增强 | 52.2 | 83.6 | **69.5** | [GitHub](https://github.com/TencentARC/GFPGAN) · [官网](https://github.com/TencentARC/GFPGAN) |

</details>

<details><summary>资源评测（11 项）</summary>

| # | 资源 | 分类 | 热度 | 实用 | 综合 | 官方链接 |
|---|---|---|---|---|---|---|
| 1 | **Hugging Face Models** | 资源评测 | 98.0 | 95.2 | **96.5** | [官网](https://huggingface.co/models?pipeline_tag=text-to-image) · [文档](https://huggingface.co/docs) · [视频模型](https://huggingface.co/models?pipeline_tag=text-to-video) |
| 2 | **Civitai** | 资源评测 | 94.0 | 91.6 | **92.7** | [官网](https://civitai.com/) |
| 3 | **魔搭 ModelScope** | 资源评测 | 88.0 | 92.0 | **90.2** | [官网](https://modelscope.cn/models) · [文档](https://modelscope.cn/docs) |
| 4 | **Artificial Analysis Video Arena** | 资源评测 | 86.0 | 89.2 | **87.8** | [官网](https://artificialanalysis.ai/video/leaderboard/text-to-video) · [文档](https://artificialanalysis.ai/) |
| 5 | **LMArena** | 资源评测 | 85.0 | 89.2 | **87.3** | [官网](https://lmarena.ai/leaderboard) · [文档](https://lmarena.ai/) |

</details>

> **口径说明**：热度分来自 GitHub / Hugging Face 公开 API（无仓库的闭源产品使用人工基线），实用性分来自六维人工打分，综合分按权重合成；算法与权重全部公开在 [`data/config.json`](data/config.json)。新资源经关键词护栏自动收录，使用保守默认分并标注「待复核」，详见 [`reports/candidates.md`](reports/candidates.md)。评分含主观判断，请结合自己的硬件、预算与许可需求判断。
<!-- END AUTO-GENERATED RANKING -->

> 💡 网页版支持 **搜索、分类筛选、开源/闭源筛选、四种榜单切换、Star 趋势迷你图**；本 README 只展示精简版。
> 模型社区与公开评测榜属于「参考入口」，**不参与主榜名次竞争**（避免把导航资源排到工具模型前面），可在网页的「资源评测」分类单独查看。

---

## 三、排名方法（公开可复算）

### 3.1 热度分 Heat（0–100）

| 信号 | 权重 | 来源与算法 |
|---|---|---|
| Star 规模 | 45% | `log10(stars+1) / log10(150000+1) × 100`，对数压缩避免头部项目一骑绝尘 |
| Star 增速 | 20% | 与上一次周快照 / 4 周前快照比较，`增长% / 5% × 100`（封顶 100）；历史不足时取中性 50 |
| 维护活跃度 | 20% | 按最近一次 push 距今天数线性衰减（7 天≈满分，730 天≈0 分） |
| 社区信号 | 15% | Fork 数量对数分；若配置了 Hugging Face 模型，则并入 likes 与近月下载量 |

- **有 GitHub 仓库**：以上四项加权合成，数据来自 [GitHub REST API](https://docs.github.com/en/rest) 与 [Hugging Face Hub API](https://huggingface.co/docs/hub/api) 的**公开元数据**，只读不下载。API 限流时会回退读取 GitHub 仓库公开页面内嵌的 Star / Fork / 许可证数字（仍只是读一个网页的公开元数据，不 clone、不下载任何素材），并在卡片上标注来源。
- **闭源平台 / 无仓库资源**（Midjourney、可灵、即梦、评测榜等）：GitHub Stars 天然不适用，改用 `data/tools.json` 中人工维护的 `heat_baseline` 基线，网站上会明确标注「人工基线」，不与开源项目混算口径。
- API 抓取失败或匿名限额耗尽时，自动回退到 `data/metrics_cache.json` 缓存或 `seed_stars` 基线值，并标注数据来源，**保证榜单每日都能生成**。

### 3.2 实用性分 Practical（0–100）

六维人工打分（各 1–5 分），权重公开在 [`data/config.json`](data/config.json)：

| 维度 | 权重 | 说明 |
|---|---|---|
| 易上手 | 18% | 从零到出图/出片的操作与配置成本 |
| 成本 / 许可友好 | 18% | 免费额度、Apache/MIT 等可商用条款、订阅价格 |
| 输出质量 | 22% | 画质/一致性/文字渲染/运动稳定性的公开口碑与评测表现 |
| 中文支持 | 12% | 中文提示词、中文界面与文档、国内访问可用性 |
| 生态与文档 | 18% | 工作流模板、LoRA/插件数量、教程与社区活跃度 |
| 硬件效率 | 12% | 显存门槛、推理速度、是否需自建 GPU |

`实用性分 = Σ(维度分 × 权重) / 5 × 100`。评分锚点与复核流程见 [CONTRIBUTING.md](CONTRIBUTING.md)。

> **自动收录条目**尚未经过人工六维评审，统一使用 `auto_admit.default_scores` 中的保守默认分（易上手 3 / 成本 4 / 质量 3 / 中文 2 / 生态 2 / 效率 3，约 57 分），因此不会靠「新」冲上综合榜前列；其热度分仍由 GitHub API 真实计算。维护者核实后可把条目转正到 `data/tools.json` 并给出正式评分。

### 3.3 综合分与上升榜

- **综合分 = 0.45 × 热度分 + 0.55 × 实用性分**（更偏「能不能真的用起来」）
- **上升榜**：只收录有 GitHub 热度追踪的项目（闭源平台没有公开增速数据，不参与该榜）；有历史快照时用 Star 增速分，历史不足时用维护活跃度代替，周报会注明。
- **开源榜**：只看 `type: open` 的开放权重 / 开源项目，按综合分单独排名，方便按部署可行性选型。
- **新收录榜**：自动收录条目与近 60 天零散人工新增条目（同日批量导入不算「新」），按收录新鲜度排序、同批按综合分排序，方便第一时间看到新模型 / 新工具。

> ⚠️ 评分含主观判断，不构成性能背书或采购建议。请结合自己的显卡、预算、许可合规要求（尤其商用场景）判断。

---

## 四、每日自动更新与自动收录

| 项 | 说明 |
|---|---|
| 定时 | `.github/workflows/weekly-update.yml`，`cron: 30 0 * * *`（**每日 08:30 北京时间**）；文件名沿用 `weekly-update.yml` 以保持徽章链接稳定 |
| 手动 | 仓库 `Actions → 每日自动更新榜单 → Run workflow`；也可 `git push` 修改 `data/tools.json` / `data/config.json` / `data/auto_tools.json` / `scripts/**` 立即触发 |
| 认证 | 使用 Actions 内置 `secrets.GITHUB_TOKEN`（5000 次/小时），**无需配置任何密钥** |
| 自动收录 | ✅ **会**。`scripts/discover.py` 每日检索 GitHub 近 120 天新建项目，经护栏过滤后自动写入 `data/auto_tools.json`，由 `build.py` 合并进榜单，并在网站标注「自动收录 · 待复核」 |
| 护栏 | Star ≥ 300；必须命中生图 / 生视频关键词白名单；排除营销号、接口封装、教程合集、归档与 Fork；与两层清单去重；每轮最多 8 条、自动层总量上限 60 条。全部参数见 `data/config.json → auto_admit` |
| 更新内容 | Star / Fork / 最近提交 / 许可证 / 官方简介（GitHub）、likes 与下载量（Hugging Face）、六类榜单、README 榜单区块、周报、历史趋势、外链校验状态、自动收录报告 |
| 人工边界 | 人工清单 `data/tools.json` **永不被脚本改写**；维护者负责把优质自动条目转正、下架误收条目、复核闭源热度基线与六维评分 |
| 周报 | 每周一的每日运行即为该周周报节点，周报按 ISO 周覆盖生成 |
| 网站部署 | `.github/workflows/pages.yml` 通过 **`workflow_run`** 监听「每日自动更新榜单」成功后自动部署；另保留 `docs/**` push 与手动触发作双保险。**注意**：机器人用内置 `GITHUB_TOKEN` 提交的 push 不会再触发 `push` 事件工作流（GitHub 防循环机制），因此部署必须依赖 `workflow_run`，否则会出现「数据天天更新、网页停在旧版」 |
| 部署自愈 | 上传站点后会轮询确认 `github-pages` artifact 元数据可见（最多 120 秒）再部署，规避 GitHub artifact 服务最终一致性延迟导致的 `No artifacts named "github-pages" were found`；若仍失败，自动用 `workflow_dispatch` 带 `retry=1` 重跑一次，不会无限循环。2026-11-25 的偶发失败即由此修复 |

**分层设计**：人工层 `data/tools.json`（只读、人工维护）＋ 自动层 `data/auto_tools.json`（脚本增量写入、可随时人工删改）→ `build.py` 合并，id 或仓库冲突时人工层优先，因此「转正」不会产生重复条目。

每次运行产出：

```
data/auto_tools.json    自动收录层（脚本增量维护）
data/candidates.json    本轮检索明细（含被拒原因，审计用）
data/rankings.json      完整榜单数据（可供第三方程序读取）
data/history.json       近 26 周 Star 与排名快照（趋势图/增速来源）
data/metrics_cache.json 公开指标缓存（API 失败时兜底）
data/link_status.json   外链校验结果
docs/data.js            网站数据源（script 标签加载，双击 HTML 也能看）
docs/data.json          网站数据源（JSON 版）
README.md               自动替换「榜单」区块
reports/YYYY-Www.md     本周更新报告
reports/candidates.md   自动收录报告（人读版）
```

> 搜索接口限流不会阻断已有资源的榜单刷新（该步骤设为 `continue-on-error`）；GitHub 会在仓库连续 60 天无活动后暂停 schedule，手动跑一次 workflow 即可恢复。

---

## 五、本地运行

零第三方依赖，Python 3.9+ 即可：

```bash
git clone https://github.com/Rythonme/ai-visual-gen-index.git
cd ai-visual-gen-index

python scripts/build.py            # 生成榜单（自动尝试刷新公开数据）
python scripts/build.py --no-refresh   # 完全离线，只用缓存/基线
python scripts/check_links.py      # 校验所有外链
python scripts/discover.py          # 检索并自动收录新资源（写 data/auto_tools.json）
python scripts/discover.py --dry-run   # 只预览本轮会收录哪些，不写任何文件
python scripts/build.py            # 合并两层清单后重算榜单

# 直接双击 docs/index.html 即可查看网站（数据由 data.js 提供，无需起服务器）
```

可选：设置 `GITHUB_TOKEN` 环境变量以使用 5000 次/小时的认证额度；不设置则走匿名额度，脚本会自动降级。

### 目录结构

```
├── .github/workflows/    每日更新收录 + Pages 部署两条工作流
├── data/
│   ├── tools.json        ★ 人工层：人工维护，脚本只读
│   ├── auto_tools.json   ★ 自动层：由 discover.py 增量收录（可人工转正/下架）
│   ├── config.json       ★ 评分权重、分类、榜单口径、自动收录护栏
│   ├── rankings.json     生成的完整榜单
│   ├── history.json      26 周历史快照
│   └── ...
├── scripts/              build.py / check_links.py / discover.py
├── docs/                  GitHub Pages 静态网站 + 项目进展看板
└── reports/              每周报告与自动收录报告
```

---

## 六、收录标准与贡献

收录范围：AI **图像生成 / 视频生成** 的模型、平台、推理工具、控制增强组件，以及模型社区与公开评测榜。收录至少满足：有可访问的官方入口、与该领域直接相关、能说清许可或使用条件。

欢迎通过 Issue / PR 补充遗漏、修正失效链接、复核评分。新增条目有两种方式：① 按 [CONTRIBUTING.md](CONTRIBUTING.md) 的字段说明与评分锚点直接填写 `data/tools.json`（正式收录）；② 让每日 `discover.py` 自动收录，再在 `data/auto_tools.json` 中核实转正或删除。push 任一层清单都会立即触发工作流重算榜单。

---

## 七、部署自己的一份

1. Fork 或 push 本仓库到你的 GitHub 账号；
2. `Settings → Pages → Build and deployment → Source` 选 **GitHub Actions**；
3. `Actions → 每日自动更新榜单 → Run workflow` 跑一次，会自动检索收录新资源并生成 `data/rankings.json`、`docs/data.js` 与 README 榜单；
4. 网站地址：`https://<你的用户名>.github.io/<仓库名>/`；
5. 修改 `data/config.json` 里的 `project.owner` 与 `site_url`，以及 README 顶部的徽章/链接。

---

## 八、声明与许可

- 本项目为**资源导航与社区热度观察**，与所列任何产品/团队无隶属或商业关系；商标与产品名称归各自权利人所有。
- **不下载、不托管、不分发**任何模型权重、数据集、图片或视频；所有链接指向第三方官方页面，访问与下载行为由用户自行决定并遵守对方条款。
- 开源项目许可请以各自仓库为准；商用前**务必逐个核对**许可证（尤其 FLUX dev 系列、社区 LoRA、Stability 社区许可等）。
- 代码：MIT（见 [LICENSE](LICENSE)）；清单文字与数据条目：CC BY 4.0（署名即可，见 [LICENSE-DATA](LICENSE-DATA)）。
