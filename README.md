<h1 align="center">织影 Agent</h1>

<p align="center"><b>从一句灵感出发，让 AI 陪你完成影像创作</b></p>
<p align="center"><b>简体中文</b> · <a href="./README_EN.md">English</a></p>

织影 Agent 是一款 AI 图像与视频创作工具，帮助你从创意、剧本、分镜到画面和视频逐步完成作品。每个阶段都可以查看、调整和重新生成，让创作过程更可控。

## 创作功能

- **AI 短片**：从故事灵感出发，生成剧本、角色与场景、分镜、画面及视频。
- **电商广告片**：围绕商品和卖点，制作商品宣传短视频。
- **漫剧**：根据人物和故事设定，创作多集漫画风格短剧。
- **旅游宣传片**：围绕目的地和宣传重点制作文旅内容。
- **商品海报**：根据商品和卖点生成图片素材。
- **创作工作台**：支持文艺短视频、动作迁移、数字人口播，以及单独使用文本、图像和视频生成工具。
- **作品管理**：查看创作任务、阶段进度和已生成的内容，支持白天与黑夜主题。

生成流程可以根据所选场景包含不同阶段：

```text
创意与剧本 → 角色与场景 → 分镜 → 参考画面 → 视频 → 成片
```

## 本地运行

目前项目需要在自己的电脑或服务器上运行。准备好 Python 3.12、Node.js 20.9+、npm、[uv](https://docs.astral.sh/uv/) 和 FFmpeg，然后在项目根目录运行：

```bash
./scripts/install.sh          # Windows 使用 scripts\install.bat
./scripts/dev.sh              # 启动前后端，按 Ctrl+C 停止
```

启动后在浏览器打开 [http://localhost:3000](http://localhost:3000)，进入「设置」填写自己的模型服务商 API Key，选择需要的模型后即可开始创作。此地址只在运行项目的电脑上可用。

也可以使用 Docker Compose：

```bash
cp .env.example .env
# 在 .env 中填写自己的模型服务配置
docker compose up --build
```

## 模型与费用

项目支持通义、火山方舟、可灵、OpenAI、Gemini、DeepSeek 及部分 OpenAI 兼容接口；不同创作阶段需要所选模型具备对应的文本、图像或视频能力。请在使用前确认模型服务商的价格和账户设置，生成过程可能产生费用。

API Key 存在本地配置或运行环境中，使用者应填写自己的密钥。请勿把密钥、个人配置和生成内容提交到公开仓库。

## 项目结构与文档

- `frontend/`：创作界面与设置页面。
- `backend/`：工作流、模型接入和创作任务处理。
- `backend/scenarios/`：各类创作场景的配置和提示词。
- `docs/`：配置、架构和接口说明。
- `scripts/`：安装与启动脚本。

更多信息可查看 [配置说明](docs/configuration.md)、[架构说明](docs/architecture.md)、[场景配置](docs/scenarios.md) 和 [HTTP API](docs/api.md)。

## 开源许可

本项目使用 [MIT 许可证](LICENSE)。
