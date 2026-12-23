<p>
  <img src="assets/readme/wordmark.png" alt="Comfy Cozy" width="340">
</p>

# Talk to ComfyUI in plain English.

Comfy Cozy edits your workflow, runs it on your own GPU, and lets you undo every change.

<br>

<a href="#01-install"><img src="assets/readme/install-comfy-cozy.svg" alt="Install Comfy Cozy" height="64"></a>

<sub>v5.10.0 · Beta · MIT · Patent pending<br>Needs Python 3.10 or newer, ComfyUI running, and one AI provider. Ollama is free and needs no key.</sub>

<br>

<a href="https://vimeo.com/1193622319"><img src="docs/demo-2-thumbnail.jpg" alt="Comfy Cozy open in the left sidebar of ComfyUI, beside a video workflow" width="760"></a>

<sub>Watch the <a href="https://vimeo.com/1193622319">walkthrough</a>, or start with the <a href="https://vimeo.com/1193607778">overview</a>.</sub>

<br>

> [!WARNING]
> **Node packs run code on your computer.** Comfy Cozy shows you what it wants to install or download, then waits for your yes. Check the source before you agree.

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Get it running |
| **[02 Use it](#02-use-it)** | See what to say, and what happens |
| **[03 Add the sidebar](#03-add-the-sidebar)** | Put it inside ComfyUI |
| **[04 When you get stuck](#04-when-you-get-stuck)** | Fix something that isn't working |
| **[05 Reference](#05-reference)** | Look up models, settings, license and patents |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1. Install the package**

```bash
pip install comfy-cozy
```

<br>

**2. Pick how you'll talk to it**

| If you use | Do this |
|:---|:---|
| **Claude Code or Claude Desktop** | Add the block below to your MCP config. Claude drives all 134 tools from there |
| **A terminal** | Put your key in `~/.comfy-cozy/.env`, then run `comfy-cozy run` |

<br>

```json
{
  "mcpServers": {
    "comfy-cozy": {
      "command": "comfy-cozy",
      "args": ["mcp"]
    }
  }
}
```

<br>

<details>
<summary><strong>Set your key or a free local model, for the terminal</strong></summary>

<br>

Create `~/.comfy-cozy/.env` and paste in one of these:

```bash
# Anthropic, the default
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

```bash
# Ollama: local, free, no key. First run: ollama pull llama3.1
LLM_PROVIDER=ollama
AGENT_MODEL=llama3.1
```

OpenAI, Gemini, NVIDIA Nemotron and any OpenAI-compatible server also work. **[See the setup for each one](docs/guide.md#pick-your-llm)**

If ComfyUI isn't in `~/ComfyUI`, add `COMFYUI_DATABASE=` and the path to its folder.

</details>

**3. Start ComfyUI, then ask for something**

Try *"load my portrait workflow and make it dreamier."*

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 Use it

| You say | It does |
|:---|:---|
| **"Make it dreamier"** | Lowers CFG, adds steps and picks a smoother sampler |
| **"Repair this workflow"** | Finds missing nodes, then asks before it installs them |
| **"Run this with 30 steps"** | Changes the setting, checks the workflow and runs it |
| **"I want to use Flux"** | Finds the model, asks before it downloads, then connects it |
| **"Why was that slow?"** | Reads the report saved with every render |

<br>

```mermaid
flowchart TD
    accTitle: How a request works
    accDescr: You ask for a change. Comfy Cozy edits the workflow, checks it, and runs it on your ComfyUI. You keep the result or undo it.
    A["You ask"] --> B["Workflow<br/>edited"]
    B --> C["Workflow<br/>checked"]
    C --> D["Rendered on<br/>your GPU"]
    D --> E["You keep it<br/>or undo it"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is Comfy Cozy. Gray is you. Edits happen right away because each one can be undone.</sub>

<br>

**It learns what works for you.** After about 30 runs, your own history starts to shape the settings it picks.

**[Let it run on its own](docs/guide.md#autonomous-mode)**

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Add the sidebar

The chat panel can live in ComfyUI's left sidebar. This needs a copy of the repo and two links.

**1. Get the code**

```bash
git clone https://github.com/JosephOIbrahim/Comfy-Cozy.git
cd Comfy-Cozy
pip install -e .
```

<br>

**2. Link both folders into ComfyUI**

On Windows, open Command Prompt as administrator:

```bat
cd C:\path\to\ComfyUI\custom_nodes
mklink /D comfy-cozy-panel C:\path\to\Comfy-Cozy\panel
mklink /D comfy-cozy-ui C:\path\to\Comfy-Cozy\ui
```

<details>
<summary><strong>On Linux or macOS</strong></summary>

<br>

```bash
cd /path/to/ComfyUI/custom_nodes
ln -s /path/to/Comfy-Cozy/panel comfy-cozy-panel
ln -s /path/to/Comfy-Cozy/ui comfy-cozy-ui
```

</details>

**3. Restart ComfyUI**

Look for **Comfy Cozy** in the left sidebar.

<br>

**Want timing for each node?** [Add the Agent Bridge pack](docs/guide.md#optional-the-agent-bridge-node-pack-live-canvas--render-timing), which takes one more link.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 When you get stuck

| What you see | Try this first |
|:---|:---|
| **Something is off and you're not sure what** | Run `comfy-cozy doctor` for five quick checks |
| **It can't reach ComfyUI** | Start ComfyUI. It looks at `127.0.0.1:8188` |
| **It can't find your models** | Set `COMFYUI_DATABASE` in `~/.comfy-cozy/.env`. If you work from a clone that has its own `.env`, change it there, because that one wins |
| **A render failed or was slow** | Run `comfy-cozy diagnose --last`. No key needed |
| **No sidebar** | Check that both links exist, then restart ComfyUI |

**[Report a problem](https://github.com/JosephOIbrahim/Comfy-Cozy/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every feature, provider, setting and diagram |
| **[Quick start for artists](QUICKSTART.md)** | A slower first run |
| **[Architecture](docs/ARCHITECTURE.md)** | How the parts fit together |
| **[Changelog](CHANGELOG.md)** | What changed in each release |
| **[Sponsor the work](https://github.com/sponsors/JosephOIbrahim)** | What it funds is in the [guide](docs/guide.md#sponsor-this-project) |

<br>

### License and patents

**[MIT](LICENSE). Patent pending.** Parts of the design are covered by pending US provisional applications. The filings are listed in [Harlo's patent page](https://github.com/JosephOIbrahim/Harlo/blob/master/PATENTS.md). See also the [notice in the guide](docs/guide.md#license--patents).
