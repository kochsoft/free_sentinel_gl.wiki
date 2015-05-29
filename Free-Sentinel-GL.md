<h3>About Free Sentinel GL</h3>
<p>
This remake of the 1986 C64 Firebird classic 'The Sentinel' was written during the weeks between April 29th 2015 and May 25th 2015 as a self-tutoring project in order to learn how to work with openGL in C++. It is also my very first GitHub online project which I hereby declare to be open source under the GPL 3 license! :-)
</p>
<p>
The object of the game is to ascend the mountain and replace the Sentinel on the top
of his tower. Only from there a hyperjump will allow the synthoid (i.e. the robot
consciousness that is the player) to progress into a new landscape.
</p>
<p>
<table style="width:100%">
<tr>
<td>
<img src="https://github.com/kochsoft/free_sentinel_gl/blob/master/screenshots/sentinel_complete_150526.png" alt="Panorama view of a simple level" width=300 />
</td><td>
<img src="https://github.com/kochsoft/free_sentinel_gl/blob/master/screenshots/under_attack.png" alt="Synthoid perspective after the game begins" width=300 />
</td>
</tr><tr>
<td>Planning the ascend</td>
<td>In the vales</td>
</tr><tr>
</tr>
<td>
<img src="https://github.com/kochsoft/free_sentinel_gl/blob/master/screenshots/mars.png" alt="Mars" width=300 />
</td><td>
<img src="https://github.com/kochsoft/free_sentinel_gl/blob/master/screenshots/caught_by_meanie.png" alt="Caught by a meanie" width=300 />
</td>
<tr>
<td>The rocky road to Olympus Mons</td>
<td>Caught by a meanie</td>
</tr>
</table> 
</p>
<p>
3D models were done in Blender, most of the textures were photographed somewhere between Bochum and Frankfurt am Main in Germany using my trusty smartphone and put together using the Gimp. Sound samples I took using the App "Smart Voice Recorder" (writing directly into .wav files) and pepped them for the game using
Audacity. Development itself was done using both vim and KDevelop.
</p>
<h3>Installation procedure</h3>
<p>
So far this program was written with Linux in mind. However, being based on pure Qt 5.4 it should
be a quite straight-forward task to bring it to alternative operative systems.

<h4>Prerequisites</h4>
On a Linux environment you are going to need
<ol>
<li>cmake support for compilation (<code>cmake_minimum_required(VERSION 2.8.11)</code>)</li>
<li>Qt >=5.4</li>
<li>appropriate openGL support. GLSL shaders use '#version 120' i.e. they require openGL 2.1. The program is tested using openGL version 3.0 though.</li>
</ol>
</p>
<p>
<h4>Installation procedure</h4>
<ol>
<li>Download this repository to your computer. To this end go to the directory you would like to have the program in and say <pre>git clone https://github.com/kochsoft/free_sentinel_gl
</pre></li>
<li>Within ./build say <code>cmake .</code> (mind the period symbol! It is important) to parse CMakeLists.txt into everything needed in order to</li>
<li>still within ./build say <code>make</code></li>
<li>Then be patient. Especially the building process of <code>qrc_application.cpp.o</code> may take some time. There are quite a few resource files (most notably the texture graphics) to be processed.</li>
</ol>
</p>
<p>
This should compile <i>Free Sentinel GL</i> on your PC generating within ./build the executable <code>./sentinel</code>
</p>
<h3>Trouble-shooting</h3>
<h4>'cmake .' does not seem to find my Qt 5.4 installation.</h4>
<p>
If you have, like me on my almost clean Debian machine, a local installation of Qt 5.4 it may
become necessary to set your cmake prefix path within the CMakeLists.txt to something appropriate
so that CMake may find its Qt 5.4 cmake files.
</p>
<p>
On my machine this would be
</p>
<pre>
set(CMAKE_PREFIX_PATH "/home/kochmn/sw/Qt/Qt_5_4/5.4/gcc_64/lib/cmake/")
</pre>
<p>
You will find such a line commented out within CMakeLists.txt. Just decomment it and adjust it
as befits your own system. Note: After a failed first attempt CMake may already have generated some
files from a putative system Qt of lower version contradicting the correct local Qt installation. This
may lead to errors like <i>QOpenGLWidget not found</i>. If that happens simply run <code>./clean.sh</code> and try again.
</p>

<h4>I'd like to change the framerate.</h4>
Some options, most notably the framerate setting (which defaults to 24), are not yet set into
a proper Qt setup window. These settings may be found and adjusted within
<pre>
src/include/config.h
</pre>

<h3>Acknowledgements</h3>
<ul>
<li>The eye icon of the game is based on an Eye of Horus icon I found on <a href="http://www.clipartbest.com/">http://www.clipartbest.com/</a>. I would like to credit the artist here, however no name was attached to the graphic.
</li>
<li>The dome image of the mars scenery is based on a picture taken by the Pathfinder in 1999 as depicted in Wikipedia: <a href="http://en.wikipedia.org/wiki/Extraterrestrial_skies">http://en.wikipedia.org/wiki/Extraterrestrial_skies</a>. The original of the icon hidden on that scene may be found <a href="http://en.wikipedia.org/wiki/Curiosity_%28rover%29">here</a>.
</li>
<li>My general gratitude goes to the people who seemingly enjoy answering noob questions on the <a href="stackoverflow.com">stackoverflow.com</a> forum. There were some times I would have been seriously stuck without their help.</li>
</ul>

<h3>Prominent ToDos</h3>
<ul>
<li>The campaign mode needs some more work. As it stands it keeps the choice of planet
too constant. Simplest and cleanest probably would be to have it just encode a random seed and
a difficulty setting and then use the 'challenge' facility.</li>
<li>Corner slopes apparently tend to have their textures on the wrong side.</li>
<li>There are several code clean-up issues in Widget_openGl.cpp. Most notably the
methods for drawing objects and for drawing landscape tiles have too much code redundancy
between them. Also there are some methods that should be shoved into the Game class.</li>
<li>The scenery textures need completion.</li>
</ul>
