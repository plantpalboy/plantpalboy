<p align="center">
  <img src="./header.gif" width="100%" alt="plantpalboy: artist, builder, one-person studio. a typed dog barks and little windows open: agent workflows, model optimizations, sound, games, tools, art" />
</p>

<p align="center"><i>art, stories, images, video, sound · and the weird little tools i build to make them</i></p>

---

## hey

i'm an artist. my main project is **[SNCKPCK](https://snckpck.com/about)**, a diy art project i ran from 2006 to 2024. music, art, videos, some work with brands. it's resting right now, might come back soon idk lol

these days i make art, stories, images and video (a lot of it for stock), and i build my own tools along the way. pretty much everything here started as an art idea that turned into software. i mostly work alone, so this is kind of my studio.

i'm starting to open some of this up. if something here helps you, that's the whole point

## how i work

i don't use one ai, i use a crew

- **different models for different jobs.** i switch models and workflows day to day and go with the cheapest one that can actually do it
- **planners, builders, subagents.** a planner breaks it down, builders take pieces at the same time, i review and merge. all of it runs through [paseo](https://paseo.sh)
- **local first.** i run my own models on my desktop (llama.cpp + ollama on one rtx 3090). stuff that runs every day, like my zines, runs local so it's free and stays private
- **making local models fast.** i spend a lot of time tuning local models, both normal and uncensored ones. quantized builds (q4 and friends), speculative decoding with a small draft model, big context windows, cpu builds tuned for my chip. one model loaded at a time, and my own little gateway pauses my other gpu jobs while it runs so nothing fights over the card
- **small prs, merge often.** tests, windows ci, and a "still to do" list in every readme so anyone can pick up where i stopped
- **plain code when it makes sense.** not everything needs ai. some of my tools use none on purpose

## what i make

**📰 printed stuff**
- **NULL.bit** · a zine that prints itself every morning. found stuff from public archives, laid out like concrete poetry, written by a local model
- **agent.wire** · its sister zine. daily ai news for people who work with agents

**🎵 sound + music**
- **motif.forge** · my own text based algorithmic music composer
- **[bloop maker](https://github.com/plantpalboy/bloop-maker)** · chiptune maker that runs in your browser

**🕹️ games**
- **[Howdy, Bug Hill](https://github.com/plantpalboy/howdy-bug-hill-website)** · top down pixel art game in godot
- **RESONANCE** · a music lab where little creatures build towns and discover sound

**🛠️ tools**
- **3d.print** · local ai 3d print workshop. describe a part, get a checked, sliced file
- **[Switchboard](https://github.com/plantpalboy/switch.board)** · windows tray app that starts and stops background programs and shares one gpu between them. open source, mit
- **cremaster.index** · a research vault of materials and motifs that keep coming back in experimental film and sculpture

## what i'm into

experimental film and video, concrete poetry, new media, digital art, old computers, surreal and absurd stuff, and small tools with a strong point of view

## open source

i'm going to put more of these out as open source. each one gets:

- a readme with screenshots and a quick start that works on windows
- a license, a contributing guide and a code of conduct
- `good first issue` labels if u wanna jump in

if one of these would be useful to you, open an issue on any of my public repos and tell me. helps me pick what goes out first

## stuff i use

![Python](https://img.shields.io/badge/Python-1c1c1e?style=flat-square&logo=python&logoColor=449dff)
![TypeScript](https://img.shields.io/badge/TypeScript-1c1c1e?style=flat-square&logo=typescript&logoColor=449dff)
![Godot](https://img.shields.io/badge/Godot-1c1c1e?style=flat-square&logo=godotengine&logoColor=449dff)
![GDScript](https://img.shields.io/badge/GDScript-1c1c1e?style=flat-square&logo=godotengine&logoColor=449dff)
![ComfyUI](https://img.shields.io/badge/ComfyUI-1c1c1e?style=flat-square&logoColor=449dff)
![Ollama](https://img.shields.io/badge/Ollama-1c1c1e?style=flat-square&logo=ollama&logoColor=449dff)
![llama.cpp](https://img.shields.io/badge/llama.cpp-1c1c1e?style=flat-square&logoColor=449dff)
![Blender](https://img.shields.io/badge/Blender-1c1c1e?style=flat-square&logo=blender&logoColor=449dff)
![Aseprite](https://img.shields.io/badge/Aseprite-1c1c1e?style=flat-square&logo=aseprite&logoColor=449dff)
![OpenSCAD](https://img.shields.io/badge/OpenSCAD-1c1c1e?style=flat-square&logoColor=449dff)
![Windows](https://img.shields.io/badge/Windows-1c1c1e?style=flat-square&logo=windows&logoColor=449dff)

<p align="center">
  <img src="./footer.gif" width="100%" alt="lights off: the typed dog asleep above a little task bar, with big z's floating up, until a little bug wakes it" />
</p>
