**A decent guide for using Lumi Lights WIP** (as of February 28)
- Lumi Lights `wip`/"dev" is a in-development version of Lumi Lights that adds advanced shader features including shadows and reflections
- Lumi Lights `unified`/"release version"/"production version" is the released version of Lumi Lights made for the current Curseforge release of Canvas
- if you go to the Lumi Lights website, you can grab the latest version of Lumi Lights `unified`, instead..
- this guide is for using the `wip` version. it requires some knowledge of making resource packs and downloading github files. please look those up if you don't already know

**How to use Lumi Lights WIP**
1. step 1 - create resource pack(s) from these sources:
  - for Lumi Lights, Lumi Lights `wip` branch: https://github.com/spiralhalo/LumiLights/tree/wip
  - for Lumi PBR Ext, Lumi PBR Ext `wip` branch: https://github.com/spiralhalo/LumiPBRExt/tree/wip
  - for Lumi PBR Compat, currently doesn't require special branch but support is limited
2. step 2 - download [Canvas github release](https://github.com/grondag/canvas/releases) version that matches the latest Lumi Lights "update" commit. (e.g. commit "Update to 1454" means it requires Canvas 1.0.1454) alternatively, check out #work-in-progress (discord channel) for updates
3. step 3 - put the files in the respective folders
4. step 4 - in minecraft, goto video settings -> Canvas. change the pipeline to `Lumi Lights` or `Lumi Shadow xx`

**Troubleshooting**
- make sure you are using the right version of Canvas
- make sure you are using the right version of minecraft
- make sure you are *not* using the outdated version of Lumi Lights or Lumi PBR Ext
- once you made sure all of the above...
- if your problem is *everything is black/nothing is rendering*:
   - go to Canvas setting and enable shader debug output. close setting and go to `.minecraft/canvas_shader_debug`
   - if there is a `failed` folder, open the first file in that folder in a text editor. the error message will be printed at the end of that file, you can use that to report an issue in (discord channels) #lumi-issues-only, #lumi-general, or lumi lights github issues tab.
   - if there is *not* a `failed` folder, something went really wrong with the current active pipeline. *if you're using the shadow pipeline try using regular lumi lights or vice versa*. also your log file will probably grow to 1gb. feel free to salvage some error message if you can, I would just delete it to be honest. if changing pipeline doesn't solve it try restarting minecraft after changing the pipeline. if nothing works consider asking in the discord.
- if your problem is anything else, feel free to post in #lumi-issues-only channel on the [discord](https://discord.gg/qcyBfhxkgk). sometimes it could be an issue with Canvas. in that case someone will tell you about it on the discord.