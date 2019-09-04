# Creating your first game project

Lets walk through the steps for setting up your first project.
First and foremost you will need to clone this git repository (or you can do it the lazy way and just download the ZIP)

The IDE of choice for development on this project is Eclipse and this small tutorial will consist of development 
with that IDE.

After you have a working parent project for your Flat Pixel project we can get started with setup of the child project.
_IF you are having issues with items in your build path, Google how to configure external jars and importing natives._

## Creating your Eclipse Project
Click New -> Java Project and name it what ever you want, I named mine "FlatPixelTutorial"
![Create Your Project](https://i.imgur.com/hoMc2ZP.png)

## Configuring your build Path
Right Click on your project and then click on "Build Path -> Configure Build Path"

## Importing Dependencies
Click on "Add External Jars", and add them to your class Path (on newer versions of Eclipse they have a Module Path, were not going to need that.) If you want to use this package with the project in its un-compiled form (i.e) not in the jar, you will need to add the parent project to the class path, otherwise fulfill the dependencies and compile the parent project to a jar. And just include it as its own dependency like you would with Slick or LWJGL

![Configuring Your Build Path](https://i.imgur.com/nWrbvIt.png)

**This is the minimum amount of binaries and libraries you may need**

![Configured Build Path](https://i.imgur.com/gquV12f.png)

**Most of these Libraries require native code as the back end is written in C/C++ you will have to supply the items with native code (.dll for Windows, .dylib for MacOSX and, .so for Linux) and they shuld be included with LWJGL**
You can configure this by clicking on the entry and a drop down should show a list of items, click on "Native Library Location" and point it to the location of your native code (.dll, .dylib, .so files)

## Adding The References to the parent project (for use in Un-compiled Form)
_optional: can just compile, and here's how you do that: [Exporting A Jar](https://www.albany.edu/faculty/jmower/geog/gog692/ImportExportJARFiles.htm)_

Now that the project is set up we need access to the natives we now need to add the code from the parent directory.

- Click on the projects tab and then "Add"
![Project Import](https://i.imgur.com/stV5pQy.png)

- Then Click on "Flat Pixel"
![Click on Flat Pixel](https://i.imgur.com/X10qXdk.png)

After that, click okay, then you should be set! Just Click "Apply and Close"
