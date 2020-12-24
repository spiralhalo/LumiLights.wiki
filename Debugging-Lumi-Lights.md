**This guide is mostly useful if your world FAILS to render due to Lumi Lights (or other shader packs).** Failing to render can be indicated by the world being rendered in pitch black.

To begin debugging, open Canvas settings (Options > Video Settings > Canvas) and then set **Enable Shader Debug** in the **Debug** section to **Yes**.

[[/img/2020-12-24 16_58_40.png]]

Reload the shaders by rebuilding chunks (press F3+A in-game).

Navigate to `.minecraft\canvas_shader_debug`. If you've never opened the `.minecraft` folder, it's the resource pack folder then go up by one.

**If the shader failed to compile, you should see a folder called `failed`.**

[[/img/2020-12-24 17_19_30.png]]

Open that folder and see what's inside.

[[/img/2020-12-24 17_20_38.png]]

Open the first file in the folder with a text editor and scroll down to the bottom. You will see the errors there.

[[/img/2020-12-24 17_21_26.png]]

You can ignore the lines with "warning" and focus to the lines with "error" only.

The error will be accompanied by a line number in parentheses. If you have a text editor that supports "go to line" function, go to that line and make note of both the error(s) and the erroneous line(s). These are useful when making an [issue](https://github.com/spiralhalo/LumiLights/issues).

You can also send the files to me via discord and I'll help you debug. Screenshot/copy paste the errors might help me respond to you quicker. You can find me in the Lumi Lights discord ([invite link can be found in the readme](https://github.com/spiralhalo/LumiLights/blob/unified/README.md)).

If there are multiple files with similar names, you can usually ignore files that has "vertex logic" on their names.