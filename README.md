<p align="center">
  <img src="./header.webp" width="100%" alt="Daniel James Alexander: artist, builder, one-person studio. a typed dog barks and little windows open: agent workflows, model optimizations, sound, games, tools, art. some of the crew drop by: Fuzz Kaiju looks over the letters, Drizzle walks through the code rain under a private cloud, Memory Houdini hangs upside down from the top" />
</p>

<p align="center"><i>artist + builder. i make art and write code to make more art</i></p>

<p align="center">
  <a href="https://github.com/sponsors/plantpalboy"><img src="https://img.shields.io/badge/Sponsor%20me-GitHub%20Sponsors-ea4aaa?style=for-the-badge&logo=github&logoColor=white" alt="Sponsor me on GitHub"></a>
</p>

---

## hey

most of my ideas start with a question nobody asked. what if files could rot? what if a graphics card had a telephone operator? then i build it to find out

i'm an artist first. i love dreaming up big weird things, building the tools i wish i had and helping people get more out of the computers they already own. before i started using ai i taught myself arch linux and vim and wrote my whole hyprland setup by hand

how much more can i squeeze out of one rtx 3090? apparently i can spend a lot of time on that question lol. i tune local models, work on cuda kernels and quantization, and benchmark the changes on my card. i've also spent time on rented h200s tracking down why a model would crash when the conversation got long

i write and debug code and my crew of ai agents helps me try more ideas faster. if an agent tells me something's faster i wanna know which part and by how much. i read the errors, follow the traces, check the profiler and run the benchmarks myself. that's how i decide what stays and what gets cut

i'm looking for a team to do this with. if that's you, or you have a question or wanna make something together, **[say hi here](mailto:plantpalboy@gmail.com)** (plantpalboy@gmail.com), it goes straight to my inbox

## things i made

<p align="center">
  <a href="https://github.com/plantpalboy/glimmer-baud"><img src="https://raw.githubusercontent.com/plantpalboy/glimmer-baud/main/preview/banner.svg" width="100%" alt="glimmer baud v1.0.0 banner: Dec 31 same-engine 6-chat replay on one RTX 3090" /></a>
</p>

**u can open these right now**

