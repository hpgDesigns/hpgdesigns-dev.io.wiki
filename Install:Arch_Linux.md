The method for installing ENIGMA on Arch Linux and its derivatives is
similar to the method highlighted for installing to Debian and Ubuntu
based ones.

<table>
<thead>
<tr class="header">
<th><p>Easy method for Arch Linux users</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>On Arch Linux simply copy and paste this code into a file called &quot;install.sh&quot; and run it. If it doesn't run make sure you have given it permission to be run as an executable.</p>
<div class="sourceCode" id="cb1"><pre class="sourceCode bash"><code class="sourceCode bash"><a class="sourceLine" id="cb1-1" title="1"><span class="co">#!/bin/bash </span></a>
<a class="sourceLine" id="cb1-2" title="2"><span class="bu">cd</span> </a>
<a class="sourceLine" id="cb1-3" title="3"><span class="bu">echo</span> <span class="st">&quot;Installing dependencies...&quot;</span></a>
<a class="sourceLine" id="cb1-4" title="4"><span class="fu">sudo</span> pacman -Sy wget git gcc gdb pkg-config make protobuf protobuf-c zlib glew glm libpng glu mesa alure libvorbis vorbis-tools box2d dumb sdl2 libxrandr libxinerama jre-openjdk jdk-openjdk pkg-config rapidjson yaml-cpp boost pulseaudio pugixml zenity kdialog</a>
<a class="sourceLine" id="cb1-5" title="5"><span class="bu">echo</span> <span class="st">&quot;Downloading Enigma...&quot;</span></a>
<a class="sourceLine" id="cb1-6" title="6"><span class="fu">git</span> clone git://github.com/enigma-dev/enigma-dev.git</a>
<a class="sourceLine" id="cb1-7" title="7"><span class="bu">cd</span> enigma-dev</a>
<a class="sourceLine" id="cb1-8" title="8"><span class="bu">echo</span> <span class="st">&quot;Downloading easy startup script...&quot;</span></a>
<a class="sourceLine" id="cb1-9" title="9"><span class="fu">wget</span> http://pastebin.com/raw/6ZmrzWKP -O start.sh</a>
<a class="sourceLine" id="cb1-10" title="10"><span class="fu">sed</span> -i -e <span class="st">&#39;s/\r$//&#39;</span> start.sh</a>
<a class="sourceLine" id="cb1-11" title="11"><span class="bu">echo</span> <span class="st">&quot;Correcting permissions...&quot;</span></a>
<a class="sourceLine" id="cb1-12" title="12"><span class="fu">chmod</span> +x start.sh</a>
<a class="sourceLine" id="cb1-13" title="13"><span class="fu">chmod</span> +x install.sh</a>
<a class="sourceLine" id="cb1-14" title="14"><span class="bu">echo</span> <span class="st">&quot;Installing...&quot;</span></a>
<a class="sourceLine" id="cb1-15" title="15"><span class="ex">./install.sh</span></a>
<a class="sourceLine" id="cb1-16" title="16"><span class="bu">cd</span> CompilerSource</a>
<a class="sourceLine" id="cb1-17" title="17"><span class="bu">echo</span> <span class="st">&quot;Rebuilding compiler...&quot;</span></a>
<a class="sourceLine" id="cb1-18" title="18"><span class="fu">make</span> clean</a>
<a class="sourceLine" id="cb1-19" title="19"><span class="fu">make</span></a>
<a class="sourceLine" id="cb1-20" title="20"><span class="bu">echo</span> <span class="st">&quot;Done, to start Enigma just run ~/enigma-dev/start.sh&quot;</span></a></code></pre></div></td>
</tr>
</tbody>
</table>

  - **The following dependencies will be installed for ENIGMA and the
    games it
creates**:

`   sudo pacman -Sy wget git gcc gdb pkg-config make protobuf protobuf-c zlib glew glm libpng glu mesa alure `
`                   libvorbis vorbis-tools box2d dumb sdl2 libxrandr libxinerama jre-openjdk jdk-openjdk `
`                   pkg-config rapidjson yaml-cpp boost pulseaudio pugixml zenity kdialog`

  - **These may be needed to be installed on end-users' computers that
    run your
games**:

`   sudo pacman -Sy zlib glew glm libpng glu mesa alure libvorbis vorbis-tools box2d dumb sdl2 libxrandr `
`                   libxinerama zenity kdialog`

  - **End-users' won't need all of those dependencies, depending on the
    features used**...

Please start a topic on the [forums](https://enigma-dev.org/forums/) if
you are unsure which dependencies your game needs.