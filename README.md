<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg">
  <img src="assets/banner.svg" alt="Taha Kuzgun" width="100%">
</picture>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=2600&pause=900&color=E6EDF3&center=true&vCenter=true&width=640&lines=AI-native+builder;Ravust%3A+less+waiting+for+Rust+builds;Raven+Engine%3A+free%2C+fast%2C+beautiful;Raven%3A+video%2C+audio+and+more+in+one+app" alt="AI-native builder" />
</p>

I build software across many fields: game engines, media tools, web and developer tools. Most of it is written in Rust, and I care about how fast it runs and how little it asks of your computer.

## Ravust · v0.1

<img src="assets/ravust-icon.png" width="56" align="left" alt="Ravust icon">

**Rust builds on Windows with less waiting.** You change one line, and cargo compiles and links far more than that line. Ravust compiles only what changed and reuses the rest. You keep typing `cargo build`.

<p align="center"><a href="https://github.com/tahakuzgun/ravust"><img src="assets/ravust-race.gif" width="100%" alt="Building a project in a second folder: nushell takes 2.1 minutes with cargo and 20 seconds with Ravust. Raven Engine takes 10.3 minutes with cargo and 17.7 seconds with Ravust."></a></p>

| | cargo | with Ravust | |
|:--|--:|--:|--:|
| One changed line in a small Bevy game | 11.3 seconds | 2.3 seconds | **4.9× faster** |
| nushell in a second folder | 2.1 minutes | 20 seconds | **6.3× faster** |
| Raven Engine, 594 crates, in a second folder | 10.3 minutes | 17.7 seconds | **35× faster** |
| Build folder of the Bevy game | 16.4 GB | 3.6 GB | **78% smaller** |

The very first build doesn't get faster. The whole table, with seven projects and the rows Ravust doesn't win, is on the project page.

Rust · Windows · MIT or Apache-2.0 · **[Ravust on GitHub →](https://github.com/tahakuzgun/ravust)**

## Raven Engine · v0.2

<img src="assets/raven-engine-icon.png" width="56" align="left" alt="Raven Engine icon">

**A free game engine and editor for great-looking games on modest PCs.** In my reading room test it draws 158 frames a second where Unreal Engine 5.9 draws 113: same room, same cameras, same computer.

<p align="center"><img src="assets/raven-lake.jpg" width="100%" alt="A mountain lake with a stony shore, fir forest and rock faces, drawn in real time by Raven Engine"><br><sub>A lake scene, drawn in real time by Raven Engine</sub></p>

New since v0.1:

- **Nature:** mountains, lakes with reflections, trees grown from recipes, rain and snow.
- **People:** a character desk for faces, bodies and hair, and a wardrobe with clothes you can pull and stretch.
- **Crowds:** full stadiums that sing, wave and react. A running match in one draws 124 frames a second at 1080p.
- **Effects:** fire and smoke with real volume, fireworks and confetti.
- **Studio:** a new editor. Its AI uses the same buttons you do, so you see every change and can undo it.

<p align="center"><img src="assets/raven-studio-terrain.jpg" width="100%" alt="Raven Studio with the Terrain page open: a brush plants firs beside a lake"><br><sub>Raven Studio, the editor of Raven Engine: planting a forest with a brush</sub></p>

Rust · Bevy · wgpu · measured on a Radeon RX 6700 XT · **in development, not released yet**

## Raven · v0.5

<img src="assets/raven-video-icon.png" width="56" align="left" alt="Raven icon">

**One desktop app for my everyday media work.** It has a GPU video editor with a timeline, keyframes, transitions and effects. Next to it are an audio editor, a downloader for video and audio links, image compression and conversion, and a disk space map. A tab loads only when you open it and frees its memory when you leave. Every tool is reachable over MCP, so an AI agent can run any of them.

Rust · wgpu · MCP · **[v0.5.0 on GitHub →](https://github.com/tahakuzgun/raven)**

## Open source

- [bevyengine/bevy#26995](https://github.com/bevyengine/bevy/pull/26995): skip SSR ray marching for pixels with zero fade (fixes [#26970](https://github.com/bevyengine/bevy/issues/26970)). **Merged.**
- [bevyengine/bevy#26971](https://github.com/bevyengine/bevy/issues/26971): shadow views run the whole `Core3d` schedule; measurements and a fix in progress.
- [YhdeDevelopmentOrganization/yhde#9](https://github.com/YhdeDevelopmentOrganization/yhde/pull/9): power-loss safe sync catch-up and scene name fixes, merged in 0.6.9.

## Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,wasm,ts,js,react,nodejs,python,lua,blender,unreal,git,windows&perline=12" alt="Toolbox" />
</p>

## Activity

<p align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=tahakuzgun&theme=dark&hide_border=true&background=0D1117&ring=E6EDF3&fire=E6EDF3&currStreakLabel=E6EDF3" alt="Streak" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tahakuzgun/tahakuzgun/output/snake-dark.svg">
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/tahakuzgun/tahakuzgun/output/snake.svg" width="100%">
</picture>
