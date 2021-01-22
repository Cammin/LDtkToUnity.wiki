# Premise
A level gets built by supplying two things: The project data, and the level identifier to build. An entire level gets built during runtime, so it's expected to be used in a relatively empty scene.

This tool is used for simple LDtk project deserialization for the entire project and all of it's lower data structures.  
However, it also provides an asset-based approach to easily set up 2D levels with the goal to mimic exactly what is created in the LDtk editor.  

The level builder's coordinate space only builds from (0,0,0) in a Unity scene.  This will be changed when LDtk 0.6 comes out with the world editor.  
For pixel 2D games, Using the Pixel Perfect Camera is strongly advised; available as a package from the Unity Package Manager.  