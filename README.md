# Hi, I'm Danilo Lopez (Dani.pp)

### Full Stack Developer | Game Systems (Roblox, Godot, UE5) | Local AI & LLM Builder

<p align="left">
  <a href="https://danipp.tech"><img src="https://img.shields.io/badge/Portfolio-danipp.tech-111111?style=flat-square" alt="Portfolio" /></a>
  <a href="https://danipp.tech/neo"><img src="https://img.shields.io/badge/Flagship_AI-Neo_LLM-2563eb?style=flat-square" alt="Neo LLM" /></a>
  <a href="https://danipp.tech/game-dev"><img src="https://img.shields.io/badge/Game_Dev-Roblox_%7C_Godot_%7C_UE5-16a34a?style=flat-square" alt="Game Dev" /></a>
  <a href="https://x.com/DaniLopezPP"><img src="https://img.shields.io/badge/X-@DaniLopezPP-000000?style=flat-square" alt="X" /></a>
  <a href="https://www.linkedin.com/in/danilo-eduardo-lopez-corozo-5868153b6/"><img src="https://img.shields.io/badge/LinkedIn-Danilo_Lopez-0A66C2?style=flat-square" alt="LinkedIn" /></a>
  <a href="https://dev.to/danilo_eduardolopezcoro"><img src="https://img.shields.io/badge/DEV.to-Articles-0a0a0a?style=flat-square" alt="DEV.to" /></a>
  <a href="https://ko-fi.com/danipp"><img src="https://img.shields.io/badge/Support_Neo-Ko--fi-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" /></a>
</p>

Developer based in **Guayaquil, Ecuador** (~5 years coding) studying Computer Science Engineering at Universidad Agraria del Ecuador. I ship production full stack systems for clients (web stores, Shopify Hydrogen, Electron and Tauri desktop apps, mobile apps) and build gameplay systems in Roblox for studios like **BloxTop**. Outside client work, I train my own bilingual language models from scratch and prototype games in Godot and Unreal Engine 5.

### Flagship Project: Neo (Offline Bilingual LLM & 3D Local Assistant)

Full interactive breakdown and benchmarks: **[danipp.tech/neo](https://danipp.tech/neo)**

1. **Honest Architecture Pivot:** Started 2026 designing a custom architecture from zero (Cryo: dual streams, 64 slot internal memory, adaptive compute). After auditing it fairly against a standard Transformer baseline, it did not win, so I dropped it and rebuilt cleanly as **Neo**.
2. **Neo v1 (304M Dense Transformer):** Custom byte exact BPE tokenizers (NeoToken V1 32K and V2 49K for Spanish, English, and code), pretrained on ~20B bilingual tokens for roughly $135 total in cloud credits, plus a full post training pipeline (SFT, Python sandbox verified RFT, GRPO, on policy distillation, and 5 deterministic tools).
3. **Zero Shot Benchmarks:** WikiText perplexity dropped from **32.55 to 25.53** and PIQA rose from **60.12% to 62.24%** using ~15x fewer tokens than Pythia 410M and ~200x fewer than SmolLM2 360M.
4. **Runs 100% Offline on an Intel N100 (7.5 GB RAM, No GPU):** GGUF Q8_0 export (310 MB, 97.96% top 1 parity vs PyTorch FP32), Granite 97M ONNX memory and affective state layer, local ONNX voice engine, and a Tauri v2 3D VRM companion shell for **Kori** (with **Akemi** and **Sayomi** next).
5. **2027 Roadmap (Neo v2 Mini MoE 2.23B):** Backed by a 4 arm 50M token ablation (Dense vs Looped vs Mini MoE vs MoE plus Looped) where Mini MoE won unseen university STEM reasoning (**5.2003 vs 5.3215**) with aux loss free balance (11.2% to 13.4%). Target: ~1.24 GB Q4_K_M native llama.cpp with dynamic MCP tool calling, skills, and structured computer use on Windows and Linux.

### Highlighted Public Repositories

| Repository | Focus | Stack |
| :--- | :--- | :--- |
| [Portafolio-Panda](https://github.com/PapLion/Portafolio-Panda) | Live portfolio, Neo benchmarks, Game Dev & 3D showcase (danipp.tech) | Vue, TailwindCSS, Vite |
| [Roblox-Scripting-Work](https://github.com/PapLion/Roblox-Scripting-Work) | Production gameplay systems and modular Luau scripting | Luau, Roblox Studio |
| [Godot-Scripting-Work](https://github.com/PapLion/Godot-Scripting-Work) | Modular commission grade Godot 4 gameplay frameworks | GDScript, Godot 4 |
| [Unreal-Scripting-Work](https://github.com/PapLion/Unreal-Scripting-Work) | Unreal Engine 5.8 C++ gameplay systems and tactical stealth AI | C++, Unreal Engine 5 |
| [rea](https://github.com/PapLion/rea) | Agent assisted reverse engineering from app behavior to native binaries | TypeScript |
| [Chimero](https://github.com/PapLion/Chimero) | Experimental app and tooling work | TypeScript |

### Core Tech Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript, Python, Luau, Rust, C++, C#, GDScript, SQL |
| **AI & Local ML** | PyTorch, Custom Tokenizers (BPE), Pretraining, SFT / RFT / GRPO, Distillation, llama.cpp / GGUF, ONNX Runtime |
| **Web, Desktop & Mobile** | Vue, React, Next.js, Shopify Hydrogen, TailwindCSS, Tauri v2, Electron, Flutter, React Native |
| **Backend & Data** | Node.js, FastAPI, Express, Django, PostgreSQL, Supabase, MongoDB, Firebase |
| **Game Dev & 3D** | Roblox Studio (Luau), Godot 4, Unreal Engine 5 (C++), Unity, VRM / Three.js |

*Note: Many commercial client projects and the Neo training monorepo live in private repositories.*

### GitHub Stats

<p align="left">
  <img height="115" src="https://github-readme-stats.vercel.app/api?username=PapLion&show_icons=true&theme=react&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="115" src="https://github-readme-stats.vercel.app/api/top-langs/?username=PapLion&layout=compact&theme=react&hide_border=true&hide=html,css" alt="Top languages" />
</p>

### Connect

1. **Portfolio:** [danipp.tech](https://danipp.tech)
2. **Neo AI Project:** [danipp.tech/neo](https://danipp.tech/neo)
3. **LinkedIn:** [Danilo Lopez](https://www.linkedin.com/in/danilo-eduardo-lopez-corozo-5868153b6/)
4. **X / Twitter:** [@DaniLopezPP](https://x.com/DaniLopezPP)
5. **DEV.to:** [dev.to/danilo_eduardolopezcoro](https://dev.to/danilo_eduardolopezcoro)
6. **Support Neo (Ko-fi):** [ko-fi.com/danipp](https://ko-fi.com/danipp)
7. **Discord:** danip.p.
