**FreeBSD support is in the works thanks to time-killer-games and help
from JoshDreamland. The instructions on this page are incomplete and
will not work yet without changes being made to ENIGMA itelf, such as
removal of the XLib platform dependency on Linux-specific code such as
joysticks and program_directory which both need to be re-written to
also support BSD distro's...**

  - **Check-out the ENIGMA repo:** The primary way to do this is by
    referring to the [Git installation guide](Install:Git "wikilink").

In addition, there is an easier method for those of which whom use
FreeBSD based distributions;

<table>
<thead>
<tr class="header">
<th><p>Easy method for Ubuntu and Debian users</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>On Ubuntu simply copy and paste this code into a file called install.sh and run it, Debian users should remove the add-apt-repository command. If it doesn't run make sure you have given it permission to be run as an executable.</p>
<div class="sourceCode" id="cb1"><pre class="sourceCode bash"><code class="sourceCode bash"><a class="sourceLine" id="cb1-1" title="1"><span class="fu">sudo</span> ln -s /usr/local/bin/bash /bin/bash</a>
<a class="sourceLine" id="cb1-2" title="2"><span class="bu">cd</span></a>
<a class="sourceLine" id="cb1-3" title="3"><span class="bu">echo</span> <span class="st">&quot;Installing dependencies...&quot;</span></a>
<a class="sourceLine" id="cb1-4" title="4"><span class="fu">sudo</span> pkg ins wget git make++ protobuf protobuf-c lzlib glew glm png libGLU freeglut alure libvorbis vorbis-tools Box2D dumb sdl2 libXrandr libXinerama openjdk-jre openjdk rapidjson libyaml boost-libs pulseaudio pugixml</a>
<a class="sourceLine" id="cb1-5" title="5"><span class="bu">echo</span> <span class="st">&quot;Downloading Enigma...&quot;</span></a>
<a class="sourceLine" id="cb1-6" title="6"><span class="fu">git</span> clone git://github.com/enigma-dev/enigma-dev.git</a>
<a class="sourceLine" id="cb1-7" title="7"><span class="bu">cd</span> enigma-dev</a>
<a class="sourceLine" id="cb1-8" title="8"><span class="bu">echo</span> <span class="st">&quot;Downloading easy startup script...&quot;</span></a>
<a class="sourceLine" id="cb1-9" title="9"><span class="fu">wget</span> https://pastebin.com/raw/aBAU4j3C -O start.sh</a>
<a class="sourceLine" id="cb1-10" title="10"><span class="fu">sed</span> -i -e <span class="st">&#39;s/\r$//&#39;</span> start.sh</a>
<a class="sourceLine" id="cb1-11" title="11"><span class="bu">echo</span> <span class="st">&quot;Correcting permissions...&quot;</span></a>
<a class="sourceLine" id="cb1-12" title="12"><span class="fu">chmod</span> +x start.sh</a>
<a class="sourceLine" id="cb1-13" title="13"><span class="fu">chmod</span> +x install.sh</a>
<a class="sourceLine" id="cb1-14" title="14"><span class="bu">echo</span> <span class="st">&quot;Installing...&quot;</span></a>
<a class="sourceLine" id="cb1-15" title="15"><span class="ex">./install.sh</span></a>
<a class="sourceLine" id="cb1-16" title="16"><span class="bu">echo</span> <span class="st">&quot;Rebuilding compiler...&quot;</span></a>
<a class="sourceLine" id="cb1-17" title="17"><span class="fu">make</span> clean</a>
<a class="sourceLine" id="cb1-18" title="18"><span class="fu">make</span></a>
<a class="sourceLine" id="cb1-19" title="19"><span class="bu">echo</span> <span class="st">&quot;Done, to start Enigma just run ~/enigma-dev/start.sh&quot;</span></a></code></pre></div></td>
</tr>
</tbody>
</table>

  - **Prerequisites:** GNU GCC G++ Compiler, [Git
    Client](Revision_control#Git "wikilink"), [Java](Java "wikilink")
  - **Install
dependencies:**

`   sudo ln -s /usr/local/bin/bash /bin/bash`
`   sudo pkg ins wget git make++ protobuf protobuf-c lzlib glew glm png libGLU freeglut alure libvorbis vorbis-tools `
`       Box2D dumb sdl2 libXrandr libXinerama openjdk-jre openjdk rapidjson libyaml boost-libs pulseaudio pugixml`

## Binaries

running the install script in the enigma-dev folder from a terminal
window

`   ./install.sh`

Or you can obtain them manually per [these
instructions](Install:Extra_Packages "wikilink").