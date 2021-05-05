**A decent guide for using Lumi Lights WIP** (as of April 4)
- Lumi Lights `wip` is a in-development version of Lumi Lights that adds advanced shader features including shadows and reflections
- Lumi Lights `unified`/"release version" is the released version of Lumi Lights made for Canvas version 1.0.1267
- the one in Lumi Lights website is the `unified` version
- this guide is for using the `wip` version. it requires some knowledge of making resource packs and downloading github files. please look those up if you don't already know

**How to use Lumi Lights WIP**
1. step 1 - create resource pack(s) from these sources:
  - for Lumi Lights, Lumi Lights `wip` branch: https://github.com/spiralhalo/LumiLights/tree/wip
  - for Lumi PBR Ext, Lumi PBR Ext `wip` branch: https://github.com/spiralhalo/LumiPBRExt/tree/wip
  - for Lumi PBR Compat, currently unsupported.
2. step 2 - install ~~[latest~~ Canvas github release](https://github.com/grondag/canvas/releases)

  - for 1.16.x use Canvas 1.0.1492
  - for 1.17 try latest Github release
3. step 3 - put Lumi Lights, etc. in `resourcepacks` folder and activate them. **If they don't show up in resourcepacks menu, try unzipping the zip files directly into `resourcepacks`.**
4. step 4 - in Minecraft, go to video settings -> Canvas. change the pipeline to `Lumi Lights` or `Lumi Shadow xx`

**Troubleshooting**
- see bold text in previous section
- make sure you are using the right version of Minecraft (1.16.x)

If nothing renders:
- sometimes Lumi Lights doesn't work with latest Canvas version yet. check the [commit log](https://github.com/spiralhalo/LumiLights/commits/wip), see commit that says "Update to ..." ([like this one](https://github.com/spiralhalo/LumiLights/commit/2f037f42daf432e0bda32670e190bdbaf4772160)) which indicates latest supported Canvas version.
- go to Canvas setting and enable shader debug output. close setting and go to `.minecraft/canvas_shader_debug`
- if there is a `failed` folder, open the first file in that folder in a text editor. the error message will be printed at the end of that file, you can use that to report an issue in (discord channels) #lumi-issues-only, #lumi-general, or lumi lights github issues tab.
- if there is *no* `failed` folder, the most likely scenario is you used the wrong Canvas version.

If your problem is anything else, feel free to post in #lumi-issues-only channel on the [discord](https://discord.gg/qcyBfhxkgk).