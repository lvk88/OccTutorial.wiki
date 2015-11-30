# Setting up the tutorials

The tutorials are actively developed under Ubuntu 15.10, therefore it is recommended to follow them
under this operating system.

##Ubuntu system - easy installation
The tutorials require the following packages:
* OpenCASCADE community edition.
* FreeCAD
* CMAKE
* GIT

I am going to use Eclipse as development environment with the eGIT plugin, but you are free to follow the tutorials in any IDE of your choice.

### Installing the prerequisutes
In your Ubuntu, open up a terminal window and first install OpenCASCADE community edition:
<pre>
sudo apt-get install liboce-*
</pre>

Then, you can install FreeCAD:
<pre>
sudo apt-get install freecad
</pre>

And CMAKE:
<pre>
sudo apt-get install cmake-qt-gui
</pre>

If you decide to use Eclipse for development, you can install it by:
<pre>
sudo apt-get install eclipse-cdt
</pre>
After Installing Eclipse, you might want to install the eGIT plugin, so that you can clone the OccTutorial repository. To do so, start Eclipse
and go to _Help->Install new software..._ In the window that opens, press _Add..._ (next to _Work with..._) to add the eGIT repository. Give the name eGIT
for example and the following URL:
<pre>
http://download.eclipse.org/egit/updates
</pre>
![Installing git in eclipse](1eclipseSetupGIT.png)

After adding the eGIT repo, select _Eclipse Git Team Provider_, click _Next..._ and install the team provider plugin. You might have to restart Eclipse after the
installation is done.

After Eclipse is restarted, you can open up the Git perspective in _Window->Open perspective...->Other->GIT_. In the GIT perspective, choose _Clone existing repository_
and insert the following URI:
<pre>
https://github.com/lvk88/OccTutorial.git
</pre>
Click next. In the next tab, it is enough if you only select the branch "Master" for checking out. Proceed to the next tab, (select the directory where you want to check out the code), and click finish.
After the repository is cloned, start CMAKE, by simply typing 
<pre>
cmake-gui
</pre>
In a terminal window. Select the directoy where the repository is checked out in _Where is the source code_. Then select, another directory where you would like te build files to be written. I prefer to have an out-of source build, so I usually have the following:
<pre>
Sources:  /home/laszlo/workspace/OccTutorial
Build:    /home/laszlo/workspace/OccTutorial_build
</pre>
Click configure, select Eclipse CDT as the IDE environment, then OK. After this, you can set the build type to your choice:
<pre>
DEBUG
RELEASE
RELWITHDEBINFO
</pre>
I usually use RELWITHDEBINFO.
