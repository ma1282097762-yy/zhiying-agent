<h1 align="center">织影 Agent</h1>

<p align="center"><b>Turn an idea into images and video with AI.</b></p>
<p align="center"><a href="./README.md">简体中文</a> · <b>English</b></p>

织影 Agent is an AI-assisted image and video creation tool. It guides a project from an idea and script through storyboards, reference images, video clips and editing, with opportunities to review and revise each stage.

## Features

- Create short films, e-commerce advertisements, comic dramas, travel promos and product posters.
- Explore short-video, motion-transfer and digital-human workflows.
- Use the workbench for individual text, image and video tasks.
- Review task progress and generated content, and switch between light and dark themes.

## Run locally

Install Python 3.12, Node.js 20.9+, npm, [uv](https://docs.astral.sh/uv/) and FFmpeg. From the project directory run:

```bash
./scripts/install.sh      # Windows: scripts\install.bat
./scripts/dev.sh
```

Open [http://localhost:3000](http://localhost:3000), enter your own model provider API keys in Settings, and select models for your workflow. This local address is only accessible on the computer running the project.

Model providers may charge for generation. Check their pricing and account settings before use. Never commit API keys, personal configuration or generated content to a public repository.

## Documentation and license

See [configuration](docs/configuration.md), [architecture](docs/architecture.md), [scenarios](docs/scenarios.md), and the [HTTP API](docs/api.md). The project is available under the [MIT license](LICENSE).
