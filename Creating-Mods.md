<ul>
  <li>1. Install BepInEx to Millennia following the <a href="https://docs.bepinex.dev/articles/user_guide/installation/index.html">official guide</a></li>
  <li>2. Setup the development environment (following the <a href="https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/index.html">BepInEx guide</a>)</li>
  <ul>
    <li>2.1 install a <a href="https://dotnet.microsoft.com/download">.netsdk]</a></li>
    <li>2.2 install the BepInEx templates by running ``dotnet new -i BepInEx.Templates --nuget-source https://nuget.bepinex.dev/v3/index.json``</li>
  </ul>
  <li>3. Setup the project</li>
  <ul>
    <li>3.1 navigate with the terminal to your projects directory</li>
    <li>3.2 run ``dotnet new bepinex5plugin -n PLUGIN_NAME -T netstandard2.0 -U 2019.4.40``</li>
  </ul>
  <li>4. Develop your plugin</li>
  <ul>
    <li>4.1 investigate the game using dnSpy</li>
    <li>4.2 use Harmony to patch the game (see <a href="https://harmony.pardeike.net/articles/patching.html">Harmony - Patching</a></li>
  </ul>
  <li>5. Test your plugin</li>
  <ul>
    <li>5.1 build your solution</li>
    <li>5.2 copy the created PLUGIN_NAME to ``Millennia\BepInEx\plugins\PLUGIN_NAME\PLUGIN_NAME.dll``</li>
    <li>5.3 run the game</li>
  </ul>
</ul>
