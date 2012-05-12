It was first discovered by **hairdewx** on [XDA](http://forum.xda-developers.com/showthread.php?t=1220541) that if you enable software rendering, the emulator will be more compatible at the loss of some speed. There is also an option for frame skipping which may make up for that loss.

To enable Software Rendering...

1. Start by playing the game at least once. That'll create a **"ucc"** folder.

2. Go into the folder and edit **preferences.xml**.

3. Change _&lt;boolean name="SW-render" value="**false**" /&gt;_ to _&lt;boolean name="SW-render" value="**true**" /&gt;_ and save.

If the file **preferences.xml** was not created after playing the game, copy the file from the folder of another game, like the pre-installed one (ie _Crash Bandicoot_).

Software Rendering is now enabled.