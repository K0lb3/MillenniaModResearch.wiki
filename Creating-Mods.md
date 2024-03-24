<ul>
  <li>1. Install BepInEx to Millennia following the <a href="https://docs.bepinex.dev/articles/user_guide/installation/index.html">official guide</a></li>
  <li>2. Setup the development environment (following the <a href="https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/index.html">BepInEx guide</a>)</li>
  <ul>
    <li>2.1 install a <a href="https://dotnet.microsoft.com/download">.netsdk]</a></li>
    <li>2.2 install the BepInEx templates by running ``dotnet new -i BepInEx.Templates --nuget-source https://nuget.bepinex.dev/v3/index.json``</li>
  </ul>
  <li></li>
<li></li>
<li></li>
</ul>

  
  
3. Setup the project
  3.1 navigate with the terminal to your projects directory
  3.2 run ``dotnet new bepinex5plugin -n PLUGIN_NAME -T netstandard2.0 -U 2019.4.40``
4. Develop your plugin
  4.1 investigate the game using dnSpy
  4.2 use Harmony to patch the game (see [Harmony - Patching](https://harmony.pardeike.net/articles/patching.html)
5. Test your plugin
  5.1 build your solution
  5.2 copy the created PLUGIN_NAME to ``Millennia\BepInEx\plugins\PLUGIN_NAME\PLUGIN_NAME.dll``
  5.3 run the game
