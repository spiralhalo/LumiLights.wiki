**Last updated: May 9, 2021**

Lumi Lights `wip` is now also known as "Lumi Lights DEV".

Older Lumi Lights version has been rebranded as "Lumi Lights OG".

## 1. How to use Lumi Lights DEV

1. **step 1** - create resource pack(s) from these sources (for bleeding edge features):
  - for Lumi Lights, `wip` branch: https://github.com/spiralhalo/LumiLights/tree/wip
  - for Lumi PBR Ext, `wip` branch: https://github.com/spiralhalo/LumiPBRExt/tree/wip
  - for Lumi PBR Compat, `wip` branch: https://github.com/spiralhalo/LumiPBRCompat/tree/wip
  - **note: you need to understand resourcepack structure for this step. there is a guide at the bottom.**

**-OR-** use latest v0.20+ `.zip` releases (ready-to-use resource packs):
  - for Lumi Lights: https://github.com/spiralhalo/LumiLights/releases
  - for Lumi PBR Ext: https://github.com/spiralhalo/LumiPBRExt/releases
  - for Lumi PBR Compat: https://github.com/spiralhalo/LumiPBRCompat/releases

----

2. **step 2** - [download Canvas github release (click here)](https://github.com/grondag/canvas/releases) and put it in the `mods` folder:

  - for 1.16.x use Canvas 1.0.1492
  - for 1.17 snapshots (21w14a+) try latest Github release
  - **note: Canvas is a Fabric mod. requires Fabric modloader (latest ver is recommended)**
  - **IMPORTANT: Canvas needs *at most* Fabric api version 0.32.5 ~ 0.32.8 (as of time of writing). If you need to use it with newer Fabric api, currently you need to use [this custom build (click here)](https://github.com/spiralhalo/canvas/releases/tag/1.16-lts-3)**

----

3. **step 3** - put Lumi Lights, etc. in `resourcepacks` folder and activate them. **If they don't show up in resourcepacks menu, try unzipping the zip files directly into `resourcepacks`.**

----

4. **step 4** - in Minecraft, go to video settings -> Canvas. change the pipeline to `Lumi Lights` or `Lumi Shadow xx`

----


## 2. Troubleshooting
- see bold text in previous section
- make sure you are using the right version of everything (see step 2 above)

Advanced troubleshooting:
- sometimes Lumi Lights doesn't work with latest Canvas version yet. check the [commit log](https://github.com/spiralhalo/LumiLights/commits/wip), see commit that says "Update to ..." ([like this one](https://github.com/spiralhalo/LumiLights/commit/2f037f42daf432e0bda32670e190bdbaf4772160)) which indicates latest supported Canvas version.
- go to Canvas setting and enable shader debug output. close setting and go to `.minecraft/canvas_shader_debug`
- if there is a `failed` folder, open the first file in that folder in a text editor. the error message will be printed at the end of that file, you can use that to report an issue in (discord channels) #lumi-issues-only, #lumi-general, or lumi lights github issues tab.
- if there is *no* `failed` folder, the most likely scenario is you used the wrong Canvas version.

If your problem is anything else, feel free to post in #issues channel on the [discord](https://discord.gg/qcyBfhxkgk) or [open an issue](https://github.com/spiralhalo/LumiLights/issues).

## Addendum 1: How to create a Lumi RP from the repo
1. Go to Lumi Lights repo main page https://github.com/spiralhalo/LumiLights or the repo of the other packs (PBR Ext and Compat; see section 1 step 1)
2. (Optional) If you need the mac compat branch, switch to it by clicking on `wip` and selecting `1.16_mac_compat`

![image](https://user-images.githubusercontent.com/8444172/117562275-e4e31580-b0c7-11eb-924e-9394e751a459.png)

3. Click the green `Code` button and then `Download as zip`

![image](https://user-images.githubusercontent.com/8444172/117562267-cf6deb80-b0c7-11eb-89b2-48ad27885331.png)

4. **Extract the zip file directly** into your resource packs folder. Don't extract into another folder.

![image](https://user-images.githubusercontent.com/8444172/117562371-bade2300-b0c8-11eb-98d3-2c8440d08827.png)

Need more help? Feel free to ask on our [discord](https://discord.gg/qcyBfhxkgk).