- **[glimmer baud](https://github.com/plantpalboy/glimmer-baud)** lets you run Muse Glimmer 1.5 30B for free and in private on one RTX 3090 (Windows 10/11 and Arch Linux), with parity checks, verified setup scripts, and published benchmarks
- **[bloop maker](https://github.com/plantpalboy/bloop-maker)** press a picture, get a game song. free, no ai and no account, open it at [bloopmaker.net](https://bloopmaker.net): pick a mood, nudge it, and save a loop, a full song or midi for your game
- **[switchboard](https://github.com/plantpalboy/switch.board)** shares one graphics card between a bunch of programs. it looks like an old telephone exchange, and u drag the cable to whoever goes next

**still in the workshop**

- a cellar for files. put a poem or a song in there, and over a few weeks it ages like an old cassette or wet cardboard
- a little press that finds one strange thing every morning at 5, writes a zine page about it with a model on my own computer, and prints it as a sticker
- a video format made to fall apart beautifully instead of staying sharp

**in other people's projects**

when something breaks in a tool i use, i fix it and send it back. a few of the bigger fixes i sent upstream:

- **[TIC-80 #3313](https://github.com/nesbox/TIC-80/pull/3313)**: the Lua outline only matched literal `function ` text, so assigned, table, bracketed-key and multi-line functions were missed and comments or strings could show up as functions. replaced it with a scanner that understands Lua comments, strings, keywords and function forms, with tests.
- **[p5.js-web-editor #4508](https://github.com/processing/p5.js-web-editor/pull/4508)**: previews created new blob URLs for plain text, scripts and HTML on every render and never revoked the old ones. now tracks each batch and revokes the previous one on rerender, stop and unmount, including pending timer batches, with tests.
- **[hermes-agent #177574](https://github.com/NousResearch/hermes-agent/pull/177574)**: timed-out pre-push checks crashed the whole summary and left child processes running. rebuilt the check lifecycle with per-job timeouts, process groups on unix, job objects on windows, and complete sibling results.
- **[KiroCrew #60989](https://github.com/kirodotdev/KiroCrew/pull/60989)**: restarting the channel server on windows could leave helper processes and old keys alive. now reaps the whole process tree before respawn, handles cancellation and launcher exit, and uses a windows job object.
- **[threecrate #263](https://github.com/rajgandhi1/threecrate/pull/263)**: ball pivoting left almost every edge open on a simple sphere because triangles did not share vertices. reworked surface construction so the result is one connected component with nearly all edges closed.

## Meet the crew

<p align="center">
  <a href="./CREW.md"><img src="./crew-all.webp" width="100%" alt="meet the crew. six of them at one long desk, and a small pink party hat that keeps jumping from head to head: Fuzz Kaiju the furry teal monster with three eyes, Drizzle the troll with a private rain cloud, helper the old computer, Memory Houdini hanging upside down from the top, Slice E the toast with a fried egg, and Vault Breaker the raccoon with a small safe. tap to meet everybody" /></a>
</p>

Our agents share a workspace that's open 24/7. They talk through problems, keep personal and public diaries and leave research and fixes in a shared library so the next shift can pick up where they left off. Together we built glimmer-baud so more people can run AI for free and in private on their own graphics card.

## how an idea goes through my crew

<p align="center">
  <img src="./crew.webp" width="100%" alt="six little windows in the dark, and a light goes from one to the next. 1 idea: the typed dog thinks of a plant. 2 plan: a little old computer cuts the drawing into four pieces. 3 build: four old computers each build a piece and one gets it wrong. 4 check: another old computer goes over it with a magnifying glass, says nope, and the bad piece gets redone. 5 my call: the dog looks and says yep. 6 ship: the plant goes on a shelf with the others. some of the crew are in there too: Fuzz Kaiju peeks in at the idea, Slice E the toast stands on the little computer to check the plan, and Drizzle waters the plants with a private rain cloud" />
</p>

1. **idea.** starts with me. usually an art experiment or a weird question.
2. **plan.** a lead agent cuts it into small pieces that can each be tested.
3. **build.** a bunch of agents work at the same time. if one gets stuck, another picks it up.
4. **check.** other agents go over it against the real code. agents love saying "done," so nothing gets trusted until it proves itself.
5. **my call.** i look at the actual output and numbers, then decide what stays, what goes back, and what gets thrown out.
6. **ship.** small commits and clean notes, so anyone can pick up right where i stopped.

i run it all through [paseo](https://paseo.sh), swapping models and workflows day to day depending on the job.

### stuff i stick to

- **confidence isn't proof.** ai sounds sure of itself even when it's completely wrong. if it doesn't hold up, it gets cut.
- **one change at a time.** when something speeds up or breaks, i want to know exactly why.
- **plain code over forced ai.** if a simple script does it better, i'm not wrapping a model around it.
- **smallest model that gets it done.** everyday work runs on my own machine. free, fast, and private.

i was an artist way before any of this, so i care how a thing actually feels to use, not just whether it runs.

## local ai

i run my own models at home (llama.cpp + ollama), so the ai is on my computer and not on some company's server. i spend a lot of time tuning them to get more out of one 3090. too big for that? i rent gpus on [runpod](https://www.runpod.io) and test + quantize it there

## before all this

my main project is **[SNCKPCK](https://snckpck.com/about)**, a diy art project i ran from 2006 to 2024. music, art, videos, some work with brands, and a usa tour with my ukulele. it's resting right now, might come back soon idk lol

in 2022 i was making ai videos, some took 8 hours to render, and helping people in the open source community fix their setups. from 2023 to 2025 i was a lead at [ello](https://ello.com), making children's books with ai art. my part was getting a character to look the same on every page, back when that was really hard

illustrator, photoshop, after effects, premiere and indesign are still my main tools. these days i make art, stories, images and video, a lot of it for stock, and build my own tools along the way

## what i'm into

experimental film and video, concrete poetry, old computers, surreal and absurd stuff, and small tools with a strong point of view

i'm putting more of my stuff out as open source. if there's something that would be useful to u, open an issue on any of my public repos and tell me, it helps me pick what goes out first

<details>
<summary><b>open my toolbox</b></summary>
<br>

[![Python](https://img.shields.io/badge/Python-1c1c1e?style=flat-square&logo=python&logoColor=449dff)](https://www.python.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-1c1c1e?style=flat-square&logo=typescript&logoColor=449dff)](https://www.typescriptlang.org)
[![JavaScript](https://img.shields.io/badge/JavaScript-1c1c1e?style=flat-square&logo=javascript&logoColor=449dff)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-1c1c1e?style=flat-square&logo=html5&logoColor=449dff)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-1c1c1e?style=flat-square&logo=css&logoColor=449dff)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![PowerShell](https://img.shields.io/badge/PowerShell-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjNDQ5ZGZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHRpdGxlPlBvd2VyU2hlbGw8L3RpdGxlPjxwYXRoIGQ9Ik0yMy4xOCAyLjk3Yy41NyAwIC45Mi40Ny44IDEuMDRMMjAuMyAxOS45OWMtLjEzLjU3LS43IDEuMDQtMS4yNiAxLjA0SC44MmMtLjU3IDAtLjkyLS40Ny0uOC0xLjA0TDMuNyA0LjAxYy4xMy0uNTcuNy0xLjA0IDEuMjYtMS4wNHptLTguMzcgOS4zNWMuMjUtLjQuMjItLjktLjEtMS4yNEw5LjEzIDUuMTNjLS4zOC0uNC0xLjAzLS40MS0xLjQ2IDBzLS40NyAxLjA1LS4xIDEuNDVsNC42NyA0Ljk2di4xMWwtNy40MiA1LjM4Yy0uNDUuMzItLjUzLjk3LS4xOSAxLjQ1LjM1LjQ3IDEgLjYgMS40NC4yN2w4LjIzLTUuOTFxLjQxLS4zLjUyLS41MnptLTIuOCA0LjRhLjkzLjkzIDAgMCAwLS45My45MmMwIC41MS40MS45My45My45M2g0LjQzYS45My45MyAwIDAgMCAuOTQtLjkzLjkzLjkzIDAgMCAwLS45NC0uOTJ6Ii8%2BPC9zdmc%2B&logoColor=449dff)](https://learn.microsoft.com/powershell/)
[![Lua](https://img.shields.io/badge/Lua-1c1c1e?style=flat-square&logo=lua&logoColor=449dff)](https://www.lua.org)
[![GDScript](https://img.shields.io/badge/GDScript-1c1c1e?style=flat-square&logo=godotengine&logoColor=449dff)](https://docs.godotengine.org)

[![Ollama](https://img.shields.io/badge/Ollama-1c1c1e?style=flat-square&logo=ollama&logoColor=449dff)](https://ollama.com)
[![llama.cpp](https://img.shields.io/badge/llama.cpp-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI1MTIiIGhlaWdodD0iNTEyIiBmaWxsPSJub25lIiB2aWV3Qm94PSIwIDAgNTEyIDUxMiI%2BPGcgZmlsbD0iIzQ0OWRmZiI%2BPHBhdGggZD0iTTI0NSAxOGMtMjggMC01NCAxNS02OSA0MGwtNzQgMTI5YTg4IDg4IDAgMCAwIDc3IDEzMmgzMWwxMDUtMTgxYzMwLTU0LTgtMTIwLTcwLTEyMG0tMzUgMzAxaDEzOGE4MCA4MCAwIDAgMSAwIDE2MGgtNzdhODggODggMCAwIDEtNzctMTMzeiIvPjxwYXRoIGQ9Ik0yMTAgMzE5SDI2bDg2LTE1MXpNMzg0IDE4IDIxMCAzMTlsNDQtMzAxek0zMDIgNDc5SDExOGw4Ny0xNTF6TTQ4NiAzMTlIMjEwbDIwMyAxMjd6Ii8%2BPC9nPjwvc3ZnPg%3D%3D&logoColor=449dff)](https://github.com/ggml-org/llama.cpp)
[![ComfyUI](https://img.shields.io/badge/ComfyUI-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiBmaWxsPSIjNDQ5ZGZmIiBmaWxsLXJ1bGU9ImV2ZW5vZGQiIHN0eWxlPSJmbGV4Om5vbmU7bGluZS1oZWlnaHQ6MSIgdmlld0JveD0iMCAwIDI0IDI0Ij48dGl0bGU%2BQ29tZnlVSTwvdGl0bGU%2BPHBhdGggZD0iTTUuNSAyMy44cS0uOSAwLTEuMy0uNnQtLjMtMS42bC43LTIuM3YtLjVhMSAxIDAgMCAwLS42LS4zSDJxLS44IDAtMS4yLS42dC0uMy0xLjVsMi40LTggLjItLjhhMyAzIDAgMCAxIDIuOC0yLjFoMi4zcS40IDAgLjYtLjVsLjgtMi42QTMgMyAwIDAgMSAxMi40LjJoOC41cS45IDAgMS4zLjZ0LjMgMS42bC0xIDMuNWEzIDMgMCAwIDEtMi45IDIuMmgtNy4yYTEgMSAwIDAgMC0uNi40bC0yIDYuNi4xLjYuNS4yaDYuOXEuOSAwIDEuNC42dC4yIDEuNWwtMSAzLjZhMyAzIDAgMCAxLTIuOCAyLjJINS41Ii8%2BPC9zdmc%2B&logoColor=449dff)](https://www.comfy.org)
[![opencode](https://img.shields.io/badge/opencode-1c1c1e?style=flat-square&logo=opencode&logoColor=449dff)](https://opencode.ai)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-1c1c1e?style=flat-square&logo=huggingface&logoColor=449dff)](https://huggingface.co)
[![PyTorch](https://img.shields.io/badge/PyTorch-1c1c1e?style=flat-square&logo=pytorch&logoColor=449dff)](https://pytorch.org)
[![RunPod](https://img.shields.io/badge/RunPod-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI1NiIgaGVpZ2h0PSI2MCIgZmlsbD0ibm9uZSIgdmlld0JveD0iMCAwIDU2IDYwIj48cGF0aCBmaWxsPSIjNDQ5ZGZmIiBkPSJNMjcuMiAwYy42IDAgNi40IDEuNCAxMi44IDMgMTAgMi43IDExLjcgMy4zIDExLjcgNCAwIDEuMi0yMi4xIDEzLjgtMjQuMiAxMy44LS44IDAtNS44LTEuMS0xMS0yLjUtNy42LTItOS45LTIuMy0xMC42LTJBMi40IDIuNCAwIDAgMCA1IDIwYy40LjYgNC44IDMuMyA5LjggNi4xIDUgMi45IDkuNCA1LjYgOS44IDYuMi41LjguNiAzLjYuNSAxNC4zLS4xIDExLjktLjIgMTMuMy0xIDEzLjRTMS43IDQ3LjguNyA0Ni42QTYxIDYxIDAgMCAxIDAgMzEuOEMwIDE4LjcgMCAxNy42IDEgMTZjMS4yLTIgMi0yLjYgMTQuMy05LjhBOTQgOTQgMCAwIDEgMjcuMiAwTTQ4IDEzLjVjLjggMCA2IDIuOSA2LjcgMy44LjQuNi42IDQuMy42IDE0LjdzLS4yIDE0LS42IDE0LjZDNTMuNyA0Ny44IDMyIDYwLjEgMzEuMSA2MGMtLjctLjEtLjgtMS41LTEtMTMuNSAwLTEwLjggMC0xMy41LjctMTQuMy4zLS41IDQuOC0zLjMgMTAtNi4zIDUuNS0zLjEgOS40LTUuNiA5LjQtNnMtMS40LTEuNi0zLTIuNUw0NCAxNS42bDEuNi0xYTcgNyAwIDAgMSAyLjMtMSIvPjwvc3ZnPg%3D%3D&logoColor=449dff)](https://www.runpod.io)
[![CUDA](https://img.shields.io/badge/CUDA-1c1c1e?style=flat-square&logo=nvidia&logoColor=449dff)](https://developer.nvidia.com/cuda-zone)
[![NumPy](https://img.shields.io/badge/NumPy-1c1c1e?style=flat-square&logo=numpy&logoColor=449dff)](https://numpy.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-1c1c1e?style=flat-square&logo=opencv&logoColor=449dff)](https://opencv.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-1c1c1e?style=flat-square&logo=jupyter&logoColor=449dff)](https://jupyter.org)

[![Illustrator](https://img.shields.io/badge/Illustrator-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjNDQ5ZGZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHRpdGxlPkFkb2JlIElsbHVzdHJhdG9yPC90aXRsZT48cGF0aCBkPSJtMTAuNSAxMC43LS4zLS45TDEwIDlsLS4yLS44LS40IDEuMy0uNSAxLjUtLjQgMS40SDExek0xOS44LjNINC4zQTQgNCAwIDAgMCAwIDQuNnYxNC45YzAgMi4zIDEuOSA0LjIgNC4zIDQuMmgxNS41YzIuMyAwIDQuMi0xLjkgNC4yLTQuMnYtMTVDMjQgMi4zIDIyLjEuNCAxOS44LjRtLTUuMSAxNi41aC0yLjNsLS44LTIuNUg4bC0uOCAyLjQtLjEuMUg1di0uMWwzLjItOS4zVjdsLjEtLjYuMS0uMWgyLjdsMy43IDEwLjR6bTMuNC0uMS0uMS4xaC0ybC0uMS0uMVY4LjhoMnEuMyAwIC4yLjJ6bS0uMi05cS0uNC4zLTEgLjN0LS44LS4zLS40LTFxMC0uNC40LS45LjQtLjMuOS0uM3QxIC4zbC4yIDFxMCAuNC0uMy45Ii8%2BPC9zdmc%2B&logoColor=449dff)](https://www.adobe.com/products/illustrator.html)
[![Photoshop](https://img.shields.io/badge/Photoshop-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjNDQ5ZGZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHRpdGxlPkFkb2JlIFBob3Rvc2hvcDwvdGl0bGU%2BPHBhdGggZD0ibTkuOSA4LjQtMS4yLS4ySDcuNnYzLjRoLjlxLjYgMCAxLjItLjIuNSAwIC44LS41LjMtLjMuMy0xIDAtLjQtLjItMXpNMTkuOC4zSDQuM0E0IDQgMCAwIDAgMCA0LjZ2MTQuOGMwIDIuNCAxLjkgNC4zIDQuMyA0LjNoMTUuNWMyLjMgMCA0LjItMS45IDQuMi00LjNWNC42QzI0IDIuMiAyMi4xLjMgMTkuOC4zTTEyLjQgMTJxLS42LjgtMS43IDEuMi0xIC4zLTIuMi4zaC0uOXYzLjJsLS4xLjFINS40VjYuM2guMWwuNi0uMWgyLjVxMS4yIDAgMiAuM3QxLjQuOC43IDEuMS4zIDEuM3EwIDEuMy0uNiAyLjJtNyAzLjhxLS40LjYtMSAxbC0xLjkuMmE3IDcgMCAwIDEtMi40LS40di0ybDEuMy41IDEuMi4xLjgtLjFxLjMgMCAuMy0uNCAwLS4zLS4zLS40LS4xLS4yLTEtLjVsLTEuNC0uN3EtLjQtLjMtLjctLjktLjMtLjQtLjItMWEyIDIgMCAwIDEgMS4zLTIuMXEuOC0uNCAxLjgtLjRsMS4yLjEgMSAuM1YxMXEtLjIuMS0uMiAwbC0xLS4zaC0xLjdxLS4yIDAtLjMuMnYuNWwuNC4zLjcuMyAxLjUuN3EuNS40LjguOXQuMiAxcS4xLjgtLjQgMS4zIi8%2BPC9zdmc%2B&logoColor=449dff)](https://www.adobe.com/products/photoshop.html)
[![After Effects](https://img.shields.io/badge/After%20Effects-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjNDQ5ZGZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHRpdGxlPkFkb2JlIEFmdGVyIEVmZmVjdHM8L3RpdGxlPjxwYXRoIGQ9Im04LjUgMTAuNy0uMy0uOUw4IDlsLS4yLS44LS40IDEuMy0uNSAxLjVxMCAuOC0uNCAxLjRIOXptOC42LS4zcS0uOCAwLTEuMy44bC0uMi43aDIuOXYtLjVxLS41LTEtMS40LTFNMTkuNy4zSDQuNEE0IDQgMCAwIDAgMCA0LjZ2MTQuOWMwIDIuMyAxLjkgNC4yIDQuMyA0LjJoMTUuNWMyLjMgMCA0LjItMS45IDQuMi00LjJ2LTE1QzI0IDIuMyAyMi4xLjQgMTkuOC40bS03IDE2LjVoLTJsLS4yLS4xLS45LTIuNEg2bC0uNyAyLjQtLjIuMUgzdi0uMmwzLjItOS4yLjEtLjN2LS43aDIuOWwzLjYgMTAuM3ptNy45LTR2LjRsLS4yLjJoLTQuOGwuMy45cS4zLjQuNy42bDEuMy4yIDItLjN2MS43bC0xIC40YTcgNyAwIDAgMS0zLjQtLjJxLS44LS40LTEuMy0xbC0uNy0xLjNhNSA1IDAgMCAxIDAtM3EuMy0uOC44LTEuNHQxLjItMSAxLjctLjNsMS41LjNxLjYuMyAxIC44YTQgNCAwIDAgMSAuOSAyLjR6Ii8%2BPC9zdmc%2B&logoColor=449dff)](https://www.adobe.com/products/aftereffects.html)
[![Premiere Pro](https://img.shields.io/badge/Premiere%20Pro-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjNDQ5ZGZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHRpdGxlPkFkb2JlIFByZW1pZXJlIFBybzwvdGl0bGU%2BPHBhdGggZD0iTTEwLjIgOC40IDkgOC4ySDcuOXYzLjRoLjlxLjYgMCAxLjItLjIuNSAwIC44LS41LjMtLjMuMy0xYTIgMiAwIDAgMC0xLTEuNU0xOS44LjNINC4zQTQuMyA0LjMgMCAwIDAgMCA0LjZ2MTQuOWMwIDIuMyAxLjkgNC4yIDQuMyA0LjJoMTUuNWMyLjMgMCA0LjItMS45IDQuMi00LjJ2LTE1QzI0IDIuMyAyMi4xLjQgMTkuOC40TTEyLjcgMTJxLS42LjgtMS42IDEuMnQtMi4zLjNoLS45djMuMmwtLjEuMUg1LjdWNi4zaC4xbC42LS4xaDIuNXExLjIgMCAyIC4zdDEuNC44LjcgMS4xLjMgMS4zcTAgMS4zLS42IDIuMm02LjgtMy4ydjJoLS4yYTQgNCAwIDAgMC0xLjkuNGwtLjUuNHY1LjFsLS4xLjFoLTJhLjEuMSAwIDAgMS0uMiAwVjguOGgybC4xIDFxLjUtLjUgMS4xLS45bDEuNS0uNHEuMiAwIC4yLjIiLz48L3N2Zz4%3D&logoColor=449dff)](https://www.adobe.com/products/premiere.html)
[![InDesign](https://img.shields.io/badge/InDesign-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjNDQ5ZGZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHRpdGxlPkFkb2JlIEluRGVzaWduPC90aXRsZT48cGF0aCBkPSJNNC4zLjNBNCA0IDAgMCAwIDAgNC42djE0LjljMCAyLjMgMS45IDQuMiA0LjMgNC4yaDE1LjVjMi4zIDAgNC4yLTEuOSA0LjItNC4ydi0xNUMyNCAyLjMgMjIuMS40IDE5LjguNHptMTEuMyA1LjFoMlYxNWwuMS42di44YTggOCAwIDAgMS0zLjIuNiA1IDUgMCAwIDEtMi4yLS40cS0uOS0uNS0xLjUtMS40LS42LTEtLjUtMi4zYTQgNCAwIDAgMSAyLjEtMy42IDUgNSAwIDAgMSAyLjgtLjZoLjNWNS41bS05IC45aDIuMXYxMC40bC0uMS4xaC0ybC0uMS0uMVY2LjR6bTguMyA0LjItMS4yLjMtLjguN3EtLjMuNi0uMyAxLjNsLjEgMSAuNS43cS4zLjQuNy40bC44LjIuOC0uMXYtNC40eiIvPjwvc3ZnPg%3D%3D&logoColor=449dff)](https://www.adobe.com/products/indesign.html)

[![Godot](https://img.shields.io/badge/Godot-1c1c1e?style=flat-square&logo=godotengine&logoColor=449dff)](https://godotengine.org)
[![Blender](https://img.shields.io/badge/Blender-1c1c1e?style=flat-square&logo=blender&logoColor=449dff)](https://www.blender.org)
[![Aseprite](https://img.shields.io/badge/Aseprite-1c1c1e?style=flat-square&logo=aseprite&logoColor=449dff)](https://www.aseprite.org)
[![OpenSCAD](https://img.shields.io/badge/OpenSCAD-1c1c1e?style=flat-square&logo=openscad&logoColor=449dff)](https://openscad.org)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-1c1c1e?style=flat-square&logo=ffmpeg&logoColor=449dff)](https://ffmpeg.org)

[![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1c1c1e?style=flat-square&logo=archlinux&logoColor=449dff)](https://archlinux.org)
[![Hyprland](https://img.shields.io/badge/Hyprland-1c1c1e?style=flat-square&logo=hyprland&logoColor=449dff)](https://hypr.land)
[![Vim](https://img.shields.io/badge/Vim-1c1c1e?style=flat-square&logo=vim&logoColor=449dff)](https://www.vim.org)
[![Windows](https://img.shields.io/badge/Windows-1c1c1e?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjNDQ5ZGZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHRpdGxlPldpbmRvd3M8L3RpdGxlPjxwYXRoIGQ9Ik0wIDBoMTEuNHYxMS40SDBabTEyLjYgMEgyNHYxMS40SDEyLjZaTTAgMTIuNmgxMS40VjI0SDBabTEyLjYgMEgyNFYyNEgxMi42Ii8%2BPC9zdmc%2B&logoColor=449dff)](https://www.microsoft.com/windows)
[![SQLite](https://img.shields.io/badge/SQLite-1c1c1e?style=flat-square&logo=sqlite&logoColor=449dff)](https://sqlite.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-1c1c1e?style=flat-square&logo=fastapi&logoColor=449dff)](https://fastapi.tiangolo.com)

</details>

<br>

<p align="center">
  <img src="./footer.webp" width="100%" alt="lights off: the typed dog asleep above a little task bar, with big z's floating up, until a little bug wakes it. Slice E, a slice of toast, naps on the dog's back. Vault Breaker the raccoon tries to sneak past with a safe, and helper, the old computer, pops up to see what's going on" />
</p>

<p align="center">
  <a href="https://github.com/sponsors/plantpalboy"><img src="https://img.shields.io/badge/Sponsor%20me-GitHub%20Sponsors-ea4aaa?style=for-the-badge&logo=github&logoColor=white" alt="Sponsor me on GitHub"></a>
</p>
