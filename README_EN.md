<p align="center"><img src="frontend/app/icon.svg" width="88" height="88" alt="织影 Agent"></p>
<h1 align="center">织影 Agent</h1>
<p align="center">AI filmmaking workspace</p>
<p align="center"><a href="#run-locally">Run locally</a> · <a href="README.md">简体中文</a></p>

织影 Agent is an AI filmmaking workspace I maintain. Start with a story idea or pick an example. Review the script, storyboard and reference images before generating clips, or run the selected workflow automatically.

| Create | Start with | Output |
| --- | --- | --- |
| Short film | A story premise | A script, character designs, storyboards and a cut for each episode |
| Product ad | A product and its selling points | An ad script, product shots and clips based on the approved images |
| Comic drama | Characters and a central conflict | Episodic scripts, illustrated characters and a vertical series |
| Travel promo | A destination and its highlights | Narrated sequences and scenic footage |
| Product posters | A product description and reference photos | A set of images you can review and regenerate individually |

For a commuter mug ad, for example, describe the one-handed lid, supply a product photo and frame the opening action as a close-up. Review the reference image before rendering the shot, then join the finished clips. Reopen the project from the sidebar to revisit the result.

The workspace also includes motion transfer from a reference video, talking-head videos from a portrait and script, and a dedicated short-video workflow. The workbench lets you run a single text, image or video task independently.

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
