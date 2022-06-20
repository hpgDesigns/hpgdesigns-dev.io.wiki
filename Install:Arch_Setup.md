Arch Installation

The method for installing ENIGMA on Arch and such distributionis similar
to the method highlighted for installing to Debian and Ubuntu based
ones.

As such the following code can be copied into a script and run in the
Terminal. Remember to make it executable for it to run;

<table>
<thead>
<tr class="header">
<th><p>Arch Linux Easy Installation Script</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><div class="sourceCode" id="cb1"><pre class="sourceCode bash"><code class="sourceCode bash"><a class="sourceLine" id="cb1-1" title="1"><span class="co">#!/bin/bash </span></a>
<a class="sourceLine" id="cb1-2" title="2"><span class="bu">cd</span> </a>
<a class="sourceLine" id="cb1-3" title="3"><span class="bu">echo</span> <span class="st">&quot;Installing dependencies...&quot;</span></a>
<a class="sourceLine" id="cb1-4" title="4"><span class="fu">sudo</span> pacman -Sy git make gcc zlib glew glm glu mesa alure box2d dumb zenity openal patch wget</a>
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

  - **Prerequisites:** GNU GCC G++Compiler, Git Client, Java
  - **Install Dependencies:**

sudo pacman -Sy git make gcc zlib glew glm glu mesa alure box2d dumb
zenity openal patch wget

1.  1.  Installing Zenity and Kdialog

_ _ _

Zenity and Kdialog are required to use the Dialog Widgets to produce
dialogs in ENIGMA on Linux systems. To install \*\*Kdialog\*\* do as
follows.

Go to the website

`   `<https://www.archlinux.org/packages/extra/x86_64/kdialog/>

Download the file to your Downloads folder or any other you are
comfortable with and execute it. Any additional dependencies will also
be installed as it goes through its installation process.

\- - -

\++\*\*Installing Zenity\*\*++

Install \*\*zenity-gtk2 2.32.1-4 \*\* first through the AUR(Arch User
Repository) from here: <https://aur.archlinux.org/packages/zenity-gtk2>
Download the snapshot file. Extract its contents into a folder of your
choosing. In a Terminal window, go to the folder you extracted the
contents and type \`\`\` sudo pacman -Sy intltools sudo pacman -Sy
gtk-doc sudo pacman -Sy gnome-doc-utils \`\`\` to install some missing
dependencies \*\*first\*\*. Then type "makepkg PKGBUILD" to build the
actual package. When everything is completed successfully, you can
either type out the name of the package in Terminal and hit \[ENTER} to
install ......or.... open FileManager, go to the folder you extracted
and built the package and double-click on the ".pkg.tar.xz" file to
install Zenity to your computer.